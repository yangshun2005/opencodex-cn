---
title: 提供商
description: opencodex 认证并与 LLM 提供商通信的所有方式 — OAuth、API 密钥、ChatGPT 转发以及本地。
---

**提供商** 是一个上游 LLM 端点及其访问方式的组合：由适配器、基础 URL、认证模式和可选的模型列表构成。提供商位于 `~/.opencodex/config.json` 的 `providers` 下。

## OpenAI 账户模式

| 提供商 ID | 用途 | 认证信息/账户规则 |
| --- | --- | --- |
| `openai` | Codex 登录 | Pool（默认）选择主账户 + 附加账户，Direct 仅使用当前的调用者/主登录。 |
| `openai-apikey` | OpenAI API | 仅使用已配置的 API 密钥/密钥池，不读取 Codex 账户。 |

裸的 `gpt-5.6-sol` 遵循 Providers 页面上的 Pool/Direct 选项，
`openai-apikey/gpt-5.6-sol` 则选择 API。认证信息路径之间没有回退。API 在 context 922,000 /
max input 922,000 下，`*-pro` 虚拟 ID 保持公开状态，并在 wire 上切换为基础模型和
`reasoning.mode: "pro"`。

如果内置的 `openai` 缺失或无效，可以从仪表盘的 Accounts 选择器和 Codex Auth 中恢复。缺失的行会从正规预设创建，正规的无效行会在不替换已保存模式或模型设置的情况下重新启用，非正规的 `openai` 行则不会显示该恢复路径。

### 提供商概览中的池容量

使用 Codex 登录并采用 Pool 模式时，Providers 概览显示的是整个池的已用容量估算值，而非任意单个账户。
同一行也显示当前活动账户的原始配额使用率，因此可以区分池估算值与下一个请求将使用的
账户状态。

如果有重置信息，会显示下一次重置时间以及届时将恢复的池容量。
**覆盖范围不完整** 警告表示存在因计划或配额未知、读取数据过时、账户
暂停或需要重新认证等原因而无法安全纳入估算的账户。

**按时间段的部分覆盖不完整** 警告表示部分包含的账户仅报告了所显示
配额时间段的一部分。概览会保持每个时间段独立，将受影响的时间段单独标记为不完整，
并且不会将缺失的值视为该时间段的使用量。

此估算值仅供显示。它不影响账户选择、会话亲和性、自动切换、冷却时间
或其他路由决策。单个账户的状态和路由设置请参阅
[Codex Auth 的账户池](/ja/guides/web-dashboard/#codex-auth-and-account-pools)。

发布版 v1 配置会自动迁移到 marker 2 的单一选项行。原始文件会
一次性保存到 `~/.opencodex/config.json.pre-openai-tiers-v2.bak`，可通过以下命令恢复：
`cp ~/.opencodex/config.json.pre-openai-tiers-v2.bak ~/.opencodex/config.json`。

## 认证模式

提供商设置中可用的 `authMode` 有三种，默认值为 `key`。内置注册表
会单独分类本地预设。本地预设通常不会同时使用 `authMode` 和 `apiKey`。

| `authMode` | 认证方式 | 用途 |
| --- | --- | --- |
| `key` | 发送 API 密钥（`Authorization: Bearer …`，或根据适配器使用 `x-api-key` / `api-key`）。密钥可以是字面量或 `${ENV_VAR}` 引用。 | 大多数提供商。 |
| `forward` | **将接收到的 Codex 认证头**直接中继给提供商 — 不存储密钥。用于 ChatGPT 登录的透传。 | OpenAI（`openai-responses` 适配器）。 |
| `oauth` | 读取已存储的 OAuth 访问令牌并将其用作 bearer 密钥，在过期前自动刷新。 | xAI、Anthropic、Kimi、Kiro、Google Antigravity、Cursor、Command Code、GitHub Copilot、Nous Portal。 |

[`retryOn429`](/ja/reference/configuration/)（同一密钥下的 429 重试）仅适用于 API 密钥提供商
（`authMode: "key"`）。OAuth、forward 和本地预设被排除在外 —
不应重新发送相同的令牌，并且本地运行时没有需要存储的远程密钥。
这是可选功能：如果未设置选项则禁用，如果设置了对象则除非 `enabled: false` 否则启用。

## 1. ChatGPT 登录（forward / 透传）

默认提供商**无需 API 密钥**。它将现有的 `codex login` 认证信息直接转发到 OpenAI Responses 后端：

```json
{
  "openai": {
    "adapter": "openai-responses",
    "baseUrl": "https://chatgpt.com/backend-api/codex",
    "authMode": "forward"
  }
}
```

仅转发精选的头部集合（`FORWARD_HEADERS`：authorization、ChatGPT 账户 ID、
OpenAI beta/originator/session — 请参阅[适配器](/ja/reference/adapters/)）。此路径也是
运行[网络搜索和视觉 sidecar](/ja/guides/sidecars/)的路径。

ChatGPT 透传目录还包含 GPT-5.6 Sol/Terra/Luna 的无命名空间 slug
（`gpt-5.6-sol`、`gpt-5.6-terra`、`gpt-5.6-luna`）。实际调用能力取决于账户权限。

## 2. 账户登录（OAuth）

使用 OAuth 登录的提供商预设共有 8 个，此外还有通过实验性非官方设备流程
桥接的 GitHub Copilot。认证信息存储在 `~/.opencodex/auth.json` 中，并自动刷新。登录 CLI 也接受 `chatgpt`。该命令会
颁发 ChatGPT 认证信息并创建 `forward` 模式的提供商条目。

```bash
ocx login xai          # xAI Grok
ocx login anthropic    # Anthropic Claude (Pro/Max)
ocx login kimi         # Moonshot Kimi
ocx login nous         # Nous Portal (设备授权; 免费 + 付费模型)
ocx login kiro         # 导入 kiro-cli 认证信息(支持令牌回退)
ocx login google-antigravity
ocx login cursor       # Cursor 专用 PKCE 登录
ocx login command-code # Command Code 的浏览器 OAuth (或导入 ~/.commandcode/auth.json)
ocx login github-copilot  # GitHub 设备流程 → Copilot 令牌 (Copilot Pro/Business)
ocx login chatgpt      # 单独的 ChatGPT OAuth 登录
ocx logout <provider>
```

| 提供商 | 适配器 | 基础 URL | 备注 |
| --- | --- | --- | --- |
| `xai` | `openai-chat` | `https://api.x.ai/v1` | 优先使用实时列表，回退默认模型为 `grok-4.5`。 |
| `anthropic` | `anthropic` | `https://api.anthropic.com` | Claude 模型；实时模型列表从 `/v1/models` 获取。 |
| `kimi` | `openai-chat` | `https://api.kimi.com/coding/v1` | Kimi K2.7/K2.6/K2.5 编码模型。 |
| `nous` | `openai-chat` | `https://inference-api.nousresearch.com/v1` | Nous Research 订阅网关（与 Hermes Agent 相同的后端）。通过设备授权登录 `portal.nousresearch.com`；访问令牌是每个请求的 inference JWT。付费 + `:free` 模型的混合目录（如 `tencent/hy3:free`、`stepfun/step-3.7-flash:free`）会从登录账户实时发现。刷新令牌为单次使用，每次刷新都会轮换。 |
| `kiro` | `kiro` | `https://runtime.us-east-1.kiro.dev` | 首次登录会导入已安装并登录的 `kiro-cli` 会话（Unix 下通过 `curl -fsSL https://cli.kiro.dev/install` &#124; `bash` 安装，Windows PowerShell 下通过 `irm 'https://cli.kiro.dev/install.ps1'` &#124; `iex` 安装，然后运行 `kiro-cli login`）。**添加账户**会注销 `kiro-cli` 并启动新的浏览器登录，切换 `kiro-cli` 自身的账户并保存按账户区分的配置文件元数据。现有的 OpenCodex 账户会被保留，取消或失败时会恢复之前的 `kiro-cli` 会话。 |
| `google-antigravity` | `google` | `https://daily-cloudcode-pa.googleapis.com` | 使用 Google OAuth 配合 Cloud Code Assist wire。实时发现使用已认证的 CCA `v1internal:fetchAvailableModels` 端点，仅公开登录账户可用的 agent 模型。托管目录保留作为回退。 |
| `cursor` | `cursor` | `https://api2.cursor.sh` | 支持实验性 PKCE 登录、HTTP/2 传输、按账户模型发现。 |
| `github-copilot` | `openai-chat` | `https://api.githubcopilot.com` | 实验性。GitHub 设备流程 + `copilot_internal` 交换（VS Code OAuth 客户端）。需要有效的 Copilot 订阅，并非官方第三方 API。 |

如果 Nous 的刷新遇到终端失败，请运行 `ocx login nous` 重新认证。

对于正规的 Kimi Coding Plan 预设（`kimi` 账户登录和 `kimi-code` API 密钥），
opencodex 仅将调用方指定的稳定 `prompt_cache_key` 转发到 Chat Completions 请求中，
不会自行生成。Kimi 文档要求使用稳定的会话/任务密钥以提高 Code Plan 的缓存命中率。
没有密钥的请求保持无密钥状态。即使选择加入的上游拒绝此字段，opencodex 也不会
删除该字段并重试，或更改已保存的设置。其他提供商保持默认拒绝。

也可以从[网络仪表盘](/ja/guides/web-dashboard/)启动 OAuth。

### 多个 OAuth 账户

具有固定账户 ID 或邮箱的 OAuth 提供商可以保留多个登录。
在 Providers 页面添加账户，可以在不注销其他账户的情况下仅切换活动账户。
没有账户标识信息的 Kimi 认证信息在常规登录时会替换活动槽位，但显式的 **添加账户** 会保留现有槽位，并激活另一个新槽位。Kiro 账户以配置文件 ARN 为键存储。
`chatgpt` 在 Codex 账户池中有单独的存储位置，始终只写入单个槽位。令牌存储在 `~/.opencodex/auth.json` 中，
`/api/oauth/accounts` 仅返回掩码元数据。

### Cockpit Tools Antigravity 导入

在 v1 中，OpenCodex 只能为 `google-antigravity` 提供商导入 **Cockpit Tools Antigravity** JSON 导出。在 Providers 仪表盘中打开该提供商的 Accounts 选项卡，然后选择本地 JSON 文件。仪表盘不会显示文件内容或认证信息值，仅显示导入、更新、失败和不支持的数量。其他 Cockpit 提供商在 v1 中不受支持。

CLI 仅接受来自文件或标准输入的导出，不能粘贴到命令参数中。

```bash
ocx account import google-antigravity --format cockpit-tools --file <path> [--json]
cat accounts.json | ocx account import google-antigravity --format cockpit-tools --stdin [--json]
```

内联 JSON 和多余的位置参数将被拒绝。请将导出文件保密，导入后删除或安全存放。

### Kiro 认证信息导入

Kiro 登录需要 Kiro CLI。Unix 下通过 `curl -fsSL https://cli.kiro.dev/install | bash` 安装，Windows PowerShell 下通过 `irm 'https://cli.kiro.dev/install.ps1' | iex` 安装，然后先使用 `kiro-cli login` 登录。如果没有 `kiro-cli` 会话，`ocx login kiro` 会回退到粘贴的访问令牌或 `KIRO_ACCESS_TOKEN` 环境变量。

常规的 `ocx login kiro` 导入会以只读方式打开 CLI 的 SQLite 数据库，不会修改数据库、WAL 或 SHM。

- `KIROCLI_DB_PATH` 选择非标准的 Kiro CLI SQLite 数据库。指定的数据库必须已存在。
- `KIROCLI_TOKEN_KEY` 在存在多个不明确的令牌行时，指定要导入的确切 `auth_kv` 行键。如果没有选择，登录将失败而不进行猜测。

导入的认证信息存储在 `~/.opencodex/auth.json` 中。**添加账户**的回滚是单独处理的，在恢复先前快照时会替换数据库，并删除当前的 WAL、SHM 和 journal 辅助文件。

由于回滚仅在存在快照时可能，因此如果会话存储存在但无法获取（文件不可读、模式不匹配、令牌选择不明确）、`KIROCLI_DB_PATH` / `KIRO_CLI_DB_FILE` 指向与真实 CLI 存储不同的导入目标，或者主 CLI 数据库中没有可识别的令牌行，**添加账户**将拒绝注销 `kiro-cli`。请修复或删除常规 `kiro-cli` 数据路径上的损坏数据库，如果设置了仅导入选择器则将其取消设置，然后重试。对于完全没有现有 `kiro-cli` 会话的环境，此操作没有影响。

## 3. API 密钥目录

opencodex 包含 79 个内置预设。密钥方式 67 个，OAuth 8 个，本地 3 个，
默认 ChatGPT 转发预设 1 个。仪表盘的 **添加提供商** 选择器会打开密钥签发页面，
验证输入的密钥后保存（验证因提供商而异）。主要条目如下：

**ClinePass** 使用 Cline API 密钥连接[官方订阅目录](https://docs.cline.bot/getting-started/clinepass)和
[Chat Completions 端点](https://docs.cline.bot/api/chat-completions)。运营主体是
[Cline 服务条款](https://cline.bot/tos)中所述的 Cline Bot Inc.。像 `cline-pass/cline-pass/kimi-k3` 这样的路由 ID 是
预期格式。开头是 opencodex 的提供商，其余的 `cline-pass/kimi-k3` 是发送给上游的
完整模型 slug。使用量在账户的滚动 5 小时、周度和月度上限之间共享。
2026-08-13 的实测验证确认，所有静态 ClinePass 模型在网关输入时接受 `low`、`medium`、`high`、`xhigh`、`max`。
opencodex 会原样保留请求的 tier，后端特定的规范化由 ClinePass 负责。

**Cline** 使用相同的 API 密钥和端点按量计费，可访问 100 多个模型
（OpenRouter 格式的 ID，例如：`anthropic/claude-sonnet-4-6`）。Cline 的限时免费模型
仅限 Cline IDE/CLI 使用，无法通过 API 访问。`minimax/minimax-m2.5` 被记录为可通过 API 使用的
免费试用模型。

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
| MiniMax · MiniMax (CN) | `https://api.minimax.io/v1` · `https://api.minimaxi.com/v1` |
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
| Moonshot (Kimi API) · Kimi (coding) | `https://api.moonshot.ai/v1` · `https://api.kimi.com/coding/v1` |
| Hugging Face | `https://router.huggingface.co/v1` |
| NVIDIA NIM | `https://integrate.api.nvidia.com/v1` |
| Z.AI (GLM Coding) | `https://api.z.ai/api/coding/