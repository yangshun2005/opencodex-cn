---
title: 代理配置
description: 多代理界面、委托时的指导、首选模型、回退链、同步原生默认值和工作量上限。
---

代理设置管理着 Codex 所宣传的协作界面，以及 opencodex 如何提示、路由和限制委托的工作。

## 代理字段

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `multiAgentMode?` | `"v1" \| "default" \| "v2"` | `"default"` | `v1` 将所有模型标记为 v1；`v2` 将所有模型标记为 v2。`default` 恢复上游固定版本（Sol/Terra — v2，Luna — v1），对于其余模型则遵循原生标志 `multi_agent_v2`。适用于新会话。 |
| `subagentModels?` | `string[]` | `gpt-5.5`, `gpt-5.6-sol`, `gpt-5.6-terra`, `gpt-5.6-luna`, `gpt-5.4-mini` | 最多五个裸原生 ID、账户限定 ID `<selector>/<native-openai-model>` 或路由 ID `provider/model`，它们会首先显示在子代理选择器中。子代理页面仅提供裸原生 ID 和路由 ID，并在保存时排除精确的账户限定选项；如需精确选择，请使用 `ocx agent subagents set` 或编辑配置文件。显式的空列表会被保留。 |
| `injectionModel?` | `string` | — | 代理首选的原生或路由模型，代理会将其用于自身的 v2 指导。 |
| `injectionEffort?` | `string` | — | 首选的工作量（`low`–`ultra`），仅与 `injectionModel` 一起使用时才有意义。 |
| `injectionPrompt?` | `string` | — | 替换 v2 的内置指导正文。支持 `{{model}}`、`{{effort}}`、`{{roster}}` 和 `{{fallback}}`。配置了 `injectionModel` 即可显示自定义提示词。 |
| `multiAgentGuidanceEnabled?` | `boolean` | `true` | 仅控制 opencodex 自身为 v1/v2 编写的开发者指导；不改变代理的原生默认值、工具、路由、名册和工作量上限。 |
| `syncCodexSubagentDefaults?` | `boolean` | `false` | 允许在同步/重启时将 `injectionModel` 以及（如果存在）`injectionEffort` 写为 Codex 的原生默认值。需要 `injectionModel`。 |
| `subagentModelFallback?` | `string[]` | `[]` | 用于生成的子轮次的全局回退模型，按优先级顺序排列。 |
| `subagentModelFallbackByModel?` | `Record<string, string[]>` | `{}` | 按请求的主模型键控的模型回退链。这是按角色存储回退元数据的受支持位置；`$CODEX_HOME/agents/*.toml` 中的 `model_fallback` 字段仅作为旧版支持，并会导致 Codex 0.146+ 跳过该角色（#1190）。 |
| `subagentModelFallbackPollMs?` | `number` | `60000` | 可用性探测的缓存间隔。低于 1000 毫秒的值将恢复为默认值。 |
| `effortCap?` | `string` | — | 符合条件的 v2 主轮次和标记的生成子轮次的硬性工作量上限。接受 `low`–`ultra`。 |
| `subagentEffortCap?` | `string` | — | 仅适用于生成子轮次的额外上限。如果两个上限均适用，则取较低者。 |

通过仪表板或 `ocx v2 status|on|off|mode <v1|default|v2>|threads <n>` 管理界面。模式更改适用于新会话。`maxConcurrentThreadsPerSession` 是 `PUT /api/v2` 的字段，而不是 `config.json` 的键；`ocx v2 threads <n>` 在启用 v2 后，会将 `max_concurrent_threads_per_session` 写入 `$CODEX_HOME/config.toml` 的 `[features.multi_agent_v2]` 部分。

管理 API 提供 `GET`/`PUT /api/v2`、`/api/injection-model`、`/api/effort-caps`、`/api/subagent-models` 和 `/api/subagent-model-fallback`。注入模型的更新是部分更新；此 API 上的自定义提示词通过 `prompt` 字段传递。

## 名册与指导

有效的 v2 名册是已配置的、在选择器中可见的、按优先级排序的前五个模型，这些模型需兼容 v2 并存在于注入的目录中。对于 v2，如果上游固定版本为 `"v2"`、`null` 或完全不存在，则该条目被视为有效；实际的 `"v1"` 固定版本会排除该模型。被排除的条目仍会保留在配置中，以便日后重新变为有效。

界面定义基于工具的形式。命名空间的 `spawn_agent` 与 `send_input`、`resume_agent` 或 `close_agent` 一起使用是 v1。扁平的 `spawn_agent` 与 `send_message`、`followup_task`、`interrupt_agent` 或 `list_agents` 一起使用是 v2。

对于 v1，指导仅是主动文本，且仅在 `max` 或 `ultra` 级别。对于 v2，仅当存在首选模型、有效名册或回退链时，才会添加代理编写的开发者消息。内置的 v2 指导限制为 700 个字符，并在必要时首先移除名册。指导会根据重放前缀去重，并插入到最终的 `compaction_trigger` 之前。

`injectionModel` 和 `injectionEffort` 仅具建议性质，除非启用了原生默认值同步。内置的 v2 文本要求 Codex 在 `spawn_agent` 中使用 `fork_turns: "none"` 传递支持的模型和工作量覆盖项。在自定义 `injectionPrompt` 中，缺失的值将替换为空字符串。

## 同步 Codex 原生默认值

当该选项启用时，`syncCodexSubagentDefaults` 会写入标记拥有的 `[agents] default_subagent_model` 和 `default_subagent_reasoning_effort` 字段。已存在的用户拥有的目标字段被视为冲突并保持优先；部分或不明确的 TOML 条目会报错关闭。清除 `injectionModel` 也会同时清除此选择加入项。这些默认值仅影响新的 Codex 任务，本身并不会强制系统委托工作。

## 回退链

生成子轮次的回退顺序如下：

1. 请求的主模型；
2. 来自 `subagentModelFallbackByModel` 的模型链（键为主模型）；然后
3. 全局的 `subagentModelFallback` 条目。

角色的模型回退链应存储在 opencodex 配置中。`$CODEX_HOME/agents/*.toml` 中的 `model_fallback` 条目会导致 Codex 0.146+ 将整个角色文件作为未知字段拒绝并跳过该角色（#1190）。为保持向后兼容性，仍会读取 TOML 中已废弃的 `model_fallback` 行，但 `ocx doctor` 会将其标记出来。

opencodex 会跳过已禁用、未路由、不健康、处于冷却期或已达到配额阈值的候选者。可用性快照会按照 `subagentModelFallbackPollMs` 进行缓存。加密的子任务可能会将链限制为规范的本地 ChatGPT 目标；如果它们都无法读取加密的有效载荷，请求将失败，而不是将不可读的密文发送到外部。

```json
{
  "multiAgentMode": "v2",
  "subagentModels": ["gpt-5.5", "anthropic/claude-sonnet-5"],
  "injectionModel": "gpt-5.5",
  "injectionEffort": "high",
  "syncCodexSubagentDefaults": true,
  "subagentModelFallback": ["gpt-5.4-mini"],
  "subagentModelFallbackByModel": {
    "gpt-5.5": ["gpt-5.4-mini"]
  },
  "subagentModelFallbackPollMs": 60000,
  "subagentEffortCap": "high"
}
```

## 工作量上限

上限仅适用于 v2 协作功能：当主轮次的工具带有 v2 界面时，该主轮次符合条件；当子轮次带有 codex-rs 的精确标记 `x-openai-subagent: collab_spawn` 或 `x-codex-turn-metadata` 中的 `"subagent_kind": "thread_spawn"` 时，即使叶子工具不再显示协作，该子轮次也符合条件。v1 主轮次、`multiAgentMode: "v1"`、压缩、审查和记忆整合轮次不受这些上限限制。

上限只能降低工作量。它们会将值降低到不高于上限的最高声明档位。如果模型没有工作量控制，或者没有受支持的档位能适配在上限之下，opencodex 会移除工作量字段，并允许提供商应用其自身的默认值。`max` 和 `ultra` 会被接受，尽管仪表板仅提供 `low`–`xhigh`。

如需面向初学者解释 v1、default 和 v2 行为的说明性选项，请参阅[子代理界面](/guides/sub-agent-surface/)。