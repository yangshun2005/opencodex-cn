---
title: "组合：故障转移与负载均衡"
description: 为故障转移或加权负载分配，将单个虚拟模型路由到多个提供商。
---

**组合** 是一个虚拟模型，位于实际提供商/模型目标有序列表的顶端。客户端请求 `combo/<id>`。opencodex 选择一个目标，并将请求重写为其具体的 `provider/model`。如果第一个目标发生可重试的故障，则可以尝试另一个目标。

这在以下情况下非常有用：

- **故障转移：** 推荐一个模型，但准备好备用方案。
- **负载均衡：** 将成功的请求按加权批次分配到多个模型或提供商。

组合位于常规提供商路由之前。如果您是第一次使用 `provider/model` 选择器，请先阅读 [模型路由](/guides/model-routing/)。

## 60 秒快速入门

此示例首先使用 Anthropic，其次使用 OpenAI 创建 `combo/main`。两个提供商必须已经存在并已启用。

```bash
ocx combo set main --targets anthropic/claude-opus-4-8,openai/gpt-5.6-sol
```

默认策略是故障转移，因此常规请求将发送到 `anthropic/claude-opus-4-8`。如果该尝试发生可重试的失败，opencodex 可以跳转到 `openai/gpt-5.6-sol`。

在任何指定常规模型 ID 的地方使用虚拟模型。

```json
{
  "model": "combo/main",
  "input": "Explain why the sky looks blue."
}
```

查看已保存的定义。

```bash
ocx combo show main
```

:::tip
从故障转移和均等权重开始。仅在有意分散流量时才切换到轮询，并且仅在均等分配不合适时才添加权重。
:::

## 组合名称的工作原理

`ocx combo set <id>` 中的组合 ID 必须以字母或数字开头。它可以包含字母、数字、`.`、`_` 或 `-`，总计最多 64 个字符。其规范模型 ID 始终为 `combo/<id>`。例如，ID `main` 对应 `combo/main`。

`combo/` 命名空间在组合配置期间被保留。名为 `combo` 的提供商不能占用它，并且组合 ID 不能复制已配置的提供商名称。

可选的别名可为组合提供另一个公共模型名称。别名：

- 使用与 ID 相同的字符。
- 可以是裸名称，如 `daily-fast`，也可以包含一个 `/`，如 `team/daily-fast`。
- 不能是 `combo` 或以 `combo/` 开头。
- 不能复制另一个组合别名。并且
- 通常，不能使用以 `gpt-`、`o1-`、`o3-`、`o4-` 或 `codex-` 开头的裸原生 OpenAI 系列名称。只有显式的 `nativeAlias: true` 桌面兼容模式是例外。

即使设置了别名，规范的 `combo/<id>` 形式也能解析。规范查找在别名匹配之前执行，因此别名不能接管另一个组合的规范 ID。

:::note
别名会更改客户请求的公共名称。它不会更改组合的已保存 ID 或其背后的具体提供商/模型选择器。
:::

## 选择策略

### 故障转移：有序的主备

`failover` 按配置顺序选择第一个合格目标。当提供商存在、已启用、不在冷却期内且能处理特殊请求约束时，该目标即为合格。权重和 `stickyLimit` 不影响此策略。

考虑以下顺序：

1. `anthropic/claude-opus-4-8`
2. `openai/gpt-5.6-sol`
3. `google/gemini-3-pro`

每个请求都从 Anthropic 开始。如果发生可重试的 Anthropic 错误，该请求将移至 OpenAI。如果 OpenAI 发生可重试的失败，则可能移至 Google。终端错误会立即停止，而不是尝试剩余目标。

### 轮询：平滑加权批次

`round-robin` 使用平滑加权轮询。目标权重越大，随着时间的推移，其获得的份额就越大，而不会将所有份额作为一个长块发送。`stickyLimit` 控制在下一个加权选择之前，所选目标上保留的成功请求数。

创建一个包含 2 个成功请求批次的 2:1 组合。

```bash
ocx combo set balanced \
  --targets anthropic/claude-opus-4-8:2,openai/gpt-5.6-sol:1 \
  --strategy round-robin \
  --sticky 2
```

将目标称为 **A**（权重 2）和 **B**（权重 1），前 6 个加权选择将是 `A, B, A, A, B, A`。由于 `stickyLimit` 为 2，每个选择在 2 个请求成功后保持有效。

| 成功请求 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 目标 | A | A | B | B | A | A | A | A | B | B | A | A |

长期份额仍为 2:1。如果发生可重试的故障，当前粘性批次将结束，该目标进入冷却期，并为同一请求选择另一个合格目标。

:::caution
权重是相对的，不是百分比。权重 `2,1` 和 `200,100` 表示相同的比率。建议使用能传达意图的小数值。
:::

## 目标失败时会发生什么

组合故障分为**跳转**故障和**终端**故障。

| 结果 | 操作 |
| --- | --- |
| HTTP 401、403、404、408、429 或任何 5xx | 冷却目标，移至下一个合格目标。 |
| 敏感认证、订阅、配额、速率限制、过载或上游服务器错误 | 即使状态码本身不足以判断，也冷却目标并跳转。 |
| 客户端取消 (499)、`origin_rejected`、策略拒绝、上下文溢出或无效请求 | 停止并返回错误。请求在其他目标上也不会有效。 |
| 其他未分类错误 | 停止并返回错误。 |

被跳转的目标默认进入 60 秒冷却期。如果上游响应包含有效的 `Retry-After` 值，opencodex 将改用该值。接受秒数值和 HTTP 日期值，每次冷却上限为 10 分钟。

当前请求不会重试相同的尝试目标。后续请求将跳过该目标，直到冷却期结束。如果没有剩余合格目标，代理将返回包含 `error.code = "combo_unavailable"` 的 HTTP 503。

:::note
故障转移是故意受限的。它适用于目标特定的可用性、认证、配额和过载故障。它不会掩盖调用方错误或策略拒绝。
:::

## 默认推理负载

`defaultEffort` 仅在满足以下所有条件时才提供 `reasoning.effort`：

1. 组合具有非 null 的默认值。
2. 调用方未设置努力级别。并且
3. 所选目标的目录宣传了该确切努力级别。

如果请求中没有 `reasoning` 对象，opencodex 将创建一个。如果 `reasoning` 存在但没有 `effort` 属性，则保留其他字段并添加默认值。调用方提供的努力级别永远不会被覆盖。

如果目标能力未知或不包含所设置的努力级别，opencodex 将省略默认值，并保持目标自身行为不变。支持的值有 `low`、`medium`、`high`、`xhigh`、`max` 和 `ultra`。省略此字段或将其设置为 `null`，以完全交由调用方和目标决定。

## 加密的 v2 子代理任务

Codex v2 子代理有一个重要限制 ([Issue #92](https://github.com/lidge-jun/opencodex/issues/92))。原生父级只能将新生成的工作器任务作为为原生 ChatGPT 后端创建的密文发送。外部提供商无法读取该负载。

对于此类请求，组合会将合格目标过滤为规范的原生 ChatGPT 路由，即使在可重试失败后也是如此。如果组合没有可解密的目标，opencodex 将在调度前停止并返回 HTTP 400。

```json
{
  "error": {
    "type": "invalid_request_error",
    "code": "unreadable_encrypted_agent_task"
  }
}
```

这确保了任务不会被发送到无法接收可读指令的提供商。可读的明文任务使用常规组合策略。

有四种恢复选项：

1. 为子代理选择原生 ChatGPT 模型。
2. 将规范的原生 ChatGPT 目标添加到组合中。
3. 使用 v1 接口进行跨提供商委派。
4. 如果您控制调用方，请将任务作为明文 v2 `agent_message` 内容重新发送。

有关 v1/base/v2 模式和完整加密任务工作流，请参阅 [子代理接口](/guides/sub-agent-surface/)。

## 管理组合

### 仪表板

打开本地仪表板，选择 **Models → 组合**。工作区可以创建、编辑、重命名和删除组合，其目标选择器会排除无效模型和嵌套组合。

### CLI

主要命令如下：

```bash
ocx combo list
ocx combo show <id>
ocx combo set <id> --targets provider/model[:weight],...
ocx combo remove <id> --yes
```

`set` 还接受 `--strategy`、`--sticky`、`--effort`、`--alias`、`--native-alias`、`--display-name` 和 `--rename-from`。`--native-alias` 需要当前支持的裸原生别名和非空显示名称。为 `--effort`、`--alias`、`--display-name` 指定 `-` 可清除该值。`create` 和 `update` 是 `set` 的别名，`delete` 是 `remove` 的别名。所有组合子命令也可通过 `ocx route combo ...` 使用。

### 管理 API

无头客户端使用 `/api/combos` 上的 `GET`、`PUT` 和 `DELETE`。`GET` 列出规范化的组合定义，`PUT` 创建或替换一个组合（可重命名），`DELETE` 接受 id 查询参数。认证和请求/响应详情请参阅 [管理 API 参考](/reference/management-api/)。

有关完整持久化配置，请参阅 [配置](/reference/configuration/)。

## 配置参考

组合存储在顶层 `combos` 对象中，以组合 ID 为键。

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

| 字段 | 必需 | 默认值 | 规则 |
| --- | --- | --- | --- |
| `targets` | 是 | — | 已配置的 `{ provider, model, weight? }` 目标的非空有序数组。拒绝重复的提供商和模型对。 |
| `targets[].weight` | 否 | `1` | 1 到 10,000 的整数。用于轮询。故障转移忽略。 |
| `strategy` | 否 | `"failover"` | `"failover"` 或 `"round-robin"`。 |
| `stickyLimit` | 否 | `1` | 每次轮询选择的成功请求数，1 到 100 的整数。 |
| `defaultEffort` | 否 | `null` | `low`、`medium`、`high`、`xhigh`、`max` 或 `ultra`；仅在调用方省略努力级别且目标宣传支持时应用。 |
| `alias` | 否 | 无 | 可选的修剪后的公共模型 ID。使用上述别名规则。空值表示无别名保存。 |
| `nativeAlias` | 否 | `false` | 显式给予当前支持的裸原生别名路由/目录优先级。 |
| `displayName` | 否 | 无 | 目录显示专用标签。当 `nativeAlias` 为 true 时必需。 |

## 故障排除

### 为什么 `combo/<id>` 返回 404？

组合 ID 未知。响应是类型为 `invalid_request_error` 的 HTTP 404。运行 `ocx combo list`，检查拼写和大小写，并确保管理命令写入的是接收模型请求的同一正在运行的 opencodex 实例。

### 为什么会出现 `combo_unavailable`？

当前所有目标都不合格。例如，提供商被禁用、处于冷却期、已为此请求尝试过、或因加密的 v2 任务而被排除。检查目标提供商的状态和最近的上游错误。如果是冷却期，请等待默认的 60 秒或上游的 `Retry-After` 期限（不超过 10 分钟），然后重试。

### 为什么我的别名被拒绝？

首先，检查别名的语法和保留名称。重复的别名或无效格式将作为 HTTP 400 被拒绝。第一个段是已配置的 Codex 账户命名空间的带斜杠别名将作为 HTTP 409 被拒绝。请选择另一个别名命名空间。CLI 和仪表板会显示服务器的确切验证消息。

### 为什么在第一个错误后故障转移停止？

该错误不是目标特定的，而是最终的。修正无效输入，减小过大的上下文，处理策略拒绝，并修正被拒绝请求的来源。组合在这种情况下不起作用。