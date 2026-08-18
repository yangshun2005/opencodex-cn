---
title: CLI 参考
description: 命令分发、退出代码以及所有 ocx 命令家族的参考。
---

opencodex CLI 是 `ocx`。它根据第一个命令名称进行分发，文档化的别名如 `setup`/`init`、`restore`/`eject` 和 `models`/`model` 会指向同一操作。未知命令和不正确的调用形式被视为错误。

运行 `ocx help`（或 `ocx --help` / `ocx -h`）获取顶层帮助。对于帮助表中注册的命令，请使用 `ocx help <command>`、`ocx <command> --help` 或 `ocx <command> -h`。help 和 version 命令是只读的：它们不会启动、停止、安装、删除或重写 Codex 或 opencodex 的状态。

## 命令家族

- [生命周期](/reference/cli/lifecycle/) — 设置、代理和服务生命周期、健康检查、诊断、目录同步、仪表板和更新。
- [提供商、账户和模型](/reference/cli/providers-accounts/) — 提供商配置、身份验证、凭据池、配额、自定义模型、可见性、选定模型和上下文上限。
- [代理、路由和集成](/reference/cli/agents/) — 多代理控制、组合、可观测性、准入密钥、客户端集成、运行时设置和验证配置。

## 无头模式下的行为

管理命令通过管理 API 对活动代理进行往返，使用记录的运行时端口和身份验证，而不是维护第二条配置路径。已停止或不可用的代理表现为 HTTP 503，并导致 CLI 退出代码非零。明确记录为离线配置操作的命令，则可以在没有活动代理的情况下验证和编辑配置文件。

在不产生歧义的情况下，`list` 或 `status` 是默认操作。对于结构化快照，请使用 `--json`；对于流式请求日志，请使用 `ocx observe logs --follow --jsonl`。主题、语言、导航和其他纯视觉的浏览器状态不在 CLI 覆盖范围内；Cloudflare Tunnel 的设置也不在此命令集内。

## 退出代码和确认

成功的命令以代码 0 结束。不正确的使用、未知命令或资源、失败的 API 操作以及必需服务不可用会导致非零代码。`ocx health` 命令仅在代理健康时返回 0，在所有其他情况下返回 1，因此可以用作服务探针。脚本应检查退出代码，而不是解析人类可读的输出。

在非交互式使用中，破坏性的删除、导入、信用消耗和更新操作（文档中要求确认的）需要 `--yes`。此标志是明确同意；缺少标志不应静默确认操作。

## 版本和内部分发目标

`ocx --version`、`ocx -v` 和 `ocx version` 打印一行适合脚本使用的版本信息，然后退出。

两个分发点被有意排除在常规帮助之外：
`__refresh-version [preview]` 在单独进程中刷新更新通知缓存，而 `__gui-update-worker <job-id> [latest|preview] [restart]` 执行仪表板更新任务。这些是内部实现细节，而非稳定的用户命令。仪表板记录 worker 的 PID，能够在其 worker 死亡时恢复活动任务，将没有 PID 的旧活动记录视为十分钟后过期，并保护活动 worker 免受并发更新的影响。