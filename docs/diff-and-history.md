# 看懂差异与提交范围：两点、三点和 PR

看到 PR 多出旧改动时，先确认比较的是什么。`diff` 比较文件快照，`log` 选择提交集合；相同的两点或三点语法，在两条命令中含义不同。

## 1. 四种写法对照

| 命令 | 比较或选择的对象 | 适合回答 |
| :--- | :--- | :--- |
| `git diff A B` / `git diff A..B` | A 与 B 的文件快照 | 从 A 的内容变到 B，要修改什么？ |
| `git diff A...B` | A、B 的共同祖先到 B 的快照 | B 自分叉以来带来了什么文件变化？ |
| `git log A..B` | B 可达、A 不可达的提交 | B 还有哪些提交未进入 A 的历史？ |
| `git log --left-right A...B` | A、B 各自独有的提交，排除共同可达部分 | 两边分别有哪些独有提交？ |

这里按只有一个最佳共同祖先的常见历史理解；复杂交叉合并可能存在多个 merge base，需要进一步检查。`git diff A...B` 有方向性，交换 A、B 会改变结果。

## 2. 最小实验：为什么 diff 看起来“删除了别人的文件”

在练习目录创建新仓库，不要在正在工作的仓库执行初始化。需要 Git 2.28 或更新版本以使用 `git init -b`。代码块兼容 Bash 与 PowerShell。

```bash
git init -b main range-demo
cd range-demo
git config --local user.name "<your-display-name>"
git config --local user.email "<your-github-noreply-email>"
echo base > shared.txt
git add shared.txt
git commit -m "chore: initialize demo"

git switch -c feature
echo feature > feature-only.txt
git add feature-only.txt
git commit -m "feat: add feature file"

git switch main
echo main > main-only.txt
git add main-only.txt
git commit -m "docs: add main file"
git switch feature
```

先替换身份占位符。此时两边从初始提交分叉，功能分支没有删除过任何文件：

```mermaid
gitGraph
    commit id: "base"
    branch feature
    commit id: "add feature-only.txt"
    checkout main
    commit id: "add main-only.txt"
```

执行：

```bash
git diff --name-status main..HEAD
git diff --name-status main...HEAD
```

预期输出（列之间是制表符）：

```text
# main..HEAD
A       feature-only.txt
D       main-only.txt

# main...HEAD
A       feature-only.txt
```

两点比较看到 `D`，因为 `main` 现在有 `main-only.txt` 而 `feature` 没有。它描述两份快照的差异，不能据此断言功能分支执行过删除操作。三点从分叉点比较，只显示本分支新增的文件。

继续比较提交：

```bash
git log --oneline main..HEAD
git log --oneline --left-right main...HEAD
```

第一条只包含 `feat: add feature file`；第二条还会显示左侧 `<` 的主干独有提交，功能分支独有提交以 `>` 标记。SHA 和输出顺序可能不同，判断时看提交内容及左右标记。

## 3. 对应到 GitHub PR

GitHub PR 的文件差异使用三点比较，突出 head 自共同祖先以来的变化。先更新远程引用，再在本地检查：

```bash
git fetch origin
git diff --stat origin/main...HEAD
git diff origin/main...HEAD
git log --oneline origin/main..HEAD
```

Fork 用户应以原仓库为基准：先 `git fetch upstream`，再把上面比较中的 `origin/main` 换成 `upstream/main`。这些命令不合并远程变化，也不证明当前分支合入最新主干后一定没有冲突。

### PR 带入旧内容时的排查顺序

1. **确认 base 与 head**：是否选错目标仓库、目标分支或 Fork？
2. **更新引用**：本地 `origin/main` 不是服务器的实时状态，先 fetch。
3. **检查分支起点**：是否从另一个尚未合入的功能分支创建？查看 `git log --oneline --graph --decorate --all`。
4. **检查是否复用已 Squash 的分支**：Squash 的新提交不包含原功能分支提交作为祖先，后续 PR 可能再次带入旧提交。下一项工作从更新后的主干新建分支；已有新改动先保留，再逐项迁移，重新验证。
5. **再检查文件差异**：`log` 中出现旧 SHA 不等于最终文件仍有同样变化；提交可达性与补丁内容相同是两回事。

不要为了让提交列表变短就立即 reset 或强推。先保住当前分支，确定多出来的是哪些提交、哪些文件，再按 [冲突与恢复指南](conflicts-and-recovery.md) 处理。

## 官方依据与验证边界

- [Git：git-diff](https://git-scm.com/docs/git-diff)
- [Git：提交范围语法](https://git-scm.com/docs/gitrevisions)
- [GitHub：分支与 PR 差异比较](https://docs.github.com/en/pull-requests/reference/branches)
- [GitHub：Squash 后继续使用长期分支的影响](https://docs.github.com/en/pull-requests/reference/pull-request-merges)

实验只演示单一共同祖先、两个分支各新增一个文件的情形；未覆盖多个 merge base、重命名检测和复杂合并。命令结果可以在本地复现，GitHub 页面行为以官方说明为依据。

[返回首页](../README.md) · [日常协作指南](daily-workflow.md)
