---
title: 关于模型的排序方式
description: opencodex 决定 Codex 模型选择器和 spawn_agent 模型覆盖顺序的方式。
---

Codex 模型选择器不会保留 opencodex 配置中声明的提供者顺序或模型数组顺序。
最终顺序由目录优先级决定，对于具有相同优先级的路由模型，将应用确定性的字母顺序排序。

## Codex 应用的规则

Codex 的 models-manager 会按 `priority` 升序对选择器中显示的目录项进行排序。
由于目录数组顺序会被丢弃，因此在生成的 JSON 数组中向前移动项目并不会使其在选择器中向前移动。此约束直接记录在 `src/codex/catalog/sync.ts` 中。

因此，opencodex 通过分配较低的优先级而非数组位置来控制功能位置。
此表中的固定值和以下示例说明了没有有效账户选择器的配置。当存在 `N` 个选择器时，
配置排名为 `i` 的精选裸原生模型将展开为优先级为 `i * N + j` 的选择器行，
其中 `j` 是从 0 开始的选择器位置。精选路由行使用 `i * N`，精确的
账户限定原生 ID 使用该选择器的 `i * N + j`。Codex 仍然只公开
选择器中显示的前 5 行。未选择的路由行将被移出这些选择器组。

没有选择器时的优先级如下：

| 目录项 | 优先级 | 依据 |
 --- | ---: | --- |
| `subagentModels[i]` | `i`（`0` 到 `4`） | `src/codex/catalog/sync.ts` 中的精选排名映射 |
| 其他路由模型 | `5` | `src/codex/catalog/sync.ts` 中的路由项生成 |
| 默认原生 GPT 标识 | `9` | `src/codex/catalog/sync.ts` 中的原生项生成 |
| 有精选列表时未选择的原生模型 | 最小 `featured.length + 100` | `src/codex/catalog/sync.ts` 中的原生目录合并 |

管理 API 通过 `src/server/management/agent-settings-routes.ts` 中的 `slice(0, 5)` 将 `subagentModels` 限制为最多 5 个。这与 Codex `spawn_agent` 接口仅通告前 5 个模型覆盖的行为一致。
第 5 个之后的模型仍可显示在主选择器中，并可通过精确 ID 调用。

## 相同优先级内的顺序

所有通用路由模型的优先级均为 `5`，因此需要平局排序。在创建目录项之前，
`gatherRoutedModels()` 会先按提供者名称，再按模型 ID 对路由模型列表进行字母排序
（`src/codex/catalog/provider-fetch.ts`）。

因此，以下配置的顺序不会影响最终排序。

- `providers` 对象中声明 key 的顺序
- 每个提供者的 `models` 数组中写入 ID 的顺序

之后，`orderForSubagents()` 使用稳定排序，将精选模型按 `subagentModels` 中写入的顺序
向前移动。非精选模型则保持先前确定的提供者/ID 字母相对顺序
（`src/codex/catalog/sync.ts`）。项目生成时的精选排名也会转换为优先级 `0` 到 `4`，
因此即使在 Codex 的优先级排序下，此前置顺序也能得到保留。

## 公开性与顺序是两回事

`selectedModels` 和 `disabledModels` 仅决定公开哪些路由模型，并不控制排序。
`filterCatalogVisibleModels()` 将两个选择列表转换为 `Set` 查找，并过滤收集到的列表，
而不将数组用作排名（`src/codex/catalog/provider-fetch.ts`）。

因此，更改 `selectedModels` 或 `disabledModels` 的数组顺序不会改变选择器位置。
唯一可能改变的是模型是否被包含。

## 最终选择器模式

在没有有效账户选择器且精选列表非空的情况下，最终顺序如下：

1. 按照配置的 `subagentModels` 顺序，获得优先级 `0` 到 `4` 的模型
2. 所有剩余的路由模型，按提供者顺序和模型 ID 顺序字母排序，优先级 `5`
3. 在目录合并过程中被下推到精选块下方的未选择原生模型

如果没有 `subagentModels`，路由模型保持优先级 `5`，原生 GPT 项使用常规优先级
（opencodex 创建的项通常为 `9`）。路由组内部仍然按提供者/ID 字母顺序排列。

## 示例

假设 `subagentModels` 按以下顺序包含 5 个 ID。

```toml
subagentModels = [
  "gpt-5.5",
  "opencode-go/glm-5.2",
  "anthropic/claude-opus-4-6",
  "gpt-5.6-sol",
  "gpt-5.6-terra",
]
```

选择器的前置顺序如下：

| 选择器位置 | 模型 | 优先级 | 显示在此位置的原因 |
 ---: | --- | ---: | --- |
| 1 | `gpt-5.5` | `0` | 第一个 `subagentModels` 选择 |
| 2 | `opencode-go/glm-5.2` | `1` | 即使提供者在 `anthropic` 之后，因为是第二个选择，所以显示在此位置 |
| 3 | `anthropic/claude-opus-4-6` | `2` | 第三个选择 |
| 4 | `gpt-5.6-sol` | `3` | 第四个选择 |
| 5 | `gpt-5.6-terra` | `4` | 第五个选择 |
| 6 | `anthropic/claude-fable-5` | `5` | 剩余路由模型中按提供者/ID 字母顺序的第一个 |
| 7 及之后 | 剩余路由模型 | `5` | 按提供者字母顺序，同一提供者内按模型 ID 字母顺序 |
| 路由模型之后 | 剩余原生模型 | `featured.length + 100` 及以上 | 未选择的原生模型移动到精选块下方 |

前 5 项是通告给 `spawn_agent` 的覆盖项，其余项则遵循常规选择器顺序。

如果存在账户选择器，5 项限制将在裸原生选择展开为选择器限定组之后应用。

## 更改顺序的方法

更改前置模型顺序的受支持方式是重新排列 `subagentModels`。
仪表板的 **Sub-agents** 页面允许对裸原生 ID 和路由 ID 进行重新排序。
配置和 `ocx agent subagents set` 也接受精确的账户限定
`<selector>/<native-openai-model>` ID，但仪表板不显示这些 ID，
并且在保存列表时也不会保留它们。配置的 ID 最多为 5 个。如果存在账户选择器，
一个裸原生模型会展开为多个选择器限定行，因此配置的选择与公开的行不一定是一一对应的。

目前 `OcxConfig` 中没有通用的 `modelOrder`、`providerOrder` 或优先级映射配置。受支持的排序
字段是 `subagentModels`。`disabledModels` 和各提供者的 `selectedModels` 是公开
字段。因此，要更改其余选择器顺序，需要更改代码行为而非配置。