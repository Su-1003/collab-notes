# 标签与 Release 发布指南

![SemVer 标签与 GitHub Release 发布流程](../assets/release-tag-flow.svg)

对外发布工具、脚本或文档里程碑时，应通过语义化标签（Tag）和 GitHub Release 固定可追溯的版本快照。以下命令假设当前位于已同步且工作区干净的 `main` 分支。

## 1. 语义化版本（SemVer）约定

常用格式为 `v<MAJOR>.<MINOR>.<PATCH>`（预发布版本可追加 `-beta.1` / `-rc.1`）：

| 版本段 | 何时递增 | 示例 |
| :--- | :--- | :--- |
| `MAJOR`（主版本） | 不兼容的破坏性改动（配置结构、命令行参数或接口变更） | `v1.4.2` -> `v2.0.0` |
| `MINOR`（次版本） | 向下兼容的新增功能 | `v1.4.2` -> `v1.5.0` |
| `PATCH`（修订号） | 向下兼容的缺陷修复或文档勘误 | `v1.4.2` -> `v1.4.3` |

## 2. 轻量标签与附注标签对比

| 类型 | 创建命令 | 存储内容 | 推荐场景 |
| :--- | :--- | :--- | :--- |
| **附注标签（Annotated）** | `git tag -a v1.0.0 -m "Release v1.0.0"` | 独立 Git 对象，记录作者、日期、说明与可选签名 | **正式发布推荐** |
| **轻量标签（Lightweight）** | `git tag tmp-checkpoint` | 仅指向某个 commit SHA 的普通指针 | 仅限本地临时标记 |

## 3. 标准发布步骤

### 确认主干状态

先确认主干已同步且 CI 通过：

```bash
git switch main
git pull --ff-only origin main
git status
git log --oneline -5
```

### 创建并核对附注标签

创建附注标签并检查指向的提交：

```bash
git tag -a v1.0.0 -m "Release v1.0.0"
git show v1.0.0 --no-patch
```

### 推送单个标签

**只推送这一个明确标签**（避免使用 `git push --tags` 把本地临时测试标签一并推上远端）：

```bash
git push origin v1.0.0
```

### 创建 GitHub Release

在 GitHub 网页端或使用 `gh` CLI 自动汇总 PR 变更日志：

```bash
gh release create v1.0.0 --title "v1.0.0" --generate-notes
```

如果希望先预览再公开，可以加上 `--draft` 生成草稿，在 GitHub 网页核对文案和附件后再点击发布。

## 4. 发错标签后的处理决策

```mermaid
flowchart TD
    Q{"标签或 Release 是否已对外公开？"}
    Q -- "否（仅本地或私有草稿）" --> L["删除本地标签并重新打标<br/>git tag -d v1.0.0"]
    Q -- "是（已被外部引用或下载）" --> P["不要删除重用同一版本号<br/>修复后发布新补丁版本 v1.0.1"]
```

> [!WARNING]
> 一旦版本标签已经对外公开，其他人的构建缓存或包管理器可能已经记录了该标签对应的校验和。**不要删除并复用同一个版本号**，正确做法是提交修复后发布新的修订版（如 `v1.0.1`），并在旧 Release 说明中注明已知问题。

如果标签尚未公开、确实需要清理误推到远端的临时标签：

```bash
git tag -d <tag-name>
git push origin --delete <tag-name>
```

## 官方依据

- [Git：git-tag](https://git-scm.com/docs/git-tag)
- [Semantic Versioning 2.0.0](https://semver.org/)
- [GitHub Docs：管理仓库中的发行版](https://docs.github.com/zh/repositories/releasing-projects-on-github/managing-releases-in-a-repository)
- [GitHub Docs：自动生成发行说明](https://docs.github.com/zh/repositories/releasing-projects-on-github/automatically-generated-release-notes)

[返回首页](../README.md) · [PR 流程与合并策略](pr-merge-strategies.md) · [GitHub CLI 日常速查](github-cli-cheatsheet.md)
