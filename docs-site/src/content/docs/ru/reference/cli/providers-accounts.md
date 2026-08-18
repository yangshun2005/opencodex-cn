---
title: 面向提供商、账户和模型的 CLI
description: 用于配置提供商、凭据、配额和模型目录的命令。
---

这些命令用于配置上游提供商、认证账户、管理凭据池，并控制 Codex 可见的模型目录。

## 提供商

### `ocx provider <子命令>`

非交互式管理提供商。注册表中的条目按名称指定；对于自定义名称，需要同时传递 `--adapter` 和 `--base-url`。

| 子命令 | 支持的标志 | 操作 |
| --- | --- | --- |
| `list` | `--json` | 显示已配置的提供商和剩余的注册表条目。 |
| `add <name>` | `--adapter <adapter>`, `--base-url <url>`, `--api-key <key>`, `--default-model <model>`, `--set-default`, `--force`, `--json`, `--sync` | 添加注册表/自定义提供商。`--force` 会覆盖；`--sync` 会在人类可读输出模式下更新实时代理。 |
| `edit <name>` | 提供商字段标志, `--headers <json>`, `--json` | 修改已验证的提供商实时字段，而不替换密钥池。`--headers` 合并自定义请求头；传递 `{}` 或 `-` 以清除它们。 |
| `test <name>` | `--json` | 向真实的上游模型端点发送测试请求。 |
| `show <name>` | `--json` | 显示配置，API 密钥会被掩码。 |
| `remove <name>` | `--json` | 删除非默认提供商；无法删除最后一个提供商。 |
| `set-default <name>` | `--json` | 将现有提供商设为默认。 |
| `selected <name>` | `--set <ids>`, `--clear`, `--json` | 读取或更新提供商的模型允许列表。 |
| `quota` | `--refresh`, `--json` | 读取提供商的配额报告。 |
| `presets` | `--json` | 显示仪表盘的提供商预设。 |
| `account-mode` | `pool`, `direct`, `--json` | 为 Codex 账户选择池化或直接路由。 |

```bash
ocx provider list --json
ocx provider test ark
ocx provider add anthropic --api-key sk-ant-... --set-default --sync
ocx provider add local-dev --adapter openai-chat --base-url http://localhost:11434/v1
ocx provider show anthropic --json
ocx models --provider anthropic --json
ocx models live --provider ark --json
```

:::caution[自定义请求头 — 不是凭据的通道]
`--headers` 用于非机密的请求元数据——路由提示、租户或项目选择器、跟踪标识符。这不是放置认证数据的地方：验证器会拒绝带有凭据的标准请求头名称（`Authorization`、`X-Api-Key`、`Cookie` 等），并指向 `apiKey` / `authMode`。

像 `X-My-Token` 这样的任意名称验证器无法识别，因此边界由用户自己把握。这很重要的两个原因：

- JSON 作为命令行参数传递，因此机密会进入 shell 历史记录和进程列表中，机器上的任何其他进程都可以在 CLI 隐藏它之前读取到。
- 请求头值以明文形式存储在 `config.json` 中，这与 API 密钥及其自身的存储和掩码路径不同。

对于所有机密内容，请使用 `--api-key` 或通过 OAuth 登录。
:::

## 认证

### `ocx login <provider>`

运行提供商已注册的登录流程。OAuth 提供商打开浏览器并将自动刷新的凭据保存到 `~/.opencodex/`；API 密钥登录提供商打开其密钥仪表盘，请求密钥，尽可能验证它，并将结果保存到提供商配置中。如果名称缺失或未知，该命令会打印接受的 OAuth 和 API 密钥提供商的 ID 列表。

当 `ocx status` / `ocx doctor` 报告需要重新授权或刷新以终端错误结束时，也请使用此命令进行**重新认证**（或者使用仪表盘中的“重新认证”）。Codex 池中的账户不是 `ocx login` 的公共提供商——需要通过仪表盘中的 Codex 账户池或通过无头流程 `ocx account reauth` 重新授权它们。

```bash
ocx login xai
ocx login anthropic
```

### `ocx logout <provider>`

删除提供商已保存的 OAuth 凭据。

## 账户和密钥池

### `ocx account <子命令>`

通过正在运行的代理显示和切换提供商账户和 API 密钥池。提供的帮助界面如下：

```text
用法: ocx account <list|current|use|refresh|auto-switch|priority|login|reauth|code|cancel|remove|add-key|reset-credits> ...

list [provider]     Codex 账户池、OAuth 账户和 API 密钥（标识符按 API 返回的方式掩码显示）。
current <provider>  显示活动账户或密钥。
use <provider> <id> 切换活动凭据；'main' 选择 Codex App 登录。
refresh <provider>  强制刷新 Codex 或提供商的配额报告。
auto-switch <provider> <on|off|status|threshold N>  控制 Codex 池阈值。
priority <provider> <id|main> [first|earlier|normal|later|last|-100..100|reset]  选择顺序；省略值以读取它。
remove <provider> <id> --yes  在存在性检查后删除已存储的账户或密钥。
add-key <provider> [--label <label>]  仅从管道标准输入读取密钥。
login/reauth/code/cancel  从无头 shell 运行浏览器或手动代码认证。
reset-credits <id|main> [--consume --yes]  检查或消耗 Codex 重置积分。
Codex 池选择在清除现有亲和性后应用于下一个请求；进行中的请求保留其捕获的账户。
```

所有子命令都需要正在运行的代理；CLI 自行确定记录的运行时端口。成功的操作以退出码 0 结束。不正确的用法、未知的提供商、账户/密钥 ID、无法访问的代理或 API 错误会导致退出码 1。凭据字段完全按照管理 API 返回的方式输出（包括其掩码）；原始 API 密钥和 OAuth 令牌永远不会返回。显示便捷性在客户端合成，与仪表盘相同：`main` 是 CLI 对 `openai` 池内 Codex App 登录的别名，没有电子邮件地址的 OAuth 账户显示为 `Account N`，plan/label 列在 plan、掩码电子邮件、标签和掩码密钥之间回退。

`--json` 中的账户行使用以下通用形式（可选字段不存在时省略）：

```json
{
  "provider": "openai",
  "type": "codex | oauth | api-key",
  "id": "__main__",
  "label": "plus",
  "email": "m***@example.com",
  "plan": "plus",
  "priority": 0,
  "masked": "sk-ab****wxyz",
  "active": true,
  "needsReauth": false,
  "quota": null
}
```

### `ocx account list [provider] [--json] [--all]`

不带提供商时，命令显示 Codex 池、OAuth 账户和已配置的 API 密钥池。除非指定了 `--all`，否则跳过空的提供商。指定提供商时，仅输出该凭据家族。人类可读输出使用 `PROVIDER TYPE ID PLAN/LABEL PRIORITY STATUS` 格式；手动选择的 Codex 行标记为 `selected`。如果存在已保存的 Kiro 账户，输出会额外指出 Kiro 只有一个登录槽位，新登录将替换当前账户。空结果仍视为成功。`--json` 返回：

```text
{ accounts: AccountRow[], notes: string[] }
```

### `ocx account current <provider> [--json]`

显示活动账户或密钥。如果 Codex 池中没有手动固定，命令会报告考虑顺序的自动选择：选择最高的合适层级，在该层级内进行配额路由时选择使用量最少的账户；如果另一个家族中没有活动的凭据，也会打印此状态，但退出码仍为 0。`--json` 返回：

```text
{ provider, type, activeId: string | null, autoSwitchThreshold?: number, account: AccountRow | null }
```

### `ocx account use <provider> <account-or-key-id|main> [--json]`

选择现有的 Codex 账户、OAuth 账户或 API 密钥。对于 `openai`，值 `main` 选择 Codex App 登录。选择 Codex 池会清除进程本地亲和性，并应用于下一个请求，包括对现有可见任务的请求；在代理重启或亲和性驱逐后，任务也可能变得未绑定，而正在执行的请求会保留其捕获的账户。这仅控制池路由；直接模式继续使用调用者拥有的/本机主凭据。基于使用情况的主动切换、401/403 重新认证、429/retry-after 冷却、429/402 故障排除和恢复可能会在输出前稍后选择另一个合适的池账户。当基于使用情况的切换关闭时，这些恢复路径仍然有效。账户更改后，OpenCodex 会重放对话上下文，但提供商的提示缓存可能需要预热。未知的提供商或 ID 以退出码 1 结束。`--json` 返回：
在 **401/403** 时，进程本地的账户绑定被重置，需要重新认证。
在 **429** 时，会考虑 `Retry-After`，账户进入冷却期，绑定被重置，之后请求可能会转移到另一个合适的池账户。这些恢复转换在 `autoSwitchThreshold: 0` 时仍然有效；值 `0` 仅禁用主动的基于使用情况的切换。

```text
{ ok: true, provider, type, activeId }
```

### `ocx account refresh <provider> [--json]`

对于 Codex 池，使用 `ocx account refresh openai [--json]`。该命令强制刷新账户配额并打印周/月配额百分比和重置时间；缺失的配额数据报告为 unknown，而不是 0%。JSON 信封形式为 `{ accounts: AccountRow[] }`，每个 Codex 行上都有 `quota`。

对于 OAuth 和 API 密钥提供商，这是对提供商配额报告端点的强制刷新；这不是令牌重新登录，也不是简单地重新读取账户列表。`--json` 返回 `{ provider, report: ProviderQuotaReport | null }`。如果提供商无法提供配额报告，则打印 `no quota report available for <provider>`，退出码仍为 0。未知提供商和管理 API 故障给出退出码 1；如果上游探测配额失败或超时，结果会降级为 `null` 或过期报告，但仍视为成功（退出码 0），与仪表盘的配额条一样。

### `ocx account auto-switch <provider> <on|off|status|threshold <0-100>> [--json]`

仅控制 Codex 账户池 `openai`。`on` 设置为 80%，`off` 设置为 0%，`status` 读取当前值，`threshold <n>` 接受 0 到 100 之间的整数。对于其他提供商和无效值，命令以退出码 1 结束。`--json` 返回：

```text
{ provider, autoSwitchThreshold: number, enabled: boolean }
```

### `ocx account priority <provider> <account-id|main> [<-100..100|first|earlier|normal|later|last|reset>] [--json]`

读取或设置 Codex 池中单个账户的选择顺序：**值越大，越早使用**，默认值为 `0`，范围从 `-100` 到 `100`。顺序仅存在于 Codex 池 `openai`，因此其他提供商以退出码 1 结束。`main` 指的是 Codex Desktop 登录，它与其他账户一起排序：`ocx account priority openai main last` 将其保留为备用。

预设词替换小的整数值：`first` 是 `+2`，`earlier` 是 `+1`，`normal` 是 `0`，`later` 是 `-1`，`last` 是 `-2`。`reset` 恢复默认值并删除已保存的条目。**省略值则读取**当前顺序，不写入任何内容。

顺序决定哪些账户首先被考虑，而不是哪些账户适用：选择仍然在合适的账户中进行，取剩余配额余量最高的层级，在该层级内账户选择 `accountPoolStrategy`。暂停、冷却和重新认证不受影响。更改从**下一个未绑定的请求**开始生效，而不仅仅适用于新会话：一旦更高顺序的账户再次有配额余量，抢占会立即提升未绑定的请求。已经绑定到账户的线程通常会保留它直到耗尽，但重新认证错误、配额冷却或一系列临时故障会提前解除绑定。任何接受的条目也会从当前固定了“立即使用此账户”的账户上移除该手动固定。这包括写入已经设置的相同顺序。这是唯一一种在保留所选账户的同时解除固定的方法。通过管理 API 重置活动账户也会解除固定，但会连同选择本身一起重置。无法访问的代理、未知的账户 ID 或超出允许集合的值以退出码 1 结束。`--json` 返回：

```text
{ ok: true, provider, id, priority: number, preset: string | null }
```

### `ocx account login|reauth|code|cancel ...`

从无头 shell 运行基于浏览器或手动代码的账户认证。有关提供商特定的命令形式，请使用 `ocx account --help`。如果 Codex 账户登录已保存，但模型目录更新尚未完成，人类可读输出仍会成功结束，并在 stderr 中打印固定的建议 `ocx sync`。使用 `--json` 时，stdout 保持可解析，完成的登录状态包含 `catalogRefreshPending: true`，没有人类可读的警告。

### `ocx account remove <provider> <id|main> --yes [--json]`

这种受保护的非交互式删除需要 `--yes`。在删除之前，它会检查 ID 是否存在；如果 ID 不存在，命令以退出码 1 结束，并且不会发送 DELETE。无法删除主要的 Codex App 登录，因此 `remove openai main --yes` 会被拒绝。删除后，会重新读取家族：删除固定的 Codex 账户会清除固定并恢复自动选择；OAuth 会将第一个剩余账户提升为活动账户，或者报告没有剩余账户；API 密钥池会提升第一个剩余密钥，或者报告没有密钥。`--json` 中的成功和失败形式：

```text
{ ok: true, provider, id, removedActive: boolean, promotedActiveId: string | null, catalogRefreshPending?: boolean }
{ error: string } // stderr, exit 1
```

`catalogRefreshPending` 仅在删除 Codex 账户时存在。值 `true` 表示删除已保存；人类可读输出在 stderr 中打印一般建议 `ocx sync`，并且仍以退出码 0 结束。OAuth 账户和 API 密钥的删除格式不变。

### `ocx account add-key <provider> [--label <label>] [--json]`

为 API 密钥提供商添加并激活密钥。密钥仅从管道/重定向的标准输入读取，该输入不是 TTY；交互式 TTY 输入、空输入、OAuth/Codex 提供商和 API 故障以退出码 1 结束。密钥永远不会回显，即使您不小心将其包含在标签中。优先使用密钥管理器或 here-string：

```bash
ocx account add-key openrouter --label personal <<< "$OPENROUTER_API_KEY"
security find-generic-password -w openrouter | ocx account add-key openrouter --json
```

`--json` 返回 `{ ok: true, id: string | null, label?: string }`，并且永远不会包含密钥本身。

### `ocx account reset-credits <id|main> [--consume --yes]`

检查账户的 Codex 重置积分。消耗积分是不可逆的，需要同时提供两个标志：`--consume` 和 `--yes`。

### `ocx account main <子命令>`

管理本机主 Codex 登录的命名配置文件，而不修改 OpenCodex 账户池路由。

```text
ocx account main doctor [--json]
ocx account main list [--json]
ocx account main register <label> [--json]
ocx account main add <label>
ocx account main switch <profile-id-or-label> --yes [--json]
ocx account main recover [--rollback --yes] [--json]
```

每个修改命令都会显示由正在运行的代理返回的规范有效 `CODEX_HOME`。此路径可能与调用进程的 `CODEX_HOME` 不同；支持 JSON 的命令在 `effectiveCodexHome` 中返回相同的值。

版本 1 支持 Codex 文件认证，使用 AES-256-GCM 加密已保存的配置文件，并将加密密钥存储在操作系统凭据存储中。`add` 在导入生成的凭据之前，在暂存环境中运行官方 Codex 登录。切换配置文件前请关闭 Codex。成功切换会保留本地任务和历史记录，之后需要重新启动 Codex。使用 `doctor` 检查配置文件状态，使用 `recover` 完成或回滚中断的转换。`switch` 接受配置文件 ID 或其标签。

v1 恢复矩阵涵盖在发布事务文件后通过重命名完成 OpenCodex 进程。它不声称在操作系统或内核崩溃或突然断电时具有持久性：`atomicWriteFileAsync()` 不会为文件或父目录调用 `fsync`。

加密存储（vault）、切换日志、恢复标记和日志隔离文件位于规范目录 `<real CODEX_HOME>/.opencodex-native-main-profiles` 中。因此，所有使用相同 Codex home 的 OpenCodex 实例都会看到相同的所有者和恢复状态。未加密的暂存登录数据仍隔离在每个实例的 `<OPENCODEX_HOME>/native-main-profile-staging` 目录中。

在允许 native-main 流量或基于日志的恢复之前，所有者在其整个生命周期内获得凭据的独占权利，并且仅删除名称与 `auth.json.ocx.<pid>.<sequence>.tmp` 完全匹配的故障后残留文件。每个