![collab-notes banner](assets/banner.svg)

# collab-notes

Git 与 GitHub 日常协作工作流、提交规范与开源发布自查速查笔记。

> [!NOTE]
> 本仓库用于沉淀个人与多人协作中高频复用的 Git / GitHub 规则、排障记录与发布清单，保持精炼、可直接照抄执行。

## 一图看懂协作主流程

```mermaid
flowchart LR
    A["1. 新建功能分支<br/>feat / fix / docs"] --> B["2. 规范提交代码<br/>Conventional Commits<br/>+ Co-authored-by"]
    B --> C["3. 推送前隐私自查<br/>密钥 / 路径 / 邮箱"]
    C --> D["4. 发起 Pull Request<br/>Review & 讨论"]
    D --> E["5. 选定策略合入 main<br/>Merge / Squash / Rebase"]
    E --> F["6. 结论沉淀<br/>docs/ & Discussions Q&A"]
```

## 文档目录

| 文档 | 核心图解与内容 |
| :--- | :--- |
| [📝 提交规范与共同作者](docs/commit-and-coauthor.md) | Conventional Commits 速查表、Commit 解剖图、`Co-authored-by` 邮箱匹配流程图 |
| [🔀 PR 流程与合并策略](docs/pr-merge-strategies.md) | PR 协作时序图、`Merge / Squash / Rebase` 分支演进图（`gitGraph`）、常见回退命令 |
| [🛡️ 开源发布隐私自查清单](docs/open-source-privacy-checklist.md) | 推送前 5 步检查流、泄露应急止损流程图、noreply 邮箱配置与 `.gitignore` 模板 |

## 讨论与问答（Discussions）

仓库开启了 [Discussions (Q&A)](https://github.com/Su-1003/collab-notes/discussions) 用于沉淀具体协作问题与已验证结论：

- [Git 提交信息里如何添加 Co-authored-by 共同作者？](https://github.com/Su-1003/collab-notes/discussions/2)
- [GitHub PR 合并时 Merge、Squash 和 Rebase 有什么区别？](https://github.com/Su-1003/collab-notes/discussions/3)

## 维护约定

- 只记录真实开发与协作中反复用到的经验，不堆砌冗长样板。
- 文档中涉及的路径、邮箱和 Token 均使用占位符，不写入任何真实本机隐私。
