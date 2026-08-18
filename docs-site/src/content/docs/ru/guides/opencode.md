---
title: opencode
description: 使用 opencode 中的任何可路由模型 — opencodex 会注入一个运行时提供者块，并且不会更改您的 opencode 配置。
---

opencode 从合并的 JSON 配置层中读取提供者，而不是从环境变量中读取，
因此这里没有像 `ANTHROPIC_BASE_URL` 这样的插槽可以直接替换。`ocx opencode`
弥补了这一空白：它确保代理已启动，从可见目录构建提供者块，
并通过 OpenCode 的内联运行时层（`OPENCODE_CONFIG_CONTENT`）将其注入。

## 快速开始

```bash
ocx opencode
```

该命令确保代理已启动，并启动 opencode，仅为此进程注入
生成的 `provider.opencodex` 块。额外的参数会向后传递：
`ocx opencode run "hello"`。

可路由的模型会出现在 `opencodex` 提供者下的选择器中：

```text
opencodex/kiro/glm-5
opencodex/gpt-5.6-sol      # 原生 slugs 保持无前缀
```

## 您自己的配置永远不会被更改

启动器不会复制或重写 `~/.config/opencode/opencode.json`、
项目中的 `opencode.json` / `opencode.jsonc` 以及磁盘上的任何其他配置层。它
可能会读取全局或项目配置以检测 `provider.opencodex` 的覆盖，
但您现有的提供者、代理、按键绑定、MCP 记录和
相对路径 `{file:…}` 仍然会从原始文件中解析。

仅针对此次运行，opencodex 通过 OpenCode 的内联运行时层添加生成的 `provider.opencodex` 块。
该层在全局/自定义/项目配置之后合并，并且
仅覆盖子进程中冲突的键。

| 层 | 使用 `ocx opencode` 时的行为 |
| --- | --- |
| 全局 / 自定义 / 项目配置 | 完全保持您写入磁盘时的原样 |
| 内联运行时（`OPENCODE_CONFIG_CONTENT`） | 仅包含生成的 `provider.opencodex` 块 |
| 相对 `{file:…}` 路径 | 仍然相对于定义它们的配置文件进行解析 |

如果全局或项目配置也定义了 `provider.opencodex`，启动器会打印
一条信息性提示：来自 `ocx opencode` 的运行时层仅针对此次运行覆盖它。

## 如何将块迁移到您的配置中

`ocx opencode` 仅为单次运行注入提供者块，因此普通的 `opencode` 仍然
不知道代理的存在。如果您希望可路由模型也可用于
普通的 `opencode` — 或者用于从不通过此启动器运行的编辑器扩展 —
`ocx export` 将打印相同的提供者块，以便您自行将其合并到您的
配置中：

```bash
ocx export --client opencode
```

代理必须正在运行。该命令会打印配置、目标规范路径
（`~/.config/opencode/opencode.json`，或者如果设置了 `XDG_CONFIG_HOME`，则为该目录）、
关于合并的警告以及环境变量的 `export` 行。它绝不会修改该
文件 — 上述所有内容仍然适用，将块合并到您的配置中完全是
您自己的操作。

:::caution[合并，而非替换]
将 `provider.opencodex` 块与您现有的配置合并。如果您用它替换整个文件，
您将破坏其他提供者、代理、按键绑定和 MCP 记录。正因如此，
`ocx export --out` 拒绝覆盖现有文件，因此请将 `--out` 指向
临时路径，然后仅迁移所需的块：

```bash
ocx export --client opencode --out ~/opencodex-opencode.json
```
:::

与启动器的运行时块不同，合并后的块是静态快照：它不会跟随您的
目录变化。在添加提供者或更改模型可见性后，请重新执行
`ocx export`。

合并后，在启动 opencode 之前导出 admission key — 除非代理在
loopback 上运行，此时不需要 key：

```bash
export OPENCODEX_OPENCODE_API_KEY=<your key>
```

## Admission key 不会写入磁盘

当代理需要 API 密钥时，内联运行时配置包含一个 opencode 的 `{env:…}` 引用，而不是
密钥本身。在 loopback 上，此引用用作 `apiKey`；在非 loopback 绑定上，它仅通过
`x-opencodex-api-key` 传递，以使代理的 admission 与任何上游的
`Authorization` 头分离。

Loopback 示例：

```json
"options": {
  "baseURL": "http://127.0.0.1:10100/v1",
  "apiKey": "{env:OPENCODEX_OPENCODE_API_KEY}"
}
```

非 Loopback 示例：

```json
"options": {
  "baseURL": "http://192.168.1.10:10100/v1",
  "headers": {
    "x-opencodex-api-key": "{env:OPENCODEX_OPENCODE_API_KEY}"
  }
}
```

实际值仅通过子进程的环境传递。
`OPENCODEX_API_AUTH_TOKEN` 具有最高优先级，其次是加固的服务令牌文件，然后是
配置的 API 密钥 — 非 loopback 绑定需要后者。

Loopback 绑定（`127.0.0.1`，默认）不需要认证，因此 `{env:…}` 引用
保持惰性，并且可以不设置该变量。仅当 `hostname` 超出
loopback 范围时才重要；请参阅 [远程访问](/reference/configuration/#remote-access)。此 admission key
与 opencodex 本身相关，与在 [提供者](/guides/providers/) 中配置的上游提供者密钥无关。

## 回滚

无需回滚 — `~/.opencodex` 下不会创建任何生成的配置文件。
运行普通的 `opencode`，它将完全按照之前的方式读取您自己的配置。

## 模型限制

`limit.context` 仅在目录报告权威上下文窗口时写入；
如果没有，则整个 `limit` 块被省略，opencode 使用其自身的默认值。

opencode 的 schema 会拒绝包含 `context` 但没有 `output` 的 `limit` 块，而目录中没有
权威的 per-model output 字段，因此会同时写入一个 `output`，预算为 `32000`，
并以 context window 值为上限，以确保上下文较小的模型永远不会出现
`output > context` 的情况。此数字仅用于满足 schema — 它并不
断言任何模型的实际最大值。

`opencodex` 提供者块在每次运行时都会重新构建，因此您在其中所做的任何
修改都不会保留。对于自定义条目，请使用单独的 provider key。

## 要求

opencode 必须已安装并可在 `PATH` 中访问：

```bash
npm install -g opencode-ai
```