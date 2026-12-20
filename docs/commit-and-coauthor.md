# 提交规范与共同作者（Commit & Co-author）

> [!TIP]
> 清晰的提交历史是送给三个月后自己的最好文档——配合规范前缀与共同作者标注，排查回归和追溯上下文会省力很多。

## 1. Commit Message 结构图解

```mermaid
flowchart TD
    M["Commit Message"] --> H["标题（必需）<br/>type(scope): description"]
    H --> B["需要正文时先空一行<br/>说明背景、原因与权衡"]
    H --> T["需要 trailer 时先空一行<br/>每位共同作者各写一行"]
```

`scope`、正文和 footer 均可省略；只有标题也是合法提交。标题尽量简短，50–72 字符是常见建议，不是 Conventional Commits 的硬性限制。破坏兼容性的变更用 `!` 或 `BREAKING CHANGE:` 标明。

## 2. 常用提交前缀（Conventional Commits）

| 前缀 | 适用场景 | 示例 |
| :--- | :--- | :--- |
| `feat` | 新增功能或用户可见能力 | `feat: add sidebar group filter` |
| `fix` | 修复缺陷或边界错误 | `fix: prevent empty config crash on startup` |
| `docs` | 仅修改文档、注释或 README | `docs: clarify merge strategy recommendations` |
| `refactor` | 重构代码（不改变外部行为） | `refactor: extract token parser helper` |
| `test` | 新增或修改测试 | `test: cover retry timeout edge case` |
| `chore` | 依赖更新、构建脚本或工具配置 | `chore: update ignore patterns` |

## 3. 共同作者（`Co-authored-by`）生效机制

```mermaid
flowchart LR
    C["征得共同作者同意<br/>取得其姓名与提交邮箱"] --> T["提交信息末尾空一行<br/>每位作者写一条 Co-authored-by"]
    T --> E{"邮箱是否关联对方<br/>GitHub 账号？"}
    E -- "是" --> OK["推送后核对共同作者关联"]
    E -- "否或拼错" --> FAIL["不能据此关联到对方账号"]
```

### 标准格式

```text
docs: update collaboration guide

Co-authored-by: NAME <coauthor-email>
```

> [!IMPORTANT]
> 将 `NAME` 和 `coauthor-email` 换成对方提供的信息，保留邮箱外的一层尖括号。保护隐私时使用对方 `Settings → Emails` 中的 noreply 地址，不根据用户名猜测地址格式。共同作者标记不等于完成 PR 审查，贡献图是否计数还取决于 GitHub 的其他条件。

### 两种提交方式

1. **GitHub 网页端提交**：编辑文件点击提交后，直接把 `Co-authored-by: ...` 填在 **Extended description** 框内，平台会自动补空行。
2. **本地命令行提交**：使用多个 `-m` 参数最省心，无需手动处理换行转义：

```bash
git commit -m "docs: update collaboration guide" -m "Co-authored-by: NAME <coauthor-email>"
```

多位共同作者的 trailer 逐行连续填写；可以使用编辑器或 `git commit -F <message-file>`，不要在每条 trailer 之间插入空行。

### 提交后核对

```bash
git show --no-patch --format=full HEAD
git log -1 --format=%B
```

检查 author 邮箱、标题和 trailer；推送后再查看 GitHub 的提交页。合并为 Squash 时，还要核对最终新提交中的共同作者信息。

## 4. 官方依据

- [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)
- [GitHub：创建多作者提交](https://docs.github.com/en/pull-requests/how-tos/commit-changes/creating-a-commit-with-multiple-authors)
- [GitHub：设置提交邮箱](https://docs.github.com/en/account-and-profile/how-tos/email-preferences/setting-your-commit-email-address)

---

相关讨论：[Git 提交信息里如何添加 Co-authored-by 共同作者？](https://github.com/Su-1003/collab-notes/discussions/2)
