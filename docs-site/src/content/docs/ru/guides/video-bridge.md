---
title: 视频桥接
description: 通过非 OpenAI 模型，使用 Grok Imagine Video 生成视频。
---

## 概述

视频桥接允许通过任何由 opencodex 路由的非 OpenAI 模型，使用 xAI Grok Imagine Video 进行生成。
当桥接启用时，一个合成的工具 `video_gen` 会被添加到对话中。模型将其作为普通函数工具调用；opencodex 会拦截该调用，
向 xAI 发送视频生成任务，轮询直至完成，并下载结果。

## 前提条件

- 需要一条带有 **API 密钥** 的 `xai` 提供商记录（`ocx login xai` 本身是不够的——
  视频桥接需要密钥认证，而非 OAuth）
- 当前激活的路由模型必须是非 OpenAI 模型（例如，Anthropic Claude 或
  Google Gemini）
- opencodex 必须配置为通过该非 OpenAI 提供商进行路由

> **⚠ 需要提供商密钥：** 仅当 `xai` 提供商使用 API 密钥认证时，视频桥接才会激活。请在配置中添加：
>
> ```json
> {
>   "providers": {
>     "xai": { "adapter": "openai-chat", "apiKey": "xai-…", "authMode": "key" }
>   }
> }
> ```
>
> 如果您是通过 `ocx login xai`（OAuth）连接的，提供商将保持
> `authMode: "oauth"` 状态，桥接将不会激活。请在环境中设置 `XAI_API_KEY`
> **或者** 像上面那样直接在配置中指定密钥。

## 配置

在 `images` 部分添加 `videoBridgeEnabled: true`：

```json
{
  "images": {
    "bridgeEnabled": true,
    "videoBridgeEnabled": true,
    "videoBridgeModel": "grok-imagine-video",
    "videoMaxRounds": 2,
    "videoTimeoutMs": 300000
  }
}
```

| 参数 | 默认值 | 描述 |
|--------|---------|-------------|
| `videoBridgeEnabled` | `false` | 总开关。必须显式启用。 |
| `videoBridgeModel` | `"grok-imagine-video"` | xAI 视频模型 ID。 |
| `videoMaxRounds` | `2` | 在强制最终响应之前，视频生成的最大轮数。 |
| `videoTimeoutMs` | `300000`（5 分钟） | 单个视频的超时时间，包括轮询。 |

## 工作原理

1. opencodex 检测到启用了 `videoBridgeEnabled: true` 的非 OpenAI 路由模型
2. 一个合成的函数工具 `video_gen` 被注入到对话中
3. 当模型调用 `video_gen` 时，opencodex 向 xAI 的 `/videos/generations` 发送任务
4. 桥接每 5-15 秒轮询一次任务状态，并发送心跳消息以防止流中断
5. 视频生成完毕后，会被下载到 artifacts 目录
6. 本地文件路径作为工具结果返回给模型

## 支持的参数

`video_gen` 工具接受：

| 参数 | 类型 | 范围 | 描述 |
|-----------|------|-------|-------------|
| `prompt` | string | 必填 | 用于生成视频的详细提示词 |
| `duration` | integer | 1-15 | 视频时长（秒） |
| `resolution` | string | `"480p"`, `"720p"` | 视频分辨率 |
| `aspect_ratio` | string | 7 种比例 | `16:9`, `9:16`, `1:1`, `4:3`, `3:4`, `3:2`, `2:3` |

## 限制

- **仅限 xAI**：视频生成仅可通过 xAI Grok Imagine Video API 使用
- **异步**：视频生成需要 30-120 秒
- **付费**：视频生成是 xAI 的付费功能（约 $0.05/秒 @480p，约 $0.07/秒 @720p）
- **一次调用一个视频**：每次 `video_gen` 调用生成一个视频
- **与图像桥接兼容**：两个桥接可以同时启用
- **网络搜索优先**：如果某个步骤激活了网络搜索 sidecar（非 `runTurn` 适配器），
  视频桥接将被跳过——它们不能同时工作。日志中会写入 `console.warn` 以进行诊断。
- **超时涵盖提交 + 轮询**：`videoTimeoutMs` 预算在任务提交前就开始计时，
  因此提交调用（60 秒）和后续轮询共享同一个截止时间。