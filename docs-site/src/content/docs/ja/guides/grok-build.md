---
title: Grok 构建
description: 通过 opencodex 使用路由模型，从 xAI 的 Grok Build CLI 访问。模型会在代理运行时自动注册到 ~/.grok/config.toml 中。
---

opencodex 在本地端口提供 OpenAI 兼容的 `POST /v1/chat/completions`（以及 `/v1/responses`）接口，而 Grok Build 支持针对 OpenAI 兼容服务器的自定义模型。通过此集成，opencodex 会将整个可见目录自动注册到 Grok Build 中，无需手动编辑配置。

## 自动注册

如果 `~/.grok` 目录存在，`ocx start`（以及 `ocx ensure` / `ocx restart`）会将受管配置块写入 `~/.grok/config.toml`。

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

- **追加：** 绝不会触碰围栏外的用户自定义配置。首次注入到现有文件时，会生成一次性备份至 `~/.grok/config.toml.bak-opencodex`。
- **幂等性：** 每次 `ocx start`（以及启用自动启动时的 `ocx ensure`）都会用包含当前目录的围栏块替换原有围栏块。
- **拆除时删除：** `ocx stop`、`ocx eject`、`ocx uninstall` 以及优雅的非服务守护进程关闭都会移除围栏块，并将文件按字节精确恢复。在服务管理器下，拆除操作通过 `ocx stop`/`ocx uninstall` 进行（服务模式进程在重新生成后有意保留该块）。
- **冲突安全：** 已在自定义 `[model.*]` 表中定义的别名会被尊重（opencodex 会为其自身条目添加后缀）；损坏的围栏（有开始标记但无结束标记）会拒绝自动修改，并要求手动修复。

接下来，在 Grok Build 中选择模型。

```bash
grok models          # 列出 ocx-* 条目以及原生 grok 模型
grok -m ocx-anthropic-claude-opus-4-8 -p "hello"
# 或在 TUI 中： /model ocx-anthropic-claude-opus-4-8
```

## 认证说明

Grok Build 要求自定义模型即使通过回环地址连接也必须提供非空的 API 密钥。插入的条目包含占位符（`opencodex-loopback`）。由于 opencodex 会忽略回环连接的准入密钥，因此实际的密钥内容无关紧要。

**自动注册仅限回环。** 如果 opencodex 绑定到非回环主机（包括暴露所有接口的通配符 `0.0.0.0` 和 `::`），则请求需要实际的准入令牌，而受管块无法安全地携带该令牌。写入字面量令牌会将密钥暴露在 `~/.grok/config.toml` 中，并且该设置会在下次 `ocx start`/`ensure`/`restart` 时被覆盖。因此，在这种情况下，opencodex 不会写入任何内容（并会删除之前回环绑定遗留的所有块），您需要在受管标记之外自行配置模型。opencodex 的任何操作都不会破坏您的模型。请参阅[手动配置方法](#manual-recipe-without-auto-registration)以获取准确的表结构，并确保同时设置 `base_url`（从运行 `grok` 的位置实际可达的主机）和 `api_key`（`OPENCODEX_API_AUTH_TOKEN`）。

不要在此处将 `api_key` 替换为 `env_key`。如果未设置 `model_provider`，解析失败的 `env_key` 不会阻止请求。Grok 会转而使用 xAI 会话令牌，并将其发送到条目名称所对应的 `base_url`。对于局域网部署，这是一个非 xAI 的明文 HTTP 端点。

每个注入模型的 `api_key` 位于这些模型的 Grok 凭据链首位，因此对抗 opencodex 时无需额外的 Grok 登录。对于原生 grok 模型以及直接连接 xAI 的工具功能，请保持常规的 `grok login` / `XAI_API_KEY` 设置。

## 手动配置方法（无自动注册）

如果您自行管理 `~/.grok/config.toml`，或者 opencodex 位于非回环绑定上，请在 `# >>> opencodex managed block` 标记之外添加包含**直接字段**的每个模型表。

```toml
[model.ocx-opus]
model = "anthropic/claude-opus-4-8"
base_url = "http://127.0.0.1:10100/v1"
api_backend = "chat_completions"
api_key = "opencodex-loopback"
```

对于网络可达的代理，请将 `base_url` 设置为 `grok` 实际拨号并能使用准入令牌的地址。

```toml
[model.ocx-opus]
model = "anthropic/claude-opus-4-8"
base_url = "http://192.168.1.10:10100/v1"   # 可达主机，而非 127.0.0.1
api_backend = "chat_completions"
api_key = "your-OPENCODEX_API_AUTH_TOKEN"
```

不要依赖端点的 `[model_providers.<id>]` 继承。在 Grok Build 0.2.101 中，继承的 `base_url` 不适用于推理路由（请求会回退到默认的 xAI 代理并以 401 失败）。请正确设置每个模型的字段以确保路由正确。

包含点的别名需要用引号括起来。裸的 `[model.grok-4.5]` 会被解析为三段式键路径，而非 ID `grok-4.5`。因此，生成的别名中完全避免了使用点。

## 已知限制

- **后端与心跳响应：** opencodex 会在上游静默期间向 `/v1/responses` 流发送 `response.heartbeat` 心跳。Grok Build 的 Responses 解码器会拒绝未知事件类型，因此手动配置的 `api_backend = "responses"` 模型在慢速上游的轮次中可能会失败。自动注册的条目固定使用 `api_backend = "chat_completions"`，不会暴露原始心跳帧。
- **服务安装下的 `ocx restart`：** 运行中的代理负责协调重启授权和排空，旧进程退出后，已安装的服务管理器会启动替换进程。服务监控得以维持。仅当使用回环自动注册时，受管块也会在交接期间保留。非回环配置下需手动管理 Grok 设置。仅当确认同一端口上有另一个 ID 验证通过的进程就绪时，重启才会成功。
- **配置读取时机：** 先启动 opencodex，再启动 `grok`，以获得可预测的结果。Grok Build 会监视 `~/.grok/config.toml`，并在 `[model]` 表实际发生变化时（内容比较后约 1 秒去抖）重新加载，因此更新后的块无需重启即可到达已打开的会话。要查看 Grok 解析的内容，请运行 `grok inspect`。它会列出已加载的配置源，并对被拒绝的字段发出警告，但不会输出解析后的模型列表。请注意，单个 TOML 错误会使整个用户配置层失效，这也是 opencodex 原子写入文件的原因。Grok 永远不会看到写入一半的配置。
- **目录更新：** 围栏块反映的是注入时的目录。之后添加提供方或模型时，请运行 `ocx ensure`（或重启代理）以更新。