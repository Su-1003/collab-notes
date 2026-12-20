# collab-notes

![collab-notes banner](assets/banner.svg)

Git 与 GitHub 日常协作工作流、提交规范与开源发布自查速查笔记。

> [!NOTE]
> 本仓库用于沉淀个人与多人协作中高频复用的 Git / GitHub 规则、排障记录与发布清单，保持精炼、可直接照抄执行。

## 从这里开始

- **第一次参与协作**：按 [日常协作操作指南](docs/daily-workflow.md) 从克隆走到 PR；没有仓库写权限时使用 Fork 流程。
- **遇到报错或冲突**：先用 [协作排障速查](docs/troubleshooting.md) 定位推送、拉取与合并报错；non-fast-forward、冲突与撤销见 [冲突处理与撤销恢复](docs/conflicts-and-recovery.md)。
- **写 PR 或参与审查**：参考 [Issue、PR 描述与代码审查](docs/review-and-issues.md)，把改动理由、验证与意见回应写清楚。
- **准备公开改动或发版**：完成 [隐私自查](docs/open-source-privacy-checklist.md) 再推送；打版本标签与发 Release 见 [标签与 Release 发布指南](docs/tags-and-releases.md)。
- **在终端高效协作**：查看 [GitHub CLI 日常速查](docs/github-cli-cheatsheet.md)，用 `gh` 串联 PR、CI 检查与 API 查询。
- **补充本仓库**：阅读 [贡献指南](CONTRIBUTING.md)，修改文档后运行格式和链接检查。

## 一图看懂协作主流程

```mermaid
flowchart LR
    A["1. 同步主干并新建分支<br/>feat / fix / docs"] --> B["2. 检查差异并提交<br/>Conventional Commits<br/>需要时添加 Co-authored-by"]
    B --> C["3. 推送前隐私自查<br/>密钥 / 路径 / 邮箱"]
    C --> D["4. 发起 Pull Request<br/>Review & 讨论"]
    D --> E["5. 选定策略合入 main<br/>Merge / Squash / Rebase"]
    E --> F["6. 打标发布与沉淀<br/>Tag / Release / Q&A"]
```

## 文档目录

| 文档 | 核心图解与内容 |
| :--- | :--- |
| [🚀 日常协作操作指南](docs/daily-workflow.md) | 直接协作与 Fork 两条路径、同步主干、选择性暂存、提交和 PR 检查 |
| [📝 提交规范与共同作者](docs/commit-and-coauthor.md) | Conventional Commits 速查表、Commit 解剖图、`Co-authored-by` 邮箱匹配流程图 |
| [🔀 PR 流程与合并策略](docs/pr-merge-strategies.md) | PR 协作时序图、`Merge / Squash / Rebase` 分支演进图（`gitGraph`）、常见回退命令 |
| [🧰 冲突处理与撤销恢复](docs/conflicts-and-recovery.md) | Git 四大区域流向图、non-fast-forward、merge / rebase 冲突、取消暂存、revert 与 reflog |
| [🔎 差异与提交范围](docs/diff-and-history.md) | 两点 / 三点对照、可复现实验、PR 带入旧内容的排查顺序 |
| [🛡️ 开源发布隐私自查清单](docs/open-source-privacy-checklist.md) | 推送前 5 步检查流、泄露应急止损流程图、noreply 邮箱配置与 `.gitignore` 模板 |
| [🧭 协作排障速查](docs/troubleshooting.md) | 缺少 upstream、分叉拉取、本地文件阻止合并、不相关历史、`index.lock` 与游离提交的报错对照及恢复步骤 |
| [💬 Issue、PR 描述与代码审查](docs/review-and-issues.md) | 问题反馈、PR 描述与关闭关键词、审查结论、建议修改与意见闭环 |
| [🏷️ 标签与 Release 发布指南](docs/tags-and-releases.md) | SemVer 版本规则、附注标签发布流程图、`gh release create` 与发错标签的止损决策 |
| [⌨️ GitHub CLI 日常速查](docs/github-cli-cheatsheet.md) | `gh` 认证核验、PR/CI 全流程命令、`gh api` 与 `--jq` 过滤及代理/权限排错 |

## 讨论与问答（Discussions）

仓库开启了 [Discussions (Q&A)](https://github.com/Su-1003/collab-notes/discussions) 用于沉淀具体协作问题与已验证结论：

- [Git 提交信息里如何添加 Co-authored-by 共同作者？](https://github.com/Su-1003/collab-notes/discussions/2)
- [GitHub PR 合并时 Merge、Squash 和 Rebase 有什么区别？](https://github.com/Su-1003/collab-notes/discussions/3)

## 维护约定

- 只记录真实开发与协作中反复用到的经验，不堆砌冗长样板。
- 文档中涉及的路径、邮箱和 Token 均使用占位符，不写入任何真实本机隐私。
- 命令注明前提；含尖括号的值需要替换后执行。除明确标注外，命令适用于 Bash 与 PowerShell；默认主干名为 `main`。
- GitHub 平台行为附官方来源；自动检查覆盖 Markdown 格式与本地链接，外部链接和 Mermaid 渲染仍需人工确认。

## 许可证

本仓库内容基于 [MIT License](LICENSE) 开源。
