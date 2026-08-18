---
title: 管理 API
description: opencodex 控制平面的认证、错误和端点参考。
---

管理 API 是 opencodex 的控制平面。位于 `http://localhost:10100` 的仪表板是其客户端之一。无头 `ocx` 提供程序、模型、组合、账户、设置、诊断和生命周期命令也是客户端。该 API 仅在代理运行时可用。

对于交互式客户端，请使用 [Web 仪表板](/guides/web-dashboard/)，或者在构建自动化时使用本参考。持久值最终遵循 [配置](/reference/configuration/)。

## 认证模型

管理 API 拥有独立于数据平面 API 密钥的管理员凭据。启动时，opencodex 按以下顺序解析：

1. 如果设置了 `OPENCODEX_ADMIN_AUTH_TOKEN`，则使用它。
2. 在加固的机密文件中生成的 `ocx_admin_*` 令牌。

基于文件的令牌仅在其目录和文件权限或 ACL 被加固后才被接受。如果无法保证这一点，则管理认证将失败并关闭，API 返回 503，直到提供环境令牌或修复文件状态。

通过以下任一格式发送管理员令牌：

```http
X-OpenCodex-API-Key: <admin-token>
```

```http
Authorization: Bearer <admin-token>
```

:::caution
管理员令牌必须与所有数据平面凭据不同。启动时会拒绝与代理准入密钥冲突的管理凭据。不要将管理员令牌放置在 Codex、Claude Code 或其他模型客户端中。它允许更改控制平面。
:::

### 环回仪表板会话

在环回绑定中，仪表板引导可以接收短期有效的 `ocx_session_*` 凭据。每个会话持续 5 分钟，并绑定到确切的仪表板来源。安全请求必须与该来源匹配。不安全的方法还需要浏览器 `Origin` 和会话的 CSRF 令牌。

当需要数据平面认证（包括远程绑定）时，会话签发将被禁用。远程操作员必须使用原始管理员令牌进行认证。不会创建环回风格的 GUI 会话。

## 常见错误

以下所有端点行都继承这些边界错误。“值得注意的错误”列列出了额外的路由特定结果，而不是重复此表。

| 状态 | 类型或代码 | 含义 |
| --- | --- | --- |
| 401 | `opencodex admin token required` | 管理员令牌或 GUI 会话缺失、无效、过期、来源不匹配或缺少 CSRF 证据。 |
| 403 | `cross-origin request blocked` | 请求来源位于管理允许列表之外。 |
| 404 | `not_found` | 没有匹配的方法和路径的管理路由。 |
| 413 | `request body too large` | POST、PUT 或 PATCH 请求体超过 2 MiB 的管理限制。 |
| 503 | `management API unavailable` | 管理员凭据初始化或加固不可用。 |
| 503 | `oauth_mutation_busy` | 另一个 OAuth 凭据变更持有写入器。响应包含 `Retry-After: 1`。 |
| 503 | `catalog_busy` | 目录收集已达到容量。响应包含 `Retry-After: 1`。 |

## 端点矩阵

### 代理和客户端设置

| 方法与路径 | 目的 | 值得注意的错误 |
| --- | --- | --- |
| `GET, PUT /api/v2` | 读取或修改原生多代理 v2 模式和线程设置 | 400 无效配置。502 迁移或持久化失败 |
| `GET, PUT /api/injection-model` | 读取或设置注入的子代理模型、工作量、提示和指导设置。400 无效模型、工作量或请求体 |
| `GET, PUT /api/effort-caps` | 读取或设置全局和子代理推理工作量上限 | 400 无效梯度值 |
| `GET, PUT /api/subagent-models` | 读取或排序向子代理通告的模型 | 400 无效列表或超过 5 个模型 |
| `GET, PUT /api/subagent-model-fallback` | 读取或设置有序回退链和轮询间隔。400 无效列表或轮询间隔 |
| `GET /api/grok` | 读取 Grok 托管设置的状态和候选模型 | 400 状态读取失败 |
| `PUT /api/grok/selection` | 持久化排除的 Grok 模型。400 无效或过大的选择 |
| `POST /api/grok/apply` | 通过托管同步应用持久化 Grok 设置 | 409 `grok_apply_busy`; 400/500 应用失败 |
| `GET, PUT /api/claude-desktop` | 读取或持久化 Claude Desktop 路由/原生配置文件 | 400 无效或不可用的分配 |
| `POST /api/claude-desktop/apply` | 将保存的配置文件写入 Claude Desktop 的托管设置。400/500 写入失败 |
| `GET /api/claude-desktop/status` | 检查已保存和已应用的配置文件以及桌面健康状态 | 400 状态读取失败 |
| `GET, PUT /api/claude-code` | 读取或更新 Claude Code 的网关、认证模式、模型映射、上下文、代理和 sidecar 设置 | 400 无效字段或形状 |

关于模型名册和加密工作线程任务行为背后的概念，请参阅 [子代理表面](/guides/sub-agent-surface/)。

### 组合

| 方法与路径 | 目的 | 值得注意的错误 |
| --- | --- | --- |
| `GET /api/combos` | 列出规范化组合及其公开模型 ID。目录操作可能返回 `catalog_busy` |
| `PUT /api/combos` | 创建、替换或重命名单个组合 | 400 无效 ID、目标、配置、重命名或常规冲突。409 Codex 和账户命名空间冲突 |
| `DELETE /api/combos?id=...` | 删除单个组合并清除其选择/冷却状态 | 400 缺少 ID。404 未知组合 |

关于目标策略、冷却、别名和路由失败，请参阅 [组合](/guides/combos/)。

### 配置、启动、同步和更新

| 方法与路径 | 目的 | 值得注意的错误 |
| --- | --- | --- |
| `GET /api/config` | 返回编辑过的、管理上安全的配置 DTO。 — |
| `PUT /api/config` | 禁用完整配置替换保护 | 405；请改用聚焦端点。 |
| `GET, PUT /api/settings` | 读取运行时/启动设置，或更新自动启动、流模式、应用拥有的内存预算、`codexAccountPickerEnabled` | 400 无效、非对象或空更新 |
| `GET /api/startup-health` | 读取缓存的服务/模拟启动状态 | — |
| `POST /api/startup-action` | 安装或修复服务或 Codex 模拟 | 400 无效操作。500 操作失败 |
| `GET, POST /api/windows-tray` | 读取 Windows 托盘状态，或安装/启动/停止/卸载 | 400 不支持的平台/操作。500 操作失败 |
| `GET /api/diagnostics/project-config` | 读取缓存的项目设置警告 | — |
| `POST /api/sync` | 将当前模型目录同步到 Codex | 500 同步失败 |
| `GET /api/update/check` | 检查 `latest` 或 `preview` 更新通道。400 无效标签 |
| `POST /api/update/run` | 启动更新作业，并在需要时重启。400 无效请求体。作业特定冲突/错误状态 |
| `GET /api/update/status` | 按 ID 轮询更新作业 | 404 未知作业 |
| `GET, PUT /api/sidecar-settings` | 读取或更新 Web 搜索和视觉 sidecar 模型/后端设置 | 400 无效形状、后端或限制 |
| `GET, PUT /api/shadow-call-settings` | 读取或更新影子调用拦截设置 | 400 无效形状或值 |

### 日志、使用情况和存储

| 方法与路径 | 目的 | 值得注意的错误 |
| --- | --- | --- |
| `GET /api/logs` | 查询过滤后的内存中请求日志 | — |
| `GET, PUT /api/debug` | 读取调试标志。设置、清除或重置捕获类别 | 400 无效或空更新 |
| `GET /api/debug/logs` | 读取受限的提供程序/调试日志条目 | — |
| `GET /api/debug/usage-logs` | 读取受限的使用情况调试条目 | — |
| `GET /api/debug/injection-logs` | 读取受限的指导注入调试条目 | — |
| `GET /api/claude/inbound-debug` | 读取 Claude 入站调试状态和条目 | — |
| `GET /api/usage` | 按范围和客户端表面汇总使用情况 | 如果存储不可读，返回 `error: "read_failed"` 摘要。 |
| `GET /api/storage` | 扫描按桶划分的 Codex 存储使用情况 | 扫描失败时返回 `error: "scan_failed"` 负载。 |
| `POST /api/storage/cleanup/preview` | 预览归档会话的清理，并返回绑定摘要。400 `invalid_json` 或 `invalid_percent` |
| `POST /api/storage/cleanup` | 隔离或完全删除预览的归档集。400 无效输入。409 过期/忙碌/引用状态。500 文件系统/数据库故障 |
| `GET /api/storage/trash` | 列出隔离的清理条目 | 500 `trash_list_failed` |
| `POST /api/storage/trash/restore` | 恢复单个隔离条目 | 400 无效 ID；404 垃圾缺失。409 忙碌/目标冲突。500 恢复失败 |
| `GET /api/storage/trash/restore/test-stream` | 仅测试的恢复流钩子 | 404 `not_available` 测试钩子关闭时 |
| `GET, PUT /api/storage/cleanup-policy` | 读取或更新计划清理策略和作业状态。400 无效策略 |
| `POST /api/storage/cleanup-policy/run` | 启动手动清理策略执行。409 `already_running`; 500 `cleanup_failed` |
| `GET /api/storage/cleanup-policy/test-stream` | 仅测试的策略流钩子 | 404 `not_found` 不可用时 |

:::caution
存储清理端点可以移动或完全删除归档的会话数据。务必先预览并发送返回的摘要。如果需要恢复，请优先选择隔离。
:::

### 模型和目录

| 方法与路径 | 目的 | 值得注意的错误 |
| --- | --- | --- |
| `GET /api/catalog` | 返回已安装的 Codex 目录文档 | 404 目录未找到 |
| `GET /api/models` | 返回仪表板/CLI 模型行 | 收集饱和时返回 `catalog_busy` |
| `GET /api/client-config?client=...` | 为支持的文件集成生成只读客户端配置 | 400 不支持的客户端。503 目录不可用 |
| `PUT /api/disabled-models` | 替换共享的禁用模型列表 | 400 无效 JSON |
| `PUT /api/model-visibility` | 原子地更改提供程序级别或模型级别的可见性 | 400 无效提供程序、范围、目标或请求体。 |
| `GET, POST /api/custom-models` | 列出或添加自定义模型 | 400 无效字段。404 提供程序缺失。409 重复模型 |
| `PUT, DELETE /api/custom-models/{id}` | 编辑或删除单个自定义模型 | 400 无效 ID/字段。404 未找到。409 重复模型 |
| `GET, PUT /api/selected-models` | 读取提供程序白名单和可用性，或替换单个白名单。400 提供程序/请求体缺失。404 未知提供程序 |

### OAuth 账户、提供程序密钥和数据平面密钥

| 方法与路径 | 目的 | 值得注意的错误 |
| --- | --- | --- |
| `GET /api/oauth/providers` | 列出具有公共 OAuth 登录流程的提供程序 | — |
| `GET /api/key-providers` | 列出通过 API 密钥登录配置的提供程序 | — |
| `POST /api/oauth/login` | 启动 OAuth 登录或账户添加流程 | 400 未知或无效提供程序。`oauth_mutation_busy` |
| `POST /api/oauth/login/code` | 提交手动回调 URL 或认证代码 | 400 无效提供程序/代码。`oauth_mutation_busy` |
| `POST /api/oauth/login/cancel` | 取消进行中的公共 OAuth 流程 | 400 未知提供程序 |
| `GET /api/oauth/status` | 轮询单个提供程序的 OAuth 流程 | 400 未知提供程序 |
| `POST /api/oauth/logout` | 删除选定的提供程序凭据 | 400 未知提供程序。`oauth_mutation_busy` |
| `GET, DELETE /api/oauth/accounts` | 列出掩码账户或删除单个账户 | 400 无效提供程序/ID。404 账户缺失。`oauth_mutation_busy` |
| `PUT /api/oauth/accounts/active` | 选择活跃的 OAuth 账户 | 400 无效提供程序/账户。`oauth_mutation_busy` |
| `GET, PUT, PATCH /api/oauth/accounts/pool` | 读取或更新 Anthropic OAuth 池策略 | 400 非 Anthropic 提供程序或无效策略 |
| `POST /api/oauth/accounts/clear-cooldown` | 清除单个 OAuth 账户的运行时冷却 | 400 无效提供程序/账户 |
| `PUT /api/oauth/accounts/alias` | 设置或清除 OAuth 账户别名 | 400 无效提供程序/账户/别名 |
| `GET, POST, DELETE /api/providers/keys` | 列出掩码提供程序密钥，添加/激活一个，或删除一个。400 无效输入。404 提供程序/密钥缺失 |
| `PUT /api/providers/keys/active` | 选择提供程序的活跃密钥 | 400 无效输入。404 提供程序/密钥缺失 |
| `PUT /api/providers/keys/alias` | 设置或清除提供程序密钥别名 | 400 无效输入。404 提供程序/密钥缺失 |
| `GET, POST, PATCH, DELETE /api/keys` | 列出、创建、编辑或删除数据平面准入密钥 | 400 无效请求体/ID。404 密钥缺失 |

凭据列表响应有意进行掩码处理。OAuth 访问令牌和完整的提供程序 API 密钥不会返回给仪表板客户端。

### 提供程序

| 方法与路径 | 目的 | 值得注意的错误 |
| --- | --- | --- |
| `GET /api/providers` | 列出编辑过的提供程序设置和发现状态 | — |
| `POST /api/providers` | 添加或替换单个已验证的提供程序，并在需要时将其设为默认。400 无效或危险的端点或配置。409 命名空间冲突 |
| `PATCH /api/providers?name=...` | 更新允许的提供程序字段（包括合并的 `headers` 块）、启用/默认状态或 OpenAI 账户模式。400 无效字段或转换。404 未知提供程序 |
| `DELETE /api/providers?name=...` | 删除提供程序，并在可能时重新分配默认值。404 未知提供程序。409 `last_provider`; 409 `provider_has_dependent_combos` |
| `POST /api/providers/test?name=...` | 执行受限的实时提供程序连接/模型发现探测 | 404 未知提供程序。故障通常作为 `ok: false` 证据返回。 |
| `GET /api/provider-quotas` | 读取提供程序配额报告。`refresh=1` 强制刷新 | — |
| `GET, PUT /api/provider-context-caps` | 读取或更新全局、所有提供程序或单个提供程序的上下文上限。400 无效请求。404 未知提供程序 |
| `GET /api/provider-presets` | 返回从运行时注册表派生的 GUI 提供程序预设。 — |

`provider_has_dependent_combos` 是一个安全屏障。在删除提供程序之前，请删除或编辑依赖的组合。

### 侧边栏和基于同意的操作

| 方法与路径 | 目的 | 值得注意的错误 |
| --- | --- | --- |
| `GET /api/github/star` | 通过用户的 `gh` 会话读取仓库星标状态。状态特定的固定结果代码 |
| `POST /api/github/star` | 仅通过经过身份验证的人类操作给仓库加星。403 `agent_consent_required` 对于没有仪表板会话证据的代理发起者 |
| `GET /api/update/badge` | 读取廉价的侧边栏更新徽章状态 | — |

:::caution
管理认证证明对代理的访问权限。它不证明同意使用用户的身份。代理不得绕过 `agent_consent_required` 进行路由。用户必须选择是否给仓库加星。
:::

### 系统生命周期

| 方法与路径 | 目的 | 值得注意的错误 |
| --- | --- | --- |
| `GET /api/system/memory` | 返回标量进程、堆、流、响应状态、看门狗和活跃轮次指标。 — |
| `POST /api/system/restart` | 启动支持排空的进程重启，而不删除客户端注入。返回 202。重复调用会报告现有的排空。 |
| `POST /api/stop` | 停止服务，恢复原生 Codex，删除托管 Grok 注入，并排空代理。409 服务所有权冲突 |

### Codex 认证委托

`GET /api/settings` 返回有效的 `codexAccountPickerEnabled` 布尔值。将此严格布尔值
`PUT` 时，如果启用空映射，则初始化隐私安全选择器，在保留现有标签的同时
先持久化，并且仅在有效的选择器显示发生变化时请求一次有界目录收敛。
成功响应的 `catalogRefreshPending: true` 表示设置已保存，但需要通过 `POST /