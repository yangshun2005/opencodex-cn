---
title: 模型路由
description: opencodex 如何决定由哪个提供商处理给定模型 ID 的方式。
---

当 Codex 请求一个模型时，`router.ts` 会将其解析为恰好一个已配置的提供商。规则按
**顺序**检查，第一个匹配的规则生效。

在 OpenAI 中，已配置的 `<selector>/gpt-*` ID 会优先于 combo 或 provider 命名空间，通过
`codexAccountNamespaces` 映射到一个已保存的 Codex 账户。裸的
`gpt-*` ID 则选择规范的 `openai` provider。其 `codexAccountMode` 决定使用 Pool（默认，主账户 + 附加账户）还是 Direct（当前调用者/主 bearer），
模型 ID 不变。`openai-apikey/<model>` 显式选择 API key 传输方式。
这些凭据路由之间不会相互回退。

## 优先级

1. **Codex 账户的精确选择器** — 如果 ID 为 `<selector>/<native-openai-model>` 且该
   selector 已在 `codexAccountNamespaces` 中配置，则请求仅使用对应的已保存账户，
   并将裸的原生模型发送到上游。如果精确目标不可用，则直接失败关闭，而不会继续执行 Pool、Direct 或 provider 路由的后续规则。

   ```text
   side/gpt-5.6-sol → provider "openai", model "gpt-5.6-sol", account selector "side"
   ```

2. **Combo ID 或别名** — 当配置了一个或多个 combo 时，规范的 `combo/<id>`
   或已配置的 combo 别名会优先于 provider 命名空间选择具体目标。
   如果未配置任何 combo，则字面名为 `combo` 的旧版物理 provider
   会作为常规 provider 命名空间保留。目标选择与故障转移行为请参阅
   [Combos](/ja/guides/combos/)。

3. **显式 `provider/model`** — 如果 ID 包含 `/` 且其前缀是已配置的 provider 名称，
   则使用该 provider，ID 会被截断为斜杠后的部分。

   ```text
   anthropic/claude-opus-5     →  provider "anthropic",   model "claude-opus-5"
   ollama-cloud/glm-5.2        →  provider "ollama-cloud", model "glm-5.2"
   openrouter/openai/gpt-5.6-sol → provider "openrouter",  model "openai/gpt-5.6-sol"
   ```

   这是显式指定路由 provider 的格式，也是 Codex 模型选择器用于路由模型的格式。如果相同的公共 ID 同时也是已配置的 combo 别名，则规则 2 优先。如果指定的
   provider 无效，则不会进行路由并报错。

4. **裸的原生 OpenAI 系列 ID** — 诸如 `gpt-*`、`o1-*`、`o3-*`、`o4-*` 等 ID 使用规范的
   且有效的 `openai` provider 及其 Pool 或 Direct 账户模式。

5. **Provider 的 `defaultModel`** — 如果任何 provider 的 `defaultModel` 与 ID 匹配，则使用该 provider（ID 原样传递，不做修改）。

6. **内置前缀模式** — 将 ID 与已知的模型系列前缀匹配，并路由到具有相应名称（或名称
   前缀）的已配置 provider：

   | 前缀 | Provider |
   --- | --- |
   | `claude-`、`claude-sonnet-`、`claude-opus-`、`claude-haiku-` | `anthropic` |
   | `llama-`、`mixtral-`、`gemma-` | `groq` |

   此检查仅查看名称。与 `defaultModel` / `models[]` 检查不同，即使名称匹配的 provider 的
   `disabled` 值为 true，当前也不会跳过。

7. **Provider 的 `models[]`** — 如果 ID 不匹配前缀规则，但存在于某个有效 provider 的 `models[]` 中，
   则使用该 provider。根据规则 4，裸的 `gpt-*` ID 会在其他 provider 的
   `models[]` 匹配之前被发送到规范的且有效的 `openai` provider。

8. **默认 Provider** — 如果均不匹配，则 ID 原样发送到 `config.defaultProvider`。
   （如果默认 provider 不存在或无效，则会报错。）

## API 密钥与环境变量

无论选择哪条路由，provider 的 `apiKey` 都会通过 `resolveEnvValue()` 解析：
`${OPENAI_API_KEY}` 或 `$OPENAI_API_KEY` 的值会在请求时从环境中展开，因此完全无需将秘密值
放入 `config.json`。

## 目录展示与上下文限制

请求路由与目录公开是不同的配置。

- 将带 provider 命名空间的 ID 放入 `disabledModels` 会将其从 Codex 目录和 `/v1/models` 中移除。不带命名空间的原生 GPT 别名会保留在目录中，但会切换为 `visibility: "hide"`。仅此配置不会阻止对该模型的直接请求。
- 如果 provider 的 `selectedModels` 非空，则充当目录允许列表。它仅筛选目录和 `/v1/models` 中公开的模型，同时保持实时模型发现和直接路由不变。
- 设置了 `provider.disabled: true` 的 provider 会从目录发现中排除。显式的 `provider/model` 请求会失败，并且在 `defaultModel` / `models[]` 检查中也会被跳过。
- `providerContextCaps` 为每个 provider 指定向 Codex 展示的上下文上限。`contextCapValue` 是仪表盘使用的值，默认值为 350,000。但是，仅设置此值不会产生任何变化，只有当 `providerContextCaps` 中包含该 provider 时才会生效。更改仪表盘中的值后，仅当“应用于所有路由目标提供商”开启时，才会重新应用于所有有效的 provider。否则，每个 provider 将保持自己的上限。它只会降低已知的上下文大小，而不会提高或改变上游模型的实际限制。

```json
{
  "contextCapValue": 350000,
  "providerContextCaps": {
    "anthropic": 350000,
    "cursor": 350000
  }
}
```

## 提示

- **要显式指定 Codex 账户**，请使用 `<selector>/<native-openai-model>`（规则 1）。此路由是精确且失败关闭的，不会隐式切换到其他账户。
- **请显式编写路由模型。** 如果精确的公共 ID 不是 combo 别名，推荐使用 `provider/model`（规则 3）。它直接指定 provider，并与目录同步后 Codex 在选择器中显示的内容一致。
- **为 provider 预填 `models[]` 或 `defaultModel`** 可以让短 ID（规则 5/7）在没有 `provider/` 前缀的情况下被解析。
- **前缀模式是便利功能而非保证**：仅当具有相应名称（例如：`anthropic`、`groq`）的 provider 实际已配置时，它才会被解析。

这些规则读取的 provider 字段请参阅[配置](/ja/reference/configuration/)。