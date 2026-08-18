---
title: 安装
description: 安装 opencodex(ocx) 代理及其前提条件，并确认其能够正常运行。
---

安装 opencodex 时，会同时提供指向同一可执行文件的 `ocx` 和 `opencodex` 命令。
两者都会运行一个基于 Bun 的小型本地 HTTP 服务器。模型请求会被转发到由路由选定的提供商，
如有必要，视觉和网页搜索辅助功能可能会使用 ChatGPT 登录。

## 前提条件

| 要求 | 原因 |
 --- | --- |
| **[Node](https://nodejs.org) ≥ 18** | `ocx` 在 Bun 运行时上运行，但该运行时会通过 `npm install` 自动捆绑，因此您**无需**自行安装 Bun。 |
| **[OpenAI Codex](https://openai.com/codex)**（CLI、App 或 SDK） | 这是由 opencodex 代理的客户端。opencodex 会写入 `$CODEX_HOME/config.toml`（默认为 `~/.codex/config.toml`）。 |
| 提供商账户或 API 密钥 | Anthropic、xAI、Kimi、Ollama Cloud、OpenRouter、OpenAI API 密钥、OpenAI 兼容端点或 ChatGPT 登录。 |

## 安装

```bash
npm install -g @bitkyc08/opencodex
```

:::note[npm 阻止了 bun 的 postinstall 脚本？]
较新版本的 npm 可能会阻止 bun 的 postinstall 脚本（`npm warn
install-scripts ... blocked because they are not covered by allowScripts`）。
在这种情况下，捆绑的 Bun 运行时将不会被准备，因此请允许 bun 脚本并
重新安装。npm 警告中的省略命令不包含包名，并且会重新安装当前
目录，因此请务必明确指定包名：

```bash
npm install -g --allow-scripts=bun @bitkyc08/opencodex

# 如果最初使用 sudo 安装，请保持使用 sudo：
sudo npm install -g --allow-scripts=bun @bitkyc08/opencodex
```
:::

确认两个命令都在 `PATH` 中：

```bash
ocx --version
opencodex --version
```

### 分发渠道

稳定渠道的 `latest` 已经包含了用于 ChatGPT、OpenAI API 密钥、OpenRouter 以及实验性 Cursor 路径的
GPT-5.6 Sol/Terra/Luna 目录信息。但是，这并不授予模型的使用权限。
仅在尝试尚未正式发布的 opencodex 构建版本时，才使用 preview 渠道：

```bash
npm install -g @bitkyc08/opencodex@preview
ocx update --tag preview
```

## 从源码运行

如需直接修改 opencodex 本身并进行开发：

```bash
git clone https://github.com/lidge-jun/opencodex.git
cd opencodex
bun install
bun run dev:proxy   # 以开发模式启动代理 API (src/cli/index.ts start)
bun run dev:gui     # 启动仪表盘开发服务器（在另一个终端）
```

`bun run dev` 仍作为 `bun run dev:proxy` 的别名保留。代理 API 公开 `/healthz`、
`/v1/responses` 和 `/api/*` 端点，并且 `GET /` 仅在 `bun run build:gui` 生成 `gui/dist` 之后
才提供打包好的仪表盘。在编辑仪表盘时，请使用 `bun run dev:gui` 单独运行前端。

## 生成的文件

opencodex 的状态文件存储在 `$OPENCODEX_HOME`（默认为 `~/.opencodex`）下，而 Codex 集成文件则存储在
`$CODEX_HOME`（默认为 `~/.codex`）下。

| 路径 | 用途 |
 --- | --- |
| `$OPENCODEX_HOME/config.json` | 提供商、默认提供商、端口和选项。 |
| `$OPENCODEX_HOME/ocx.pid` | 正在运行的代理的 PID（单实例保护）。 |
| `$OPENCODEX_HOME/runtime-port.json` | 包含当前 PID、主机名和端口（包括自动选择的备用端口）。 |
| `$OPENCODEX_HOME/auth.json` | 保存的 OAuth 认证信息（在 `ocx login` 时）。 |
| `$OPENCODEX_HOME/catalog-backup*.json` | opencodex 在修改前创建的 Codex 模型目录备份。 |
| `$CODEX_HOME/config.toml` | 对于仅限本地的配置，opencodex 会添加其管理的根级 `openai_base_url`。如果要绑定到非本地地址，请使用 `model_provider = "opencodex"` 和 `[model_providers.opencodex]`，以便 Codex 能够发送 API 认证头。 |
| `$CODEX_HOME/opencodex.config.toml` | 与默认 Codex 配置一起生成的参考用 fallback 配置文件。 |
| `$CODEX_HOME/opencodex-catalog.json` | Codex 使用的原生及路由模型目录。 |

:::note
opencodex 绝不会删除 Codex 配置。所有注入都是可逆的 — `ocx stop`、`ocx restore`、
或 `ocx eject` 会精确地仅删除 opencodex 添加的行，并恢复原生 Codex。
:::

## 下一步

继续阅读[快速开始](/ja/getting-started/quickstart/)以配置您的第一个提供商，或阅读
[工作原理](/ja/getting-started/how-it-works/)以了解其架构。