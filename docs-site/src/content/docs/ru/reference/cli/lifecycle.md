---
title: CLI 生命周期
description: 配置、启动、停止、服务、诊断、同步和更新命令。
---

这些命令用于安装、启动、检查、修复和更新本地 opencodex 代理及其与 Codex 的集成。

## 配置

### `ocx init` · `ocx setup`

交互式配置向导（`setup` 是 `init` 命令的别名）。它会询问提供商（预设或自定义）、API 密钥（直接输入或使用 `${ENV}` 格式）、默认模型和代理端口，并保存 `~/.opencodex/config.json`；可选地将代理注入到 `$CODEX_HOME/config.toml`（默认为 `~/.codex/config.toml`），并在需要时安装 Codex 自动启动的 shim。

## 代理生命周期

### `ocx start [--port <port>]`

启动代理服务器（首选端口 `10100`）。如果该端口被占用，opencodex 会选择并记录另一个空闲端口。启动时会写入 PID/运行时端口状态，并拒绝尝试启动第二个活动实例。启动时，代理会将每个提供商的模型同步到 Codex 目录。关闭时，它会恢复原生 Codex——除非代理是作为托管服务启动的（`OCX_SERVICE=1`）。

```bash
ocx start
ocx start --port 8080
```

### `ocx stop`

停止正在运行的代理（根据 PID），删除 PID 文件并恢复原生 Codex。如果安装了托管的后台服务，`ocx stop` 会先停止该服务，以防止其重新启动代理。同样的操作也可以通过 Web 仪表板中的 **Stop** 按钮完成（`POST /api/stop`）。

### `ocx restart`

如果代理已在运行，该命令会请求对经过验证的 PID 和端口进行就地重启，等待正常的排空过程，并检查同一端口上是否出现新的运行时 PID。托管的路由和服务监督得以保留；不确定的请求结果不会作为单独的 stop/start 重复执行。如果代理未运行，则通过 `ensure` 进行常规启动。如果无法确认运行中的监听器与运行时 PID 绑定（包括更新前的代理），重启将以安全失败结束，不执行 `ensure` 或 stop/start。在验证所有权后，执行 `ocx stop`，然后执行一次 `ocx start`。

### `ocx ensure`

以幂等方式确保后台代理已启动，然后同步其实时模型目录。如果 `codexAutoStart` 为 `false`，命令会报告自动启动已禁用，并且不执行任何操作。

### `ocx restore [back]` · `ocx eject [back]`

**在不**停止代理的情况下恢复原生 Codex——移除注入的配置行和路由目录条目，使常规的 `codex` 再次以原生方式工作。`eject` 是 `restore` 命令的别名。

传递 `back` 参数，使这两种形式中的任何一种都能将常规的 `codex` 重新指向已运行的代理，而不改变代理自身的生命周期：

```bash
ocx restore back
ocx eject back
```

### `ocx recover-history --legacy-openai`

为旧的开发版本提供显式恢复，这些版本在可逆备份机制出现之前就重新分配了 Codex App 历史记录。如果 Codex 历史数据库被锁定，请先关闭 Codex。

### `ocx uninstall` · `ocx remove`

停止服务和代理，移除服务和 Codex shim，恢复原生 Codex，然后仅在所有恢复步骤都成功完成后删除本地 opencodex 配置。`remove` 是 `uninstall` 命令的别名。配置清理需要全新安装时创建的所有权元数据；遗留或共享目录将保留在原位。

## 状态与健康检查

### `ocx status [--json]`

打印只读诊断摘要：代理 PID、`/healthz` 可达性、仪表板 URL、配置路径、默认提供商、Codex 自动启动设置、服务状态、shim 状态以及脱敏后的有效 Codex 主目录。只有明确且高置信度的 Windows Orca 运行时主目录不匹配签名才会给出关于 App 主目录不匹配的可操作警告；`CODEX_HOME` 不会自动更改。

在文本输出中，OAuth 登录摘要之后还有一个 **OAuth health** 块：如果所有已知账户都健康，则显示 `OAuth health: ok`；否则显示 `OAuth health: warning`，并为每个不健康的账户显示一行脱敏信息（提供商、掩码账户 ID、状态如需要重新认证、速率/配额受限或刷新冲突），以及可选的 `Action:` 提示。标识符会被掩码；令牌和电子邮件永远不会打印。`--json` 契约中目前不包含此健康块。

```bash
ocx status
ocx status --json
```

JSON 的简化形式：

```json
{
  "schemaVersion": 1,
  "proxy": {
    "running": false,
    "pid": null,
    "health": {
      "ok": false,
      "url": "http://127.0.0.1:10100/healthz",
      "message": "unreachable"
    }
  },
  "dashboard": {
    "url": "http://localhost:10100/"
  },
  "paths": {
    "config": "/Users/example/.opencodex/config.json",
    "pid": "/Users/example/.opencodex/ocx.pid",
    "runtime": "/path/to/bun"
  },
  "runtime": {
    "source": "bundled"
  },
  "codexHome": {
    "effectiveCodexHome": "C:\\Users\\[USER]\\.codex",
    "appCodexHome": "C:\\Users\\[USER]\\.codex",
    "mismatch": false,
    "warning": null,
    "action": null
  },
  "codexAutostart": true,
  "defaultProvider": "openai",
  "service": {
    "summary": "not installed (logs: /Users/example/.opencodex/service.log)"
  },
  "codexShim": {
    "summary": "Codex autostart shim: not installed"
  }
}
```

实际对象还包括 `listen`（端口、主机名、运行时/配置来源）、配置加载诊断和 Codex 捆绑插件诊断。JSON schema 仅可扩展：新版本可以添加字段，但现有字段必须保持稳定。它有意不包含 API 密钥、OAuth 令牌、授权头、请求内容、电子邮件和账户标识符。

### `ocx health [--json]`

对活动代理进行身份检查。文本输出报告 PID/端口；`--json` 输出 `{ok, pid, port}`。仅当代理健康时命令以代码 0 退出，其他所有情况以 1 退出，因此适用于服务探测。

### `ocx ready [--json] [--wait [--timeout <seconds>]]`

通过无需认证的 `GET /readyz` 检查同步后的就绪状态。就绪时返回 `200`；对于 `pending` 和终态 `failed` 返回 `503` 并带有 `Retry-After: 1`。清理后的 HTTP 响应字段：`{service, version, uptime, pid, port, status}`。没有 `/readyz` 的旧代理以 `unreachable` 方式 fail-closed；`/healthz` 是单独的存活检查，而非就绪检查。默认情况下，命令执行一次探测。`--wait` 会轮询直到就绪或超时，但在终态 `failed` 时立即退出。默认超时时间为 45 秒；`--timeout <seconds>` 需要 `--wait`，并接受 1–300 秒的正整数。CLI JSON 输出 `{ready, status, pid, port}`，其中 `status` 为 `ready`、`pending`、`failed` 或 `unreachable`。退出代码：0 — 就绪；1 — 未就绪、pending、failed、超时或不可达；64 — 参数无效。

### `ocx doctor`

运行只读的环境和连通性诊断：状态路径和文件系统类型、WSL 双安装、代理环境/配置、ChatGPT 可达性、Codex 插件和项目配置警告，以及待处理的历史记录迁移。关于 Codex app-home 的部分也会检测狭窄的 Windows Orca 运行时主目录不匹配，并在必要时解释服务迁移。此输出中的路径会掩码操作系统用户名。Doctor 会打印修复提示，但不会更改任何内容。

**OAuth reliability** 部分显示凭据存储是否可写、是否能在 `OPENCODEX_HOME` 中创建刷新 single-flight/锁文件、是否存在不健康的 OAuth 或 Codex 池账户（带有掩码 ID）及 `Action:` 提示，以及静态 OK 确认 Codex 转发路径不会伪造官方客户端的元数据。Doctor 从不修改凭据或执行修复。

## 目录同步

### `ocx sync [--restart-codex]`

从每个已配置的提供商获取实时模型列表，并将合并后的目录重新注入 Codex。在添加提供商后或需要更新可用模型时运行。

如果仍有长期运行的 Codex 进程 `app-server` 在运行，`ocx sync` 会警告它们可能继续提供旧的 in-memory 模型列表，尽管 `opencodex-catalog.json` / `models_cache.json` 文件已更新。传递 `--restart-codex` 以向当前用户拥有的、合适的 `codex … app-server` 和 `codex-code-mode-host` 进程发送 `SIGTERM`（活动轮次可能会中断）。有意不使用宽泛的 `pkill -f codex`。

### `ocx sync-cache [--restart-codex]`

使 Codex 模型选择器的本地缓存失效，以便从活动的 opencodex 目录重新构建。关于过期 `app-server` 的警告和可选的 `--restart-codex` 与 `ocx sync` 的工作方式相同。

## 后台服务

### `ocx service [install|repair|start|stop|status|uninstall|remove]`

将 opencodex 作为登录托管的后台服务运行（macOS **launchd**、Linux **systemd user unit**、Windows **Task Scheduler**），该服务在登录时自动启动，并在崩溃时自行重启。服务启动会设置 `OCX_SERVICE=1`，以便重启不会改动 Codex 配置。

| 子命令 | 操作 |
| --- | --- |
| 无 | 创建/更新并启动服务。 |
| `install` | 创建并启动服务。 |
| `repair` | 就地更新已安装的服务并重启，无需重新注册。 |
| `start` | 启动已安装的服务。 |
| `stop` | 停止服务并恢复原生 Codex。 |
| `status` | 显示服务和代理的诊断信息以及日志路径。 |
| `uninstall` | 移除服务并恢复原生 Codex。 |
| `remove` | `uninstall` 命令的别名。 |

```bash
ocx service
ocx service install
ocx service repair
ocx service status
ocx service uninstall
```

在 Windows 上，`ocx service status` 会单独显示任务计划程序中的注册情况和经过身份验证的 OpenCodex 代理可达性。它不会打印本地化的 `schtasks` 表，以确保摘要在任何 Windows 代码页上都是可读的。

在 Windows 上，创建任务计划程序条目需要提升权限。当识别到本地化的访问被拒绝文本时，保留原有的指导路径。如果文本无法辨认，fallback 使用 command-shape `/create /tn opencodex-proxy /xml <non-empty-path> /f` 的所有权、状态 1 和已确认的非提升令牌；之后仪表板中的启动安全操作可能会自行请求 UAC。如果 fallback 无法确定令牌状态，则保留原始的计划程序错误。外部任务和外部操作永远不会获得自动提升标记。要么通过仪表板确认 UAC，要么在提升的 PowerShell 窗口中重新运行 `ocx service install`。

### `ocx codex-shim <install|status|uninstall|remove>`

用轻量级自动启动脚本包装 `PATH` 上基于脚本的 `codex` 启动器。真正的 `codex.exe` 目标不会被触碰，以免破坏对可执行文件的精确调用。

在提交安装或修复之前，OpenCodex 会使用 `--version` 运行保存的启动器，而不会启动服务。如果启动器再次将 `codex` 解析为 shim、以非零代码退出、运行超过五秒、留下子进程或无法安全验证和清理，则更改将被拒绝并回滚。因此，`codex-shim install` 不是无条件安装。失败后，重新安装 Codex，使 `PATH` 条目指向特定的可执行文件或启动器，然后重试。如果命令管理器的动态启动器未通过这些检查，请改用 `ocx service install`。更新时，已安装的 Unix shim 如果没有当前的验证保护，将被重新创建和验证。如果保存的启动器不安全，OpenCodex 会移除过时的 shim 并恢复原始启动器，而不会留下不安全的包装器。

如果已完成的外部 Codex 更新覆盖了已安装的 shim，则下一个常规的 `ocx` 命令将保存新的稳定启动器，并在执行请求前恢复 shim。仍在变化的启动器不会被触碰，尝试将推迟到下次。修复失败仅产生警告，不会破坏请求的命令；手动后备路径是 `ocx codex-shim install`。要禁用自动化，请设置 `codexShimAutoRestore: false` 或设置 `OPENCODEX_CODEX_SHIM_AUTO_RESTORE=0`。

| 子命令 | 操作 |
| --- | --- |
| `install` | 安装 shim（如果过时则修复）。 |
| `uninstall` | 移除 shim 并恢复原始 Codex 二进制文件。 |
| `remove` | `uninstall` 命令的别名。 |
| `status` | 显示 shim 的状态（已安装、过时或缺失）。 |

```bash
ocx codex-shim install
ocx codex-shim status
ocx codex-shim uninstall
```

:::tip[服务与 Shim]
使用 `ocx service` 实现始终运行的后台代理（推荐）。使用 `ocx codex-shim` 实现无需守护进程的轻量级按需启动——在这种情况下，代理仅在 `codex` 启动时启动。
:::

### `ocx tray <install|start|stop|status|uninstall|remove> [--json] [--no-start]`

安装并管理带有状态信息的 Windows 托盘图标。该图标在 Windows 登录时启动，并提供一键式代理管理。`start` 和 `stop` 仅管理图标；代理本身需要从其菜单中管理。`--no-start` 适用于 `install`，安装托盘但不立即启动。

## 仪表板

### `ocx gui`

在 `http://localhost:<port>` 打开 [Web 仪表板](/guides/web-dashboard/)，如果代理尚未运行，则自动启动它。

## 更新

### `ocx update [--tag latest|preview]`

从 npm 自更新 opencodex。稳定安装使用 `@latest`；预览安装保持在 `@preview`，除非您传递 `--tag latest|preview`。该命令识别源代码检出，并建议改用 `git pull && bun install`；如果您已拥有所选标签的最新版本，则变为 no-op。对于 npm 安装，在停止任何进程之前，会执行有限的所有权检查和 Unix 缓存可用性检查。嵌套符号链接通过 `lstat` 检查，但不会跟随；在 Windows 上，此 Unix 检查被明确跳过。如果出错，更新将在托盘和代理仍在运行时中止。然后，在替换文件之前，正在运行的代理会停止；已安装的服务会自动重新构建并重新启动，对于前台安装，会打印 `ocx start` 提示。在仪表板更新记录中，配置文件/缓存路径和 UID/GID 值在保存前会被隐藏。

```bash
ocx update
ocx update --tag preview
```

新版本在 [Release workflow](https://github.com/lidge-jun/opencodex/actions/workflows/release.yml) 发布到 npm 时可用。