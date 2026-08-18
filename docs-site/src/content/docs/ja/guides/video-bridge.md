---
title: 视频桥接
description: 使用 Grok Imagine Video 通过非 OpenAI 模型生成视频。
---

## 概述

视频桥接允许您通过 opencodex 路由的非 OpenAI 模型使用 xAI 的 Grok Imagine Video 生成功能。启用后，一个合成的 `video_gen` 工具会被插入到对话中。模型会像调用其他函数工具一样调用它。opencodex 会拦截该调用，将视频生成任务发送给 xAI，轮询直至完成，然后下载结果。

## 前提条件

- 一个带有 **API 密钥** 的 `xai` 提供程序条目（仅 `ocx login xai` 不够；视频桥接需要密钥认证，而非 OAuth）
- 一个作为路由提供程序的非 OpenAI 模型（例如 Anthropic Claude、Google Gemini）
- opencodex 已配置为通过非 OpenAI 提供程序进行路由

> **⚠ 需要提供程序密钥：** 仅当 `xai` 提供程序使用 API 密钥认证时，视频桥接才会激活。请将其添加到您的配置中。
>
> ```json
> {
>   "providers": {
>     "xai": { "adapter": "openai-chat", "apiKey": "xai-…", "authMode": "key" }
>   }
> }
> ```
>
> 如果您通过 `ocx login xai`（OAuth）接入，提供程序将保持 `authMode: "oauth"` 状态，桥接将不会静默启动。 **或者**，在环境中设置 `XAI_API_KEY`，或按照上述说明硬编码密钥。

## 配置

将 `videoBridgeEnabled: true` 添加到您的 `images` 配置中。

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

| 选项 | 默认值 | 描述 |
|--------|---------|-------------|
| `videoBridgeEnabled` | `false` | 总开关。必须显式启用。 |
| `videoBridgeModel` | `"grok-imagine-video"` | xAI 视频模型 ID。 |
| `videoMaxRounds` | `2` | 强制最终回答前的最大视频生成轮数。 |
| `videoTimeoutMs` | `300000` (5 分钟) | 每个视频的超时时间，包括轮询。 |

## 工作原理

1. opencodex 检测到使用 `videoBridgeEnabled: true` 的非 OpenAI 路由模型
2. 一个合成的 `video_gen` 函数工具被插入到对话中
3. 当模型调用 `video_gen` 时，opencodex 会将任务发送到 xAI 的 `/videos/generations` 接口
4. 桥接每 5-15 秒轮询一次任务状态，并发送心跳消息以保持流连接
5. 视频准备好后，会被下载到工件目录
6. 本地文件路径作为工具结果返回给模型

## 支持的参数

`video_gen` 工具接受以下参数：

| 参数 | 类型 | 范围 | 描述 |
|-----------|------|-------|-------------|
| `prompt` | 字符串 | 必需 | 详细的视频生成提示词 |
| `duration` | 整数 | 1-15 | 视频长度（秒） |
| `resolution` | 字符串 | `"480p"`, `"720p"` | 视频分辨率 |
| `aspect_ratio` | 字符串 | 7 种比例 | `16:9`, `9:16`, `1:1`, `4:3`, `3:4`, `3:2`, `2:3` |

## 限制

- **仅限 xAI**：视频生成仅可通过 xAI 的 Grok Imagine Video API 使用。
- **异步**：视频生成需要 30-120 秒
- **成本**：视频生成是 xAI 的付费功能（480p 约 $0.05/秒，720p 约 $0.07/秒）
- **每次调用生成一个视频**：每次 `video_gen` 调用生成一个视频
- **与图像桥接共存**：两个桥接可以同时启用
- **网络搜索优先级**：如果在一轮中网络搜索侧车处于活动状态（非 `runTurn` 适配器），视频桥接将被跳过。两者不能同时运行。会输出 `console.warn`，您可以在日志中检测到这一点。
- **超时涵盖提交和轮询**：`videoTimeoutMs` 预算在任务提交前开始计时，因此提交调用（60 秒）和后续轮询共享同一个截止时间。