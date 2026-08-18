---
title: 开放代码
description: 使用从开放代码路由的模型。opencodex 会插入一个运行时提供程序块，并保留您自己的开放代码配置不变。
---

opencode 从合并的 JSON 配置层（而非环境变量）读取提供程序，因此没有可插入的 `ANTHROPIC_BASE_URL` 风格的插槽。`ocx opencode` 弥合了这一差距。它确保代理正在运行，从显示的目录构建提供程序块，并通过 OpenCode 的内联运行时层（`OPENCODE_CONFIG_CONTENT`）将其注入。

## 快速开始

```bash
ocx opencode
```

这将确保代理运行，并使用仅注入到该进程中的生成的 `provider.opencodex` 块启动 opencode。额外的参数会传递给 `ocx opencode run "hello"`。

路由后的模型将显示在选取器的 `opencodex` 提供程序下。

```text
opencodex/kiro/glm-5
opencodex/gpt-5.6-sol      # 原生标识符保持无前缀
```

## 您自己的配置绝不会被修改

启动器不会复制或重写 `~/.config/opencode/opencode.json`、项目 `opencode.json` / `opencode.jsonc` 或任何其他磁盘上的配置层。现有的提供程序、代理、按键绑定、MCP 条目以及相对的 `{file:…}` 引用将继续从原始文件解析，但可能会读取全局或项目配置以检测 `provider.opencodex` 覆盖。

仅对于此启动，opencodex 会通过 OpenCode 的内联运行时层添加生成的 `provider.opencodex` 块。该层在全局/自定义/项目配置之后合并，仅覆盖子进程中冲突的键。

| 层 | `ocx opencode` 中的行为 |
| --- | --- |
| 全局 / 自定义 / 项目配置 | 按您编写的方式保留在磁盘上 |
| 内联运行时 (`OPENCODE_CONFIG_CONTENT`) | 仅接收生成的 `provider.opencodex` 块。 |
| 相对 `{file:…}` 路径 | 继续相对于首次定义的配置文件进行解析。 |

如果全局或项目配置中也定义了 `provider.opencodex`，启动器会输出一条信息性说明。`ocx opencode` 的运行时层将针对该次启动覆盖它。

## 将块放入您自己的配置中

`ocx opencode` 仅为单次启动注入提供程序块。这意味着普通的 `opencode` 尚不了解代理。如果您希望从普通的 `opencode` 或从不通过启动器的编辑器扩展中使用路由后的模型，`ocx export` 会输出相同的提供程序块，供您合并到自己的配置中。

```bash
ocx export --client opencode
```

代理必须正在运行。此命令会输出配置、规范目标路径（`~/.config/opencode/opencode.json`，或如果设置了 `XDG_CONFIG_HOME` 则在其下）、合并警告以及环境变量导出行。它绝不会触碰该文件。上述部分保持不变，将块移动到您的配置中是一个明确的操作。

:::caution[合并，切勿替换]
将 `provider.opencodex` 块合并到现有配置中。用导出的文件替换整个文件会破坏其他提供程序、代理、按键绑定和 MCP 条目。`ocx export --out` 正是出于这个原因拒绝覆盖现有文件，因此请将 `--out` 指定为临时路径，并按如下方式复制该块：

```bash
ocx export --client opencode --out ~/opencodex-opencode.json
```
:::

与启动器的运行时块不同，合并后的块是静态快照，不跟随目录。在添加提供程序或更改模型可见性后，请重新运行 `ocx export`。

合并后，在启动 opencode 之前导出准入密钥。除非代理位于环回地址上，否则无需任何操作。

```bash
export OPENCODEX_OPENCODE_API_KEY=<您的密钥>
```

## 准入密钥不会写入磁盘

如果代理需要 API 密钥，内联运行时配置将包含 opencode 的 `{env:…}` 引用，而不是密钥本身。对于环回绑定，该引用用作 `apiKey`。非环回绑定仅通过 `x-opencodex-api-key` 发送，因此代理准入与上游的 `Authorization` 标头保持分离。

环回示例：

```json
"options": {
  "baseURL": "http://127.0.0.1:10100/v1",
  "apiKey": "{env:OPENCODEX_OPENCODE_API_KEY}"
}
```

非环回示例：

```json
"options": {
  "baseURL": "http://192.168.1.10:10100/v1",
  "headers": {
    "x-opencodex-api-key": "{env:OPENCODEX_OPENCODE_API_KEY}"
  }
}
```

实际值仅通过子进程环境传递。`OPENCODEX_API_AUTH_TOKEN` 优先，其次是增强的服务令牌文件，然后是配置的 API 密钥。这是非环回绑定所必需的。

环回绑定（`127.0.0.1`，默认）不进行任何认证，因此 `{env:…}` 引用是惰性的，您可以不设置该变量。仅当 `hostname` 设置为超出环回地址时，它才会成为问题。请参阅 [远程访问](/reference/configuration/#remote-access)。此准入密钥是 opencodex 独有的，与在 [提供程序](/guides/providers/) 中配置的上游提供程序密钥无关。

## 撤销

无需撤销。生成的配置文件不会写入 `~/.opencodex` 下。运行普通的 `opencode` 将像以前一样读取您自己的配置。

## 模型限制

`limit.context` 仅在目录报告权威上下文窗口时写入。否则，整个 `limit` 块将被省略，opencode 将保留其自身的默认值。

opencode 的 schema 会拒绝包含 `context` 但没有 `output` 的 `limit` 块，并且由于目录没有每个模型的权威输出字段，因此会同时输出一个 `32000` 的 `output` 预算，并将其固定到上下文窗口，这样上下文较小的模型就不会获得 `output > context`。此数字的存在是为了满足 schema 要求。它并不声称是特定模型的真实最大值。

`opencodex` 提供程序块在每次启动时都会重新生成，因此在其中进行的任何每模型调整都不会持久。相反，请在您自己的提供程序键下保留自定义条目。

## 要求

opencode 必须安装在 `PATH` 中。

```bash
npm install -g opencode-ai
```