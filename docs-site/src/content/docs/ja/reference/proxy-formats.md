---
title: 代理 API 格式
description: 响应、聊天补全、Anthropic 消息、模型目录、WebSocket、实时及压缩接口的线路级参考。
---

opencodex 通过多种客户端方言呈现一个本地代理。Codex 客户端可以使用 Responses API，OpenAI 兼容应用可以使用 Chat Completions，Claude Code 可以使用 Anthropic Messages。并非所有上游提供商都需要实现所有格式。

典型的转换路径如下：

```text
客户端方言 → 内部 Responses 模型 → 提供商适配器 → 提供商线路格式
提供商事件 → 内部适配器事件 → 客户端方言
```

响应表示是桥接的核心。原生兼容路由可能会跳过部分转换并直接传递请求，但认证、路由、准入控制以及响应安全性仍然发生在代理边界。在[配置](/reference/configuration/)中配置监听器和准入密钥。如果需要在多个目标之间选择一个公共模型 ID，请使用[组合](/guides/combos/)。

## 端点概览

| 客户端接口 | 端点 | 非流式成功结果 | 成功的流式或套接字结果 |
| --- | --- | --- | --- |
| OpenAI Responses | `POST /v1/responses` | 响应 JSON | 响应 SSE，或 WebSocket 上的响应 JSON 文本帧 |
| OpenAI Chat Completions | `POST /v1/chat/completions` | JSON | `chat.completion` `chat.completion.chunk` SSE 以 `[DONE]` 结束 |
| Anthropic Messages | `POST /v1/messages` | Anthropic `message` JSON | Anthropic Messages SSE |
| Anthropic Token 计数 | `POST /v1/messages/count_tokens` | `{ "input_tokens": number }` | 不适用 |
| 模型发现 | `GET /v1/models` | 三种目录契约之一 | 不适用 |
| 语音与实时 | `POST /v1/live`、`POST /v1/realtime/calls` | 中继的呼叫创建响应 | 单独的带外 WebSocket 双向中继帧 |
| 响应压缩 | `POST /v1/responses/compact` | 替换历史 JSON | 不适用 |

## `POST /v1/responses`

这是原生 opencodex 数据平面格式。请求体必须是包含非空 `model` 的 JSON 对象。`input` 可以是字符串或响应项数组。

### 接受的请求字段

| 区域 | 允许的形状 |
| --- | --- |
| 模型与输入 | 必填的非空 `model`。可选的字符串 `input` 或项目数组 |
| 消息项 | `user`、`developer`、`system` 和 `assistant` 消息。适用于角色的字符串内容或类型化内容块 |
| 内容块 | 文本、输入图像、输入文件、输出文本、拒绝以及父项中允许的推理摘要/文本块 |
| 工具历史 | `function_call`、`function_call_output`、`custom_tool_call` 和 `custom_tool_call_output` 项 |
| 工具 | 函数工具，以及宽松的内置或托管工具条目。`tool_choice` 接受 `auto`、`none`、`required`、命名函数/自定义选项、托管选项或 `allowed_tools`。 |
| 推理 | `reasoning.effort` 和 `reasoning.summary`（`auto`、`concise`、`detailed` 或 `none`） |
| 延续与缓存 | `previous_response_id`、`store` 和 `prompt_cache_key` |
| 生成控制 | `max_output_tokens`、`temperature`、`top_p`、`stop`、`presence_penalty` 和 `frequency_penalty` |
| 服务与执行 | `stream`、`service_tier`、`parallel_tool_calls`、`instructions`、`metadata` 和 `user` |
| 扩展响应字段 | `background`、`include`、`prompt`、`text` 和 `truncation` 作为兼容路由被接受。 |

未知项目类型作为宽松类型项目被接受，以保证向前兼容。转换后的适配器仅处理其识别的项目类型，并可能拒绝提供商无法表达的功能。

### JSON 和 SSE 输出

当 `stream: true` 时，响应为 `text/event-stream`。桥接会发出响应事件，例如 `response.created`、输出项及文本/工具增量，以及一个终止性的 `response.completed`、`response.failed` 或 `response.incomplete` 事件。正常流以 `data: [DONE]` 结束。

当 `stream: false` 或未指定 `stream` 时，相同的适配器事件会被收集到单个 Responses JSON 对象中。两种格式都保留所选模型、输出项、终止状态和使用情况。

面向客户端的 Responses SSE 帧限制为每帧 4 MiB（以 SSE 块分隔符之前的原始字节测量）。在 HTTP 上，超过此限制且没有分隔符的上游帧将导致失败关闭，并伴随合成的 `response.failed` 事件和随后的 `data: [DONE]`。在 Responses WebSocket 桥接中，相同条件会发送 502 `websocket_protocol_error` 并取消上游读取器。如果完整的 Responses 终止帧已经到达，则优先处理，后续的超大或格式错误的字节将被丢弃，而不会用传输故障替换已完成的轮次。

所有终止响应使用情况对象都包含两个详细信息对象，即使提供商未报告详细信息也是如此。

```json
{
  "input_tokens": 0,
  "output_tokens": 0,
  "total_tokens": 0,
  "input_tokens_details": { "cached_tokens": 0 },
  "output_tokens_details": { "reasoning_tokens": 0 }
}
```

如果可用，`input_tokens_details` 还可能包含 `cache_write_tokens`。始终存在的详细信息对象确保与严格的响应客户端的兼容性。零可能表示“未报告”，但不一定表示“提供商未执行此类工作”。

### 同一路径上的 WebSocket 升级

当 `websockets` 启用时，客户端可以升级 `/v1/responses` 而不是打开 HTTP POST。认证和来源许可在 WebSocket 握手期间进行。它们不会在每个帧内重复。

客户端发送 JSON 文本帧。

```json
{
  "type": "response.create",
  "model": "provider/model",
  "input": "Hello",
  "tools": [],
  "generate": true
}
```

除 `type` 外的所有内容都成为响应请求体，代理强制该轮次进行流式传输。新的 `response.create` 优先，并取消该套接字上之前的轮次。`response.processed` 作为无操作确认被接受。无法解析或不相关的帧类型将被忽略。

服务器帧是 JSON 文本帧。成功的流式输出使用与 SSE `data:` 行中出现的相同 JSON 负载，但不使用 SSE 封装或 `[DONE]`。非流式内部结果被重新帧化为 `response.created`、零个或多个 `response.output_item.done` 帧，然后是终止帧。错误使用以下封装：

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

带有 `generate: false` 的预热帧不会调用上游。它返回合成的 `response.created`，随后是 `response.completed`。两者都具有空响应 ID 且无输出。

:::note
当 WebSocket 被禁用时，升级尝试会收到 HTTP 426 和代码 `upgrade_required`。Codex 将该握手结果视为回退到会话 HTTP 的信号。这不是失败的模型轮次。
:::

## `POST /v1/chat/completions`

此端点接受包含必填 `model` 和非空 `messages` 数组的 OpenAI 兼容 Chat Completions 请求。它将系统、用户、助手和工具消息转换为内部响应项。它翻译功能工具、工具选择、图像、推理负载和支持的响应格式。它运行正常的响应路由管道。然后，它将结果转换回来。

非流式输出具有 `object: "chat.completion"`。流式输出使用 `object: "chat.completion.chunk"` 的 SSE 对象、选择增量、`finish_reason` 以及 `data: [DONE]` 的终止选择。工具调用和使用信息在源事件传播的地方被转换回来。

由于内部执行路径基于响应，提供商适配器可能会施加更窄的功能集。例如，所选适配器无法表达的请求功能将作为错误返回，而不是静默改变其含义。

## `POST /v1/messages` 和 `count_tokens`

这些端点使用 Claude Code 和兼容客户端使用的 Anthropic Messages 语言。大多数请求被转换为响应，照常路由，然后转换回 Anthropic JSON 或 Anthropic SSE。

原生 Anthropic 直通仅在满足以下所有条件时才符合资格：

- 原生直通未在 Claude Code 设置中被禁用。
- 请求的模型以 `claude` 或 `anthropic` 开头。
- 请求包含原生 Anthropic Bearer 或 `x-api-key` 凭据。
- 在非回环监听器上，仅使用 `x-opencodex-api-key` 发送有效的代理准入。并且
- 配置的别名或模型映射不声称路由目标的模型 ID。

符合条件的请求以 Anthropic 方言转发，因此原生 beta 标头、思考签名和订阅 ID 端到端保留。否则，响应将经历往返转换。

专用准入标头不会被转发。`Authorization` 或 `x-api-key` 中的代理准入密钥也会被移除，同时保留任何单独的实际 Anthropic 凭据。逗号连接的模糊认证标头将失败关闭。

`POST /v1/messages/count_tokens` 遵循相同的模型解析和直通决策。原生符合条件的请求被转发到 Anthropic 的计数端点。其他请求对系统内容、消息和工具使用本地记录的估算值，并返回：

```json
{ "input_tokens": 123 }
```

## `GET /v1/models`

同一路由为期望不兼容目录封装的三种客户端提供服务。除非存在 `client_version`，否则 Anthropic 优先。

| 契约 | 触发器 | 顶层形状 | 模型 ID 行为 |
| --- | --- | --- | --- |
| Anthropic 模型列表 | `anthropic-version` 标头或 `?flavor=anthropic`，无 `client_version` | 包含 Anthropic 模型信息条目的 `{ "data": [...] }` | Claude Code 接收可读 ID。桌面端可能接收特定于配置文件的别名系列。 |
| Codex 目录 | `client_version` 查询参数 | `{ "models": [...] }` | 原生和路由条目包含更丰富的 Codex 目录字段、可见性、努力程度、WebSocket 和多代理元数据。 |
| 普通 OpenAI 列表 | 无任一触发器 | `{ "object": "list", "data": [...] }` | 显示的原生 ID 是裸的。路由 ID 是别名或 `provider/model` |

## `POST /v1/live` 和实时带外通道

`POST /v1/live` 接受 ChatGPT/Codex 应用的无帧呼叫创建接口。`POST /v1/realtime/calls` 接受 OpenAI Realtime 呼叫创建接口。opencodex 选择符合条件的 OpenAI 系列路由，规范化上游认证模式的呼叫创建请求，并中继受限响应。

呼叫创建后，客户端可以使用支持的入站形式加入带外 WebSocket。

- `/v1/live/{callId}`
- `/v1/realtime/calls/{callId}`
- `/v1/realtime?call_id={callId}`

代理规范化上游加入 URL，并透明地双向中继文本和二进制帧。客户端协议标头被保留，但上游认证仍由代理持有。

## `POST /v1/responses/compact`

压缩为需要缩短长响应对话的客户端返回替换历史。

| 路由类型 | 行为 |
| --- | --- |
| 规范 ChatGPT 或官方 OpenAI 路由 | 使用解析的账户和模型认证将请求转发到原生 `/responses/compact` 端点。 |
| 其他接线模型 | 使用 `compaction_trigger` 执行内部、非流式、无工具的压缩轮次。需要恰好一个 `encrypted_content` 为 `ocx1:` 封装的合成 `compaction` 项。将其摘要解码为 v1 替换历史。 |

原生压缩响应被缓冲至最大 32 MiB，包括那些声明的 `Content-Length` 已超过限制的响应。压缩特定故障包括：

| 状态 | 类型或代码 | 含义 |
| --- | --- | --- |
| 400 | `invalid_request_error` | 无效的 JSON/请求体形状或缺少模型 |
| 404 | `invalid_request_error` | 请求的模型无法路由。 |
| 499 | `client_cancelled` | 客户端在转发或缓冲期间取消。 |
| 502 | `compact_response_too_large` | 原生压缩输出超过 32 MiB |
| 502 | `upstream_error` | 连接、读取或合成压缩轮次失败 |
| 502 | `invalid_response_error` | 合成轮次未产生恰好一个有效的非空 `ocx1:` 压缩项。 |

## 认证矩阵

仅回环绑定不需要数据平面准入密钥。远程绑定使用以下矩阵。“专用”指 `X-OpenCodex-API-Key`。其他列指 `Authorization: Bearer ...` 和 `x-api-key`。

| 接口 | 专用 | Bearer | `x-api-key` |
| --- | --- | --- | --- |
| `/v1/responses` HTTP 和 WebSocket | 必需 | 拒绝代理准入 | 拒绝 |
| `/v1/responses/compact` | 必需 | 拒绝代理准入 | 拒绝 |
| `/v1/chat/completions` | 必需 | 拒绝代理准入 | 拒绝 |
| `/v1/messages` 和 `/v1/messages/count_tokens` | 允许 | 允许 | 允许 |
| `/v1/models` | 允许 | 允许 | 允许 |
| `/v1/live`、`/v1/realtime/calls` 和带外连接 | 允许 | 允许 | 允许 |

Responses 系列和 Chat 请求为提供商或 Codex Direct 直通保留 `Authorization`，因此远程代理密钥必须使用专用标头。Messages 和实时接口需要更广泛的客户端兼容性，因此接受所有三种形式。

:::caution
数据平面密钥不是管理凭据。管理 API 使用单独的管理密钥。请参阅[管理 API](/reference/management-api/)。不要为两个平面重用同一个密钥。
:::

## 常见错误词汇表

错误在适用时使用客户端方言的封装，但以下状态/代码的含义是稳定的。

| 状态 | 类型或代码 | 含义 |
| --- | --- | --- |
| 401 | `authentication_error` | 缺少或无效的必需代理准入凭据。 |
| 403 | `origin_rejected` | Responses/OpenAI 数据平面请求或 WebSocket 升级来自不允许的来源。 |
| 503 | `combo_unavailable` | 所选组合中的所有目标都不可用、处于冷却期、被禁用或其他原因不符合条件。 |
| 400 | `unreadable_encrypted_agent_task` | 加密的 v2 工作器任务没有符合条件的原生 ChatGPT 目标可以使用它。 |
| 426 | `upgrade_required` | 响应 WebSocket 传输被禁用或升级失败。使用 HTTP |

Anthropic 来源的失败以 Anthropic 错误封装呈现，因此来源拒绝将是其方言中的 403 `permission_error`，而不是 OpenAI 风格的 `origin_rejected` 主体。

## 加密内容完整性

代理将真实的加密后端密文视为不透明。结构上有效的密文按字节存储。opencodex 不会解密密文、转换其内容或为其他提供商重新加密。

某些代理钩子过去曾将明文控制文本放入 `encrypted_content` 槽中。为了确保兼容性，代理将明文拆分为文本部分，同时保持结构上有效的 Fernet 运行不变。如果在修复过程中 `agent_message` 丢失了所有加密部分，它将成为普通的用户消息。如果当前的 v2 任务保持完全加密，但所选的路由目标无法读取原生 ChatGPT 密文，则 opencodex 将失败并显示 `unreadable_encrypted_agent_task`，而不是将不可读的字节发送给该提供商。有关工作器任务的客户端行为，请参阅[子代理接口](/guides/sub-agent-surface/)。