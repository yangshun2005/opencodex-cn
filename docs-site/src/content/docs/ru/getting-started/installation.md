---
title: 安装
description: 安装 opencodex (ocx) 代理及其必要组件，并确保其能够运行。
---

opencodex 会安装两个等效的命令名称：`ocx` 和 `opencodex`。两者都启动同一个
小型本地 HTTP 服务器（基于 Bun 构建）。对模型的请求会发送到由路由选择
的提供商；可选的视觉和网页搜索辅助进程也可以在路由模型需要时使用
您的 ChatGPT 登录信息。

## 前提条件

| 要求 | 目的 |
| --- | --- |
| **[Node](https://nodejs.org) ≥ 18** | `ocx` 在 Bun 运行时上运行，但该运行时会通过 `npm install` 自动捆绑安装——**无需**单独安装 Bun。 |
| **[OpenAI Codex](https://openai.com/codex)**（CLI、App 或 SDK） | opencodex 所服务的客户端。opencodex 将数据写入 `$CODEX_HOME/config.toml`（默认为 `~/.codex/config.toml`）。 |
| 提供商账户或 API 密钥 | Anthropic、xAI、Kimi、Ollama Cloud、OpenRouter、兼容 OpenAI 的端点或您的 ChatGPT 登录信息。 |

## 安装

```bash
npm install -g @bitkyc08/opencodex
```

:::note[npm 阻止了 bun 的 postinstall 脚本？]
较新版本的 npm 可能会阻止 bun 的 postinstall 脚本（`npm warn
install-scripts ... blocked because they are not covered by allowScripts`），
导致内置的 Bun 运行时未被准备。请通过允许 bun 脚本重新安装
该包——务必指定包名：npm 的简化提示中不包含它，如果不指定，
则会重新安装当前目录而不是该包：

```bash
npm install -g --allow-scripts=bun @bitkyc08/opencodex

# 如果最初使用 sudo 安装，请继续使用 sudo：
sudo npm install -g --allow-scripts=bun @bitkyc08/opencodex
```
:::

确保两个命令别名在 `PATH` 中都可用：

```bash
ocx --version
opencodex --version
```

### 发布渠道

稳定的 `latest` 渠道已包含对 GPT-5.6 Sol/Terra/Luna 目录的支持，适用于 ChatGPT、
基于 API 密钥的 OpenAI、OpenRouter 和实验性 Cursor 路由。上游提供商的访问权限
仍取决于您的账户；目录条目本身并不授予访问权限。仅使用 `preview` 渠道测试
尚未发布的 opencodex 构建版本：

```bash
npm install -g @bitkyc08/opencodex@preview
ocx update --tag preview
```

## 从源代码运行

要参与 opencodex 本身的开发：

```bash
git clone https://github.com/lidge-jun/opencodex.git
cd opencodex
bun install
bun run dev:proxy   # 以开发模式启动 API 代理 (src/cli/index.ts start)
bun run dev:gui     # 在另一个终端启动控制面板开发服务器
```

`bun run dev` 仍然是 `bun run dev:proxy` 的别名。API 代理提供 `/healthz`、
`/v1/responses` 和 `/api/*` 端点；只有在 `bun run build:gui` 创建 `gui/dist` 之后，
`GET /` 才会提供打包好的控制面板。在开发控制面板时，请使用 `bun run dev:gui`
单独运行前端。

## 生成的文件

opencodex 的状态存储在 `$OPENCODEX_HOME`（默认为 `~/.opencodex`）。与 Codex 的
集成文件位于 `$CODEX_HOME`（默认为 `~/.codex`）。

| 路径 | 用途 |
| --- | --- |
| `$OPENCODEX_HOME/config.json` | 您的提供商、默认提供商、端口和参数。 |
| `$OPENCODEX_HOME/ocx.pid` | 正在运行的代理的 PID（防止重复启动）。 |
| `$OPENCODEX_HOME/runtime-port.json` | 当前的 PID、主机名和端口，包括自动选择的备用端口。 |
| `$OPENCODEX_HOME/auth.json` | 保存的 OAuth 凭据（在 `ocx login` 之后）。 |
| `$OPENCODEX_HOME/catalog-backup*.json` | 在 opencodex 修改 Codex 模型目录之前创建的备份。 |
| `$CODEX_HOME/config.toml` | 在 loopback 地址上，opencodex 会添加一个带有自身标记的根级 `openai_base_url`；当绑定到非 loopback 地址时，则使用 `model_provider = "opencodex"` 和 `[model_providers.opencodex]`，以便 Codex 能够发送 API 认证头。 |
| `$CODEX_HOME/opencodex.config.toml` | 与主 Codex 配置并排写入的备份/参考配置文件。 |
| `$CODEX_HOME/opencodex-catalog.json` | 由 Codex 使用的同步后的原生和可路由模型目录。 |

:::note
opencodex 绝不会删除您的 Codex 配置。每次注入都是可逆的——`ocx stop`、
`ocx restore` 或 `ocx eject` 会精确移除 opencodex 添加的行，并恢复
原生 Codex。
:::

## 下一步

前往[快速开始](/ru/getting-started/quickstart/)章节配置您的
第一个提供商，或阅读[工作原理](/ru/getting-started/how-it-works/)
以了解其架构。