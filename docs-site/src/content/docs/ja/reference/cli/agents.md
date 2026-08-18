---
title: CLI 代理、路由与集成
description: 多代理、组合、可观测性、访问、集成、系统及配置命令。
---

这些命令控制代理策略与路由，检查运行中的代理，并将受支持的客户端连接到 opencodex。

## 代理策略

### `ocx agent <status|injection|effort|subagents|fallback|sidecar> ...`

管理无头多代理名册、努力上限、提示注入、回退及边车配置。使用 `status` 查看当前策略。关于表面模式、委派、努力及回退行为如何组合，请参阅[子代理表面](/guides/sub-agent-surface/)。

```bash
ocx agent subagents set ark/model-a,openai/gpt-5.5
```

### `ocx v2 <status|on|off|mode <v1|default|v2>|threads <n>>`

管理 Codex `multi_agent_v2` 功能标志及三态多代理表面模式。

|子命令 |操作 |
| --- | --- |
| `status` (默认) |报告当前 v2 标志、多代理模式及线程并发性。 |
| `on` |启用 `multi_agent_v2` 功能并重新同步目录。 |
| `off` |禁用 `multi_agent_v2` 功能并重新同步目录。 |
| `mode v1` |强制所有模型使用 v1，禁用原生 v2，并保留活动线程限制。 |
| `mode default` |遵循上游模型表面固定。 |
| `mode v2` |强制所有模型使用 v2，启用原生 v2，并保持活动线程限制。 |
| `threads <n>` |将活动 v1/v2 线程限制设置为至少为 1 的整数。

```bash
ocx v2 status
ocx v2 mode v1
ocx v2 mode default
ocx v2 on
ocx v2 threads 16
```

`mode` 子命令将 `multiAgentMode` 写入 opencodex 配置，并重新同步 Codex 目录。模式和标志转换会将当前数值线程限制在有效的 v1/v2 Codex 键之间移动。如果迁移失败，将恢复原始 `config.toml`。更改适用于新的 Codex 会话，但正在运行的会话会保持固定的表面。

## 组合路由

### `ocx combo <list|show|set|remove> ...`・`ocx route combo ...`

管理组合故障转移和轮询虚拟模型。 `ocx route combo` 是层级别名。 combo 是目前支持的路由资源。目标使用`provider/model[:weight],provider/model[:weight]`格式。

```bash
ocx combo list
ocx route combo set reliable --targets ark/model-a:2,openai/gpt-5.5
```

有关路由行为和配置指南，请参阅“[组合](/guides/combos/)”。

## 可观测性与调试

### `ocx observe <logs|usage|storage|memory|debug|claude-inbound|injection> ...`

检查代理请求、使用情况、存储、内存及调试数据。直接别名如下：

|别名 |等效资源 |
| --- | --- |
| `ocx logs [filters] [--follow] [--json|--jsonl]` | `ocx observe logs` |
| `ocx usage [--range <7d|30d|all>] [--surface <all|codex|claude|grok>] [--json]` | `ocx observe usage` |
| `ocx storage [--json]` | `ocx observe storage` |
| `ocx memory [--json]` | `ocx observe memory` |

```bash
ocx observe usage --range 30d --json
```

### `ocx debug <provider|usage|injection|claude> <on|off|status|reset|logs [-f]>`

通过运行中代理的管理 API 读取或修改运行时调试覆盖。

```bash
ocx debug provider on|off|status|reset
ocx debug provider logs [-f|--follow]
ocx debug usage on|off|status|reset
ocx debug usage logs [-f|--follow]
```

如果没有指定范围，`ocx debug` 会输出使用情况，如果代理停止，下次启动环境将恢复默认设置。提供程序调试的默认值为 `OCX_DEBUG=1`（传统的 `OCX_DEBUG_FRAMES=1` 也有效）。使用情况调试的默认值来自 `OPENCODEX_USAGE_DEBUG=1`。

## API 访问

### `ocx access <key|endpoints|models|test> ...`

管理 OpenCodex 准入 API 密钥，并检查外部端点和模型。 `ocx api-key <list|create|remove> ...` 是 `ocx access key` 的别名。

```bash
ocx access key create deployment
```

## 客户端集成

### `ocx integration <claude|grok> ...`

管理受支持的 Claude 和 Grok 集成。以下直接命令系列公开了客户端特定的控制。

### `ocx claude [claude args...]`

确保代理正在运行，并使用 `ANTHROPIC_BASE_URL`、`ANTHROPIC_AUTH_TOKEN`、`CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY=1` 以及 `config.claudeCode` 中的模型槽位启动 Claude Code。路由模型会通过稳定的槽位别名（Claude Code 2.1.129 及更高版本）显示在原生 `/model` 选择器中。旧版本请使用 `ANTHROPIC_MODEL` 或 `/model <id>` 选择。用户导出的 `ANTHROPIC_*` 变量始终优先。

Claude 桌面配置文件命令如下：

```text
ocx claude desktop [apply]                         Save and apply the four-family profile
ocx claude desktop show [--json]                   Show routes, families, and defaults
ocx claude desktop move <route> <family> [--default]
ocx claude desktop default <family> <route|none>
ocx claude desktop export <path|->                 Export versioned JSON (`-` = stdout)
ocx claude desktop import <path> [--apply]         Validate and import JSON
```

系列包括 `opus`、`fable`、`sonnet` 和 `haiku`。新路由以 `opus` 开始。 `none` 仅在该系列为空时有效。传统的应用标志 `--static`、`--hybrid` 和 `--discovery-only` 仍然受支持。使用 `ocx claude config <status|set> ...` 配置 Claude Code。

### `ocx opencode [opencode args...]`

确保代理正在运行，并使用 OpenCode 的内联运行时层 (`OPENCODE_CONFIG_CONTENT`) 生成的 `provider.opencodex` 块启动 OpenCode。现有的内联配置会被保留，本次启动仅替换 `provider.opencodex`。全局或项目的 `opencode.json` 文件可能会被读取以警告现有覆盖，但磁盘上的文件不会被修改。路由模型显示为 `opencodex/<provider>/<model>`。之后启动普通的 `opencode` 将和以前完全一样。

### `ocx grok <status|exclude|include|set|clear|apply> ...`

管理和应用 Grok Build 模型围栏。

## 客户端配置导出

### `ocx export --client <opencode|pi|omp|hermes|openclaw|kimi|gajae|dsh>`

输出连接到运行中代理的客户端配置。此命令将包含基础 URL、模型列表以及根据客户端不同而定的认证信息引用或 `opencodex-loopback` 占位符的 `opencodex` 提供程序块，以所选客户端的原生格式序列化。

代理必须正在运行。此命令会解析活动端口，读取 `/api/models`，并仅输出 Codex 当前可识别的模型。

|标志 |操作 |
| --- | --- |
| `--client <opencode\|pi\|omp\|hermes\|openclaw\|kimi\|gajae\|dsh>` |必需。选择客户端的配置格式。 |
| `--json` |仅将配置 JSON 输出到标准输出，以便重定向捕获字节精确的输出。所有诊断信息（包括 `--out` 写入备注）都会发送到 stderr。 |
| `--out <path>` |将配置写入 `<path>`。拒绝替换现有文件。 |
| `--force` |允许 `--out` 替换现有文件。 |

```bash
ocx export --client opencode                     # config plus destination, merge warning, and counts
ocx export --client pi --json > pi-models.json   # JSON document for a pipe or a diff
ocx export --client omp --out ./omp-models.yml    # native OMP YAML
ocx export --client opencode --out ~/opencodex-opencode.json
```

如果没有 `--json`，输出将以所选客户端的原生格式生成的配置开头，随后是规范的 destination 路径、合并警告、客户端特定的启动前指导，以及模型数量（包括省略上下文限制的行数，客户端会对此应用自己的默认值）。

|客户端 |规范目标 |下载文件名 |环境变量 |
| --- | --- | --- | --- |
| `opencode` | `~/.config/opencode/opencode.json` (若设置，`XDG_CONFIG_HOME` 优先) | `opencode.json` | `OPENCODEX_OPENCODE_API_KEY` |
| `pi` | `~/.pi/agent/models.json` | `pi-models.json` | 无 - 块中包含字面量 `opencodex-loopback` |
| `omp` | `~/.omp/agent/models.yml` (默认。若为空，`OMP_PROFILE` 优先于 `PI_PROFILE`) | `omp-models.yaml` | 无 - 字面量 `opencodex-loopback` |
| `hermes` | `~/.hermes/config.yaml` | `hermes-config.yaml` | `OPENCODEX_HERMES_API_KEY` |
| `openclaw` | `~/.openclaw/openclaw.json` | `openclaw.json5` | `OPENCODEX_OPENCLAW_API_KEY` |
| `kimi` | `~/.kimi-code/config.toml` | `kimi-config.toml` | 无 - loopback 占位符 |
| `gajae` | `~/.gjc/agent/models.yml` | `gajae-models.yaml` | `OPENCODEX_GAJAE_API_KEY` |
| `dsh` | `$DSH_HOME/settings.yaml`（默认 `~/.dsh/settings.yaml`） | `settings.yaml` | 无 — 非机密的 loopback bearer 占位符 |

opencode 会插值 `{env:OPENCODEX_OPENCODE_API_KEY}`。opencodex 生成的 Pi 导出不需要环境变量，并包含字面量占位符 `opencodex-loopback`。此值是必需的，因为 Pi 在构建模型列表时会解析 `apiKey`，如果现有配置中有未设置的环境变量引用，则会隐藏整个提供程序。对于 loopback，代理不会检查生成的占位符。

:::caution[合并，切勿替换]
`ocx export` 不会写入实际的客户端配置。目标路径仅用于输出，以便手动合并。`--out` 在没有 `--force` 的情况下拒绝覆盖现有文件。这是因为替换配置会破坏其中已有的其他提供程序、代理和 MCP 条目。
:::

密钥不会被序列化。opencode、Hermes、OpenClaw、Gajae 的配置仅包含环境引用，因此机密保留在环境中；Pi、OMP、Kimi、DSH 的配置包含 loopback 占位符而非凭据。对于 loopback 代理（`127.0.0.1`，默认），完全不需要准入密钥。如果代理绑定到 loopback 之外，请设置相应的 `OPENCODEX_OPENCODE_API_KEY`、`OPENCODEX_HERMES_API_KEY` 或 `OPENCODEX_OPENCLAW_API_KEY`。`OPENCODEX_GAJAE_API_KEY` 从环境传递 Gajae 的 provider 认证值，但无法发送远程准入头，因此生成的 Gajae 集成与 Pi、OMP、Kimi、DSH 类似，仅限 loopback。有关如何颁发准入密钥，请参阅[远程访问](/reference/configuration/#remote-access)。上游提供程序本身的密钥是完全独立的，并按[提供程序](/guides/providers/)进行配置。

相同的负载由 `GET /api/client-config` 提供，并渲染在仪表板的 [API] 选项卡中，因此 CLI、API 和 GUI 使用相同的字节。

## 运行时与配置

### `ocx system <status|settings|startup|diagnostics|sync|update> ...`

管理无头运行时的设置、启动、同步、诊断和更新。

```bash
ocx system settings --stream-mode eager-relay
```

### `ocx config <show|get|set|unset|validate|export|import> ...`

检查并安全修改经过验证的 OpenCodex 配置。 `show` 和 `get` 会屏蔽机密。导入在写入前会进行验证，并且需要 `--yes`。