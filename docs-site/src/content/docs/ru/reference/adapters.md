---
title: 适配器
description: 七个提供商适配器——各自用途、请求构建方式及特性。
---

**适配器** 负责在 opencodex 内部的请求/响应模型与某个提供商的 wire 格式之间进行转换。每个适配器都实现了 `ProviderAdapter` 接口 (`src/adapters/base.ts`)：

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

`buildRequest` 将 `OcxParsedRequest` 降级为对上游提供商的 HTTP 请求；`parseStream` / `parseResponse` 将提供商的响应提升回内部事件 `AdapterEvent`。`fetchResponse` 允许适配器自行管理重试和超时，而 `runTurn` 支持无法表示为单个 HTTP 请求后跟单个响应流的传输方式。随后，[`bridge.ts`](/ru/reference/architecture/#мост) 将事件转换为 Responses SSE。

## `openai-chat`

**用途：** OpenAI **Chat Completions** (`POST {baseUrl}/chat/completions`) 及所有兼容提供商——xAI、Kimi、DeepSeek、GLM、Groq、OpenRouter、Ollama（本地和云端）等。
**认证：** `key` (Bearer)。

- 将内部消息转换为 OpenAI 角色；工具映射为 `{type:"function", function:{…}}` 和 `tool_choice` (`auto`/`none`/`required` 或具名函数)。
- **工具结果中的图像** 在工具轮次结束后，通过单独的后续 user 消息（`image_url` 部分）发送，因为 `role:"tool"` 的内容只能是文本；`[image]` 标记保留在工具消息中作为锚点。
- **重写 Codex 关于 GPT-5 的识别提示** 为模型无关的介绍，以避免被路由的模型声称它们来自 OpenAI。
- **将 `reasoning_effort` 压缩** 到模型声明的子集，当确切级别不可用时；如果提供商未明确配置别名，`xhigh` 和 `max` 保持为不同标签。对于 `provider.noReasoningModels` 中的 id，适配器**完全省略**此参数。
- 流式传输 `delta.content` (文本)、`delta.reasoning_content` (思考) 和 `delta.tool_calls[]`；收集 `usage`。
- ClinePass 使用经过实时 API 验证的网关格式 `reasoning: { enabled: true, effort: "low" }`（或当推理禁用时为 `{ enabled: false }`）；此请求格式在公开 API 文档中尚未说明。适配器将其他 effort 级别压缩到已验证的 `low`，接受来自 `delta.reasoning_content` 或 `delta.reasoning` 的推理增量，通过 `stream_options.include_usage` 请求流 usage，并从非流式响应的 envelope 中读取 usage。

## `openai-responses`

**用途：** OpenAI **Responses API**。**`passthrough: true`** — 转发原始请求体并**不做转换**地流式返回响应。
**认证：** `forward` (转发调用方的标头) 或 `key`。

使用 `key` 认证时，[`retryOn429`](/ru/reference/configuration/) 在此同样生效：在流开始前遇到 429 会等待，并在任何其他处理或故障转移之前，使用相同密钥重试相同请求，如同在可转换的 `openai-chat`/Anthropic 路径中一样。自定义传输 `runTurn` 不参与 HTTP 重试循环。

- DeepSeek Responses 的无状态解析器在提供商级别获得历史记录规范化：由钩子注入的上下文在明确的 call/result 批次之后被移动。并行调用保持在其结果之前分组，因此每个调用都保留其带有推理的单个 assistant 轮次。容忍度高的提供商和具有歧义（重复、缺失或无序）call 标识符的情况保持原始输入顺序。

- `forward` 的 URL → `{baseUrl}/responses`。使用 `key` 的提供商默认保留先前的 `{baseUrl}/v1/responses` 构建方式。
- 使用 `key` 的提供商可以设置已验证的相对 `responsesPath`：适配器从 `baseUrl` 中移除一个尾随 `/`，并向 `{trimmedBaseUrl}{responsesPath}` 发送请求。对于 Ark Agent Plan，请使用 `baseUrl: "https://ark.cn-beijing.volces.com/api/plan/v3"` 和 `responsesPath: "/responses"`。
- 在 `forward` 模式下，仅转发安全的标头允许列表 (`FORWARD_HEADERS`)：authorization、ChatGPT 账户 ID 以及 OpenAI beta/originator/session 标头。这是通过 ChatGPT 的入口路径，[边车](/ru/guides/sidecars/)也在此路径上工作。

## `anthropic`

**用途：** Anthropic **Messages** (`/v1/messages`)。
**认证：** `key` (默认 `x-api-key`，或当 `apiKeyTransport: "bearer"` 时为 `Authorization: Bearer`) 或 `oauth` (Bearer + `anthropic-beta`，用于 Claude Pro/Max)。

- 将消息转换为 Anthropic 内容块（文本、base64 图像、`tool_use`、`thinking`）。
- **扩展思考算术：** Anthropic 要求 `max_tokens > thinking.budget_tokens`。适配器将推理级别映射到预算（minimal 1024 … max 32000），然后计算安全的 `max_tokens` 并为输出留出余量，并在启用思考时**移除 `temperature`/`top_p`**（Anthropic 在此模式下禁止使用它们）。
- 始终发送 `anthropic-version: 2023-06-01`。流式传输 `content_block_delta` (`text_delta`、`thinking_delta`、`input_json_delta`)。

## `google`

**用途：** Google **Gemini**、**Vertex AI** 和 Antigravity **Cloud Code Assist**。AI Studio 使用 `/v1beta/models/{model}:streamGenerateContent`；其他模式使用各自的 Google 原生端点。
**认证：** API 密钥、Vertex ADC 或 Google Antigravity OAuth — 通过 `googleMode` 选择。

- 系统提示 → `systemInstruction`；消息 → `contents[]` (assistant → `model`)；工具 → `functionDeclarations`。来自 data-URL 的图像 → `inline_data`。
- 当 Gemini 省略工具调用标识符时，适配器会合成这些标识符。Vertex 和 Antigravity 保留并重新传递不透明的 `thoughtSignature` 值，以便在工具结果返回后保持推理的连续性。签名缓存保存在配置目录中，因此后续轮次在代理重启后依然有效。

## `kiro`

**用途：** Amazon CodeWhisperer Streaming `GenerateAssistantResponse` 服务，被 Kiro 使用 (`https://runtime.{region}.kiro.dev/`)。
**认证：** Kiro OAuth 访问令牌作为 Bearer，附带来自 Kiro 凭据的 region/profile 元数据。

- 构建 Kiro `conversationState`，映射 Codex 工具及其调用结果，并发送 Kiro wire 格式支持的图像块。
- 解码 `application/vnd.amazon.eventstream`，恢复 text/thinking/tool 事件，检测截断的工具 JSON，并估算使用量，因为上游服务不返回 token 数量。
- 通过 `fetchResponse` 自行管理有限的重试和分类错误，并移除敏感数据；其非流式解析器读取相同的事件流以用于网络搜索循环。
### 完成和原生停止原因

Kiro 助手文本本身并不能提供可靠的轮次结束指示。然而，结束时的 `metadataEvent` 可能携带原生 `stopReason`，但 Kiro 有时会将 `END_TURN` 标记为普通进度文本。因此，在包含工具的过程中，此类文本仍作为 commentary 保留，并通过私有完成工具进行一次检查。

兼容性路径可用于 `END_TURN`、`STOP_SEQUENCE` 或缺失停止原因的情况。任何其他明确的原因都已表明提供商端已完成输出，因此适配器会报告该原因，而不是发送另一个请求：输出 token 限制变为可继续的 incomplete，上下文窗口耗尽变为不可重试的 context-length 错误，过滤和 guardrail 触发变为已过滤的 incomplete。没有实际工具调用的 `TOOL_USE` 被视为矛盾而非进度。

在包含工具的过程中，opencodex 会添加私有的 `codex_kiro_final_answer`。重试不会创建空的 assistant/user 消息，保留原始 user/tool-result，并在发送前检查角色交替、非空结构消息以及 tool use/result 配对。完成工具的响应始终作为 `final_answer` 发出，即使它与之前的 commentary 相同。

### 推理努力

`gpt-5.6-sol` 和 `claude-opus-5` 支持原生 effort，但请求字段名称不同。`low` / `medium` / `high` / `xhigh` / `max` 值分别作为 `additionalModelRequestFields.reasoning.effort` 和 `output_config.effort` 发送。


## `cursor`

**用途：** Cursor 的 `agent.v1.AgentService/Run`，基于 `api2.cursor.sh` 上的流式 HTTP/2 Connect。
**认证：** 来自 `provider.apiKey` 或传入的 authorization 标头的 Cursor OAuth/访问令牌。

- 使用 `runTurn` 而非常规的 fetch/parse 路径。请求、服务器事件、工具参数、使用情况检查点和客户端响应使用 `cursor/gen/agent_pb.ts` 中的 `@bufbuild/protobuf` 模式编码，并作为 Connect 消息封装。
- 通过内容寻址 blob 重放对话状态，将服务器端工具调用映射回 Codex，通过 protobuf RPC `GetUsableModels` 发现实际的 Cursor 模型，并且仅在 run 请求在 wire 上提交之前重试。
- 保留 `cursor/grok-4.5-fast` 可供选择，但向 Cursor 发送规范模型 `grok-4.5`，将单独的 `effort` 值和 `fast=true` 放入 `requested_model.parameters`。
- Cursor 原生的本地文件系统/shell/网络操作执行默认被禁用。显式的 `mcpServers` 和 `desktopExecutor` 集成需单独启用；`unsafeAllowNativeLocalExec` 启用更广泛的内置执行器并绕过 Codex 的批准/沙箱语义。

## `azure-openai` (别名：`azure`)

**用途：** **Azure OpenAI**。`openai-responses` 的包装器（因此也是 `passthrough: true`）。
**认证：** `key` 通过 `api-key` 标头（非 Bearer）。

- 将请求构建委托给 passthrough Responses 适配器，验证 `baseUrl` 不包含未解析的模板占位符，并将 `Authorization` 替换为 `api-key`。配置的 URL 直接指向 Azure v1 Responses API，因此适配器不添加 `api-version`。

## 图像工具 (`image.ts`)

供支持图像的适配器使用的通用辅助函数：

- `parseDataUrl(url)` — 将 `data:<type>;base64,<data>` 形式的 URL 分解为 `{ mediaType, base64 }`，用于 Anthropic/Google 图像块。
- `contentPartsToText(content)` — 将内容部分展平为文本，用于工具文本消息（无描述的图像变为简短的 `[image]` 标记，而不是膨胀 token 的 base64 blob）。