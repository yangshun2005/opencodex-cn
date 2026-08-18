---
title: 配置参考
description: opencodex 在哪里存储配置、如何应用更改，以及在哪里查找所有配置域的参考。
---

opencodex 将持久化配置存储在 `$OPENCODEX_HOME/config.json` 中，通常位于
`~/.opencodex/config.json`。在 Windows 上，默认路径为
`%USERPROFILE%\.opencodex\config.json`。

## 编辑配置的方法

根据任务选择编辑渠道：

- **仪表盘：** 使用 Web UI 逐步配置提供商、模型、代理、访问权限和存储。
- **CLI：** `ocx init` 创建初始文件，而 `ocx provider`、`ocx models`、`ocx combo`、`ocx agent` 和 `ocx config` 等命令会更新或显示它们所属的设置。
- **文件：** 对于没有独立 UI 或 CLI 命令的字段，直接编辑 `config.json`。该文件必须保持为有效的 JSON。

仪表盘、管理 API 和 CLI 的修改命令都写入同一个文件。建议优先使用这些渠道，或者在手动编辑前停止代理。正在运行的进程会将配置保存在内存中，因此之后“热”保存可能会用其快照覆盖不相关的手动更改。热保存能够合并 `claudeCode` 字段和监听器绑定的外部更改，前提是这些路径有明确的冲突保护，但此保护并未覆盖所有子树。

如果文件无法解析，opencodex 会将其备份为 `config.json.invalid-<timestamp>`，在控制台输出警告，并使用默认设置启动。如果文件不存在，则使用相同的新默认配置：一个 forward 提供商 `openai`。

## 优先级和默认值

`config.json` 中的有效值会覆盖内置默认值。对于缺失的可选字段，将应用相应域页面中描述的默认值。`OPENCODEX_HOME` 的优先级高于默认配置目录。接受环境变量引用的字段，例如 `apiKey: "${PROVIDER_API_KEY}"`，会在请求时解析该变量。对于出站代理，已设置的 `HTTP_PROXY` 或 `HTTPS_PROXY` 优先级高于顶层 `proxy` 字段。

路由有自己的一套有序解析规则；请参阅 [路由](/reference/configuration/routing/)。

## 配置域

- [提供商](/reference/configuration/providers/) — 提供商条目、认证、端点、目录、允许列表、上下文限制、配额和提供商特定参数。
- [路由](/reference/configuration/routing/) — `defaultProvider`、模型解析顺序、组合、别名以及默认的组合工作量值。
- [代理](/reference/configuration/agents/) — 多代理模式、委派指导、回退模型、原生默认值同步和工作量上限。
- [服务器与运行时](/reference/configuration/server/) — 监听器与远程访问、准入密钥、超时、存储、sidecar、启动行为和影子调用。

## 不要在文件中存储机密信息

对于 API 密钥，建议使用 `${ENV_VAR}` 引用。`apiKey`、`apiKeyPool[].key` 和 `apiKeys[].key` 的字面值属于机密；不要提交它们、不要将其放入日志，也不要分享。OAuth 令牌和 forward 提供商令牌存储在单独的凭据存储中，而不是 `config.json`。账户 ID 和电子邮件也应保持私密；在可能的情况下，使用公共别名作为选择器。

:::note[原子写入]
opencodex 通过临时文件加重命名（`atomicWriteFile`）的方式写入受管文件 `config.toml` 和 `opencodex-catalog.json`。
这可以防止在多个写入者同时触发时（例如 `ocx stop` 和代理自身的关闭处理器都在恢复 Codex）产生部分写入的文件。
:::