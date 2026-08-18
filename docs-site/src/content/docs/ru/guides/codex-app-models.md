---
title: Codex App 模型选择器
description: 了解 opencodex 模型如何通过共享的 Codex 目录出现在 Codex App、Codex CLI 和 Codex TUI 中。
---

opencodex 不会修补 Codex App。它会写入 Codex CLI/TUI 所使用的相同 Codex 配置和模型目录。
App 服务器会读取此共享状态，但某些版本的 Codex Desktop 会在渲染器中应用额外的远程允许列表，
并可能从选择器中移除 routed 行。带有 `nativeAlias: true` 的显式组合是用于解决此上游错误的兼容模式。

OpenAI 记录使用两种凭据传输方式：原生 Codex 登录和命名空间化的 API 密钥传输
`openai-apikey/<model>`。本身，在 Pool 和 Direct 之间切换 `codexAccountMode` 并不会改变选择器中的 id。
然而，如果 `codexAccountPickerEnabled` 启用了带有账户指示的选择器行，并且
`codexAccountNamespaces` 中存在匹配的选择器，
opencodex 会为匹配的账户添加单独的行
`<selector>/<native-openai-model>`，并从选择器中隐藏裸的原生行。选择器名称是
用户选择的公共标签；它们没有内置的账户角色含义。
选择带有选择器的行仅使用匹配的账户，不会更改 Pool 的活动账户，
并且在目标不可用时，会以错误结束，而不会切换到其他账户。更多详情请参阅
[精确的 Codex 账户选择器](/reference/configuration/routing/#exact-codex-account-selectors) 部分。

如果 `codexAccountNamespaces` 映射为空，则禁用带有账户指示的选择器行。如果在
映射非空时未设置 `codexAccountPickerEnabled` 字段，则出于向后兼容性考虑，它们被视为已启用。值为 `false` 会隐藏创建的账户限定行，并将裸的原生行返回到选择器中，但不会删除映射或禁用精确路由
`<selector>/<native-openai-model>`。

对于 API 行
GPT-5.6 — 上下文为 922,000，最大输入为 922,000；形如 `*-pro` 的选择器 id 解析为
带有 `reasoning.mode: "pro"` 的基础 wire 模型，而日志、使用量和选择器状态保留虚拟
id。API 目录严格限制为恰好八个 id：`gpt-5.5`、`gpt-5.6`、Sol/Terra/Luna 以及三个
虚拟 Pro id；不存在通用的 `gpt-5.6-pro` 别名。Compact 请求保留
所选的层级，但发送不带 reasoning 对象的基础模型。

根据选择器中的 id 选择凭据路由。Pool/Direct 在 Providers 页面切换；
下面的 `<selector>` 是用户选择的公共标签，通过 `codexAccountNamespaces` 映射：

```text
gpt-5.6-sol                         # 通过 Pool 或 Direct 的裸 Codex 登录路由
<selector>/gpt-5.6-sol              # 映射到此选择器的已保存 Codex 账户
openai-apikey/gpt-5.6-sol           # API 密钥
```

没有保存模式的新安装和配置默认使用 Pool。当前
配置标记为 marker 2，并将原始 v1 配置保存在
`~/.opencodex/config.json.pre-openai-tiers-v2.bak` 中；可以通过以下方式恢复：

```sh
cp ~/.opencodex/config.json.pre-openai-tiers-v2.bak ~/.opencodex/config.json
```

更早的三提供商 v1 配置会自动迁移到具有可切换模式的单行配置。

## 集成路径

`ocx init`、`ocx start` 和 `ocx sync` 将共享的 Codex 配置和目录连接到代理；有关配置注入、目录同步、shim、WebSocket 回退和恢复机制的详细信息，请参阅 [Codex 集成](/guides/codex-integration/)。

## 为什么会出现可路由模型

Codex 模型选择器期望 Codex 格式的目录条目。opencodex 通过克隆原生 Codex 模型模板，然后将身份替换为 routed 模型来构建可路由条目：

```text
slug = "anthropic/claude-sonnet-..."
display_name = "anthropic/claude-sonnet-..."
visibility = "list"
```

克隆会保留严格解析器所需的字段：reasoning 级别、shell 类型、API 支持标志和
基础指令。之后，opencodex 会移除该路由无法诚实支持的原生功能，
包括 OpenAI 服务层级元数据。

## 当前稳定模型覆盖

原生回退集包括 `gpt-5.5`、`gpt-5.4`、`gpt-5.4-mini`、
`gpt-5.3-codex-spark` 和 GPT-5.6 Sol/Terra/Luna。对于 GPT-5.5/5.4 系列，opencodex 保留
已安装 Codex 目录中更丰富的实时条目，并且仅合成缺失的
条目。捆绑的上游快照仅用于 GPT-5.6，它提供了真实的
每模型身份和元数据，而不是基于旧模板的近似值。

| 路由 | 选择器中的 Id 和目录元数据 |
| --- | --- |
| Codex 登录（账户行禁用） | 裸原生 id，例如 `gpt-5.6-sol`、`gpt-5.6-terra` 和 `gpt-5.6-luna`；通过 `codexAccountMode` 选择 Pool 或 Direct。GPT-5.6 行的目录窗口为 922,000 个 token。 |
| Codex 登录（账户行启用且存在匹配的选择器） | 每对匹配的选择器和受支持的原生模型对应一行 `<selector>/<native-openai-model>`；每行仅使用映射的账户，并且裸原生行从选择器中隐藏。保留原生元数据和上下文窗口。 |
| OpenAI（API 密钥） | 恰好八个命名空间行：`gpt-5.5`、`gpt-5.6`、Sol/Terra/Luna 和三个虚拟 id `*-pro`（上下文 922,000；所有八个的最大输入均为 922,000） |
| OpenRouter | `openrouter/openai/gpt-5.6-sol`、`openrouter/openai/gpt-5.6-terra`、`openrouter/openai/gpt-5.6-luna`（922,000） |
| Cursor | 静态回退包括 `cursor/gpt-5.6-sol`、`cursor/gpt-5.6-terra` 和 `cursor/gpt-5.6-luna`（1,000,000），以及常规/Fast 的 Grok 4.5 和 4.6 行（500,000）。对于 4.6，还有 `xhigh` 可用；哪些行保持可见由账户的实时发现决定。 |
| xAI | 实时发现具有权威性。回退目录包括 `xai/grok-4.6`，默认模型仍为 `xai/grok-4.5`；两者的窗口均为 500,000 个 token。Grok 4.6 支持 `low` / `medium` / `high` / `xhigh`（上游默认值：`high`），而 Grok 4.5 仅支持到 `high`。 |

固定的 GPT-5.6 条目保留了精确的上游阶梯。Sol 和 Terra 提供从
`low` 到 `ultra` 的范围；Luna 的最高级别是 `max`。默认情况下，Sol 为 `low`，Terra 和
Luna 为 `medium`。`ultra` 是客户端选择，用于最大 reasoning 加上主动
委派，并在后端作为 `max` 发送。选择器中存在条目仅表示目录就绪：
连接的账户或 API 密钥仍然必须有权使用该模型。

## 原生和可路由模型开关

仪表板中的 Models 页面为裸原生 id 和 routed provider-id `provider/model` 提供 `disabledModels` 开关。账户限定的 id `<selector>/<native-openai-model>` 也受 `disabledModels` 支持，但仪表板不会列出或切换精确的选择器行；请手动将其添加到配置中：

- Routed provider-id 具有命名空间（`provider/model`）。禁用会从同步的目录和 `/v1/models` 中排除该模型。
- 账户限定的原生 id 形式为 `<selector>/<native-openai-model>`。如果将此类 id 添加到 `disabledModels`，则只会隐藏该选择器的行。
- 裸原生 GPT id 是裸 slug。禁用会隐藏该模型的裸行和所有账户选择器克隆，同时保留目录条目以供后续重新启用。
- 原生行来自受支持的静态集合，因此被禁用的原生模型在仪表板中仍然可见，并且可以重新启用。

可见性遍历在快照更新后执行，管理 API 在此类切换后更新目录并强制使 Codex 模型缓存过期。

## 多代理表面模式

Models 页面上的 v1/base/v2 元素更改了每个 Codex 选择器条目使用的协作表面；有关模式、委派、继承、回退和加密任务行为的权威描述，请参阅 [子代理表面](/guides/sub-agent-surface/)。

## 高级 reasoning 层级

reasoning 层级的可见性独立于 v1/base/v2 表面模式。支持 reasoning 的生成条目声明 `max`，以便子代理的直接 effort 覆盖能够通过验证；当前的生成 routed 条目和较旧的原生 GPT 条目也声明 `ultra`。精确的 GPT-5.6 上游阶梯得以保留，因此 Luna 有 `max`，但没有 `ultra`。

在 wire 级别，路由适配器映射或限制不支持的层级。
对于实际阶梯止步于 `xhigh` 的较旧原生模型，
`nativeEffortClamp` 会将直接选择 `max` 或 `ultra` 转换为 `xhigh`（例如 GPT-5.5）。对于
Sol、Terra 和 Luna，存在真正的 `max` 级别。

## Fast 层级规则

Codex 存储 fast 模式如下：

```toml
service_tier = "fast"

[features]
fast_mode = true
```

但模型目录和运行时层级 id 使用 `priority`。opencodex 保留此
分离。OpenAI 原生透传模型保留 fast 支持；routed 提供商受
能力门控限制 — 仅当提供商声明 `supportsServiceTier: false` 时，`service_tier` 才会被移除（注册表将规范 OpenAI 分类为 `true`，DeepSeek 和 Volcengine Ark 分类为 `false`）；未分类的自定义网关保留调用方的值不变，并且不会获得替换。
因此，在无法执行 fast 选项的地方不会宣传它，而自定义网关可以通过 `true` 显式启用它。

## 子代理选择

Codex 按 `priority` 升序对选择器中可见的目录条目进行排序，并将前五个作为 `spawn_agent` 的模型覆盖进行宣传。仪表板中的 Subagents 页面允许选择并保存最多五个裸原生 id 或 routed provider-id `provider/model`。手动配置的 `subagentModels` 也接受账户限定的 id `<selector>/<native-openai-model>`，但仪表板不提供这些精确 id；保存页面会用仪表板中可用的选项替换列表。opencodex 按所选顺序为其分配较低的目录优先级；当启用账户选择器行时，裸原生选择会扩展为选择器限定行组。其他模型仍然可以通过精确 id 调用。

精选模型列表与仪表板中的 **子代理委派** 选择是分开的。它仅决定 Codex 首先显示哪些覆盖；它本身不选择模型，也不发起委派。

## 远程桌面服务器

在远程服务器模式下，Codex Desktop 会根据其自身的允许模型列表 `available_models` 过滤选择器（当启用远程设置 `use_hidden_models` 时激活）。路由目录条目仍然会被加载并提供 — `model/list` 返回它们，内置 CLI 也会读取它们 — 但 Desktop 渲染器会在渲染前丢弃所有不在此列表中的内容，而此列表仅限于原生模型。opencodex 无法影响此列表；相关的上游错误在 [openai/codex#19694](https://github.com/openai/codex/issues/19694) 中跟踪。

在 Desktop 提供对此列表的控制之前：

- 直接在远程机器上的 `~/.codex/config.toml` 中设置模型，例如 `model = "input/grok-4.5"`。选择器可能显示 `Custom`，但请求仍使用配置的 routed 模型。
- 使用 Codex CLI 或 TUI 代替 Desktop 中的选择器；它们不应用此列表，并正常显示 routed 模型。

## 更新模型状态

如果选择器仍显示过时的条目，请更新目录并重启相关的 Codex 表面：

```bash
ocx sync
```

每当目录的可见性、优先级或元数据发生变化时，opencodex 都会重写 `models_cache.json`，并带有故意过期的缓存包装器，以便 Codex 中的下一次模型更新读取新目录。