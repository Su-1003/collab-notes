# GitHub CLI（`gh`）日常协作速查

在终端里结合 `git` 与官方 [GitHub CLI (`gh`)](https://cli.github.com/) 可以减少网页切换，让建 PR、看 CI 状态、核查讨论与发布版本更连贯。以下示例默认已安装 `gh` 并完成登录，含尖括号的参数需替换为实际值。

## 1. 日常命令闭环

```mermaid
flowchart LR
    A["gh auth status<br/>确认登录账号与权限"] --> B["git push -u origin 分支名<br/>推送功能分支"]
    B --> C["gh pr create<br/>创建 PR 并指定 Reviewer"]
    C --> D["gh pr checks --watch<br/>等待 CI 检查通过"]
    D --> E["gh pr merge<br/>按策略合并并清理分支"]
```

## 2. 认证与只读排查（安全，不改远端状态）

```bash
# 查看当前登录账号、主机与 token 权限范围（scopes）
gh auth status

# 查看当前仓库概览与默认分支
gh repo view

# 查看打开中的 PR 与 CI 检查状态
gh pr list
gh pr view <pr-number>
gh pr checks <pr-number>

# 查看最近几次 GitHub Actions 运行结果
gh run list --limit 5
gh run view <run-id> --log-failed
```

> [!TIP]
> 在有多个 GitHub 账号或切换设备时，执行任何写操作前先跑一次 `gh auth status`，确认当前生效账号与目标仓库一致，避免用错账号提 PR 或建仓。

## 3. PR 与 Issue 高频命令

| 场景 | 命令 | 说明 |
| :--- | :--- | :--- |
| 创建草稿 PR | `gh pr create --draft --fill` | 按分支提交自动填充标题与正文，适合先触发 CI 检查 |
| 发起正式 PR 并请人审查 | `gh pr create --base main --head <branch> --reviewer <user> --title "<title>" --body "<body>"` | 明确指定基分支与审查人 |
| 在本地检出他人 PR 试跑 | `gh pr checkout <pr-number>` | 自动拉取对应 PR 分支到本地检查或运行测试 |
| 观察 CI 直到结束 | `gh pr checks <pr-number> --watch` | 无需手动刷新网页，全部通过后再合并 |
| 按策略合并并删除远端分支 | `gh pr merge <pr-number> --squash --delete-branch` | 可按仓库规范替换为 `--merge` 或 `--rebase` |
| 创建 / 关闭 Issue | `gh issue create --title "<title>" --body "<body>"` / `gh issue close <number> --reason completed` | 关闭时写明 `completed` 或 `not planned` |

## 4. `gh api` 只读查询技巧

当标准子命令未覆盖某些字段（例如精确提交树、协作者列表或 GraphQL 节点）时，可直接用 `gh api` 搭配内置 `--jq` 过滤：

```bash
# 查询仓库默认分支与功能开关状态
gh api /repos/<owner>/<repo> --jq '{default_branch, has_discussions, visibility}'

# 查询当前登录用户的 noreply 邮箱格式
gh api user --jq '"\(.id)+\(.login)@users.noreply.github.com"'

# 查看 PR 请求审查人列表
gh api /repos/<owner>/<repo>/pulls/<pr-number> --jq '.requested_reviewers[].login'
```

> [!IMPORTANT]
> 发送带正文的 `POST` / `PUT` / `PATCH` 请求时，优先把 JSON 写入本地临时文件后通过 `--input <payload.json>` 传入，避免在 Bash 或 PowerShell 中因多层引号转义导致内容变形。

## 5. 常见环境问题速查

- **浏览器能打开 GitHub，但 `gh` 报连接超时**：CLI 通常只读取环境变量代理（如 `HTTPS_PROXY`），不会自动读取系统注册表代理；在当前终端会话显式设置代理后再重试，不要盲目修改全局配置。
- **报 `HTTP 403` 或权限不足**：先用 `gh auth status` 检查 token 的 scopes，需要补充权限时使用 `gh auth refresh -s <scope>`（如 `repo`、`workflow`）。

## 官方依据

- [GitHub CLI 官方手册](https://cli.github.com/manual/)
- [GitHub CLI：`gh pr`](https://cli.github.com/manual/gh_pr)
- [GitHub CLI：`gh release`](https://cli.github.com/manual/gh_release)
- [GitHub CLI：`gh api`](https://cli.github.com/manual/gh_api)

[返回首页](../README.md) · [日常协作操作指南](daily-workflow.md) · [标签与 Release 发布指南](tags-and-releases.md)
