---
title: 代理、路由与集成 CLI
description: 多代理、组合、可观测性、访问、集成、系统及配置命令。
---

这些命令管理代理策略与路由，检查实时代理，并将受支持的客户端连接到 opencodex。

## 代理策略

### `ocx agent <status|injection|effort|subagents|fallback|sidecar> ...`

管理无头多代理名册、effort 上限、提示注入、回退及 sidecar 设置。使用 `status` 查看当前策略。表面模式、委派、effort 与回退之间的关系，请参阅[子代理表面](/guides/sub-agent-surface/)。

```bash
ocx agent subagents set ark/model-a,openai/gpt-5.5
```

### `ocx v2 <status|on|off|mode <v1|default|v2>|threads <n>>`

管理 Codex 的 `multi_agent_v2` 功能开关及三态多代理表面模式。

| 子命令 | 操作 |
| --- | --- |
| `status` (默认) | 显示当前的 v2 开关、多代理模式及线程并发数。 |
| `on` | 启用 `multi_agent_v2` 功能并重新同步目录。 |
| `off` | 禁用 `multi_agent_v2` 并重新同步目录。 |
| `mode v1` | 强制将所有模型切换至 v1，禁用原生 v2，并保留当前线程限制。 |
| `mode default` | 遵循模型的上游表面固定设置。 |
| `mode v2` | 强制将所有模型切换至 v2，启用原生 v2，并保留当前线程限制。 |
| `threads <n>` | 将活动 v1/v2 线程限制设置为不小于 1 的整数。 |

```bash
ocx v2 status
ocx v2 mode v1
ocx v2 mode default
ocx v2 on
ocx v2 threads 16
```

`mode` 子命令会将 `multiAgentMode` 写入 opencodex 配置，并重新同步 Codex 目录。在模式与功能开关切换时，当前的数字线程限制会在 v1/v2 的合法 Codex 键之间迁移；若迁移失败，将恢复原始的 `config.toml`。更改适用于新的 Codex 会话，已运行的会话则保留其固定的表面。

## 组合路由

### `ocx combo <list|show|set|remove> ...` · `ocx route combo ...`

管理具有故障转移和轮询机制的 combo 虚拟模型。`ocx route combo` 是层级别名；目前 combo 是唯一受支持的路由资源。目标使用 `provider/model[:weight],provider/model[:weight]` 格式。

```bash
ocx combo list
ocx route combo set reliable --targets ark/model-a:2,openai/gpt-5.5
```

关于路由行为及配置建议，请参阅[组合](/guides/combos/)。

## 可观测性与调试

### `ocx observe <logs|usage|storage|memory|debug|claude-inbound|injection> ...`

检查代理请求、用量、存储、内存及调试数据。直接别名：

| 别名 | 等效资源 |
| --- | --- |
| `ocx logs [filters] [--follow] [--json|--jsonl]` | `ocx observe logs` |
| `ocx usage [--range <7d|30d|all>] [--surface <all|codex|claude|grok>] [--json]` | `ocx observe usage` |
| `ocx storage [--json]` | `ocx observe storage` |
| `ocx memory [--json]` | `ocx observe memory` |

```bash
ocx observe usage --range 30d --json
```

### `ocx debug <provider|usage|injection|claude> <on|off|status|reset|logs [-f]>`

通过运行中代理的管理 API 读取或修改运行时调试覆盖设置。

```bash
ocx debug provider on|off|status|reset
ocx debug provider logs [-f|--follow]
ocx debug usage on|off|status|reset
ocx debug usage logs [-f|--follow]
```

未指定范围时，`ocx debug` 会打印用量信息；若代理已停止，则打印下次启动的环境默认值。Provider 调试默认取自 `OCX_DEBUG=1`（旧版 `OCX_DEBUG_FRAMES=1` 同样有效）；用量调试默认取自 `OPENCODEX_USAGE_DEBUG=1`。

## API 访问

### `ocx access <key|endpoints|models|test> ...`

管理 OpenCodex 准入 API 密钥，并检查外部端点与模型。`ocx api-key <list|create|remove> ...` 是 `ocx access key` 的别名。

```bash
ocx access key create deployment
```

## 客户端集成

### `ocx integration <claude|grok> ...`

管理受支持的 Claude 和 Grok 集成。以下直接命令族提供了各客户端特定的控制项。

### `ocx claude [claude args...]`

确保代理已启动，然后使用 `ANTHROPIC_BASE_URL`、`ANTHROPIC_AUTH_TOKEN`、`CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY=1` 及来自 `config.claudeCode` 的模型槽位启动 Claude Code。自 Claude Code 2.1.129 起，可路由模型通过稳定的槽位别名出现在 `/model` 原生选择器中。在更旧的版本上，模型通过 `ANTHROPIC_MODEL` 或 `/model <id>` 选择。环境中导出的自定义 `ANTHROPIC_*` 变量始终具有优先权。

Claude Desktop 配置文件命令：

```text
ocx claude desktop [apply]                         Save and apply the four-family profile
ocx claude desktop show [--json]                   Show routes, families, and defaults
ocx claude desktop move <route> <family> [--default]
ocx claude desktop default <family> <route|none>
ocx claude desktop export <path|->                 Export versioned JSON (`-` = stdout)
ocx claude desktop import <path> [--apply]         Validate and import JSON
```

系列包括 `opus`、`fable`、`sonnet` 和 `haiku`；新路由默认归入 `opus`。`none` 仅在对应系列为空时允许。旧版标志 `--static`、`--hybrid` 和 `--discovery-only` 仍受支持，用于 apply 操作。如需 Claude Code 设置，请使用 `ocx claude config <status|set> ...`。

### `ocx opencode [opencode args...]`

确保代理已启动，然后使用生成的 `provider.opencodex` 块（位于 OpenCode 内联运行时层 `OPENCODE_CONFIG_CONTENT` 中）启动 opencode。现有内联配置会被保留，仅替换本次运行的 `provider.opencodex`。可能会读取全局或项目级 `opencode.json` 以警告存在覆盖，但绝不会修改磁盘上的文件。可路由模型显示为 `opencodex/<provider>/<model>`。之后正常运行 `opencode` 与之前完全一致。

### `ocx grok <status|exclude|include|set|clear|apply> ...`

管理 Grok Build 的模型围栏并应用它。

## 导出客户端配置

### `ocx export --client <opencode|pi|omp|hermes|openclaw|kimi|gajae|dsh>`

打印指向运行中代理的客户端配置。该命令将 `opencodex` 提供程序块序列化为所选客户端的原生格式：包括基础 URL、模型列表，以及（取决于客户端）凭据引用或 `opencodex-loopback` 占位符。

代理必须正在运行；命令会检测其实时端口，读取 `/api/models`，并仅输出 Codex 当前可见的模型。

| 标志 | 操作 |
| --- | --- |
| `--client <opencode\|pi\|omp\|hermes\|openclaw\|kimi\|gajae\|dsh>` | 必填。选择客户端配置格式。 |
| `--json` | 仅将 JSON 配置打印到 stdout，以便重定向获得逐字节精确的输出。所有诊断信息（包括通过 `--out` 写入的提示）均发送至 stderr。 |
| `--out <path>` | 将配置写入 `<path>`。不允许覆盖现有文件。 |
| `--force` | 允许 `--out` 覆盖现有文件。 |

```bash
ocx export --client opencode                     # config plus destination, merge warning, and counts
ocx export --client pi --json > pi-models.json   # JSON document for a pipe or a diff
ocx export --client omp --out ./omp-models.yml    # native OMP YAML
ocx export --client opencode --out ~/opencodex-opencode.json
```

不使用 `--json` 时，首先输出所选客户端原生格式的生成配置，然后是规范目标路径、合并警告、运行前的客户端提示，以及模型数量（并指出有多少行缺少上下文限制，这些行将由客户端应用其自身默认值）。

| 客户端 | 规范路径 | 下载文件名 | 环境变量 |
| --- | --- | --- | --- |
| `opencode` | `~/.config/opencode/opencode.json`（若设置了 `XDG_CONFIG_HOME`，则优先） | `opencode.json` | `OPENCODEX_OPENCODE_API_KEY` |
| `pi` | `~/.pi/agent/models.json` | `pi-models.json` | 无 — 块包含字面量 `opencodex-loopback` |
| `omp` | `~/.omp/agent/models.yml`（默认；`OMP_PROFILE` 优先于 `PI_PROFILE`，即使为空） | `omp-models.yaml` | 无 — 字面量 `opencodex-loopback` |
| `hermes` | `~/.hermes/config.yaml` | `hermes-config.yaml` | `OPENCODEX_HERMES_API_KEY` |
| `openclaw` | `~/.openclaw/openclaw.json` | `openclaw.json5` | `OPENCODEX_OPENCLAW_API_KEY` |
| `kimi` | `~/.kimi-code/config.toml` | `kimi-config.toml` | 无 — loopback 占位符 |
| `gajae` | `~/.gjc/agent/models.yml` | `gajae-models.yaml` | `OPENCODEX_GAJAE_API_KEY` |
| `dsh` | `$DSH_HOME/settings.yaml`（默认 `~/.dsh/settings.yaml`） | `settings.yaml` | 无 — 非机密 loopback bearer 占位符 |

opencode 会插值 `{env:OPENCODEX_OPENCODE_API_KEY}`。为 Pi 生成的 opencodex 导出不需要环境变量，并包含字面量占位符 `opencodex-loopback`。此值是必需的：Pi 在构建模型列表时会解析 `apiKey`，如果现有配置包含对未设置环境变量的引用，则会完全隐藏提供程序。在 loopback 上，代理不会验证生成的占位符。

:::caution[合并而非替换]
`ocx export` 绝不会写入您的真实客户端配置。目标路径仅用于提示您手动合并，而 `--out` 在没有 `--force` 的情况下拒绝覆盖现有文件，正是因为完全替换会破坏其他提供程序、代理和 MCP 记录。
:::

任何密钥都不会被序列化。opencode、Hermes、OpenClaw 和 Gajae 的配置仅包含环境变量引用，因此机密保留在您的环境中；而 Pi、OMP、Kimi 和 DSH 的配置则包含 loopback 占位符而非凭据。Loopback 代理（默认 `127.0.0.1`）根本不需要准入密钥。如果代理监听的不是 loopback，请设置相应的 `OPENCODEX_OPENCODE_API_KEY`、`OPENCODEX_HERMES_API_KEY` 或 `OPENCODEX_OPENCLAW_API_KEY` 变量。`OPENCODEX_GAJAE_API_KEY` 通过环境传递 Gajae 提供程序凭据，但无法发送远程准入头，因此生成的 Gajae 集成与 Pi、OMP、Kimi 和 DSH 一样，仅能通过 loopback 工作。如何颁发准入密钥，请参阅[远程访问](/reference/configuration/#remote-access)。上游提供程序密钥是完全独立的问题，在[提供程序](/guides/providers/)中配置。

相同的负载也通过 `GET /api/client-config` 提供，并显示在仪表板的 API 标签页中，因此 CLI、API 和 GUI 使用完全相同的字节。

## 运行时与配置

### `ocx system <status|settings|startup|diagnostics|sync|update> ...`

管理无头运行时设置、启动、同步、诊断和更新。

```bash
ocx system settings --stream-mode eager-relay
```

### `ocx config <show|get|set|unset|validate|export|import> ...`

检查并安全地修改经过验证的 OpenCodex 配置。`show` 和 `get` 会遮蔽机密。导入在写入前执行验证，并需要 `--yes` 确认。