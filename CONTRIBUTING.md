# 贡献指南

感谢您为 opencodex 提供帮助。

- 从官方指南开始：[贡献指南](https://opencodex.me/contributing/)
- Pull Request 质量契约：[评审就绪度与作者责任](https://opencodex.me/contributing/pr-quality/)
- 公开用户文档位于 [`docs-site/`](./docs-site)
- 当前维护者不变量位于 [`structure/`](./structure)
- 维护者角色与合并策略位于 [`MAINTAINERS.md`](./MAINTAINERS.md)
- 历史调查记录位于 [`docs/`](./docs)

## 分支

- `dev` — Pull Request 的唯一集成目标。
- `main` — 仅用于发布；由维护者控制从 `dev` 提升。
- `preview` — 预发布通道。

`dev2-go` Go 原生移植线已退役。其历史存档于
[lidge-jun/opencodex-go-archive](https://github.com/lidge-jun/opencodex-go-archive)，
现在所有内容都合并到 `dev`。相关理由请参阅 [`MAINTAINERS.md`](./MAINTAINERS.md)。

欢迎提交变基 Pull Request：将过时分支更新到当前最新提交是正常的贡献方式。请在描述中注明源提交。

面向代理的仓库与评审规则位于 [`AGENTS.md`](./AGENTS.md)。

有关本地开发命令、架构说明和发布工作流详情，请使用上述托管贡献指南，而不要在此重复说明。

源码开发需要在您的 `PATH` 中包含 `bun` CLI。发布的 npm 包为最终用户捆绑了自身的 Bun 运行时，但贡献者命令（如 `bun install`、`bun run test` 和 `bun run prepush`）会使用您本地的 Bun 安装来运行。

## Pull Request 契约

一个可供评审的 PR 是作者对变更完整、已理解、已测试且适合合并的声明。开启 PR 并不将分支责任转移给维护者。

- **修复问题无需事先获得许可。** 针对您遇到的 bug 提交计划外的 PR 是受欢迎的，本项目几个较好的修复正是以这种方式产生的。对于较大或涉及设计的工作，先开启 Issue 会有所帮助，但这并非硬性要求。
- 作者负责 CI 失败、缺失测试、合并冲突和评审修复。维护者负责识别问题，但没有义务为贡献者实现或调试修复。
- 行为变更需包含针对性的回归测试。仅声称“已测试”或“CI 通过”而未提供具体命令和结果，不能作为证据。卫生检查门禁会机械地检查这一点，其失败是确定性的——阅读提示信息即可知道需要修改什么。
- 涉及身份验证、工作流、发布自动化和依赖安装的变更，在合并前需要维护者赞助该变更（`maintainer-sponsored`）。这些领域一旦合并出错，代价高昂且难以回退，因此它们是这里唯一需要预先批准的领域。
- 因未解决的评审反馈而停滞的 PR 可能会被关闭，并注明原因。已关闭的 PR 在所述原因解决后可以重新打开，或用一个新的干净 PR 替代。

## 预推送钩子

克隆后，运行一次以安装本地预推送钩子，该钩子会运行 CI 门禁中的类型检查、单元测试、隐私扫描以及（当 `gui/` 有变更时）GUI ESLint 和 React Doctor 部分：

```sh
bun run setup:hooks
```

这会在 git 报告的钩子目录中安装一个 `pre-push` 钩子（因此工作树和 `core.hooksPath` 也能正常工作），该钩子在每次 `git push` 前运行 `bun run prepush` — 即 `typecheck`、`lint:gui:if-changed`、`test`、`privacy:scan` 和 `doctor:gui:if-changed`。`lint:gui:if-changed` 和 `doctor:gui:if-changed` 仅在推送涉及 `gui/` 时运行其检查。
相同的检查也会在 CI 中的 ubuntu-latest、macos-latest 和 windows-latest 上运行（CI 还会额外构建 GUI 并对 CLI 进行冒烟测试）。紧急情况下可使用 `git push --no-verify` 跳过。