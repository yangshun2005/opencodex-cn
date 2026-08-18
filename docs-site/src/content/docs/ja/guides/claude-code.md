---
title: 如何使用 Claude Code
description: 使用 Claude Code 配合所有已路由的模型。opencodex 在相同端口上提供 Anthropic Messages API 与网关模型发现。
---

opencodex 在提供 `/v1/responses` 的同时，也提供 `POST /v1/messages`（包括 `count_tokens`）。因此，你可以直接从 Claude Code 使用所有路由提供商，包括 OAuth 登录、账户池、密钥故障转移和边车，无需额外的认证工作。

## 快速开始

```bash
ocx claude
```

`ocx claude` 会先检查代理是否正在运行，然后连接环境并启动 Claude Code。

| 变量 | 值 |
 --- | --- |
| `ANTHROPIC_BASE_URL` | `http://127.0.0.1:<port>` |
| `ANTHROPIC_AUTH_TOKEN` | 仅当代理需要 API 密钥时设置。否则不设置，以保留 claude.ai 登录（订阅 + 连接器） |
| `CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY` | `1`（默认 `/model` 选择器中的模型发现） |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | 自动上下文压缩的阈值（默认 `829800`）。仅在自动上下文开启时注入 |
| `ANTHROPIC_MODEL` | `claudeCode.model`（可选） |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL` | `claudeCode.tierModels.haiku ?? claudeCode.smallFastModel`（可选，也支持传统的 `ANTHROPIC_SMALL_FAST_MODEL`） |
| `ANTHROPIC_DEFAULT_{OPUS,SONNET,FABLE}_MODEL` | `claudeCode.tierModels.*`（可选） |
| `CLAUDE_CODE_ALWAYS_ENABLE_EFFORT` | 如果 `alwaysEnableEffort` 开启则为 `1`（条件性） |
| `CLAUDE_CODE_MAX_CONTEXT_TOKENS` / `DISABLE_COMPACT` | 当设置了 `maxContextTokens` 时的传统上下文覆盖值（条件性） |
直接导出的变量始终具有优先权。额外的参数会直接传递：`ocx claude -p "hello"`。

## 系统环境集成（macOS）

将 `claudeCode.systemEnv` 设置为 `true`（默认：**关闭**）后，`ocx start` 会使用 `launchctl setenv` 将 `ANTHROPIC_BASE_URL` 和相关的 Claude Code 环境变量注入到系统范围。因此，在新的终端窗口和标签页中，即使不使用 `ocx claude` 包装器，普通的 `claude` 命令也会通过代理。这不适用于已打开的 shell，因此需要重新打开。

`ocx stop` 和代理退出会**移除注入的密钥**。它不会恢复先前的值，只会删除 opencodex 注入的密钥。代理还会写出 `~/.opencodex/claude-env.sh`，并且 `ocx start` 会安装一个自动加载此文件的 `.zshrc` source hook。

可以通过配置 `claudeCode.systemEnv: false` 或使用 GUI 开关来关闭此功能。此功能仅适用于 macOS，在其他平台上请使用 `ocx claude`。

## 原生 Claude 透传（订阅直连）

在没有认证覆盖的情况下，Claude Code 会保持 claude.ai OAuth 登录状态，并将请求发送到代理。未被别名或模型映射占用的实际 `claude*`/`anthropic*` 模型请求会连同用户认证信息**原样**转发到 `api.anthropic.com`。Beta 功能、思考签名、提示缓存和计费 ID 都会保持原生状态，并且你可以在同一会话中继续使用选择器别名来使用路由模型。

**请求头处理：** 逐跳请求头以及 `host`、`content-length`、`accept-encoding`、`x-opencodex-api-key`、`origin` 在转发前始终被移除。对于非回环绑定的原生透传，还会通过 `x-opencodex-api-key` 要求有效的代理认证信息，而 `Authorization` 和 `x-api-key` 则专用于 Anthropic。如果任一提供商请求头包含代理准入密钥，则会将其移除，同时保留另一方的实际提供商认证信息。逗号连接的模糊认证请求头不会被转发。

当**所有**以下条件都满足时，透传才会生效：`nativePassthrough` 不为 `false`，模型名称以 `claude` 或 `anthropic` 开头，bearer 令牌或 `x-api-key` 以 `sk-ant-` 开头，别名/模型映射解析结果未改变为相同模型，并且在非回环绑定上启用了专用的代理准入请求头。因此，使用 `ocx claude` 时，不再显示 "claude.ai connectors are disabled" 警告。

可以通过 `claudeCode.nativePassthrough: false` 关闭，并可通过 `claudeCode.anthropicBaseUrl` 指定其他地址。

## /model 选择器（"From gateway"）

Claude Code 2.1.129 及更高版本通过 `GET /v1/models?limit=1000` 发现网关模型，并将其显示在默认 `/model` 选择器的 "From gateway" 项中。由于选择器仅接受以 `claude` 或 `anthropic` 开头的 ID，opencodex 将路由模型作为稳定且可逆的别名发布。

| 界面 | 格式 | 示例 |
| --- | --- | --- |
| Claude Code CLI | `claude-ocx-<provider>--<model>`（纯文本）或 `claude-ocx2-…`（转义） | `claude-ocx-native--gpt-5.6-sol` |
| Claude Desktop 3P | `claude-opus-4-8-<code>`（3 位 base36 哈希） | `claude-opus-4-8-ncb` |

代理会根据每个请求选择系列。`?ids=cli` 或 `?ids=desktop` 优先，如果未指定，则对于 `claude-code/*` 用户代理提供易读的 CLI 格式，对于其他客户端提供 Desktop 哈希。两个系列都可以持续解码，因此无论哪种格式，保存在 `settings.json` 中的模型都能继续工作。

如果在 Claude Desktop 的页脚选择器中切换运行中的 3P 对话模型无效，请在该对话中使用 `/model <id>`。OpenCodex 无法直接引用选择器状态，它会路由每个请求中包含的模型 ID。你可以在 **Logs → requestedModel** 中查看结果。

**别名语法规则：** provider 不能包含 `/` 或 `--`，也不能与 `native` 相同。不包含 `/` 或 `~` 的纯模型 ID 保持 v1 前缀 `claude-ocx-…`。包含 `/` 或 `~` 的模型 ID 使用 v2 前缀 `claude-ocx2-…` 发布并进行转义（`/` → `~s`、`~` → `~t`）。例如：`openrouter/anthropic/claude-opus-4-8` → `claude-ocx2-openrouter--anthropic~sclaude-opus-4-8`。v1 别名按字面解码（保留历史上模型 ID 中包含的 `~s` / `~t` 双字符）。v2 别名会展开转义。无法以易读形式表示的路由将替换为哈希别名。模型 ID **可以**包含 `--`（解析时仅根据第一个 `--` 进行分割）。包含 `--` 的原生标识将替换为哈希形式。

**模型解析顺序：** 移除 `[1m]` 标记 → 解码易读别名 → 解码 Desktop 哈希别名 → `modelMap` 完全匹配 → 与去除日期后的值匹配（移除 `-20250514`） → 透传顺序。

每个条目都包含显示名称（如 `gemini-3-pro (gemini)`）和完整的模型能力（推理努力级别、思考类型），格式遵循官方 `ModelInfo`。实际的 Anthropic 模型在两个界面中都保持其官方 ID。

### 上下文变体 `[1m]` 标记

对于官方上下文窗口为 1M 的模型，选择器中会额外提供一个 `…[1m]` 行。当使用自动上下文时，上下文超过 200k 且达到压缩阈值的模型也适用。选择此行会让 Claude Code 计算完整的 1M 上下文。代理会在别名解析和路由之前，不区分大小写地移除 `[1m]` 后缀。

## 自动上下文（无 200k 限制地使用大型上下文模型）

Claude Code 会将未知模型的上下文计算为 200k 个令牌。默认开启的**自动上下文**功能解决了这个问题。

1. 对于实际上下文窗口大于 200k 且达到自动压缩阈值的模型，其选择器行和环境槽位会带有 `[1m]` 标记。
2. 注入 `CLAUDE_CODE_AUTO_COMPACT_WINDOW`（默认 `829800`，范围 `100000`–`1000000`），在相应位置自动总结对话。

配置状态有三种。

- **无 / `true`：** 使用（默认）
- **`false`：** 禁用。不添加标记，也不注入压缩窗口
- **传统的 `maxContextTokens` 设置：** 自动关闭自动上下文

可以在 Claude 页面调整压缩值。**警告：** 如果将其提高到超过模型的实际上下文窗口，在开始总结之前就会发生聊天错误。

对于小于 1M 的原生 Anthropic 模型，不会自动添加标记。直接导出的值始终优先，代理根据**用户指定的**值来决定哪些模型可以安全地添加标记。如果直接编辑的配置值无效，则会回退到 829,800。

### 实际模型环境

`effectiveModelEnv` 计算由 `ocx claude` / 系统环境 / shell 文件注入的 6 个槽位。它们是 `ANTHROPIC_MODEL`、4 个 `ANTHROPIC_DEFAULT_{OPUS,SONNET,HAIKU,FABLE}_MODEL` 以及传统的 `ANTHROPIC_SMALL_FAST_MODEL`。实际的 Haiku 值为 `tierModels.haiku ?? smallFastModel`，并会填入两个 Haiku 变量中。

如果 `tierModels.haiku` 和 `smallFastModel` 都不存在，OpenCodex 会保持两个辅助模型变量未设置。之后，Claude Code 会选择原生辅助模型（目前是 Sonnet），这可能会在原生提供商处产生费用。

## 名册代理（injectAgents）

`ocx claude` 和系统环境守护进程会将推荐的子代理名册（Subagents 标签页，最多 5 个模型）以及 `ocx-self` 同步到 `~/.claude/agents/ocx-*.md`。

- **`ocx-self`** 固定 `/model` 选择器的默认值，如果未设置，则使用 `claudeCode.model`。如果两者都不存在，则不创建。不使用模型继承。
- 每个代理正文都包含 `<!-- ocx-route: <model> -->` 指令。代理使用此指令固定实际路由。因此，Agent 工具的 `model` 参数无效，请传递 `"haiku"` 作为占位符。
- frontmatter 包含别名，路由遵循指令。
- 仅覆盖或整理包含 `generated-by: opencodex` 标记且已验证的 `ocx-*.md` 文件。不会触碰用户创建的代理。
- 每个文件原子同步（写入 + 重命名）。
- 设置 `enabled: false` 或 `injectAgents: false` 会整理所有已验证所有权的定义。
- GUI PUT 和名册更改会立即重新同步，启动器/系统环境在运行时同步。

调度示例：`subagent_type: "ocx-gpt-5-6-sol"`。对于支持 1M 的目标，会自动添加 `[1m]`。

## 跳过捆绑技能（blockedSkills）

Claude Code 捆绑的 `claude-api` 技能会注入约 840KB（约 136k 个令牌）的 Anthropic 文档，并在提及 Claude 模型时自动执行。由于路由模型未使用此捆绑包进行训练，opencodex 默认会将**路由**请求中的技能内容替换为简短的存根。原生 Anthropic 透传则保持不变。

**处理两种传递格式：**

1. **工具结果传递：** 如果 assistant 的 `Skill(...)` 调用的小写 JSON 输入包含块名称，则将配对的 `tool_result` 主体替换为存根。
2. **文本块传递：** 对于以 `Base directory for this skill: ` 开头且长度超过 10,000 个字符的用户文本块，检查目录 basename 是否与块名称匹配（不区分大小写）。

可通过 `claudeCode.blockedSkills` 进行配置（默认 `["claude-api"]`，`[]` 完全关闭跳过功能）。存根会保持工具调用和结果的对。

## 模型映射（拦截）

`claudeCode.modelMap` 在路由之前重写传入的 Anthropic 模型 ID。

```json
{
  "claudeCode": {
    "modelMap": {
      "claude-sonnet-4-5": "gemini/gemini-3-pro",
      "claude-haiku-4-5": "gemini/gemini-3-flash"
    }
  }
}
```

匹配顺序：搜索别名 → 完全匹配 ID → 去除日期后缀的 ID（`-20250514`） → 透传顺序。

## 边车矩阵：网络搜索与图像理解

不同的路由模型支持不同的托管工具和图像理解范围。opencodex 在主模型响应之前，通过以下两个边车来补充缺失的功能。

- **网络搜索边车** 执行实际的托管搜索，然后将答案和来源作为工具结果传递给路由模型。
- **视觉边车** 在调用注册在 `noVisionModels` 中的模型之前，描述附加的图像，并将原始图像替换为该描述。

两个边车都可以使用以下任一后端。

| 后端 | 执行方式 | 必要条件 |
 --- | --- | --- |
| `openai` | 通过 ChatGPT `forward` 提供商调用小型 GPT 模型 | ChatGPT 登录和已启用的 `authMode: "forward"` 提供商 |
| `anthropic` | 使用保存的 Anthropic OAuth 调用 Claude。网络搜索使用 `web_search_20250305`，视觉由 Claude 描述图像 | 具有 `adapter: "anthropic"`、`authMode: "oauth"` 且活动账户不在 `needsReauth` 状态的提供商 |

直接指定 `backend` 时，该值始终优先。如果省略，则在有可用 Anthropic OAuth 账户时选择 `anthropic`，否则选择 `openai`。在没有可用认证信息的情况下显式指定 `anthropic` 会**失败后停止（fail closed）**。不会借用 ChatGPT 认证信息或静默切换到其他后端。OpenAI 后端也需要同时具备 ChatGPT 登录和 forward 提供商才能启动。

当内部重新执行来自 Claude Code 的路由请求时，会附加主 ChatGPT 登录。因此，即使 Claude Code 的 bearer 是用于代理认证的，也能连接到 OpenAI 边车。此 ChatGPT bearer 不会转发给主路由提供商。

```json
{
  "webSearchSidecar": {
    "backend": "anthropic",
    "model": "claude-sonnet-5",
    "maxSearchesPerTurn": 3
  },
  "visionSidecar": {
    "backend": "anthropic",
    "model": "claude-sonnet-5",
    "maxDescriptionsPerTurn": 8
  }
}
```

`maxDescriptionsPerTurn` 限制主模型每轮的新图像描述数量。缓存命中或同一轮中的重复描述请求不会消耗此限制。成功的 `data:` 图像描述会根据后端、模型、细节、图像字节和请求上下文进行缓存，避免对相同图像和上下文进行重复描述。内容可能变化的远程 `https:` 图像不会被缓存。

所有配置键可在[配置参考](/ja/reference/configuration/#sidecars)中找到。Anthropic OAuth 的网络搜索和图像描述沿用了存储中已有的 Claude Code OAuth fingerprint 方式，但在用于长时间无人值守工作之前，建议使用自己的账户和实际工作负载进行充分的 soak test。

<!-- TODO(WP5 GUI): 当 GUI 控件完成后，请添加边车配置界面的指南。 -->

## 推理努力

Claude Code 的 `/effort` 设置在适配器中也会被保留。

| 传输格式 | 映射 |
 --- | --- |
| `thinking.type: "adaptive"` + `output_config.effort` | 直接传递 Effort（`minimal`\|`low`\|`medium`\|`high`\|`xhigh`\|`max`\|`ultra`） |
| `thinking.type: "enabled"` + `budget_tokens` | ≤4096→`low`、≤16384→`medium`、更大→`high` |
| `thinking.type: "disabled"` | 显式指定 `reasoning: { effort: "none" }`，并省略 `summary` |

解释后的值会显示在请求日志的 **Reasoning effort** 列中。

## 输入转换（Messages → Responses）

代理将所有 Anthropic Messages API 请求转换为 Codex Responses API 格式。

| Messages 输入 | Responses 输出 |
 --- | --- |
| 顶层 `system` | `instructions`（文本块用 `\n\n` 连接） |
| `messages[].role: "system"` | 也合并到 `instructions` |
| 用户文本 / 图像 | `input_text` / `input_image`（base64 → data URL） |
| Assistant 文本 | `output_text` |
| Assistant `tool_use` | `function_call`（`input` → 转换为 JSON 字符串的 `arguments`） |
| 用户 `tool_result` | `function_call_output`（`is_error` → `[tool error]` 前缀） |
| `thinking` / `redacted_thinking` 重放 | 丢弃 |
| Function 工具 | `{type: "function"}`（`web_search*` → `{type: "web_search"}`） |
| `tool_choice` | `auto