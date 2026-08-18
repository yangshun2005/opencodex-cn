---
title: 模型排序
description: opencodex 如何确定 Codex 选择器及 spawn_agent 模型覆盖中的模型顺序。
---

Codex 模型选择器不会保留 opencodex 配置中提供者声明或模型数组的顺序。最终顺序由目录优先级决定，具有相同优先级的可路由模型则按字母顺序确定性排序。

## Codex 应用的规则

Codex 模型管理器根据 `priority` 对选择器中可见的目录条目进行升序排序。目录数组的顺序在此过程中被丢弃，因此将条目移动到生成的 JSON 数组开头附近并不会使其在选择器中更靠前。此限制直接固化在实现中，位于 `src/codex/catalog/sync.ts`。

因此，opencodex 通过分配较低的优先级来管理精选模型的位置，而不是依赖其在数组中的位置。下表中的固定值和以下示例适用于没有匹配账户选择器的配置。当存在 `N` 个选择器时，每个配置了排名 `i` 的所选裸原生模型将展开为优先级为 `i * N + j` 的行，其中 `j` 是选择器的从零开始的位置。选中的路由行获得 `i * N`，而精确的账户限定原生 ID 为其选择器获得 `i * N + j`。Codex 仍然只声明选择器可见的前五行。未选中的路由行被移出这些选择器组。

无选择器时的优先级：

| 目录条目 | 优先级 | 来源 |
| --- | ---: | --- |
| `subagentModels[i]` | `i`（从 `0` 到 `4`） | `src/codex/catalog/sync.ts` 中的精选排名映射 |
| 其余可路由模型 | `5` | 在 `src/codex/catalog/sync.ts` 中创建可路由条目 |
| 默认原生 GPT 标识 | `9` | 在 `src/codex/catalog/sync.ts` 中创建原生条目 |
| 精选列表非空时未选中的原生模型 | 至少 `featured.length + 100` | 在 `src/codex/catalog/sync.ts` 中合并原生目录 |

管理 API 通过 `src/server/management/agent-settings-routes.ts` 中的 `slice(0, 5)` 将 `subagentModels` 限制为五个条目。这对应于 Codex `spawn_agent` 的表面，它只声明前五个模型覆盖。此五元组之外的模型仍可在主选择器中保持可见，并可通过精确 ID 调用。

## 相同优先级如何排序

所有常规可路由模型的优先级均为 `5`，因此它们需要额外的排序标准。在构建目录条目之前，`gatherRoutedModels()` 会先按提供者名称，然后按模型 ID 对可路由模型列表进行排序——两者均按字母顺序（`src/codex/catalog/provider-fetch.ts`）。

这意味着以下任何配置细节都不会影响最终顺序：

- `providers` 对象中键的声明顺序；
- 提供者 `models` 数组中 ID 的顺序。

然后，`orderForSubagents()` 使用稳定排序将配置的精选模型移动到开头——顺序与 `subagentModels` 中的相同。未选中的模型保持先前建立的“提供者/ID”相对字母顺序（`src/codex/catalog/sync.ts`）。在构建条目时，精选排名也会转换为 `0` 到 `4` 的优先级，因此 Codex 的优先级排序会保留这个前导序列。

## 可见性与顺序是不同概念

`selectedModels` 和 `disabledModels` 决定显示哪些可路由模型；它们不控制顺序。`filterCatalogVisibleModels()` 将两个列表转换为 `Set` 以进行查找，并过滤收集到的列表，而不将数组用作排名（`src/codex/catalog/provider-fetch.ts`）。

因此，重新排列 `selectedModels` 或 `disabledModels` 中的元素不会影响选择器中的位置。它只能改变模型是否被包含的事实。

## 最终选择器方案

在没有匹配的账户选择器且精选列表非空的情况下，最终顺序如下：

1. 完全按照 `subagentModels` 配置顺序排列的模型，优先级从 `0` 到 `4`。
2. 所有其他可路由模型，首先按提供者字母顺序，然后按模型 ID 排序，优先级为 `5`。
3. 未选中的原生模型，在目录合并时被移到精选块下方。

如果没有 `subagentModels`，可路由模型保持优先级 `5`，原生 GPT 条目使用常规优先级（对于 opencodex 构建的条目，通常为 `9`），可路由模型组保持“提供者/ID”字母顺序。

## 示例

假设 `subagentModels` 恰好包含以下五个 ID，顺序如下：

```toml
subagentModels = [
  "gpt-5.5",
  "opencode-go/glm-5.2",
  "anthropic/claude-opus-4-6",
  "gpt-5.6-sol",
  "gpt-5.6-terra",
]
```

选择器开头如下：

| 选择器位置 | 模型 | 优先级 | 为何在此 |
| ---: | --- | ---: | --- |
| 1 | `gpt-5.5` | `0` | `subagentModels` 中的第一选择 |
| 2 | `opencode-go/glm-5.2` | `1` | 第二选择——即使其提供者按字母顺序在 `anthropic` 之后 |
| 3 | `anthropic/claude-opus-4-6` | `2` | 第三选择 |
| 4 | `gpt-5.6-sol` | `3` | 第四选择 |
| 5 | `gpt-5.6-terra` | `4` | 第五选择 |
| 6 | `anthropic/claude-fable-5` | `5` | 按“提供者/ID”字母顺序排列的剩余可路由 ID 中的第一个 |
| 第 7 位起 | 其余可路由模型 | `5` | 按提供者字母顺序，然后按模型 ID |
| 可路由模型之后 | 其余原生模型 | `featured.length + 100` 或更高 | 未选中的原生模型被移到精选块下方 |

前五个条目是 `spawn_agent` 声明的覆盖；其余条目按常规选择器顺序继续。

当存在账户选择器时，五条目限制在将裸原生选择展开为选择器限定组后应用。

## 更改顺序

配置主导模型顺序的受支持方式是重新排列 `subagentModels` 的元素。仪表板中的 **Sub-agents** 页面允许更改裸原生和路由 ID 的顺序。配置和 `ocx agent subagents set` 也接受精确的账户限定 ID `<selector>/<native-openai-model>`，但仪表板在写入列表时不会提供或保存它们。使用不超过五个配置的 ID。当选择器处于活动状态时，一个裸原生模型可能会展开为多个选择器限定行，因此配置的变体数量和声明的行数不一定匹配。

目前 `OcxConfig` 中没有通用的 `modelOrder`、`providerOrder` 或优先级映射设置。受支持的顺序字段是 `subagentModels`；每个提供者的 `disabledModels` 和 `selectedModels` 是可见性字段。更改选择器的其余部分顺序需要在代码层面更改行为，而不是修改配置。