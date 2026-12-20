# PR 流程与合并策略（PR & Merge Strategies）

PR 描述应写清原因、验证与影响，审查意见应逐条处理；具体做法和关联 Issue 的关闭关键词见 [Issue、PR 描述与代码审查](review-and-issues.md)。本页聚焦如何选择合并方式。

## 1. 标准 PR 协作时序图

```mermaid
sequenceDiagram
    participant Author as 发起人（分支开发）
    participant Repo as GitHub 仓库（main）
    participant Reviewer as 审查人（Reviewer）

    Author->>Repo: 1. 切出 feat/ 或 docs/ 分支并推送 commit
    Author->>Repo: 2. 发起 Pull Request 并指定 Reviewer
    Reviewer->>Repo: 3. 查看 diff，提出修改建议或点 Approve
    opt 需要修改
        Author->>Repo: 4. 在同一分支补充 commit 并推送
    end
    Author->>Repo: 5. 选择 Merge / Squash / Rebase 合入 main
    Author->>Repo: 6. 确认无独有工作后，按需删除已合并分支
```

## 2. 分支命名约定

推荐使用 `<type>/<short-topic>`，简洁明了：

- `feat/<topic>`：新功能开发
- `fix/<topic>`：缺陷修复
- `docs/<topic>`：文档与说明更新
- `chore/<topic>`：脚本、依赖与工程配置

## 3. 三种合并策略对比与分支图

### 三种策略分别示意

以下从相同的分叉开始，分别展示结果；`F1` / `F2` 是功能分支提交，`B` 是主干的新提交。

**Merge**：保留原提交，增加双亲的合并提交 `M`。

```mermaid
gitGraph
    commit id: "A"
    branch feature
    commit id: "F1"
    commit id: "F2"
    checkout main
    commit id: "B"
    merge feature id: "M"
```

**Squash**：主干只增加一个新提交 `S`；功能分支上的原提交没有成为 `S` 的祖先。

```mermaid
gitGraph
    commit id: "A"
    branch feature
    commit id: "F1"
    commit id: "F2"
    checkout main
    commit id: "B"
    commit id: "S (F1 + F2)"
```

**Rebase and merge**：GitHub 在主干重放每条提交，得到新的 SHA；图中只画合入后的主干。

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    commit id: "F1-new"
    commit id: "F2-new"
```

### 选型对比表

| 合并方式 | 提交历史特点 | 优点 | 推荐场景 |
| :--- | :--- | :--- | :--- |
| **Create a merge commit** | 保留原分支所有 commit，并在 `main` 生成 merge 节点 | 完整保留每个 commit 的原始 SHA 与共同作者上下文 | 提交本身已整理干净、需要完整追溯开发脉络的协作 PR |
| **Squash and merge** | 把 PR 内所有 commit 压成 1 条新 commit 合入 `main` | 主干历史极简线性，可按 PR 粒度一键回滚 | 过程性碎提交较多的小型工具、脚本或文档仓库 |
| **Rebase and merge** | 将分支 commit 逐个重放到 `main` 顶部，无 merge 节点 | 线性历史且保留独立 commit 粒度 | 团队对每个 commit 质量要求极高、偏好线性历史的仓库 |

> [!NOTE]
> **Squash 不应被当作共同作者信息一定保留的保证。** 默认提交说明取决于仓库设置和提交数量，并且可以被编辑。合并前检查最终说明，保留或补上正确的 `Co-authored-by` trailer；合并后再核对提交页。Squash 合入后，后续工作从更新后的 `main` 新建分支，避免继续复用旧分支带入已合入的提交。

本仓库以一项主题对应一个 PR 为宜；零碎修订较多时可选 Squash，需要原始 SHA 时选择 Merge。最终服从仓库允许的合并方式及分支规则。

## 4. PR 提交前自查与回退速查

### 提交前检查

- [ ] Diff 中只包含本次 PR 目标相关改动，没有混入临时文件或无关格式化。
- [ ] 已验证相关构建、脚本或文档链接正常。
- [ ] 已排查本地绝对路径、邮箱与凭据（见 [开源发布隐私自查清单](open-source-privacy-checklist.md)）。

### 常见回退命令

- **未推送到远端**（修改最近一次提交说明或漏加文件）：

  ```bash
  git commit --amend
  ```

- **已合入公共主干的普通提交或 Squash 提交**（在新分支上用反向提交撤销，再提交 PR）：

  ```bash
  git revert <commit-sha>
  ```

- **合并提交**不能直接套用上面的命令；需要确认主线父提交，再考虑 `git revert -m 1 <merge-sha>`。详见 [冲突处理与撤销恢复](conflicts-and-recovery.md)。

## 5. 官方依据

- [GitHub：Pull request merges](https://docs.github.com/en/pull-requests/reference/pull-request-merges)
- [Git：git-revert](https://git-scm.com/docs/git-revert)

---

相关讨论：[GitHub PR 合并时 Merge、Squash 和 Rebase 有什么区别？](https://github.com/Su-1003/collab-notes/discussions/3)
