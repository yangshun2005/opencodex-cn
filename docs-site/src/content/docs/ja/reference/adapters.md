---
title: 适配器
description: 七个提供商适配器的目标、请求配置方式及固有行为。
---

**适配器** 在 opencodex 的内部请求/响应模型与提供商的 wire 格式之间进行转换。所有适配器都实现了 `ProviderAdapter` 接口（`src/adapters/base.ts`）。

```ts
interface ProviderAdapter {
  name: string;
  buildRequest(parsed, incoming?): AdapterRequest | Promise<AdapterRequest>;
  fetchResponse?(request, context): Promise<Response>;   // 自定义重试/传输
  parseStream(response): AsyncGenerator<AdapterEvent>;
  parseResponse?(response): Promise<AdapterEvent[]>;   // 非流式
  runTurn?(parsed, incoming, emit): Promise<void>;      // 双向传输
}
```

`buildRequest` 将 `OcxParsedRequest` 转换为上游 HTTP 请求，`parseStream` / `parseResponse` 将提供商的响应提升为内部 `AdapterEvent`。如果存在 `fetchResponse`，适配器将直接负责重试和超时。`runTurn` 支持无法通过单次 HTTP fetch 及其后续响应流表示的传输方式。之后，[`bridge.ts`](/ja/reference/architecture/#ブリッジ) 将事件转换为 Responses SSE。

## `openai-chat`

**目标:** OpenAI **Chat Completions**（`POST {baseUrl}/chat/completions`）及兼容提供商
— 如 xAI、Kimi、DeepSeek、GLM、Groq、OpenRouter、Ollama（本地和云端）。
**认证:** `key`（Bearer）。

- 将内部消息转换为 OpenAI 角色，工具映射为 `{type:"function", function:{…}}` 和
  `tool_choice`（`auto`/`none`/`required` 或指定函数）。
- **工具结果中的图像**，由于 `role:"tool"` 仅支持文本，因此在工具轮次结束后作为后续的
  user vision 消息（`image_url` 部分）发送。工具消息侧会保留 `[image]`
  标记作为锚点。
- **重写 Codex 的 GPT-5 身份提示**，将其变为模型中立的介绍。这样路由到的模型不会声称自己是 OpenAI。
- 当没有精确档位时，**将 `reasoning_effort` 调整为模型公布的子集**。
  除非提供商明确设置别名，否则 `xhigh` 和 `max` 保持为不同标签。对于 `provider.noReasoningModels` 中包含的 id，**不发送任何值**。
- 流式处理 `delta.content`（文本）、`delta.reasoning_content`（思考）、`delta.tool_calls[]`，
  并收集 `usage`。
- ClinePass 使用经过现场验证的网关格式 `reasoning: { enabled: true, effort: "low" }`
  （禁用推理时为 `{ enabled: false }`）。公开 API 文档中
  目前未明确此请求格式。适配器会将其他 effort 请求调整为已验证的
  `low`，将 `delta.reasoning_content` 或 `delta.reasoning` 视为推理增量，
  通过 `stream_options.include_usage` 请求流式 usage，并从非流式响应 envelope 中读取 usage。

## `openai-responses`

**目标:** OpenAI **Responses API**。**`passthrough: true`** — 直接传递原始请求体，并**不进行转换**地流式传输响应。
**认证:** `forward`（中继调用方标头）或 `key`。

使用 `key` 认证时，[`retryOn429`](/ja/reference/configuration/) 也适用于此处：预流式
429 会与其他处理或故障转移之前，使用相同密钥等待并重新发送相同请求，类似于转换后的 `openai-chat` / Anthropic 请求路径。自定义 `runTurn` 传输不在 HTTP 重试循环范围内。

- DeepSeek 的无状态 Responses 解析器会接受提供商范围内的历史记录规范化：通过钩子
  注入的上下文会在无歧义的 tool-call/result 批次之后移动。并行调用
  会保持分组在各自输出之前，因此所有调用都停留在包含推理的助手轮次中。
  对于宽容的提供商以及重复、缺失或顺序错误的调用 ID，将保留原始输入顺序。

- `forward` URL → `{baseUrl}/responses`。`key` 提供商默认使用传统的 `{baseUrl}/v1/responses` 构造。
- `key` 提供商可以设置经过验证的相对 `responsesPath`。适配器会移除 `baseUrl` 末尾的一个 `/`，并发送到 `{trimmedBaseUrl}{responsesPath}`。Ark Agent Plan 使用 `baseUrl: "https://ark.cn-beijing.volces.com/api/plan/v3"` 和 `responsesPath: "/responses"`。
- 在 `forward` 模式下，仅中继安全标头允许列表（`FORWARD_HEADERS`）中的标头。包括 authorization、ChatGPT account id、OpenAI beta/originator/session 标头。此 ChatGPT 登录路径也用于 [sidecar](/ja/guides/sidecars/)。

## `anthropic`

**目标:** Anthropic **Messages**（`/v1/messages`）。
**认证:** `key`（默认为 `x-api-key`，或通过 `apiKeyTransport: "bearer"` 使用 `Authorization: Bearer`）或 `oauth`（Bearer + `anthropic-beta`，适用于 Claude Pro/Max）。

- 将消息转换为 Anthropic 内容块（文本、base64 图像、`tool_use`、`thinking`）。
- **扩展思考的计算:** Anthropic 要求 `max_tokens > thinking.budget_tokens`。
  适配器将推理 effort 映射到预算（minimal 1024 … max 32000），并计算留出输出余量的安全 `max_tokens`。当思考开启时，会**移除** Anthropic 禁止的 **`temperature`/`top_p`**。
- 始终发送 `anthropic-version: 2023-06-01`。流式处理 `content_block_delta`（`text_delta`、
  `thinking_delta`、`input_json_delta`）。

## `google`

**目标:** Google **Gemini**、**Vertex AI**、Antigravity **Cloud Code Assist**。AI Studio 使用
`/v1beta/models/{model}:streamGenerateContent`，其他模式分别使用各自的 Google 原生端点。
**认证:** 根据 `googleMode` 选择 API 密钥、Vertex ADC 或 Google Antigravity OAuth。

- 系统提示 → `systemInstruction`；消息 → `contents[]`（assistant → `model`）；工具 →
  `functionDeclarations`。data URL 图像 → `inline_data`。
- 当 Gemini 省略 tool-call id 时，会合成一个。在 Vertex 和 Antigravity 中，会存储并重用不透明的 `thoughtSignature` 值，即使在工具结果后续轮次中也能保持推理的连续性。
  签名缓存会快照到配置目录，因此代理重启后仍能维持后续轮次。

## `kiro`

**目标:** Kiro 使用的 Amazon CodeWhisperer Streaming `GenerateAssistantResponse` 服务
（`https://runtime.{region}.kiro.dev/`）。
**认证:** Kiro 凭证的 region/profile 元数据和 Kiro OAuth access token（Bearer）。

- 创建 Kiro 的 `conversationState`，映射 Codex 工具和工具结果，并发送 Kiro wire 支持的图像块。
- 解码 `application/vnd.amazon.eventstream` 以恢复文本/思考/工具事件，并检测中断的工具 JSON。由于上游不返回 token 数，使用量是估算的。
- 通过 `fetchResponse` 进行有限次数的重试，并对错误进行分类/掩码。非流式解析器会为网络搜索循环消费完整个事件流。
### 完成与原生停止原因

Kiro 的助手文本本身没有可靠的区分来表示结束轮次。但是，终止的
`metadataEvent` 有时会携带原生的 `stopReason`。`END_TURN` 或 `STOP_SEQUENCE`
表示推理结束，但也可能出现在进度文本中，因此在启用工具的轮次中，不会仅将该文本作为最终答案。
常规文本保持为评论性质，并验证一次未公开的完成工具。

当 `END_TURN`、`STOP_SEQUENCE` 或没有停止原因时，仅进入一次完成兼容路径。其他明确的停止原因已在上游结束推理，
因此直接报告，而不是再次抛给模型。输出 token 上限视为可继续的不完整，
上下文窗口耗尽视为不可重试的 context-length 错误，过滤或护栏导致的停止视为
被过滤的不完整。没有实际工具调用的 `TOOL_USE` 被视为矛盾而非进度。

在启用工具的轮次中，会添加未公开的 `codex_kiro_final_answer`。重试不会生成空的 assistant/user 轮次，
而是保留原始的 user/tool-result，并在发送前验证角色交替性、空结构消息以及 tool use/result 的对应关系。
完成工具的回答即使与之前的评论相同，也会作为 `final_answer` 发送。

### 推理 effort

`gpt-5.6-sol` 和 `claude-opus-5` 原生支持 effort，但请求字段名不同。
`low` / `medium` / `high` / `xhigh` / `max` 在前者中作为
`additionalModelRequestFields.reasoning.effort` 发送，在后者中作为 `output_config.effort` 发送。


## `cursor`

**目标:** `api2.cursor.sh` 的 HTTP/2 Connect 流式
`agent.v1.AgentService/Run`。
**认证:** `provider.apiKey` 或转发 authorization 标头中的 Cursor OAuth/access token。

- 使用 `runTurn` 代替常规的 fetch/parse 路径。请求、服务器事件、工具参数、使用量检查点和客户端响应均使用 `cursor/gen/agent_pb.ts` 中的 `@bufbuild/protobuf` 模式编码，然后作为 Connect 消息进行 framing。
- 使用内容寻址 blob 重放对话状态，并将服务器工具调用重新映射到 Codex。通过 protobuf 的 `GetUsableModels` RPC 发现实时 Cursor 模型，并且仅在 run 请求提交到 wire 之前重试。
- 将 `cursor/grok-4.5-fast` 保留为可选模型，同时向 Cursor 发送规范的 `grok-4.5`
  模型，并将单独的 `effort` 和 `fast=true` 值存储在 `requested_model.parameters` 中。
- 默认拒绝 Cursor 原生的本地文件系统/shell/网络执行。显式的 `mcpServers` 和 `desktopExecutor` 集成是各自独立的 opt-in。`unsafeAllowNativeLocalExec` 启用更广泛的内置执行器，并绕过 Codex 的批准/沙箱规则。

## `azure-openai`（别名: `azure`）

**目标:** **Azure OpenAI**。包装 `openai-responses`，因此同样是 `passthrough: true`。
**认证:** `api-key` 标头中的 `key`（非 Bearer）。

- 请求配置交由 Responses passthrough 处理。验证 `baseUrl` 中没有未解释的模板占位符，并将 `Authorization` 替换为 `api-key`。由于配置 URL 直接指向 Azure v1 Responses API，因此不添加 `api-version`。

## 图像工具（`image.ts`）

处理图像的适配器共同使用的辅助函数。

- `parseDataUrl(url)` — 将 `data:<type>;base64,<data>` URL 拆分为 `{ mediaType, base64 }`，用于 Anthropic/Google 图像块。
- `contentPartsToText(content)` — 为纯文本工具消息将内容部分展平为文本。
  无说明的图像会变成简短的 `[image]` 标记，而不是增加 token 的 base64 blob。