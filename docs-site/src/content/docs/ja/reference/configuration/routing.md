---
title: 路由配置
description: 默认提供商的选择、模型解析顺序、组合别名、目标顺序以及努力程度的默认值。
---

路由将客户端发送的模型 ID 转换为一个具体的提供商和上游模型。

## 顶级路由字段

| 字段 | 类型 | 默认值 | 含义 |
| --- | --- | --- | --- |
| `defaultProvider` | `string` | `"openai"` | 当先前的模型规则均不匹配时使用的最终提供商。必须指定一个有效的已配置提供商。 |
| `combos?` | `Record<string, OcxComboConfig>` | `{}` | 由有序的提供商/模型目标构建的虚拟 `combo/<id>` 模型。 |

## 模型解析顺序

opencodex 按以下顺序解析请求的模型：

1. 已配置的 `policy/<id>` 或路由配置文件别名。执行策略评估器以路由到选定的候选。未解析的 `policy/<id>` 会回退到后续规则。
2. 已配置的 `<account-selector>/<native-openai-model>` 命名空间。仅路由到对应的已保存 Codex 账户，如果精确目标无效或不可用，则快速失败。
3. 规范的 `combo/<id>` 或配置的组合别名。规范 ID 优先于别名匹配。
4. 具有指示已配置提供商的前缀的显式 `<provider>/<model>` 命名空间。
5. 裸的原生 OpenAI 系列 ID，例如 `gpt-*`、`o1-*`、`o3-*`、`o4-*`。对应规范的 `openai` 提供商。
6. 与提供商的 `defaultModel` 完全匹配。
7. 已知的提供商系列模型前缀。
8. 提供商配置的 `models` 列表中的精确模型。
9. `defaultProvider`，保留请求的模型 ID。

无效的提供商会从解析中排除。无效提供商的显式命名空间会直接失败，而不是回退。提供商条目会按照 JSON 插入顺序进行检查，因为某些规则可能匹配多个提供商，所以当裸模型可能存在歧义时，请使用显式命名空间。

## Codex 账户的显式选择器

`codexAccountNamespaces` 将诸如 `side` 之类的公共选择器映射到一个已保存的 Codex 账户。
像 `side/gpt-5.6-sol` 这样的请求将仅使用该账户，即使规范的 `openai` 提供商处于 Direct 模式，
也会向上游发送裸的 `gpt-5.6-sol` 模型 ID。
选择器后面只能跟裸的原生 OpenAI 系列 ID。

显式选择会绕过 Pool 分配策略和常规的线程亲和性。如果对应的账户
不存在、暂停、冷却中、不可用或需要重新认证，请求将快速失败，而不会切换到其他账户，
也不会更改活跃的 Pool 账户。当配置了一个或多个合格的选择器时，Codex 目录会隐藏裸的原生选择器行，
并为每个选择器显示单独的 `<selector>/<native-openai-model>` 行。裸的原生模型 ID 除非被显式禁用，
否则保持常规的 Pool / Direct 路由，并保留在原始 `/v1/models` 中。没有对应已保存账户的选择器不会显示。
有关选择器验证、冲突规则和隐私指南，请参阅[提供商配置](/reference/configuration/providers/)。

Codex 认证页面可以选择启用此选择器行为。禁用后，选择器限定的行会隐藏，常规的 GPT 行会恢复，
但映射和精确的 `<selector>/<model>` 路由仍然存在，因此重新启用后会恢复相同的公共标签。
变更会在有界目录刷新之前保存，`ocx sync` 警告仅表示选择器目录收敛待处理，路由更改并未丢失。

## 组合 (`config.combos`)

每个组合键都是一个匹配 `[A-Za-z0-9][A-Za-z0-9._-]{0,63}` 的 ID。它始终可以直接作为 `combo/<id>` 寻址，
并且可能公开一个 `alias`。别名必须是唯一的，不能占用 `combo/` 命名空间，并且通常不能使用保留的裸原生系列
（如 `gpt-*`、`o1-*`、`o3-*`、`o4-*` 或 `codex-*`）。只有显式的 `nativeAlias: true` 桌面兼容契约是例外。

| 键 | 类型 | 默认值 | 含义 |
| --- | --- | --- | --- |
| `targets` | `{ provider: string; model: string; weight?: number }[]` | 必填 | 指示了具体的路由。 `weight` 范围为 1 到 10000，默认值为 `1`。 |
| `strategy?` | `"failover" \| "round-robin"` | `"failover"` | 选择策略。目标顺序是故障转移的优先级。权重形成平滑加权轮询。 |
| `stickyLimit?` | `number` | `1` | 成功的请求会保留在一个轮询批次中。范围是 1 到 100。 |
| `defaultEffort?` | `"low" \| "medium" \| "high" \| "xhigh" \| "max" \| "ultra" \| null` | 未设置 | 仅当调用方省略努力程度且所选目标通告了所请求的等级时适用。 |
| `alias?` | `string` | — | 可选的公共模型 ID，替代规范的选择器标识。 |
| `nativeAlias?` | `boolean` | `false` | 仅对当前支持的裸原生 ID 生效，优先使用其未限定的 ID。账户限定和提供商限定的 OpenAI 路由保持不变。 |
| `displayName?` | `string` | — | 目录显示专用标签。对于原生别名，必须为非空值。 |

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

有关策略行为、可重试失败、冷却、加密 v2 任务限制以及管理命令，请参阅[组合](/guides/combos/)。

### 目录资格

即使组合无法在列表中显示，也可以直接路由。 `ocx sync`、`/v1/models` 和 Codex 选择器
仅在所有目标都公开了可交叉的功能时才列出它们。

- 来自提供商的实时元数据、注册表提示或正的 `contextWindow`
`modelContextWindows` / `contextWindow`；以及
- 非空的 `inputModalities` 交集。将省略的成员值视为 `["text"]`。

没有上下文元数据的裸中继 ID，或具有不连接模态的目标，会将组合从目录中移除。
同步会显示概要警告，并在仪表板上标记为 **需要注意**。您可以添加上下文元数据、调整模态，
或添加具有可检测兼容功能的模型目标。

## 路由策略配置文件（`config.routingProfiles`）

显式请求的 `policy/<id>`（或配置的别名）从固定的候选许可列表中，通过硬性能力要求和确定性、可解释的评分进行选择。
现有模型 ID 不会隐式通过配置文件。支持 `candidates`（显式许可列表）、可选的 `alias`、`require`
（`minContextWindow`、`minQuotaHeadroom`、`tools`、`imageInput`、`structuredOutput`、`localOnly`、
`remoteAllowed`、`encryptedCodexTasks`、`reasoningEffort`、`serviceTier`）、`optimize`
（延迟/健康/成本/配额权重）、`limits.maxEstimatedCostUsd`、`unknownEvidence`（允许/惩罚/排除）。
未知不会变为零或免费。

CLI: `ocx route policy list`、`ocx route policy show <id>`、`ocx route policy dry-run <id> --model-context <tokens> --tools`、`ocx route policy evaluate <id>`。

组合是显式排序、加权目标的路由和故障转移。策略配置文件是基于候选间证据的选择。

## 请求历史与路由分析

- `GET /api/request-history` - 从派生索引（`routing-history.sqlite`）进行游标分页的全历史记录。过滤器：`provider`、`model`、`requestedModel`、`status`、`conversationId`、`surface`、`inboundProtocol`、`apiKeyId`、`profileId`、`fallback`、`from`、`to`。
- `GET /api/request-history/:requestId/route-decision` - 选择此路由的原因（跟踪、候选、排除、评分、配置文件+修订版、执行尝试、结果）。
- `GET /api/routing-analytics` - 成功率、失败率、回退率、p50/p95/p99 耗时和 TTFT、不完整流比率、冷却失败次数、每次成功的估算成本、覆盖率、置信度、截断标志。
- `GET /api/routing-profiles`、`POST /api/routing-profiles/dry-run` - 配置文件参考和试运行评估（不发送到上游）。

返回的历史和路由决策负载仅公开掩码后的请求元数据（例如，不透明的 `apiKeyId` 标签）。
不包含凭据、原始提示正文或提供商机密。

CLI: `ocx logs explain <request-id>`、`ocx logs rebuild-index`、`ocx logs index-status`。

## 迁移

`routingProfiles` 是可选附加配置。现有的配置文件和老旧的 `usage.jsonl` 行可以原样读取。
索引是一次性的，删除后会在下次查询时从 `usage.jsonl` 自动重建。不进行自动调优。