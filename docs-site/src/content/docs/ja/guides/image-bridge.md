---
title: 图像桥接
description: 当使用非 OpenAI 提供商时，将 image_generation 主机工具调用路由到 xAI Grok Imagine。
---

## 概述

当通过非 OpenAI 模型（如 Claude、Gemini、Grok 等）路由 Codex 时，`image_generation` **主机工具** 通常无法正常工作，因为它需要 OpenAI 的服务器端执行环境。图像桥接（Image Bridge）能够检测这些调用，并将其透明地重新路由到 xAI Grok Imagine，从而使您实际对话的模型仍然可以生成图像。

## 前提条件

- **在设置中启用桥接：`images.bridgeEnabled: true`**（默认情况下此功能处于关闭状态，以避免产生意外的 xAI 费用——请参阅下面的 [配置](#configuration)）。
- **一个带有 API 密钥的 `xai` 提供商条目**。桥接会将图像生成请求固定发送到注册表中的 xAI 图像端点（`https://api.x.ai/v1`）；任何已配置的 `baseUrl` 覆盖项在图像调用中都将被忽略。**仅使用 OAuth / `ocx login xai` 无法为桥接做好准备**（Grok CLI OAuth 传输面向聊天，不用于 `/images/*`）。

`json { "providers": { "xai": { "adapter": "openai-chat", "apiKey": "xai-…", "authMode": "key" } } } `

- **选择非 OpenAI 模型作为活动提供商**。（如果活动提供商是 OpenAI，则会直接使用原生托管的工具，并绕过桥接。）

## 配置

图像桥接选项位于 `~/.opencodex/config.json` 的 `images` 部分下。桥接是**可选加入**的。要启用付费的 xAI Grok Imagine 生成，您必须设置 `bridgeEnabled: true`。

```json
{
  "images": {
    "bridgeEnabled": true,
    "bridgeModel": "grok-imagine-image-quality",
    "maxRounds": 3,
    "timeoutMs": 60000
  }
}
```

| 选项 | 默认值 | 描述 |
| --- | --- | --- |
| `bridgeEnabled` | `false` | 主开关。设置为 `true` 以启用桥接。默认关闭以避免产生意外的 xAI 费用。 |
| `bridgeModel` | `grok-imagine-image-quality` | 提示词将发送到的 xAI 图像模型 ID。 |
| `maxRounds` | `3` | 每轮图像生成循环的最大迭代次数。限制为整数，并固定在 `[0, 10]` 范围内。非有限值将回退到 `3`。 |
| `timeoutMs` | `60000` | 每次调用的 xAI 超时时间（毫秒）。有限的正值会被限制并传递给 xAI 请求。 |
| `artifactsKeepCount` | `200` | 在 `artifacts/` 中保留的最大文件数。超过此数量后，每次调用完成时都会删除最旧的文件。设置为 `0` 或负值可禁用修剪。 |

## 产物保留

生成的图像会写入 `~/.opencodex/artifacts/`。为防止长时间运行的会话无限增加磁盘占用，每次执行图像调用时（一旦该调用的完整批次写入磁盘），目录会自动进行修剪。如果文件数量超过配置的最大值（默认为 200，可通过 `images.artifactsKeepCount` 配置），则会删除最旧的文件（按修改时间）。只有经过修剪后保留的路径才会返回给模型。

## 工作原理

图像桥接仅在**非 OpenAI** 模型被选中时，且在包含托管 `image_generation` 工具的 `/v1/responses` 工具数组的**响应**轮次中激活。它**不会**拦截 Codex 内置的 `image_gen` 工具（该工具直接 POST 到 `/v1/images/generations` 或 `/images/edits`）。该路径在 [Codex 集成](/guides/codex-integration/#built-in-image-generation-image_gen) 中单独说明。

1. 当响应请求的 `tools` 中列出 `image_generation` 时，OpenCodex 会在请求预处理期间检测到它。
2. 托管工具被替换为一个**合成函数工具**，路由后的模型可以正常调用它——模型会看到一个可调用的工具，而不是一个无法执行的不透明托管工具。
3. 当模型调用该工具时，OpenCodex 会拦截该调用，并将提示词发送到 xAI 的图像生成 API。
4. 生成的图像保存在 `~/.opencodex/artifacts/` 中，并将**本地文件路径**作为工具结果返回给模型。
5. 模型会带着生成的图像及其位置信息继续对话。

从模型的角度来看，一切都没有改变：它调用了一个工具并获得了结果。从用户的角度来看，图像生成在路由的提供商上正常工作，而不是静默失败。

## 限制

- **仅支持 xAI Grok Imagine。** DALL-E 和其他图像提供商可能会在后续添加。
- **在支持 Web 搜索侧车循环的适配器中，Web 搜索优先。** 如果在同一轮次中同时请求 Web 搜索和图像生成，则会执行 Web 搜索，并跳过图像生成。目前，Cursor/`runTurn` 适配器无法使用该侧车，因此图像桥接在双工具轮次中也可能执行。
- **将产生 xAI 费用。** 通过 xAI 生成图像需要有效的 xAI 订阅或 API 额度。
- **仅支持流式传输。** 桥接通过拦截 SSE 响应流来工作。使用 `stream: false` 的请求将被拒绝并返回 400 错误。