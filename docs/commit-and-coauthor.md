# 提交规范与共同作者（Commit & Co-author）

> [!TIP]
> 清晰的提交历史是送给三个月后自己的最好文档——配合规范前缀与共同作者标注，排查回归和追溯上下文会省力很多。

## 1. Commit Message 结构图解

```mermaid
flowchart TD
    M["完整的 Commit Message"] --> H["Header 标题行（50-72 字符）<br/>格式：type(scope): subject"]
    M --> B1["空行（必需）"]
    M --> Body["Body 正文（可选）<br/>解释改动背景、原因与权衡"]
    M --> B2["空行（必需）"]
    M --> T["Footer / Trailer（可选）<br/>Co-authored-by / Closes #12"]
```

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
    C["提交信息末尾空一行<br/>写 Co-authored-by"] --> E{"邮箱是否匹配对方<br/>GitHub 已验证邮箱？"}
    E -- "是（推荐 noreply 邮箱）" --> OK["Commit 与 PR 自动关联<br/>展示两位作者头像"]
    E -- "否（拼错或未绑定）" --> FAIL["仅显示纯文本<br/>无法关联到对方账号"]
```

### 标准格式

```text
docs: update collaboration guide

Co-authored-by: <username> <<id>+<username>@users.noreply.github.com>
```

> [!IMPORTANT]
> **邮箱匹配最稳写法**：优先使用对方在 GitHub `Settings -> Emails` 中看到的 `<id>+<username>@users.noreply.github.com`，避免对方开启邮箱隐私保护后无法关联账号。

### 两种提交方式

1. **GitHub 网页端提交**：编辑文件点击提交后，直接把 `Co-authored-by: ...` 填在 **Extended description** 框内，平台会自动补空行。
2. **本地命令行提交**：使用多个 `-m` 参数最省心，无需手动处理换行转义：

```bash
git commit -m "docs: update collaboration guide" -m "Co-authored-by: <username> <<id>+<username>@users.noreply.github.com>"
```

---

相关讨论：[Git 提交信息里如何添加 Co-authored-by 共同作者？](https://github.com/Su-1003/collab-notes/discussions/2)
