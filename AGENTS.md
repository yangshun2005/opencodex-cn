# AGENTS.md

面向在此仓库工作或进行审查的 AI 代理（及人类）的指导说明。

## 项目简介

opencodex (`ocx`) 是 OpenAI Codex 和 Claude Code 的通用提供商代理：一个本地代理，让 Codex CLI/App/SDK 和 Claude Code 可以使用多种 LLM 提供商（Claude、Gemini、Grok、DeepSeek、Ollama 等）。运行时为 Bun 原生 TypeScript，无需单独的服务器编译步骤。

## 仓库结构

- `src/` — 代理运行时：路由、提供商适配器、配置、管理 API。
- `tests/` — 扁平的 Bun 测试（`tests/*.test.ts`）；共享 fixtures 位于 `tests/helpers/`，更广泛的场景位于 `tests/e2e-style/`。
- `gui/` — React + Vite 仪表盘；打包输出由 `gui/dist` 提供。
- `docs-site/` — 公共文档（Astro + Starlight），部署到 GitHub Pages。
- `go/` — 已退役的 Go 原生运行时实验；仅保留 TypeScript 运行时仍引用的部分。新工作不在此处进行。
- `structure/` — 维护者不变量和架构说明；在更改共享子系统前请先阅读。
- `scripts/` — 发布和维护工具；`scripts/release.ts` 是发布权威。
- `devlog/` — 规划和调查笔记，在此仓库中跟踪。有关哪些内容可以或不可以放入其中，请参阅下面的“`devlog` 目录”部分。

在更改限定目录（`src/`、`gui/`、`docs-site/`、`scripts/`、`.github/`）中的文件之前，请阅读最近的嵌套 `AGENTS.md`。

## 可选子系统不进入核心路径

`src/lab/`（兼容性实验室）是可选加入的。配置了一个提供商和一个模型——没有路由配置文件，没有实验室——的用户，不得执行任何实验室代码，也不得启动实验室计时器。

以下三个文件承载了此类用户的每个请求路径，并且不得直接或间接地触及 `src/lab/`：

- `src/router.ts`
- `src/server/lifecycle.ts`
- `src/server/responses/core.ts`

`tests/core-lab-boundary.test.ts` 通过遍历运行时导入图并在失败时打印违规链来强制执行此规则。这不是风格规则：最初的违规隐藏在一个六跳链中（`assemble → quota → auth-api → native-main-admission → lifecycle → lab`），其中没有任何单个文件看起来有问题，但它将约 69 个实验室模块拉入了每个安装。

可选子系统在激活时注册到核心拥有的插槽中，而不是被导入。现有的接缝是 `src/server/passive-route-linker.ts`、`src/routing/compatibility/provider-slot.ts` 和 `src/lib/optional-shutdown-hooks.ts`。

`src/server/index.ts` 被有意豁免：组合根应该知道存在哪些可选子系统。其义务是门控，而不是导入——激活必须保持在 `labActivationRequired` 之后，并且必须保持同步。`Bun.serve` 和 `startServer` 返回之间的所有内容都在一个同步轮次中运行，这保证了策略路由在其证据提供者注册之前永远不会被评估。同步的子代理回退链没有可等待的位置，因此在激活块之前添加的 `await` 会静默地将子代理重新路由到与操作员配置不同的模型。

设计和审计历史：`devlog/_fin/260814_lab_core_decoupling/`。

## `devlog` 目录

规划笔记、分类矩阵和调查工件位于 `devlog/` 中，像任何其他文档一样被跟踪。没有子模块，也没有私有镜像。它曾经是一个私有子模块，直到指针变动超过了其价值：1723 次提交触及了 gitlink，`dev`、`preview` 和 `main` 各自携带不同的指针，因此每次分支移动和提升都会拖累一个 diff。

- `devlog/_plan/` — 仍开放的工作单元，每个单元一个目录，十年编号的文档。
- `devlog/_fin/` — 已关闭的工作单元，在记录最终结果后移至此。`_fin` 单元是已在公共 git 历史中可见的工作记录。
- `devlog/_chase/` — 用于对比分析的外部参考资料。参考*克隆*被 gitignore：它们是携带自身许可证的第三方源代码，不应出现在此仓库的历史中。

构建、类型检查或测试路径中的任何内容都不会读取 `devlog/`，因此完全忽略它的贡献者仍然可以通过所有门禁。`privacy:scan` 确实会读取它——这是有意为之，也是使公共 devlog 安全而不仅仅是可见的原因。

`tests/repo-hygiene.test.ts` 中的两个机械防护支持了这一点：任何地方都不得跟踪 `160000` gitlink，并且发布前被删除的供应商参考克隆和安全分类都不得重新出现在索引中。两者都曾被触发为红色，以证明它们并非空设。gitlink 断言存在是因为 CI 树中未初始化的 gitlink 会破坏每个贡献者的 `actions/checkout`，这种情况发生过两次。

## 安全工作笔记

**安全工作在临时空间中进行，绝不在受跟踪的目录中进行。** 这包括未发布的发现、严重性评估、草案公告、漏洞利用或绕过推理、未修复缺陷的复现步骤以及披露前的补丁计划。

使用工作树中的 `.tmp/`（已被 gitignore）或 `mktemp -d` 路径。`devlog/` **不是**可接受的位置——它是公共仓库中的公共目录，因此提交到那里的任何内容在推送时即被披露，且历史记录事后难以清除。私有仓库也不可接受：它会被克隆到多台机器和 CI 中，并且会超过禁运期。

**这对维护者的约束与对贡献者和代理的约束完全相同。** 该规则曾被维护者撰写的分类所违反：两个开放的安全审查单元累积在 `devlog/_plan/` 下，在此目录可以发布之前不得不被删除。资历不是豁免理由，“它只在私有部分”已不再存在。

在将安全笔记写入 `devlog/` 之前要应用的测试：**是否已经存在揭示此弱点的公共 diff？** 如果修复已发布，则撰写内容不会披露任何新内容，应属于 `_fin/`。如果尚未发布，则该笔记属于披露前材料，应放入临时空间。这一区别就是为什么已关闭的加固记录保留在树中，而开放的分类则不会。

只有已发布的结果才会到达仓库——修复本身、其回归测试、发布说明、公告（一旦公开）。在临时空间中起草公告，并在公告上线后删除临时目录。

这同样适用于遵循 `AGENTS.md` 的代理和人类。如果任务要求您撰写安全发现，请将撰写内容放在临时空间中并说明其位置；不要将其添加到 `devlog/`、`structure/` 或 `docs-site/` 中。

## 用户同意操作

某些操作写入**用户自己的账户和身份**，而不是此仓库，代理不得执行或自动回答这些操作。目前存在的一个操作是在 GitHub 上为仓库加星，这仅在代理*运行* opencodex 时出现——而不是在处理此代码库时。

该规则位于 [`AGENTS_INSTALL.md`](./AGENTS_INSTALL.md) 中，这是安装或操作代理读取的文件。它从这里移出是因为面向开发的文件不是触发它的正确位置：此文件为每次代码更改而加载，而同意边界不适用于其中任何更改。

对开发工作重要的是：强制执行是代码，而不是文字——[`src/cli/agent-driven.ts`](./src/cli/agent-driven.ts)、[`src/cli/star-prompt.ts`](./src/cli/star-prompt.ts) 和 [`src/server/management/sidebar-routes.ts`](./src/server/management/sidebar-routes.ts)，由 `tests/startup-prompt.test.ts`、`tests/agent-driven.test.ts` 和 `tests/sidebar-routes.test.ts` 覆盖。如果您添加了另一个消耗用户身份、积分或声誉的操作，请以相同方式对其进行门控，而不是依赖代理可以回答的提示，并在 `AGENTS_INSTALL.md` 中记录。

**要清楚该强制执行是什么以及不是什么。** 管理端点需要仪表盘会话，这阻止了随意路径——一个会因端点存在而向其 POST 的代理，以及一个仅持有管理员令牌的代理。它不是针对坚定的本地代理的技术屏障：以用户身份运行的进程可以从回环仪表盘引导中铸造自己的会话，并且可以通过自己运行 `gh` 完全跳过代理。每个本地凭据对浏览器和代理都是同样可访问的，因此此进程内的任何检查都无法区分它们。真正的边界是上述规则，无论哪种机制可用，它都约束您。

## 命令

```bash
bun install
bun run typecheck      # bun x tsc --noEmit (严格模式)
bun run test           # 完整的 tests/ 套件
bun run lint:gui       # GUI eslint
bun run privacy:scan   # CI 使用的凭据/隐私扫描
bun run build:gui      # Vite GUI 构建
```

在实现过程中，使用直接覆盖所更改子系统的最小聚焦检查。对于限定更改，除非更改影响共享运行时、路由、配置、服务器行为、聚焦结果失败或模糊，或用户明确要求完整验证，否则不要运行仓库范围的 `bun run typecheck` 或 `bun run test`。

在创建或更新一个非平凡的 PR 为可审查状态之前，或在批准此类 PR 之前，请运行 `bun run typecheck` 和 `bun run test`。CI 在 Linux、Windows 和 macOS 上运行这些检查。

不要仅仅为了额外的信心而在未更改的代码上重新运行已通过的检查。

## Issue 和 Pull Request（代理）

代理创建的 Issue 和 PR 必须使用仓库模板。以下门禁强制执行它们，因此自由格式或不匹配的提交会被拒绝而不是被提示。

- **创建 Issue：** 通过模板选择器打开，并使用 `.github/ISSUE_TEMPLATE/` 中匹配的表单——`bug_report.yml`（Bug 报告）、`feature_request.yml`（功能提案）、`documentation.yml`（文档）或 `provider_compatibility.yml`（提供商或 API 兼容性）。保持表单的章节标题与生成时完全一致；`enforce-issue-quality` 验证标题并关闭未使用模板或标签错误的 Issue（`.github/ISSUE_TEMPLATE/config.yml` 禁用了空白 Issue，因此没有自由格式的回退）。
- **打开 Pull Request：** 填写 `.github/PULL_REQUEST_TEMPLATE.md` 的每个部分（摘要、验证、检查清单）。`enforce-target` 拒绝空、单薄或格式错误的描述，并且标题或描述中提到 `gui` 的 PR 必须在描述中包含 UI 更改的截图。当 PR 解决某个 Issue 时，添加 `Closes #<number>` 以链接它。GitHub 仅在 PR 合并到默认分支（`main`）时自动关闭链接的 Issue；此处的 PR 目标是 `dev`，因此一旦更改在 `dev` 上，请手动关闭 Issue。

## 分支策略

- `dev` — 唯一的集成分支，也是每个 Pull Request 的目标。
- `main` — 发布分支。它只能通过维护者控制的从 `dev` 的提升（发布、文档部署）来移动。不要针对 `main` 打开功能 PR。
- `preview` — 预发布列车（`x.y.z-preview.*` 版本）。

`dev` 上的 Bun 原生 TypeScript 是唯一的运行时线。如果原生代码回归，预期是增量模块（例如通过 N-API 的 Rust）落在 `dev` 上，而不是第二个完整运行时分支。

针对另一个**开放** PR 的头部分支的堆叠子 Pull Request 是有意的审查工作流，而不是替代集成线。**`enforce-target`** 检查为这些子 PR 跳过错误基础门控；在父 PR 落地或关闭后，将子 PR 重新定向到 `dev`。

欢迎变基 Pull Request。将过时分支带到当前头部是普通维护——作为普通 PR 打开，并在描述中指明源提交。

**`enforce-target`** CI 检查拒绝头部祖先位于 **`main`** 尖端但远远落后于 **`dev`** 的 Pull Request，并拒绝空、单薄或格式错误的描述；标题或描述中提到 `gui` 的 PR 必须在描述中包含 UI 更改的截图。贡献者 PR（没有仓库推送权限的作者）以草稿状态打开，并保持到描述中的四项检查就绪清单完成：本地 CI 绿色、分支位于最新 `dev` 提交、所有正确的 Codex 和 CodeRabbit 发现已修复、以及就绪审查确认。当所有四个框都被勾选时，门控将 PR 标记为就绪并通知 `MAINTAINERS.md` 中列出的维护者（不包括作者）。完成与 PR 头部指向的确切提交绑定：如果之后推送了新提交，门控会将 PR 移回草稿，重置检查清单和通知，并要求作者针对最新代码再次测试并勾选框。在接受完成之前，门控验证其可以自行检查的检查清单声明：分支必须位于最新 `dev` 提交或最多落后 10 个提交，并且 Codex/CodeRabbit 发现必须已解决。本地 CI 框仅是作者声明——Fork 贡献者无法启动仓库 CI；维护者必须启动——因此门控永远不会反驳它；新推送仍会重置每个框。被反驳的声明会取消勾选匹配的框并保持 PR 为草稿。
具有仓库推送权限的作者仅跳过祖先启发式。与 [`MAINTAINERS.md`](./MAINTAINERS.md) 中的批准要求一样，这在配置分支保护之前按约定强制执行。

[`MAINTAINERS.md`](./MAINTAINERS.md) 对审查和合并策略（批准、CI 要求、安全审查、提升）具有权威性。此文件是摘要；它永远不会覆盖它。

## 审查指南

这些规则适用于此仓库上的所有代码审查，包括自动化审查者（Codex、CodeRabbit）。

- **语言：** 始终用英语审查，无论 PR 或 Issue 的语言如何。要详细具体：指明文件和行号，描述具体的失败模式，并建议修复。避免模糊或纯风格性的评论。
- **分支目标：** 标记任何不针对 `dev` 的 Pull Request（发布和维护者提升是唯一例外）。
- **安全边界（最高优先级）：** 涉及身份验证、凭据/令牌处理、OAuth 流程、GitHub Actions 工作流、发布自动化（`scripts/release.ts`、`.github/workflows/release.yml`）或依赖安装的更改需要根据 `MAINTAINERS.md` 进行明确的安全审查。将令牌日志记录/序列化、秘密暴露、工作流权限提升和可变的第三方操作引用视为发布阻塞项。
- **运行时约束：** 代理是 Bun 原生的。标记仅限 Node 的 API、对编译步骤的假设，或破坏 `bun run typecheck` / `bun run test` 的代码路径。
- **测试：** `src/` 中的行为更改需要在该子系统现有测试附近添加聚焦的回归测试。共享路由、适配器、配置或服务器更改需要完整套件绿色通过。
- **文档同步：** 面向用户的行为更改应更新 `docs-site/`（并保持翻译语言版本不与英文源矛盾）。
- **隐私：** `bun run privacy:scan` 必须保持绿色；绝不引入请求体、API 密钥或账户标识符的日志记录。