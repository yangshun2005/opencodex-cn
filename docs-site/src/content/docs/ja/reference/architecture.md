---
title: 架构
description: opencodex 的内部结构 — 模块映射、AdapterEvent 桥接、请求解析器以及缓存。
---

opencodex 是一个单一的 Bun 进程。请求以 OpenAI Responses 的形式进入，被规范化为内部模型，经过路由后，通过适配器发送到提供商，再桥接回 Responses SSE。端到端的流程请参阅[工作原理](/ja/getting-started/how-it-works/)。

## 模块映射

```
src/
├── cli/                # ocx 命令分发、init、status、provider 命令
├── server/             # Bun.serve、/v1/* 代理、/api/* 管理 API、WS 桥接
├── codex/              # Codex 配置注入、目录同步、认证/账户集成
├── providers/          # 提供商元数据、API 密钥池、配额和标签
├── adapters/           # 7 个线路适配器、通用 guard/util、Cursor protobuf 传输
├── oauth/              # OAuth 提供商、API 密钥目录、令牌存储/刷新
├── usage/              # 用量提取、JSONL 日志、摘要、总计
├── lib/                # 运行时、进程、重试、隐私、令牌估算辅助工具
├── web-search/         # web-search 辅助进程（合成工具、循环、执行器、解析器）
├── vision/             # vision 辅助进程（描述 + 规划）
├── config.ts           # ~/.opencodex/config.json、默认值、PID、环境变量解析
├── router.ts           # 模型 id → 提供商 + 适配器
├── bridge.ts           # AdapterEvent 流 → Responses SSE / JSON
├── reasoning-effort.ts # reasoning-effort 转换、限制和目录级别
├── responses/
│   ├── parser.ts       # Responses 请求 → OcxParsedRequest
│   ├── schema.ts       # Zod 验证
│   └── compaction.ts   # 远程压缩提示、信封、压缩历史
├── service.ts          # launchd / systemd / 任务计划程序后台服务
├── types.ts            # 核心接口 + 辅助函数（modelInList、namespacedToolName）
└── index.ts            # 公共入口
```

以前三个大型入口文件现在是兼容性门面。`codex/catalog.ts` 连接 7 个 `codex/catalog/*.ts` 模块，`server/management-api.ts` 连接 9 个 `server/management/*.ts` 模块，`server/responses.ts` 连接 5 个 `server/responses/*.ts` 模块。

## 请求处理流程

HTTP 边界由 `server/index.ts` 负责，并将 Responses 数据平面传递给 `server/responses.ts` 门面和 `server/responses/*.ts` 模块。

1. 在 `server/index.ts` 中检查 CORS 和 API 认证，如果正在关闭则拒绝新请求，然后记录请求的生命周期。这里提供 `GET /v1/models`、`POST /v1/responses`、`POST /v1/responses/compact`、`POST /v1/images/generations` / `POST /v1/images/edits`（用于 Codex 内置的 `image_gen` 工具 — `server/images.ts` 中继到 OpenAI 兼容的上游）、`POST /v1/live` / `POST /v1/realtime/calls`（ChatGPT / Codex App 语音和 OpenAI Realtime 的 call-create，`server/live.ts` 中继）以及 `/v1/live/{callId}` 侧带 WebSocket、`/v1/responses` 的可选 WebSocket 升级。
2. `server/responses/core.ts` 展开并读取 JSON。如果存在记住的 `previous_response_id` 输入，则展开后传递给 `responses/parser.ts`。
3. `router.ts` 解析常规模型 id 或 `provider/model` id。然后确定 Codex 账户亲和性，如有必要则刷新提供商 OAuth，并将选定的认证信息应用到路由。
4. 在本请求之前，`vision/` 为 `noVisionModels` 模型生成图像描述。当没有安全的辅助进程路径时，不会将图像发送到纯文本上游，而是将其移除。
5. `server/adapter-resolve.ts` 应用特定于模型的线路覆盖，并创建 7 个适配器之一。Responses passthrough 中继原始 body，Cursor 使用双向 `runTurn` 传输，其余转换型适配器则构建/获取/解析上游请求。
6. 如果路由模型需要托管的 `web_search`，`web-search/` 会公开一个合成函数。实际搜索在 ChatGPT 辅助进程中执行，结果返回给路由模型，并在设定的次数内重复。
7. `bridge.ts` 生成 Responses SSE 或 JSON。`server/request-log.ts` 和 `usage/` 在不接触响应的情况下记录结束状态、延迟、提供商/模型以及最佳估计的令牌使用量。

## 解析器

`responses/parser.ts` 首先使用 `responses/schema.ts`（Zod）验证传入请求，然后构造 `OcxParsedRequest`：

- **消息** — `input` 项被规范化为 `OcxMessage[]`：user / developer / assistant / toolResult。`reasoning` 项成为思考块，`function_call`、`custom_tool_call`、`tool_search_call` 项成为工具调用，相应的 `*_output` 成为工具结果。
- **工具** — function 工具直接通过。**命名空间 (MCP) 工具被扁平化**为 `namespace__name`（返回时恢复）。**freeform** 工具（例如：`apply_patch`）和 **tool_search** 发现工具会被标记。**托管工具**（`web_search`、图像生成等）会被移除，仅当存在处理它们的辅助进程时才重新注入。
- **图像** — 作为实际的内容部分（data URL 或远程 https）保存，不会内联到文本中。
- **功能标志** — `_webSearch`（托管网络搜索请求）、`_structuredOutput`（`text.format` 为 json_schema / json_object）、`_compactionRequest`（远程压缩 v2）。

## 桥接

`bridge.ts` 将适配器的内部 `AdapterEvent` 流重新转换为 Codex 能理解的 Responses SSE：

| AdapterEvent | 发出的 Responses SSE |
| --- | --- |
| `text_delta` | `response.output_text.delta` → `…done`、`response.content_part.done`、`response.output_item.done` |
| `thinking_delta` | `response.reasoning_summary_text.delta` → `…done`、item close |
| `reasoning_raw_delta` | 原始 `reasoning_text` 项或隐藏的往返信封 |
| `thinking_signature` / `redacted_thinking` | 保存到 `encrypted_content` reasoning 信封中 |
| `tool_call_start` | `response.output_item.added`（类型：`function_call` / `custom_tool_call` / `tool_search_call`） |
| `tool_call_delta` | `response.function_call_arguments.delta`（freeform / tool_search 跳过） |
| `tool_call_end` | `response.function_call_arguments.done` → `response.output_item.done` |
| `web_search_call_begin` / `web_search_call_end` | 一个实时 `web_search_call` 项和 URL 引用 |
| `heartbeat` | 上游活动指示。对用户可见的输出项无 |
| `done` | `response.completed`（带 usage） |
| `error` | `response.failed`（带 `last_error`） |

桥接还执行**心跳保活**（RC3）。当上游没有数据时，每 2 秒发送一个解析器忽略的 `response.heartbeat` SSE 事件，以重置 Codex 的空闲计时器。默认的 **停滞期限** 为 300 秒（`stallTimeoutSec`）。超过此时间将中断上游，发送原因 `upstream_stall_timeout` 的 `response.incomplete`，确保连接不会无限期挂起。

工具调用使用解析器获取的命名空间映射、freeform 集合和 tool-search 集合，分派到三种 Responses 项类型 — 因此 MCP 命名空间、`apply_patch` 风格的 freeform 工具以及客户端执行的 `tool_search` 都能往返。`buildResponseJSON()` 变体从相同事件生成单个非流式响应对象。

## 传输与压缩

`server/index.ts` 默认通过 HTTP/SSE 提供 `/v1/responses`。当 Codex 在 `websockets` 为 `false` 时尝试 Responses WebSocket 升级，opencodex 返回 `426 upgrade_required`，Codex 会在该会话中回退到 HTTP。设置 `"websockets": true` 后，同一端点接受升级并使用 WebSocket 桥接。

Codex 上下文压缩也适用于路由模型。`server/responses/compact.ts` 将 `POST /v1/responses/compact` 视为内部路由摘要轮次，并返回压缩后的历史记录。`responses/parser.ts` 和 `bridge.ts` 处理远程压缩 v2 的 `compaction_trigger` 轮次，并恰好发送一个合成的 `compaction` 输出项。

## 缓存与目录

- `codex/model-cache.ts` 将实时 `/models` 结果按提供商在内存中进行 TTL 缓存（默认 5 分钟，与 Codex 自身的缓存一致），并在获取失败时提供过期回退。
- `codex/catalog.ts` 门面公开的 `codex/catalog/sync.ts` 将路由模型作为命名空间项合并到 Codex 的目录中，将推荐的[子代理模型](/ja/guides/codex-integration/#the-subagent-picker)排在前面，过滤 `disabledModels`，并可以从一次性备份中完全恢复原始目录。

## Reasoning effort

`reasoning-effort.ts` 将 Codex 的 reasoning 标签转换为每个提供商的线路值。Codex 目录公布 Codex 接受的标签（`low` / `medium` / `high` / `xhigh` / `max`），但上游提供商可能只支持较小的子集，或需要实际的别名。此模块：

- 定义标准 `CODEX_REASONING_LEVELS` 及其对齐顺序。
- 当请求的 effort 没有精确级别时，将其限制到最接近的支持阶段。
- 解释特定于模型和提供商的 `reasoningEffortMap` 覆盖，用于自定义线路映射。
- 对于 `noReasoningModels` 中列出的模型，完全移除 effort。

## 核心类型

内部模型位于 `types.ts`：`OcxParsedRequest`、`OcxContext`、`OcxMessage` 联合、`OcxContentPart`（文本 / 图像）、`OcxToolCall`、`OcxTool`、`AdapterEvent` 以及配置类型（`OcxConfig`、`OcxProviderConfig`）。两个辅助函数被广泛使用：`namespacedToolName()` 和 `modelInList()`（针对 `noVisionModels` / `noReasoningModels` 的宽松 `:size` 标签匹配）。