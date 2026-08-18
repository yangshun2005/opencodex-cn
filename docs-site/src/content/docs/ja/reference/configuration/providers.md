---
title: 提供商配置
description: 提供商条目、认证、端点、模型目录、配额、上下文上限以及提供商特定选项。
---

提供商告诉 opencodex 模型位于何处、模型通信所使用的线路适配器，以及如何对请求进行认证。

## 提供商相关的顶层字段

| 字段 | 类型 | 默认值 | 描述 |
| --- | --- | --- | --- |
| `providers` | `Record<string, OcxProviderConfig>` | — | 从提供商名称到提供商配置的映射。 |
| `openaiProviderTierVersion?` | `2` | 由迁移设置 | 将当前单一选项的 OpenAI 投影标记为完成。 |
| `disabledModels?` | `string[]` | — | 从 Codex 目录和 `/v1/models` 中隐藏的模型。不会阻止直接的代理调用。路由 ID 会从列表中移除。账户限定的原生 ID 仅隐藏相应的选择器行，而裸的原生 GPT ID 会隐藏裸行以及该模型的所有账户选择器行。模型页面上仅显示裸原生行和路由行。要仅隐藏一个选择器限定行，请直接编辑此配置字段。 |
| `providerContextCaps?` | `Record<string, number>` | `{}` | 每个提供商在 Codex 中显示的上下文上限。上限只会降低已知的上下文窗口。 |
| `contextCapValue?` | `number` | `350000` | 仪表板上下文上限控件使用的默认值。仅当“应用于所有路由提供商”开启时，更改才会将该值应用于所有路由提供商（包括尚无 `providerContextCaps` 条目的提供商）。否则，每个提供商保留自己的上限。 |
| `codexAccounts?` | `CodexAccount[]` | `[]` | ChatGPT/Codex 池账户的元数据由 Codex Auth 管理。密钥单独存放在 `codex-accounts.json` 中。 |
| `pausedCodexAccountIds?` | `string[]` | `[]` | 在恢复之前从池选择中排除的账户（包括暂停时的主 `__main__` 账户）。 |
| `codexAccountNamespaces?` | `Record<string, string>` | — | 可选的映射，将任意公共模型选择器映射到已保存的 Codex 账户目标。当账户限定的选择器行有效时，每个存在目标的选择器都会在 Codex 选择器中添加一个单独的 `<selector>/<native-openai-model>` 行，并且每行仅使用该账户。如果任何选择器有效，则裸原生行在选择器中隐藏，但除非显式禁用，否则其 ID 仍可路由，并且仍会出现在原始 `/v1/models` 中。 |
| `codexAccountPickerEnabled?` | `boolean` | 如果映射为空则为 off | 控制是否从有效的 `codexAccountNamespaces` 映射生成账户限定的 Codex 选择器行。`true` 允许显示映射的行。如果映射非空但省略此字段，则出于向后兼容性视为启用；如果映射为空则为 off。`false` 会隐藏生成的行并恢复选择器中的裸原生行，而不会删除映射或禁用显式的 `<selector>/<native-openai-model>` 路由。 |
| `activeCodexAccountId?` | `string` | — | 为下一个请求手动选择的池账户。选择后会清除线程亲和性。对于正在进行的请求，会保留已获取的凭据。 |
| `codexAccountPriorities?` | `Record<string,number>` | — | Codex 池中按账户的选择顺序。账户 ID → 从 `-100` 到 `100` 的整数，**数值越大越先使用**，未设置为 `0`。这是顺序边界，而非资格条件。选择会将合格账户缩小到仍有配额的最高层，然后在该层内由 `accountPoolStrategy` 进行选择。只有当某层的所有成员都超过 `autoSwitchThreshold`、处于冷却期、软规避、暂停或等待重新认证时，该层才会被跳过；使用情况未知不会耗尽该层。排序不会使不合格的账户变为可选，也不会重新绑定已绑定账户的线程。主 `__main__` 账户也参与相同的条件，因此 Codex Desktop 登录可以被最后使用。如果没有条目，则行为与之前相同。如果映射无效，则会发出警告并禁用排序（不会运行配置修复）。通过 `ocx account priority` 和 Codex Auth 页面管理。 |
| `autoSwitchThreshold?` | `number` | `80` | 基于使用量的主动切换阈值。`quota` 可以重新评估已绑定/未绑定任务的下一个请求，`fill-first` 仅将其用作未绑定分配的耗尽标准，而不用于常规的 `round-robin` 选择。使用已知的 5 小时、每周和 30 天配额窗口的最大得分。`0` 仅禁用基于使用量的切换，而不会禁用未绑定分配或故障恢复。 |
| `accountPoolStrategy?` | `"quota" \| "round-robin" \| "fill-first"` | `"quota"` | 新/未绑定 Codex 请求的分配策略。如果没有活跃的 `(父线程 ID, 配额范围)` 亲和性，则视为未绑定；在代理重启或亲和性重置后，现有的可见任务也可能变为未绑定。`quota` 在没有活跃账户时选择已知使用量最低的合格账户，并在合格的活跃账户低于 `autoSwitchThreshold` 时保持该账户。达到阈值后，未绑定请求或已绑定任务的下一个请求可以迁移到使用量较低的合格账户。`round-robin` 均匀分配未绑定请求，`fill-first` 则分配到冷却、不可用或耗尽阈值之前的活跃账户。 |
| `accountPoolStickyLimit?` | `number` | `1` | 在单次 round-robin 选择中，在前进到下一个账户之前保持的新/未绑定任务分配数。计数器在任务绑定时增加，而不是在上游成功后。范围 1–100。仅当 `accountPoolStrategy` 为 `round-robin` 时有效。 |
| `upstreamFailoverThreshold?` | `number` | `3` | 在未来的新会话进行故障转移之前，连续发生的临时错误次数。设置为 `0` 以禁用。对于常规的 Responses 发送和原生 compact 发送，已验证连接前的 DNS/TCP 不可达故障按提供商主机记录，不影响账户健康、账户冷却、线程/会话亲和性、活跃账户选择或池路由，也不计入此阈值。 |
| `upstreamHostCircuitThreshold?` | `number` | `0` | 应用于原生 OpenAI 转发的 Responses 发送和 compact 发送中已验证连接前 DNS/TCP 故障的可选熔断阈值。`0` 禁用，`1`–`20` 表示在该次数的终端逻辑请求失败后，提供商源将被阻断 30 秒。阻断期间，在账户选择或上游发送之前返回带有 `Retry-After` 的 `503`；时间过后，仅允许一个半开请求。超时和 HTTP 响应不计入，任何 HTTP 响应都会关闭熔断器。仅当账户未通过 Codex 池路由固定时适用，不适用于 `codexAccountMode: "direct"` 和账户限定选择器。 |
| `modelCacheTtlMs?` | `number` | `300000` | 每个提供商的 `/models` 缓存的新鲜度窗口。 |
| `cacheRetention?` | `"none" \| "short" \| "long"` | `"short"` | Anthropic 提示缓存策略：禁用、5 分钟临时或 1 小时延长。 |
| `tokenGuardian?` | `OcxTokenGuardianConfig` | 关闭 | 可选的主动 OAuth 刷新和 Codex 账户预热策略。 |

选择器名称是用户选择的公共标签，opencodex 不赋予其账户角色语义。
`codexAccountNamespaces` 的键长度为 1 到 64 个字符，以 ASCII 字母数字开头和结尾，
内部可以使用字母数字、`.`、`_`、`-`，并拒绝保留的 JavaScript 对象名称。
值可以是有效的池账户 ID（内部 `__main__` 除外），或表示 Codex Desktop 账户的
`"@main"`。与提供商和保留的 `openai` / `combo` / `policy` 的冲突不区分大小写地检查，
命名空间的 combo 或路由配置文件别名不能在其命名空间前缀中重用选择器。已配置的池 ID
或其他选择器目标也不能与选择器重用。原始账户 ID 和电子邮件应保持
非公开，请使用选择器作为公共名称。显式选择的行为和优先级请参阅
[路由配置](/reference/configuration/routing/)。

由 Codex Auth 仪表板管理的映射具有显式的 `codexAccountPickerEnabled` 字段。启用空的
托管映射会创建隐私安全的选择器，后续添加账户时，即使选择器被隐藏，也会在不更改现有标签的情况下扩展映射。省略标志的手写映射不会自动扩展。
删除账户后映射会保留，重新添加相同的 ID 会返回现有的选择器，而不是新的选择器。

## 保留的 OpenAI 提供商

`openai` 和 `openai-apikey` 是固定保留 ID。`openai.codexAccountMode` 默认为 `"pool"`，在主账户和附加账户之间进行选择。`"direct"` 仅使用当前调用者/主登录。API 仅使用配置的 API 密钥或密钥池。使用裸模型或 `openai-apikey/<model>`。没有跨路由凭据回退。API GPT-5.6 系列传输 922,000 上下文 / 最大 922,000 输入元数据，Pro 虚拟 ID 使用 `reasoning.mode: "pro"` 重写为基础线路模型。

`openaiProviderTierVersion: 2` 标记当前的单一提供商投影。在迁移已发布的 v1 配置之前，opencodex 会创建 `config.json.pre-openai-tiers-v2.bak`，不会替换其他备份，并将已知命名空间中选择的已知旧版 ID 重写为裸 ID。

## 提供商条目 (`OcxProviderConfig`)

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| `adapter` | `string` | 必须是 `openai-chat`、`openai-responses`、`anthropic`、`google`、`kiro`、`cursor`、`azure-openai`（或别名 `azure`）之一。 |
| `baseUrl` | `string` | 上游 API 的基础 URL。大多数内置固定端点会忽略不匹配项。提升的冲突安全密钥预设会保留旧的同名自定义目标。 |
| `requestPacing?` | `{ enabled, requestsPerMinute?, minIntervalMs?, models? }` | 客户端发送开始间隔调整，独立于上游使用量、计费和速率限制显示。提供商限制适用于所有模型，`models` 匹配上游的确切模型 ID，并且仅在增加延迟时生效。队列等待不会消耗响应头超时。针对 HTTP、Responses WebSocket 以及显式适配器的 `fetchResponse`/`runTurn` 发送。 |
| `responsesPath?` | `string` | 密钥认证 `openai-responses` 请求的相对资源路径。必须以 `/` 开头，且不得包含方案、查询或片段。 |
| `supportsServiceTier?` | `boolean` | `service_tier` 能力的三态。`true`：可以注入快速模式，并保留调用者的值。`false`：删除该字段且不注入（不发送到记录为不支持的提供商）。未设置：未分类 — 调用者的值按原样保留，不注入快速模式。注册表将官方 OpenAI（`true`）、DeepSeek、Volcengine Ark（`false`）分类。仅为实际支持层级的自定义网关显式设置。 |
| `preserveResponsesReasoningContent?` | `boolean` | 保留重放的 Responses 推理项的明文推理内容而不清除（清除是 ChatGPT 后端的规则）。对于接受推理重放的上游（如 DeepSeek）启用。代理生成的 `ocxr1` 信封始终被移除。 |
| `disabled?` | `boolean` | 将提供商保留在磁盘上，但将其从路由和模型/目录列表中排除。 |
| `apiKey?` | `string` | API 密钥，或在请求时解析的 `${ENV_VAR}` / `$ENV_VAR` 引用。 |
| `apiKeyTransport?` | `"x-api-key" \| "bearer"` | Anthropic 密钥的头部样式。默认为原生 `x-api-key`。仅对密钥认证的 `anthropic` 提供商有效。 |
| `apiKeyPool?` | `ApiKeyPoolEntry[]` | 多密钥池。`apiKey` 镜像活跃条目。每个条目包含 `id`、`key`、可选的 `label` 以及可选的数字 `addedAt`。 |
| `defaultModel?` | `string` | 当此提供商在没有显式模型的情况下被选中时使用的模型。 |
| `models?` | `string[]` | 种子/回退模型列表。当 `liveModels: false` 时，发现的模型仅限于这些。 |
| `liveModels?` | `boolean` | 在启动/同步时获取实时目录（默认为 `true`）。自定义提供商使用 `${baseUrl}/models`。内置提供商可能使用注册表 URL 和过滤器。 |
| `selectedModels?` | `string[]` | 发现后的目录允许列表。如果非空，则仅公开这些 ID。如果为空或省略，则公开所有发现的模型。 |
| `contextWindow?` | `number` | 当上游元数据不可用时使用的提供商范围上下文值。如果存在元数据，则作为上限，保留较小的实时值。在模型仪表板中与 `providerContextCaps` 分开设置。 |
| `modelContextWindows?` | `Record<string, number>` | 每个模型的上下文值和上限。优先于 `contextWindow`；如果窗口未知则使用设定值，如果存在较小的实时元数据则优先。 |
| `modelInputModalities?` | `Record<string, string[]>` | 每个模型的输入提示，例如 `["text"]` 或 `["text", "image"]`。 |
| `modelMaxInputTokens?` | `Record<string, number>` | 用于目录自动压缩提示的每个模型正最大输入限制。 |
| `defaultMaxOutputTokens?` | `number` | 当客户端省略 `max_output_tokens` 时，提供商范围的 `openai-chat` 回退。 |
| `modelMaxOutputTokens?` | `Record<string, number>` | 每个模型的 `openai-chat` 回退预算，为正值。精确/模式匹配覆盖提供商默认值。 |
| `modelCosts?` | `Record<string, Cost4>` | 每个模型的显示价格（每百万 token 美元）。键为该提供商的确切上游模型 ID（而非提供商标识符或路由的 `provider/model` 标签）。值为 `input`、`output`、`cacheRead`、`cacheWrite` 四个字段（例如：`{ "deepseek-v4-flash": { "input": 0.14, "output": 0.28, "cacheRead": 0.0028, "cacheWrite": 0 } }`）。对于内置目录中没有的模型 ID，只要它们针对任何 OpenAI 兼容端点，在自定义提供商或本地/内部提供商中也是有效的。用户设置的价格在日志的 `~$` 和使用量估算中优先于内置目录。历史条目也会使用当前覆盖层重新计算，因此编辑价格可能会改变历史总计（回退顺序：用户设置 → jawcode 目录 → 预期价格覆盖层 → 按模型的供应商价格）。全零条目回退到下一个来源。每个费率必须是大于等于 0 的有限数，最大为 1,000,000（每百万 token 美元）。超出范围的行在管理边界被拒绝，并在加载时丢弃。仅为显示估算，不影响路由、账户选择、配额或计费。 |
| `headers?` | `Record<string, string>` | 额外的上游头部。拒绝认证、Cookie、API 密钥头部、嵌入换行符和无效名称。 |
| `openRouterRouting?` | `OpenRouterProviderRouting` | 默认的 OpenRouter `order`、`only` 和 `allowFallbacks` 设置。仅对具有 `openai-chat` 的官方 OpenRouter 有效。 |
| `modelOpenRouterRouting?` | `Record<string, OpenRouterProviderRouting>` | 覆盖提供商范围 OpenRouter 设置的确切模型 ID 覆盖。 |
| `authMode?` | `"key" \| "forward" \| "oauth" \| "local"` | 认证模式（默认为 `key`）。OAuth/订阅凭据存储在 `config.json` 之外。`local` 仅限于注册表条目允许的提供商。 |
| `codexAccountMode?` | `"pool" \| "direct"` | 仅限官方 `openai`。默认为池。直接模式绕过池状态。 |
| `refreshPolicy?` | `"proactive" \| "lazy-only" \| "disabled"` | 覆盖此 OAuth 提供商的 Token Guardian 策略。 |
| `reasoningEfforts?` | `string[]` | 提供商范围的 Codex 推理标签，用于宣传和发送。 |
| `modelReasoningEfforts?` | `Record<string, string[]>` | 每个模型的标签。空列表隐藏努力控制。 |
| `modelSupportsReasoningSummaries?` | `Record<string, boolean>` | 将模型设置为 `false` 以停止宣传摘要并移除摘要传递字段。 |
| `modelReasoningSummaryDelivery?` | `Record<string, "sequential" \| "sequential_cutoff" \| "concurrent" \| "concurrent_cutoff">` | 每个模型的响应传递枚举。重写现有的传递字段。 |
| `modelAdapters?` | `Record<string, string>` | 混合线路网关的每个模型 `openai-chat` 或 `openai-responses` 线路覆盖。显式条目覆盖注册表默认值。DeepSeek 预设可以为 `deepseek-v4-flash` 选择原生 Responses，GitHub Copilot 将 GPT-5 系列（`gpt-5.3-codex`、`gpt-5.4`、`gpt-5.4-mini`、`g