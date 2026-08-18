

> **[中文化] opencodex**
>
> 此项目是 [lidge-jun/opencodex](https://github.com/lidge-jun/opencodex) 的中文翻译版本。
> - 原项目 Stars: 10724
> - 主语言: TypeScript
> - 许可证: MIT
> - 翻译日期: 2026-08-18
> - 原始 README: [README_en.md](README_en.md)
>
> 如有翻译不准确之处，欢迎提 Issue 或 PR。

---


---

<h3 align="center">让 codex 开放起来！</h3>
<p align="center"><b>OpenAI Codex、Claude Code、Claude Desktop 和 Grok Build 的通用提供商代理</b><br>
两条命令，即可让它们运行你指定的任何 LLM。</p>

<p align="center">
  <a href="https://x.com/claudeebum"><img src="https://img.shields.io/badge/%40claudeebum-000000?logo=x&logoColor=white" alt="在 X 上关注 @claudeebum"></a>
  <a href="https://www.npmjs.com/package/@bitkyc08/opencodex"><img src="https://img.shields.io/npm/v/@bitkyc08/opencodex?color=cb3837&label=npm&logo=npm" alt="npm 版本"></a>
  <a href="https://github.com/lidge-jun/opencodex/blob/main/LICENSE"><img src="https://img.shields.io/npm/l/@bitkyc08/opencodex?color=blue" alt="许可证"></a>
  <img src="https://img.shields.io/node/v/@bitkyc08/opencodex?logo=node.js&label=node" alt="Node 版本">
</p>

```bash
npm install -g @bitkyc08/opencodex
ocx start        # 在 localhost:10100 启动代理 + 仪表盘
```

<table align="center">
  <tr>
    <td width="50%" align="center">
      <img src="assets/claude-code-models.gif" alt="Claude Code 通过 opencodex 运行路由模型 — 状态栏显示 gpt-5.6-luna-medium 为当前模型" width="410"><br>
      <sub><b>Claude Code，运行任何模型。</b><br>模型选择器是原版 Claude Code。但其背后的“大脑”不是。</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/demo.gif" alt="opencodex 演示 — 在 Codex 应用中通过路由的非 OpenAI 模型运行任务" width="410"><br>
      <sub><b>Codex，运行任何模型。</b><br>选择一个提供商即可开始 — 相同的工作流程，不同的“大脑”。</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/claude-desktop-subagent.gif" alt="Claude Desktop 以 Claude Opus 4.8 身份回答，然后通过 opencodex 调度 GPT-5.6 Sol 子代理" width="410"><br>
      <sub><b>Claude Desktop，运行任何模型。</b><br>Opus 回答，然后将任务交给 GPT-5.6 Sol 子代理。</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/grok-build-subagent.gif" alt="Grok Build 通过 opencodex 运行 GPT-5.6 Sol 并调用 Kimi K3 子代理" width="410"><br>
      <sub><b>Grok Build，运行任何模型。</b><br>Sol 驱动会话并调用 Kimi K3 子代理。</sub>
    </td>
  </tr>
</table>

<p align="center">
  <a href="README.md">English</a> · <a href="readme/README.fr.md">Français</a> · <a href="readme/README.ko.md">한국어</a> · <a href="readme/README.zh-CN.md">简体中文</a> · <a href="readme/README.zh-TW.md">繁體中文</a> · <a href="readme/README.ru.md">Русский</a> · <a href="readme/README.ja.md">日本語</a> · <a href="readme/README.tr.md">Türkçe</a> · 📖 <a href="https://opencodex.me/"><b>完整文档 →</b></a>
</p>

opencodex 是一个轻量级本地代理，可将 Codex 的 Responses API 转换为你所用提供商支持的任何协议 — 支持流式传输、工具调用、推理令牌、图像，双向转换。你可以将 Claude、Gemini、Grok、GLM、DeepSeek、Kimi、Qwen、Ollama 或任何其他 LLM 与 Codex、Claude Code、Claude Desktop 和 Grok Build 配合使用。它还可以为 Codex 认证管理 **ChatGPT 账户池**：添加账户、在仪表盘中刷新其配额，并让新会话自动路由到使用率最低的健康账户，同时现有线程保持固定在启动它们的账户上。

## 快速开始

### 对于人类用户

```bash
npm install -g @bitkyc08/opencodex   # 需要 Node 18+；Bun 运行时自动捆绑
ocx start                            # 或使用 `ocx service` 在后台运行
```

<details>
<summary>从源码安装（最新开发版，Bun canary）</summary>

**macOS / Linux：**

```bash
curl -fsSL https://bun.sh/install | bash && ~/.bun/bin/bun upgrade --canary
git clone https://github.com/lidge-jun/opencodex.git
cd opencodex && ~/.bun/bin/bun install
~/.bun/bin/bun run src/cli/index.ts start
```

**Windows (PowerShell)：**

```powershell
irm bun.sh/install.ps1 | iex; bun upgrade --canary
git clone https://github.com/lidge-jun/opencodex.git
cd opencodex; bun install
bun run src/cli/index.ts start
```

从源码安装会运行带有 Bun canary 的最新 `dev` 分支。内存所有权补丁、运行时 GC 改进以及未发布的修复程序会先在此处提供，之后才会进入 npm 包。

</details>

打开 **http://localhost:10100** 并在 Web 仪表盘中配置所有内容 — 添加提供商（40+ 内置提供商，或任何兼容 OpenAI 的端点）、选择模型、管理账户。`ocx gui` 可随时重新打开仪表盘。
它还可以为 Codex 认证管理 **ChatGPT 账户池**。添加多个 ChatGPT / Codex 账户，在仪表盘中刷新其 5 小时 / 每周 / 30 天配额。在配额路由下，新会话可以使用使用率最低的健康账户；轮询和优先填满策略则使用各自的策略。现有 Codex 线程通常会保持对启动它们的账户的亲和性，因此长时间的 SSH、tmux 或移动端连接会话不会在对话中途切换账户 — 但配额重新评估、故障转移、账户排除、亲和性过期或 401/403 和 429 恢复可能会重新绑定它们。当某个账户（通常是你的 Codex Desktop 登录账户）应仅在其它账户耗尽后才被使用时，可以为账户设置选择顺序。

### 对于代理

```bash
npm install -g @bitkyc08/opencodex
ocx start     # 或 `ocx service`
ocx init      # 交互式设置：写入 ~/.opencodex/config.json 并配置 Codex
```

`ocx init` 不会启动代理；请先启动它（或之后启动 — 两种顺序均可，但像 `ocx provider add` 和 `ocx combo set` 这样的无头命令会与**运行中的**代理通信，并在代理不可达时以非零状态退出）。`ocx status` / `ocx doctor` / `ocx health` 报告运行状态。

> **安装或运行 opencodex 的代理：** 请阅读
> [`AGENTS_INSTALL.md`](./AGENTS_INSTALL.md)。交互式 `ocx start` 可能会询问一次是否要为该仓库加星标 — 这是用户的决定，绝不是代理的决定。CLI 会抑制代理驱动运行的提示，API 会以 `403 agent_consent_required` 拒绝它们。

## 支持平台

| 操作系统 | 状态 | 服务管理器 |
|---|---|---|
| macOS (arm64 / x64) | 完全支持 | launchd |
| Linux (x64 / arm64) | 完全支持 | systemd（用户单元） |
| Windows (x64) | 完全支持 | 任务计划程序（隐藏）/ 可选原生服务（`--native`，WinSW） |

需要 [Node](https://nodejs.org) 18+。Bun 运行时在 `npm install` 时捆绑 — 无需单独安装 Bun，Windows 上无需 WSL。如果 npm 阻止了捆绑运行时的安装脚本，请参阅[安装文档](https://opencodex.me/getting-started/installation/)。

## 亮点

- **将任何 LLM 与 Codex、Claude Code、Claude Desktop 和 Grok Build 配合使用** — 开箱即用 40+ 提供商，每个都保留其原生 UI。
- **安全地池化 ChatGPT 账户** — 线程亲和性、感知配额的自动切换、冷却和故障关闭认证处理。
- **组合（Combos）** — 一个虚拟模型 ID，可在提供商之间进行故障转移或加权轮询。请参阅[组合指南](https://opencodex.me/guides/combos/)。
- **在任何模型上使用子代理** — 在 Codex 的子代理选择器中启用功能路由模型，支持 v1/v2 表面控制和回退链。请参阅[子代理指南](https://opencodex.me/guides/sub-agent-surface/)。
- **登录一次，跳过 API 密钥** — 支持 xAI、Anthropic 和 Kimi 的 OAuth；或转发 `codex login`、粘贴密钥，或使用 `${ENV_VAR}` 引用。
- **Web 搜索和视觉辅助功能** — 非 OpenAI 模型可通过基于你的 ChatGPT 登录的辅助功能获得真实的 Web 搜索和图像理解能力。
- **查看正在发生的事情** — 仪表盘显示提供商、OAuth 状态、模型选择以及带有缓存令牌计数的实时请求日志。
- **干净退出，零残留** — `ocx stop` 将 Codex 恢复为其原始配置。
- **有界内存所有权** — 每个长期缓存、环形缓冲区和协议转换存储都有有限的容量上限、字节预算或主动协调机制。配置重新加载后，不会有无界的 `Map` 或 `Set` 存留。

<details>
<summary>内存所有权详情</summary>

OpenCodex 跟踪 36 类进程保留状态。每个类别都有文档化的边界：

- **12 个保留存储**（请求日志、调试环形缓冲区、图像缓存、模型缓存、视觉描述、光标数据块、响应续传等）按字节核算，并由应用拥有的内存预算（默认 256 MiB）驱逐。
- **4 个观察缓冲区**（转换器累加器、图像/OAuth/Grok 尾部）监控进行中的字节压力，但不进行驱逐。
- **24 个状态存储注册**处理过期清理（60 秒间隔）和配置代际协调，以便移除过期的提供商/账户密钥。
- **路径和指纹备忘录**（工作区元数据、加固身份、安装盐值、模式提示能力）使用插入顺序 LRU 上限（8–128 条目）。
- **模型缓存代际墓碑**在协调后删除；全局代际递增可防止过期的进行中发现重新填充已移除的提供商。
- **Lab 事件 ID 去重**在磁盘上的账本锁下运行，没有进程级 RAM 索引。

运行 `GET /api/system/memory`（使用管理员令牌）以检查实时的保留字节数、驱逐计数器和看门狗样本。

</details>

## 模型路由

使用 `provider/model` 语法定位任何已配置的提供商和模型：

```bash
codex -m "anthropic/claude-opus-5" "解释这个堆栈跟踪"
codex -m "google/gemini-3-pro" "为 auth.ts 编写单元测试"
codex -m "ollama/llama3" "重构这个函数"
```

省略 `provider/` 前缀以使用默认提供商或按模型名称模式自动匹配。包含 `/` 的提供商模型 ID 会以内部斜杠别名化为 `-` 的形式暴露；原始的完整斜杠形式也仍然有效。详情：[模型路由文档](https://opencodex.me/guides/model-routing/)。

## 提供商与适配器

OpenAI（ChatGPT 登录或 API 密钥）、Anthropic、Google Gemini、xAI、Kimi、Azure OpenAI、Ollama（本地 + Cloud）、Cursor（实验性）以及所有兼容 OpenAI 的端点 — 此外还有 DeepSeek、Groq、OpenRouter、Together、Fireworks、Cerebras、Mistral、Hugging Face、NVIDIA NIM、MiniMax、Qwen Cloud、SiliconFlow 等。完整列表：`ocx init` 或[提供商文档](https://opencodex.me/guides/providers/)。

## CLI

```bash
ocx init                       # 交互式设置（写入配置，配置 Codex，提供 shim）
ocx start [--port 10100]       # 在前台启动代理
ocx stop                       # 停止并恢复原生 Codex
ocx service [install|start|stop|status|uninstall|remove]  # 后台服务
ocx codex-shim install         # 每当 `codex` 启动时按需启动代理
ocx health [--json]            # 检查代理即时存活状态
ocx ready [--json] [--wait [--timeout <seconds>]]  # 检查同步后就绪状态
ocx status                     # 代理是否在运行？
ocx gui                        # 打开 Web 仪表盘
ocx provider <...>             # 管理提供商（列表/添加/编辑/测试/移除）
ocx account <...>              # 管理 ChatGPT 账户和 API 密钥池
ocx combo <...>                # 管理故障转移 / 轮询组合
ocx v2 <...>                   # 多代理 v1/v2 表面控制
ocx update [--tag preview]     # 更新 opencodex
```

未固定端口的启动可能会在首选端口被占用时选择另一个空闲端口；显式指定 `--port` 则不会跳转。完整参考：[CLI 文档](https://opencodex.me/reference/cli/)。

### 健康与就绪状态

`GET /healthz` 报告代理的即时存活状态。未经身份验证的 `GET /readyz` 端点报告同步后的就绪状态，并返回清理后的 JSON 身份 `{service, version, uptime, pid, port, status}`。当 `status` 为 `ready` 时返回 `200`；`pending` 和终态 `failed` 返回 `503`，并带有 `Retry-After: 1`。

`ocx ready [--json] [--wait [--timeout <seconds>]]` 默认执行一次探测。`--wait` 默认轮询最多 45 秒，但在观察到终态 `failed` 时立即退出；`--timeout <seconds>` 设置 1–300 秒的限制，需要 `--wait`，且仅接受正整数。CLI `--json` 输出为 `{ready, status, pid, port}`，其中 `status` 为 `ready`、`pending`、`failed` 或 `unreachable`。

| 退出码 | 结果 |
| --- | --- |
| `0` | 就绪 |
| `1` | 未就绪：pending、failed、超时或不可达 |
| `64` | 无效参数 |

不支持 `/readyz` 的旧版代理会以退出码 1 故障关闭为 `unreachable`，而 `ocx health` 仍然兼容。

### 自动启动：服务 vs Shim

对于崩溃后重启的常驻代理，请使用**服务**（`ocx service`）。对于无需后台守护进程的轻量级按需启动，请使用 **shim**（`ocx codex-shim install`）。使用 `ocx service uninstall` / `ocx codex-shim uninstall` 移除它们。

### 卸载

```bash
ocx uninstall                  # 停止、移除服务/shim、恢复原生 Codex、清理状态
npm uninstall -g @bitkyc08/opencodex
```

## 远程访问

默认情况下，opencodex 绑定到 `127.0.0.1`，无需额外认证。绑定到回环地址之外（`"hostname": "0.0.0.0"`）**必须**使用 Bearer 令牌 — 如果没有 `OPENCODEX_API_AUTH_TOKEN`，代理将拒绝启动，并且每个客户端请求都必须携带该令牌作为 `x-opencodex-api-key`。详情：[配置参考](https://opencodex.me/reference/configuration/)。

## 文档

公共文档 — 安装、提供商、路由、组合、子代理、辅助功能、集成以及 CLI/配置/管理 API 参考 — 均基于 [`docs-site/`](./docs-site) 构建，并发布到 **[opencodex.me](https://opencodex.me/)**。

维护者的权威说明位于 [`structure/`](./structure) 下，贡献者设置位于 [`CONTRIBUTING.md`](./CONTRIBUTING.md)，安全报告位于 [`SECURITY.md`](./SECURITY.md)。请通过 [GitHub 私有漏洞报告](https://github.com/lidge-jun/opencodex/security/advisories/new) 私下报告未公开的漏洞，而不是通过公开 Issue。

## 开发

源码开发需要在你的 `PATH` 上有 `bun` CLI。这与已发布 npm 包捆绑的 Bun 运行时是分开的，后者仅由已安装的 `ocx` 命令使用。

```bash
git clone https://github.com/lidge-jun/opencodex.git
cd opencodex
bun install
bun run typecheck
bun run test
```

请参阅 **[贡献指南](./CONTRIBUTING.md)**。

## 免责声明

opencodex 是一个独立的、社区维护的项目，**与 OpenAI、Anthropic 或任何其他提供商无关联，也未获得其认可**。

某些提供商 — 尤其是 Anthropic (Claude) — 可能会暂停或限制通过第三方代理路由 API 流量的账户。**使用风险自负 (U