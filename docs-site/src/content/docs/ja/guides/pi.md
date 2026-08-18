---
title: 圆周率
description: 使用从 Pi 路由的模型。ocx 导出会写入一个自定义提供程序块，该块连接到正在运行的代理的 Pi models.json。
---

Pi 从单个全局 JSON 文件（而非环境变量）读取提供程序，因此 opencodex 不会启动它。相反，`ocx export` 会序列化一个 `opencodex` 提供程序块（包含基础 URL、模型列表以及 Pi 将插值的环境引用），并将其合并到自己的配置中。

## 快速开始

启动代理并输出配置。

```bash
ocx start
ocx export --client pi
```

输出以 JSON 开头，并输出目标路径、合并警告、环境导出行以及具有权威上下文限制的模型数量。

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

模型 ID 是代理的规范选择器，因此路由模型显示为 `provider/model`（`anthropic/claude-opus-5`），而原生 OpenAI 标识保持无前缀（`gpt-5.6-sol`）。`name` 后缀（`(anthropic)`、`(native)`、`(routed)`）使得来自不同上游的两个同名模型能够在 Pi 的选择器中区分开来。

## 位置

Pi 的全局模型配置位于：

```text
~/.pi/agent/models.json
```

:::caution[合并，切勿替换]
`ocx export` 不会写入该文件。它会将 `providers.opencodex` 块合并到其中。如果替换该文件，您在其中配置的所有其他提供程序都将被丢弃。`--out` 指向临时路径，并且在没有 `--force` 的情况下拒绝覆盖现有文件。

```bash
ocx export --client pi --out ~/opencodex-pi-models.json
ocx export --client pi --json > ~/opencodex-pi-models.json   # 或重定向字节精确的 JSON
```
:::

导出的块是静态快照，而非实时视图。在添加提供程序或更改模型可见性后，请重新运行 `ocx export` 并将新块合并到旧块中。

## 准入密钥

这里有两个不同的密钥容易混淆，因此此文件仅显示第一个密钥。

| 密钥 | 它是什么 | 它所在位置 |
| --- | --- | --- |
| 代理准入密钥 | opencodex 自身的认证信息。在仪表板的 **API** 选项卡中生成。在 `apiKey` 中作为 `$OPENCODEX_API_KEY` 引用。值保留在环境中。 |
| 提供程序密钥 | Anthropic / OpenAI / OpenRouter 密钥 | opencodex 自身的配置，按[提供程序](/guides/providers/)分类 |

导出的配置仅包含引用，不包含机密。Pi 会插值裸的 `$NAME`，因此变量如下：

```bash
export OPENCODEX_API_KEY=<your key>
```

该名称仅适用于 Pi。opencode 使用不同的变量（`OPENCODEX_OPENCODE_API_KEY`、`{env:…}` 格式）。请参阅[opencode 指南](/guides/opencode/)。

**回环代理根本不需要密钥。** opencodex 默认绑定 `127.0.0.1` 并且不进行任何认证，因此 `$OPENCODEX_API_KEY` 引用是惰性的，可以不设置该变量。这仅在 `hostname` 配置为超出回环地址时才会成为问题，此时代理也会拒绝在没有令牌的情况下启动。请参阅[远程访问](/reference/configuration/#remote-access)。

## 模型元数据

仅当目录报告权威上下文窗口时，才会发出 `contextWindow` 和 `maxTokens`。否则，这两个字段都会为该模型省略，Pi 将应用自己的默认值。`ocx export` 会输出属于这种情况的模型数量。

`maxTokens` 是满足 `32000` 架构的预算，并且与上下文窗口绑定，因此小型上下文模型不会获得超出其上下文的输出。这并非对特定模型真实最大值的断言。

两个字段被有意省略。`cost` 需要全部四个价格字段，但 opencodex 没有路由模型的定价数据。输出零会声称所有模型都是免费的。`reasoning` 是 Pi 的布尔值，但目录列出了努力等级，将两者映射是推测性的。

## 架构状态

:::note[未针对实际安装进行验证]
上述形状遵循 Pi 公开的自定义提供程序文档。它**未**针对安装了 Pi 的机器上的实际 `~/.pi/agent/models.json` 进行验证。如果 Pi 拒绝导出的块，则不一致之处在于我们这边。请根据 Pi 报告的内容[提交问题](https://github.com/lidge-jun/opencodex/issues)。
:::

## 要求

需要正在运行的 opencodex 代理（`ocx start`）和已安装的 Pi。`ocx export` 通过代理的管理 API 读取实时目录，因此无法使用空模型列表输出配置。