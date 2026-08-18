---
title: 代理 API 格式
description: 面向 Responses、Chat Completions、Anthropic Messages、模型目录、WebSocket、Realtime 和压缩功能的协议层参考。
---

opencodex 通过一个本地代理同时支持多种客户端方言。Codex 客户端可以使用 Responses API，兼容 OpenAI 的应用可以使用 Chat Completions，而 Claude Code 可以使用 Anthropic Messages，上游提供商无需为所有这些格式提供原生实现。

典型的转换路径如下：

```text
客户端方言 → 内部 Responses 模型 → 提供商适配器 → 提供商线上格式
提供商事件 → 内部适配器事件 → 客户端方言
```

Responses 表示是这个桥接的核心。原生兼容的路由可以跳过部分转换步骤，几乎按原样转发请求，但身份验证、路由、准入控制和响应安全仍然在代理边界进行。Listener 和准入密钥在[配置](/reference/configuration/)中设置；如果一个公共模型 ID 需要在多个目标之间选择，请使用[组合](/guides/combos/)。

## 端点概览

| 客户端接口 | 端点 | 成功的非流式结果 | 成功的流式或套接字结果 |
| --- | --- | --- | --- |
| OpenAI Responses | `POST /v1/responses` | Responses JSON | 通过 WebSocket 传输的 Responses SSE 或文本 Responses JSON 帧 |
| OpenAI Chat Completions | `POST /v1/chat/completions` | `chat.completion` JSON | 以 `[DONE]` 结尾的 `chat.completion.chunk` SSE |
| Anthropic Messages | `POST /v1/messages` | Anthropic `message` JSON | Anthropic Messages SSE |
| Anthropic 令牌计数 | `POST /v1/messages/count_tokens` | `{ "input_tokens": number }` | 不适用 |
| 模型发现 | `GET /v1/models` | 三种目录契约之一 | 不适用 |
| 语音与 Realtime | `POST /v1/live`, `POST /v1/realtime/calls` | 中继后的调用创建响应 | 独立的 sideband WebSocket 双向中继帧 |
| Responses 压缩 | `POST /v1/responses/compact` | 替换历史 JSON | 不适用 |

## `POST /v1/responses`

这是 opencodex 数据面的原生形式。请求体必须是包含非空 `model` 的 JSON 对象。`input` 字段可以是字符串或 Responses 条目数组。

### 允许的请求字段

| 领域 | 允许的形式 |
| --- | --- |
| 模型与输入 | 必填的非空 `model`；可选的字符串 `input` 或条目数组 |
| 消息元素 | `user`、`developer`、`system` 和 `assistant` 消息；字符串内容或该角色允许的带类型内容块 |
| 内容块 | 文本、输入图像、输入文件、输出文本、拒绝以及父条目允许的摘要/推理文本块 |
| 工具历史 | `function_call`、`function_call_output`、`custom_tool_call` 和 `custom_tool_call_output` 条目 |
| 工具 | 函数工具以及自由的 built-in 或 hosted 工具条目；`tool_choice` 接受 `auto`、`none`、`required`、具名函数/自定义选择、hosted 选择或 `allowed_tools` |
| 推理 | `reasoning.effort` 和 `reasoning.summary`（`auto`、`concise`、`detailed` 或 `none`） |
| 继续与缓存 | `previous_response_id`、`store` 和 `prompt_cache_key` |
| 生成控制 | `max_output_tokens`、`temperature`、`top_p`、`stop`、`presence_penalty` 和 `frequency_penalty` |
| 服务与执行 | `stream`、`service_tier`、`parallel_tool_calls`、`instructions`、`metadata` 和 `user` |
| 扩展 Responses 字段 | `background`、`include`、`prompt`、`text` 和 `truncation` 在兼容路由上被接受 |

未知的条目类型作为自由类型条目被接受，以保持向前兼容。转换适配器只处理它们已知的类型，并可能拒绝其提供商无法表达的功能。

### JSON 和 SSE 输出

当 `stream: true` 时，响应以 `text/event-stream` 形式发送。桥接器会发出诸如 `response.created` 之类的 Responses 事件、输出条目和文本/工具的增量事件，以及恰好一个终止事件 `response.completed`、`response.failed` 或 `response.incomplete`。正常流以 `data: [DONE]` 结束。

当 `stream: false` 或未提供 `stream` 时，相同的适配器事件会被收集到一个 JSON Responses 中。两种形式都保留所选模型、输出条目、终止状态和使用情况。

Responses SSE 客户端帧限制为每帧 4 MiB，计算到 SSE 块分隔符之前的原始字节。在 HTTP 中，超过此限制的未完成上游帧会以 fail-closed 方式结束，生成合成的 `response.failed` 事件，随后是 `data: [DONE]`。在 Responses WebSocket 桥接中，相同条件会导致 502 `websocket_protocol_error` 并取消上游读取器。如果已收到完整的终止 Responses 帧，则它保持权威性：其后过大或格式错误的字节将被丢弃，不会用传输错误替换已完成的回合。

每个终止的 Responses 使用情况对象始终包含两个详细信息对象，即使提供商未报告它们：

```json
{
  "input_tokens": 0,
  "output_tokens": 0,
  "total_tokens": 0,
  "input_tokens_details": { "cached_tokens": 0 },
  "output_tokens_details": { "reasoning_tokens": 0 }
}
```

当有数据时，`input_tokens_details` 还可能包含 `cache_write_tokens`。这些详细信息对象始终存在，以兼容严格的 Responses 客户端；零可能表示“未报告”，而不一定表示“提供商未执行此类工作”。

### 同一路径上的 WebSocket 升级

当启用 `websockets` 时，客户端可以对 `/v1/responses` 执行升级，而不是发起 HTTP POST。身份验证和来源准入在 WebSocket 握手期间进行，不会在每个帧内重复。

客户端发送文本 JSON 帧：

```json
{
  "type": "response.create",
  "model": "provider/model",
  "input": "Hello",
  "tools": [],
  "generate": true
}
```

除 `type` 之外的所有内容都成为 Responses 请求体，代理会为此回合强制启用流式传输。新的 `response.create` 会取消并取代此套接字上的先前回合。`response.processed` 被接受为 no-op 确认。无法解析的帧和无关类型将被忽略。

服务器帧是文本 JSON 帧。成功的流式输出使用与 SSE `data:` 行中出现的相同 JSON 负载，只是没有 SSE 包装和 `[DONE]`。非流式内部结果被重新打包为 `response.created`，然后发送零个或多个 `response.output_item.done` 帧，最后是终止帧。错误使用以下形式：

```json
{
  "type": "error",
  "status": 502,
  "error": {
    "type": "upstream_error",
    "message": "..."
  },
  "headers": {}
}
```

带有 `generate: false` 的预热帧不会调用上游。它返回合成的 `response.created` 和 `response.completed`，响应 ID 为空且无输出。

:::note
当 WebSocket 被禁用时，尝试升级会收到 HTTP 426 和代码 `upgrade_required`。Codex 将此类握手结果视为该会话回退到 HTTP 的信号。这不是模型回合的失败。
:::

## `POST /v1/chat/completions`

此端点接受兼容 OpenAI 的 Chat Completions 请求，要求包含 `model` 和非空的 `messages` 数组。它将 system、user、assistant 和 tool 消息转换为内部 Responses 条目；转换函数工具、工具选择、图像、推理努力和支持的响应格式；运行标准的 Responses 路由流水线；然后将结果转换回来。

非流式输出的 `object` 为 `"chat.completion"`。流式输出以 `object: "chat.completion.chunk"` 的 SSE 对象形式发送，包含 choice 增量、带有 `finish_reason` 的终止 choice 以及 `data: [DONE]`。工具调用信息和使用情况也会在原始事件携带时转换回来。

由于内部执行路径基于 Responses，提供商适配器可能会限制支持的功能集。例如，如果请求功能无法通过所选适配器表达，将返回错误，而不是静默改变含义。

## `POST /v1/messages` 和 `count_tokens`

这些端点使用 Claude Code 和兼容客户端使用的 Anthropic Messages 方言。大多数请求被转换为 Responses，以标准方式路由，然后再转换回 Anthropic JSON 或 Anthropic SSE。

仅当同时满足以下所有条件时，才允许原生 Anthropic passthrough：

- Claude Code 配置中未禁用原生 passthrough；
- 请求的模型以 `claude` 或 `anthropic` 开头；
- 请求携带原生 bearer Anthropic 或 `x-api-key`；
- 在非 loopback listener 上，请求还仅在 `x-opencodex-api-key` 中携带有效的代理准入；并且
- 没有别名或模型映射将此模型 ID 路由到 routed 目标。

如果请求符合条件，则将其转发到 Anthropic 方言，原生 beta 头、思考签名和订阅身份将端到端地通过系统。否则，请求将通过 Responses 往返。

专用准入头永远不会被转发。`Authorization` 或 `x-api-key` 中的代理准入密钥也会被移除，而单独的真正的 Anthropic 凭据会被保留。用逗号组合的模糊凭据头将 fail closed。

`POST /v1/messages/count_tokens` 使用相同的模型解析规则和相同的 passthrough 决策。符合原生条件的请求被转发到 Anthropic 的计数端点。对于其他请求，使用基于 system 内容、消息和工具的本地文档化估算，并返回：

```json
{ "input_tokens": 123 }
```

## `GET /v1/models`

同一路由服务于期望不兼容目录信封的三个客户端。Anthropic 形式优先，除非同时存在 `client_version`。

| 契约 | 触发条件 | 顶层形式 | 模型 ID 行为 |
| --- | --- | --- | --- |
| Anthropic 模型列表 | `anthropic-version` 头或 `?flavor=anthropic`，无 `client_version` | `{ "data": [...] }` 包含 Anthropic model-info 条目 | Claude Code 获取可读 ID；Desktop 可能获取特定于配置文件的家族别名 |
| Codex 目录 | `client_version` 查询参数 | `{ "models": [...] }` | 原生和可路由条目携带更丰富的 Codex 目录字段：可见性、努力程度、WebSocket 和多代理元数据 |
| 常规 OpenAI 列表 | 无触发条件 | `{ "object": "list", "data": [...] }` | 可见的原生 ID 无前缀；路由 ID 作为别名或 `provider/model` |

## `POST /v1/live` 和 Realtime sideband

`POST /v1/live` 接受来自 ChatGPT/Codex App 的 Frameless 调用创建接口。`POST /v1/realtime/calls` 接受 OpenAI Realtime 的调用创建接口。opencodex 选择合适的 OpenAI 系列路由，将调用创建请求规范化为所需的上游认证模式，并中继受限的响应。

创建调用后，客户端可以通过任何支持的输入形式连接到 sideband WebSocket：

- `/v1/live/{callId}`
- `/v1/realtime/calls/{callId}`
- `/v1/realtime?call_id={callId}`

代理规范化上游加入 URL，然后透明地双向中继文本和二进制帧。客户端协议头被保留，上游认证由代理自身管理。

## `POST /v1/responses/compact`

压缩为需要缩短长 Responses 对话的客户端返回替换历史。

| 路由类型 | 行为 |
| --- | --- |
| 规范 ChatGPT 或官方 OpenAI 路由 | 使用解析的账户和模型认证将请求转发到原生 `/responses/compact` 端点 |
| 任何其他路由模型 | 使用 `compaction_trigger` 启动内部、非流式、无工具的压缩回合；要求恰好一个合成的 `compaction` 条目，其 `encrypted_content` 是 `ocx1:` 信封；然后将该摘要解码回替换历史 v1 |

原生压缩响应被缓冲，最大为 32 MiB，包括仅声明的 `Content-Length` 已超过限制的响应。压缩有特定的错误：

| 状态 | 类型或代码 | 含义 |
| --- | --- | --- |
| 400 | `invalid_request_error` | JSON/请求体格式错误或缺少模型 |
| 404 | `invalid_request_error` | 请求的模型无法路由 |
| 499 | `client_cancelled` | 客户端在转发或缓冲期间取消了请求 |
| 502 | `compact_response_too_large` | 原生压缩输出超过 32 MiB |
| 502 | `upstream_error` | 连接、读取或合成压缩回合失败 |
| 502 | `invalid_response_error` | 合成回合未生成恰好一个正确的非空 `ocx1:` 压缩条目 |

## 认证矩阵

在仅限 loopback 的绑定上，数据面准入不需要配置密钥。在远程绑定上，使用下面的矩阵。“专用”表示 `X-OpenCodex-API-Key`；其他列是 `Authorization: Bearer ...` 和 `x-api-key`。

| 接口 | 专用 | Bearer | `x-api-key` |
| --- | --- | --- | --- |
| `/v1/responses` HTTP 和 WebSocket | 必需 | 拒绝用于代理准入 | 拒绝 |
| `/v1/responses/compact` | 必需 | 拒绝用于代理准入 | 拒绝 |
| `/v1/chat/completions` | 必需 | 拒绝用于代理准入 | 拒绝 |
| `/v1/messages` 和 `/v1/messages/count_tokens` | 接受 | 接受 | 接受 |
| `/v1/models` | 接受 | 接受 | 接受 |
| `/v1/live`、`/v1/realtime/calls` 和 sideband 加入 | 接受 | 接受 | 接受 |

Responses 系列和 Chat 请求将 `Authorization` 保留给提供商 passthrough 或 Codex Direct，因此远程代理密钥必须通过专用头传递。Messages 和 Realtime 接口需要更广泛的客户端兼容性，因此接受所有三种形式。

:::caution
数据面密钥不是管理凭据。管理 API 有自己的独立管理员密钥；请参阅[管理 API](/reference/management-api/)。切勿将同一密钥同时用于数据面和控制面。
:::

## 通用错误字典

在适用的情况下，错误使用客户端方言的信封，但状态/代码值保持稳定：

| 状态 | 类型或代码 | 含义 |
| --- | --- | --- |
| 401 | `authentication_error` | 缺少代理准入所需的凭据或凭据错误 |
| 403 | `origin_rejected` | 数据面请求或 Responses/OpenAI WebSocket 升级来自被禁止的来源 |
| 503 | `combo_unavailable` | 所选组合的所有目标均不可用、处于冷却期、被禁用或以其他方式不合适 |
| 400 | `unreadable_encrypted_agent_task` | 加密的 v2 worker 任务没有能够读取它的合适的原生 ChatGPT 目标 |
| 426 | `upgrade_required` | Responses WebSocket 传输已关闭或升级失败；请使用 HTTP |

来自 Anthropic 侧的失败会以 Anthropic 错误信封呈现，因此来源拒绝会变成 403 `permission_error`，而不是 OpenAI 风格的 `origin_rejected` 主体。

## `encrypted_content` 卫生

代理将后端的真实密文视为不透明数据。结构上有效的密文会逐字节保留：opencodex 不会解密、翻译内容或为其他提供商重新加密。

历史上，一些代理钩子将明文控制文本放入 `encrypted_content` 槽中。为了兼容性，代理会将此类明文分离到文本部分，同时保持所有结构上有效的 Fernet 片段不变。如果在此修复后 `agent_message` 不再包含任何加密部分，则该消息将成为普通的 user 消息。如果当前 v2 任务仍然真正加密，而选定的路由目标无法读取原生 ChatGPT 密文，opencodex 将以 `unreadable_encrypted_agent_task` 错误结束请求，而不是向该提供商发送不可读的字节。有关围绕 worker 任务的客户端行为，请参阅[子代理接口](/guides/sub-agent-surface/)。