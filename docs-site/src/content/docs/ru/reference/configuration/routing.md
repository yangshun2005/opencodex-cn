---
title: 路由配置
description: 默认提供商选择、模型解析顺序、组合别名、目标顺序和默认 effort 值。
---

路由将客户端发送的模型 id 转换为特定的上游提供商和模型。

## 顶层路由字段

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `defaultProvider` | `string` | `"openai"` | 当没有更早的模型规则匹配时，最后使用的提供商。必须指定一个已启用且已配置的提供商。 |
| `combos?` | `Record<string, OcxComboConfig>` | `{}` | 由有序的 provider/model 目标构建的虚拟模型 `combo/<id>`。 |

## 模型解析顺序

opencodex 按以下顺序解析请求的模型：

1. 配置的 `policy/<id>` 或路由配置文件别名会触发策略评估器，并将请求路由到选定的候选者。未解析的 `policy/<id>` 会继续匹配后续规则。
2. 配置的 `<account-selector>/<native-openai-model>` 命名空间，仅通过映射的已保存 Codex 账户进行路由。不正确或不可用的精确目标将 fail closed。
3. 规范的 `combo/<id>` 或配置的组合别名。规范 id 在别名之前检查。
4. 显式的 `<provider>/<model>` 命名空间，其中前缀指定了已配置的提供商。
5. 裸的 OpenAI 原生系列 id，例如 `gpt-*`、`o1-*`、`o3-*` 或 `o4-*`，通过规范的已启用提供商 `openai` 进行路由。
6. 与提供商的 `defaultModel` 精确匹配。
7. 提供商的已知模型系列前缀。
8. 与提供商配置的 `models` 列表中的模型精确匹配。
9. `defaultProvider`，保留请求的模型 id。

已禁用的提供商被排除在外。已禁用提供商的显式命名空间将直接报错，而不会继续匹配后续规则。对于可能匹配多个提供商的规则，记录按照它们在 JSON 中添加的顺序进行检查。因此，如果裸模型可能存在歧义，请使用显式命名空间。

## 精确 Codex 账户选择器

`codexAccountNamespaces` 将公共选择器（例如 `side`）映射到一个已保存的 Codex 账户。请求 `side/gpt-5.6-sol` 仅使用该账户，即使规范的 `openai` 提供商以 Direct 模式运行，并将裸模型 id `gpt-5.6-sol` 发送到上游。选择器之后只允许裸的 OpenAI 原生系列 id。

精确选择会绕过 Pool 分配策略和常规的线程亲和性。如果映射的账户缺失、暂停、处于冷却期、不健康或需要重新认证，请求将直接失败，而不会切换到其他账户，也不会更改 active Pool 账户。如果配置了至少一个有效选择器，Codex 目录会隐藏裸的原生字符串选择器，并为每个选择器添加单独的 `<selector>/<native-openai-model>` 行。裸的原生 id 保留常规的 Pool / Direct 路由，并保留在原始 `/v1/models` 中，除非显式禁用。其保存账户缺失的选择器不会被宣传。选择器验证、冲突规则和隐私建议在[提供商配置](/reference/configuration/providers/)部分描述。

在 Codex Auth 页面，此选择器行为可作为 opt-in 使用。禁用会隐藏生成的 selector-qualified 字符串并恢复常规的 GPT 字符串，但不会删除映射，也不会改变精确 `<selector>/<model>` 的路由。因此，重新启用会恢复相同的公共标签。账户变更和设置会保留到 bounded catalog refresh；`ocx sync` 的警告仅表示选择器目录仍需达到一致状态，而非路由变更丢失。

## 组合 (`config.combos`)

每个组合键是一个 id，匹配模式 `[A-Za-z0-9][A-Za-z0-9._-]{0,63}`。它始终可以直接作为 `combo/<id>` 访问，并且还可以提供一个 `alias`。别名必须唯一，不能占用 `combo/` 命名空间，并且通常不能使用保留的裸原生系列，例如 `gpt-*`、`o1-*`、`o3-*`、`o4-*` 或 `codex-*`。例外情况是显式启用的 Desktop 兼容性契约 `nativeAlias: true`。此例外仅捕获精确的裸 id；带有账户或提供商限定符的路由保留其自身身份，不会转换为原生别名。

| 键 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `targets` | `{ provider: string; model: string; weight?: number }[]` | 必填 | 有序的特定路由。`weight` 范围是 1–10000，默认值为 `1`。 |
| `strategy?` | `"failover" \| "round-robin"` | `"failover"` | 选择策略。目标顺序决定故障转移优先级；权重形成平滑的加权轮询。 |
| `stickyLimit?` | `number` | `1` | 在单个轮询批次中保持的成功请求数。范围 1–100。 |
| `defaultEffort?` | `"low" \| "medium" \| "high" \| "xhigh" \| "max" \| "ultra" \| null` | 未设置 | 仅在调用方未设置 effort 且所选目标声明支持该级别时应用。 |
| `alias?` | `string` | — | 可选的在选择器中使用的公共模型 id，代替规范 slug。 |
| `nativeAlias?` | `boolean` | `false` | 仅为此非限定 id 提供受支持的裸原生 id 优先级。裸 `gpt-5.6-*` 使用 Codex Pool/Direct 凭据。带账户限定符的路由保持独立。提供商限定路由（例如 `openai-apikey/gpt-5.6-*`）使用配置的 API 密钥，并且永远不会转换为原生别名。 |
| `displayName?` | `string` | — | 仅用于目录的标签；对于原生别名是必需的，且不能为空。 |

```json
{
  "defaultProvider": "openai",
  "combos": {
    "coding": {
      "targets": [
        { "provider": "anthropic", "model": "claude-sonnet-5" },
        { "provider": "openrouter", "model": "qwen/qwen3-coder-plus" }
      ],
      "strategy": "failover",
      "defaultEffort": "high",
      "alias": "coding-primary"
    }
  }
}
```

策略行为、重试错误、冷却、加密任务 v2 限制以及管理命令在 [Combos](/guides/combos/) 部分描述。

### 目录可见性

即使组合无法在列表中显示，它仍然可以用于直接路由。`ocx sync`、`/v1/models` 和 Codex 选择器仅在每个目标都具有可交叉的能力时才显示它：

- 正的 `contextWindow`，从实时元数据、注册表提示或提供商的 `modelContextWindows` / `contextWindow` 字段获取；并且
- 非空的 `inputModalities` 交集，其中参与方缺失值视为 `["text"]`。

没有上下文元数据的裸中继 id 或具有不重叠模态的目标会将组合从目录中排除。Sync 会输出最终警告，仪表板会将其标记为 **需要关注**。请添加上下文元数据、协调模态，或选择具有可检测兼容能力的模型。

## 路由配置文件 (`config.routingProfiles`)

显式请求的 `policy/<id>`（或配置的别名）根据严格的能力要求和确定性的可解释评分，从固定的允许候选列表中选择。现有的模型标识符永远不会隐式通过配置文件。支持：`candidates`（显式列表）、可选的 `alias`、`require`（`minContextWindow`、`minQuotaHeadroom`、`tools`、`imageInput`、`structuredOutput`、`localOnly`、`remoteAllowed`、`encryptedCodexTasks`、`reasoningEffort`、`serviceTier`）、`optimize`（latency/health/cost/quota 权重）、`limits.maxEstimatedCostUsd`、`unknownEvidence`（allow/penalize/exclude）。未知项不会被视为零或免费。

CLI：`ocx route policy list`、`ocx route policy show <id>`、`ocx route policy dry-run <id> --model-context <tokens> --tools`、`ocx route policy evaluate <id>`。

组合是带有顺序/权重和故障转移的显式路由。配置文件是基于证据在候选者中进行选择。

## 请求历史与路由分析

- `GET /api/request-history` - 来自派生索引（`routing-history.sqlite`）的完整历史记录，支持游标分页。过滤器：`provider`、`model`、`requestedModel`、`status`、`conversationId`、`surface`、`inboundProtocol`、`apiKeyId`、`profileId`、`fallback`、`from`、`to`。
- `GET /api/request-history/:requestId/route-decision` - 路由选择的解释（轨迹、候选者、排除项、评分、配置文件+修订版、尝试、结果）。
- `GET /api/routing-analytics` - 成功/失败/取消/回退比例、p50/p95/p99 持续时间和 TTFT、不完整流比例、冷却失败、每次成功请求的估算成本、覆盖率、置信度、截断标志。
- `GET /api/routing-profiles`、`POST /api/routing-profiles/dry-run` - 查看配置文件并试运行评估（不发送请求）。

返回的历史记录和路由决策记录仅包含脱敏的请求元数据（例如，不透明的 `apiKeyId` 标签）。凭据、原始提示词主体和提供商密钥不包含在内。

CLI：`ocx logs explain <request-id>`、`ocx logs rebuild-index`、`ocx logs index-status`。

## 迁移

`routingProfiles` 是可选的附加设置。现有配置和旧的 `usage.jsonl` 行会原样加载。索引是一次性的：如果被删除，它会在下次请求时根据 `usage.jsonl` 自动重建。没有自动调优。