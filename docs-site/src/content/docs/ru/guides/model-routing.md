---
title: 模型路由
description: opencodex 如何决定哪个提供商将为给定的模型 ID 提供服务。
---

当 Codex 请求一个模型时，`router.ts` 会将其精确解析为一个已配置的提供商。
规则按**顺序**检查；第一个匹配项获胜。

对于 OpenAI，通过 `codexAccountNamespaces` 配置的 `<selector>/gpt-*` ID 会精确映射到
一个已保存的 Codex 账户，然后才会检查 combo 命名空间或提供商。没有前缀的 `gpt-*` ID
则选择规范的 `openai` 提供商。其 `codexAccountMode` 决定使用 Pool（默认；主账户加已添加的账户）
还是 Direct（当前调用者/主账户的 bearer），且不改变模型 ID。`openai-apikey/<model>` 显式
选择 API 密钥传输方式。这些凭据路由不会相互回退。

## 规则优先级

1. **精确的 Codex 账户选择器** — 如果 ID 格式为
   `<selector>/<native-openai-model>`，且该选择器已在 `codexAccountNamespaces` 中配置，则请求
   仅使用映射的已保存账户，并向 upstream 发送裸的本机模型 ID。
   如果精确的目标账户不可用，请求将失败关闭（fail closed），而不会
   转向 Pool、Direct 或提供商路由。

   ```text
   side/gpt-5.6-sol → provider "openai", model "gpt-5.6-sol", account selector "side"
   ```

2. **Combo ID 或别名** — 只要配置了至少一个 combo，规范的 `combo/<id>` 或
   已配置的 combo 别名会在检查提供商命名空间之前选择特定目标。
   如果未配置 combo，则字面名称为 `combo` 的旧版物理提供商仍作为普通的
   提供商命名空间。目标选择和故障转移行为在
   [Combo](/ru/guides/combos/) 部分中描述。

3. **显式 `provider/model`** — 如果 ID 包含 `/` 且斜杠前的部分与
   已配置提供商的名称匹配，则使用该提供商，并将 ID 截断为斜杠后的部分。

   ```text
   anthropic/claude-opus-5     →  provider "anthropic",   model "claude-opus-5"
   ollama-cloud/glm-5.2        →  provider "ollama-cloud", model "glm-5.2"
   openrouter/openai/gpt-5.6-sol → provider "openrouter",  model "openai/gpt-5.6-sol"
   ```

   这是可路由提供商的显式形式，也是 Codex 模型选择器用于
   可路由模型的形式。如果相同的公共 ID 被配置为 combo 别名，则规则 2 首先触发。如果指定的提供商被禁用，则此显式形式会抛出错误，而不是进行路由。

4. **裸的本机 OpenAI 家族 ID** — 格式为 `gpt-*`、`o1-*`、`o3-*` 或 `o4-*` 的 ID
   使用规范的已启用 `openai` 提供商及其配置的 Pool 或 Direct 模式。

5. **提供商的 `defaultModel`** — 如果任何提供商的 `defaultModel` 等于该 ID，
   则使用该提供商（ID 原样传递）。

6. **内置前缀模式** — ID 与已知的模型家族前缀匹配，
   并路由到具有该名称（或名称前缀）的已配置提供商：

   | 前缀 | 提供商 |
   | --- | --- |
   | `claude-`, `claude-sonnet-`, `claude-opus-`, `claude-haiku-` | `anthropic` |
   | `llama-`, `mixtral-`, `gemma-` | `groq` |

   此匹配器仅基于名称工作，与 `defaultModel` / `models[]` 检查不同，
   目前不会过滤掉 `disabled` 标志为 true 的匹配提供商。

7. **提供商的 `models[]`** — 如果没有前缀规则匹配，且某个活动提供商
   在其 `models[]` 中列出了该 ID，则使用该提供商。根据规则 4，无前缀的 `gpt-*` ID
   会在其他提供商的 `models[]` 声明生效之前发送给规范的已启用 `openai` 提供商。

8. **默认提供商** — 如果没有任何匹配，ID 将原样发送到
   `config.defaultProvider`。（如果默认提供商未配置或
   被禁用，则路由会抛出错误。）

## API 密钥和环境变量

无论选择哪条路由，提供商的 `apiKey` 都通过 `resolveEnvValue()` 解析：
`${OPENAI_API_KEY}` 或 `$OPENAI_API_KEY` 的值会在请求时从环境中展开，
因此密钥不一定非要存储在 `config.json` 中。

## 目录可见性和上下文限制

路由和目录可见性是独立的机制：

- `disabledModels` 从 Codex 目录和 `/v1/models` 中隐藏带命名空间的可路由 ID；无前缀的本机 GPT 短名称仍保留在目录中，但带有 `visibility: "hide"`。
  直接请求此类模型**不会**被拒绝。
- 提供商的非空 `selectedModels` 是另一个目录允许列表。实时
  发现和直接路由继续工作；只有目录和 `/v1/models` 的输出会收窄。
- `provider.disabled: true` 将该提供商从目录发现中移除。显式的
  `provider/model` 请求会失败，且 `defaultModel` / `models[]` 检查会跳过它。
- `providerContextCaps` 设置 Codex 可见的按提供商上下文限制。
  `contextCapValue` 是仪表板的默认值（默认为 350,000），但仅当提供商在 `providerContextCaps` 中列出时，它本身才起作用。更改仪表板上的值
  仅在所有启用的提供商上重新分配，前提是“应用于所有可路由提供商”开关已打开；否则，每个提供商保留自己的限制。
  限制只会降低已知的上下文窗口；它们永远不会提高它或改变
  上游模型的实际限制。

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

- **要显式选择 Codex 账户，** 请使用 `<selector>/<native-openai-model>`（规则 1）。
  此路由是精确的且失败关闭：它绝不会静默切换到另一个账户。
- **对于可路由模型，请显式指定路由。** 如果确切的公共 ID 不是
  combo 别名，请优先使用 `provider/model`（规则 3）。此形式直接指定提供商，并且
  与 Codex 在目录同步后在选择器中显示的内容一致。
- **填写提供商的 `models[]` 或 `defaultModel`**，以便短 ID（规则 5/7）
  无需 `provider/` 前缀即可解析。
- **前缀模式是便利功能，而非保证：** 它们仅在具有该名称的提供商
  （例如 `anthropic` 或 `groq`）确实已配置时才触发。

读取这些规则的提供商字段在
[配置](/ru/reference/configuration/) 部分中描述。