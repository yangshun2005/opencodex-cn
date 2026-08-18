---
title: 贡献指南
description: opencodex 的开发环境、配置、规范，以及如何添加提供商与适配器。
---

## 环境搭建

```bash
git clone https://github.com/lidge-jun/opencodex.git
cd opencodex
bun install
bun run dev:proxy    # 开发模式的代理 API
bun run dev:gui      # 仪表盘开发服务器（在另一个终端中运行）
bun run typecheck    # bun x tsc --noEmit
bun run test         # bun test ./tests/
```

`bun run dev` 仍然是 `bun run dev:proxy` 的别名。仪表盘开发服务器通过 `bun run dev:gui` 启动，而通过 `GET /` 提供的包仪表盘则使用 `bun run build:gui` 构建，并输出到 `gui/dist` 目录。

## 构建与测试命令

根包使用 Bun 原生 TypeScript，无需单独编译服务器的步骤。使用仓库中定义的脚本，可以确保本地运行与 CI 环境保持一致。

```bash
bun run typecheck                 # 严格的 TypeScript 检查
bun run test                      # 运行 tests/ 下的完整测试套件
bun test tests/router.test.ts     # 运行特定测试文件
bun run build:gui                 # Vite GUI 构建 + 包准备
bun run privacy:scan              # CI 中使用的凭据/个人信息检查
bun run prepare:package           # 更新包启动器/资源文件
```

大多数测试是位于 `tests/*.test.ts` 的 Bun 测试。共享的测试夹具位于 `tests/helpers/`，更广泛的原生等价性场景位于 `tests/e2e-style/`。请在您修改的子系统的现有测试附近添加针对性的回归测试。如果您修改了共享路由、适配器、配置或服务器行为，请同时运行完整的测试套件。

您正在阅读的文档站点位于 `docs-site/` 目录（基于 Astro + Starlight）。

```bash
cd docs-site && bun install && bun dev
```

## 文档部署

公开文档发布在 GitHub Pages 的 <https://opencodex.me/ja/> 上。
`.github/workflows/deploy-docs.yml` 工作流会在 `main` 分支推送且 `docs-site/**` 或工作流本身发生变更时触发。它会构建 `docs-site`，然后部署生成的站点。在推送文档更改之前，请运行以下命令：

```bash
cd docs-site
bun install --frozen-lockfile
bun run build
```

## CI 与发布

GitHub Actions 仅执行必要的工作。

- **跨平台 CI**（`.github/workflows/ci.yml`）在针对运行时、测试、包、脚本、TypeScript 或工作流文件有变更的 Pull Request 以及推送到 `main` 分支时运行。Bun 矩阵会在 Linux、Windows 和 macOS 上检查安装、类型检查、测试、隐私扫描、发布辅助构建冒烟测试、GUI 构建以及 `ocx help` 命令。另外，三个独立的操作系统任务会使用打包的运行时，以验证无需单独安装 Bun 即可进行 npm 全局安装。
- **发布**（`.github/workflows/release.yml`）为手动触发。它并非第二个完整的 CI 流水线，而是在 dry-run 或实际发布前，验证跨平台 CI 是否已针对确切的发布提交（`GITHUB_SHA`）成功运行。

发布时请使用辅助脚本。

```bash
bun run release <version>           # 提交并推送版本号变更，发布工作流默认为 dry-run
bun run release <version> --publish # 确认 CI 门控的 dry-run 后，执行实际发布
bun run release:watch               # 监控最近的 Release 工作流运行状态
```

## 分支

- `dev` — 唯一的集成分支。所有 PR 都应提交到此分支。
- `main` — 仅用于发布。只有维护者从 `dev` 分支提升时才会更新。请勿直接向此分支提交功能 PR。
- `preview` — 预发布版本分支。

曾负责 Go 原生移植的 `dev2-go` 分支已废弃，同时维护两条集成线的策略也已终止。相关历史以只读方式保留在 [lidge-jun/opencodex-go-archive](https://github.com/lidge-jun/opencodex-go-archive)。目前，`dev` 分支上的 Bun 原生 TypeScript 是唯一的运行时主线。

我们欢迎 Rebase PR。将旧分支变基到当前 head 是常规贡献，而非噪音。请在 PR 描述中注明原始提交。

## 规范

- **仅使用 ES Modules**（`import`/`export`）、TypeScript、`strict` 模式。请保持 `bun x tsc --noEmit` 检查无错误。
- **每个文件最多约 500 行** — 请按职责拆分。`web-search/` 和 `vision/` 侧车模块是很好的例子：它们在一个 `index.ts` 之后放置小而专注的模块。
- **在边界处理异步错误** — 侧车模块不应向请求路径抛出错误，而应使用适当的标记进行降级。
- **结构单一事实来源** — 当前的维护不变量放在 `structure/` 目录。公开的用户工作流文档放在 `docs-site/`，过去的研究/诊断记录放在 `docs/`。
- **保留导出** — 其他模块可能依赖这些导出。

## 向目录添加提供商

所有提供商选项和种子数据均源自规范注册表（`src/providers/registry.ts`）。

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
  noVisionModels: ["model-a"],   // 纯文本模型 → 视觉侧车模块负责描述图像
},
```

`src/providers/derive.ts` 会将这些条目提供给 `ocx init`、`ocx provider`、仪表盘预设、API 密钥登录以及 OAuth 配置种子。`enrichProviderFromCatalog()` 会将模型元数据和能力分类复制到保存的提供商配置中。OAuth 协议实现仍位于 `src/oauth/`。仅添加注册表元数据不会生成 OAuth 流程。

## 添加适配器

在 `src/adapters/` 中实现 `ProviderAdapter`（参见[适配器](/ja/reference/adapters/)），在 `src/server/adapter-resolve.ts` 中注册其名称，然后将其输出桥接到内部的 `AdapterEvent`。对于图像处理，请复用 `image.ts`；对于常见的流式/工具调用，请参考 `openai-chat.ts`。仅当适配器自身负责发送重试时，才使用 `fetchResponse`；对于像 Cursor 那样的真实双向传输，请使用 `runTurn`。在 `tests/` 下添加针对性的测试，如果该工厂函数属于公开包 API，请同时从 `src/index.ts` 中导出。

## 在声称完成前进行验证

请从能证明您更改的最精简命令开始。类型检查使用 `bun run typecheck`，功能验证使用针对性的 `bun test tests/<name>.test.ts` 或运行时探针，然后根据影响范围运行更广泛的检查。opencodex 偏好小而可验证的提交，而非大型批量提交。