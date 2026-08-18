---
title: Windows 内存增长
description: 为什么 bun 进程在 Windows 上会增长到数 GB 的 RAM，opencodex 目前对此做了什么，以及在 Bun 上游修复发布之前您的选择。
---

一些 Windows 用户发现，在长时间流式会话期间，opencodex 背后的 `bun` 进程的 RSS 会增长到数 GB（报告为 Issue
[#314](https://github.com/lidge-jun/opencodex/issues/314)）。本页将如实解释实际发生的情况以及您可以采取的措施。

## 根本原因：上游 Bun 运行时问题

opencodex 捆绑了 Bun 运行时（当前为 **1.3.14**）。内存增长是由已知的上游 Bun 问题驱动的，而不是代理中的 JavaScript 级别泄漏：

| Bun Issue | 状态（2026-07-23 检查） |
|---|---|
| [#28035](https://github.com/oven-sh/bun/issues/28035) — `fetch()` 接收背压未与 JS 消费耦合 | 由 [PR #29831](https://github.com/oven-sh/bun/pull/29831) 修复；**具体哪个版本包含此修复尚未验证** — 我们假设捆绑的 1.3.14 不包含 |
| [#32111](https://github.com/oven-sh/bun/issues/32111) — 客户端中止异步拉取流时崩溃 | 修复 [PR #32120](https://github.com/oven-sh/bun/pull/32120) 已于 2026-06-21 合并；不认为 1.3.14 包含此修复。注意：此崩溃**并非 Windows 特有**（在 macOS/Linux 上也能复现） |
| [PR #31654](https://github.com/oven-sh/bun/pull/31654) — `node:net` socket 句柄泄漏 | 上游**仍处于开启状态** |

在 Windows 上，opencodex 必须将流式响应保持在保守的代码路径上，以避免 #32111 崩溃，而该路径正是最容易受到背压问题影响的路径：缓慢或停滞的客户端可能导致运行时在上游数据上缓冲到 JavaScript 无法限制的原生内存中。

## opencodex 目前的做法

有界缓解和可见性 — **而非修复**。在捆绑的 1.3.14 运行时上，泄漏本身仍是上游问题：

- **内存看门狗** — 代理每分钟对其自身内存进行采样，并在观测内存超过 4 GiB 时记录速率受限的警告。观测内存是 RSS、`external` 和 `arrayBuffers` 中的最大值（不是它们的总和），因为 Windows 工作集/RSS 计数器可能低估已提交的外部内存保留量。
- **`ocx doctor`** — “内存 / 运行时”部分显示*服务*进程的 Bun 版本、RSS、external/ArrayBuffers 计数器、JS 堆上下文和流模式决策。在捆绑的 Bun 1.3.14 运行时上，仅凭 `heapUsed` / `jscHeap` 不能作为泄漏判别器；在归因于应用级泄漏之前，请将观测内存与 `responseState` 和重复采样进行比较。
- **`GET /api/system/memory`** — 通过经过身份验证的管理 API 提供相同的数据，用于仪表板或脚本。除了 RSS/堆/external 计数器外，它还报告一个标量 `responseState` 块（条目数、总/最大序列化字节数、最旧条目年龄），用于代理的内存中 `previous_response_id` 延续存储。这进一步归因于增长：在观测内存上升的情况下，`responseState.totalBytes` 上升指向对话保留（长 `store:false` 链每轮重新扩展），而在观测内存上升的情况下，`responseState` 平稳则指向该存储之外。这些值仅为标量 — 不包含请求体、令牌、路径或账户标识符 — 并且读取无副作用（它从不修剪或驱逐）。仪表板的 **内存可观测性** 卡片呈现相同字段，并提供需确认的 **排空并重启** 操作：它显示当前活动轮次计数，等待活动轮次最多 60 秒（复用现有的 503 + `Retry-After` 排空），然后中止任何剩余轮次。运行中的代理拥有重启授权和排空协调权，然后退出；已安装的服务管理器在适用时启动替代进程。该操作仅在相同端口上有不同且经过身份验证的进程健康运行后才报告成功，且不会破坏 Codex 注入。这比 `POST /api/stop` 上的短暂排空更长、更明智的回收。
- **一个受限的替代流路径** — 一个有界的单读取器中继，完全消除了无界缓冲形态。在 Windows 上，一旦捆绑的 Bun 版本可验证地包含 #32111 修复，它就会自动成为默认路径；目前仅可选择加入（见下文）。在 macOS 上，即使在这样的版本发布后，它仍然是可选的 — 将 macOS `auto` 切换为默认是另一个单独的决定。

这些更改带来的实际 RSS 改进**有待 Windows 用户验证** — 我们不声称泄漏已修复。

基于阈值的自动重启**故意**未提供。如果进程崩溃，服务管理器（任务计划程序/WinSW、launchd、systemd）已经会重启它。

## 您的选择

1. **等待捆绑运行时更新。** 一旦 Bun 版本可验证地包含修复，opencodex 将升级捆绑的运行时，并且更安全的流路径将在 Windows 上自动启用（macOS 仍需要下面的显式选择加入）。

2. **使用您信任的 Bun 运行时运行 `OPENCODEX_BUN_PATH`。** 这是未经验证的领域 — 您正在我们未测试的运行时上运行 opencodex；风险自负。对服务安装很重要：覆盖路径是在**生成服务工件时**读取的，而不是在服务启动时。设置环境变量，然后从同一 shell 重新运行 `ocx service repair`，以便将路径烘焙到持久化的服务定义中。仅设置环境变量对已安装的服务没有任何作用。

3. **使用 `streamMode: "eager-relay"` 选择加入有界中继。** 两种方式：编辑 `config.json`（添加 `"streamMode": "eager-relay"`），或调用管理 API — 使用 `{"streamMode":"eager-relay"}` 的 `PUT /api/settings` 无需重启即可应用于新轮次。**崩溃风险警告：** 在 Bun 1.3.14 上，这使用了受 #32111 影响的流形态，可能导致进程在流中间崩溃（在任何操作系统上，不仅仅是 Windows）。服务管理器将重启它，但进行中的请求会失败。`"legacy-tee"` 固定当前默认值。在 Windows 上，`"auto"`（默认）让运行时门控决定。在 macOS 上，`"auto"` 始终保持在 tee 模式；显式的 `"eager-relay"` 是选择加入。

如果您在真实的 Windows 工作负载上尝试这些方法中的任何一种，请在 [#314](https://github.com/lidge-jun/opencodex/issues/314) 上报告 `ocx doctor` 内存部分的之前和之后情况 — 这正是此缓解措施等待的验证。