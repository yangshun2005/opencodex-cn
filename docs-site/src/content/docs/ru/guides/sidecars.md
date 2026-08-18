---
title: "Sidecars：网络搜索与视觉"
description: 为可路由模型提供真正的网络搜索，并通过原生 ChatGPT Sidecar 为文本模型提供图像理解能力。
---

并非所有可路由模型都提供托管的**网络搜索**或原生的**图像输入**功能。opencodex 通过两个 Sidecar 来弥补这些能力的缺失。每个 Sidecar 都可以通过 ChatGPT 登录提供商（`forward`）或已保存的 Anthropic OAuth 提供商来运行。Sidecar 的错误会转化为大小受限的工具结果或图像标记，而不会导致整个回合失败。

:::note[后端自动选择]
显式指定的 `backend` 具有优先权。如果未指定，当已启用的 Anthropic OAuth 提供商拥有一个未标记为 `needsReauth` 的有效账户时，opencodex 将使用 `anthropic`；否则使用 `openai`。在没有此类凭据的情况下显式指定 `anthropic` 将导致失败（fail closed）。使用 `openai` 需要同时通过 ChatGPT 登录进行身份验证并启用 `forward` 提供商。
:::

## 网络搜索 Sidecar

当 Codex 在非端到端模式下为可路由模型请求托管的 `web_search` 时，opencodex 会：

1. **移除**托管的 `web_search` 工具，并代之以向可路由模型提供一个合成的函数工具 `web_search(query)`。原始托管工具的选项会保留，用于调用 Sidecar。
2. 在一个小型的**代理循环**中运行可路由模型。当它调用 `web_search` 时，opencodex 使用选定的 Sidecar 后端：OpenAI 默认使用 `gpt-5.6-luna` 执行托管的 `web_search`；Anthropic 默认使用 `claude-sonnet-5` 执行 `web_search_20250305`。流式响应和引用将作为工具结果返回。
3. **重复循环**，直到模型给出最终答复，或者真实请求的总预算达到 `maxSearchesPerTurn`（默认值为 3），之后移除搜索工具并强制生成最终答复。真实的客户端工具（如 `apply_patch` 或 shell）会结束回合，以便这些调用能够到达 Codex。

可路由模型的每次迭代都会向上游提供商请求 `stream: true`，但 opencodex 会在内部完全缓冲语义事件，然后再决定是继续搜索还是返回最终答复。只有第一次迭代的最终头部/状态以及 429 状态码的密钥轮换会提前获取。因此，合成的搜索调用和中间输出绝不会作为可见的模型输出到达客户端。

注入的结果会被包裹在不可信数据边界内，限制长度，并根据来源 URL 进行去重。在具有结构化输出（`json_schema` / `json_object`）的回合中，结果以紧凑的 JSON 而非散文形式传递。对于文本可路由模型，还会额外指示搜索模型用文字描述相关图像并指出其来源 URL。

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

不使用 `minimal` 推理级别，因为托管后端会拒绝该级别下的工具。失败的搜索会作为大小受限的错误结果返回给可路由模型，使其能够基于已有的上下文进行回答。

共有四个独立的计时器。`stallTimeoutSec` 是桥接事件空闲的基本预算。`connectTimeoutMs`（默认值 `200000`）仅涵盖 DNS/TCP/TLS 和最终响应头。仅在配置文件 `webSearchSidecar.routedModelStallTimeoutMs`（默认值 `200000`，整数 `1..2147483647`）中设置的计时器，限制了可路由模型每次迭代中连续没有原始响应字节的时间，并在每个非空字节时重置。`webSearchSidecar.timeoutMs` 单独限制单个托管搜索请求。最终的桥接看门狗计时器为 `max(基本停滞时间, 连接超时, 路由模型停滞时间, sidecar 超时) + 30 秒`。可路由模型的空闲不是总生成超时。在 SSE 开始前的失败会返回非 2xx 状态的 JSON；在发送响应头后发生的生成失败则作为 `response.failed` SSE 事件传递。

## Vision Sidecar

当可路由模型在其提供商的 `noVisionModels` 中被列出，并且请求包含图像时，opencodex 会在**主调用之前**描述每个图像，并用文本替换它。如果 `visionSidecar.model` 缺失或为空，OpenAI 执行路径、仪表板和配置 API 将使用 `gpt-5.4-mini` 作为后备。启动时，显式保存的旧值 `gpt-5.4-mini` 仍会迁移到 `gpt-5.6-luna`；迁移仅适用于已保存的值，而不适用于缺失的模型字段。

- 图像可以来自用户、开发者消息以及工具结果，包括来自 Codex 的 `view_image`。
- 在 OpenAI 路径（通过 ChatGPT 登录的透传）上，每个图像都会通过 Responses 端点发送到配置的视觉模型，并使用选定的 `reasoning.effort`（默认值 `low`），生成的描述将就地替换图像部分。Anthropic 路径使用 Messages 端点及其自己的思考预算映射，并忽略此 OpenAI 特定的设置。
- 对于具有可靠能力元数据的原生模型，不支持的级别会被规范化为不超过请求级别的最高支持级别；如果不存在，则使用最低支持级别。没有可靠元数据的未知和自定义模型则不受限制。
- 描述以有限的并发度执行（同时 3 个，保持输入顺序）。传递给描述模型的用户上下文限制为 800 个字符，每个注入的描述限制为 2,000 个字符。请求不会发送 ChatGPT 后端拒绝的 `max_output_tokens`。
- 图像 URL 在转发前会进行验证：data-URL 必须使用 `png` / `jpeg` / `jpg` / `webp` / `gif`，并且 base64 数据量限制在约 20 MB。仅接受 `data:` 和 `https:` 方案；远程 `https` 图像由 OpenAI 后端下载，而非代理。
- `noVisionModels` 的匹配会忽略 Ollama 风格的 `:size` 后缀，因此 `gpt-oss` 条目也涵盖 `gpt-oss:120b`。
- 如果描述失败，模型会收到一个简短的错误处理标记。如果 Sidecar 计划不可用，原始图像将被移除，而不会转发给文本后端。
- `maxDescriptionsPerTurn`（默认值 8）限制了主模型单回合内新描述的数量。缓存命中和同一回合内的重复项不消耗此限制。成功的 `data:` 图像描述会根据后端、模型、细节、图像字节和消息上下文进行缓存；OpenAI 的键额外包含推理级别（Anthropic 的键不包含，因为该字段在那里被忽略）。可变的 `https:` 图像不会被缓存。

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

模型被标记为特定提供商的文本模型：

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

## 仪表板管理与禁用

仪表板上的 Vision sidecar 卡片允许启用或禁用 Sidecar，设置 `maxDescriptionsPerTurn` 和 `timeoutMs`，而不会移除已有的模型、后端和推理设置。禁用不会删除这些设置；重新启用会保留之前的模型、后端、推理、超时和限制值。

`PUT /api/sidecar-settings` 接受相同的字段。部分更新会保持未传递的键不变。`timeoutMs` 使用运行时的整数边界（1–2147483647 毫秒）。

如果更倾向于编辑文件，仍然可以在 `config.json` 中设置 `enabled: false`。通过 Anthropic OAuth 进行搜索和图像描述会复用现有的 Claude Code OAuth 指纹用例，但建议使用目标账户和负载进行测试。

所有字段都在[配置参考](/ru/reference/configuration/#sidecars)中进行了描述。