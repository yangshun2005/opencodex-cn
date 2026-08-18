---
title: 管理 API
description: opencodex 控制平面的认证、错误和端点参考。
---

管理 API 是 opencodex 的控制平面。位于 `http://localhost:10100` 的仪表盘只是其客户端之一；用于提供者、模型、组合、账户、设置、诊断和生命周期的无头 `ocx` 命令也使用它。API 仅在代理运行时可用。

如需交互式操作，请使用 [Web 仪表盘](/guides/web-dashboard/)，而本参考文档适用于构建自动化时使用。最终，持久值遵循[配置](/reference/configuration/)。

## 认证模型

管理 API 拥有自己的管理员凭据，独立于数据平面的 API 密钥。opencodex 启动时按以下顺序解析它：

1. 如果设置了环境变量，则使用 `OPENCODEX_ADMIN_AUTH_TOKEN`。
2. 在加固的密钥文件中生成的 `ocx_admin_*` 令牌。

仅当目录和文件确认已获得加固权限或 ACL 后，才会接受文件中的令牌。如果无法保证这一点，管理认证将关闭，API 返回 503，直到您设置环境令牌或修复文件状态。

通过以下任一形式传递管理员令牌：

```http
X-OpenCodex-API-Key: <admin-token>
```

```http
Authorization: Bearer <admin-token>
```

:::caution
管理员令牌必须与任何数据平面凭据不同。启动时会拒绝与代理准入密钥冲突的管理凭据。请勿将管理员令牌写入 Codex、Claude Code 或任何其他模型客户端；它有权对控制平面进行变更。
:::

### 仪表盘的 Loopback 会话

在 loopback 绑定上，仪表盘引导程序可以获取短期凭据 `ocx_session_*`。每个此类会话持续五分钟，并绑定到仪表盘的确切来源。安全请求必须与此来源匹配。对于不安全方法，浏览器还必须传递该会话的 `Origin` 和 CSRF 令牌。

每当数据平面需要认证时（包括在远程绑定上），此类会话的发放都会被禁用。远程操作员必须使用原始管理员令牌进行认证；不会发放 loopback 风格的 GUI 会话。

## 常见错误

以下所有端点都继承这些边界错误。“特殊错误”列仅列出额外的路由特定变体，此表不重复。

| 状态 | 类型或代码 | 含义 |
| --- | --- | --- |
| 401 | `opencodex admin token required` | 管理员令牌或 GUI 会话缺失、无效、过期、来源不匹配或缺少 CSRF 确认 |
| 403 | `cross-origin request blocked` | 请求来源不在管理 API 允许列表中 |
| 404 | `not_found` | 没有管理路由与方法和路径匹配 |
| 413 | `request body too large` | POST、PUT 或 PATCH 请求体超过管理 API 的 2 MiB 限制 |
| 503 | `management API unavailable` | 管理员凭据初始化不可用或加固未完成 |
| 503 | `oauth_mutation_busy` | 另一个写入者正在变更 OAuth 凭据；响应包含 `Retry-After: 1` |
| 503 | `catalog_busy` | 目录构建已达到并发限制；响应包含 `Retry-After: 1` |

## 端点矩阵

### 代理和客户端设置

| 方法与路径 | 用途 | 特殊错误 |
| --- | --- | --- |
| `GET, PUT /api/v2` | 读取或修改原生多代理 v2 模式和线程设置 | 400 无效设置；502 转换或持久化失败 |
| `GET, PUT /api/injection-model` | 读取或设置注入的子代理模型、工作量、提示和指导设置 | 400 无效模型、工作量或请求体 |
| `GET, PUT /api/effort-caps` | 读取或设置全局和子代理的推理工作量上限 | 400 无效阶梯值 |
| `GET, PUT /api/subagent-models` | 读取或排序向子代理宣传的模型 | 400 无效列表或超过五个模型 |
| `GET, PUT /api/subagent-model-fallback` | 读取或设置有序的回退链和轮询间隔 | 400 无效列表或轮询间隔 |
| `GET /api/grok` | 读取受管 Grok 配置的状态和候选模型 | 400 状态读取失败 |
| `PUT /api/grok/selection` | 保存排除的 Grok 模型列表 | 400 无效或过大的选择 |
| `POST /api/grok/apply` | 通过受管同步应用保存的 Grok 配置 | 409 `grok_apply_busy`；400/500 应用失败 |
| `GET, PUT /api/claude-desktop` | 读取或保存 Claude Desktop 的路由/原生配置文件 | 400 无效或不可用的分配 |
| `POST /api/claude-desktop/apply` | 将保存的配置文件写入受管的 Claude Desktop 配置 | 400/500 写入失败 |
| `GET /api/claude-desktop/status` | 检查已保存与已应用配置文件的一致性以及 Desktop 的健康状况 | 400 状态读取失败 |
| `GET, PUT /api/claude-code` | 读取或更新 Claude Code 的网关、认证模式、模型映射、上下文、代理和 sidecar 设置 | 400 无效字段或结构 |

关于模型列表原则和加密工作线程任务行为，请参阅[子代理界面](/guides/sub-agent-surface/)。

### 组合

| 方法与路径 | 用途 | 特殊错误 |
| --- | --- | --- |
| `GET /api/combos` | 显示规范化组合及其公共模型 ID 的列表 | 目录构建可能返回 `catalog_busy` |
| `PUT /api/combos` | 创建、替换或重命名一个组合 | 400 无效 ID、目标、配置、重命名或普通冲突；409 Codex 账户的命名空间冲突 |
| `DELETE /api/combos?id=...` | 删除一个组合并清除其选择/冷却状态 | 400 缺少 ID；404 未知组合 |

关于目标策略、冷却、别名和路由失败，请参阅[组合](/guides/combos/)。

### 配置、启动、同步和更新

| 方法与路径 | 用途 | 特殊错误 |
| --- | --- | --- |
| `GET /api/config` | 返回适合管理 API 的编辑后配置 DTO | — |
| `PUT /api/config` | 禁用防止完全替换配置的保护 | 405；请改用窄端点 |
| `GET, PUT /api/settings` | 读取运行时/启动设置或更新自动启动、流模式、预算应用自有内存和 `codexAccountPickerEnabled` | 400 无效、非对象或空更新 |
| `GET /api/startup-health` | 读取服务/shim 的缓存启动健康状况 | — |
| `POST /api/startup-action` | 设置或修复服务或 Codex shim | 400 无效操作；500 操作失败 |
| `GET, POST /api/windows-tray` | 读取 Windows 托盘状态或设置/启动/停止/删除它 | 400 不支持的平台/操作；500 操作失败 |
| `GET /api/diagnostics/project-config` | 读取缓存的项目配置警告 | — |
| `POST /api/sync` | 将当前模型目录同步到 Codex | 500 同步失败 |
| `GET /api/update/check` | 检查 `latest` 或 `preview` 更新通道 | 400 无效标签 |
| `POST /api/update/run` | 运行更新任务，可选地随后重启 | 400 无效请求体；任务特定冲突/错误状态 |
| `GET /api/update/status` | 按 ID 轮询更新任务 | 404 未知任务 |
| `GET, PUT /api/sidecar-settings` | 读取或更新 web-search 和 vision sidecar 的模型/后端设置 | 400 无效结构、后端或限制 |
| `GET, PUT /api/shadow-call-settings` | 读取或更新影子调用拦截设置 | 400 无效结构或值 |

### 日志、使用情况和存储

| 方法与路径 | 用途 | 特殊错误 |
| --- | --- | --- |
| `GET /api/logs` | 查询过滤后的内存请求日志 | — |
| `GET, PUT /api/debug` | 读取调试标志；设置、清除或重置捕获类别 | 400 无效或空更新 |
| `GET /api/debug/logs` | 读取有限数量的提供者/调试日志记录 | — |
| `GET /api/debug/usage-logs` | 读取有限数量的使用情况调试记录 | — |
| `GET /api/debug/injection-logs` | 读取有限数量的指导注入调试记录 | — |
| `GET /api/claude/inbound-debug` | 读取 Claude 入站调试的状态和记录 | — |
| `GET /api/usage` | 按范围和客户端界面汇总使用情况 | 存储读取失败时返回包含 `error: "read_failed"` 的摘要 |
| `GET /api/storage` | 按存储桶扫描 Codex 存储使用情况 | 扫描错误时返回包含 `error: "scan_failed"` 的负载 |
| `POST /api/storage/cleanup/preview` | 预览清理归档会话并返回绑定摘要 | 400 `invalid_json` 或 `invalid_percent` |
| `POST /api/storage/cleanup` | 将预览的归档集放入隔离区或永久删除 | 400 无效输入；409 过期/忙碌/被引用状态；500 文件系统/数据库故障 |
| `GET /api/storage/trash` | 列出清理隔离记录 | 500 `trash_list_failed` |
| `POST /api/storage/trash/restore` | 恢复一条隔离记录 | 400 无效 ID；404 缺少隔离记录；409 忙碌/目标冲突；500 恢复失败 |
| `GET /api/storage/trash/restore/test-stream` | 测试恢复流钩子 | 404 `not_available`，当测试钩子被禁用时 |
| `GET, PUT /api/storage/cleanup-policy` | 读取或更新计划的清理策略和任务状态 | 400 无效策略 |
| `POST /api/storage/cleanup-policy/run` | 运行手动清理策略任务 | 409 `already_running`；500 `cleanup_failed` |
| `GET /api/storage/cleanup-policy/test-stream` | 测试策略流钩子 | 404 `not_found`，当不可用时 |

:::caution
存储清理端点可能会移动或永久删除归档的会话数据。始终先执行预览并提交返回的摘要。如果可能需要恢复，请优先使用隔离区。
:::

### 模型和目录

| 方法与路径 | 用途 | 特殊错误 |
| --- | --- | --- |
| `GET /api/catalog` | 返回已安装的 Codex 目录文档 | 404 目录未找到 |
| `GET /api/models` | 返回用于仪表盘和 CLI 的模型行 | `catalog_busy`，当构建过载时 |
| `GET /api/client-config?client=...` | 为任何支持的文件集成构建只读客户端配置 | 400 不支持的客户端；503 目录不可用 |
| `PUT /api/disabled-models` | 完全替换全局禁用模型列表 | 400 无效 JSON |
| `PUT /api/model-visibility` | 原子地更改提供者或模型级别的可见性 | 400 无效提供者、范围、目标或请求体 |
| `GET, POST /api/custom-models` | 显示自定义模型列表或添加一个 | 400 无效字段；404 提供者缺失；409 重复模型 |
| `PUT, DELETE /api/custom-models/{id}` | 修改或删除一个自定义模型 | 400 无效 ID/字段；404 未找到；409 重复模型 |
| `GET, PUT /api/selected-models` | 读取提供者的允许列表和可用性或替换一个允许列表 | 400 缺少提供者/请求体；404 未知提供者 |

### OAuth 账户、提供者密钥和数据平面密钥

| 方法与路径 | 用途 | 特殊错误 |
| --- | --- | --- |
| `GET /api/oauth/providers` | 显示具有公共 OAuth 登录流程的提供者 | — |
| `GET /api/key-providers` | 显示可通过 API 密钥登录配置的提供者 | — |
| `POST /api/oauth/login` | 启动 OAuth 登录或添加账户流程 | 400 未知/无效提供者；`oauth_mutation_busy` |
| `POST /api/oauth/login/code` | 提交手动回调 URL 或授权码 | 400 无效提供者/代码；`oauth_mutation_busy` |
| `POST /api/oauth/login/cancel` | 取消进行中的公共 OAuth 流程 | 400 未知提供者 |
| `GET /api/oauth/status` | 轮询单个提供者的 OAuth 流程 | 400 未知提供者 |
| `POST /api/oauth/logout` | 删除所选提供者的已保存凭据 | 400 未知提供者；`oauth_mutation_busy` |
| `GET, DELETE /api/oauth/accounts` | 显示掩码账户列表或删除一个账户 | 400 无效提供者/ID；404 账户缺失；`oauth_mutation_busy` |
| `PUT /api/oauth/accounts/active` | 选择活跃的 OAuth 账户 | 400 无效提供者/账户；`oauth_mutation_busy` |
| `GET, PUT, PATCH /api/oauth/accounts/pool` | 读取或更新 Anthropic OAuth 池策略 | 400 非 Anthropic 提供者或无效策略 |
| `POST /api/oauth/accounts/clear-cooldown` | 清除一个 OAuth 账户的运行时冷却 | 400 无效提供者/账户 |
| `PUT /api/oauth/accounts/alias` | 设置或清除 OAuth 账户的别名 | 400 无效提供者/账户/别名 |
| `GET, POST, DELETE /api/providers/keys` | 显示掩码提供者密钥列表，添加/激活一个或删除一个 | 400 无效输入；404 提供者/密钥缺失 |
| `PUT /api/providers/keys/active` | 选择活跃的提供者密钥 | 400 无效输入；404 提供者/密钥缺失 |
| `PUT /api/providers/keys/alias` | 设置或清除提供者密钥的别名 | 400 无效输入；404 提供者/密钥缺失 |
| `GET, POST, PATCH, DELETE /api/keys` | 显示列表，创建、编辑或删除数据平面准入密钥 | 400 无效请求体/ID；404 密钥缺失 |

凭据列表响应有意进行掩码处理。OAuth 访问令牌和完整的提供者 API 密钥不会返回给仪表盘客户端。

### 提供者

| 方法与路径 | 用途 | 特殊错误 |
| --- | --- | --- |
| `GET /api/providers` | 列出编辑后的提供者配置和发现状态 | — |
| `POST /api/providers` | 添加或替换一个经过验证的提供者，并可选择将其设为默认 | 400 无效/危险目标或配置；409 命名空间冲突 |
| `PATCH /api/providers?name=...` | 更新提供者的允许字段（包括可合并的 `headers` 块）、启用/默认状态或 OpenAI 账户模式 | 400 无效字段或转换；404 未知提供者 |
| `DELETE /api/providers?name=...` | 删除提供者，尽可能重新分配默认 | 404 未知提供者；409 `last_provider`；409 `provider_has_dependent_combos` |
| `POST /api/providers/test?name=...` | 对提供者执行有限的实时探测连接性/模型发现 | 404 未知提供者；故障通常作为 `ok: false` 的证据返回 |
| `GET /api/provider-quotas` | 读取提供者配额报告；`refresh=1` 强制刷新 | — |
| `GET, PUT /api/provider-context-caps` | 全局、所有提供者或单个提供者读取或更新上下文上限 | 400 无效请求；404 未知提供者 |
| `GET /api/provider-presets` | 返回从运行时注册表派生的提供者 GUI 预设 | — |

`provider_has_dependent_combos` 是一个安全屏障：先删除或编辑依赖的组合，然后再删除它们的提供者。

### 侧边栏和需要同意的操作

| 方法与路径 | 用途 | 特殊错误 |
| --- | --- | --- |
| `GET /api/github/star` | 通过用户 `gh` 会话读取仓库的星标状态 | 取决于状态的固定结果代码 |
| `POST /api/github/star` | 仅通过经过身份验证的人类操作给仓库加星标 | 对于没有仪表盘会话证据的代理驱动调用者，返回 403 `agent_consent_required` |
| `GET /api/update/badge` | 读取侧边栏中更新徽章的廉价状态 | — |

:::caution
管理认证证明可以访问代理，但并不能证明同意花费用户身份。代理不得绕过 `agent_consent_required`。加星标的决定由用户自己做出。
:::

### 系统生命周期

| 方法与路径 | 用途 | 特殊错误 |
| --- | --- | --- |
| `GET /api/system/memory` | 返回进程、堆、流、响应状态、看门狗和活动轮次的标量指标 | — |
| `POST /api/system/restart` | 考虑排空的情况下开始进程重启，不移除客户端注入 | 返回 202；重复调用报告当前排空状态 |
| `POST /api/stop` | 停止服务，恢复原生 Codex，移除受管 Grok 注入并执行代理排空 | 409 服务所有权冲突 |

### Codex 认证委托

`GET /api/settings` 返回有效的布尔值 `codexAccountPickerEnabled`。当启用此严格布尔值时，`PUT` 使用空映射会创建隐私安全的选择器，保留现有标签，