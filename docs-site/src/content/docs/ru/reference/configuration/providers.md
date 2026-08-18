---
title: 提供商配置
description: 提供商记录、认证、端点、模型目录、配额、上下文上限和提供商特定选项。
---

提供商告知 opencodex 模型位于何处、它运行在哪个 wire-adapter 上，以及请求如何进行身份验证。

## 与提供商相关的高级字段

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `providers` | `Record<string, OcxProviderConfig>` | — | 提供商名称到提供商配置的映射。 |
| `openaiProviderTierVersion?` | `2` | 由迁移设置 | 标记考虑模式的统一 OpenAI 投影已完成。 |
| `disabledModels?` | `string[]` | — | 从 Codex 目录和 `/v1/models` 中隐藏但未阻止直接代理调用的模型。路由 ID 会从列表中移除。账户限定的原生 ID 仅隐藏该选择器的字符串；裸原生 GPT ID 会隐藏该模型的裸字符串和所有账户选择器的字符串。Models 页面仅显示裸原生和路由字符串；要隐藏单个选择器限定的字符串，请直接设置此配置字段。 |
| `providerContextCaps?` | `Record<string, number>` | `{}` | Codex 可见的按提供商的上下文上限。上限只能降低已知的上下文窗口。 |
| `contextCapValue?` | `number` | `350000`` | 仪表板中上下文上限控件的默认值。更改时，该值将应用于所有可路由的提供商——包括那些没有现有 `providerContextCaps` 条目的提供商——仅在“应用于所有可路由提供商”开关启用时生效；否则，每个提供商保留自己的限制。 |
| `codexAccounts?` | `CodexAccount[]` | `[]` | 由 Codex Auth 管理的 ChatGPT/Codex 池账户的元数据。密钥单独存储在 `codex-accounts.json` 中。 |
| `pausedCodexAccountIds?` | `string[]` | `[]` | 在取消暂停之前从池选择中排除的账户，包括如果暂停了主账户 `__main__`。 |
| `codexAccountNamespaces?` | `Record<string, string>` | — | 可选地将任意公共模型选择器映射到已保存的 Codex 账户。当启用账户限定的选择器字符串时，每个具有现有目标的映射都会在 Codex 模型选择器中添加单独的 `<selector>/<native-openai-model>` 行；每行仅使用该账户。如果至少有一个选择器处于活动状态，则裸原生字符串在选择器中隐藏，但其 ID 仍可路由并列为原始 `/v1/models`，除非显式禁用。 |
| `codexAccountPickerEnabled?` | `boolean` | 映射为空时关闭 | 控制从匹配的 `codexAccountNamespaces` 映射创建账户限定的 Codex 选择器行。`true` 允许显示映射的行。如果映射非空但未设置此字段，则出于向后兼容性考虑，该功能被视为启用；如果映射为空，则禁用。`false` 隐藏生成的行并将裸原生字符串返回到选择器，而不会删除映射或禁用精确的 `<selector>/<native-openai-model>` 路由。 |
| `activeCodexAccountId?` | `string` | — | 为下一个请求手动选择的池账户。选择会清除线程亲和性；进行中的请求保留已获取的凭据。 |
| `codexAccountPriorities?` | `Record<string,number>` | — | 每个 Codex 池账户的选择顺序：账户 ID → 从 `-100` 到 `100` 的整数，**数字越大，使用越早**，缺失表示 `0`。这是顺序边界，而非适用性边界：选择会将已适用的账户缩小到仍具有配额余量的最高级别，在该级别内，账户选择 `accountPoolStrategy`。仅当某个级别的所有账户都超过 `autoSwitchThreshold`、处于冷却期、处于软规避状态、暂停或需要重新认证时，该级别才会被跳过；未知使用量永远不会耗尽一个级别。顺序不会使不适用的账户变为可选中，也不会重新绑定已有账户的线程。主账户 `__main__` 平等参与——这正是可以将 Codex Desktop 登录保留到最后的方式。没有条目时，行为保持不变。无效映射将被忽略并在控制台发出警告（顺序被禁用，配置恢复不会触发）。通过 `ocx account priority` 和 Codex Auth 页面管理。 |
| `autoSwitchThreshold?` | `number` | `80` | 基于使用情况的主动切换阈值。`quota` 可以重新评估下一个请求（无论是否绑定任务）；`fill-first` 仅将其用作未绑定分配的耗尽点；常规 `round-robin` 不使用它。评估使用 5 小时、一周和 30 天窗口中最热的一个。`0` 仅禁用基于使用情况的切换，但不禁用未绑定任务的分配或故障恢复。 |
| `accountPoolStrategy?` | `"quota" \| "round-robin" \| "fill-first"` | `"quota"` | 新的/未绑定的 Codex 请求的分配策略。如果请求没有实时亲和性 `(parent thread id, quota scope)`，则视为未绑定；可见的现有任务在代理重启或亲和性重置后可能变为未绑定。`quota` 在没有活动账户时选择已知使用量最低的适用账户，将适用的活动账户保持在 `autoSwitchThreshold` 以下，超过阈值后，可以将未绑定请求或绑定任务的下一个请求转移到使用量较低的适用账户。`round-robin` 均匀分配未绑定请求；`fill-first` 在冷却、不可用或耗尽阈值之前将它们分配给活动账户。 |
| `accountPoolStickyLimit?` | `number` | `1` | 在轮换之前，一次 round-robin 选择中新的/未绑定任务的分配次数。计数器在任务绑定时递增，而不是在上游成功后。范围 1–100；仅当 `accountPoolStrategy` = `round-robin` 时。 |
| `upstreamFailoverThreshold?` | `number` | `3` | 在允许新会话开始故障转移之前，允许连续发生的瞬时故障次数。`0` 禁用此逻辑。对于常规 Responses 请求和原生紧凑发送，在连接之前证明的 DNS/TCP 可用性错误在“提供商，主机”对级别上计数，并且不影响账户健康、账户冷却、线程/会话绑定、活动账户选择或池路由，也不计入此阈值。 |
| `upstreamHostCircuitThreshold?` | `number` | `0` | 可选的熔断器阈值，用于在原生 OpenAI 转发 Responses 和紧凑发送中连接之前证明的 DNS/TCP 故障。`0` 禁用；`1`–`20` 在这么多逻辑请求完成后，为提供商源打开 30 秒冷却期。当熔断器打开时，在账户选择和上游发送之前返回 `503` 和 `Retry-After`；冷却后允许一个半开请求。超时和 HTTP 响应不计入，任何 HTTP 响应都会关闭熔断器。仅适用于没有固定账户的 Codex 池路由；使用 `codexAccountMode: "direct"` 和账户限定选择器时，此方案不活动。 |
| `modelCacheTtlMs?` | `number` | `300000` | 提供商级别 `/models` 缓存的新鲜度窗口。 |
| `cacheRetention?` | `"none" \| "short" \| "long"` | `"short"` | Anthropic 提示缓存策略：禁用、5 分钟临时或 1 小时扩展。 |
| `tokenGuardian?` | `OcxTokenGuardianConfig` | 关闭 | 可选的 Codex 账户主动 OAuth 刷新和预热策略。 |

选择器名称是用户选择的公共标签；opencodex 不赋予它们账户角色语义。`codexAccountNamespaces` 键的长度为 1–64 个字符。它们必须以 ASCII 字母或数字开头和结尾；内部允许字母、数字、`.`、`_` 和 `-`。禁止使用保留的 JavaScript 对象名称。值必须是有效的池账户 ID（内部 `__main__` 除外）或用于 Codex Desktop 账户的 `"@main"`。与提供商以及保留的 `openai` / `combo` / `policy` 的冲突不区分大小写；命名空间组合或路由配置文件别名的命名空间前缀不能重复选择器。已配置的池 ID 和其他选择器的目标也不能重复用作选择器。保持原始账户 ID 和电子邮件私有，并使用选择器作为公共名称。显式选择的行为和优先级在[路由配置](/reference/configuration/routing/)部分中描述。

仅当显式设置了 `codexAccountPickerEnabled` 字段时，Codex Auth 页面上的控件才拥有该映射。启用时，会为空的受管映射创建隐私安全的选择器；随后添加账户时，即使选择器行被隐藏，映射也会扩展，并且现有选择器不会被重命名。没有此字段的手写映射保持手动状态，永远不会自动扩展。删除账户时，其映射会保留：只要账户缺失，精确路由就会失败关闭，重新添加相同的 ID 会恢复以前的公共选择器，而不是创建新的选择器。

## 保留的 OpenAI 提供商

`openai` 和 `openai-apikey` 是固定的保留 ID。`openai.codexAccountMode` 默认为 `"pool"`，在主账户和添加的账户之间选择；`"direct"` 仅使用调用方的当前登录/主登录。API 级别仅使用其配置的 API 密钥或密钥池。使用裸模型或 `openai-apikey/<model>`；不存在跨路由凭据回退。GPT-5.6 API 字符串携带上下文元数据 922,000 / 最大输入 922,000，虚拟 Pro ID 被重写为带有 `reasoning.mode: "pro"` 的基础 wire 模型。

`openaiProviderTierVersion: 2` 标记当前的单一提供商投影。在迁移随附的 v1 配置之前，opencodex 会创建 `config.json.pre-openai-tiers-v2.bak`，而不会覆盖不同的备份副本，并将 `selectedModels` 中选择的已知旧版命名空间 ID 重写为裸 ID。

## 提供商记录 (`OcxProviderConfig`)

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `adapter` | `string` | `openai-chat`、`openai-responses`、`anthropic`、`google`、`kiro`、`cursor`、`azure-openai`（或别名 `azure`）之一。 |
| `baseUrl` | `string` | 上游 API 的基本 URL。大多数内置固定端点会忽略不匹配；碰撞安全的密钥预设会保留同名的旧自定义目标。 |
| `requestPacing?` | `{ enabled, requestsPerMinute?, minIntervalMs?, models? }` | 可选的客户端出站请求开始时间对齐，与使用量核算、计费和上游速率限制指示器分开。提供商限制适用于所有模型，`models` 与精确的上游模型 ID 匹配，并且只能增加延迟。队列等待不会消耗响应头超时。支持 HTTP、Responses WebSocket 和显式适配器 `fetchResponse`/`runTurn` 调用。 |
| `responsesPath?` | `string` | 用于 `openai-responses` 密钥认证请求的相对资源路径。必须以 `/` 开头，不能包含 scheme、query 或 fragment。 |
| `supportsServiceTier?` | `boolean` | `service_tier` 支持的三种状态。`true`：快速模式可以填充该字段，调用方的值被保留。`false`：该字段被移除且从不填充（记录为不支持的上游不应接收它）。未设置：提供商未分类——调用方的值保持不变，快速模式不填充。注册表将规范 OpenAI（`true`）、DeepSeek 和 Volcengine Ark（`false`）分类；仅为真正支持层级的自定义网关显式设置。 |
| `preserveResponsesReasoningContent?` | `boolean` | 在重放的 Responses 推理项中保留纯文本推理内容，而不是清除（清除是 ChatGPT 后端的规则）。为接受推理重放的合约的上游启用，例如 DeepSeek。代理铸造的 `ocxr1` 信封始终被移除。 |
| `disabled?` | `boolean` | 将提供商保留在磁盘上，但将其从路由和模型/目录列表中排除。 |
| `apiKey?` | `string` | API 密钥或 `${ENV_VAR}` / `$ENV_VAR` 引用，在每次请求时解析。 |
| `apiKeyTransport?` | `"x-api-key" \| "bearer"` | Anthropic 密钥的 Header 样式。默认为原生 `x-api-key`；仅对 `anthropic` 密钥认证提供商有效。 |
| `apiKeyPool?` | `ApiKeyPoolEntry[]` | 多个密钥的池。`apiKey` 镜像活动条目；每个元素包含 `id`、`key`、可选的 `label` 和可选的数字 `addedAt`。 |
| `defaultModel?` | `string` | 当此提供商被选中而没有显式模型时使用的模型。 |
| `models?` | `string[]` | 种子/回退模型列表。当 `liveModels: false` 时，这是唯一的已发现模型列表。 |
| `liveModels?` | `boolean` | 在启动/同步时获取实时目录（默认为 `true`）。自定义提供商使用 `${baseUrl}/models`；内置提供商可以使用注册表 URL 并进一步过滤结果。 |
| `selectedModels?` | `string[]` | 发现后的目录允许列表。非空列表仅显示这些 ID；空或缺失显示所有发现的内容。 |
| `contextWindow?` | `number` | 整个提供商的上下文值，在上游不提供元数据时应用；当存在元数据时，它作为上限并保留较小的实时值。Models 面板将其与 `providerContextCaps` 分开配置。 |
| `modelContextWindows?` | `Record<string, number>` | 按模型的上下文值和上限。覆盖 `contextWindow`：如果窗口未知，则使用给定值，较小的实时元数据保持权威。 |
| `modelInputModalities?` | `Record<string, string[]>` | 按模型的模态提示，例如 `["text"]` 或 `["text", "image"]`。 |
| `modelMaxInputTokens?` | `Record<string, number>` | 按模型的正最大输入限制，用于目录中的自动压缩提示。 |
| `defaultMaxOutputTokens?` | `number` | 当客户端未传递 `max_output_tokens` 时，`openai-chat` 的提供商范围回退。 |
| `modelMaxOutputTokens?` | `Record<string, number>` | 按模型的正 `openai-chat` 回退预算；精确/模式匹配优先于提供商默认值。 |
| `modelCosts?` | `Record<string, Cost4>` | 按模型显示的价格（美元/百万 token），键是此提供商的精确上游模型 ID（不是提供商标识符或可路由的 `provider/model` 标签），值是四个字段：`input`、`output`、`cacheRead`、`cacheWrite`（示例：`{ "deepseek-v4-flash": { "input": 0.14, "output": 0.28, "cacheRead": 0.0028, "cacheWrite": 0 } }`）。任何 ID 都是允许的——自定义提供商可以通过 `openai-chat` 适配器指向任何 OpenAI 兼容端点，本地和内部提供商即使在内置目录中没有字符串也能工作。用户价格在 Logs 和 Usage 中的 `~$` 估算中优先于内置目录；历史记录根据当前覆盖层重新计算，因此价格变化可能会改变过去的金额（顺序：用户 → jawcode 目录 → 预期价格覆盖层 → 供应商模型价格）；全零条目会移至下一个来源。每个费率必须是非负有限数，最大为 1,000,000（美元/百万 token）；超出范围的字符串在管理边界被拒绝并在加载时丢弃。仅用于显示估算：覆盖层不影响路由、账户选择、配额或计费。 |
| `headers?` | `Record<string, string>` | 额外的上游标头。授权标头、cookie、API 密钥标头、嵌入的换行符和无效名称将被拒绝。 |
| `openRouterRouting?` | `OpenRouterProviderRouting` | OpenRouter 的默认偏好（`order`、`only`、`allowFallbacks`）；仅对带有 `openai-chat` 的规范 OpenRouter 有效。 |
| `modelOpenRouterRouting?` | `Record<string, OpenRouterProviderRouting>` | 按模型 ID 的精确覆盖，完全替换 OpenRouter 的提供商范围偏好。 |
| `authMode?` | `"key" \| "forward" \| "oauth" \| "local"` | 认证模式（默认为 `key`）。OAuth/订阅凭据存储在 `config.json` 之外；`local` 仅允许注册表条目允许的提供商使用。 |
| `codexAccountMode?` | `"pool" \| "direct"` | 仅适用于规范 `openai`；默认为 Pool。Direct 绕过池状态。 |
| `refreshPolicy?` | `"proactive" \| "lazy-only" \| "disabled"` | 覆盖此 OAuth 提供商的 Token Guardian 策略。 |
| `reasoningEfforts?` | `string[]` | 要宣传和发送的提供商范围 Codex 推理标签。 |
| `modelReasoningEfforts?` | `Record<string, string[]>` | 按模型的标签。空列表隐藏 effort 控件。 |
| `modelSupportsReasoningSummaries?` | `Record<string, boolean>` | 为模型设置 `false` 以停止宣传摘要并剪切摘要传递字段。 |
| `modelReasoningSummaryDelivery?` | `Record<string, "sequential" \| "sequential_cutoff" \| "concurrent" \| "concurrent_cutoff">` | 按模型的 Responses 传递枚举；重写已存在的传递字段。 |
| `modelAdapters?` | `Record<string, string>` | 在具有多种 wire 格式的网关中，按模型的 `openai-chat` 或 `openai-responses` wire 覆盖。显式条目