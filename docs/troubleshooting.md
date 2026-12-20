# 协作排障速查：先定位，再安全恢复

报错文本只说明某一步失败了，不一定直接给出根因。先保留命令、完整报错和退出码，再检查当前分支、工作区与远端；不要一上来就 `--force`、`--no-verify`、删除 `.git`，或关闭 TLS、邮箱隐私等保护。

```bash
git status -sb
git branch --show-current
git remote -v
git log --oneline --graph --decorate -10
```

下文以向自己的 `origin` 推送功能分支为例；Fork 用户先对照 [日常协作操作指南](daily-workflow.md) 确认向哪个远程推送。报错中的路径、SHA 和分支名以现场为准。

## 1. 推送被拒：缺少 upstream 或找不到本地分支

### 当前分支没有 upstream

```text
fatal: The current branch docs/my-topic has no upstream branch.
```

这表示当前分支还没建立与远程分支的跟踪关系，常见于新分支第一次推送。先用 `git branch --show-current` 确认自己确实在要发布的分支上，再显式指定远程和分支：

```bash
git push -u origin docs/my-topic
```

`-u` 会在成功后建立跟踪关系，之后在同一分支可直接 `git push`。如果分支名不对，先切到正确分支，不要拿 `main` 试推。

### 本地找不到要推送的分支

```text
error: src refspec docs/not-there does not match any
error: failed to push some refs to '<remote>'
```

多半是分支名拼错、还没建分支，或改动尚未提交。用 `git status -sb`、`git branch --all` 核对本地分支和提交；确认后从正确的主题分支提交并推送。

如果看到的是 `! [rejected] ... (fetch first)`，那是远端已有本地缺少的提交，不是缺少 upstream。先不要强推，按 [冲突处理与撤销恢复](conflicts-and-recovery.md) 第 1 节获取、比较再整合。

## 2. 拉取被拒：本地与远端已经分叉

```text
You have divergent branches and need to specify how to reconcile them.
fatal: Need to specify how to reconcile divergent branches.
```

本地分支和它跟踪的远端分支各自有新提交，而当前 Git 配置没有指定 `pull` 的整合方式。这不是网络故障。先获取并看清两边：

```bash
git fetch origin
git log --oneline --graph --decorate --all -20
```

- 本地没有独有提交、只是主干落后于远端：切到 `main` 后执行 `git merge --ff-only origin/main`，保持历史线性，不额外制造合并提交。
- 在自己的功能分支上，且要保留已有提交：执行 `git merge origin/main`，把最新主干合入功能分支，解决冲突并验证后再推送。
- 确实需要把本地提交接到远端最新提交之后：仅在允许改写历史的个人功能分支上使用 `git rebase origin/main`。改写后如何安全推送，见 [冲突处理与撤销恢复](conflicts-and-recovery.md)。

不必为了消除提示就在全局设置 `pull.rebase true` 或 `false`。如果本地 `main` 既有自己的提交、远端也前进了，先别把两段工作混成一个合并提交推上主干；把本地工作移到主题分支后，再按团队流程同步 `main`。

## 3. 合并被拒：本地文件会被覆盖

已跟踪文件有未提交的修改或暂存时，可能看到：

```text
error: Your local changes to the following files would be overwritten by merge:
    README.md
Please commit your changes or stash them before you merge.
Aborting
```

本地有未跟踪文件，而即将合入的内容包含同一路径时，可能看到：

```text
error: The following untracked working tree files would be overwritten by merge:
    notes/new.txt
Please move or remove them before you merge.
Aborting
```

两种情况下 Git 都中止了合并，避免悄悄覆盖你的内容。先执行 `git status --short` 找出文件，再按改动归属处理：

1. 改动属于当前任务：提交到主题分支后再合并。
2. 暂时不想提交：先用 `git stash push -u -m "wip before sync"` 收好已跟踪和未跟踪的改动，再执行原来的拉取或合并，最后 `git stash pop` 恢复。`-u` 才包含未跟踪文件；被忽略的文件通常不会被收进去，需要单独确认。
3. 冲突的未跟踪文件只是废弃草稿：确认内容后改名或移到仓库外，再同步；想保留就换一个不冲突的名字，稍后比较。不要删除不认识的本地文件来让命令通过。

`git stash pop` 也可能发生冲突（stash 会保留），或因为同步后的版本已有同名未跟踪文件而拒绝覆盖（`already exists, no checkout`、`could not restore untracked files from stash`）。此时先用 `git stash list`、`git stash show --stat --include-untracked 'stash@{0}'` 核对，比较新出现的文件与 stash 里的版本，再决定保留哪一个，不要盲目覆盖。发生冲突则按 [冲突处理与撤销恢复](conflicts-and-recovery.md) 处理，检查差异与验证结果后再继续。不要把 stash 当作长期备份。

## 4. 合并不相关的历史

```text
fatal: refusing to merge unrelated histories
```

这说明两个提交历史没有共同祖先。常见于本地先 `git init` 并提交，之后才把另一个已有仓库加为远端；也可能真的要把两个独立项目的历史合并。

如果本意是参与现有仓库：先核对 `git remote -v` 和分支来源，确认有无提交错仓库。通常从正确仓库重新克隆，再把你的改动迁到新分支更安全；不要修改或拼接 `.git` 目录。

如果确实要合并两段独立历史，先确认两边内容都要保留，再在干净工作区显式允许：

```bash
git fetch origin
git merge origin/main --allow-unrelated-histories
```

这个选项只是允许合并，不会替你选择内容；同名文件仍可能冲突。解决冲突、验证并完成提交后再推送。只因为看到报错就每次加这个参数，会把错误的仓库历史带进来。

## 5. `.git/index.lock` 已存在

```text
fatal: Unable to create '.../.git/index.lock': File exists.

Another git process seems to be running in this repository, or the lock file may be stale
```

Git 用这个锁防止两个进程同时修改暂存区。先关闭或等待正在运行的其他 Git 操作（包括终端、IDE、编辑器的提交功能），再重试 `git status`。只有确认之前的 Git 进程已异常退出、报错所指的锁是残留文件时，才删除那个 `.git/index.lock`；不要删除 `index`，更不要删整个 `.git`。若反复出现，先查清哪个程序在并发操作仓库。

## 6. 离开 detached HEAD 后，提交不在任何分支上

在游离 HEAD 状态可以查看、修改、提交；但如果切走前没有给新提交建分支，Git 会警告：

```text
Warning: you are leaving 1 commit behind, not connected to
any of your branches:

  ea74f89 docs: detached work
```

用警告里完整的提交 SHA 给它建一个分支并切过去：

```bash
git switch -c rescue/detached-work ea74f89
git log --oneline --decorate -1
```

如果已经切到别处，可以先 `git branch rescue/detached-work ea74f89`，再 `git switch rescue/detached-work`。忘了 SHA 时可在 `git reflog` 中查找最近的游离提交；越早救回越稳妥。下次准备离开游离状态前，直接 `git switch -c docs/my-topic`，让提交从一开始就落在分支上。

## 7. 其他常见拦截：先修正问题，不绕过保护

| 现象（以实际输出为准） | 含义 | 安全做法 |
| --- | --- | --- |
| SSH 返回 `Permission denied (publickey).` | 服务器没有接受当前 SSH 身份 | 确认远端使用 SSH，并检查 `ssh -vT git@github.com` 的详细输出；核对账号里的公钥与正在使用的私钥。首次连接要验证主机指纹，不要靠关闭 host key 校验来“修好”。 <!-- # PRIVACY-SKIP: GitHub 公开的 SSH 测试地址，不是私人邮箱 --> |
| HTTPS 反复要求密码或认证失败 | GitHub 已不接受账户密码做 Git HTTPS 认证 | 使用个人访问令牌（PAT）或官方支持的凭据管理方式，按需授予最小权限。不要把令牌写进 remote URL、脚本、命令记录或仓库。 |
| `GH007: Your push would publish a private email address` | 提交会暴露私人邮箱，被 GitHub 的邮箱隐私保护拦截 | 按 [隐私自查清单](open-source-privacy-checklist.md) 把当前仓库的 `user.email` 改为 GitHub noreply，并核对作者与提交者邮箱。只改配置不会改写已有提交：尚未推送的提交先修正再推，已推送的按隐私泄露流程处理。 |
| `fatal: detected dubious ownership in repository at '<path>'`（平台相关） | Git 认为仓库所有者与当前用户不同，未确认信任前拒绝操作 | 只对确认可信的仓库按官方说明配置 `safe.directory`，例如 `git config --global --add safe.directory <path>`；不要用 `*` 放行所有目录，也不要对来路不明的仓库照做。 |

`--no-verify` 只能跳过本地钩子，不能替代认证、绕过远端邮箱隐私或所有权检查。修正内容、凭据或信任关系后再重试。

## 验证边界

本文的本地 Git 操作（首次推送、分叉后的合并与 rebase、stash、无关历史、锁文件与游离提交救回）已在一次性临时仓库验证。SSH 密钥、PAT 凭据管理、GitHub 服务端邮箱隐私保护与跨所有者的 `safe.directory` 场景需要对应账号、远端或系统条件，未在本机逐项复现，依据官方文档整理；遇到实际报错时以完整输出为准。

## 官方依据

- [Git：git-push](https://git-scm.com/docs/git-push)
- [Git：git-merge（含 `--allow-unrelated-histories`）](https://git-scm.com/docs/git-merge)
- [Git：git-stash](https://git-scm.com/docs/git-stash)
- [Git：git-config（`safe.directory`）](https://git-scm.com/docs/git-config#Documentation/git-config.txt-safedirectory)
- [GitHub：About authentication to GitHub](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/about-authentication-to-github)
- [GitHub：Error: Permission denied (publickey)](https://docs.github.com/en/authentication/troubleshooting-ssh/error-permission-denied-publickey)
- [GitHub：Error: Host key verification failed](https://docs.github.com/en/authentication/troubleshooting-ssh/error-host-key-verification-failed)
- [GitHub：Managing your personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)

[返回首页](../README.md) · [日常协作操作指南](daily-workflow.md) · [冲突处理与撤销恢复](conflicts-and-recovery.md)
