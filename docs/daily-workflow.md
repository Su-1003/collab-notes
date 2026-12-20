# 日常协作操作指南

本页以 `main` 为主干，需要 Git 2.23 或更新版本以使用 `git switch`。代码块逐步执行；包含 `<...>` 的值先替换，不要原样粘贴。`docs/my-topic` 是示例分支名，按主题修改。

## 1. 获取仓库：选择一条路径

### 有目标仓库写权限

```bash
git clone https://github.com/Su-1003/collab-notes.git
cd collab-notes
git remote -v
```

这里 `origin` 指向目标仓库。继续第 2 节。

### 没有写权限：先 Fork

先在 GitHub 上 Fork 本仓库，再克隆自己的 Fork，并添加原仓库为 `upstream`：

```bash
git clone https://github.com/<your-username>/collab-notes.git
cd collab-notes
git remote add upstream https://github.com/Su-1003/collab-notes.git
git remote -v
```

此时 `origin` 是自己的 Fork，`upstream` 是原仓库。下文向 `origin` 推送；PR 的 base 选原仓库 `main`，head 选自己 Fork 的功能分支。

## 2. 设置身份，同步主干并创建分支

先按 [隐私自查中的身份设置](open-source-privacy-checklist.md) 配好当前仓库姓名和 noreply 邮箱。

确认 `git status` 没有未提交改动，再同步本地 `main`。有改动时先提交到合适分支，或按 [恢复指南](conflicts-and-recovery.md) 暂存保存。

**直接协作**：

```bash
git switch main
git fetch origin
git merge --ff-only origin/main
git switch -c docs/my-topic
```

**Fork 协作**：

```bash
git switch main
git fetch upstream
git merge --ff-only upstream/main
git switch -c docs/my-topic
```

`--ff-only` 在本地主干发生分叉时会停止。先检查 `git log --oneline --graph --all`，保留本地工作并确认分叉原因，再决定如何同步。

## 3. 修改、检查并提交

编辑文件后，只暂存本次主题涉及的路径，避免把临时文件一起提交：

```bash
git status --short
git diff
git add README.md
git diff --cached --check
git diff --cached
git commit -m "docs: clarify collaboration workflow"
```

`README.md` 换成实际修改路径；可重复 `git add <path>` 或用 `git add -p` 挑选修改片段。提交信息见 [提交规范与共同作者](commit-and-coauthor.md)。修改本仓库文档时，先运行 [贡献指南中的检查](../CONTRIBUTING.md)。

## 4. 隐私检查通过后，推送并发起 PR

先完成 [工作区、暂存区与源引用历史检查](open-source-privacy-checklist.md)，确认 `origin` 和当前分支正确，再执行：

```bash
git branch --show-current
git push -u origin docs/my-topic
```

在 GitHub 打开 **Compare & pull request**，确认 base 为原仓库的 `main`，填写改了什么、为什么改、如何验证。可选用已登录的 GitHub CLI：

```bash
gh pr create --repo Su-1003/collab-notes --base main
```

Fork 用户若被要求选择 head，选择自己的 Fork 和对应分支。不要在命令里写入访问 Token。

PR 描述应说明为什么改、改了什么、怎样验证；Draft PR、关联 Issue 的关闭关键词以及如何回应审查意见，见 [Issue、PR 描述与代码审查](review-and-issues.md)。

## 5. 处理审查并收尾

在同一分支修改并追加提交，重新检查后 `git push`，PR 会更新。主干有新变化时，可在干净的功能分支执行：

```bash
git fetch origin
git merge origin/main
```

Fork 用户将上面两行的 `origin` 都换成 `upstream`。发生冲突时按 [冲突处理指南](conflicts-and-recovery.md) 解决。

合并策略见 [PR 流程与合并策略](pr-merge-strategies.md)。合并后切回本地 `main` 并按第 2 节同步；下一项工作从更新后的主干新建分支。确认没有独有工作后，可在 GitHub 删除已合入的远程功能分支。

## 官方依据

- [GitHub：Fork a repository](https://docs.github.com/en/pull-requests/how-tos/work-with-forks/fork-a-repo)
- [Git：git-switch](https://git-scm.com/docs/git-switch)
- [Git：git-merge](https://git-scm.com/docs/git-merge)
- [GitHub CLI：gh pr create](https://cli.github.com/manual/gh_pr_create)

[返回首页](../README.md)
