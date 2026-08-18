---
title: CLI 提供商、账户和模型
description: 提供商配置、凭据、配额和模型目录命令。
---

这些命令用于管理上游提供商的配置、账户认证、凭据池，以及控制向 Codex 公开的模型目录。

## 提供商

### `ocx provider <subcommand>`

非交互式提供商管理。注册表条目按名称进行种子化。自定义名称需要同时提供 `--adapter` 和 `--base-url`。

| 子命令 | 支持的标志 | 操作 |
| --- | --- | --- |
| `list` | `--json` | 列出已配置的提供商和剩余的注册表条目。 |
| `add <name>` | `--adapter <adapter>`、`--base-url <url>`、`--api-key <key>`、`--default-model <model>`、`--set-default`、`--force`、`--json`、`--sync` | 添加注册表/自定义提供商。`--force` 会覆盖。`--sync` 会在人类可读输出模式下更新正在运行的代理。 |
| `edit <name>` | 提供商字段标志、`--headers <json>`、`--json` | 在不替换密钥池的情况下，编辑已验证的实时提供商字段。`--headers` 会合并自定义请求头。传递 `{}` 或 `-` 可清除。 |
| `test <name>` | `--json` | 探测实际的上游模型端点。 |
| `show <name>` | `--json` | 显示配置，API 密钥会被掩码。 |
| `remove <name>` | `--json` | 删除非默认提供商。无法删除最后一个提供商。 |
| `set-default <name>` | `--json` | 将现有提供商选为默认。 |
| `selected <name>` | `--set <ids>`、`--clear`、`--json` | 读取或更新提供商模型白名单。 |
| `quota` | `--refresh`、`--json` | 读取提供商配额报告。 |
| `presets` | `--json` | 列出仪表板提供商的预设。 |
| `account-mode` | `pool`、`direct`、`--json` | 选择池化 Codex 账户路由或直接 Codex 账户路由。 |

```bash
ocx provider list --json
ocx provider test ark
ocx provider add anthropic --api-key sk-ant-... --set-default --sync
ocx provider add local-dev --adapter openai-chat --base-url http://localhost:11434/v1
ocx provider show anthropic --json
ocx models --provider anthropic --json
ocx models live --provider ark --json
```

:::caution[自定义请求头不是传递凭据的途径]
`--headers` 用于非机密的请求元数据——例如路由提示、租户或项目选择器、跟踪 ID 等。它不是放置凭据的地方，验证器会拒绝标准的认证头名称（如 `Authorization`、`X-Api-Key`、`Cookie` 等），并提示使用 `apiKey` / `authMode`。

但是，对于像 `X-My-Token` 这样的任意名称，无法进行区分，因此这个边界需要由使用者来维护。原因有二：

- JSON 是命令行参数，如果包含机密，会残留在 shell 历史记录和进程列表中。在 CLI 隐藏任何内容之前，同一台机器上的其他进程就可以读取它。
- 请求头值以明文形式存储在 `config.json` 中。这与具有专用存储和掩码路径的 API 密钥不同。

对于机密值，请使用 `--api-key` 或 OAuth 登录。
:::

## 认证

### `ocx login <provider>`

启动提供商的注册登录流程。OAuth 提供商将打开浏览器，并将自动更新的凭据保存到 `~/.opencodex/`。API 密钥登录提供商将打开密钥仪表板，提示输入密钥，尽可能进行验证，并保存生成的提供商配置。如果名称缺失或未知，此命令将输出当前接受的 OAuth 和 API 密钥提供商 ID。

在 `ocx status` / `ocx doctor` 报告需要重新认证或终端更新失败后，使用相同的命令**重新认证**（或在仪表板中使用重新认证）。Codex 池账户不是公共的 `ocx login` 提供商。相反，请通过仪表板 Codex 账户池（重新认证）或无头 `ocx account reauth` 流程进行重新认证。

```bash
ocx login xai
ocx login anthropic
```

### `ocx logout <provider>`

删除已存储的提供商 OAuth 凭据。

## 账户和密钥池

### `ocx account <subcommand>`

通过正在运行的代理列出并切换提供商账户和 API 密钥池。附带的帮助屏幕如下：

```text
用法：ocx account <list|current|use|refresh|auto-switch|priority|login|reauth|code|cancel|remove|add-key|reset-credits> ...

list [provider]     列出 Codex 账户池、OAuth 账户和 API 密钥（标识符按 API 返回时的掩码形式显示）。
current <provider>  显示活动账户或密钥。
use <provider> <id> 切换活动凭据；'main' 选择 Codex 应用登录。
refresh <provider>  强制刷新 Codex 或提供商的配额报告。
auto-switch <provider> <on|off|status|threshold N>  控制 Codex 池阈值。
priority <provider> <id|main> [first|earlier|normal|later|last|-100..100|reset]  设置选择顺序；省略值以读取。
remove <provider> <id> --yes  在存在性检查后删除已存储的账户或密钥。
add-key <provider> [--label <label>]  仅从管道标准输入读取密钥。
login/reauth/code/cancel  从无头 shell 运行浏览器或手动代码认证。
reset-credits <id|main> [--consume --yes]  检查或消耗 Codex 重置积分。
Codex 池选择在清除现有亲和性后应用于下一个请求；进行中的请求保留其已捕获的账户。
```

所有子命令都需要代理正在运行。CLI 会自动解析记录的运行时端口。操作成功时以 0 退出。如果用法无效、提供商或账户/密钥 ID 未知、代理不可达或发生 API 错误，则以 1 退出。凭据字段按管理 API 返回的原样显示（包括掩码）。原始 API 密钥和 OAuth 令牌永远不会返回。显示的便利性在客户端合成，与仪表板类似。`main` 是 `openai` 账户池中 Codex 应用登录的 CLI 别名，没有电子邮件的 OAuth 账户显示为 `Account N`，计划/标签列会回退到计划、掩码电子邮件、标签和掩码密钥。

`--json` 账户行使用以下常见形状（可选字段在不可用时省略）。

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

如果不指定提供商，则列出 Codex 池、OAuth 账户和已配置的 API 密钥池。除非存在 `--all`，否则跳过空的提供商。如果指定提供商，则仅列出该凭据族。人类可读输出使用 `PROVIDER TYPE ID PLAN/LABEL PRIORITY STATUS`。手动选择的 Codex 行会标记为 `selected`。如果存在已保存的 Kiro 账户，输出会表明 Kiro 只有一个登录槽位，再次登录将替换当前账户。即使结果为空也是成功。`--json` 返回：

```text
{ accounts: AccountRow[], notes: string[] }
```

### `ocx account current <provider> [--json]`

显示活动账户或密钥。没有手动固定的 Codex 池会报告考虑优先级的自动选择。选择优先级最高的合格层级，并在该层级内根据配额路由选择使用量最低的账户。没有活动凭据的其他族会报告其状态，并仍以 0 退出。`--json` 返回：

```text
{ provider, type, activeId: string | null, autoSwitchThreshold?: number, account: AccountRow | null }
```

### `ocx account use <provider> <account-or-key-id|main> [--json]`

选择一个现有的 Codex 账户、OAuth 账户或 API 密钥。对于 `openai`，`main` 选择 Codex 应用登录。Codex 池的选择会清除进程本地亲和性，并从下一个请求（包括现有的显示任务）开始应用。代理重启或亲和性驱逐后，任务可能保持未绑定状态，但进行中的请求会保留其已获取的账户。此选择仅控制池路由，Direct 模式继续使用调用者拥有的/本机主凭据。基于使用量的主动切换、401/403 重新认证、429/retry-after 冷却、排除以及输出前 429/402 的故障恢复，可能会导致稍后选择另一个合格的池账户。这些恢复路径即使在使用量切换关闭时也有效。账户更改后，OpenCodex 会重放对话上下文，但提供商提示缓存可能需要重新预热。
未知的提供商或 ID 会导致退出代码 1。`--json` 返回：
**401/403** 时，解除对该账户的进程本地亲和性，并要求重新认证。
**429** 时，尊重 `Retry-After` 启动账户冷却，解除亲和性，并可能将请求切换到另一个合格的池账户。这些故障恢复在 `autoSwitchThreshold: 0` 时也有效，`0` 仅禁用基于使用量的预防性切换。

```text
{ ok: true, provider, type, activeId }
```

### `ocx account refresh <provider> [--json]`

对于 Codex 池，使用 `ocx account refresh openai [--json]`。强制刷新账户配额，并输出可用的周/月百分比和重置时间。缺失的配额数据报告为未知，而不是 0%。其 JSON 信封是 `{ accounts: AccountRow[] }`，每个 Codex 行都有 `quota`。

对于 OAuth 提供商和 API 密钥提供商，这会强制刷新提供商配额报告端点。这不是令牌重新登录或简单的账户列表重读。`--json` 返回 `{ provider, report: ProviderQuotaReport | null }`。不支持配额报告的提供商会输出 `no quota report available for <provider>` 并以 0 退出。未知提供商和管理 API 错误以 1 退出。失败或超时的上游配额探测会降级为 null 或旧报告（退出 0），与仪表板的配额条一致。

### `ocx account auto-switch <provider> <on|off|status|threshold <0-100>> [--json]`

仅控制 `openai` Codex 账户池。`on` 设置 80%，`off` 设置 0%。`status` 读取当前值，`threshold <n>` 接受 0 到 100 的整数。其他提供商和无效值以 1 退出。`--json` 返回：

```text
{ provider, autoSwitchThreshold: number, enabled: boolean }
```

### `ocx account priority <provider> <account-id|main> [<-100..100|first|earlier|normal|later|last|reset>] [--json]`

读写 Codex 池的账户特定选择顺序。**值越大越先使用**，默认值为 `0`，范围是 `-100` 到 `100`。只有 `openai` 的 Codex 池具有顺序，因此其他提供商返回退出代码 1。`main` 指 Codex Desktop 登录，可以像其他池账户一样排序。`ocx account priority openai main last` 可将其作为备用账户排在最后。

预设词是小整数的别名。`first` 为 `+2`，`earlier` 为 `+1`，`normal` 为 `0`，`later` 为 `-1`，`last` 为 `-2`。`reset` 恢复默认值并删除已保存的条目。**省略值则进行读取**，不会重写当前顺序。

顺序决定的是“从哪个账户开始查看”，而不是“哪个账户可用”。选择仍在合格账户中进行，选取仍有配额的最高层级，在该层级内由 `accountPoolStrategy` 选择。不影响暂停、冷却或重新认证。更改不仅适用于新会话，还适用于**下一个未绑定请求**。当更高优先级的账户恢复配额时，抢占会立即提升未绑定的请求。已绑定到账户的线程通常会一直使用该账户直到用完。但是，重新认证错误、配额冷却或连续的临时故障会提前解除绑定。接受的写入也会解除任何账户的手动“立即使用此账户”固定。即使写入已设置的顺序也是如此，这是唯一能在保持当前选中账户的同时解除固定的方法（通过管理 API 停用活动账户也会解除固定，但会丢失该选择本身）。如果无法连接到代理、账户 ID 未知或值不被接受，均返回退出代码 1。`--json` 返回：

```text
{ ok: true, provider, id, priority: number, preset: string | null }
```

### `ocx account login|reauth|code|cancel ...`

从无头 shell 执行基于浏览器或手动代码的账户认证。使用 `ocx account --help` 查看提供商特定的命令格式。Codex 账户登录即使已保存，如果目录刷新待处理，也会成功退出，并在人类可读输出的 stderr 中输出固定的 `ocx sync` 提示。`--json` 不混合提示，并在完成状态中保留 `catalogRefreshPending: true`。

### `ocx account remove <provider> <id|main> --yes [--json]`

此受保护的非交互式删除需要 `--yes`。删除前会确认 ID 存在。如果 ID 缺失，则在不发送 DELETE 的情况下以 1 退出。无法删除主要的 Codex 应用登录，因此 `remove openai main --yes` 会被拒绝。删除后，会重新读取该族。删除固定的 Codex 账户会清除固定并恢复自动选择。OAuth 会提升第一个剩余账户，或者不报告任何内容。API 密钥池会提升第一个剩余密钥，或者不报告任何内容。`--json` 的成功和失败形状如下：

```text
{ ok: true, provider, id, removedActive: boolean, promotedActiveId: string | null, catalogRefreshPending?: boolean }
{ error: string } // stderr, exit 1
```

`catalogRefreshPending` 仅包含在 Codex 删除中。即使为 `true`，删除也已保存，人类可读输出会在 stderr 中输出 `ocx sync` 提示并保持退出代码 0。OAuth 账户和 API 密钥的删除形状不变。

### `ocx account add-key <provider> [--label <label>] [--json]`

为 API 密钥提供商添加并激活密钥。密钥仅从非 TTY 管道/重定向的标准输入读取。交互式 TTY 输入、空输入、OAuth/Codex 提供商以及 API 错误均以 1 退出。密钥永远不会被回显，包括在标签内显示时。建议使用密钥管理器或 here-string。

```bash
ocx account add-key openrouter --label personal <<< "$OPENROUTER_API_KEY"
security find-generic-password -w openrouter | ocx account add-key openrouter --json
```

`--json` 返回 `{ ok: true, id: string | null, label?: string }`，但绝不包含密钥。

### `ocx account reset-credits <id|main> [--consume --yes]`

检查账户的 Codex 重置积分。消耗积分是不可逆的，需要同时使用 `--consume` 和 `--yes`。

### `ocx account main <subcommand>`

在不更改 OpenCodex 账户池路由的情况下，管理命名的本机 Codex 主登录配置文件。

```text
ocx account main doctor [--json]
ocx account main list [--json]
ocx account main register <label> [--json]
ocx account main add <label>
ocx account main switch <profile-id-or-label> --yes [--json]
ocx account main recover [--rollback --yes] [--json]
```

每个修改命令都会显示正在运行的代理返回的规范化有效 `CODEX_HOME`。此路径可能与调用者的 `CODEX_HOME` 不同，支持 JSON 的命令会将相同的值作为 `effectiveCodexHome` 返回。

版本 1 支持基于文件的 Codex 认证，使用 AES-256-GCM 加密已保存的配置文件，并将加密密钥保存在操作系统凭据存储中。`add` 在摄取生成的凭据之前暂存官方 Codex 登录。切换配置文件前请退出 Codex。切换成功后，本地任务和历史记录会保留，但需要重启 Codex 才能继续。使用 `doctor` 检查配置文件状态，使用 `recover` 完成或回滚中断的切换。`switch` 可以指定配置文件 ID 或标签。

v1 的恢复矩阵针对的是在事务文件通过重命名公开后 OpenCodex 进程退出的情况。不保证针对操作系统或内核崩溃或突然断电的持久性。`atomicWriteFileAsync()` 不会对文件或父目录执行 `fsync`。

加密的 vault、切换日志、恢复标记和日志隔离文件存储在规范的 `<real CODEX_HOME>/.opencodex-native-main-profiles` 目录中。因此，共享该 Codex 主目录的所有 OpenCodex 实例都引用同一个所有者和同一个恢复状态。明文登录暂存区仍隔离在各自的 `<OPENCODEX_HOME>/native-main-profile-staging` 目录下。

在接受 native-main 流量或日志恢复之前，生命周期所有者会获取凭据的独占权限，并且只删除名称与 `auth.json.ocx.<pid>.<sequence>.tmp` 完全匹配的崩溃残留文件。每个候选文件必须位于未修改的规范 `CODEX_HOME` 下，并且是硬链接数为 1 的常规文件。将其内容截断、刷新，然后取消链接。如果存在链接或重解析点替换、文件标识信息更改或其他歧义，则继续拒绝 native-main 流量，并且永远不会