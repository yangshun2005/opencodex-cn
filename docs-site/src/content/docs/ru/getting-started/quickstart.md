---
title: 快速开始
description: 通过三条命令设置您的第一个提供商，并让 OpenAI Codex 经由 opencodex 进行路由。
---

本指南将引导您从全新安装到使用非 OpenAI 模型运行 Codex。

## 1. 启动配置向导

```bash
ocx init
```

`ocx init` 将引导您完成以下步骤：

1. **选择提供商** — 从 79 个内置注册表预设中选择一个，或选择 `custom` 以手动输入基础 URL 和适配器。
2. **API 密钥** — 粘贴密钥或引用环境变量，格式如 `${ANTHROPIC_API_KEY}`。
3. **默认模型** — 对于带密钥的提供商、本地提供商和 `custom` 提供商，接受预设中的值或输入模型 ID。
4. **代理端口** — 默认为 `10100`。
5. **注入到 Codex？** — 对于常规的 loopback 设置，opencodex 会将根级 `openai_base_url` 添加到 `$CODEX_HOME/config.toml`（默认为 `~/.codex/config.toml`），使 Codex 内置的 `openai` 提供商指向代理。当绑定到远程/LAN 地址时，将改用带有 API 认证头的单独提供商条目。
6. **安装自动启动 shim？** — 如果启用，运行 `codex` 时将首先执行 `ocx ensure`。

结果保存在 `$OPENCODEX_HOME/config.json`（默认为 `~/.opencodex/config.json`）。

:::note[GPT-5.6 发布记录]
当前稳定版本为 passthrough ChatGPT、基于 API 密钥的 OpenAI、OpenRouter 以及实验性的 Cursor 适配器添加了 GPT-5.6 Sol/Terra/Luna。这些模型仅在相应上游账户具有访问权限时才可用。基于 API 密钥的 OpenAI 和 OpenRouter 预设声明使用的上下文窗口为 922,000 个 token；Cursor 保留其自身的适配器元数据。
:::

## 2. 启动代理

```bash
ocx start            # 默认使用端口 10100
ocx start --port 8080
```

启动 opencodex 时，它会：

- 将其 PID 写入 `~/.opencodex/ocx.pid`（并拒绝重复启动），
- 在提供商支持的情况下发现可用模型，并**将原生及可路由的模型条目同步到 Codex 的模型目录**，
- 监听 `http://localhost:<port>/v1`。

如果请求的端口已被占用，`ocx start` 会选择空闲端口，将其写入 `runtime-port.json`，并更新 Codex 配置以使用实际地址。

验证：

```bash
ocx status
ocx gui       # 在活动端口打开仪表盘
```

## 3. 使用 Codex

现在 Codex 可以透明地与 opencodex 通信：

```bash
codex "重构此函数以提高可读性"
```

要使用特定的可路由模型，请使用 `provider/model` 格式，该格式会显示在 Codex 的模型选择器中：

```bash
codex -m "anthropic/claude-opus-5" "解释此堆栈跟踪"
codex -m "ollama-cloud/glm-5.2"      "编写一个 SQL 迁移脚本"
```

## 选择子代理模型（可选）

在新配置中，Codex 的子代理选择器会显示五个原生模型：`gpt-5.5`、`gpt-5.6-sol`、`gpt-5.6-terra`、`gpt-5.6-luna` 和 `gpt-5.4-mini`。打开 `ocx gui` 可替换或重新排序最多五个原生或可路由模型。在仪表盘中，您还可以设置一个首选的子代理模型和推理级别。有关选择 v1/base/v2 以及了解何时应用 guidance、原生默认值和 fallback 的详细信息，请参阅[子代理界面](/guides/sub-agent-surface/)部分。

## 使用账户登录而非粘贴密钥

某些提供商支持完整的账户登录（带自动刷新的 OAuth）：

```bash
ocx login xai          # 或：anthropic, kimi, kiro, google-antigravity, cursor
ocx logout xai
```

OpenAI 本身**不需要**密钥 — 默认提供商直接转发您现有的 `codex login` 凭据（请参阅[提供商](/guides/providers/)）。

## 停止与恢复

```bash
ocx stop          # 停止代理并恢复原生 Codex
ocx restore       # 恢复原生 Codex 而不停止代理（别名：ocx eject）
ocx restore back  # 再次将 Codex 路由到仍在运行的代理
```

## 后续步骤

- [工作原理](/getting-started/how-it-works/) — 了解每个请求的处理过程。
- [提供商](/guides/providers/) — 所有认证方式。
- [配置](/reference/configuration/) — `config.json` 的完整参考。