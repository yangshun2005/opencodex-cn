---
title: Windows 内存增长
description: 解释在 Windows 上 bun 进程可能增长到数 GB RAM 的原因、opencodex 当前对此采取的措施，以及在上游 Bun 修复发布之前的可选方案。
---

部分 Windows 用户观察到，在长时间流式会话期间，opencodex 背后的 `bun` 进程的 RSS 会增长到数 GB（已报告为问题 [#314](https://github.com/lidge-jun/opencodex/issues/314)）。本页面将坦诚说明实际情况以及您可以采取的措施。

## 根本原因：上游 Bun 运行时问题

opencodex 捆绑了 Bun 运行时（当前为 **1.3.14**）。内存增长并非由代理中的 JavaScript 级别泄漏引起，而是由上游已知的 Bun 问题导致。

| Bun 问题 | 状态（2026-07-23 确认） |
|---|---|
| [#28035](https://github.com/oven-sh/bun/issues/28035) — `fetch()` 接收背压与 JS 消费无关。已由 [PR #29831](https://github.com/oven-sh/bun/pull/29831) 修复。**尚未验证哪个版本包含此修复** — 我们假设捆绑的 1.3.14 不包含。
| [#32111](https://github.com/oven-sh/bun/issues/32111) — 客户端中止异步拉取流时崩溃。修复 [PR #32120](https://github.com/oven-sh/bun/pull/32120) 已于 2026 年 6 月 21 日合并。我们假设 1.3.14 不包含此修复。注意：此崩溃**并非 Windows 特有**（在 macOS/Linux 上也可复现）。
| [PR #31654](https://github.com/oven-sh/bun/pull/31654) — `node:net` 套接字句柄泄漏 | 上游仍处于**开放状态** |

在 Windows 上，为避免 #32111 崩溃，opencodex 必须使用保守的代码路径来流式传输响应。该路径最容易暴露于背压问题。缓慢或停止的客户端可能导致运行时将上游数据缓冲在 JavaScript 无法绑定的原生内存中。

## opencodex 当前的应对措施

有限的缓解措施与可观测性 — **并非修复**。在捆绑的 1.3.14 运行时下，泄漏本身仍是上游问题。

- **内存看门狗** — 代理每分钟采样并记录自身内存使用情况。
当观测内存超过 4 GiB 时，会显示限速警告。由于 Windows 工作集/RSS 计数器可能低估已提交的外部保留内存，观测内存取 RSS、`external` 和 `arrayBuffers` 的最大值（而非总和）。
- **`ocx doctor`** — “内存 / 运行时”部分显示*服务*
进程的 Bun 版本、RSS、外部/ArrayBuffers 计数器、JS 堆上下文以及流模式决策。在捆绑的 Bun 1.3.14 运行时下，`heapUsed` / `jscHeap` 单独并不能作为泄漏标识符。在归因于应用级泄漏之前，请将观测内存与 `responseState` 及重复样本进行比较。
- **`GET /api/system/memory`** — 供仪表盘或脚本使用的经过身份验证的管理 API，返回相同数据。除 RSS/堆/外部计数器外，还报告代理内存中 `previous_response_id` 续接存储的标量 `responseState` 块（条目数、序列化总/最大字节数、最旧条目经过的时间）。这有助于进一步归因增长。在观测内存上升的情况下，`responseState.totalBytes` 的上升指向对话保留（长的 `store:false` 链会逐轮重新扩展）；而在观测内存上升的情况下，`responseState` 持平则表明增长并非来自该存储。值仅为标量，不包含请求体、令牌、路径或账户标识符。读取操作无副作用（不进行清理或删除）。仪表盘的 **内存可观测性** 卡片渲染相同字段，并提供带确认门的 **排空并重启** 操作。该操作显示当前活动轮数，最多等待活动轮 60 秒（复用现有 503 + `Retry-After` 排空机制），然后中止剩余轮次。正在运行的代理负责授权重启并协调排空后退出，在服务管理下，已安装的服务管理器会启动替代进程。仅当在同一端口上确认另一个 ID 验证进程健康时才成功，不会丢弃 Codex 注入。这是比 `POST /api/stop` 更长的、信息更充分的回收机制。
- **受限的替代流路径** — 有界单读取器中继。
完全移除无界缓冲形态。在 Windows 上，一旦确认捆绑的 Bun 版本包含 #32111 修复，此路径将自动成为默认。目前仅为可选加入（见下文）。在 macOS 上，即使在该版本发布后，此路径仍保持可选。是否将 macOS `auto` 切换为默认是另一个决策。

这些更改带来的实际 RSS 改进**有待 Windows 用户验证**。我们并不声称泄漏已修复。

基于阈值的自动重启**有意未提供**。如果进程崩溃，服务管理器（任务计划程序/WinSW、launchd、systemd）已经会重启进程。

## 可选方案

1. **等待捆绑运行时更新。** 一旦 Bun 发布可验证包含
修复的版本，opencodex 将升级捆绑运行时，更安全的流路径将在 Windows 上自动启用（macOS 上仍需显式选择加入，如下所述）。

2. **使用 `OPENCODEX_BUN_PATH` 运行受信任的 Bun 运行时。** 这属于
未验证领域 — 您正在使用我们未测试过的运行时运行 opencodex。风险自负。对于服务安装至关重要：覆盖路径是在**生成服务工件时**读取的，而非服务启动时。设置环境变量并从同一 shell 重新运行 `ocx service repair`，路径将嵌入持久服务定义中。仅设置环境变量不会影响已安装的服务。

3. **使用 `streamMode: "eager-relay"` 选择加入有界中继。** 两种方式：
编辑 `config.json`（添加 `"streamMode": "eager-relay"`）或调用管理 API。`PUT /api/settings` 配合 `{"streamMode":"eager-relay"}` 将无需重启即可应用于新轮次。**崩溃风险警告：** 在 Bun 1.3.14 下，此模式使用受 #32111 影响的流形态，流中途可能导致进程崩溃（不限于 Windows，任何操作系统均可能）。服务管理器将重启服务，但正在进行的请求将失败。`"legacy-tee"` 固定当前默认行为。在 Windows 上，`"auto"`（默认）由运行时门控决定。在 macOS 上，`"auto"` 始终启用旧路径。显式 `"eager-relay"` 为选择加入。

如果您在真实 Windows 工作负载下尝试了上述任一方案，请在 [#314](https://github.com/lidge-jun/opencodex/issues/314) 中报告 `ocx doctor` 内存部分的前后对比。这正是这些缓解措施所等待的验证。