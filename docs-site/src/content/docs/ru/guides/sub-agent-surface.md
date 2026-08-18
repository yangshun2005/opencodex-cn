---
title: 子代理表面（v1 / base / v2）
description: 管理 Codex 如何为所有模型创建和维护子代理。
---

## 什么是子代理

子代理是 Codex 的一个独立工作进程，主代理可以为特定任务创建它。它拥有自己的上下文和工具，因此多个独立任务可以并行运行。opencodex 管理 Codex 为这些工作进程暴露哪种协作表面、Codex 为它们提供哪些模型，以及模型失败时如何执行回退。主代理具体何时应委派任务，opencodex 不参与决策。

## 模式

模式是为**新会话**选择的。已运行的会话会保留其启动时的表面。

| 模式 | Codex 获得什么 | 适用对象 |
| --- | --- | --- |
| **v1** | 经典的命名空间工具 `spawn_agent`、`send_input`、`resume_agent` 和 `close_agent`。Spawn 可以立即选择不同的模型。 | 需要跨不同提供商进行可靠委派的新手，尤其是对于 native-to-routed 的后代。 |
| **base**（默认） | 上游模型固定：GPT-5.6 Sol/Terra 使用 v2，Luna 使用 v1，未固定的模型遵循 Codex 的功能开关 `multi_agent_v2`。 | 大多数用户。此模式遵循每个模型的预期表面，不全局强制一种。 |
| **v2** | 扁平工具 `spawn_agent`、`send_message`、`followup_task`、`interrupt_agent` 和 agent-list，支持并发会话。 | 需要新的并发工作流并理解模型继承和下方加密任务限制的用户。 |

:::tip[不确定？]
从 **base** 开始。当跨提供商委派需要可预测地工作时，选择 **v1**。仅当您明确需要其针对每个目录条目的新会话模型时，才强制启用 **v2**。
:::

## 工作原理

所选模式管理 Codex 读取的每个目录条目中的 `multi_agent_version` 字段：

- **v1** 为每个模型写入 `multi_agent_version = "v1"`。
- **base** 恢复上游固定。没有固定的条目行为由功能开关 `multi_agent_v2` 决定。
- **v2** 为每个模型写入 `multi_agent_version = "v2"`，除非启用了 **将 ChatGPT 保留在 v1** 模式：原生 ChatGPT 条目保持 `"v1"`，而可路由和组合条目保持 `"v2"`。

opencodex 将此作为最终步骤应用于实时目录 `/v1/models` 和同步到磁盘的目录。因此，切换模式会同样影响新的 App、CLI 和 TUI 会话。

对于 v2 名册，允许三种条目状态：`"v2"` 标记、显式 `null` 或缺少 `multi_agent_version` 字段。真正的 `"v1"` 固定会排除该条目，因为它直接表明该模型属于不同的协作表面。

## 委派模型和 effort

仪表板中的 **子代理委派** 部分管理三个相关设置：

- `injectionModel` — opencodex 在 guidance 中提及的首选工作进程模型。
- `injectionEffort` — 为该模型请求的可选 `reasoning_effort`。
- `injectionPrompt` — 替换 v2 的内置 guidance 文本。

`multiAgentGuidanceEnabled` 默认启用，是 opencodex 在两种表面上自行编写的 guidance 消息的主开关。如果禁用它，v2 designation 块和 v1 的 proactive 文本都会被抑制。

这些是给主代理的指令，而不是 proxy-side spawn 路由器。在 v2 上，完整的历史分支将继承父模型并拒绝模型或 effort 覆盖。因此，guidance 要求 Codex 在传递 `model` 或 `reasoning_effort` 时使用 `fork_turns: "none"`（或正的部分轮数，例如 `"3"`），并使任务消息自包含。

自定义 `injectionPrompt` 可以使用所有四个占位符：

| 占位符 | 替换值 |
| --- | --- |
| `{{model}}` | 当前请求的有效首选模型。没有选择器的原生 `injectionModel` 仅当请求本身明确指定账户选择器时才会获得账户限定符。未解析或不明确的非选择器值将替换为空字符串；未解析的明确按账户限定或可路由的 ID 保持不变 |
| `{{effort}}` | 配置的 `injectionEffort` 或空字符串 |
| `{{roster}}` | 解析后的名册，在 picker 中可见且与表面兼容 |
| `{{fallback}}` | 配置的全局回退 guidance |

v2 的内置 guidance 限制为 700 个字符。如果超出，opencodex 首先移除名册，而不是截断 spawn 的核心指令。仅当首选模型、有效名册或回退链解析成功时，才会包含内置 guidance。配置了 `injectionModel` 就足以显示自定义 prompt；如果无法明确解析非选择器值，`{{model}}` 将替换为空字符串。

在 v1 上，opencodex 仅在 effort 级别为 `max` 或 `ultra` 时注入上游风格的主动委派 guidance。它不会在 v1 上添加首选模型、名册、回退列表和自定义 prompt。

默认关闭的 `syncCodexSubagentDefaults` 选项与 guidance 分开。当 opencodex 拥有活动的 Codex 路由时，同步或重启可以将所选值作为标记拥有的字段 `[agents] default_subagent_model` 和 `default_subagent_reasoning_effort` 写入 Codex TOML。opencodex 仅更新或删除由其标记标记的字段。如果任何目标字段属于用户，则该对保持不变而不是部分写入；不明确的 TOML 将被拒绝而不写入。外部提供商管理器和用户拥有的根路由也保持优先。

## 回退链

对于生成的工作进程，opencodex 构建以下优先级顺序：

1. 请求的主模型。
2. 来自 opencodex 配置中 `subagentModelFallbackByModel` 的模型链，键为请求的主模型。
3. opencodex 配置中的全局列表 `subagentModelFallback`。

角色的模型回退链应存储在 opencodex 配置中，而不是 `$CODEX_HOME/agents/*.toml` 中。Codex 0.146+ 严格反序列化代理角色文件，并拒绝 `model_fallback` 作为未知字段，导致整个角色定义被跳过（#1190）。opencodex 仍会读取 TOML 中的旧版 `model_fallback` 行以实现向后兼容，但 `ocx doctor` 会对其发出警告，而 Codex 本身会忽略受影响的角色。

重复的模型 id 会被移除，保留首次出现的。在选择时，opencodex 会跳过已禁用、不可路由、依赖已禁用提供商、标记为不健康、处于冷却期、没有可用 pooled Codex 账户或超出配置配额阈值的候选者。可用性探测结果会缓存 `subagentModelFallbackPollMs`（默认 60 秒）。

回退不会使不兼容的加密任务变得可读。当子任务为 ChatGPT 加密时，选择仅限于规范的 ChatGPT 原生目标，即使外部模型在链中出现得更早。

## v2 加密任务投递

Codex 只能将来自 native-to-routed 路径的 v2 子任务作为后端加密的 `encrypted_content` 发送。此负载可由 ChatGPT 原生后端读取，但不能由外部提供商读取。这是一个已知限制 [#92](https://github.com/lidge-jun/opencodex/issues/92)。

opencodex 安全终止，不会转发空或不可读的任务：

- 直接的非原生路由返回 HTTP 400，带有 `error.code = "unreadable_encrypted_agent_task"`，并且不会将密文反射回去。
- 此类任务的组合仅考虑规范的 ChatGPT 原生目标，包括重试。如果没有合适的目标，则返回相同的 HTTP 400。
- 可读的明文任务保留正常的路由和回退行为。

恢复选项：选择原生 ChatGPT 子代理，将原生 ChatGPT 目标添加到组合中，使用 v1 在异构提供商之间进行委派，或者如果您控制调用方，则重新将任务作为明文发送到 v2 `agent_message` 内容中。

实验性选项 `agentTaskRecovery` 默认关闭。显式启用后，它可以通过向固定的 ChatGPT endpoint 发出额外的认证请求来恢复此格式，但会消耗配额、增加延迟并依赖私有后端行为。任何失败都会保留先前的 `unreadable_encrypted_agent_task` 错误。详细信息请参阅[英文配置参考](/reference/configuration/agents/#encrypted-v2-task-recovery)。

## 如何切换模式

### GUI

- **仪表板** → 第一个统计单元格：选择 **v1**、**base** 或 **v2**。
- **模型** → 顶行的分段开关：选择相同的全局模式。
- **仪表板** → **子代理委派**：设置 guidance 的模型/effort，并为 native-default 选择加入。
- **子代理**：选择并排序名册，并配置全局回退链。

### CLI

对于协作表面和原生功能设置，使用 `ocx v2`：

```bash
ocx v2 status
ocx v2 mode v1
ocx v2 mode default
ocx v2 mode v2
ocx v2 threads 8
```

对于委派、名册、effort 上限和回退设置，使用 `ocx agent`：

```bash
ocx agent status
ocx agent injection set --model anthropic/claude-sonnet-5 --effort xhigh
ocx agent subagents set gpt-5.6-sol,anthropic/claude-sonnet-5
ocx agent fallback set gpt-5.4-mini,xai/grok-4.5 --poll-ms 60000
ocx agent effort set --subagent max
```

要清除 `ocx agent injection` 的可空值，请传递 `-`，或使用相应的 `clear` 操作来清除名册或回退列表。完整的命令族构成请参阅 [CLI 参考](/reference/cli/)。

### API

管理 API 提供相应的 `GET` 和 `PUT` endpoint：

| Endpoint | 管理内容 |
| --- | --- |
| `/api/v2` | 表面模式、原生功能开关和线程设置 |
| `/api/injection-model` | 首选模型、effort、自定义 prompt、guidance 和 native-default 同步 |
| `/api/effort-caps` | 主代理和子代理的 effort 上限 |
| `/api/subagent-models` | 最多五个模型的有序名册 |
| `/api/subagent-model-fallback` | 全局回退顺序和轮询间隔 |

例如：

```bash
curl -X PUT http://localhost:10100/api/v2 \
  -H 'Content-Type: application/json' \
  -d '{"multiAgentMode":"v2"}'

curl -X PUT http://localhost:10100/api/injection-model \
  -H 'Content-Type: application/json' \
  -d '{"model":"anthropic/claude-sonnet-5","effort":"xhigh"}'
```

## 常见问题解答

### 选择委派模型会强制 Codex 生成它吗？

不会。Guidance 可以推荐模型，native-default 同步可以为 Codex 设置默认值，但是否委派任务的决定仍由主代理做出。

### 为什么我的 v2 子代理使用了父模型？

v2 上的完整历史分支会继承父模型。在传递模型或 effort 覆盖之前，请使用将 `fork_turns` 设置为 `"none"` 或正的部分轮数的 spawn。

### 为什么我配置的模型没有出现在 v2 名册中？

它可能在 picker 中被隐藏、超出五个模型的限制、在目录中缺失或固定为 v1。允许使用 `"v2"`、`null` 或缺少表面字段的值；不允许真正的 `"v1"` 固定。

### 切换模式会影响已运行的会话吗？

不会。切换模式后，请启动新的 Codex 会话。如果长期运行的 App 主机仍显示过时的目录状态，请执行 `ocx sync` 并重启相关的 Codex 表面。

### Reasoning effort

`injectionEffort` 仅影响委派工作进程的 guidance，并且如果显式启用，还会影响 Codex 中的原生子代理默认值。它不影响父会话的 effort。`ultra` 是 Codex 转换为 `max` 的顶级客户端层；然后 opencodex 会将此值映射或限制到所选提供商。

### 上下文上限

模型的上下文限制独立于子代理模式。请在“模型”页面进行配置；OpenAI 原生模型保留其真实的上下文窗口。