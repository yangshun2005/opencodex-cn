---
title: 与 Codex 集成
description: opencodex 如何集成到 Codex 中，同步模型目录，安装 shim 并干净地恢复原始状态。
---

opencodex 通过编辑 Codex 读取的两个实体（其配置 `$CODEX_HOME/config.toml`，默认为 `~/.codex/config.toml`）及其模型目录，强制 Codex 通过代理路由请求。所有编辑都是幂等且可逆的。

代理为 Codex 入口提供了一个“裸”路由 `openai`，支持 Pool（默认）和 Direct 账户模式，以及用于已配置 API 密钥的 `openai-apikey/<model>`。Pool 包含主账户和添加的账户；Direct 仅使用当前调用者或主登录的 bearer。路由不会相互回退。随附的 v1 配置会迁移到 marker 2，并保留 `config.json.pre-openai-tiers-v2.bak` 以便手动回滚。

## 配置注入

`ocx init`、`ocx start` 和 `ocx sync` 会调用注入器。在默认的 loopback 绑定上，它会保留 Codex 内置的 provider id `openai` 并将其指向 opencodex：

```toml
# root keys, before the first table
model_catalog_json = "/absolute/path/to/opencodex-catalog.json"
# Auto-injected by opencodex
openai_base_url = "http://127.0.0.1:10100/v1"

# только если fastMode задан; без него таблица [features] не создаётся
[features]
fast_mode = true
```

注入的 `fast_mode` 遵循三态 `fastMode` 设置：`true` 写入 `fast_mode = true`，`false` 写入 `fast_mode = false`，如果未设置，则现有的 `fast_mode` 保持不变，并且不会添加 `[features]` 表。

代理默认监听 `10100` 端口，并提供 `POST /v1/responses`、`POST /v1/responses/compact`、`POST /v1/images/generations`、`POST /v1/images/edits`、`GET /v1/models`、`GET /healthz` 以及管理接口 `/api/*`。

### 内置图像生成（`image_gen`）

Codex 的内置工具 `image_gen` 不通过 `/v1/responses` 路由——codex-rs 扩展直接向 `{base_url}/images/generations`（如果附加了参考图像，则为 `/images/edits`）发送 POST，使用与聊天相同的 bearer ChatGPT。由于注入的 `base_url` 指向 opencodex，代理会将这些调用中继到上游 OpenAI。

这与 [Image Bridge](/guides/image-bridge/) 是分开的，后者仅在 **Responses** 流程列出托管工具 `image_generation` 且选择的模型是非 OpenAI 模型时激活。单独的 `/images/generations` 调用不会进入此 bridge。

- **单一模式感知的转发候选：** Pool 选择合适的 主账户或添加账户；Direct 使用调用方的 OAuth bearer。配置的模式同样适用于图像请求。
- **基于 API 密钥的 OpenAI 提供商：** 仅在没有转发候选者拥有认证错误时使用。损坏或过期的 Pool 凭据绝不会被单独计费的 API 调用所掩盖。
- **显式自定义提供商：** 将 `images.provider` 设置为具有密钥和适配器 `openai-responses` 的自定义提供商 id，其 endpoint 实现了 OpenAI Images API。显式选择时，失败是硬性的：不会回退到其他付费上游。由 registry 管理的提供商 id 在此不接受；如果您想使用内置的 OpenAI 层级，请省略 `images.provider`。
- **Google Antigravity (CCA) 回退：** 如果未配置任何 OpenAI 转发候选者或密钥提供商，`/v1/images/generations`（但不包括 `/images/edits`）会转到 Antigravity **Cloud Code Assist** endpoint，使用模型 `gemini-3.1-flash-image`。此回退也会在 OpenAI 认证解析失败后启用（例如，ChatGPT 凭据过期或缺失），而不仅仅是在完全没有 OpenAI 候选者的情况下。这需要 `ocx login google-antigravity`；OAuth 令牌仅发送到固定的 CCA registry 主机，而不是配置中的 `baseUrl` 覆盖。响应以 Codex 期望的相同形式 `{created, data:[{b64_json}]}` 返回。
- **以上都不是：** 代理返回可理解的错误，而不是通用的 404。可路由的提供商（Cursor、Gemini、Kiro 等）无法为 `image_generation` 工具提供中继服务；如果您根本不想提供此工具，请通过 `codex features disable image_generation`（在 `config.toml` 中设置 `[features] image_generation = false`）在 Codex 中禁用它。

工具声明仍然随模型的 Responses 请求一起发送。对于基于 API 密钥的 Responses 提供商，opencodex 会将 Codex 的私有命名空间 `image_gen` 降级为对上游安全的别名 `image_gen__<inner-name>`（例如，`image_gen__imagegen`）。当此工作别名替换客户端声明时，opencodex 会删除重复的托管声明 `image_generation`。在 Codex 看到调用之前，代理会将 function call 映射回显式的 `image_gen` 命名空间，并在后续向上游重放历史记录时再次编码原生调用。这样，即使在保留此命名空间或拒绝带点的 function name 的公共兼容上游上，客户端图像生成也保持可调用。ChatGPT 转发模式保持不变，并保留 Responses Lite 的原生形式。

如果您有自己的 OpenAI 兼容网关，请配置一个专用提供商，并仅为独立的 Images 请求选择它：

```json
{
  "providers": {
    "custom-images": {
      "adapter": "openai-responses",
      "baseUrl": "https://gateway.example.com/v1",
      "authMode": "key",
      "apiKey": "${IMAGE_GATEWAY_API_KEY}"
    }
  },
  "images": {
    "provider": "custom-images",
    "timeoutMs": 300000
  }
}
```

自定义 endpoint 必须接受 `POST /v1/images/generations` 和 `/v1/images/edits`，并返回 Codex 期望的 OpenAI Images 响应格式。配置的提供商密钥会在发送上游请求之前替换任何调用者 bearer。

> **注意：** 这仅适用于 Codex 工具 `image_generation`（`/images/generations`）的中继。能够生成图像的 Gemini 模型通过 `google` 适配器（通过 `responseModalities: ["TEXT", "IMAGE"]`）原生地生成内联图像，与此中继无关——请参阅 [适配器](/reference/adapters/#google)。

如果 `hostname` 不是 loopback，Codex 必须发送生成的 API 认证头。因此，注入器使用专用提供商：

```toml
# root keys
model_provider = "opencodex"
model_catalog_json = "/absolute/path/to/opencodex-catalog.json"

# appended at the end of the file
# Auto-injected by opencodex
[model_providers.opencodex]
name = "OpenCodex Proxy"
base_url = "http://your-host:10100/v1"
wire_api = "responses"
requires_openai_auth = true
env_http_headers = { "x-opencodex-api-key" = "OPENCODEX_API_AUTH_TOKEN" }
# supports_websockets = true   # only when config.websockets is true
```

当路由由 OpenCodex 管理时，两种模式都会写入 `$CODEX_HOME/opencodex.config.toml` 作为参考/回退配置。在 loopback 上，它包含 root key，如果自动注入被移除，可以手动合并回去；在非 loopback 上，则包含专用提供商的形式。外部提供商模式不会触及此配置文件。

:::caution
像 `openai_base_url`、`model_provider` 和 `model_catalog_json` 这样的 root key **必须**位于第一个 `[table]` 标题之前。注入器保证此放置，删除自身过时或重复的副本，并且永远不会覆盖用户拥有的 root `openai_base_url`；如果此类 key 已存在，sync 会更新目录，但会报告路由未被注入。
:::

## 共享模型目录

Codex CLI、TUI、App 和 SDK 读取相同的 Codex home。opencodex 从 `CODEX_HOME` 确定此目录，如果未设置，则使用 `~/.codex`，并管理文件：

```text
$CODEX_HOME/config.toml
$CODEX_HOME/opencodex.config.toml
$CODEX_HOME/opencodex-catalog.json
$CODEX_HOME/models_cache.json
```

在 WSL 中，如果未设置 `CODEX_HOME` 且 Linux 文件 `~/.codex/config.toml` 不存在，opencodex 会额外检查 `/mnt/c/Users/*/.codex/config.toml` 中是否存在唯一的 Windows 主目录 Codex Desktop。如果恰好存在一个这样的候选者，则使用其目录，以便 WSL 中的 app-server 模式和 Windows Codex Desktop 共享相同的配置和认证文件。要覆盖此检测，请显式设置 `CODEX_HOME`。

在 Windows 上，Orca shell 可能同时为捆绑的 Orca runtime-home 设置 `CODEX_HOME` 和 `ORCA_CODEX_HOME`，而 ChatGPT/Codex 应用程序仍然读取 `%USERPROFILE%\\.codex`。`ocx status` 和 `ocx doctor` 会专门警告此不匹配，并打印掩码的目标路径。如果后台服务是从此类 Orca shell 安装的，请先从原始 shell 中卸载它，然后将 `CODEX_HOME` 重定向到应用程序 home，移除 `ORCA_CODEX_HOME`，重复 sync/restore，然后重新安装服务。

在专用提供商模式下，`requires_openai_auth = true` 使 App/TUI 的账户门控接口与原生 Codex 保持一致。opencodex 还通过 WebSocket 提供 `/v1/responses`。专用提供商仅在 `"websockets": true` 时声明 `supports_websockets = true`；在 loopback 上，Codex 的内置提供商可能首先尝试 WebSocket，如果代理被禁用，将响应 `426`，之后 Codex 会回退到 HTTP/SSE。

## 线程身份和历史记录

默认的 loopback 形式保留新线程标记为 Codex 的原生提供商 `openai`，因此常规的恢复历史记录不需要任何重新映射。在首次 sync 时，它还会将标记为旧版 opencodex 构建的线程移回 `openai`。在专用的非 loopback 提供商模式下，历史记录在运行时会镜像到 `opencodex` 提供商下，并在退出时恢复保存的元数据。如果您不想改动历史记录，请设置 `syncResumeHistory: false`。

## 模型目录同步

Codex 显示来自磁盘目录（默认为 `$CODEX_HOME/opencodex-catalog.json`）的模型。在启动时和 `ocx sync` 时，opencodex：

1. **创建备份** 原始目录一次，位于 `~/.opencodex/catalog-backup.json`（以便“功能”编辑可逆）。
2. **获取** 合适提供商的实时模型目录（缓存约 5 分钟；出错时使用最后成功的列表，然后是配置的 `models[]`）。转发认证没有模型 endpoint，而 Cursor 使用其自己的 RPC `GetUsableModels`，而不是 `/models`。
3. **合并** 可路由模型作为命名空间条目（`provider/model`），从原生 Codex 目录模板克隆而来，以便严格的 Codex 解析器接受它们。
4. **过滤** `config.disabledModels` 和提供商的任何非空 allowlist `selectedModels`。
5. **重新排序** 条目，使特色模型排在前面（见下文），然后将合并后的目录写回。

对于可路由的目录条目，GPT-5 的身份也会被重写为上游模型的真实名称。推理控制取自提供商和模型元数据，遵循 Codex 的 `low | medium | high | xhigh | max | ultra` 等级；不支持的值会在请求上游提供商之前进行映射或限制。

### 可路由模型的本地工具

非原生的可路由条目使用 `tool_mode: "code_mode_only"`。这允许 Codex 提供官方的 `exec` 入口点和嵌套的 MCP 工具，包括 Browser 和 Computer Use，而 opencodex 仅路由常规的模型 function call。工具执行、权限和确认保留在 Codex 中；opencodex 不为浏览器或桌面管理实现第二个执行器。

对于不接受 Codex 自定义工具语法 `exec` 的 key-auth Responses 提供商，opencodex 会将声明和历史记录编码为上游的 function tool，然后在传递给 Codex 之前将流式 function call 生命周期恢复为 `custom_tool_call`。原生的 OpenAI 转发路由和支持的自定义工具 `apply_patch` 保持不变。

所选提供商必须支持 function/tool calling。不支持工具调用的纯文本提供商无法使用 `exec`、Browser 或 Computer Use。原生的 OpenAI 条目保持其上游工具模式不变。

在 `ocx sync` 更改这些元数据后，请重启 Codex App 并打开新任务。现有的 app-server 进程和任务可能会保留启动时加载的目录和工具计划。

### 自定义模型显示名称

自定义模型可以有一个人类可读的**显示名称**，它覆盖 Codex 选择器中的标签，而不会改变路由本身。显示名称仅显示在目录条目的 `display_name` 字段中——路由 slug（`<provider>/<model>`）、别名解析顺序、提供商以及原生 OpenAI 模型的营销名称保持不变。

可以从 CLI 添加显示名称（如果代理正在运行，目录会立即同步）：

```bash
ocx models add deepseek deepseek-v4 --display-name "DeepSeek V4" --context-window 128000
```

远程 Codex 客户端可以通过管理 API（使用与其他 `/api/*` 路由相同的 admission token）获取相同的生成目录：

```bash
dest="${CODEX_HOME:-$HOME/.codex}/opencodex-catalog.json"
tmp="$(mktemp "${dest}.XXXXXX")"
curl -fsS -H "x-opencodex-api-key: $OPENCODEX_ADMIN_AUTH_TOKEN" \
  "https://proxy.example.com/api/catalog" > "$tmp" \
  && mv "$tmp" "$dest"
ocx sync-cache
```

响应是原始的 `opencodex-catalog.json` 文档（不包含提供商凭据）。如果存在 `x-opencodex-codex-version` 头，它会报告服务器上 Codex 运行时的版本，以便客户端注意到版本偏差。

显示名称也可以通过管理 API（`POST /api/custom-models`、`PUT /api/custom-models/<id>` 带有 `displayName` 字段）和 Web 仪表板设置或编辑。禁止使用 `/` 字符，因为它会与 routed-slug 分隔符冲突。

显示名称**仅用于显示，并且对重新生成具有弹性**。每次 `ocx sync` 和每次目录更新都会从 `config.json`（包括 `customModels`）重新生成可路由条目，因此配置的名称会再次应用，不会“漂移”回 routed slug。托管服务也会在代理绑定后不久尝试执行此 sync。如果启动时的 best-effort sync 失败（例如在离线登录期间），则会保留先前的目录，下一次成功的 `ocx sync` 将再次应用配置的名称。真正的上游原生名称（例如，`gpt-5.6-sol` → "GPT-5.6-Sol"）来自固定的上游快照，永远不会被用户自定义的显示名称覆盖。

### 外部提供商管理器

如果 `config.toml` 已经选择了 `openai` 或 `opencodex` 以外的提供商，OpenCodex 会保持文件不变，并跳过写入 profile、更新 catalog/cache 以及立即和后台的 Codex 历史迁移。管理自定义提供商的工具通常会用其 provider id 标记现有会话；替换活动 id 可能导致工作会话从 Codex 的历史视图中消失。对于通过旧版 root profile 选择的外部提供商，也适用同样的保护。

请仅让一个工具成为 Codex 提供商配置的所有者。如果您想在现有提供商管理器后面使用 OpenCodex，请将该提供商指向 `http://127.0.0.1:10100/v1`，使用 passthrough Responses（在 Codex TOML 中设置 `wire_api = "responses"`），而不是转换为 Chat Completions。当启用代理 API 认证时，请同时传递来自 `OPENCODEX_API_AUTH_TOKEN` 的 `x-opencodex-api-key`，即与上面的非 loopback 提供商形式完全相同。要再次让 OpenCodex 自行注入路由，请先将 Codex 恢复到内置提供商 `openai`，并删除任何用户拥有的 root `openai_base_url`，然后再次运行 `ocx start`。

### 目录故障排除

如果模型没有出现在 Codex 中，或者目录顺序/可见性看起来不正确，请按顺序检查：

1. **提供商的 `selectedModels`** —— 非空 allowlist 仅向 Codex 显示这些 id；空或缺失的列表显示所有检测到的模型。不在 allowlist 中的 id 永远不会进入目录。
2. **`disabledModels`**（顶层）—— 从目录和 `/v1/models` 中隐藏模型，并为裸的原生 GPT-slug 设置 `visibility: "hide"`。
3. **`liveModels: false` 和空的 `models`** —— 如果实时发现被禁用且 `models` 为空或缺失，opencodex 不会显示该提供商的任何可路由模型。
4. **Cursor `GetUsableModels`** —— Cursor 适配器通过 protobuf RPC `GetUsableModels` 获取模型，而不是通过 `/models`，因此 Cursor 端的更改可能会独立于其他提供商改变可见的 id。
5. **缓存和 `ocx sync`** —— 实时目录缓存约五分钟（`modelCacheTtlMs`，默认为 `300000`）。运行 `ocx sync` 以强制刷新列表并立即重写目录。
6. **正在运行的 Codex `app-server`** —— 如果长时间运行的 Codex `app-server`（Desktop / CLI 后台主机）在内存