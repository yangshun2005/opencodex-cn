---
title: Codex 集成
description: opencodex 如何将自身注入 Codex、同步模型目录、安装 shim，以及如何干净地还原。
---

opencodex 通过编辑 Codex 读取的两项内容（配置 (`$CODEX_HOME/config.toml`，默认 `~/.codex/config.toml`) 及其模型目录）来创建经由代理的 Codex 路由。所有编辑都是幂等的，并且可以撤销。

代理在池（默认）和直连账户模式下，暴露一个裸的 `openai` Codex 登录路由，以及针对已配置 API 密钥的 `openai-apikey/<model>` 路由。池包含主账户和附加账户。直连模式仅使用调用者/主 Bearer。路由之间不会相互回退。随附的 v1 配置会迁移到标记 2，并保存 `config.json.pre-openai-tiers-v2.bak` 以供手动恢复。

## 配置注入

`ocx init`、`ocx start` 和 `ocx sync` 会调用注入器。在默认的回环绑定下，它会保留 Codex 内置的 `openai` 提供商 ID，并将该提供商指向 opencodex。

```toml
# 根键，位于第一个表之前
model_catalog_json = "/absolute/path/to/opencodex-catalog.json"
# 由 opencodex 自动注入
openai_base_url = "http://127.0.0.1:10100/v1"

# 仅在设置了 fastMode 时。如果未设置，则不会创建 [features]
[features]
fast_mode = true
```

注入的 `fast_mode` 遵循三态 `fastMode` 设置。`true` 写入 `fast_mode = true`，`false` 写入 `fast_mode = false`，如果未设置，则保持现有的 `fast_mode` 不变，并且不添加 `[features]` 表。

代理默认监听端口 `10100`，并提供 `POST /v1/responses`、`POST /v1/responses/compact`、`POST /v1/images/generations`、`POST /v1/images/edits`、`GET /v1/models`、`GET /healthz` 以及 `/api/*` 管理接口。

### 内置图像生成 (`image_gen`)

Codex 内置的 `image_gen` 工具不经过 `/v1/responses`。codex-rs 扩展使用与聊天相同的 ChatGPT Bearer 认证，直接向 `{base_url}/images/generations`（或附加了参考图像时的 `/images/edits`）发送 POST 请求。注入的 `base_url` 指向 opencodex，因此代理会将这些调用中继到 OpenAI 上游。

这不同于 [图像桥接](/guides/image-bridge/)，后者仅在选择了非 OpenAI 模型且 **Responses** 轮次中列出了托管的 `image_generation` 工具时才会激活。独立的 `/images/generations` 调用不会进入该桥接。

- **单一模式转发候选：** 池会选择一个合格的 主/附加 账户。直连模式使用调用者的 OAuth Bearer。配置的模式会一致地应用于图像请求。
- **OpenAI API 密钥提供商：** 仅在转发候选者没有认证所有权时使用。失败的、损坏/过期的池凭据不会隐藏在单独计费的 API 使用量背后。
- **显式自定义提供商：** 将 `images.provider` 设置为自定义 API 密钥的 ID，用于 `openai-responses` 提供商。其端点实现 OpenAI Images API。显式选择会直接失败，不会回退到另一个付费上游。注册表中管理的提供商 ID 在此处不被接受。要使用内置的 OpenAI 层，请省略 `images.provider`。
- **Google Antigravity (CCA) 回退：** 如果既未配置 OpenAI 转发候选，也未配置带密钥的提供商，则 `/v1/images/generations`（而非 `/images/edits`）会使用 `gemini-3.1-flash-image` 模型回退到 Antigravity **Cloud Code Assist** 端点。回退不仅在未配置 OpenAI 候选时触发，也会在 OpenAI 认证解析失败后（例如 ChatGPT 凭据过期或缺失）触发。这需要 `ocx login google-antigravity`。OAuth 令牌仅发送到固定的 CCA 注册表主机，不会发送到配置级别的 `baseUrl` 覆盖地址。响应以 Codex 期望的相同 `{created, data:[{b64_json}]}` 形状返回。
- **两者皆非：** 代理返回明确的错误，而不是通用的 404。路由到的提供商（如 Cursor、Gemini、Kiro 等）不能充当 `image_generation` 工具中继。如果您根本不想提供此工具，请在 Codex 中使用 `codex features disable image_generation`（在 `config.toml` 中为 `[features] image_generation = false`）禁用它。

工具声明仍会随模型的响应请求一起发送。对于 API 密钥响应提供商，opencodex 会将 Codex 私有的 `image_gen` 命名空间降级为上游安全的 `image_gen__<inner-name>` 别名（例如 `image_gen__imagegen`）。当可用的别名替换客户端声明时，opencodex 会删除重复的托管 `image_generation` 声明。在 Codex 识别函数调用之前，它会将函数调用映射到显式的 `image_gen` 命名空间，并在后续历史记录在上游重放时，将原生调用重新编码。这使得客户端侧图像生成可以在保留命名空间或拒绝带点函数名的公共兼容上游上调用。ChatGPT 转发模式保持不变，保留原生 Responses Lite 形状。

对于 OpenAI 兼容的自定义网关，请配置专用提供商，并仅将其用于独立的图像请求。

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

自定义端点必须接受 `POST /v1/images/generations` 和 `/v1/images/edits`，并返回 Codex 期望的 OpenAI Images 响应形状。提供商的配置密钥会在上游请求之前替换调用者的 Bearer。

> **注意：** 这仅指 Codex `image_generation` 工具（`/images/generations` 中继）。
> 支持图像功能的 Gemini 模型通过 `google` 适配器原生生成内联图像
> （通过 `responseModalities: ["TEXT", "IMAGE"]`），与此中继无关 — 请参阅
> [适配器](/reference/adapters/#google)。

对于非回环 `hostname`，Codex 需要发送生成的 API 认证头。因此，注入器会改用专用提供商。

```toml
# 根键
model_provider = "opencodex"
model_catalog_json = "/absolute/path/to/opencodex-catalog.json"

# 附加到文件末尾
# 由 opencodex 自动注入
[model_providers.opencodex]
name = "OpenCodex Proxy"
base_url = "http://your-host:10100/v1"
wire_api = "responses"
requires_openai_auth = true
env_http_headers = { "x-opencodex-api-key" = "OPENCODEX_API_AUTH_TOKEN" }
# supports_websockets = true   # 仅当 config.websockets 为 true 时
```

当 OpenCodex 拥有路由时，两种模式都会写入 `$CODEX_HOME/opencodex.config.toml` 作为参考/回退配置。在回环模式下，它包含根键，如果自动注入被移除，可以手动合并。在非回环模式下，它包含专用提供商表单。在外部提供商模式下，此配置文件不会被修改。

:::caution
`openai_base_url`、`model_provider`、`model_catalog_json` 等根键**必须**位于第一个 `[table]` 头之前。注入器保证此放置，删除其自身的旧/重复副本，并且永远不会覆盖用户拥有的根 `openai_base_url`。如果存在，sync 会更新目录，但会报告未注入路由。
:::

## 共享模型目录

Codex CLI、TUI、App、SDK 都读取相同的 Codex 主目录。opencodex 从 `CODEX_HOME` 解析该目录并回退到 `~/.codex`，并管理以下内容：

```text
$CODEX_HOME/config.toml
$CODEX_HOME/opencodex.config.toml
$CODEX_HOME/opencodex-catalog.json
$CODEX_HOME/models_cache.json
```

在 WSL 中，如果未设置 `CODEX_HOME` 且 Linux `~/.codex/config.toml` 不存在，opencodex 还会检查 `/mnt/c/Users/*/.codex/config.toml` 中的单个 Windows Codex 桌面主目录。如果只存在一个候选，则使用该目录，因此 WSL 应用服务器模式和 Windows Codex 桌面共享相同的配置和认证文件。要覆盖此检测，请显式设置 `CODEX_HOME`。

在 Windows 上，ChatGPT/Codex 应用读取 `%USERPROFILE%\\.codex`，而 Orca 外壳可能将 `CODEX_HOME` 和 `ORCA_CODEX_HOME` 都设置为 Orca 捆绑的运行时主目录。`ocx status` 和 `ocx doctor` 会对此确切的不匹配发出警告，并输出被编辑的目标路径。如果后台服务是从 Orca 外壳安装的，请先从原始外壳卸载，然后将 `CODEX_HOME` 设置为应用主目录，取消设置 `ORCA_CODEX_HOME`，重新运行同步/恢复，然后重新安装服务。

在专用提供商模式下，`requires_openai_auth = true` 使 Codex App/TUI 账户门控界面与原生 Codex 匹配。opencodex 也通过 WebSocket 提供 `/v1/responses`。专用提供商仅在 `"websockets": true` 时通告 `supports_websockets = true`。在回环模式下，Codex 的内置提供商首先尝试 WebSocket，当代理被禁用时返回 `426`，因此 Codex 会回退到 HTTP/SSE。

## 线程身份与历史

默认的回环形式保留了使用 Codex 原生 `openai` 提供商标记的新线程，因此正常的恢复历史不需要重新映射。在首次同步时，旧 opencodex 构建标记的线程也会迁移到 `openai`。在非回环专用提供商模式下，历史记录在活动期间会在 `opencodex` 提供商下镜像，并在退出时恢复备份的元数据。设置 `syncResumeHistory: false` 以不保留历史记录。

## 模型目录同步

Codex 显示来自磁盘上目录（默认为 `$CODEX_HOME/opencodex-catalog.json`）的模型。在启动时以及 `ocx sync` 时，opencodex：

1. **将原始目录备份到 `~/.opencodex/catalog-backup.json` 一次**（因此该功能是可逆的）。
2. **获取目标提供商的实时模型目录**（缓存最多 5 分钟，回退到最后一个成功的目录列表，并设置 `models[]`）。转发认证没有模型端点，Cursor 使用 `GetUsableModels` RPC 而不是 `/models`。
3. **合并** 将路由模型作为命名空间条目（`provider/model`）从原生 Codex 目录模板中克隆出来，以便 Codex 的严格解析器接受它们。
4. **过滤** 根据 `config.disabledModels` 和每个提供商的非空 `selectedModels` 白名单进行过滤。
5. **重新排序** 将精选模型排在前面（见下文），然后将合并后的目录写回。

根据提供商和模型元数据，使用 Codex 的 `low | medium | high | xhigh | max | ultra` 阶段，上游不支持的值会在请求发送前映射或降低到支持范围。

### 路由的本地工具

非原生的路由目录条目使用 `tool_mode: "code_mode_only"`。这允许 Codex 暴露官方的 `exec` 入口点以及嵌套的 MCP 工具，包括 Browser 和 Computer Use。opencodex 仅路由模型的常规函数调用。工具执行、权限、确认都保留在 Codex 内部，opencodex 不实现单独的浏览器或桌面操作执行器。

对于不接受 Codex 的 `exec` 自定义工具语法的 key-auth Responses 提供商，opencodex 会将声明和历史记录编码为上游的函数工具，并在将流式函数调用生命周期返回给 Codex 之前，将其恢复为 `custom_tool_call`。原生 OpenAI 的转发路由和兼容的 `apply_patch` 自定义工具保持不变。

所选提供商必须支持函数/工具调用。不支持工具调用的纯文本提供商无法使用 `exec`、Browser、Computer Use。原生 OpenAI 条目保持其上游工具模式不变。

使用 `ocx sync` 更改此元数据后，请重启 Codex App 并打开新任务。现有的 app-server 进程和任务可能保留启动时加载的目录和工具计划。

### 自定义模型的显示名称

自定义模型可以具有人类可读的 **显示名称**，覆盖 Codex 在模型选择器中显示的标签，而无需更改模型的任何路由方式。显示名称仅映射到目录条目的 `display_name` 字段。路由片段（`<provider>/<model>`）、别名冲突顺序、提供商以及原生 OpenAI 营销名称均保持不变。

从 CLI 添加显示名称（代理在活动时会立即同步目录）。

```bash
ocx models add deepseek deepseek-v4 --display-name "DeepSeek V4" --context-window 128000
```

远程 Codex 客户端可以通过管理 API 获取相同的生成目录（使用与其他 `/api/*` 路由相同的准入令牌）。

```bash
dest="${CODEX_HOME:-$HOME/.codex}/opencodex-catalog.json"
tmp="$(mktemp "${dest}.XXXXXX")"
curl -fsS -H "x-opencodex-api-key: $OPENCODEX_ADMIN_AUTH_TOKEN" \
  "https://proxy.example.com/api/catalog" > "$tmp" \
  && mv "$tmp" "$dest"
ocx sync-cache
```

响应是原始的 `opencodex-catalog.json` 文档（不含提供商凭据）。如果可用，`x-opencodex-codex-version` 头会报告服务器上的 Codex 运行时版本，以便客户端识别版本偏差。

也可以通过管理 API（`POST /api/custom-models`、`PUT /api/custom-models/<id>` 和 `displayName` 字符串）以及 Web 仪表板进行设置或编辑。`/` 会被拒绝，因为它可能与已接线的片段分隔符冲突。

显示名称**仅用于显示，并且在重新生成时保持稳定**。每次 `ocx sync` 和目录更新时，都会从 `config.json`（包含 `customModels`）重新获取路由条目，因此配置的名称会重新应用，而不是回退到路由片段。托管服务的重启也会在代理绑定后立即尝试此同步。如果尽力而为的启动同步失败（例如在离线登录期间），则会保留先前持久化的目录，下一次成功的 `ocx sync` 会重新应用配置的名称。真实的上游原生名称（例如 `gpt-5.6-sol` → "GPT-5.6-Sol"）取自固定的上游快照，不会被自定义显示名称覆盖。

### 外部提供商管理器

如果 `config.toml` 已经选择了 `openai` 或 `opencodex` 以外的提供商，OpenCodex 会保持文件不变，并跳过配置文件写入、目录/缓存更新以及即时和后台的 Codex 历史迁移。管理自定义提供商的工具通常会用其提供商 ID 标记现有会话。替换活动 ID 可能会导致这些完整的会话从 Codex 的历史视图中消失。同样的保护也适用于由旧版根配置文件选择的外部提供商。

保持一个工具作为 Codex 提供商设置的所有者。要在现有提供商管理器后面使用 OpenCodex，请将该提供商指向 `http://127.0.0.1:10100/v1`，并使用响应直通（在 Codex TOML 中为 `wire_api = "responses"`），而不是聊天补全转换。如果启用了代理 API 认证，请同时传递来自 `OPENCODEX_API_AUTH_TOKEN` 的 `x-opencodex-api-key`，与上述非回环提供商表单匹配。要让 OpenCodex 直接注入路由，请先将 Codex 恢复到内置的 `openai` 提供商，删除用户拥有的根 `openai_base_url`，然后重新运行 `ocx start`。

### 目录故障排除

如果模型不在 Codex 中，或者目录顺序/显示不正确，请按以下顺序检查。

1. 提供商的 **`selectedModels`** — 非空的允许列表仅向 Codex 公开这些 ID。为空或省略则公开所有检测到的模型。不在白名单中的 ID 不会到达目录。
2. **`disabledModels`**（顶级）— 从目录和 `/v1/models` 中隐藏模型，并将裸的原生 GPT 片段反转为 `visibility: "hide"`。
3. **`liveModels: false` 和空的 `models`** — 如果实时检测关闭且 `models` 为空或省略，opencodex 不会公开该提供商的路由模型。
4. **Cursor `GetUsableModels`** — Cursor 适配器通过其 protobuf 检测模型，而不是 `/models` 的 `GetUsableModels` RPC，因此 Cursor 侧的变化可能会独立于其他提供商改变可见的 ID。
5. **缓存和 `ocx sync`** - 实时目录缓存约 5 分钟（`modelCacheTtlMs`，默认 `300000`）。运行 `ocx sync` 强制新获取并立即重写目录。
6. **Codex `app-server` 运行** - 对于长时间运行的 Codex `app-server`（桌面/CLI 后台主机），仅重写磁盘上的目录是不够的，它会将先前的列表保留在内存中。`ocx sync` 和 `ocx sync-cache` 在检测到这些进程时会发出警告。使用 `ocx sync --restart-codex` 重启它们（或自行停止匹配的 `app-server` 进程），并在 Codex 中重新创建它们以查看新列表。