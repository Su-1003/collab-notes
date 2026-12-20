# 开源发布隐私自查清单（Open-Source Privacy Checklist）

> [!CAUTION]
> 推送前检查工作区、暂存区和将发布的历史。私有仓库也需要检查；自动扫描只是辅助，不能证明所有隐私都已排除。

## 1. 推送前检查流水线

```mermaid
flowchart TD
    S["确认远程目标与源分支"] --> C1["1. 检查凭据与密钥<br/>Token / API Key / Cookie / 私钥"]
    C1 --> C2["2. 检查个人信息<br/>本机路径 / 邮箱 / 日志 / 截图"]
    C2 --> C3["3. 检查完整暂存区<br/>包含未修改的已暂存文件"]
    C3 --> C4["4. 扫描源引用可达历史<br/>包含旧文件版本与提交身份"]
    C4 --> OK{"自动检查与人工核查通过？"}
    OK -- "是" --> PUSH["推送已经检查的源引用"]
    OK -- "否" --> FIX["先修复问题并重新扫描"]
    FIX --> C1
```

## 2. 必查的泄露入口

| 类别 | 常见位置 | 处理方式 |
| :--- | :--- | :--- |
| 凭据与密钥 | `.env`、配置默认值、API Key、Token、Cookie、数据库连接串、私钥 | 从源码移除，使用环境变量或凭据管理工具；模板只留占位符 |
| 个人信息 | 本机绝对路径、真实邮箱、日志、注释、测试 fixture | 改为相对路径或占位符，测试使用虚构数据 |
| 图片及附件 | 截图路径栏、终端输出、PDF、压缩包及元数据 | 打开检查；不能只依赖文本扫描 |
| 历史残留 | 已删除文件的旧版本、提交说明、author / committer 邮箱 | 扫描待推源引用可达的所有历史版本 |

## 3. 核对提交身份与检查范围

在 GitHub `Settings → Emails` 复制自己的 noreply 地址。下面只设置当前仓库；开启网页邮箱隐私选项不会自动修改本地 Git 配置或已有提交。

若推送时出现 `GH007`（提交中的私人邮箱会被公开），不要关闭邮箱隐私保护；先按 [协作排障速查](troubleshooting.md) 的说明修正提交身份，再重新推送。

```bash
git config --local user.name "<your-display-name>"
git config --local user.email "<your-github-noreply-email>"
git var GIT_AUTHOR_IDENT
git var GIT_COMMITTER_IDENT
```

发布前先检查目标、改动和元数据：

```bash
git remote -v
git status --short
git diff
git diff --cached
git ls-files --stage
git rev-parse --is-shallow-repository
git log HEAD --format=fuller
```

- `git diff --cached` 只显示暂存区相对 `HEAD` 的差异，不能代替扫描完整暂存区中的实际文件内容。
- `git log -p origin/main..HEAD` 适合审阅增量，**不能替代隐私历史扫描**：它依赖本地远程引用，只展示该范围的补丁，可能遗漏其他可达历史及文件版本。首次推送时甚至没有 `origin/main`。
- 使用支持 Git 历史的凭据扫描工具检查源引用，同时检查个人路径和邮箱。浅克隆无法覆盖全部历史，应先补全历史；多分支或标签推送要逐一检查对应源引用。
- 手工复核 README、配置默认值、测试桩、fixture、截图和附件；审阅扫描命中上下文。扫描失败、范围不完整或有未解决发现时先停止发布。

不要将包含敏感信息的扫描日志或完整 diff 粘贴到公开 Issue / PR。

## 4. `.gitignore` 防漏片段

```gitignore
# Environment & secrets
.env
.env.*
!.env.example
*.pem
*.key

# Logs & local artifacts
*.log
*.bak
tmp/
logs/
node_modules/

# OS & editor local settings
.DS_Store
Thumbs.db
.vscode/settings.json
```

`.gitignore` 只影响未跟踪文件。已经跟踪的文件不会因此退出暂存区或历史。`git rm --cached <path>` 可停止跟踪并保留本地文件，但同样不会清除旧提交中的内容。

## 5. 已经推送敏感信息时

```mermaid
flowchart TD
    A["发现已发布的敏感信息"] --> B["先吊销或轮换相关凭据<br/>并核查访问记录"]
    B --> C{"是否仍需移除无法轮换的隐私<br/>或其他敏感数据？"}
    C -- "是" --> D["与协作者协调历史清理<br/>处理分支 / 标签 / Fork / 缓存引用"]
    C -- "否" --> E["修复当前文件与提交入口<br/>记录已轮换并复查"]
    D --> E
```

只删除当前文件再提交，无法移除旧版本；重写历史也不能让外部克隆自动消失。GitHub 建议先轮换凭据，再评估是否需要重写历史。确需清理时按官方流程协调协作者，必要时联系 GitHub Support 处理缓存与 PR 引用，不直接照抄强推命令。

## 6. 官方依据

- [GitHub：从仓库移除敏感数据](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)
- [GitHub：设置提交邮箱](https://docs.github.com/en/account-and-profile/how-tos/email-preferences/setting-your-commit-email-address)
- [Git：gitignore](https://git-scm.com/docs/gitignore)

[返回首页](../README.md) · [日常协作指南](daily-workflow.md)
