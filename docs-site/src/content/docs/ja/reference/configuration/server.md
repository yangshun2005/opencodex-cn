---
title: 服务器与运行时配置
description: 监听器、远程访问、准入密钥、超时、存储、边车、影子调用以及启动行为。
---

服务器配置控制本地代理的监听方式、远程流量的保护方式、资源的管理方式，以及针对提供商请求的辅助功能的执行方式。

## 服务器字段

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `port` | `number` | `10100` | 代理监听端口。 |
| `hostname?` | `string` | `"127.0.0.1"` | 绑定地址。非回环绑定需要 `OPENCODEX_API_AUTH_TOKEN`。 |
| `proxy?` | `string` | — | 出站 HTTP(S) 代理 URL 或 `${ENV_VAR}`。仅当这些变量未设置时，才应用于 `HTTP_PROXY` / `HTTPS_PROXY`。回环地址保留在 `NO_PROXY` 中。 |
| `emptyCompletionRetry?` | `boolean` | `false` | 显式启用对既无文本也无工具调用的 Responses 完成，在同一请求中重试一次。重试可能会产生费用。可通过 `OCX_EMPTY_COMPLETION_RETRY=0` 在不更改配置的情况下禁用。combo 和 routed-compaction turn 不适用。 |
| `stallTimeoutSec?` | `number` | `300` | 在 `response.incomplete` 之前，上游无数据的秒数。最小值为 1。 |
| `connectTimeoutMs?` | `number` | `200000` | 每次尝试的 DNS/TCP/TLS/最终标头的截止时间。在生成主体之前结束。 |
| `shutdownTimeoutMs?` | `number` | `5000` | 在活动 turn 被中止之前的正常排空截止时间。 |
| `websockets?` | `boolean` | `false` | 通告并允许面向客户端的 Responses WebSocket 路径。如果为 false，客户端将使用 HTTP/SSE，但不会禁用适用的规范 ChatGPT 上游 WS 优化。 |
| `corsAllowOrigins?` | `string[]` | `[]` | 额外的精确 CORS 来源。始终允许回环来源。支持基于权限的浏览器扩展来源，例如 `chrome-extension://<extension-id>`，`*` 不是通配符。Firefox 和 Safari 会（在每次安装/浏览器启动时）重新生成扩展 UUID，因此如果来源更改，请更新条目。 |
| `apiKeys?` | `OcxApiKey[]` | `[]` | 生成的 `ocx_…` 凭据，用于非回环绑定上的管理和数据平面认证。在仪表板中管理。 |
| `storageCleanupPolicy?` | `StorageCleanupPolicy` | 禁用 | 选择加入已归档会话的清理策略。绝不会隐式启用。 |
| `appOwnedMemoryBudgetMb?` | `number` | `256` | 可驱逐的应用自有日志、缓存、BLOB 和延续负载的 MiB 上限。范围 64 到 4096。不是 RSS 上限。 |
| `codexAutoStart?` | `boolean` | `true` | 在启动 Codex 之前，让 Codex 模拟器运行 `ocx ensure`。指定 false 可保证不执行任何操作。 |
| `codexShimAutoRestore?` | `boolean` | `true` | 在已完成的 Codex 外部更新安装的模拟器被替换后，恢复已安装的模拟器。环境退出方式：`OPENCODEX_CODEX_SHIM_AUTO_RESTORE=0`。 |
| `syncResumeHistory?` | `boolean` | `true` | 可以恢复 Codex App 历史记录的兼容性。原始元数据由 `ocx stop` / `ocx restore` 备份和恢复。 |
| `shadowCallIntercept?` | `{ enabled?: boolean; model?: string; sourceModels?: string[] }` | 关闭 | 将识别到的 Codex 辅助/影子调用重定向到选定的模型，以降低工作量。默认源前缀为 `gpt-5.6-luna`。0.144.x 及更早版本的客户端使用 `gpt-5.4-mini`，可通过 `sourceModels` 恢复。 |
| `webSearchSidecar?` | `OcxWebSearchSidecarConfig` | 可用时开启 | Web 搜索边车选项。 |
| `visionSidecar?` | `OcxVisionSidecarConfig` | 可用时开启 | 图像描述边车选项。 |
| `images?` | `OcxImagesConfig` | OpenAI 自动选择 | Codex `image_gen` 的独立图像中继选项。 |

如果在备份支持存在之前，旧开发版本修改了恢复历史元数据，请运行 `ocx recover-history --legacy-openai` 以强制恢复原生提供商。

## 远程访问

默认的 `127.0.0.1` 绑定仅限回环。非回环地址（如 `0.0.0.0`）需要在 `/api/*` 和数据平面上都进行令牌认证。在启动前导出令牌。

```bash
export OPENCODEX_API_AUTH_TOKEN="your-secret-token"
ocx start
```

如果没有此变量，代理将拒绝远程绑定。对于后台服务，请在 `ocx service install` 之前导出，以便 launchd、systemd 或任务计划程序能够接收它。客户端必须发送：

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

对于响应和聊天补全，`Authorization` 保留用于可能的 Codex Direct 直通，因此那里只接受专用的准入标头。仪表板中生成的 `apiKeys` 可能在启动后替换环境令牌。候选值以恒定时间进行比较。

Messages 和 `count_tokens` 为了与路由客户端兼容，继续接受三种准入格式。
但是，对于非回环绑定的原生 Anthropic 直通，代理准入仅使用
`x-opencodex-api-key`，而 `Authorization` 和 `x-api-key` 保留用于 Anthropic 凭据。
这些提供商标头中的代理准入密钥会在转发前被删除。

:::caution[LAN 暴露]
`0.0.0.0` 绑定会将代理和已配置提供商暴露给 LAN。仅在具有强令牌的可信网络上使用。
:::

### SSH 端口转发

远程使用不需要远程绑定。保持回环并转发。

```bash
ssh -L 20100:localhost:10100 you@remote
```

任何本地端口都可以。解析为 `localhost`、`127.0.0.1` 或 `::1` 的主机的请求，无论端口如何，都保持为回环，因此 `http://localhost:20100/v1` 可以工作。将该基础 URL 设置到客户端。`ocx` 仅将默认的本地 `127.0.0.1` 地址写入受管客户端配置。

提供商 OAuth 回调在固定的远程端口上监听。登录远程机器或同时转发该端口。

```bash
ssh -L 20100:localhost:10100 -L 1455:localhost:1455 you@remote
```

:::caution[转发的回环未认证]
普通的 `ssh -L` 在本地回环上监听，对于默认的未认证绑定是安全的。不要使用 `ssh -g -L`、宽泛的容器端口发布，或在 `0.0.0.0` 上暴露客户端侧的转发模式。如果不确定，请显式绑定 `ssh -L 127.0.0.1:20100:localhost:10100`。
:::

## 存储清理

`storageCleanupPolicy` 默认禁用。启用后，当归档字节数超过 `trigger.archivedBytesOver` 时，将在 `startup`、`daily`、`weekly` 或 `manual` 时运行。选择最旧的归档，目标是 `target.reduceToBytes` 或 `target.removeOldestPercent` 之一。`mode` 默认为 `quarantine`。`permanent` 仅用作明确的破坏性选择。策略维护 `lastRun` 和 `nextRun`。在 [存储] 页面或通过 `GET`/`PUT /api/storage/cleanup-policy` 进行配置。使用 `POST /api/storage/cleanup-policy/run` 触发手动运行。

## Claude Code (`claudeCode`)

这些设置控制 `/v1/messages`、`/v1/messages/count_tokens`、`ocx claude` 启动器以及 Claude 仪表板页面。

| 键 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `claudeCode.bodyStallSec?` | `number` | `90` | 读取挂起时原生直通主体的非活动预算（秒）。最小值为 1。恰好为 `0` 则禁用。 |
| `claudeCode.bodyMaxBytes?` | `number` | `67108864` | 流式和缓冲响应的累积原生直通主体上限。恰好为 `0` 则禁用。 |
| `claudeCode.authMode?` | `"proxy" \| "subscription"` | 自动 | 启动时如何处理 `ANTHROPIC_AUTH_TOKEN`。每次启动时自动检测认证。显式值绝不会被覆盖。 |
| `claudeCode.authModeMigratedAt?` | `string` | 未设置 | 内部的一次性升级标记。请勿手动设置。 |
| `claudeCode.subagentEffort?` | `"low" \| "medium" \| "high" \| "xhigh" \| "max"` | 继承 | 写入生成的 `~/.claude/agents/ocx-*.md` 的工作量。与 Codex 的指导和代理上限分开。通过 `ocx claude` 重新启动以重新生成。 |

自动认证时，如果找到已保存的 Claude 认证，则选择订阅；如果未找到，则选择代理；如果检测不确定，则选择订阅并发出警告。请参阅 [Claude Code 认证模式](/guides/claude-code/#auth-mode)。

## 影子调用

Codex 对标题或提交消息等任务使用小型辅助模型。启用 `shadowCallIntercept` 可将识别的源模型前缀重定向到另一个已配置的模型。交换工作以较低的工作量执行。仅当客户端使用不同的辅助 ID 时才设置 `sourceModels`。

```json
{
  "shadowCallIntercept": {
    "enabled": true,
    "model": "gpt-5.5",
    "sourceModels": ["gpt-5.6-luna"]
  }
}
```

## 边车

### `images` (`OcxImagesConfig`)

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `provider?` | `string` | OpenAI 自动选择 | `/v1/images/generations` 和 `/v1/images/edits` 的显式自定义 API 密钥 `openai-responses` 提供商。拒绝注册表中管理的 ID。 |
| `timeoutMs?` | `number` | `300000` | 单个独立图像请求的整个请求超时。 |

如果提供商未找到、被禁用、不兼容或没有可用密钥，显式选择将失败并关闭。不会回退到其他付费上游。端点必须实现 Codex 期望的 OpenAI Images API 路径和响应形状。

### `webSearchSidecar` (`OcxWebSearchSidecarConfig`)

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `enabled?` | `boolean` | 可用时开启 | 主开关。 |
| `backend?` | `"openai" \| "anthropic"` | 自动 | 显式优先。否则，可用的已保存 Anthropic OAuth 选择 `anthropic`，然后选择 `openai`。 |
| `model?` | `string` | 依赖后端 | OpenAI 为 `gpt-5.6-luna`，Anthropic 为 `claude-sonnet-5`。传统的显式 `gpt-5.4-mini` 会在启动时迁移。 |
| `reasoning?` | `string` | `low` | 边车的工作量。`minimal` 会被 Web 搜索拒绝。 |
| `maxSearchesPerTurn?` | `number` | `3` | 每个主模型 turn 允许的实际搜索次数。 |
| `routedModelStallTimeoutMs?` | `number` | `200000` | 仅配置文件的路由模型原始主体的非活动截止时间。整数 1 到 2147483647。任何非空块都会重置。 |
| `timeoutMs?` | `number` | `60000` | 单个托管搜索的截止时间。 |

OpenAI 后端需要 ChatGPT 登录和有效的 ChatGPT `forward` 提供商。Claude 入站路由重放会将主 ChatGPT 认证插入内部请求。Anthropic 后端使用来自有效 Anthropic OAuth 提供商的主动保存的凭据。如果没有可用账户，显式选择的 Anthropic 后端将失败并关闭，不会回退。Anthropic 执行器使用原生的 `web_search_20250305` 工具。

搜索由四个时钟控制（基础 `stallTimeoutSec`、`connectTimeoutMs`、路由模型的非活动状态、托管搜索的超时）。有效的桥接看门狗为最大值加 30 秒。路由停滞是非活动保护，不是总生成截止时间。

### `visionSidecar` (`OcxVisionSidecarConfig`)

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `enabled?` | `boolean` | 可用时开启 | 主图像和描述开关。 |
| `backend?` | `"openai" \| "anthropic"` | 自动 | 与 Web 搜索相同，显式优先，感知人工凭据的选择。 |
| `model?` | `string` | 依赖后端 | OpenAI 为 `gpt-5.4-mini`，Anthropic 为 `claude-sonnet-5`。 |
| `reasoning?` | `"low" \| "medium" \| "high" \| "xhigh" \| "max"` | `"low"` | OpenAI Responses 的推理负载。Anthropic 忽略。 |
| `maxDescriptionsPerTurn?` | `number` | `8` | 每个主 turn 允许的新描述缓存未命中次数。`0` 禁用调用。无效值使用默认值。 |
| `timeoutMs?` | `number` | `45000` | 边车获取超时。整数 1–2147483647。 |

相应级别受上游提供商能力和所选模型公布的推理阶梯限制。Vision 仅对发送到提供商 `noVisionModels` 中模型的图像激活。OpenAI 具有与搜索相同的登录/转发要求。显式选择的 Anthropic 在没有可用凭据时会失败。成功的 `data:` 描述使用以后端、模型、细节、图像字节和规范化消息上下文为键的边界缓存。OpenAI 的键还包括推理负载（Anthropic 的键不包括）。命中与同 turn 重复不消耗限制。远程 `https:` 图像和失败的描述或空描述不会被缓存。

Anthropic OAuth 边车重用 opencodex 现有的 Claude Code OAuth 指纹。对目标账户和工作负载进行浸泡测试。