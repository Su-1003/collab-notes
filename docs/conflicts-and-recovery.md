# 冲突处理与撤销恢复

![Git 四大区域与命令流向图](../assets/git-four-zones.svg)

先执行 `git status` 和 `git diff` 确认当前状态；以下命令按场景选择。涉及 `<path>` 或 `<commit-sha>` 时先替换，不要顺序执行整页命令。

缺少 upstream、本地文件阻止合并、不相关历史、`index.lock` 或游离提交等其他报错，先查 [协作排障速查](troubleshooting.md)。

## 1. 推送被拒绝：non-fast-forward

这通常表示远程目标分支含有本地没有的提交。先获取并比较，不直接强推：

```bash
git fetch origin
git log --oneline --graph --decorate --all -20
git diff HEAD origin/docs/my-topic
```

`docs/my-topic` 替换为实际推送分支。确认在同一功能分支、工作区干净后，可以 `git merge origin/docs/my-topic` 合入远程改动，检查后重新推送。Fork 中 `origin` 仍指自己的 Fork。

只有确实需要重写自己已推送的功能分支、并和协作者协调过时，才考虑带显式预期 SHA 的 `--force-with-lease`；租约只是并发保护，不能判断哪些工作值得保留，也不能绕过仓库分支规则。不要对公共主干使用普通 `--force`。

## 2. Merge 冲突

开始 merge 前保持工作区干净。出现冲突后：

1. `git status` 查看冲突文件；`git diff --name-only --diff-filter=U` 列出未解决路径。
2. 打开文件，结合两边意图编辑最终内容，删除冲突标记。对二进制、删除/修改冲突逐项判断，不能只搜索文本标记。
3. 运行相关验证，再暂存已经解决的文件。

```bash
git add <resolved-path>
git diff --cached --check
git diff --cached
git merge --continue
```

`git status` 应不再列出未解决路径；继续后检查新提交。若决定取消本次 merge，使用 `git merge --abort`。不要依赖 abort 帮你保存 merge 开始前尚未提交的改动。

## 3. Rebase 冲突

仅在确实选择 rebase 流程时使用；它会改写被重放提交的 SHA。

```bash
git status
# 编辑当前冲突文件后：
git add <resolved-path>
git rebase --continue
```

可能会逐条提交重复出现冲突。取消整个过程用 `git rebase --abort`；`--skip` 会跳过当前提交，不能把它当作通用的冲突解决命令。

## 4. 选错文件、提交错内容

| 状态与目标 | 命令或处理 | 影响 |
| :--- | :--- | :--- |
| 已暂存，想取消暂存 | `git restore --staged <path>` | 保留工作区修改；适用于已有 `HEAD` 的仓库 |
| 尚未提交，需要临时保存 | `git stash push -u -m "wip before sync"` | 保存已跟踪改动与未跟踪文件，不包含忽略文件 |
| 恢复临时保存 | 先 `git stash list`，再 `git stash apply` | 默认应用最新一项并保留 stash；如冲突，解决后再继续 |
| 最近一次提交尚未发布 | 修改、暂存后 `git commit --amend` | 替换最近一次提交，SHA 改变 |
| 普通提交或 Squash 已合入主干 | 新建回退分支，`git revert <commit-sha>` | 增加反向提交，通过 PR 合入，不重写旧历史 |

stash 仍属于本地仓库数据，不能当作异地备份；用 `apply` 后确认内容和验证结果，不急于删除保存项。

### 回退 Merge commit

先确认这个提交的父节点与主线含义：

```bash
git show --no-patch --format=raw <merge-sha>
```

只有确认第一个父提交是要保留的主线时，才在回退分支运行：

```bash
git revert -m 1 <merge-sha>
```

`-m 1` 指定第一个父提交为主线。该回退会影响后续再次合并同一分支的结果；需要重新引入修改时，先评估撤销这个 revert 或创建新的修复提交。发生 revert 冲突后可解决并 `git revert --continue`，取消用 `git revert --abort`。

### 找回误操作前的提交

```bash
git reflog --date=iso
git show <candidate-sha>
git branch rescue/my-topic <candidate-sha>
```

确认候选内容后，新建救援分支保住仍可访问的提交。reflog 是本地记录，可能过期；未提交、未 stash 的内容不能保证从中找回。

## 官方依据

- [Git：git-push 与 force-with-lease](https://git-scm.com/docs/git-push)
- [Git：git-merge](https://git-scm.com/docs/git-merge)
- [Git：git-rebase](https://git-scm.com/docs/git-rebase)
- [Git：git-restore](https://git-scm.com/docs/git-restore)
- [Git：git-stash](https://git-scm.com/docs/git-stash)
- [Git：git-revert](https://git-scm.com/docs/git-revert)
- [Git：git-reflog](https://git-scm.com/docs/git-reflog)

[返回首页](../README.md) · [日常协作指南](daily-workflow.md)
