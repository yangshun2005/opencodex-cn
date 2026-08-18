---
title: 快速入门
description: 配置您的第一个提供商，并通过三个命令通过 opencodex 路由 OpenAI Codex。
---

本指南将引导您从全新安装到针对非 OpenAI 模型运行 Codex。

## 1. 运行设置向导

```bash
ocx init
```

`ocx init` 将引导您完成以下步骤：

1. **选择提供商** — 从 79 个内置注册表预设中选择一个，或选择 `custom` 以输入基础 URL 和适配器。
2. **API 密钥** — 粘贴密钥或引用环境变量，例如 `${ANTHROPIC_API_KEY}`。
3. **默认模型** — 对于密钥、本地或自定义提供商，接受预设或输入模型 ID。
4. **代理端口** — 默认为 `10100`。
5. **是否注入 Codex？** — 在常规回环设置中，opencodex 会将根 `openai_base_url` 重写为 `$CODEX_HOME/config.toml`（默认为 `~/.codex/config.toml`），以便 Codex 的内置 `openai` 提供商以代理为目标。对于远程/LAN 绑定，则改用带有 API 认证头的专用提供商条目。
6. **是否安装自动启动 shim？** — 启用后，启动 `codex` 将首先运行 `ocx ensure`。

结果保存在 `$OPENCODEX_HOME/config.json`（默认为 `~/.opencodex/config.json`）。

:::note[GPT-5.6 发布条目]
当前稳定版本为 ChatGPT 直通、OpenAI API 密钥、OpenRouter 和实验性 Cursor 适配器预置了 GPT-5.6 Sol/Terra/Luna。这些仅在您的上游账户具有访问权限时有效。OpenAI API 密钥和 OpenRouter 预设会通告 922,000 个令牌的可用上下文窗口。Cursor 保留其自身适配器的元数据。
:::

## 2. 启动代理

```bash
ocx start            # 默认为端口 10100
ocx start --port 8080
```

启动时，opencodex 会：

- 将 PID 写入 `~/.opencodex/ocx.pid`（并拒绝双重启动）。
- 检测提供商支持的实时模型，并**同步 Codex 模型目录中的原生条目和路由条目**，
- 在 `http://localhost:<port>/v1` 上监听。

如果请求的端口繁忙，`ocx start` 将选择一个空闲端口，将其记录在 `runtime-port.json` 中，并更新 Codex 以使用实时监听器。

验证一下：

```bash
ocx status
ocx gui       # 在实时端口上打开仪表板
```

## 3. 使用 Codex

Codex 现在将透明地与 opencodex 通信。

```bash
codex "Refactor this function for readability"
```

要定位特定的路由模型，请使用 Codex 模型选择器中显示的 `provider/model` 形式。

```bash
codex -m "anthropic/claude-opus-5" "Explain this stack trace"
codex -m "ollama-cloud/glm-5.2"      "Write a SQL migration"
```

## 选择子代理模型（可选）

新配置包含 Codex 子代理选择器中的五个原生模型：`gpt-5.5`、`gpt-5.6-sol`、`gpt-5.6-terra`、`gpt-5.6-luna` 和 `gpt-5.4-mini`。打开 `ocx gui` 以替换或重新排序最多五个原生或路由模型。仪表板还允许您设置一个首选的子代理模型和推理负载。要选择 v1/base/v2 并了解何时应用指导、原生默认值和回退，请参阅[子代理界面](/guides/sub-agent-surface/)。

## 登录而非粘贴密钥

某些提供商支持真实账户登录（OAuth、自动刷新）。

```bash
ocx login xai          # 或：anthropic, kimi, kiro, google-antigravity, cursor
ocx logout xai
```

OpenAI 本身**不需要密钥**。默认提供商将直接转发您现有的 `codex login` 凭据（请参阅[提供商](/guides/providers/)）。

## 停止与恢复

```bash
ocx stop          # 停止代理并恢复原生 Codex
ocx restore       # 恢复原生 Codex 而不停止（别名：ocx eject）
ocx restore back  # 再次通过仍在运行的代理路由 Codex
```

## 下一步

- [工作原理](/getting-started/how-it-works/) — 每个请求会发生什么。
- [提供商](/guides/providers/) — 所有认证方法。
- [配置](/reference/configuration/) — `config.json` 的完整参考。