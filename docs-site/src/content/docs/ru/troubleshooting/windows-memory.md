---
title: Windows 上的内存增长
description: 为什么 bun 进程在 Windows 上可能增长到数 GB 的 RAM，opencodex 目前对此做了什么，以及在 upstream Bun 发布修复之前您有哪些选择。
---

一些 Windows 用户观察到，运行 opencodex 的 `bun` 进程在长时间流式会话期间会增长到数 GB 的 RSS（问题
[#314](https://github.com/lidge-jun/opencodex/issues/314)）。本页将如实解释具体发生了什么，以及您现在可以做什么。

## 根本原因：upstream Bun 运行时的问题

opencodex 内置了 Bun 运行时（目前为 **1.3.14**）。内存增长是由已知的 upstream Bun 问题引起的，而不是代理内部的 JavaScript 泄漏：

| Bun 问题 | 状态（2026-07-23 检查） |
|---|---|
| [#28035](https://github.com/oven-sh/bun/issues/28035) — `fetch()` 接收中的背压与 JS 侧的消费无关 | 已在 [PR #29831](https://github.com/oven-sh/bun/pull/29831) 中修复；**具体在哪个版本中修复尚未确认** — 我们假定内置的 1.3.14 中尚不包含此修复 |
| [#32111](https://github.com/oven-sh/bun/issues/32111) — 客户端取消异步拉取流时崩溃 | 修复 [PR #32120](https://github.com/oven-sh/bun/pull/32120) 已于 2026-06-21 合并；预计 1.3.14 中尚不包含此修复。重要提示：此崩溃**并非 Windows 特有**（在 macOS/Linux 上也可复现） |
| [PR #31654](https://github.com/oven-sh/bun/pull/31654) — `node:net` 中的 socket 句柄泄漏 | 在 upstream 中仍处于**打开**状态 |

在 Windows 上，opencodex 不得不将流式响应保留在更保守的代码路径上，以避免 #32111 中的崩溃，而正是这条路径最容易受到背压问题的影响：缓慢或挂起的客户端可能导致运行时在原生内存中缓冲 upstream 数据，而 JavaScript 已无法限制这部分内存。

## opencodex 目前正在做什么

有一些有限的措施和可观测性手段 — **并非修复**。在内置的 1.3.14 运行时上，泄漏本身仍然是 upstream 的问题：

- **内存看门狗** — 代理每分钟测量一次自身内存，并在观测到的内存超过 4 GiB 时写入限频警告。观测内存是 RSS、`external` 和 `arrayBuffers` 中的最大值（而非它们的总和），因为 Windows 上的工作集/RSS 计数器可能低估所持有的 external 内存的提交量。
- **`ocx doctor`** — “内存/运行时”部分显示 *服务* 进程的 Bun 版本、RSS、external/ArrayBuffers 计数器、JS 堆上下文以及所选的流模式。在内置的 Bun 1.3.14 上，仅凭 `heapUsed` / `jscHeap` 不足以区分泄漏；在将其归因于应用级泄漏之前，请将观测内存与 `responseState` 及重复采样进行比较。
- **`GET /api/system/memory`** — 通过经过身份验证的管理 API 提供相同的数据，用于仪表盘和脚本。除了 RSS/heap/external 计数器外，它还返回一个标量块 `responseState`（记录数、总/最大序列化大小、最旧记录的年龄），用于代理中 `previous_response_id` 续接的内存存储。这有助于更精确地定位增长：如果 `responseState.totalBytes` 和观测内存都在增长，问题可能在于持有较长的 `store:false` 链；如果 `responseState` 平稳而内存仍在增长，则原因需要在该存储之外寻找。仅返回标量值 — 不包含请求体、令牌、路径和账户标识符 — 且读取无副作用：不会进行任何修剪或驱逐。仪表盘中的 **内存可观测性** 卡片显示相同的字段，并提供确认门控操作 **排空并重启**：它显示当前活动回合数，等待最多 60 秒让它们完成（使用已有的通过 503 + `Retry-After` 的排空机制），然后中断剩余回合，请求一个经过认证的存活进程替换自身，并检查同一端口上的另一个 PID，而不会移除 Codex 注入。这比 `POST /api/stop` 的短排空更耗时且更有意识地进行回收。
- **标志下的替代流路径** — 有界的单读者中继，完全消除了无界缓冲的形式。在 Windows 上，当内置 Bun *确认* 包含 #32111 的修复后，它将自动成为默认值；目前这只是选择加入（见下文）。在 macOS 上，即使在该版本发布后，它仍将保持选择加入 — 针对 macOS 的 `auto` 决策将单独做出。

这些更改带来的实际 RSS 降低确认**仍有待 Windows 用户验证** — 我们并未声称泄漏已修复。

有意的阈值自动重启**并未提供**。如果进程确实崩溃，服务管理器（任务计划程序/WinSW、launchd、systemd）无论如何都会重启它。

## 您可以做什么

1. **等待内置运行时更新。** 当 Bun 版本确认包含这些修复后，opencodex 将更新内置运行时，更安全的流路径将在 Windows 上自动启用（在 macOS 上它仍将保持显式选择加入）。

2. **通过 `OPENCODEX_BUN_PATH` 运行您信任的 Bun。** 这是未经测试的领域 — 您将 opencodex 运行在我们未测试过的运行时上，风险自负。对服务安装很重要：覆盖项在**生成服务产物时**读取，而非服务启动时。请设置环境变量，并从同一 shell 重新执行 `ocx service repair`，以便该路径被写入长期服务定义。仅设置变量对于已安装的服务是不够的。

3. **通过 `streamMode: "eager-relay"` 显式切换到有界中继。** 有两种方式：编辑 `config.json`（添加 `"streamMode": "eager-relay"`）或调用管理 API — `PUT /api/settings` 并携带 `{"streamMode":"eager-relay"}` 将更改应用于新回合而无需重启。**崩溃风险警告：** 在 Bun 1.3.14 上，这使用了受 #32111 影响的流式形式，进程可能在流中间直接崩溃（在任何操作系统上，不仅仅是 Windows）。服务管理器将重启它，但所有进行中的请求都将失败。`"legacy-tee"` 硬性固定当前默认路径。在 Windows 上，`"auto"`（默认）允许运行时自行选择路径。在 macOS 上，`"auto"` 始终保持在 tee 模式；显式的 `"eager-relay"` 是选择加入。

如果您在真实的 Windows 负载下尝试以上任何选项，请将 `ocx doctor` 中的前后内存部分发送到
[#314](https://github.com/lidge-jun/opencodex/issues/314) — 这正是该措施所等待的验证。