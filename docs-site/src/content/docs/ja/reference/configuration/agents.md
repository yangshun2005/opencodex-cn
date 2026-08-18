---
title: 代理配置
description: 多代理界面、委派指南、优先模型、回退链、原生与默认同步，以及工作量上限。
---

代理设置控制着要宣传哪些 Codex 协作界面，以及 opencodex 如何指导、路由和限制委派的工作。

## 代理字段

| 字段 | 类型 | 默认值 | 含义 |
| --- | --- | --- | --- |
| `multiAgentMode?` | `"v1" \| "default" \| "v2"` | `"default"` | `v1` 将所有目录模型标记为 v1。 `v2` 将所有模型标记为 v2。 `default` 恢复上游固定版本（Sol/Terra v2、Luna v1），否则遵循原生的 `multi_agent_v2` 标志。适用于新会话。 |
| `subagentModels?` | `string[]` | `gpt-5.5`、`gpt-5.6-sol`、`gpt-5.6-terra`、`gpt-5.6-luna`、`gpt-5.4-mini` | 最多 5 个裸原生 ID、账户限定 `<selector>/<native-openai-model>` ID 或路由的 `provider/model` ID，可在子代理选择器中优先显示。子代理页面仅允许选择裸原生 ID 和路由 ID，保存时会排除精确的账户限定选择。对于精确选择，请使用 `ocx agent subagents set` 或直接编辑配置。显式空列表也会被保留。 |
| `injectionModel?` | `string` | — | 用于代理创建的 v2 委派指南中的首选原生或路由子代理模型。 |
| `injectionEffort?` | `string` | — | 首选工作量（`low` 到 `ultra`）。仅在 `injectionModel` 下有意义。 |
| `injectionPrompt?` | `string` | — | 替换内置的 v2 指南正文。支持 `{{model}}`、`{{effort}}`、`{{roster}}`、`{{fallback}}`。如果设置了 `injectionModel`，则会生成自定义提示。 |
| `multiAgentGuidanceEnabled?` | `boolean` | `true` | 仅控制 opencodex 创建的 v1/v2 开发者指南。不会更改原生代理默认值、工具、路由、名册或工作量上限。 |
| `syncCodexSubagentDefaults?` | `boolean` | `false` | 选择在同步/重启期间将 `injectionModel` 和可选的 `injectionEffort` 写入为 Codex 的原生默认值。需要 `injectionModel`。 |
| `subagentModelFallback?` | `string[]` | `[]` | 生成的子轮次的优先全局回退模型。 |
| `subagentModelFallbackByModel?` | `Record<string, string[]>` | `{}` | 以请求的主模型 ID 为键的按模型回退链。这是按角色回退元数据的推荐位置。将 `model_fallback` 写入 Codex 的代理 TOML 会导致 Codex 0.146+ 跳过该角色（#1190）。 |
| `subagentModelFallbackPollMs?` | `number` | `60000` | 可用性探测的缓存间隔。小于 1000 毫秒的值将恢复为默认值。 |
| `effortCap?` | `string` | — | 满足 v2 主轮次和标记子轮次条件的硬性上限。接受 `low` 到 `ultra`。 |
| `subagentEffortCap?` | `string` | — | 仅针对生成的子轮次的额外上限。如果同时应用两个上限，则取较低者。 |

通过仪表板或 `ocx v2 status|on|off|mode <v1|default|v2>|threads <n>` 管理界面。模式更改适用于新会话。 `maxConcurrentThreadsPerSession` 是 `PUT /api/v2` 字段，不是 `config.json` 键。 `ocx v2 threads <n>` 在 v2 启用后，将 `max_concurrent_threads_per_session` 写入 Codex 的 `$CODEX_HOME/config.toml` 中的 `[features.multi_agent_v2]` 下。

管理 API 公开了 `GET`/`PUT /api/v2`、`/api/injection-model`、`/api/effort-caps`、`/api/subagent-models` 和 `/api/subagent-model-fallback`。注入模型更新是部分的。自定义提示是该 API 的 `prompt` 字段。

## 名册与指南

有效的 v2 名册是前 5 个模型，这些模型与 v2 兼容，存在于注入目录中，已配置，在选择器中可见，并按优先级排序。V2 资格将显式的 `"v2"`、`null` 或缺失的上游固定版本视为合格。实际的 `"v1"` 固定版本被排除。被排除的条目会保留在配置中，因此以后可能符合资格。

表面检测使用工具形状。具有 `send_input`、`resume_agent` 或 `close_agent` 的命名空间 `spawn_agent` 是 v1。具有 `send_message`、`followup_task`、`interrupt_agent` 或 `list_agents` 的扁平 `spawn_agent` 是 v2。

V1 指南仅在 `max` 或 `ultra` 下是主动文本。V2 仅在存在优先模型、合格名册或回退链时，才会收到代理创建的开发者消息。内置的 v2 指南有 700 字符的预算，必要时会首先删除名册。指南在重放前缀中会去重，并在后续的 `compaction_trigger` 之前插入。

`injectionModel` 和 `injectionEffort` 是建议，除非启用了原生默认同步。内置的 v2 文本要求 Codex 使用 `fork_turns: "none"` 将支持的模型/工作量覆盖传递给 `spawn_agent`。自定义 `injectionPrompt` 会将缺失值替换为空字符串。

## 原生 Codex 默认同步

启用后，`syncCodexSubagentDefaults` 会写入标记器拥有的 `[agents] default_subagent_model` 字段和 `default_subagent_reasoning_effort` 字段。现有的未标记的用户拥有的目标字段被视为冲突，并继续具有权限。部分或模糊的 TOML 写入将失败关闭。清除 `injectionModel` 也会清除选择加入。这些默认值影响新创建的 Codex 任务，并且本身不会触发委派。

## 回退链

生成的子轮次的回退顺序如下：

1. 请求的主模型。
2. 通过 `subagentModelFallbackByModel` 按模型链（以主模型为键）；然后
3. 全局 `subagentModelFallback` 条目。

按角色的回退链应放在 opencodex 配置中。将 `model_fallback` 写入
`$CODEX_HOME/agents/*.toml` 会导致 Codex 0.146+ 将整个角色文件作为未知字段
拒绝，并跳过该角色（#1190）。TOML 中的旧版 `model_fallback` 行为了向后兼容
仍会被读取，但 `ocx doctor` 会标记它。

opencodex 会跳过无效、无法路由、异常、处于冷却期或达到配额阈值的候选者。可用性快照会针对 `subagentModelFallbackPollMs` 进行缓存。加密的子任务可以将链限制为规范的原生 ChatGPT 目标。如果没有人能读取加密的有效载荷，请求将失败，而不是将不可读的密文路由到其他地方。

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

## 推理负载上限

上限仅适用于 v2 协作功能。当主轮次的工具公开 v2 时，它符合条件，而子轮次即使叶子工具不再公开协作，只要其 `x-codex-turn-metadata` 包含准确的 codex-rs `x-openai-subagent: collab_spawn` 或 `"subagent_kind": "thread_spawn"` 标记，就符合条件。V1 主轮次、`multiAgentMode: "v1"`、压缩、审查和内存整合轮次会绕过上限。

上限仅降低工作量。它们会吸附到上限或低于上限所宣传的最高档位。如果模型没有工作量控制，或者没有支持的档位匹配，opencodex 会移除工作量并应用提供商的默认值。 `max` 和 `ultra` 被接受，但仪表板提供 `low` 到 `xhigh`。

有关 v1、默认和 v2 行为的初学者说明，请参阅“[子代理界面](/guides/sub-agent-surface/)”。