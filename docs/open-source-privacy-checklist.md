# 开源发布隐私自查清单（Open-Source Privacy Checklist）

> [!CAUTION]
> 公开仓库被推送后几秒内就可能被自动化爬虫扫描。**推送前检查 30 秒，远比泄露后轮换密钥和洗历史省心。**

## 1. 推送前检查流水线

```mermaid
flowchart TD
    S["准备 git push 到公开仓库"] --> C1["1. 检查凭据与密钥<br/>Token / API Key / .env / 私钥"]
    C1 --> C2["2. 检查绝对路径与个人标识<br/>C:/Users/... / 主机名 / 内网IP"]
    C2 --> C3["3. 检查 Git 提交身份<br/>是否使用 noreply 邮箱"]
    C3 --> C4["4. 检查暂存区与待推历史<br/>git diff --cached & git log -p"]
    C4 --> OK{"全部通过？"}
    OK -- "是" --> PUSH["安全推送到远端"]
    OK -- "否" --> FIX["清理源码 / 补充 .gitignore / 重写本地未推提交"]
    FIX --> C1
```

## 2. 必查 4 类高危泄露源

| 风险类别 | 常见泄露位置 | 正确处理方式 |
| :--- | :--- | :--- |
| **凭据与密钥** | `.env`、配置文件、调试脚本中的 `ghp_` / `sk-` / Cookie / 数据库串 | 移入环境变量，仓库仅保留 `.env.example` 占位模板 |
| **本机绝对路径** | README 示例、脚本默认参数、报错日志、测试夹具 | 改为相对路径、环境变量或 `<your-path>` 占位符 |
| **个人真实邮箱** | `git config user.email`、代码头注释 | 使用 GitHub noreply 邮箱并开启邮箱隐私保护 |
| **历史提交残留** | 早期提交里删掉但仍留在 `.git` 历史中的敏感文件 | 推送前核对 `git log -p origin/main..HEAD` |

## 3. 配置 GitHub noreply 提交邮箱

在 GitHub `Settings -> Emails` 勾选 **Keep my email addresses private**，并在本地执行：

```bash
git config --global user.name "<your-display-name>"
git config --global user.email "<id>+<username>@users.noreply.github.com"
```

## 4. 推荐 `.gitignore` 防漏片段

```gitignore
# Environment & secrets
.env
.env.*
!.env.example
*.pem
*.key

# Logs & local artifacts
*.log
tmp/
logs/

# OS & editor local settings
.DS_Store
Thumbs.db
.vscode/settings.json
```

## 5. 不慎已推送敏感信息时的应急顺序

```mermaid
flowchart LR
    A["发现敏感凭据已推到公开仓库"] --> B["第一步：立即吊销 / 轮换密钥<br/>（最优先，先止损）"]
    B --> C["第二步：重写历史彻底移除<br/>git filter-repo 或重建仓库"]
    C --> D["第三步：核查访问日志<br/>确认无异常调用"]
```

> [!WARNING]
> **切勿只做 `git rm` 后再提交一次**——旧 commit 里依然保留完整明文，任何人点开 Commit History 都能直接看到。必须先轮换凭据，再清理历史。
