---
title: 子代理表面 (v1 / 基础 / v2)
description: 控制 Codex 如何在所有模型中生成和管理子代理。
---

## 什么是子代理

子代理是主代理可以为聚焦任务创建的独立 Codex 工作器。它们拥有自己的上下文和工具，因此可以并行执行多个独立任务。opencodex 控制哪些 Codex 协作表面公开这些工作器、Codex 提供给工作器的模型，以及失败的模型如何回退。它不决定主代理何时需要委派。

## 模式

为**新会话**选择模式。现有会话会保留其开始时的表面。

| 模式 | Codex 获得的内容 | 谁应该选择它 |
| --- | --- | --- |
| **v1** | 经典命名空间下的 `spawn_agent`、`send_input`、`resume_agent` 和 `close_agent` 工具。生成操作可以直接选择不同的模型。 | 需要跨不同提供商进行可靠委派的初学者，尤其是从原生路由而来的子任务。 |
| **基础** (默认) | 上游模型固定：GPT-5.6 Sol/Terra 使用 v2，Luna 使用 v1，未固定的模型遵循 Codex 的 `multi_agent_v2` 功能标志。 | 大多数用户。在不进行全局强制的情况下，遵循 Codex 为每个模型设计的表面。 |
| **v2** | 扁平化的 `spawn_agent`、`send_message`、`followup_task`、`interrupt_agent` 以及代理列表工具（支持并发会话）。 | 需要新的并发工作流，并理解模型继承和下方加密任务限制的用户。 |

:::tip[不确定？]
从**基础**开始。如果跨提供商的委派需要按预期工作，请选择 **v1**。仅当所有目录条目都需要特定新会话模型时，才强制使用 **v2**。
:::

## 工作原理

所选模式控制 Codex 读取的所有目录条目中的 `multi_agent_version` 字段。

- **v1** 为所有模型标记 `multi_agent_version = "v1"`。
- **基础** 恢复上游固定。未固定的条目遵循原生 `multi_agent_v2` 功能标志。
- **v2** 为所有模型标记 `multi_agent_version = "v2"`。除非启用了 **将 ChatGPT 保持为 v1**，在这种情况下，ChatGPT 原生行保持为 `"v1"`，而路由/组合行变为 `"v2"`。

opencodex 将此作为最终步骤应用于实时 `/v1/models` 目录和磁盘同步目录。因此，模式更改会一致地影响新创建的应用程序、CLI 和 TUI 会话。

对于 v2 名册，资格有三种状态：标记为 `"v2"` 的条目、显式设置为 `null` 的条目，或没有 `multi_agent_version` 字段的条目均符合条件。纯正的 `"v1"` 固定被排除，因为它们表明模型属于其他协作表面。

## 委派模型与推理负载

仪表板上的 **子代理委派** 控制三个相关设置。

- `injectionModel` 是 opencodex 指南中指定的首选工作器模型。
- `injectionEffort` 是请求该模型时可选的 `reasoning_effort`。
- `injectionPrompt` 替换内置的 v2 指南文本。

`multiAgentGuidanceEnabled` 默认开启，是 opencodex 在两个表面上创建的指南的主开关。关闭它会抑制 v2 指定块和 v1 主动文本。

这些是对主代理的指令，而非对代理端生成路由器的指令。在 v2 中，全历史分叉继承父模型，并拒绝模型或工作量覆盖。因此，指南指示 Codex 在传递 `model` 或 `reasoning_effort` 时使用 `fork_turns: "none"`（或正的部分轮次计数，如 `"3"`），并使任务消息自包含。

自定义 `injectionPrompt` 文本可以使用以下四个占位符。

| 占位符 | 替换为 |
| --- | --- |
| `{{model}}` | 此请求的有效首选模型。无选择器的原生 `injectionModel` 仅在请求本身指定显式账户选择器时，才会使用该账户选择器进行限定。无选择器的值如果无法解析或不明确，则为空字符串；显式账户限定或路由的 ID 即使无法解析也会保留 |
| `{{effort}}` | 设置的 `injectionEffort`，或空字符串 |
| `{{roster}}` | 解析后的选择器显示，表面兼容的名册 |
| `{{fallback}}` | 设置的全局回退指南 |

内置 v2 指南的预算为 700 个字符。如果超出预算，opencodex 会首先删除名册，而不是截断核心生成指令。内置指南仅在首选模型、合格名册或回退链解析后才会启动。自定义提示在设置 `injectionModel` 时生成，如果无法唯一解析无选择器的值，则 `{{model}}` 为空字符串。

在 v1 中，opencodex 仅在 `max` 或 `ultra` 工作量下插入上游风格的主动委派指南。v1 不添加首选模型、名册、回退列表或自定义提示。

默认关闭的 `syncCodexSubagentDefaults` 选项与指南分开。当 opencodex 拥有活动 Codex 路由时，同步或重启可以将所选值作为标记拥有的 `[agents] default_subagent_model` 和 `default_subagent_reasoning_effort` 条目写入 Codex TOML。opencodex 仅更新或删除带有该标记的字段。如果任一目标字段是用户拥有的，则该对将保持不变，而不是部分写入。不明确的 TOML 将被拒绝且不写入。外部提供商管理器和用户拥有的根路由仍然具有权限。

## 回退链

对于生成的工作器，opencodex 构建以下优先级：

1. 请求的主模型。
2. 根据 opencodex 配置中的 `subagentModelFallbackByModel` 按模型划分的链（以请求的主模型为键）。
3. opencodex 配置中的全局 `subagentModelFallback` 列表。

按角色划分的回退链应放在 opencodex 配置中，而不是 `$CODEX_HOME/agents/*.toml` 中。Codex 0.146+ 严格反序列化代理角色文件，并将 `model_fallback` 作为未知字段拒绝，导致整个角色定义被跳过（#1190）。opencodex 为了向后兼容仍能读取 TOML 中的旧版 `model_fallback` 行，但 `ocx doctor` 会发出警告，且 Codex 本身会忽略受影响的角色。

重复的模型 ID 会被删除，同时保留首次出现的 ID。在选择过程中，opencodex 会跳过以下候选：已禁用、无法路由、由无效提供商支持、标记为异常、处于冷却期、没有可用的池化 Codex 账户，或超过设置的配额阈值。可用性探测会针对 `subagentModelFallbackPollMs` 进行缓存（默认为 60 秒）。

回退不会使不兼容的加密任务变得可读。如果子任务是为 ChatGPT 加密的，则选择将限于规范的本地 ChatGPT 目标，即使外部模型在链中更靠前。

## 加密的 v2 任务传递

Codex 只能将 v2 原生路由的子任务作为后端加密的 `encrypted_content` 发送。该负载可由原生 ChatGPT 后端读取，但外部提供商无法读取。这是一个已知的 [#92限制](https://github.com/lidge-jun/opencodex/issues/92)。

opencodex 会安全失败，而不是转发空任务或不可读任务。

- 直接的非原生路由返回 HTTP 400。
`error.code = "unreadable_encrypted_agent_task"`，且不会回显密文。
- 在组合中，仅考虑该任务的规范原生 ChatGPT 目标（包括重试）。如果没有
可用，则返回相同的 400 错误。
- 可读的明文任务保持正常的路由和回退行为。

恢复选项包括：选择原生 ChatGPT 子任务、向组合添加原生 ChatGPT 目标、使用 v1 进行异构提供商委派，或在控制调用方时将任务作为明文 v2 `agent_message` 内容重新发送。

实验性的 `agentTaskRecovery` 默认禁用。显式启用后，可以通过向固定的 ChatGPT 端点发送额外的认证请求来恢复此格式，但这会增加配额和延迟，并依赖非公开的后端行为。失败时保持传统的 `unreadable_encrypted_agent_task`。更多详情请参阅[英文版配置参考](/reference/configuration/agents/#encrypted-v2-task-recovery)。

## 更改模式

### GUI

- **仪表板** → 第一个统计单元格：选择 **v1**、**基础** 或 **v2**。
- **模型** → 顶行的分段控件：选择相同的全局模式。
- **仪表板** → **子代理委派**：设置指南模型/工作量和原生默认选项。
- **子代理**：选择并排序名册，配置全局回退链。

### CLI

使用 `ocx v2` 进行协作表面和原生功能设置。

```bash
ocx v2 status
ocx v2 mode v1
ocx v2 mode default
ocx v2 mode v2
ocx v2 threads 8
```

使用 `ocx agent` 进行委派、名册、工作量上限和回退设置。

```bash
ocx agent status
ocx agent injection set --model anthropic/claude-sonnet-5 --effort xhigh
ocx agent subagents set gpt-5.6-sol,anthropic/claude-sonnet-5
ocx agent fallback set gpt-5.4-mini,xai/grok-4.5 --poll-ms 60000
ocx agent effort set --subagent max
```

传递 `-` 以清除可空的 `ocx agent injection` 值，或对名册或回退列表使用相关的 `clear` 操作。有关所有命令系列，请参阅 [CLI 参考](/reference/cli/)。

### API

管理 API 公开匹配的 `GET` 和 `PUT` 端点。

| 端点 | 管理 |
| --- | --- |
| `/api/v2` | 表面模式、原生功能标志和线程设置 |
| `/api/injection-model` | 首选模型、工作量、自定义提示、指南以及原生与默认同步 |
| `/api/effort-caps` | 主代理和子代理的工作量上限 |
| `/api/subagent-models` | 最多 5 个模型的有序列表 |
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

### 选择委派模型会强制 Codex 生成委派模型吗？

不会。指南可以推荐模型，原生默认同步可以提供 Codex 的默认值，但是否委派由主代理决定。

### 为什么 v2 子任务使用了父模型？

全历史的 v2 分叉继承父模型。在传递模型或工作量覆盖之前，请使用将 `fork_turns` 设置为 `"none"` 的生成操作，或使用正的部分计数。

### 为什么我设置的模型不在 v2 名册中？

它可能在选择器中被隐藏、超过了 5 个模型的显示限制、从目录中缺失，或被固定为 v1。标记为 `"v2"`、`null` 或不存在的表面值均符合条件。实际的 `"v1"` 固定则不符合。

### 模式更改会影响正在运行的会话吗？

不会。更改模式后，请启动新的 Codex 会话。如果长时间运行的应用程序主机仍显示旧的目录状态，请运行 `ocx sync` 并重启该 Codex 表面。

### 推理负载

`injectionEffort` 仅影响委派工作器的指南，并在显式启用时影响原生 Codex 子代理默认值。父会话的工作量不变。`ultra` 是面向客户端的最高层，Codex 会将其转换为 `max`。然后，opencodex 会映射或限制所选提供商的值。

### 上下文上限

模型上下文上限独立于子代理模式。在“模型”页面设置。原生 OpenAI 模型保留其实际上下文窗口。