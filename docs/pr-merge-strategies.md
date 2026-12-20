# PR 流程与合并策略（PR & Merge Strategies）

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
    Repo-->>Author: 6. 删除已合并的临时分支
```

## 2. 分支命名约定

推荐使用 `<type>/<short-topic>`，简洁明了：

- `feat/<topic>`：新功能开发
- `fix/<topic>`：缺陷修复
- `docs/<topic>`：文档与说明更新
- `chore/<topic>`：脚本、依赖与工程配置

## 3. 三种合并策略对比与分支图

### 分支合并形态示意（`gitGraph`）

```mermaid
gitGraph
    commit id: "init"
    branch feat/guide
    checkout feat/guide
    commit id: "draft-1"
    commit id: "polish-2"
    checkout main
    merge feat/guide id: "Merge commit (保留分叉与原SHA)"
    commit id: "Squash commit (压成单条线性提交)"
```

### 选型对比表

| 合并方式 | 提交历史特点 | 优点 | 推荐场景 |
| :--- | :--- | :--- | :--- |
| **Create a merge commit** | 保留原分支所有 commit，并在 `main` 生成 merge 节点 | 完整保留每个 commit 的原始 SHA 与共同作者上下文 | 提交本身已整理干净、需要完整追溯开发脉络的协作 PR |
| **Squash and merge** | 把 PR 内所有 commit 压成 1 条新 commit 合入 `main` | 主干历史极简线性，可按 PR 粒度一键回滚 | 过程性碎提交较多的小型工具、脚本或文档仓库 |
| **Rebase and merge** | 将分支 commit 逐个重放到 `main` 顶部，无 merge 节点 | 线性历史且保留独立 commit 粒度 | 团队对每个 commit 质量要求极高、偏好线性历史的仓库 |

> [!NOTE]
> 使用 **Squash and merge** 时，GitHub 会自动把 PR 中各个 commit 的 `Co-authored-by` 汇总到压缩后的提交说明里，不会丢失共同作者信息。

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
- **已推送到公共主干 `main`**（避免强推改写他人历史，用反向提交安全撤销）：
  ```bash
  git revert <commit-sha>
  ```

---

相关讨论：[GitHub PR 合并时 Merge、Squash 和 Rebase 有什么区别？](https://github.com/Su-1003/collab-notes/discussions/3)
