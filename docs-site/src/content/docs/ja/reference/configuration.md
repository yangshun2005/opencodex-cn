---
title: 配置参考
description: opencodex 存储配置的位置、如何应用编辑，以及所有配置区域的链接。
---

opencodex 将持久化配置存储在 `$OPENCODEX_HOME/config.json`（通常是 `~/.opencodex/config.json`）。在 Windows 上，默认路径是 `%USERPROFILE%\.opencodex\config.json`。

## 如何编辑配置

选择适合您任务的编辑渠道。

- **仪表盘：** 使用 Web UI 进行引导式提供商、模型、代理、访问和存储设置。
- **CLI：** `ocx init` 创建初始文件，而 `ocx provider`、`ocx models`、`ocx combo`、`ocx agent` 和 `ocx config` 则更新或检查各自的设置。
- **文件：** 直接编辑 `config.json` 中的字段，无需使用专用 UI 或 CLI 命令。该文件必须保持为有效的 JSON。

仪表盘、管理 API 和可修改的 CLI 命令都写入同一个文件。优先使用这些渠道，或在手动编辑前停止代理。正在运行的进程会将配置保存在内存中，因此稍后的实时保存可能会用快照覆盖无关的手动编辑。实时保存会合并外部编辑的 `claudeCode` 和监听器绑定字段，并为这些路径设置了显式的冲突保护，但该保护并未覆盖所有子树。

如果文件无法解析，opencodex 会将其备份为 `config.json.invalid-<timestamp>`，在控制台显示警告，并使用默认配置启动。即使文件缺失，也会使用新安装的默认配置，即一个 `openai` 转发提供商。

## 优先级和默认值

`config.json` 中的有效值会覆盖内置默认值。如果可选字段缺失，则使用相应域页面中记录的默认值。`OPENCODEX_HOME` 的优先级高于默认配置目录。接受环境引用（如 `apiKey: "${PROVIDER_API_KEY}"`）的字段会在请求时解析该变量。对于出站代理，已设置的 `HTTP_PROXY` 或 `HTTPS_PROXY` 环境变量优先于顶层的 `proxy` 字段。

路由有自己有序的解析规则。请参阅 [路由](/reference/configuration/routing/)。

## 配置区域

- [提供商](/reference/configuration/providers/) — 提供商条目、认证、端点、目录、白名单、上下文限制、配额以及提供商特定选项。
- [路由](/reference/configuration/routing/) — `defaultProvider`、模型解析顺序、组合、别名和组合效果的默认值。
- [代理](/reference/configuration/agents/) — 多代理模式、委派指南、回退模型、原生与默认同步以及效果上限。
- [服务器与运行时](/reference/configuration/server/) — 监听器与远程访问、准入密钥、超时、存储、边车、启动行为以及影子调用。

## 避免在文件中泄露机密

优先使用 `${ENV_VAR}` 引用来引用 API 密钥。字面量的 `apiKey`、`apiKeyPool[].key` 和 `apiKeys[].key` 值属于机密。请勿提交、粘贴到日志或分享它们。OAuth 和转发提供商令牌存储在 `config.json` 之外的单独凭据存储中。账户 ID 和电子邮件也应保密。如果支持，请使用公共选择器别名。

:::note[原子写入]
opencodex 通过临时文件写入受管的 `config.toml` 和 `opencodex-catalog.json` 文件，然后进行重命名（`atomicWriteFile`）。这可以防止在 `ocx stop` 或代理关闭处理程序等并发写入者同时恢复 Codex 时产生部分文件。
:::