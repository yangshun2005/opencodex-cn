---
title: 提供商
description: opencodex 与 LLM 提供商进行身份验证和通信的所有方式 — OAuth、API 密钥、ChatGPT 转发和本地服务器。
---

**提供商** 是一个上游 LLM 端点及其连接方式：适配器、基础 URL、身份验证模式和可选的模型列表。提供商位于 `~/.opencodex/config.json` 的 `providers` 部分。

## OpenAI 账户模式

| 提供商 ID | 用途 | 凭据/账户规则 |
| --- | --- | --- |
| `openai` | Codex 登录 | 池（默认）选择主要账户和已添加账户；直接模式仅使用调用方当前的登录/主要登录。 |
| `openai-apikey` | OpenAI API | 仅使用已配置的 API 密钥/密钥池；从不读取 Codex 账户。 |

在提供商页面使用带有池/直接选项的“裸”`gpt-5.6-sol`，或使用 `openai-apikey/gpt-5.6-sol` 进行 API 调用。凭据路由之间没有端到端回退。API 路由发布元数据：上下文 922,000 / 最大输入令牌 922,000。其虚拟 ID `sol-pro`、`terra-pro` 和 `luna-pro` 保留所选的公共身份，而实际请求使用基础模型加上 `reasoning.mode: "pro"`。

如果内置的 `openai` 提供商缺失或已禁用，可以从面板的账户选择和 Codex 认证页面恢复：缺失的条目从规范预设创建，禁用的规范条目在不替换已保存模式和模型设置的情况下启用，而非规范的 `openai` 条目则无法通过此路径恢复。

### 提供商概览中的池容量

对于池模式下的 Codex 登录，提供商概览显示整个池的已用容量估算值，而非任意账户的指标。同一行显示当前活动账户的原始配额百分比，因此可以将池估算值与将用于下一个请求的账户状态区分开来。

当重置信息可用时，概览会显示下次重置时间以及届时将恢复的池容量。**覆盖不完整** 表示某些账户无法安全地包含在估算中，例如由于计划或配额未知、读数过期、账户暂停或需要重新认证。

**窗口覆盖部分** 警告表示某些包含的账户仅报告了部分显示的配额窗口的数据。概览保持窗口分离，将每个受影响的窗口标记为不完整，并且不将缺失值计为该窗口中的使用量。

此估算仅用于显示。它不会更改账户选择、会话绑定、自动切换、冷却或其他路由决策。各个账户的状态和路由设置详见 [Codex Auth 账户池](/zh/guides/web-dashboard/#codex-auth-and-account-pools) 部分。

提供的 v1 配置会自动迁移到标记 2 和单行选项支持。原始配置会保存一次到 `~/.opencodex/config.json.pre-openai-tiers-v2.bak`；可以使用命令 `cp ~/.opencodex/config.json.pre-openai-tiers-v2.bak ~/.opencodex/config.json` 恢复。

## 身份验证模式

提供商配置接受三个 `authMode` 值（默认值为 `key`）。内置注册表还会单独标记本地预设；它们通常既没有 `authMode` 也没有 `apiKey`。

| `authMode` | 身份验证方式 | 使用者 |
| --- | --- | --- |
| `key` | 发送您的 API 密钥（`Authorization: Bearer …` 或根据适配器使用 `x-api-key` / `api-key`）。密钥可以是字面量或 `${ENV_VAR}` 形式的引用。 | 大多数提供商。 |
| `forward` | 将 **传入的 Codex 身份验证头** 原封不动地传递给提供商 — 不存储密钥。这是 ChatGPT 登录的直通模式。 | OpenAI（`openai-responses` 适配器）。 |
| `oauth` | 获取已保存的 OAuth 访问令牌（在过期前自动刷新）并将其用作 bearer 密钥。 | xAI、Anthropic、Kimi、Kiro、Google Antigravity、Cursor、Command Code、GitHub Copilot、Nous Portal。 |

同一密钥上的 429 重试（[`retryOn429`](/zh/reference/configuration/)）仅适用于 API 密钥提供商（`authMode: "key"`）。OAuth、转发和本地预设被排除在外 — 它们的凭据不能在同一令牌上重发，而本地运行时没有远程密钥。这是选择加入：如果未设置选项，则功能关闭；存在对象则启用，除非 `enabled: false`。

## 1. 通过 ChatGPT 登录（转发 / 直通）

`openai` 提供商 **不需要 API 密钥**。直接模式转发您现有 `codex login` 的凭据；池模式首先选择主要或已添加的 Codex 账户，然后使用相同的后端：

```json
{
  "openai": {
    "adapter": "openai-responses",
    "baseUrl": "https://chatgpt.com/backend-api/codex",
    "authMode": "forward"
  }
}
```

仅转发一组受限的标头（`FORWARD_HEADERS`：authorization、ChatGPT 账户 ID、OpenAI beta/originator/session — 参见 [适配器](/zh/reference/adapters/)）。此路径还为 [网络搜索和视觉 sidecar](/zh/guides/sidecars/) 提供支持。

ChatGPT 直通目录还包含“裸”GPT-5.6 Sol/Terra/Luna 别名（`gpt-5.6-sol`、`gpt-5.6-terra`、`gpt-5.6-luna`），适用于有权访问这些模型的账户。

## 2. 账户登录（OAuth）

八个提供商预设使用 OAuth 登录 — 加上通过实验性非官方 device flow 桥接的 GitHub Copilot。opencodex 将其凭据存储在 `~/.opencodex/auth.json` 中并自动刷新。登录 CLI 也接受 `chatgpt`：此命令获取 ChatGPT 凭据并同时在 `forward` 模式下创建提供商条目。

```bash
ocx login xai          # xAI Grok
ocx login anthropic    # Anthropic Claude (Pro/Max)
ocx login kimi         # Moonshot Kimi
ocx login nous         # Nous Portal (device grant; 免费 + 付费模型)
ocx login kiro         # 导入 kiro-cli 凭据（回退到令牌）
ocx login google-antigravity
ocx login cursor       # 单独的 Cursor PKCE 登录
ocx login command-code # 浏览器 OAuth Command Code（或导入 ~/.commandcode/auth.json）
ocx login github-copilot  # GitHub device flow → Copilot 令牌 (Copilot Pro/Business)
ocx login chatgpt      # 单独的 ChatGPT OAuth 登录
ocx logout <provider>
```

| 提供商 | 适配器 | 基础 URL | 备注 |
| --- | --- | --- | --- |
| `xai` | `openai-chat` | `https://api.x.ai/v1` | Grok 目录实时加载；默认回退为 `grok-4.5`。 |
| `anthropic` | `anthropic` | `https://api.anthropic.com` | Claude 模型；当前模型列表从 `/v1/models` 加载。 |
| `kimi` | `openai-chat` | `https://api.kimi.com/coding/v1` | Kimi K2.7/K2.6/K2.5 编码模型。 |
| `nous` | `openai-chat` | `https://inference-api.nousresearch.com/v1` | Nous Research 订阅网关（与 Hermes Agent 使用的后端相同）。通过 `portal.nousresearch.com` 的 device grant 登录；访问令牌是每个推理请求的 JWT。混合目录包含付费 + `:free` 模型（`tencent/hy3:free`、`stepfun/step-3.7-flash:free`、…），根据授权账户实时发现。刷新令牌是一次性的，每次刷新时轮换。 |
| `kiro` | `kiro` | `https://runtime.us-east-1.kiro.dev` | 首次登录在安装 Kiro CLI 后导入现有会话（Unix：`curl -fsSL https://cli.kiro.dev/install` &#124; `bash`；Windows PowerShell：`irm 'https://cli.kiro.dev/install.ps1'` &#124; `iex`；然后运行 `kiro-cli login`）。**添加账户** 会退出 `kiro-cli`，启动新的浏览器登录，切换 `kiro-cli` 自身的账户，并为每个账户单独保存配置文件元数据。现有的 OpenCodex 账户会保留；如果取消或失败，将恢复之前的 `kiro-cli` 会话。 |
| `google-antigravity` | `google` | `https://daily-cloudcode-pa.googleapis.com` | 基于 Cloud Code Assist 协议的 Google OAuth。实时发现使用经过身份验证的 CCA 端点 `v1internal:fetchAvailableModels`，并且仅发布当前账户可用的 agent 模型；支持的目录仍作为后备选项。 |
| `cursor` | `cursor` | `https://api2.cursor.sh` | 实验性 PKCE 登录、实时 HTTP/2 传输和按账户过滤的模型发现。 |
| `github-copilot` | `openai-chat` | `https://api.githubcopilot.com` | 实验性。GitHub device flow + `copilot_internal` 交换（VS Code OAuth 客户端）。需要有效的 Copilot 订阅；这不是官方的第三方 API。 |

在 Nous 刷新出现终端故障后，运行 `ocx login nous` 以重新进行身份验证。

对于 Kimi 编码计划的规范预设（通过 `kimi` 账户和 `kimi-code` API 密钥登录），opencodex 仅在 Chat Completions 请求中传递调用方提供的稳定 `prompt_cache_key`，并且从不自行创建。Kimi 文档要求稳定的会话/任务密钥以提高 Code Plan 缓存命中率；没有密钥的请求将保持无密钥状态。如果启用的提供商拒绝该字段，opencodex 不会为重试而删除它，也不会修改已保存的配置。对于其他提供商，默认拒绝。

OAuth 也可以从 [Web 仪表板](/zh/guides/web-dashboard/) 启动。

### 多个 OAuth 账户

凭据包含稳定账户 ID 或电子邮件的 OAuth 提供商可以存储多个登录。提供商页面在下拉列表中显示这些账户，允许添加另一个账户，并切换活动账户而无需退出其他账户。在正常登录期间，没有标识符的 Kimi 凭据会替换活动槽位；显式的 **添加账户** 操作会保留之前的槽位并激活一个单独的新槽位。Kiro 账户按配置文件 ARN 保存。`chatgpt` 始终占用一个槽位，因为 Codex 账户池有单独的注册表。令牌保留在 `~/.opencodex/auth.json` 中；`/api/oauth/accounts` 仅返回掩码元数据。

### 导入 Cockpit Tools Antigravity

在 v1 中，OpenCodex 仅为 `google-antigravity` 提供商导入 **Cockpit Tools Antigravity** JSON 导出。在 Providers 面板中该提供商的“账户”选项卡下，选择本地 JSON 文件。面板不显示文件内容或凭据值：它仅输出导入、更新、错误和不支持的记录数。v1 不支持其他 Cockpit 提供商。

CLI 仅接受来自文件或 stdin 的导出 — 不要将其粘贴到命令参数中：

```bash
ocx account import google-antigravity --format cockpit-tools --file <path> [--json]
cat accounts.json | ocx account import google-antigravity --format cockpit-tools --stdin [--json]
```

内联 JSON 和多余的位置参数将被拒绝。将导出的文件保密，并在导入后删除或保护它们。

### 导入 Kiro 凭据

Kiro 登录需要 Kiro CLI：在 Unix 中使用 `curl -fsSL https://cli.kiro.dev/install | bash` 安装，在 Windows PowerShell 中使用 `irm 'https://cli.kiro.dev/install.ps1' | iex`，然后先运行 `kiro-cli login`。如果没有 `kiro-cli` 会话，`ocx login kiro` 将使用粘贴的访问令牌或 `KIRO_ACCESS_TOKEN` 环境变量。

常规的 `ocx login kiro` 导入以只读方式打开 SQLite 数据库，并且不会修改数据库、WAL 或 SHM。

- `KIROCLI_DB_PATH` 选择非标准的 Kiro CLI SQLite 数据库；指定的数据库必须已存在。
- `KIROCLI_TOKEN_KEY` 在找到多个不明确的令牌行时选择确切的 `auth_kv` 字符串键。如果没有选择，登录将失败，而不是尝试猜测行。

导入的凭据保存在 `~/.opencodex/auth.json` 中。**添加账户** 回滚是一个单独的操作：恢复先前快照时，它会替换数据库并删除当前的 WAL、SHM 和 journal sidecar 文件。

由于回滚仅在存在快照时可用，**添加账户** 将在以下情况下拒绝退出 `kiro-cli`：会话存储存在但无法捕获（文件不可读、模式不匹配、令牌选择不明确）、`KIROCLI_DB_PATH` / `KIRO_CLI_DB_FILE` 将导入定向到非活动 CLI 存储，或者 CLI 主数据库中没有可识别的令牌行。修复或删除 `kiro-cli` 常规数据路径中的损坏数据库，移除仅用于导入的选择器，然后重试。这不影响没有现有 `kiro-cli` 会话的机器。

## 3. API 密钥目录

opencodex 附带 79 个内置预设：67 个基于密钥，八个 OAuth，三个本地，一个默认的 ChatGPT 转发预设。仪表板中的 **添加提供商** 选择器打开提供商的密钥发放页面，验证密钥并保存；验证因提供商而异。最显著的条目：

**ClinePass** 使用 Cline API 密钥连接到 [官方订阅目录](https://docs.cline.bot/getting-started/clinepass) 和 [Chat Completions 端点](https://docs.cline.bot/api/chat-completions)。运营商是 Cline Bot Inc.，在 [Cline 条款](https://cline.bot/tos) 中指定。`cline-pass/cline-pass/kimi-k3` 形式的路由是有意为之：第一部分选择 opencodex 提供商，而完整的 slug `cline-pass/kimi-k3` 被发送到上游。使用量计入账户范围的滚动 5 小时、每周和每月限制。2026-08-13 的实时 API 检查确认所有静态 ClinePass 模型在网关输入处接受 `low`、`medium`、`high`、`xhigh` 和 `max`。opencodex 按原样保留请求的层级；针对特定后端的规范化仍是 ClinePass 的责任。

**Cline** 使用相同的密钥和端点，按使用量付费，可访问 100 多个模型（ID 为 OpenRouter 格式，例如 `anthropic/claude-sonnet-4-6`）。Cline 的促销免费模型仅在 Cline IDE/CLI 中可用，而非通过 API；`minimax/minimax-m2.5` 被记录为通过 API 进行实验的免费模型。

| 提供商 | 基础 URL |
| --- | --- |
| **OpenAI (API 密钥)** | `https://api.openai.com/v1` |
| **Anthropic (API 密钥)** | `https://api.anthropic.com` |
| **OpenRouter** | `https://openrouter.ai/api/v1` |
| **Cline** | `https://api.cline.bot/api/v1` |
| **ClinePass** | `https://api.cline.bot/api/v1` |
| **Ollama Cloud** | `https://ollama.com/v1` |
| Google Gemini · Google Vertex AI | `https://generativelanguage.googleapis.com` · `https://aiplatform.googleapis.com` |
| Azure OpenAI | `https://{resource}.openai.azure.com/openai` |
| Umans AI · Neuralwatt | `https://api.code.umans.ai` · `https://api.neuralwatt.com/v1` |
| Mistral | `https://api.mistral.ai/v1` |
| MiniMax · MiniMax (中国) | `https://api.minimax.io/v1` · `https://api.minimaxi.com/v1` |
| DeepSeek | `https://api.deepseek.com` |
| Cerebras | `https://api.cerebras.ai/v1` |
| Chutes | `https://llm.chutes.ai/v1` |
| DeepInfra | `https://api.deepinfra.com/v1/openai` |
| Hyperbolic | `https://api.hyperbolic.xyz/v1` |
| Nscale Serverless Inference | `https://inference.api.nscale.com/v1` |
| Vultr Serverless Inference | `https://api.vultrinference.com/v1` |
| Baseten Model APIs | `https://inference.baseten.co/v1` |
| Command Code | `https://api.commandcode.ai/provider/v1` |
| SambaNova Cloud | `https://api.sambanova.ai/v1` |
| Nebius Token Factory | `https://api.tokenfactory.nebius.com/v1` |
| DigitalOcean Serverless Inference | `https://inference.do-ai.run/v1` |
| Scaleway Generative APIs | `https://api.scaleway.ai/v1` |
| Featherless AI | `https://api.featherless.ai/v1` |
| Novita AI | `https://api.novita.ai/openai/v1` |
| Together | `https://api.together.xyz/v1` |
| Fireworks | `https://api.fireworks.ai/inference/v1` |
| Moonshot (Kimi API) · Kimi (编码) | `https://api.moonshot.ai/v1` · `https://api.kimi.com/coding/v1` |
| Hugging Face | `https://router.huggingface.co/v1` |
| NVIDIA NIM | `https://integrate.api.nvidia.com/v1` |
| Z.AI (GLM 编码) | `https://api