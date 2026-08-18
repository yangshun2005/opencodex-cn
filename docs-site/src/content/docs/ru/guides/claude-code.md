---
title: Claude Code
description: 在 Claude Code 中使用任何可路由模型 — opencodex 在同一端口上提供 Anthropic Messages API 和网关模型发现服务。
---

opencodex 在提供 `/v1/responses` 的同时，也提供 `POST /v1/messages`（以及 `count_tokens`）服务，因此
Claude Code 可以使用所有可路由的提供商——包括 OAuth 登录、账户
池、密钥故障转移和边车——而无需任何
额外的身份验证工作。

## 快速开始

```bash
ocx claude
```

`ocx claude` 确保代理已启动，然后使用预先配置好的环境运行 Claude Code：

| 变量 | 值 |
| --- | --- |
| `ANTHROPIC_BASE_URL` | `http://127.0.0.1:<port>` |
| `ANTHROPIC_AUTH_TOKEN` | 仅当代理需要 API 密钥时设置——否则该变量**不会**被设置，因此您对 claude.ai 的登录（订阅 + 连接器）保持有效 |
| `CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY` | `1`（在原生 `/model` 选择器中启用模型发现） |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | 自动压缩上下文阈值（默认 `829800`）；仅在启用自动上下文时注入 |
| `ANTHROPIC_MODEL` | `claudeCode.model`（可选） |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL` | `claudeCode.tierModels.haiku ?? claudeCode.smallFastModel`（可选；也支持已弃用的 `ANTHROPIC_SMALL_FAST_MODEL`） |
| `ANTHROPIC_DEFAULT_{OPUS,SONNET,FABLE}_MODEL` | `claudeCode.tierModels.*`（可选） |
| `CLAUDE_CODE_ALWAYS_ENABLE_EFFORT` | 当启用 `alwaysEnableEffort` 时设为 `1`（条件性） |
| `CLAUDE_CODE_MAX_CONTEXT_TOKENS` / `DISABLE_COMPACT` | 当设置了 `maxContextTokens` 时，作为已弃用的上下文覆盖（条件性） |
您自己导出的变量始终具有优先权。额外的参数会原样传递：`ocx claude -p "hello"`。

## 系统环境集成 (macOS)

当 `claudeCode.systemEnv` 设置为 `true`（默认：**关闭**）时，`ocx start`
使用 `launchctl setenv` 在系统级别注入 `ANTHROPIC_BASE_URL` 及相关
Claude Code 环境变量。因此，新的终端窗口和标签页会将常规的 `claude` 命令
通过代理路由，而无需 `ocx claude` 包装器。已打开的 shell 不受
影响——需要重新打开。

`ocx stop` 和停止代理会**移除注入的密钥**（先前的值不会恢复——
只会删除由 opencodex 注入的密钥）。代理还会写入 `~/.opencodex/claude-env.sh`；
`ocx start` 会在 `.zshrc` 中设置一个 source 钩子，自动加载此文件。

可以通过配置中的 `claudeCode.systemEnv: false` 参数或 GUI 中的开关来禁用。
此功能仅在 macOS 上可用；在其他平台上，请使用 `ocx claude`。

## 原生 Claude 透传（直接订阅连接）

如果未设置身份验证覆盖，Claude Code 会保留其对 claude.ai 的 OAuth 登录
并将其发送到代理。对真实 `claude*`/`anthropic*` 模型的请求，如果没有被任何
别名或模型映射条目声明，将**原样**转发到
`api.anthropic.com`，并使用您的凭据——beta 功能、思考签名、提示缓存和
支付身份保持完全原生，而可路由模型继续
通过选择器别名在同一会话中工作。

**请求头处理：** 逐跳请求头以及 `host`、`content-length`、
`accept-encoding`、`x-opencodex-api-key` 和 `origin` 在转发前始终被移除。在
非回环绑定上，原生透传还要求 `x-opencodex-api-key` 中提供有效的代理凭据；之后，`Authorization` 和 `x-api-key` 仅属于 Anthropic。
任何提供商请求头中的代理准入密钥都会被移除，而另一个
请求头中的真实提供商凭据则会被保留。不明确的逗号分隔凭据请求头不会被
转发。

当**所有**条件都满足时，透传才会触发：`nativePassthrough` 不等于 `false`；
模型名称以 `claude` 或 `anthropic` 开头；bearer 令牌或 `x-api-key` 以 `sk-ant-` 开头；
别名和模型映射解析返回相同的模型而不做更改；并且在非回环绑定上
存在有效的专用代理准入请求头。这也意味着
使用 `ocx claude` 时，“claude.ai connectors are disabled”警告不再出现。

可通过 `claudeCode.nativePassthrough: false` 参数禁用；其他地址可通过
`claudeCode.anthropicBaseUrl` 设置。

## /model 选择器（“来自网关”）

Claude Code 2.1.129+ 通过 `GET /v1/models?limit=1000` 发现网关模型，并在
原生 `/model` 选择器的“来自网关”部分显示它们。由于选择器只接受以
`claude` 或 `anthropic` 开头的 id，opencodex 将可路由模型发布为
稳定的可逆别名：

| 接口 | 格式 | 示例 |
| --- | --- | --- |
| Claude Code CLI | `claude-ocx-<provider>--<model>`（纯文本）或 `claude-ocx2-…`（转义） | `claude-ocx-native--gpt-5.6-sol` |
| Claude Desktop 3P | `claude-opus-4-8-<code>`（3 字符 base36 哈希） | `claude-opus-4-8-ncb` |

代理为每个请求选择系列：优先使用 `?ids=cli` 或 `?ids=desktop`；否则
`claude-code/*` 用户代理会获得可读的 CLI 形式，而其他客户端则获得 Desktop 哈希。两种
系列都可以无限期解码——以任何形式保存在 `settings.json` 中的模型
将继续工作。

如果底部的 Claude Desktop 选择器在已运行的 3P 对话中不切换模型，
请在该对话中使用 `/model <id>`。OpenCodex 看不到选择器状态，并会
从每个请求中路由模型 id。结果可以在 **日志 → requestedModel** 中查看。

**别名语法规则：** provider 不能包含 `/` 或 `--`，并且不能等于
`native`。普通模型 id（不含 `/` 和 `~`）保留 v1 前缀 `claude-ocx-…`。包含 `/`
或 `~` 的 id 使用 v2 前缀 `claude-ocx2-…` 并转义（`/` → `~s`，`~` → `~t`），
例如 `openrouter/anthropic/claude-opus-4-8` →
`claude-ocx2-openrouter--anthropic~sclaude-opus-4-8`。v1 别名按字面解码（模型 id 中历史性的
双字符 `~s` / `~t` 序列会保留）；v2 别名会展开
转义。无法用可读形式表达的路由会回退到
哈希别名。模型 id **可以**包含 `--`（解析时仅按
第一个 `--` 分割）；包含 `--` 的原生 slug 会回退到哈希形式。

**模型解析顺序：** 移除 `[1m]` 标记 → 解码可读别名 →
解码 Desktop 哈希 → 在 `modelMap` 中精确匹配 → 无日期匹配（移除
`-20250514`）→ 透传。

每条记录都包含一个显示名称，如 `gemini-3-pro (gemini)`，以及完整的模型能力
（推理级别量表、思考类型），采用官方 `ModelInfo` 格式。真正的 Anthropic
模型在两个接口中都保留规范 id。

### `[1m]` 上下文变体标记

已确认具有 1M 上下文窗口的模型（或者，在自动上下文下，大于 200k 且不低于
压缩阈值的模型）会在选择器中获得额外的 `…[1m]` 行。选择它会强制 Claude Code
考虑完整的 1M 上下文。代理会在别名解析和路由之前移除 `[1m]` 后缀（不区分大小写）。

## 自动上下文（无 200k 上限的大上下文模型）

对于任何未知模型，Claude Code 都会假设上下文为 200k 个 token。**自动上下文**
（默认启用）会纠正这一点：

1. 实际窗口大于 200k **且**不低于自动压缩阈值的模型，会在
   选择器行和环境槽位中获得 `[1m]` 标记。
2. 注入 `CLAUDE_CODE_AUTO_COMPACT_WINDOW`（默认 `829800`，范围
   `100000`–`1000000`），以便在该点自动总结对话。

三种配置状态：

- **缺失 / `true`：** 启用（默认）
- **`false`：** 禁用——没有标记，也没有压缩窗口注入
- **设置了已弃用的 `maxContextTokens`：** 自动上下文被隐式禁用

压缩值在 Claude 页面上配置。**警告：** 如果将其提高到高于
模型的实际窗口，该模型将损坏——聊天会在总结
生效之前以错误结束。

窗口小于 1M 的原生 Anthropic 模型永远不会被自动标记。您导出的
值始终具有优先权（代理使用**您的**值来决定哪些模型
可以安全标记）。手动添加到配置中的无效值会回退
到 829,800。

### 有效模型环境

`effectiveModelEnv` 计算由 `ocx claude`、系统环境和
shell 文件注入的六个槽位：`ANTHROPIC_MODEL`、四个 `ANTHROPIC_DEFAULT_{OPUS,SONNET,HAIKU,FABLE}_MODEL` 以及
已弃用的 `ANTHROPIC_SMALL_FAST_MODEL`。有效的 Haiku 值为 `tierModels.haiku ??
smallFastModel`；它会代入两个 Haiku 变量中。

如果 `tierModels.haiku` 和 `smallFastModel` 都缺失，OpenCodex 会保持两个辅助模型变量都未设置。然后 Claude Code 会选择原生辅助模型（目前是 Sonnet），这可能会导致原生提供商产生费用。

## 名册代理（injectAgents）

`ocx claude`（以及系统环境守护进程）会将您收藏的子代理名册
（子代理标签页，最多 5 个模型）以及 `ocx-self` 同步到 `~/.claude/agents/ocx-*.md`。

- **`ocx-self`** 固定 `/model` 选择器中的默认模型（回退到
  `claudeCode.model`）；如果两者都没有，则不创建文件。模型继承
  不会被使用。
- 每个代理的主体中都有一个 `<!-- ocx-route: <model> -->` 指令——代理通过它固定
  实际路由。因此，Agent 工具的 `model` 参数无效；请传递
  `"haiku"` 作为占位符。
- Frontmatter 包含别名；路由由指令决定。
- 只有经过标记验证的 `ocx-*.md` 文件（包含
  `generated-by: opencodex`）才会被覆盖或删除；您自己的代理永远不会受到影响。
- 每个文件都是原子同步的（写入 + 重命名）。
- `enabled: false` 或 `injectAgents: false` 会删除所有已确认所有权的定义。
- GUI 中的 PUT 和名册更改会立即重新同步；启动器和系统环境
  在启动时同步。

调度：`subagent_type: "ocx-gpt-5-6-sol"`。支持 1M 的目标会自动获得 `[1m]`。

## 内置技能替换（blockedSkills）

Claude Code 内置的 `claude-api` 技能会注入约 840 KB（约 136k 个 token）的 Anthropic
文档，并在提及 Claude 模型时自动触发。可路由模型没有在此
包上进行训练，因此默认情况下 opencodex 会在**可路由**请求中用简短的
占位内容替换技能内容。原生 Anthropic 透传不受影响。

**处理两种传递方式：**

1. **通过工具结果：** 助手发起的 `Skill(...)` 调用——当小写 JSON 输入包含被阻止的名称时，配对的
   `tool_result` 主体会被替换为占位内容。
2. **通过文本块：** 用户文本块长度 ≥10,000 个字符，以
   `Base directory for this skill: ` 开头——当目录的 basename 等于
   被阻止的名称（不区分大小写）时，视为匹配。

可通过 `claudeCode.blockedSkills` 配置（默认 `["claude-api"]`；`[]` 完全
禁用替换）。占位内容保持工具调用和结果的配对性。

## 模型映射（拦截）

`claudeCode.modelMap` 在路由之前重写传入的 Anthropic 模型 id：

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

查找顺序：发现别名 → 精确 id → 无日期后缀的 id（`-20250514`）→ 透传。

## 边车矩阵：网络搜索和图像理解

并非所有可路由模型都具有相同的托管工具集和图像
支持。opencodex 在主模型响应之前弥补这些差距：

- **网络搜索边车** 执行真实的托管搜索，然后将响应和来源作为工具结果传递给可路由
  模型。
- **视觉边车** 在调用 `noVisionModels` 列表中的模型之前描述附加的图像，然后用该描述替换图像。

两个边车都可以使用两个后端中的任何一个：

| 后端 | 工作原理 | 要求 |
| --- | --- | --- |
| `openai` | 通过 ChatGPT `forward` 提供商使用小型 GPT 模型 | 登录 ChatGPT 并启用 `authMode: "forward"` 的提供商 |
| `anthropic` | 通过保存的 Anthropic OAuth 使用 Claude；网络搜索使用 `web_search_20250305`，视觉将图像发送给 Claude 进行描述 | 启用 `adapter: "anthropic"`、`authMode: "oauth"` 的提供商，其活跃的已保存账户未被标记为 `needsReauth` |

明确指定的 `backend` 始终具有优先权。如果未指定，opencodex 会选择
`anthropic`（当存在合适的已保存 Anthropic OAuth 账户时）；否则选择 `openai`。
在没有合适凭据的情况下明确选择 `anthropic` **会失败关闭**：
opencodex 不会静默借用 ChatGPT 凭据或切换后端。OpenAI
后端同样不会在没有同时存在 ChatGPT 登录和 forward 提供商的情况下启用。

在内部重试来自 Claude 的可路由请求时，主要的
ChatGPT 登录会被附加到请求中，因此即使来自 Claude Code 的传入 bearer 只是
代理访问凭据，OpenAI 边车也保持可用。该 bearer 永远不会转发给
主可路由提供商。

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

`maxDescriptionsPerTurn` 限制主模型单轮中新的图像描述数量。缓存命中
和已在处理中的重复描述不计入限制。成功的 `data:` 图像描述会按后端、模型、细节、图像字节和请求上下文进行缓存，因此同一对“图像 + 上下文”不会在每次重试时被重新描述。远程的 `https:` 图像永远不会被缓存，因为其内容可能会改变。

完整键列表请参阅[配置参考](/ru/reference/configuration/#sidecars)。
通过 Anthropic OAuth 进行的网络搜索和图像描述复用了仓库中已有的
Claude Code OAuth 指纹方法，但在长时间无人值守运行中依赖它们之前，
最好先在您的账户和工作负载上试用。

<!-- TODO(WP5 GUI): 在 GUI 控件发布后添加边车设置屏幕的概述。 -->

## 推理级别

Claude Code 中的 `/effort` 设置会在通过适配器时保留：

| 传输格式 | 映射 |
| --- | --- |
| `thinking.type: "adaptive"` + `output_config.effort` | 级别直接传递（`minimal`\|`low`\|`medium`\|`high`\|`xhigh`\|`max`\|`ultra`） |
| `thinking.type: "enabled"` + `budget_tokens` | ≤4096→`low`，≤16384→`medium`，更高→`high` |
| `thinking.type: "disabled"` | 显式传递 `reasoning: { effort: "none" }`，并省略 `summary` |

最终值显示在请求日志的 **推理级别** 列中。

## 入站转换（Messages → Responses）

代理将每个 Anthropic Messages API 请求转换为 Codex Responses API 格式：

| 输入 Messages | 输出 Responses |
| --- | --- |
| 顶层 `system` | `instructions`（文本块通过 `\n\n` 连接） |
| `messages[].role: "system"` | 也折叠到 `instructions` 中 |
| 用户文本 / 图像 | `input_text` / `input_image`（base64 → data URL） |
| 助手文本 | `output_text` |
| 助手 `