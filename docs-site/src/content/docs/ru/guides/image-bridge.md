---
title: 图像桥接
description: 当通过非 OpenAI 提供商工作时，将托管的 image_generation 工具调用引导至 xAI Grok Imagine。
---

## 概述

当您通过非 OpenAI 模型（如 Claude、Gemini、Grok 等）路由 Codex 时，托管的 `image_generation` 工具通常无法工作——它需要 OpenAI 的服务器端运行时环境。图像桥接（Image Bridge）会检测此类调用，并透明地将其重定向至 xAI Grok Imagine，以便您实际对话的模型仍然能够生成图像。

## 前提条件

- **启用桥接**，在配置中设置 `images.bridgeEnabled: true`（默认关闭，以避免产生意外的 xAI 费用——请参阅下面的[配置](#configuration)）。
- 需要一个带有 **API 密钥**的 `xai` 提供商记录。桥接严格将执行绑定到 xAI Images 的 registry 端点（`https://api.x.ai/v1`）；任何为图像调用配置的 `baseUrl` 覆盖项都将被忽略。仅通过 OAuth / `ocx login xai` 来激活桥接是不够的（Grok CLI 的 OAuth 传输面向聊天，不用于 `/images/*`）。

  ```json
  {
    "providers": {
      "xai": { "adapter": "openai-chat", "apiKey": "xai-…", "authMode": "key" }
    }
  }
  ```

- 必须选择一个非 OpenAI 模型作为活动提供商。（当活动提供商是 OpenAI 时，将直接使用原生的托管工具，桥接会被绕过。）

## 配置

图像桥接的参数位于 `~/.opencodex/config.json` 的 `images` 下。桥接是**选择加入**的：要启用通过 xAI Grok Imagine 的付费生成功能，您必须显式设置 `bridgeEnabled: true`：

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

| 参数 | 默认值 | 描述 |
| --- | --- | --- |
| `bridgeEnabled` | `false` | 主开关。设置为 `true` 以启用桥接。默认关闭，以避免产生意外的 xAI 费用。 |
| `bridgeModel` | `grok-imagine-image-quality` | 接收提示词的 xAI 图像模型 ID。 |
| `bridgeModel` | `grok-imagine-image-quality` | 接收提示词的 xAI 图像模型 ID。 |
| `maxRounds` | `3` | 单轮中图像生成循环的最大迭代次数。向下取整并限制在 `[0, 10]` 范围内；非数值将回退为 `3`。 |
| `timeoutMs` | `60000` | 单次 xAI 调用的毫秒级截止时间。有限的正数值将向下取整并传递给 xAI 请求。 |
| `artifactsKeepCount` | `200` | 保存在 `artifacts/` 中的最大文件数。超过此限制后，每次成功调用后都会删除最旧的文件。设置为 `0` 或负值以禁用清理。 |

## 工件存储

生成的图像保存在 `~/.opencodex/artifacts/` 中。为防止目录在长时间运行的会话中无限增长，每次成功的图像调用后（当该批次的所有文件都已写入磁盘时），会自动进行清理：如果文件数量超过配置的最大值（默认为 200，可通过 `images.artifactsKeepCount` 配置），则会根据修改时间删除最旧的文件。只有那些在清理后仍然存在的路径才会返回给模型。

## 工作原理

图像桥接仅在 **Responses** 轮次中激活，此时 `/v1/responses` 请求的 `tools` 数组中包含托管的 `image_generation` 工具，并且选择的模型是**非 OpenAI** 模型。它**不会**拦截 Codex 内置的 `image_gen` 工具，后者会直接向 `/v1/images/generations`（或 `/images/edits`）发送 POST 请求——该路径在 [Codex 集成](/guides/codex-integration/#built-in-image-generation-image_gen) 中单独描述。

1. 当 Responses 请求在 `tools` 中列出 `image_generation` 时，OpenCodex 会在预处理阶段注意到这一点。
2. 托管的工具会被替换为**合成函数工具**，被路由的模型可以像调用普通工具一样调用它——模型看到的是一个可调用的工具，而不是一个不透明的托管工具。
3. 当模型调用此工具时，OpenCodex 会拦截该调用并将提示词发送到 xAI 图像生成 API。
4. 生成的图像保存在 `~/.opencodex/artifacts/` 中，**文件的本地路径**作为工具结果返回给模型。
5. 模型在知道已生成图像及其位置的情况下继续对话。

从模型的角度来看，一切都没有改变：它调用了一个工具并获得了结果。从用户的角度来看，图像生成可以与任何被路由的提供商一起工作，而不是静默失败。

## 限制

- **仅支持 xAI Grok Imagine。** DALL-E 和其他图像提供商可能会在以后添加。
- **Web 搜索优先**于支持 web-search sidecar 循环的适配器。如果在同一轮中同时请求 web 搜索和图像生成，将执行 web 搜索，而图像生成将被跳过。Cursor/`runTurn` 适配器目前不支持此 sidecar，因此在这样的双工具轮次中，图像桥接仍可能触发。
- **适用 xAI 费用。** 通过 xAI 生成图像需要有效的 xAI 订阅或 API 积分。
- **仅支持流式传输。** 桥接通过拦截 SSE 响应流来工作；`stream: false` 的请求将被拒绝并返回 400 错误。