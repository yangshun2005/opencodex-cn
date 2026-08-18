---
title: "组合：容错与负载均衡"
description: 将单个虚拟模型指向多个提供商，以实现容错或加权负载均衡。
---

**组合** 是一个虚拟模型，其背后是一个有序的真实目标列表
provider/model。客户端请求 `combo/<id>`，opencodex 选择一个目标，将请求重写为
特定的 `provider/model`，如果发生可重试的故障，则可以尝试下一个目标。

如果您需要以下任一功能，这将非常有用：

- **故障转移：** 优先使用一种模型，但保留备用选项以备不时之需。
- **负载均衡：** 在模型或提供商之间按加权批次分配成功的请求。

组合在常规的提供商路由之上工作。如果您不熟悉 `provider/model` 语法，
请先阅读 [模型路由](/guides/model-routing/)。

## 60 秒快速入门

此示例创建一个 `combo/main`，其中 Anthropic 排在第一位，OpenAI 排在第二位。这两个提供商都必须
已存在并已启用。

```bash
ocx combo set main --targets anthropic/claude-opus-4-8,openai/gpt-5.6-sol
```

默认策略是故障转移，因此常规请求将发送到
`anthropic/claude-opus-4-8`。如果此尝试以可重试的故障结束，opencodex 可以
切换到 `openai/gpt-5.6-sol`。

在您通常传递模型 ID 的任何地方使用此虚拟模型：

```json
{
  "model": "combo/main",
  "input": "解释为什么天空看起来是蓝色的。"
}
```

检查保存的定义：

```bash
ocx combo show main
```

:::tip
从故障转移和相等的权重开始。只有在您明确想要分配流量时才切换到轮询，
并且仅在均匀分布不合适的地方添加权重。
:::

## 组合名称的工作原理

`ocx combo set <id>` 中的组合 ID 必须以字母或数字开头。之后，它可以
包含字母、数字、`.`、`_` 或 `-`，总长度最多为 64 个字符。规范的模型 ID
始终采用 `combo/<id>` 的形式；例如，ID `main` 变为 `combo/main`。

只要配置了组合，`combo/` 命名空间就会被保留。名为 `combo` 的提供商
不能占用它，并且组合 ID 不能与已配置的提供商名称重复。

可选的别名（alias）为组合提供了另一个公开的模型名称。别名：

- 使用与 ID 相同的字符集；
- 可以没有斜杠，例如 `daily-fast`，或者包含一个 `/`，例如
  `team/daily-fast`；
- 不能是 `combo`，也不能以 `combo/` 开头；
- 不能与其他组合的别名重复；并且
- 通常不能是“裸”的 OpenAI 原生系列名称，即以 `gpt-`、`o1-`、
  `o3-`、`o4-` 或 `codex-` 开头；唯一的例外是显式的 Desktop 兼容模式
  `nativeAlias: true`。

即使设置了别名，规范形式 `combo/<id>` 仍然可以解析。规范查找
在别名匹配之前执行，因此别名不能截获另一个组合的规范 ID。

:::note
别名更改了客户端请求的公共名称；它不会更改已保存的组合 ID，也不会
更改其背后的具体 provider/model 选择器。
:::

## 选择策略

### 故障转移：按顺序排列的主选项和备用选项

`failover` 按配置顺序选择第一个合适的目标。当提供商存在、已启用、不在冷却期
且能够处理请求的特殊限制时，该目标被视为合适。权重和 `stickyLimit` 对此策略没有影响。

如果顺序是这样的：

1. `anthropic/claude-opus-4-8`
2. `openai/gpt-5.6-sol`
3. `google/gemini-3-pro`

那么每个请求都从 Anthropic 开始。Anthropic 的可重试故障会将此请求转移到 OpenAI；
OpenAI 的可重试故障可能会将其转移到 Google。终端错误会立即停止
处理，并且不会尝试剩余的目标。

### 轮询：平滑加权批次

`round-robin` 使用平滑加权轮询。目标的权重越大，它在一段时间内获得的份额
就越大，但该份额不会作为一个长块发送。`stickyLimit` 控制
在下一个加权选择之前，有多少个成功的请求停留在所选目标上。

创建一个 2:1 的组合，每批两个成功请求：

```bash
ocx combo set balanced \
  --targets anthropic/claude-opus-4-8:2,openai/gpt-5.6-sol:1 \
  --strategy round-robin \
  --sticky 2
```

如果将目标命名为 **A**（权重 2）和 **B**（权重 1），则前六个加权选择将是
`A, B, A, A, B, A`。由于 `stickyLimit` 为 2，每个选择保持两个成功的
请求：

| 成功请求 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 目标 | A | A | B | B | A | A | A | A | B | B | A | A |

从长远来看，份额仍将是 2:1。可重试的故障会结束当前的粘性批次，
将该目标置于冷却期，并为同一请求选择另一个合适的目标。

:::caution
权重是相对的，不是百分比。权重 `2,1` 和 `200,100` 指定了相同的比率。
优先选择能清晰表达意图的小数值。
:::

## 目标失败时会发生什么

组合中的失败分为 **跳转** 失败和 **终端** 失败。

| 结果 | 行为 |
| --- | --- |
| HTTP 401, 403, 404, 408, 429 或任何 5xx | 将目标置于冷却期并转到下一个合适的目标。 |
| 分类为身份验证、订阅、配额、速率限制、过载或上游服务器错误 | 将目标置于冷却期并切换，即使仅凭状态码不足。 |
| 客户端取消 (499)、`origin_rejected`、因网络策略拒绝、上下文溢出或无效请求 | 停止并返回错误；另一个目标不会使此类请求变得有效。 |
| 任何其他未分类的错误 | 停止并返回错误。 |

发生跳转的目标默认进入 60 秒的冷却期。如果上游响应
包含有效的 `Retry-After`，opencodex 将使用它。支持数字秒和
HTTP 日期格式的值；任何冷却时间限制为 10 分钟。

当前请求永远不会重试已经尝试过的目标。后续请求会跳过它，
直到冷却期结束。如果没有更多合适的目标，代理将返回 HTTP 503，并带有
`error.code = "combo_unavailable"`。

:::note
故障转移有意受到限制。它有助于解决特定目标的可用性、身份验证、
配额和过载问题；它不会隐藏调用方的错误或策略拒绝。
:::

## 默认 Effort

`defaultEffort` 仅在满足以下所有条件时才填充 `reasoning.effort`：

1. 组合设置了非零默认值；
2. 调用方未指定 effort；并且
3. 所选目标的目录声明支持该特定 effort。

如果请求中没有 `reasoning` 对象，opencodex 会创建它。如果 `reasoning` 存在但没有
`effort` 属性，则保留其余字段，并添加默认值。调用方指定的 effort
永远不会被覆盖。

如果目标的能力未知或不包含配置的 effort，opencodex 会省略默认值，
并保持目标的原生行为不变。支持 `low`、`medium`、
`high`、`xhigh`、`max` 和 `ultra`；省略该字段或设置为 `null` 以完全将 effort
选择留给调用方和目标。

## 加密的 v2 子代理任务

对于 Codex v2 子代理，有一个重要的限制
([issue #92](https://github.com/lidge-jun/opencodex/issues/92))。原生父代理只能将
任务作为为原生 ChatGPT 后端发布的密文发送给新的工作器。外部
提供商无法读取此负载。

对于此类请求，组合会将合适的目标过滤为规范的 ChatGPT 原生路由，包括
在可重试故障之后。如果组合中没有能够解密任务的目标，opencodex
会在分发之前停止并返回 HTTP 400：

```json
{
  "error": {
    "type": "invalid_request_error",
    "code": "unreadable_encrypted_agent_task"
  }
}
```

这可以防止任务被发送到无论如何都无法获得可读指令的提供商。
普通的未加密任务使用标准的组合策略。

有四种恢复选项：

1. 为子代理选择原生 ChatGPT 模型。
2. 将规范的 ChatGPT 原生目标添加到组合中。
3. 使用 v1 接口在不同的提供商之间进行委派。
4. 如果您管理调用方，请将任务作为明文重新提交到 v2
   `agent_message` 内容中。

有关 v1/base/v2 模式以及完整加密任务流程的详细信息，请参阅
[子代理接口](/guides/sub-agent-surface/)。

## 管理组合

### 仪表板

打开本地仪表板并选择 **Models → Combos**。工作区可以创建、编辑、
重命名和删除组合，目标选择器会排除已禁用的模型和嵌套组合。

### CLI

主要命令：

```bash
ocx combo list
ocx combo show <id>
ocx combo set <id> --targets provider/model[:weight],...
ocx combo remove <id> --yes
```

`set` 也接受 `--strategy`、`--sticky`、`--effort`、`--alias`、`--native-alias`、
`--display-name` 和 `--rename-from`。`--effort`、`--alias` 或 `--display-name` 的值为 `-`
会清除相应字段。对于 `--native-alias`，需要当前支持的裸原生
别名和非空的显示名称。`create` 和 `update` 是 `set` 的别名，`delete` 是 `remove` 的别名；
相同的子命令也可通过 `ocx route combo` 使用。

### Management API

无头客户端使用 `GET`、`PUT` 和 `DELETE` 在 `/api/combos` 上操作。`GET` 返回规范化组合定义的列表，
`PUT` 创建或替换单个组合（并且可以重命名），
`DELETE` 在查询参数中接受 ID。身份验证以及请求/响应契约的详细信息
在 [Management API 参考](/reference/management-api/) 中描述。

完整的保存配置请参阅 [配置](/reference/configuration/)。

## 配置参考

组合存储在顶层 `combos` 对象中，以组合 ID 为键：

```json
{
  "combos": {
    "balanced": {
      "targets": [
        { "provider": "anthropic", "model": "claude-opus-4-8", "weight": 2 },
        { "provider": "openai", "model": "gpt-5.6-sol", "weight": 1 }
      ],
      "strategy": "round-robin",
      "stickyLimit": 2,
      "defaultEffort": "high",
      "alias": "team/balanced"
    }
  }
}
```

| 字段 | 必填 | 默认值 | 规则 |
| --- | --- | --- | --- |
| `targets` | 是 | — | 非空的有序目标数组 `{ provider, model, weight? }`。禁止重复的 provider/model 对。 |
| `targets[].weight` | 否 | `1` | 1 到 10,000 之间的整数。用于轮询；在故障转移时忽略。 |
| `strategy` | 否 | `"failover"` | `"failover"` 或 `"round-robin"`。 |
| `stickyLimit` | 否 | `1` | 每次轮询选择所对应的成功请求数，范围为 1 到 100。 |
| `defaultEffort` | 否 | `null` | `low`、`medium`、`high`、`xhigh`、`max` 或 `ultra`；仅在调用方未指定 effort 且目标声明支持时应用。 |
| `alias` | 否 | 无 | 可选的修剪后的公共模型 ID；使用上面的别名规则。空值存储为无别名。 |
| `nativeAlias` | 否 | `false` | 显式允许当前支持的裸原生别名仅为非限定 ID 截获路由/目录优先级。裸 `gpt-5.6-*` 使用 Codex Pool/Direct 凭据；带账户限定符的路由保留其身份，而提供商限定的 `openai-apikey/gpt-5.6-*` 使用 API 密钥，绝不会回退到原生别名。 |
| `displayName` | 否 | 无 | 仅用于目录显示的标签；当 `nativeAlias: true` 时必填。 |

## 故障排除

### 为什么 `combo/<id>` 返回 404？

组合 ID 未知。响应是 HTTP 404，类型为 `invalid_request_error`。运行 `ocx combo list`，
检查拼写和大小写，并确保管理命令写入的是与接收模型请求相同的
正在运行的 opencodex 实例。

### 为什么我收到 `combo_unavailable`？

当前没有合适的目标：例如，提供商被禁用、处于冷却期、已为此请求尝试过
或由于加密的 v2 任务而被排除。检查目标提供商的状态和最近的
上游错误。对于冷却，请等待标准的 60 秒或上游 `Retry-After` 指示的
时间段（但不超过 10 分钟），然后重试请求。

### 为什么别名被拒绝？

首先检查别名的语法和保留名称。重复的别名或不正确的格式
会被拒绝为 HTTP 400。带有斜杠的别名，如果其第一个段与已配置的 Codex 账户的命名空间匹配，
则会被拒绝为 HTTP 409；请选择另一个别名命名空间。
CLI 和仪表板会显示服务器的确切验证消息。

### 为什么故障转移在第一次错误后停止？

该错误是终端错误，而非特定于某个目标。请修正无效输入，减少
过大的上下文，处理策略拒绝，或修正被拒绝的请求来源。
在这种情况下，组合不会执行跳转。