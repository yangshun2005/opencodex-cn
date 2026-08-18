---
title: Grok Build
description: 使用 opencodex 路由的任何模型，通过 xAI Grok Build 的命令行界面——只要代理在运行，模型就会自动注册到 ~/.grok/config.toml 中。
---

opencodex 在其本地端口上提供兼容 OpenAI 的 `POST /v1/chat/completions`（以及 `/v1/responses`）接口，而 Grok Build 支持基于 OpenAI 兼容服务器的自定义模型。从本次集成开始，opencodex 会自动将其整个可见目录注册到 Grok Build 中——无需手动编辑配置。

## 自动注册

当存在 `~/.grok` 目录时，`ocx start`（以及 `ocx ensure` 和 `ocx restart`）会向 `~/.grok/config.toml` 写入一个受管块：

```toml
# >>> opencodex managed block — do not edit (removed by `ocx stop`) >>>
[model.ocx-gpt-5-6-sol]
model = "gpt-5.6-sol"
base_url = "http://127.0.0.1:10100/v1"
api_backend = "chat_completions"
api_key = "opencodex-loopback"
name = "OCX gpt-5.6-sol"
# ... one [model.ocx-*] table per visible model ...
# <<< opencodex managed block <<<
```

- **增量添加：** 受管块之外您自己的配置绝不会被改动。在首次向已存在的文件注入之前，会创建一次性的备份文件 `~/.grok/config.toml.bak-opencodex`。
- **幂等性：** 每次 `ocx start`（以及启用了自动启动时的 `ocx ensure`）都会用当前目录替换受管块。
- **关闭时移除：** `ocx stop`、`ocx eject`、`ocx uninstall` 以及非服务守护进程的正常退出都会移除受管块，并逐字节恢复您的文件。在服务管理器下，关闭操作通过 `ocx stop`/`ocx uninstall` 执行（服务模式进程在重启之间会特意保留该块）。
- **冲突安全：** 您在 `[model.*]` 中已声明的别名会得到尊重（opencodex 会为其条目添加后缀）；损坏的围栏（只有开始标记而没有结束标记）会禁止任何自动更改，并提示手动修复。

之后，在 Grok Build 中选择模型：

```bash
grok models          # 列出 ocx-* 条目以及原生 grok 模型
grok -m ocx-anthropic-claude-opus-4-8 -p "hello"
# 或在 TUI 中：/model ocx-anthropic-claude-opus-4-8
```

## 关于认证的说明

Grok Build 要求自定义模型即使在本机回环（loopback）地址上也需要非空的 API 密钥。注入的条目带有占位符（`opencodex-loopback`）——opencodex 会忽略回环连接的准入密钥，因此这里不会使用真实的机密信息。

**自动注册仅在回环地址上有效。** 当 opencodex 绑定到非回环主机——包括通配符 `0.0.0.0` 和 `::`（这会开放所有接口）——时，请求需要您的真实准入令牌，而受管块无法安全地存储它。写入字面令牌会将您的机密信息放入 `~/.grok/config.toml`，并在每次 `ocx start`/`ensure`/`restart` 时覆盖您设置的值。因此，在这种情况下，opencodex 根本不会写入任何内容（并会删除先前回环绑定遗留的块），而您需要自行配置模型，将其放在受管标记之外，这样 opencodex 就无法覆盖。具体的表格式示例请参阅[手动配置方法](#manual-recipe-without-auto-registration)，并在 `base_url` 中指定从您运行 `grok` 的位置实际可达的主机，在 `api_key` 中指定 `OPENCODEX_API_AUTH_TOKEN`。

请勿在此处将 `api_key` 替换为 `env_key`。如果未设置 `model_provider`，未解析的 `env_key` 不会阻止请求——Grok 会回退到您的 xAI 会话令牌，并将其发送到条目中指定的任何 `base_url`，而对于局域网部署，这是一个非 xAI 的明文 HTTP 端点。

在模型级别注入的 `api_key` 在 Grok 的凭证链中优先用于这些模型，因此通过 opencodex 的调用无需额外的 `grok login`。请保留常规的 `grok login` / `XAI_API_KEY` 设置，用于原生 grok 模型以及任何直接访问 xAI 的 harness 功能。

## 无自动注册的手动配置方法

如果您自行管理 `~/.grok/config.toml`——或者 opencodex 绑定到非回环地址——请为每个模型添加带有**直接字段**的表，放在 `# >>> opencodex managed block` 标记之外：

```toml
[model.ocx-opus]
model = "anthropic/claude-opus-4-8"
base_url = "http://127.0.0.1:10100/v1"
api_backend = "chat_completions"
api_key = "opencodex-loopback"
```

对于网络可访问的代理，请在 `base_url` 中指定 `grok` 实际能够访问的地址，并使用您的准入令牌：

```toml
[model.ocx-opus]
model = "anthropic/claude-opus-4-8"
base_url = "http://192.168.1.10:10100/v1"   # 可达的主机，而非 127.0.0.1
api_backend = "chat_completions"
api_key = "your-OPENCODEX_API_AUTH_TOKEN"
```

不要依赖 `[model_providers.<id>]` 的继承来获取端点：截至 Grok Build 0.2.101，继承的 `base_url` 不适用于推理路由（请求会回退到默认的 xAI 代理并返回 401 错误）。模型级别的直接字段可以正确路由。

任何包含点的别名都需要加引号：裸的 `[model.grok-4.5]` 是一个三段路径，而不是 id `grok-4.5`。因此，生成的别名会完全避免使用点。

## 已知限制

- **Responses 后端和保持连接：** 在 upstream opencodex 静默期间，它会向 `/v1/responses` 流发送保持连接的 `response.heartbeat` 事件。Grok Build 中的 Responses 解码器会拒绝未知的事件类型，因此手动配置的 `api_backend = "responses"` 模型在慢速 upstream 上可能会在对话中途中断。自动注册的条目强制使用 `api_backend = "chat_completions"`，在这种情况下，原始的 heartbeat 帧永远不会可见。
- **安装服务时的 `ocx restart`：** 正在运行的代理自身管理排空和替换，因此服务监督和受管块得以保留。该命令只有在同一端口上另一个具有已验证身份的进程变为健康状态后才会成功退出。
- **配置读取时间：** 为了获得最可预测的行为，请先启动 opencodex，然后再启动 `grok`。Grok Build 会监视 `~/.grok/config.toml`，并在 `[model]` 部分实际发生变化时重新加载它（大约有 1 秒的去抖时间，按内容比较），因此更新后的块无需重启即可到达已打开的会话。要检查 Grok 实际解析了什么，请运行 `grok inspect`：它会列出配置来源，并警告被拒绝的字段。但不会打印允许的模型列表。请注意，一个 TOML 错误会使*整个*用户配置层失效，因此 opencodex 会原子性地写入文件——Grok 永远不会看到半写入的 `config.toml`。
- **目录更新：** 受管块反映的是注入时的目录状态。添加提供程序或模型后，请运行 `ocx ensure`（或重启代理）以更新它。