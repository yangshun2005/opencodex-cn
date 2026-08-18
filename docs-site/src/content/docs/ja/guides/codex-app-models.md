---
title: Codex App 模型选择器
description: opencodex 模型如何通过共享 Codex 目录展示在 Codex App、Codex CLI 和 Codex TUI 中。
---

opencodex 不会对 Codex 应用进行补丁处理。它会写入与 Codex CLI/TUI 相同的 Codex 配置和模型目录。app-server 会读取该共享状态，但某些 Codex Desktop 版本会在渲染器端应用额外的远程允许列表，可能会将路由行从选择器中排除。显式的 `nativeAlias: true` 组合是针对此上游问题的兼容模式。

OpenAI 条目有两条凭据路径：原生 Codex 登录，以及带命名空间的 `openai-apikey/<model>` API 密钥。仅将 `codexAccountMode` 在 Pool 和 Direct 之间切换不会改变选择器 ID。但是，如果 `codexAccountPickerEnabled` 启用了账户限定选择器行，并且存在 `codexAccountNamespaces` 中包含目标账户的选择器，则 opencodex 会为每个对应账户添加 `<selector>/<native-openai-model>` 行，并在选择器中隐藏裸原生行。选择器名称是用户定义的公共标签，没有内置账户角色的含义。选择带有 `selector` 的行将仅使用关联账户，活动 Pool 账户不会改变。如果目标不可用，请求将失败，而不会切换到其他账户。有关更多信息，请参阅 [Codex 账户的显式选择器](/reference/configuration/routing/#exact-codex-account-selectors)。

如果 `codexAccountNamespaces` 映射为空，则账户限定选择器行关闭。在非空映射中省略 `codexAccountPickerEnabled` 会被视为启用（出于向后兼容性）。设置为 `false` 会隐藏生成的限定行并恢复选择器中的裸原生行，而不会删除映射或禁用显式的 `<selector>/<native-openai-model>` 路由。

API GPT-5.6 条目使用 922,000 上下文 / 922,000 最大输入，`*-pro` 选择器 ID 解析为 `reasoning.mode: "pro"` 的基础线路模型，但日志、使用情况和选择器状态保留虚拟 ID。API 目录固定为 8 个 ID：`gpt-5.5`、`gpt-5.6`、Sol/Terra/Luna，以及它们的 3 个 Pro 虚拟 ID。没有通用的 `gpt-5.6-pro` 别名。紧凑请求保留所选层级，但发送基础模型而不带推理对象。

选择器 ID 显式选择凭据路径。Pool/Direct 在 Providers 页面更改。以下 `<selector>` 是 `codexAccountNamespaces` 中映射的用户定义公共标签。

```text
gpt-5.6-sol                         # 通过 Pool 或 Direct 的裸 Codex 登录路径
<selector>/gpt-5.6-sol              # 映射到该选择器的已保存 Codex 账户
openai-apikey/gpt-5.6-sol           # API 密钥
```

新安装和没有保存模式的配置默认使用 Pool。当前配置使用标记 2，并将随附的 v1 源保留在 `~/.opencodex/config.json.pre-openai-tiers-v2.bak` 中。按如下方式恢复：

```sh
cp ~/.opencodex/config.json.pre-openai-tiers-v2.bak ~/.opencodex/config.json
```

以前的 v1 三提供商配置会自动迁移到单个选项支持行。

## 集成路径

`ocx init`、`ocx start` 和 `ocx sync` 将共享 Codex 配置和目录连接到代理。有关配置插入、目录同步、模拟、WebSocket 回退和恢复机制的详细信息，请参阅 [Codex 集成](/guides/codex-integration/)。

## 为什么显示路由模型

Codex 模型选择器期望 Codex 形状的目录条目。opencodex 通过复制原生 Codex 模型模板并替换路由模型 ID 来构建路由条目。

```text
slug = "anthropic/claude-sonnet-..."
display_name = "anthropic/claude-sonnet-..."
visibility = "list"
```

克隆保留了严格的解析器字段，如推理层级、Shell 类型、API 支持标志和基本指令。然后，opencodex 会移除路由无法尊重的仅原生功能，例如 OpenAI 服务层元数据。

## 当前稳定模型范围

原生回退集包括 `gpt-5.5`、`gpt-5.4`、`gpt-5.4-mini`、`gpt-5.3-codex-spark` 以及 GPT-5.6 Sol/Terra/Luna。对于 GPT-5.5/5.4 系列，opencodex 会保留已安装 Codex 目录中丰富的实时条目，仅合成缺失的条目。捆绑的上游快照仅用于 GPT-5.6，提供实际的模型特定 ID 和元数据，而不是旧模板的近似值。

| 路由 | 选择器 ID 和目录元数据 |
| --- | --- |
| Codex 登录（账户限定行禁用） | 显示裸原生 ID，如 `gpt-5.6-sol`、`gpt-5.6-terra`、`gpt-5.6-luna`，并根据 `codexAccountMode` 使用 Pool 或 Direct。GPT-5.6 行的目录窗口为 922,000 个令牌。 |
| Codex 登录（账户限定行启用且存在有效选择器） | 为每个有效选择器和受支持原生模型的组合显示 `<selector>/<native-openai-model>` 行。每行仅使用关联账户，裸原生行在选择器中隐藏。保留原生元数据和上下文窗口。 |
| OpenAI（API 密钥） | 正好 8 个命名空间行：`gpt-5.5`、`gpt-5.6`、Sol/Terra/Luna，以及 3 个 `*-pro` 虚拟 ID（上下文 922,000，全部 8 个最大输入 922,000） |
| 开放路由器 | `openrouter/openai/gpt-5.6-sol`、`openrouter/openai/gpt-5.6-terra`、`openrouter/openai/gpt-5.6-luna` (922,000) |
| Cursor | 静态回退包括 `cursor/gpt-5.6-sol`、`cursor/gpt-5.6-terra`、`cursor/gpt-5.6-luna` (1,000,000) 以及 Grok 4.5 / 4.6 的常规和 Fast 行 (500,000)。4.6 也公开 `xhigh`，实时账户检测决定显示哪些行。 |
| xAI | 实时发现是可靠的。回退目录默认为 `xai/grok-4.5`，具有 500,000 令牌窗口和 `low` / `medium` / `high` 推理控制。 |

固定的 GPT-5.6 条目保存了精确的上游阶梯。Sol 和 Terra 公开 `low` 到 `ultra`。Luna 止步于 `max`。Sol 默认为 `low`，Terra 和 Luna 默认为 `medium`。`ultra` 是面向寻求最大推理和主动委派的客户端的选择，并以 `max` 形式到达后端。选择器中的条目仅表示目录已就绪。连接的账户或 API 密钥仍需有资格使用该模型。

## 切换原生和路由模型

仪表板的 Models 页面允许切换裸原生 ID 和路由 `provider/model` ID 的 `disabledModels`。账户限定的 `<selector>/<native-openai-model>` ID 也受 `disabledModels` 支持，但仪表板不显示也无法切换精确选择器行。请直接将该 ID 添加到配置中。

- 路由提供商 ID 是命名空间的 (`provider/model`)。禁用后，将从同步目录和 `/v1/models` 中排除。
- 账户限定的原生 ID 格式为 `<selector>/<native-openai-model>`。在 `disabledModels` 中设置此 ID 将仅隐藏该选择器行。
- 裸原生 GPT ID 是裸 slug。禁用后，将隐藏裸行和该模型的所有账户选择器复制行，同时保留目录条目以便稍后重新启用。
- 原生行来自受支持的静态集合，因此禁用的原生模型仍会显示在仪表板中，并且可以重新打开。

可见性路径在快照升级后运行，管理 API 更新目录，并在切换后强制使 Codex 的模型缓存失效。

## 多代理表面模式

模型页面 v1/base/v2 控件更改每个选择器条目使用的 Codex 协作表面。有关规范模式、委派、继承、回退和加密任务行为，请参阅 [子代理表面](/guides/sub-agent-surface/)。

## 更高层推理

推理层可见性独立于 v1/base/v2 表面模式。生成的推理能力条目通告 `max`，因此子代理的直接工作会覆盖验证。当前生成的路由条目和旧的原生 GPT 条目也通告 `ultra`。上游 GPT-5.6 阶梯被精确保存，因此 Luna 具有 `max` 但没有 `ultra`。

在线路上，路由适配器会映射或限制不支持的层级。对于实际阶梯止步于 `xhigh` 的旧原生模型，`nativeEffortClamp` 将直接的 `max` 或 `ultra` 选择映射到 `xhigh`（例如 GPT-5.5）。Sol、Terra 和 Luna 具有真正的 `max` 层级。

## 快速层规则

Codex 保存快速模式如下：

```toml
service_tier = "fast"

[features]
fast_mode = true
```

但是，模型目录和运行时请求层 ID 使用 `priority`。opencodex 保留该分离。原生 OpenAI 直通模型保持快速支持。路由提供商受能力门控，仅当声明 `supportsServiceTier: false` 时才移除 `service_tier`（注册表将规范 OpenAI 分类为 `true`，DeepSeek 和 Volcengine Ark 分类为 `false`）。未分类的自定义网关保留调用方的值，不进行注入。因此，快速选项不会在不可接受的地方被通告，自定义网关可以使用 `true` 显式选择加入。

## 子代理选择

Codex 按 `priority` 升序对选择器中显示的目录条目进行排序，并将前 5 个通告为 `spawn_agent` 模型覆盖。仪表板的 Subagents 页面允许选择并保存最多 5 个裸原生 ID 或路由 `provider/model` ID。手动设置的 `subagentModels` 也接受账户限定的 `<selector>/<native-openai-model>` ID，但仪表板不显示这些精确 ID。保存页面时，列表将替换为仪表板中显示的选项。opencodex 按选择顺序分配较低的目录优先级。当账户限定选择器行启用时，裸原生选择会扩展为选择器限定组。其他模型仍可通过精确 ID 调用。

特色模型列表与仪表板的 **子代理委派** 选择是分开的。它控制首先覆盖 Codex 提供的内容。它不会选择模型或触发委派。

## Desktop 远程服务器

在 Codex Desktop 的远程服务器模式下，选择器会通过客户端自身的 `available_models` 允许列表进行过滤（如果启用了远程的 `use_hidden_models` 设置）。路由目录条目仍会加载并提供。`model/list` 返回它们，捆绑的 CLI 也可以读取，但 Desktop 渲染器会在显示前丢弃不在这个仅原生允许列表中的内容。opencodex 无法干预此列表。上游错误在 [openai/codex#19694](https://github.com/openai/codex/issues/19694) 中跟踪。

在 Desktop 提供允许列表控制之前：

- 直接在远程机器的 `~/.codex/config.toml` 中设置模型（例如：`model = "input/grok-4.5"`）。选择器可能显示 `Custom`，但请求使用配置的路由模型。
- 使用 Codex CLI 或 TUI 代替 Desktop 选择器。它们不应用允许列表，并正常列出路由模型。

## 更新模型状态

如果选择器仍显示旧条目，请更新目录并重启目标 Codex 表面。

```bash
ocx sync
```

每当目录可见性、优先级或元数据发生变化时，opencodex 都会有意用旧的缓存包装器重写 `models_cache.json`，以便下次 Codex 模型更新时读取新目录。