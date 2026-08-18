---
title: Pi
description: 使用 Pi 中的任何可路由模型 — ocx export 会为 Pi 的 models.json 创建一个自定义提供商块，指向正在运行的代理。
---

Pi 从单个全局 JSON 文件读取提供商，而不是从环境变量中读取，因此
opencodex 不会自行启动它。相反，`ocx export` 会序列化 `opencodex` 提供商块
——包括基础 URL、模型列表以及 Pi 会插值的环境变量引用——然后您将其合并
到您的配置中。

## 快速开始

首先启动代理，然后导出配置：

```bash
ocx start
ocx export --client pi
```

首先输出 JSON，然后是目标路径、关于合并的警告、环境变量的 `export` 行，
以及具有权威上下文限制的模型数量。

```json
{
  "providers": {
    "opencodex": {
      "baseUrl": "http://127.0.0.1:10100/v1",
      "api": "openai-completions",
      "apiKey": "$OPENCODEX_API_KEY",
      "models": [
        {
          "id": "anthropic/claude-opus-5",
          "name": "Claude Opus 5 (anthropic)",
          "input": ["text"],
          "contextWindow": 200000,
          "maxTokens": 32000
        }
      ]
    }
  }
}
```

模型 ID 是代理的规范选择器，因此可路由模型显示为
`provider/model`（`anthropic/claude-opus-5`），而原生 OpenAI slug 则没有前缀
（`gpt-5.6-sol`）。`name` 中的后缀 — `(anthropic)`、`(native)`、`(routed)` — 正是用于
在 Pi 的选择器中区分来自不同上游的同名模型。

## 输出位置

Pi 的全局模型配置位于：

```text
~/.pi/agent/models.json
```

:::caution[合并而非替换]
`ocx export` 从不写入此文件。请将 `providers.opencodex` 块合并到其中 — 如果
完全替换文件，您将销毁其中已配置的所有其他提供商。`--out`
用于临时路径，并且在没有 `--force` 的情况下不允许覆盖现有文件：

```bash
ocx export --client pi --out ~/opencodex-pi-models.json
ocx export --client pi --json > ~/opencodex-pi-models.json   # 或重定向字节精确的 JSON
```
:::

导出的块是静态快照，而不是实时视图。在添加提供商或更改模型可见性后，
请重新执行 `ocx export`，并将新块合并到旧块之上。

## 准入密钥

这里很容易混淆两个不同的密钥，而此文件中只出现第一个：

| 密钥 | 是什么 | 存储位置 |
| --- | --- | --- |
| 代理准入密钥 | 您自己的 opencodex 账户，在仪表板的 **API** 选项卡中生成 | 在 `apiKey` 中作为 `$OPENCODEX_API_KEY` 引用；实际值保留在环境中 |
| 提供商密钥 | 您的 Anthropic / OpenAI / OpenRouter 密钥 | 存储在 opencodex 自身的配置中，请参阅 [提供商](/guides/providers/) |

导出的配置仅携带引用，而非机密。Pi 会插值裸的 `$NAME`，
因此变量应如下所示：

```bash
export OPENCODEX_API_KEY=<your key>
```

此变量名仅适用于 Pi。opencode 使用不同的变量
（`OPENCODEX_OPENCODE_API_KEY`，格式为 `{env:…}`）— 请参阅 [opencode 指南](/guides/opencode/)。

**回环地址上的代理根本不需要密钥。** 默认情况下，opencodex 绑定到
`127.0.0.1` 并且不进行任何身份验证，因此 `$OPENCODEX_API_KEY` 引用是惰性的，
可以不设置该变量。仅当 `hostname` 超出回环地址时才需要它 — 而
正是在这种情况下，代理才会拒绝在没有令牌的情况下启动；请参阅
[远程访问](/reference/configuration/#remote-access)。

## 模型元数据

`contextWindow` 和 `maxTokens` 仅在目录报告权威上下文窗口时输出。如果没有，
则省略该模型的这两个字段，Pi 将使用其自身的默认值；`ocx export` 会打印
有多少行属于此类别。

`maxTokens` 是符合模式的 `32000` 预算，受上下文窗口上限约束，
以确保上下文较小的模型的输出永远不会超过其上下文本身。这并非
对任何模型实际最大值的断言。

两个字段被有意省略。`cost` 需要所有四个价格字段，而 opencodex 没有
可路由模型的定价数据 — 输出零将意味着声称每个模型
都是免费的。Pi 中的 `reasoning` 是布尔字段，而目录携带完整的 effort 阶梯，
将其中一个映射到另一个只能靠猜测。

## Schema 状态

:::note[未经真实安装验证]
上述形式符合 Pi 关于自定义提供商的已发布文档。它**尚未**
在安装了 Pi 的机器上针对真实的 `~/.pi/agent/models.json` 进行**验证**。如果 Pi 拒绝
导出的块，则问题出在我们这边 — 请
[创建 Issue](https://github.com/lidge-jun/opencodex/issues) 并附上 Pi 报告的内容。
:::

## 要求

需要正在运行的 opencodex 代理（`ocx start`）和已安装的 Pi。`ocx export` 通过代理的
管理 API 读取实时目录，因此配置绝不会在模型列表为空的情况下生成。