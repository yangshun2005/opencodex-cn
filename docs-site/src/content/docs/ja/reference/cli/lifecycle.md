---
title: CLI 生命周期
description: 设置、启动、停止、服务、诊断、同步和更新命令。
---

这些命令用于安装、运行、检查、修复和更新本地 opencodex 代理及其 Codex 集成。

## 设置

### `ocx init`・`ocx setup`

交互式设置向导（`setup` 是 `init` 的别名）。它会提示输入提供商（预设或自定义）、API 密钥（字面量或 `${ENV}`）、默认模型和代理端口。保存 `~/.opencodex/config.json`。可选地将代理插入到 `$CODEX_HOME/config.toml`（默认为 `~/.codex/config.toml`）。可选地安装 Codex 自动启动 shim。

## 代理的生命周期

### `ocx start [--port <port>]`

启动代理服务器（首选端口 `10100`）。如果该端口被占用，opencodex 会选择另一个可用端口并记录。写入 PID/运行时端口状态，并拒绝启动第二个活动实例。启动时，将每个提供商的模型同步到 Codex 的目录中。除非作为托管服务（`OCX_SERVICE=1`）启动，否则在关闭时会恢复原生 Codex。

```bash
ocx start
ocx start --port 8080
```

### `ocx stop`

停止正在运行的代理（通过 PID），删除 PID 文件，并恢复原生 Codex。如果安装了托管的后台服务，`ocx stop` 会先停止它，因此无法重新启动代理。相同的操作也可以通过 Web 仪表板上的 **停止** 按钮（`POST /api/stop`）执行。

### `ocx restart`

如果代理正在运行，则请求对已验证的确切 PID 和端口进行就地重启，等待正常排空，然后确认另一个运行时 PID 已在同一端口上启动。托管路由和服务监控得以保留，不会将不确定的请求重新执行为单独的 stop/start。仅当没有正在运行的代理时，才回退到正常的 `ensure` 启动。

如果无法将正在运行的监听器绑定到运行时 PID 进行验证（包括更新前的代理），则不会回退到 `ensure` 或 stop/start，而是安全地失败。请先确认所有权，然后依次执行 `ocx stop`、`ocx start` 一次。

### `ocx ensure`

幂等地确认后台代理正在运行，然后同步其实时模型目录。如果 `codexAutoStart` 为 `false`，则输出自动启动已禁用，并且不执行任何操作。

### `ocx restore [back]`・`ocx eject [back]`

在不停止代理的情况下**恢复原生 Codex**。删除插入的配置行和路由的目录条目，使普通的 `codex` 再次原生工作。`eject` 是 `restore` 的别名。

要将已在运行的代理重新指定为普通 `codex` 而不更改代理的生命周期，请将 `back` 传递给任一拼写。

```bash
ocx restore back
ocx eject back
```

### `ocx recover-history --legacy-openai`

在可逆备份支持存在之前重新映射了 Codex 应用历史的旧开发构建的显式恢复。如果历史数据库被锁定，请先关闭 Codex。

### `ocx uninstall`・`ocx remove`

仅在所有恢复步骤成功后才停止服务和代理，删除服务和 Codex shim，恢复原生 Codex，然后删除 opencodex 本地配置。`remove` 是 `uninstall` 的别名。配置清理需要新安装创建的所有权元数据。传统或共享目录将保持不变。

## 状态与健康

### `ocx status [--json]`

输出只读诊断摘要：代理 PID、`/healthz` 可达性、仪表板 URL、配置路径、默认提供商、Codex 自动启动设置、服务状态、shim 状态以及编辑后的有效 Codex 主目录。只有明确且可靠的 Windows Orca 运行时主目录签名才会添加实际应用与主目录不匹配的警告。`CODEX_HOME` 永远不会被自动更改。

人类可读的输出还包括 OAuth 登录摘要之后的 **OAuth 健康** 块。也就是说，如果所有已知账户都健康，则为 `OAuth health: ok`，或者对于每个不健康的账户，输出一行编辑后的 `OAuth health: warning`（提供商、掩码账户 ID、需要重新认证、速率或配额限制或更新冲突等状态），以及可选的 `Action:` 提示。账户 ID 会被编辑。令牌和电子邮件永远不会被打印。`--json` 契约目前不包含此健康块。

```bash
ocx status
ocx status --json
```

缩写示例：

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

实际对象还包含 `listen`（端口、主机名、运行时/配置源）、配置加载诊断以及捆绑的 Codex 插件诊断。JSON 模式是仅追加的。未来版本可能会添加字段，但现有字段应保持稳定。API 密钥、OAuth 令牌、认证头、请求内容、电子邮件和账户 ID 被有意排除。

### `ocx health [--json]`

检查正在运行的代理的身份。人类可读的输出报告 PID/端口。`--json` 输出 `{ok, pid, port}`。此命令仅在成功时以 0 退出，否则以 1 退出，因此适用于服务探测。

### `ocx ready [--json] [--wait [--timeout <seconds>]]`

通过无需认证的 `GET /readyz` 端点检查同步后的就绪状态。就绪时返回 `200`，`pending` 或终止状态 `failed` 时返回 `503` 并带有 `Retry-After: 1`。HTTP 的已清理标识字段为 `{service, version, uptime, pid, port, status}`。对于没有 `/readyz` 的旧代理，将作为 `unreachable` 失败关闭，而 `/healthz` 是单独的存活检查，而非就绪检查。默认情况下只探测一次。`--wait` 会轮询直到就绪或超时，但在看到终止 `failed` 时立即退出。默认超时时间为 45 秒，`--timeout <seconds>` 需要 `--wait`（1 到 300 秒的正整数）。CLI JSON 输出 `{ready, status, pid, port}`，其中 `status` 为 `ready`、`pending`、`failed` 或 `unreachable` 之一。退出代码：就绪为 0，未就绪/待定/失败/超时/不可达为 1，参数错误为 64。

### `ocx doctor`

执行只读环境和连接诊断：状态路径和文件系统类型、WSL 双安装、代理环境/配置、ChatGPT 可达性、Codex 插件和项目设置警告、待处理的历史迁移。在 Codex 应用和主目录目标部分，还会检测 Windows Orca 运行时与主目录的细微不匹配，并在适用时解释服务迁移。此诊断显示的路径会编辑 OS 用户名。医生会输出修复提示，但不会应用它们。

**OAuth 可靠性** 部分报告凭据存储是否可写、刷新单飞/锁文件是否可以在 `OPENCODEX_HOME` 中创建、不健康的 OAuth 或 Codex 池账户（编辑后的 ID）以及恢复 `Action:`，以及 Codex 转发路径不会创建官方客户端元数据的静态 OK。医生不会修改凭据或应用修复。

## 目录同步

### `ocx sync [--restart-codex]`

从所有配置的提供商获取实时模型列表，并将合并后的目录重新插入 Codex。在添加提供商后或更新可用模型时运行。

如果长时间运行的 Codex `app-server` 进程仍在运行，`ocx sync` 会警告即使 `opencodex-catalog.json` / `models_cache.json` 已更新，它可能仍会提供旧的内存中模型列表。传递 `--restart-codex` 以向当前用户拥有的匹配 `codex … app-server` 和 `codex-code-mode-host` 进程发送 `SIGTERM`（可能会中断活动轮次）。有意避免广泛的 `pkill -f codex` 匹配。

### `ocx sync-cache [--restart-codex]`

使 Codex 的本地模型选择器缓存失效，以便从活动的 opencodex 目录重建。与 `ocx sync` 相同的旧 `app-server` 警告和可选的 `--restart-codex` 行为适用。

## 后台服务

### `ocx service [install|repair|start|stop|status|uninstall|remove]`

将 opencodex 作为登录托管的后台服务运行（macOS **launchd**、Linux **systemd 用户单元**、Windows **任务计划程序**），该服务在登录时自动启动，并在崩溃时自动重启。服务以 `OCX_SERVICE=1` 运行，因此重启不会修改 Codex 配置。

| 子命令 | 操作 |
| --- | --- |
| 无 | 创建/更新并启动服务。 |
| `install` | 创建并启动服务。 |
| `repair` | 更新并重启现有服务，无需重新注册。 |
| `start` | 启动已安装的服务。 |
| `stop` | 停止服务并恢复原生 Codex。 |
| `status` | 报告服务和代理诊断以及日志路径。 |
| `uninstall` | 删除服务并恢复原生 Codex。 |
| `remove` | `uninstall` 的别名。 |

```bash
ocx service
ocx service install
ocx service repair
ocx service status
ocx service uninstall
```

在 Windows 上，`ocx service status` 会单独报告任务计划程序注册和 ID 验证的 OpenCodex 代理的可达性。不会输出本地化的 `schtasks` 表，因此摘要可以在 Windows 代码页之间保持可读。

在 Windows 上，创建任务计划程序条目需要提升权限。识别的本地化访问拒绝文本会保留现有的指导路径。如果该文本不可读，则回退需要拥有的命令形状 `/create /tn opencodex-proxy /xml <non-empty-path> /f`、状态 1 以及已确认的非提升令牌。仪表板的启动安全操作将能够自动请求 UAC。如果该回退无法确定令牌状态，则保留原始计划程序错误。外部任务和操作无法发出自动提升标记。批准仪表板的 UAC 提示，或在提升的 PowerShell 窗口中重新运行 `ocx service install`。

### `ocx codex-shim <install|status|uninstall|remove>`

使用轻量级自动启动脚本将基于脚本的 `codex` 启动器包装在 PATH 上。实际的 `codex.exe` 目标保持不变，以避免破坏精确的可执行调用。

在确认安装或修复之前，OpenCodex 会在绕过服务启动的情况下，使用 `--version` 运行保存的启动器。如果启动器将 `codex` 再次解析为 shim、以非零退出、超过 5 秒、留下子进程或无法安全验证和清理，则拒绝更改并回滚。因此 `codex-shim install` 不是无条件安装。如果被拒绝，请重新安装 Codex，使 PATH 条目指向具体的可执行文件或启动器，然后重试。如果动态命令管理器启动器无法满足这些验证，请改用 `ocx service install`。

升级时，重新生成并验证没有当前验证保护的现有 Unix shim。如果保存的启动器不安全，OpenCodex 不会留下危险的包装器，而是删除旧 shim 并恢复原始启动器。

如果完成的外部 Codex 更新覆盖了已安装的 shim，则下一个正常的 `ocx` 命令会备份稳定的新启动器，并在分派前恢复 shim。仍在修改中的启动器将保持不变，并在稍后重试。修复失败会警告，但不会使请求的命令失败。手动回退：`ocx codex-shim install`。设置 `codexShimAutoRestore` 为 `false`，或对于进程级选择退出，设置 `OPENCODEX_CODEX_SHIM_AUTO_RESTORE=0`。

| 子命令 | 操作 |
| --- | --- |
| `install` | 安装 shim（如果旧则修复）。 |
| `uninstall` | 删除 shim 并恢复原始 Codex 二进制文件。 |
| `remove` | `uninstall` 的别名。 |
| `status` | 报告 shim 状态（已安装、旧或缺失）。 |

```bash
ocx codex-shim install
ocx codex-shim status
ocx codex-shim uninstall
```

:::tip[服务 vs shim]
对于常驻后台代理，请使用 `ocx service`（推荐）。对于无需守护进程的轻量级按需启动，请使用 `ocx codex-shim`。代理仅在 `codex` 启动时启动。
:::

### `ocx tray <install|start|stop|status|uninstall|remove> [--json] [--no-start]`

安装并控制 Windows 状态托盘图标。在 Windows 登录时启动，并提供一键代理控制。`start` 和 `stop` 仅控制图标。使用其菜单控制代理。`--no-start` 适用于 `install`，安装托盘但不立即启动。

## 仪表板

### `ocx gui`

在 `http://localhost:<port>` 打开 [Web 仪表板](/guides/web-dashboard/)，如果代理未运行则自动启动。

## 更新

### `ocx update [--tag latest|preview]`

从 npm 自更新 opencodex。稳定安装使用 `@latest`。除非传递 `--tag latest|preview`，否则预览安装保留在 `@preview`。检测源代码检出，并指示改用 `git pull && bun install`，但如果已使用该标签的最新版本，则不执行任何操作。对于 npm 安装，在停止任何操作之前，会以有界方式检查 Unix 缓存的所有权和访问权限。嵌套符号链接使用 `lstat` 检查但不跟踪。在 Windows 上，明确跳过此仅限 Unix 的检查。如果检查失败，则中止更新，同时保持托盘和代理运行。之后，在文件被替换之前，正在运行的代理会停止。已安装的服务会重建并自动启动，而前台安装会输出 `ocx start` 作为下一步。仪表板更新记录会在保存前对配置文件/缓存路径和 UID/GID 值进行脱敏。

```bash
ocx update
ocx update --tag preview
```

新版本在 [发布工作流](https://github.com/lidge-jun/opencodex/actions/workflows/release.yml) 发布到 npm 后可用。