---
title: 服务器与运行时配置
description: 监听器、远程访问、准入密钥、超时、存储、Sidecar、Shadow 调用及启动行为。
---

服务器设置控制本地代理如何监听网络、保护远程流量、管理资源，以及在 provider 请求周围启动辅助功能。

## 服务器字段

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `port` | `number` | `10100` | 代理监听的端口。 |
| `hostname?` | `string` | `"127.0.0.1"` | 绑定地址。非回环绑定需要 `OPENCODEX_API_AUTH_TOKEN`。 |
| `proxy?` | `string` | — | 出站 HTTP(S) 代理的 URL 或 `${ENV_VAR}`。仅当 `HTTP_PROXY` / `HTTPS_PROXY` 环境变量未设置时应用；回环地址始终保留在 `NO_PROXY` 中。 |
| `emptyCompletionRetry?` | `boolean` | `false` | 当 completion 不包含文本或工具调用时，显式启用一次相同的 Responses 重试。重试可能会产生费用。`OCX_EMPTY_COMPLETION_RETRY=0` 可在不修改配置的情况下禁用它；combo 和 routed-compaction 轮次被排除在外。 |
| `stallTimeoutSec?` | `number` | `300` | 在触发 `response.incomplete` 之前，无上游数据的秒数。最小值为 1。 |
| `connectTimeoutMs?` | `number` | `200000` | 单次 DNS/TCP/TLS/最终标头尝试的截止时间；它在响应体生成之前结束。 |
| `shutdownTimeoutMs?` | `number` | `5000` | 在强制中断活动轮次之前，优雅排空的截止时间。 |
| `websockets?` | `boolean` | `false` | 声明并允许客户端 WebSocket 路径的 Responses。若为 false，客户端使用 HTTP/SSE；这不会禁用规范的 ChatGPT 上游 WS 优化。 |
| `corsAllowOrigins?` | `string[]` | `[]` | 额外允许的 CORS 精确来源。回环来源始终允许。支持浏览器扩展的基于权限的来源，例如 `chrome-extension://<extension-id>`；`*` 不是通配符。Firefox 和 Safari 会重新创建扩展的 UUID（每次安装/启动浏览器时），因此当来源更改时请更新记录。 |
| `apiKeys?` | `OcxApiKey[]` | `[]` | 生成的 `ocx_…` 凭据，用于非回环绑定上的管理和数据面认证。通过仪表板管理。 |
| `storageCleanupPolicy?` | `StorageCleanupPolicy` | disabled | 清理已归档会话的选择加入策略。绝不会隐式启用。 |
| `appOwnedMemoryBudgetMb?` | `number` | `256` | 适用于可逐出的应用自有日志、缓存、blob 和续传载荷的 MiB 限制。这不是 RSS 上限。范围 64–4096。 |
| `codexAutoStart?` | `boolean` | `true` | 允许 Codex shim 在 Codex 启动前运行 `ocx ensure`。若为 false，`ensure` 变为空操作。 |
| `codexShimAutoRestore?` | `boolean` | `true` | 在 Codex 外部更新完成并替换已安装的 shim 后，恢复该 shim。通过环境变量禁用：`OPENCODEX_CODEX_SHIM_AUTO_RESTORE=0`。 |
| `syncResumeHistory?` | `boolean` | `true` | Codex App 历史记录的可逆兼容模式。原始元数据会被保留，并可通过 `ocx stop` / `ocx restore` 恢复。 |
| `shadowCallIntercept?` | `{ enabled?: boolean; model?: string; sourceModels?: string[] }` | off | 将识别出的 Codex 辅助/影子调用重定向到选定的低工作量模型。Source-prefix 默认为 `gpt-5.6-luna`；0.144.x 及更早版本的客户端使用 `gpt-5.4-mini`，可通过 `sourceModels` 恢复。 |
| `webSearchSidecar?` | `OcxWebSearchSidecarConfig` | on when usable | Web 搜索 sidecar 的设置。 |
| `visionSidecar?` | `OcxVisionSidecarConfig` | on when usable | 图像描述 sidecar 的设置。 |
| `images?` | `OcxImagesConfig` | automatic OpenAI selection | 用于 Codex `image_gen` 的独立 Images 中继设置。 |

如果较旧的开发版本在备份出现之前更改了元数据恢复历史，请执行 `ocx recover-history --legacy-openai` 以强制恢复 native-provider 历史。

## 远程访问

默认情况下，`127.0.0.1` 绑定仅可在回环上访问。非回环地址（例如 `0.0.0.0`）需要对 `/api/*` 和数据面进行令牌认证。在启动前导出令牌：

```bash
export OPENCODEX_API_AUTH_TOKEN="your-secret-token"
ocx start
```

如果没有此变量，代理将拒绝在远程绑定上启动。对于后台服务，请在 `ocx service install` 之前导出它，以便 launchd、systemd 或任务计划程序获取该值。然后客户端必须发送：

```text
x-opencodex-api-key: your-secret-token
```

| 端点 | `Authorization: Bearer` | `x-opencodex-api-key` | `x-api-key` |
| --- | --- | --- | --- |
| `/v1/responses` | 不接受 | **必需** | 不接受 |
| `/v1/chat/completions` | 不接受 | **必需** | 不接受 |
| `/v1/messages` | 接受 | 接受 | 接受 |
| `/v1/messages/count_tokens` | 接受 | 接受 | 接受 |
| `/v1/models` | 接受 | 接受 | 接受 |

Responses 和 Chat Completions 为可能的 Codex Direct 透传保留了 `Authorization`，因此那里只接受专用的准入标头。仪表板中生成的 `apiKeys` 可以在启动后替换环境令牌；候选比较以恒定时间执行。

Messages 和 `count_tokens` 为了路由客户端的兼容性，仍然接受所有三种准入形式。但在非回环绑定上，原生 Anthropic 透传仅通过 `x-opencodex-api-key` 接受代理准入，而将 `Authorization` 和 `x-api-key` 保留给 Anthropic 凭据。代理准入密钥会在转发前从这些 provider 标头中删除。

:::caution[局域网暴露]
绑定到 `0.0.0.0` 会将代理及对已配置提供商的访问开放给整个本地网络。请仅在受信任的网络中使用，并配合强令牌。
:::

### SSH 端口转发

对于远程使用，远程绑定并非必需。保持回环并转发它：

```bash
ssh -L 20100:localhost:10100 you@remote
```

本地端口可以是任意值。如果请求中的主机解析为 `localhost`、`127.0.0.1` 或 `::1`，则无论端口如何，请求都保持回环，因此 `http://localhost:20100/v1` 可以工作。将此基础 URL 提供给客户端；`ocx` 本身仍仅将标准本地地址 `127.0.0.1` 写入托管客户端配置。

提供商的 OAuth 回调监听在固定的远程端口上。请在远程机器上登录，或也转发该端口：

```bash
ssh -L 20100:localhost:10100 -L 1455:localhost:1455 you@remote
```

:::caution[转发的回环不进行身份验证]
普通的 `ssh -L` 监听在您的本地回环上，对于默认不需要认证的绑定是安全的。不要使用 `ssh -g -L`、广泛的容器发布或任何将客户端侧开放到 `0.0.0.0` 的转发模式。如有疑问，请明确指定 `ssh -L 127.0.0.1:20100:localhost:10100`。
:::

## 存储清理

`storageCleanupPolicy` 默认禁用。启用后，它会在 `startup`、`daily`、`weekly` 或 `manual` 时运行，前提是归档卷超过 `trigger.archivedBytesOver`。然后它会选择最旧的归档，直到达到 `target.reduceToBytes` 或 `target.removeOldestPercent`。`mode` 默认为 `quarantine`；`permanent` 仅用作明确的破坏性选项。策略会存储 `lastRun` 和 `nextRun`。可在存储页面或通过 `GET`/`PUT /api/storage/cleanup-policy` 进行配置；手动运行通过 `POST /api/storage/cleanup-policy/run` 执行。

## Claude Code (`claudeCode`)

这些设置管理 `/v1/messages`、`/v1/messages/count_tokens`、`ocx claude` 启动器以及仪表板中的 Claude 页面。

| 键 | 类型 | 默认值 | 描述 |
| --- | --- | --- | --- |
| `claudeCode.bodyStallSec?` | `number` | `90` | 在 native-passthrough 模式下，响应体空闲预算（秒），即读取等待数据的时间；这不是总时长限制。最小值为 1；恰好为 `0` 则禁用。 |
| `claudeCode.bodyMaxBytes?` | `number` | `67108864` | native-passthrough 模式下流式和缓冲响应的累计主体限制。恰好为 `0` 则禁用。 |
| `claudeCode.authMode?` | `"proxy" \| "subscription"` | auto | 启动器如何管理 `ANTHROPIC_AUTH_TOKEN`。自动模式会在每次启动时重新确定认证；显式设置的值不会被覆盖。 |
| `claudeCode.authModeMigratedAt?` | `string` | unset | 内部一次性迁移标记。请勿手动设置。 |
| `claudeCode.subagentEffort?` | `"low" \| "medium" \| "high" \| "xhigh" \| "max"` | inherit | 写入生成的 `~/.claude/agents/ocx-*.md` 的工作量；这与 Codex 指导和代理上限是分开的。要重新生成文件，请通过 `ocx claude` 重新启动。 |

自动认证模式会选择 subscription（如果找到已保存的 Claude 认证），proxy（如果没有认证），以及 subscription 并附带警告（如果无法明确检测）。请参阅 [Claude Code 认证模式](/guides/claude-code/#auth-mode)。

## Shadow 调用

Codex 使用小型辅助模型来处理标题和提交信息等任务。启用 `shadowCallIntercept` 可将识别出的 `sourceModels` 重定向到另一个已配置的模型。替代模型以低工作量运行。仅当客户端使用其他辅助 ID 时才设置 `sourceModels`。

```json
{
  "shadowCallIntercept": {
    "enabled": true,
    "model": "gpt-5.5",
    "sourceModels": ["gpt-5.6-luna"]
  }
}
```

## Sidecar

### `images` (`OcxImagesConfig`)

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `provider?` | `string` | automatic OpenAI selection | 用于 `/v1/images/generations` 和 `/v1/images/edits` 的显式自定义 API 密钥提供商 `openai-responses`。拒绝 registry 管理的 ID。 |
| `timeoutMs?` | `number` | `300000` | 单个独立 Images 请求的总超时时间。 |

如果提供商缺失、被禁用、不兼容或没有可用密钥，则显式选择会以错误结束；这里无法回退到其他付费上游。端点必须实现 Codex 期望的 OpenAI Images API 路径和响应格式。

### `webSearchSidecar` (`OcxWebSearchSidecarConfig`)

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `enabled?` | `boolean` | on when usable | 主开关。 |
| `backend?` | `"openai" \| "anthropic"` | auto | 显式选择优先；否则，可用的已存储 Anthropic OAuth 选择 `anthropic`，然后是 `openai`。 |
| `model?` | `string` | backend-dependent | 对于 OpenAI 为 `gpt-5.6-luna`，对于 Anthropic 为 `claude-sonnet-5`。旧的显式 `gpt-5.4-mini` 会在启动时迁移。 |
| `reasoning?` | `string` | `low` | Sidecar 的工作量。带有 Web 搜索的 `minimal` 值会被拒绝。 |
| `maxSearchesPerTurn?` | `number` | `3` | 主模型单轮允许的实际搜索次数。 |
| `routedModelStallTimeoutMs?` | `number` | `200000` | 仅限配置文件的 routed-model 原始主体空闲截止时间。整数 1–2147483647；每个非空块都会重置计时器。 |
| `timeoutMs?` | `number` | `60000` | 单个托管搜索请求的截止时间。 |

OpenAI 后端需要登录 ChatGPT 并启用 ChatGPT `forward` 提供商。使用 Claude 凭据的路由重放会将主 ChatGPT 的认证注入内部请求。Anthropic 后端使用来自已启用 Anthropic OAuth 提供商的活动存储凭据。显式选择的 Anthropic 后端在没有可用账户时会以错误结束，并且不会回退到其他后端。Anthropic 执行器使用原生工具 `web_search_20250305`。

搜索受四个时钟限制：基本 `stallTimeoutSec`、`connectTimeoutMs`、routed-model 的不活动超时和托管搜索超时。桥接的有效看门狗等于这些值的最大值加上 30 秒。Routed stall 超时是针对空闲的保护，而不是总生成截止时间。

### `visionSidecar` (`OcxVisionSidecarConfig`)

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `enabled?` | `boolean` | on when usable | 图像描述的主开关。 |
| `backend?` | `"openai" \| "anthropic"` | auto | 与 Web 搜索相同的显式优先/Anthropic 凭据感知选择逻辑。 |
| `model?` | `string` | backend-dependent | 对于 OpenAI 为 `gpt-5.4-mini`，对于 Anthropic 为 `claude-sonnet-5`。 |
| `reasoning?` | `"low" \| "medium" \| "high" \| "xhigh" \| "max"` | `"low"` | OpenAI Responses 的推理级别。Anthropic 会忽略它。 |
| `maxDescriptionsPerTurn?` | `number` | `8` | 单个主轮次中新的描述缓存未命中的最大次数。`0` 禁用调用；无效值返回默认值。 |
| `timeoutMs?` | `number` | `45000` | Sidecar 请求的超时时间。整数 1–2147483647。 |

支持的级别取决于上游提供商的能力以及所选模型声明的推理阶梯。Vision 仅对发送到其提供商 `noVisionModels` 列表中模型的图像启用。OpenAI 的登录/转发要求与搜索相同；显式 Anthropic 在没有工作凭据时会失败。成功的 `data:` 描述使用有限的缓存，其键包含后端、模型、细节、图像字节和规范化消息上下文；OpenAI 的键额外包含推理工作量（Anthropic 的键则不包含）。单轮内的缓存命中和重复项不消耗限制。远程 `https:` 图像以及空的和不成功的描述不会被缓存。

Anthropic OAuth sidecar 会重用 opencodex 中已有的 Claude Code OAuth 指纹。使用前，请在目标账户和预期负载上运行浸泡测试。