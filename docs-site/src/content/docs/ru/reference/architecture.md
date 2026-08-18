---
title: 架构
description: opencodex 的内部结构——模块地图、AdapterEvent 桥接、请求解析器与缓存。
---

opencodex 是一个独立的 Bun 进程。请求以 OpenAI Responses 格式进入，被标准化为内部模型，经过路由，通过适配器发送给提供商，并由桥接转换回 Responses SSE。端到端流程在[工作原理](/ru/getting-started/how-it-works/)章节中有详细描述。

## 模块地图

```
src/
├── cli/                # ocx 命令分发、init、status、provider 命令
├── server/             # Bun.serve、/v1/* 代理、/api/* 管理 API、WS 桥接
├── codex/              # Codex 配置注入、目录同步、认证/账户集成
├── providers/          # 提供商元数据、API 密钥池、配额和标签
├── adapters/           # 七个线上适配器、共享守卫/工具、Cursor protobuf 传输
├── oauth/              # OAuth 提供商、API 密钥目录、令牌存储/刷新
├── usage/              # 请求用量提取、JSONL 日志、摘要、总计
├── lib/                # 运行时、进程、重试、隐私、令牌估算辅助工具
├── web-search/         # 网络搜索 sidecar（合成工具、循环、执行器、解析器）
├── vision/             # 视觉 sidecar（描述 + 规划）
├── config.ts           # ~/.opencodex/config.json、默认值、PID、环境变量解析
├── router.ts           # 模型 id → 提供商 + 适配器
├── bridge.ts           # AdapterEvent 流 → Responses SSE / JSON
├── reasoning-effort.ts # 推理强度转换、钳位和目录级别
├── responses/
│   ├── parser.ts       # Responses 请求 → OcxParsedRequest
│   ├── schema.ts       # Zod 验证
│   └── compaction.ts   # 远程压缩提示、信封、压缩历史
├── service.ts          # launchd / systemd / 任务计划程序后台服务
├── types.ts            # 核心接口 + 辅助函数（modelInList、namespacedToolName）
└── index.ts            # 公共入口
```

原先的三个大型入口文件现在充当兼容性门面：`codex/catalog.ts` 导出 `codex/catalog/*.ts` 的七个模块，`server/management-api.ts` 将请求路由到 `server/management/*.ts` 的九个模块，而 `server/responses.ts` 导出 `server/responses/*.ts` 的五个模块。

## 请求流程

`server/index.ts` 负责 HTTP 边界，并将 Responses 数据平面委托给 `server/responses.ts` 门面及其 `server/responses/*.ts` 模块：

1. `server/index.ts` 应用 CORS 和 API 认证，在关闭（drain）期间拒绝新任务，并记录请求生命周期元数据。它服务于 `GET /v1/models`、`POST /v1/responses`、`POST /v1/responses/compact`、`POST /v1/images/generations` / `POST /v1/images/edits`（由 `server/images.ts` 模块转发给上游 OpenAI 系列提供商，用于 codex 内置的 `image_gen` 工具）、`POST /v1/live` / `POST /v1/realtime/calls`（创建 ChatGPT / Codex App 语音/Realtime 通话，由 `server/live.ts` 转发）、`/v1/live/{callId}` 上的 sideband WebSocket，以及 `/v1/responses` 上可选的 WebSocket 升级。
2. `server/responses/core.ts` 解包并解析 JSON，在可用时展开本地记忆的 `previous_response_id` 输入，然后调用 `responses/parser.ts`。
3. `router.ts` 解析“裸” id 或 `provider/model` 形式的 id。然后服务器确定 Codex 账户亲和性，必要时刷新 OAuth 提供商，并将选定的凭据应用于路由。
4. 在主调用之前，`vision/` 为 `noVisionModels` 中的模型描述图像；如果没有安全的 sidecar 路径，图像将被移除，而不是发送给纯文本的上游提供商。
5. `server/adapter-resolve.ts` 应用特定模型的线上格式覆盖，并构建七个适配器之一。Passthrough Responses 转发原生请求体，Cursor 启动其双向 `runTurn` 传输，而转换适配器则对上游提供商执行请求的构建/获取/解析。
6. 对于带有托管 `web_search` 工具的可路由模型，`web-search/` 模块提供一个合成函数，通过 ChatGPT sidecar 执行真实搜索，将结果返回给可路由模型，并在配置的循环限制内重复此过程。
7. `bridge.ts` 生成 Responses SSE 或 JSON。`server/request-log.ts` 和 `usage/` 收集最终状态、延迟、提供商/模型标签和令牌用量估算，而不修改响应。

## 解析器

`responses/parser.ts` 通过 `responses/schema.ts`（Zod）验证传入请求，然后构建 `OcxParsedRequest`：

- **消息** — `input` 元素成为标准化的 `OcxMessage[]`：user / developer / assistant / toolResult。`reasoning` 元素成为思考块；`function_call`、`custom_tool_call` 和 `tool_search_call` 元素成为工具调用；它们对应的 `*_output` 成为工具结果。
- **工具** — function 工具按原样传递；**带命名空间的（MCP）工具被扁平化**为 `namespace__name`（并在返回路径上恢复）；**freeform** 工具（例如 `apply_patch`）和 discovery 工具 **tool_search** 被标记标志；**托管工具**（`web_search`、图像生成等）被丢弃，仅当 sidecar 将处理它们时才重新注入。
- **图像** — 作为真实内容部分保留（data URL 或远程 https），绝不嵌入为文本。
- **能力标志** — `_webSearch`（请求了托管网络搜索）、`_structuredOutput`（`text.format` — json_schema / json_object）和 `_compactionRequest`（远程压缩 v2）。

## 桥接

`bridge.ts` 将适配器的内部 `AdapterEvent` 事件流转换回 Codex 可理解的 Responses SSE：

| AdapterEvent | 发出的 Responses SSE |
| --- | --- |
| `text_delta` | `response.output_text.delta` → `…done`、`response.content_part.done`、`response.output_item.done` |
| `thinking_delta` | `response.reasoning_summary_text.delta` → `…done`、关闭元素 |
| `reasoning_raw_delta` | “原始” `reasoning_text` 元素（或隐藏的往返信封） |
| `thinking_signature` / `redacted_thinking` | 保存在推理信封的 `encrypted_content` 中 |
| `tool_call_start` | `response.output_item.added`（类型：`function_call` / `custom_tool_call` / `tool_search_call`） |
| `tool_call_delta` | `response.function_call_arguments.delta`（对于 freeform / tool_search 跳过） |
| `tool_call_end` | `response.function_call_arguments.done` → `response.output_item.done` |
| `web_search_call_begin` / `web_search_call_end` | 一个实时的 `web_search_call` 元素加上 URL 引用 |
| `heartbeat` | 标记上游活动；没有用户可见的输出元素 |
| `done` | `response.completed`（带 usage） |
| `error` | `response.failed`（带 `last_error`） |

桥接还执行 **心跳保活**（RC3）：当上游保持静默时，它每 2 秒生成一个解析器忽略的 `response.heartbeat` SSE 事件，以重置 Codex 的空闲计时器。**停滞超时** 默认值为 300 秒（`stallTimeoutSec`）；达到该值后，上游请求被中止，并生成带有 `upstream_stall_timeout` 原因的 `response.incomplete`，防止挂起的连接无限期阻塞 Codex。

工具调用通过解析器固定的命名空间映射、freeform 集合和 tool-search 集合，在三种 Responses 元素类型之间进行区分——因此 MCP 命名空间、`apply_patch` 风格的 freeform 工具以及客户端可执行的 `tool_search` 都能正确完成完整的往返。`buildResponseJSON()` 变体从相同的事件构建一个非流式响应对象。

## 管理 API、OAuth 和使用情况

`server/management-api.ts` 服务于仪表板，并将专门的路由组路由到 `server/management/*.ts`。其 `/api/*` 路由涵盖安全配置/设置、提供商和密钥池的 CRUD、模型选择/上下文限制/v2 管理、目录同步、诊断和调试日志、使用情况和配额、sidecar 设置、更新、生成的客户端 API 密钥、OAuth 登录/状态/登出和账户选择、Codex 账户管理以及优雅关闭。`server/auth-cors.ts` 在代理绑定到 loopback 之外时，要求 `/api/*` 和 `/v1/*` 都使用 `OPENCODEX_API_AUTH_TOKEN`；配置的 `corsAllowOrigins` 条目扩展了本地 origin 的允许列表。

OAuth 实现位于 `oauth/`；访问令牌在路由调用之前直接加载或刷新，`oauth/token-guardian.ts` 可以主动刷新其策略允许的提供商。Codex/ChatGPT 池凭据和线程亲和性位于 `codex/`，不会出现在管理 API 响应中。按请求的使用情况被标准化为 `OcxUsage`，反映在 Responses 终端事件中，并由 `usage/` 模块聚合，用于仪表板和可选的 JSONL 诊断。

## 传输与压缩

`server/index.ts` 默认在 `/v1/responses` 上提供 HTTP/SSE 服务。如果 Codex 在 `websockets` 为 `false` 时尝试进行 Responses WebSocket 升级，opencodex 返回 `426 upgrade_required`；Codex 随后会为该会话回退到 HTTP。当设置 `"websockets": true` 时，同一端点接受升级并使用 WebSocket 桥接。

Codex 上下文压缩适用于可路由模型。`server/responses/compact.ts` 处理 `POST /v1/responses/compact`，执行内部可路由的摘要遍历并返回压缩历史，而 `responses/parser.ts` 和 `bridge.ts` 处理来自远程压缩 v2 的 `compaction_trigger` 遍历，生成恰好一个合成的 `compaction` 输出元素。

## 缓存与目录

- `codex/model-cache.ts` 在内存中为每个提供商维护一个实时的 `/models` 结果 TTL 缓存（默认 5 分钟，与 Codex 自己的缓存相同），并在请求失败时回退到过期数据。
- `codex/catalog/sync.ts`（通过 `codex/catalog.ts` 门面导出）将可路由模型作为带命名空间的条目合并到 Codex 目录中，将推荐的[子代理模型](/ru/guides/codex-integration/#the-subagent-picker)置顶，过滤 `disabledModels`，并可以从一次性备份中完全恢复原始目录。

## 推理强度

`reasoning-effort.ts` 将 Codex 的推理标签转换为每个提供商的线上值。Codex 目录声明 Codex 接受的标签（`low` / `medium` / `high` / `xhigh` / `max`），但上游提供商可能只支持较少的子集或需要真正的别名。该模块：

- 定义规范的 `CODEX_REASONING_LEVELS` 及其排序顺序。
- 当确切级别不可用时，将请求的级别钳位到最近的支持档位。
- 解析模型级和提供商级的 `reasoningEffortMap` 覆盖，以处理非标准的线上映射。
- 对于 `noReasoningModels` 中列出的模型，完全移除该级别。

## 核心类型

内部模型位于 `types.ts`：`OcxParsedRequest`、`OcxContext`、`OcxMessage` 联合、`OcxContentPart`（文本 / 图像）、`OcxToolCall`、`OcxTool`、`AdapterEvent` 以及配置类型（`OcxConfig`、`OcxProviderConfig`）。两个辅助函数被广泛使用：`namespacedToolName()` 和 `modelInList()`（对 `noVisionModels` / `noReasoningModels` 的 `:size` 标签进行容错匹配）。