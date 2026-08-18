---
title: "Sidecar：网络搜索与视觉"
description: 通过原生 ChatGPT Sidecar，为路由模型提供真实的网络搜索，并为纯文本模型提供图像理解能力。
---

不同的路由模型对托管式**网络搜索**或原生**图像输入**的支持程度各不相同。opencodex 通过两个 Sidecar 来弥补这些缺失的功能，它们分别使用 ChatGPT 登录（`forward`）提供商或已保存的 Anthropic OAuth 提供商。Sidecar 错误不会导致整个对话轮次失败，而是会替换为带有长度限制的工具结果或图像说明文本。

:::note[后端自动选择]
如果明确指定了 `backend`，则该值优先。如果省略，当存在活跃账户状态不是 `needsReauth` 的 Anthropic OAuth 提供商时，将使用 `anthropic`；否则使用 `openai`。在没有可用凭据的情况下明确指定 `anthropic` 会导致失败并停止。`openai` 需要同时具备 ChatGPT 登录和已启用的 `forward` 提供商。
:::

## 网络搜索 Sidecar

当 Codex 向非透传的路由模型请求托管式 `web_search` 时，opencodex 会按以下顺序处理：

1. **移除**托管式 `web_search` 工具，并向路由模型公开一个合成的 `web_search(query)` 函数工具。原始托管式工具的选项将直接用于 Sidecar 调用。
2. 在小型**代理循环**中运行路由模型。当模型调用 `web_search` 时，使用选定的后端。OpenAI 默认使用 `gpt-5.6-luna` 执行托管式 `web_search`，Anthropic 默认使用 `claude-sonnet-5` 执行 `web_search_20250305`。解析后的流式回答和引用将作为工具结果返回。
3. **迭代**直到模型给出答案，或实际搜索查询总数达到 `maxSearchesPerTurn`（默认 3）。达到限制后，搜索工具将被移除，并强制模型给出最终答案。如果出现实际的客户端工具（如 `apply_patch` 或 shell），则结束该轮次，并将相应的调用传递给 Codex。

路由模型的所有迭代都要求上游 `stream: true`，但 opencodex 会在内部缓冲所有有意义的事件，然后再决定搜索是否可用或给出最终答案。仅预取第一次迭代的最终 header/status 和 429 密钥轮换。因此，合成的搜索调用和中间输出不会作为模型输出暴露给客户端。

注入的结果被包裹在不可信数据边界内，限制其长度，并根据源 URL 进行去重。对于结构化输出轮次（`json_schema` / `json_object`），结果将以简洁的 JSON 而非散文形式传递。如果路由模型是纯文本模型，则会指示搜索模型用文字描述相关图像，并包含源 URL。

```json
{
  "webSearchSidecar": {
    "enabled": true,
    "backend": "anthropic",
    "model": "claude-sonnet-5",
    "reasoning": "low",
    "maxSearchesPerTurn": 3,
    "routedModelStallTimeoutMs": 200000,
    "timeoutMs": 200000
  }
}
```

由于托管后端会以 `minimal` 强度拒绝工具使用，因此默认值为 `low`。如果搜索失败，会向路由模型返回一个带有长度限制的错误结果，模型可以基于已有的上下文进行回答。

有四个相互独立的时钟适用。`stallTimeoutSec` 是默认的 bridge 事件停滞预算。`connectTimeoutMs`（默认 `200000`）仅限制 DNS/TCP/TLS 以及最终响应 header 的时间。只能在配置文件中指定的 `webSearchSidecar.routedModelStallTimeoutMs`（默认 `200000`，整数 `1..2147483647`）限制了路由模型迭代中原始响应字节连续未到达的时间，每当收到非空字节时便会重新计时。`webSearchSidecar.timeoutMs` 单独限制单个托管搜索请求。实际的 bridge 看门狗超时是 `max(默认停滞, 连接超时, 路由模型停滞, Sidecar 超时) + 30秒`。路由模型停滞不是整体生成超时。SSE 开始前的失败会以非 2xx 的 JSON 返回，响应 header 开始后的生成失败则通过 `response.failed` SSE 传达。

## 视觉 Sidecar

当路由模型在相应提供商的 `noVisionModels` 列表中，并且请求中包含图像时，opencodex 会在**主调用之前**将每个图像替换为描述性文本。如果 `visionSidecar.model` 未设置或为空，OpenAI 执行路径、仪表板和 Admin API 将使用 `gpt-5.4-mini` 作为回退。在启动时，显式保存的旧 `gpt-5.4-mini` 值会继续迁移到 `gpt-5.6-luna`，但此迁移仅针对已保存的值，如果模型字段不存在则不适用。

- 图像来自用户、开发者、工具结果消息，也包括 Codex 的 `view_image` 结果。
- 在 OpenAI 路径（ChatGPT 登录透传）中，每个图像都会通过 Responses 端点，以选定的 `reasoning.effort`（默认 `low`）发送到配置的视觉模型，生成的描述将内联替换图像部分。Anthropic 路径使用 Messages 端点，并以其自身的思考预算映射运行，忽略此 OpenAI 特定的设置。
- 对于具有可信能力元数据的原生模型，不支持的推理级别将归一化为请求值以下最高的支持级别。如果没有合适的级别，则使用最低的支持级别。对于能力信息不可信或未知的模型以及自定义模型，则不加限制，按原样处理。
- 描述一次并行处理 3 个，并保持输入顺序。传递给描述模型的用户文本限制为 800 字符，注入的图像描述每个限制为 2,000 字符。不会发送 ChatGPT 后端拒绝的 `max_output_tokens`。
- 图像 URL 在转发前进行验证。Data URL 必须是 `png` / `jpeg` / `jpg` / `webp` / `gif` 格式，base64 数据限制在约 20 MB。仅允许 `data:` 和 `https:` 方案，远程 `https` 图像由 OpenAI 后端获取，而非通过代理。
- `noVisionModels` 比较会忽略 Ollama 风格的 `:size` 后缀，因此一个 `gpt-oss` 条目也能处理 `gpt-oss:120b`。
- 如果图像描述失败，会向模型传递一条简短的处理错误提示文本。如果无法创建 Sidecar 计划本身，则删除原始图像，而不会将其发送到纯文本后端。
- `maxDescriptionsPerTurn`（默认 8）限制了主模型在一轮中执行的新描述数量。同一轮中命中缓存或重复的请求不会消耗此限制。成功的 `data:` 图像描述会根据后端、模型、细节、图像字节和消息上下文进行缓存，OpenAI 的缓存键还包括推理负载（Anthropic 的键不包括，因为该字段在那里被忽略）。可变的 `https:` 图像不会被缓存。

```json
{
  "visionSidecar": {
    "enabled": true,
    "backend": "openai",
    "model": "gpt-5.6-luna",
    "reasoning": "medium",
    "maxDescriptionsPerTurn": 8,
    "timeoutMs": 45000
  }
}
```

纯文本模型按提供商指定。

```json
{
  "providers": {
    "ollama-cloud": {
      "adapter": "openai-chat",
      "baseUrl": "https://ollama.com/v1",
      "noVisionModels": ["glm-5.2", "gpt-oss", "qwen3-coder", "deepseek-v4-pro"]
    }
  }
}
```

## 仪表板设置与关闭

在仪表板的视觉 Sidecar 卡片中，除了现有的模型、后端和推理控制外，还可以配置 Sidecar 的开关、`maxDescriptionsPerTurn` 和 `timeoutMs`。关闭 Sidecar 不会删除其他设置，重新开启时会保留之前的模型、后端、推理、超时和限制。

`PUT /api/sidecar-settings` 接受相同的字段。部分更新会保留省略的键。`timeoutMs` 使用运行时的整数范围（1–2147483647 ms）。

如果你想直接编辑文件，可以像以前一样在 `config.json` 中将 `enabled` 设置为 `false`。Anthropic OAuth 搜索和图像描述遵循现有的 Claude Code OAuth fingerprint 先例，但最好使用真实账户和工作负载进行充分的 soak test。所有字段请参阅[配置参考](/ja/reference/configuration/#sidecars)。