---
title: 贡献指南
description: 开发 opencodex — 环境搭建、项目布局、约定规范，以及如何添加提供商或适配器。
---

## 环境搭建

源码开发需要在你的 `PATH` 中安装 `bun` CLI。发布的 npm 包为用户捆绑了自身的 Bun 运行时，但此仓库的脚本通过你本地安装的 Bun 来运行。

```bash
git clone https://github.com/lidge-jun/opencodex.git
cd opencodex
bun install
bun run dev:proxy    # 以开发模式运行代理 API
bun run dev:gui      # 仪表盘开发服务器（在另一个终端中运行）
bun run typecheck    # bun x tsc --noEmit
bun run test         # bun test ./tests/
```

`bun run dev` 仍然是 `bun run dev:proxy` 的别名。仪表盘开发服务器是 `bun run dev:gui`；打包后的仪表盘（位于 `GET /`）由 `bun run build:gui`（输出到 `gui/dist`）生成。

## 构建与测试命令

根包是 Bun 原生 TypeScript；没有单独的服务器编译步骤。请使用仓库内已提交的脚本，以便本地命令与 CI 保持一致：

```bash
bun run typecheck                 # 严格的 TypeScript 检查
bun run test                      # 运行完整的 tests/ 测试套件
bun test tests/router.test.ts     # 运行指定的测试文件
bun run build:gui                 # Vite GUI 构建 + 打包准备
bun run privacy:scan              # CI 使用的凭据/隐私扫描
bun run prepare:package           # 刷新包启动器/资源
```

大多数测试是扁平的 `tests/*.test.ts` Bun 测试。`tests/helpers/` 包含共享的测试夹具，`tests/e2e-style/` 包含更广泛的原生兼容性场景。请在你所更改的子系统的现有测试附近添加有针对性的回归测试；对于共享路由、适配器、配置或服务器行为的更改，请运行完整的测试套件。

你正在阅读的文档站点位于 `docs-site/`（基于 Astro + Starlight）：

```bash
cd docs-site && bun install && bun dev
```

## 文档发布

公开文档发布到 GitHub Pages，地址为 <https://opencodex.me/>。`.github/workflows/deploy-docs.yml` 工作流在推送到 `main` 分支且涉及 `docs-site/**` 或工作流本身时运行，构建 `docs-site` 并部署生成的站点。在推送文档更改之前，请运行：

```bash
cd docs-site
bun install --frozen-lockfile
bun run build
```

## CI 与发布

GitHub Actions 有意保持精简：

- **跨平台 CI**（`.github/workflows/ci.yml`）在拉取请求和推送到 `main` 分支且涉及运行时、测试、包、脚本、TypeScript 或工作流文件时运行。其 Bun 矩阵涵盖 Linux、Windows 和 macOS，包括安装、类型检查、测试、隐私扫描、发布辅助构建冒烟测试、GUI 构建和 `ocx help`。第二个三操作系统通道通过使用包捆绑的运行时，证明了 npm 全局安装无需单独安装 Bun 也能正常工作。
- **发布**（`.github/workflows/release.yml`）是手动触发的。它不作为第二个完整的 CI 流水线；在试运行或发布之前，它要求确切的发布提交（`GITHUB_SHA`）已经成功通过跨平台 CI 运行。
- **过期的 needs-info**（`.github/workflows/stale-needs-info.yml`）每天在默认分支上运行。标记为 `needs-info` 且 14 天无活动的开放 Issue 会收到警告；再闲置 7 天后，它们将作为“不计划”关闭。任何更新都会清除过期警告。为了保持长期进行的工作开放，请移除 `needs-info` 标签（例如，将 Issue 提升为 `roadmap` 时）。
- **Issue 质量**（`.github/workflows/enforce-issue-quality.yml`）验证新建和编辑的 Issue 的模板结构，应用类型标签（`bug`、`enhancement`、`provider-compatibility`、`documentation`），并根据表单的 Area 字段以及轻量级的标题/摘要启发式规则添加正交的 **area** 标签：`provider`、`account-pool`、`catalog`、`gui`、`cli`、`proxy`、`platform`、`streaming`、`tools`、`install` 和 `service`。类型/流程标签保持独立，以便你可以过滤 `bug` + `account-pool` 而不会混淆这些维度。优先使用 Area 下拉菜单，而不是发明每个提供商的标签。Area: Documentation 不会添加第二个区域标签（文档表单已预置 `documentation`）。维护者可以在工作流部署到默认分支后，使用 `workflow_dispatch` 的 `backfill_open_areas` 操作将所有开放 Issue 重新应用区域标签。

使用辅助脚本进行发布：

```bash
bun run release <version>           # 提交/推送版本号提升；发布工作流默认是试运行
bun run release <version> --publish # 在理解 CI 门控的试运行后发布
bun run release:watch               # 监视最新的 Release 工作流运行
```

## 分支

- `dev` — 唯一的集成目标分支。请在此分支上发起你的 Pull Request。
- `main` — 仅用于发布。它通过维护者控制的从 `dev` 分支的提升来移动；请勿针对它发起功能 Pull Request。
- `preview` — 预发布轨道。

承载 Go 原生移植的 `dev2-go` 分支已经退役，随之而来的双轨并行策略也已结束。其历史以只读方式发布在 [lidge-jun/opencodex-go-archive](https://github.com/lidge-jun/opencodex-go-archive)。`dev` 分支上的 Bun 原生 TypeScript 是唯一的运行时路线。

欢迎变基 Pull Request。将过时的分支更新到当前 HEAD 是正常的贡献行为，而非噪音——请在描述中注明源提交。

## Pull Requests

- 目标分支为 **`dev`**。请勿针对 **`main`** 分支发起功能或修复 Pull Request。
- 从当前 **`dev`** 分支的最新提交创建新分支，而不是从 **`main`** 分支。必需的 **`enforce-target`** 检查会拒绝那些合并基础位于 **`main`** 分支最新提交、而分支远落后于 Pull Request 基础分支的提交（参见 #644 中的失败模式）。
- 编写真实的描述：包含 **Summary**（更改内容和原因）以及 **Test plan**（或等效内容）。空描述、仅占位符文本以及使用转义 `\n` 而非真实换行的描述将无法通过检查。
- 如果标题或描述中提到 `gui`，请在描述中包含 UI 更改的截图；`enforce-target` 检查会在描述编辑后重新运行，直到截图存在。
- 此仓库中的工作流更改使用 **`pull_request_target`**。更新后的强制逻辑仅在工作流提升到仓库默认分支后才会生效——这与 #631 中记录的运维注意事项相同。

## 项目维护者

当前的维护者、他们的职责以及审查和合并策略记录在 [`MAINTAINERS.md`](https://github.com/lidge-jun/opencodex/blob/main/MAINTAINERS.md) 中。仓库及安全敏感路径的 GitHub 审查所有权在 `.github/CODEOWNERS` 中声明。

## 约定规范

- **仅使用 ES Modules**（`import`/`export`），TypeScript，`strict` 模式。保持 `bun x tsc --noEmit` 无错误。
- **每个文件最多约 500 行** — 按职责拆分（`web-search/` 和 `vision/` 侧车模块是小型、专注模块位于单个 `index.ts` 之后的好例子）。
- **在边界处处理异步错误** — 侧车模块绝不向请求路径抛出异常；它们会优雅地降级为标记。
- **结构单一事实来源（SOT）** — 当前维护者的不变量位于 `structure/` 中。将公开的用户工作流保留在 `docs-site/` 中，将历史调查笔记保留在 `docs/` 中。
- **保留导出** — 其他模块可能依赖它们。

## 向目录添加提供商

所有提供商选择器和种子数据都源自规范注册表（`src/providers/registry.ts`）：

```ts
{
  id: "my-provider",
  label: "My Provider",
  baseUrl: "https://api.example.com/v1",
  adapter: "openai-chat",
  authKind: "key",
  dashboardUrl: "https://example.com/keys",
  models: ["model-a", "model-b"],
  defaultModel: "model-a",
  noVisionModels: ["model-a"],   // 纯文本模型 → 视觉侧车模块描述图像
},
```

`src/providers/derive.ts` 将该条目提供给 `ocx init`、`ocx provider`、仪表盘预设、API 密钥登录和 OAuth 配置种子。`enrichProviderFromCatalog()` 将模型元数据和能力分类复制到保存的提供商配置中。OAuth 协议实现仍然位于 `src/oauth/`；仅注册表元数据并不构成 OAuth 流程。

### 规范预设所需的证据

注册表条目是一项持续维护的承诺：opencodex 会发送用户 API 密钥到该目标地址。因此，预设需要一手来源的证据，而不仅仅是一条可用的代码路径。添加或提升提供商状态的 Pull Request 必须在描述中提供以下所有内容：

- **文档化的 OpenAI 兼容端点。** 链接供应商自己的 API 参考文档，指向聊天端点；如果条目设置了 `liveModels: true`，还需链接其经过认证的模型发现端点（通常是 `GET /v1/models`）。通过的夹具测试不能替代此要求：它证明的是我们的代码结构，而不是上游契约。
- **服务条款和运营法律实体。** 空白或占位符的法律页面无法确定谁在运营该端点，也无法确定用户流量在何种条款下被处理。
- **聚合商的分销或路由授权。** 销售 Claude、GPT、Gemini 或其他第三方模型访问权限的网关应展示其路由到这些模型的服务商的授权。用户将内置预设视为经过维护的路由，而非未经核实的转售商。
- **指定的维护负责人。** 说明当基础 URL、认证或目录契约发生变化时由谁更新预设，以及如何报告故障。
- **可引用的验证日期。** 记录主要来源及其被检查的日期，方式与 `src/providers/free-directory.ts` 中的 `lastVerified` 相同。未经验证的行上的日期声称了无人提供的来源证明。

欢迎贡献者添加自己的服务，当前几个预设就是这样加入的。请在 Pull Request 描述中披露关联关系，以便审查者权衡；关联关系不是拒绝的理由，也不会降低证据标准。

当证据不完整时，诚实的做法是将其作为 `src/providers/free-directory.ts` 中的参考行，而不是放入规范注册表。目录行带有明确的 `verification` 等级（`official`、`primary`、`unverified`）并且是惰性的：用户仍然可以通过自定义 OpenAI 兼容流程访问该服务，而 opencodex 则避免宣传其无法背书的预设。一旦上述证据存在，再将此行提升到注册表。

## 添加适配器

在 `src/adapters/` 中实现 `ProviderAdapter`（参见 [适配器](/reference/adapters/)），在 `src/adapters/registry.ts` 中注册其工厂，并将其输出桥接到内部的 `AdapterEvent`。`src/server/adapter-resolve.ts` 在委托给注册表之前选择有效的协议。复用 `image.ts` 处理图像，并遵循 `openai-chat.ts` 处理普通的流式/工具调用；仅在适配器负责传输重试时使用 `fetchResponse`，或者为真正双向传输（如 Cursor）使用 `runTurn`。在 `tests/` 下添加有针对性的测试，并且当工厂属于公共包 API 时，从 `src/index.ts` 导出它。

## 在声称完成之前进行验证

运行能证明你的更改的最窄命令——类型检查使用 `bun run typecheck`，行为验证使用有针对性的 `bun test tests/<name>.test.ts` 或运行时探针，然后根据受影响的表面运行更广泛的检查门禁。opencodex 倾向于小而可验证的提交，而非大批量提交。