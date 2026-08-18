---
title: 参与开发
description: 开发 opencodex — 环境配置、结构、约定以及添加提供商或适配器。
---

## 环境配置

```bash
git clone https://github.com/lidge-jun/opencodex.git
cd opencodex
bun install
bun run dev:proxy    # 开发模式下的代理 API
bun run dev:gui      # 仪表盘开发服务器（另一个终端）
bun run typecheck    # bun x tsc --noEmit
bun run test         # bun test ./tests/
```

`bun run dev` 仍然是 `bun run dev:proxy` 的别名。仪表盘开发服务器为 `bun run dev:gui`；
可通过 `GET /` 访问的打包版仪表盘，由 `bun run build:gui` 命令构建（输出至 `gui/dist`）。

## 构建与测试命令

根包是 Bun 原生的 TypeScript；没有单独的服务器编译步骤。请使用仓库中的脚本，以确保本地命令与 CI 一致：

```bash
bun run typecheck                 # 严格的 TypeScript 检查
bun run test                      # 完整的 tests/ 测试套件
bun test tests/router.test.ts     # 单个测试文件
bun run build:gui                 # 使用 Vite 构建 GUI 并准备包
bun run privacy:scan              # CI 中使用的凭据/隐私检查
bun run prepare:package           # 更新包的启动器/资源
```

大多数测试是扁平的 Bun 测试 `tests/*.test.ts`。`tests/helpers/` 存放公共 fixtures，而 `tests/e2e-style/` 包含更广泛的原生对等场景。请在所修改子系统的现有测试旁边添加针对性的回归测试；如果涉及通用路由、适配器、配置或服务器行为，请运行完整测试套件。

您正在阅读的文档站点位于 `docs-site/`（Astro + Starlight）：

```bash
cd docs-site && bun install && bun dev
```

## 发布文档

公共文档发布在 GitHub Pages 上，地址为 <https://opencodex.me/ru/>。
工作流 `.github/workflows/deploy-docs.yml` 在推送到 `main` 分支且涉及 `docs-site/**` 或工作流本身时触发，构建 `docs-site` 并部署生成的站点。在推送文档更改之前，请执行：

```bash
cd docs-site
bun install --frozen-lockfile
bun run build
```

## CI 与发布

GitHub Actions 有意保持精简：

- **跨平台 CI** (`.github/workflows/ci.yml`) 在 pull request 和推送到 `main` 分支时运行，涉及运行时、测试、包、脚本、TypeScript 或工作流文件。其 Bun 矩阵覆盖 Linux、Windows 和 macOS：安装、类型检查、测试、隐私扫描、release-helper 的冒烟构建、GUI 构建以及 `ocx help`。在相同三个操作系统上的单独一条流水线确认，无需单独安装 Bun 即可进行 npm 全局安装——这得益于包内附带的运行时。
- **发布** (`.github/workflows/release.yml`) 手动触发。它不作为第二个完整的 CI 流水线；在 dry-run 或 publish 之前，它要求针对确切的发布提交 (`GITHUB_SHA`) 已有一次成功的跨平台 CI 运行。

对于发布，请使用辅助工具：

```bash
bun run release <version>           # 提交/推送版本号提升；publish 工作流默认为 dry-run
bun run release <version> --publish # 在有意识的 CI 门控 dry-run 后执行 publish
bun run release:watch               # 观察最新的 Release 工作流运行
```

## 分支

- `dev` — 唯一的集成目标。所有 PR 都应指向此分支。
- `main` — 仅用于发布。只能由维护者从 `dev` 分支推进；请勿向此分支提交功能 PR。
- `preview` — 预发布分支。

承载 Go 原生移植的 `dev2-go` 分支已关闭，双线集成策略也随之结束。其历史记录以只读方式发布在 [lidge-jun/opencodex-go-archive](https://github.com/lidge-jun/opencodex-go-archive)。现在唯一的运行时线路是 `dev` 分支中的 Bun 原生 TypeScript。

欢迎提交带变基的 Pull Request：将过时分支变基到当前 head 是常规贡献，而非噪音。请在描述中注明原始提交。

## 约定

- **仅使用 ES Modules** (`import`/`export`)，TypeScript，`strict` 模式。保持 `bun x tsc --noEmit` 无错误。
- **每个文件不超过约 500 行** — 按职责拆分（`web-search/` 和 `vision/` 侧车是统一 `index.ts` 下小型聚焦模块的良好示例）。
- **在边界处处理异步错误** — 侧车绝不会向请求路径抛出异常；它们会降级为正确的标记。
- **Structure SOT** — 维护者的最新不变量存在于 `structure/` 中。将公共用户场景保存在 `docs-site/`，历史调查笔记保存在 `docs/`。
- **保留导出** — 其他模块可能依赖它们。

## 向目录添加提供商

所有提供商选择器和种子数据均源自规范注册表 (`src/providers/registry.ts`)：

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
  noVisionModels: ["model-a"],   // 纯文本模型 → vision 侧车描述图像
},
```

`src/providers/derive.ts` 将此记录传递给 `ocx init`、`ocx provider`、仪表盘预设、API 密钥登录和 OAuth 种子配置。`enrichProviderFromCatalog()` 将模型元数据和能力分类复制到已保存的提供商配置中。OAuth 协议实现仍位于 `src/oauth/`；仅注册表元数据并不构成 OAuth 流程。

## 添加适配器

在 `src/adapters/` 中实现 `ProviderAdapter`（参见 [适配器](/ru/reference/adapters/)），在 `src/server/adapter-resolve.ts` 中注册其名称，并将其输出转换为内部 `AdapterEvent` 事件。复用 `image.ts` 处理图像，并参考 `openai-chat.ts` 实现常规流式传输和工具调用；仅在适配器自行管理传输重试时使用 `fetchResponse`，而 `runTurn` 用于真正的双向传输（如 Cursor）。在 `tests/` 中添加聚焦测试，如果工厂函数属于包的公共 API，则从 `src/index.ts` 导出它。

## 在宣布工作完成前进行验证

运行能证明您更改的最窄命令：类型使用 `bun run typecheck`，聚焦测试使用 `bun test tests/<name>.test.ts`，或针对行为进行运行时检查，然后运行与受影响范围相符的更广泛检查。opencodex 偏好小而可验证的提交，而非大型变更集。