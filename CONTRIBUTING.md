# 贡献指南

欢迎补充可以复用的 Git / GitHub 协作经验，或纠正现有说明。问答放在 [Discussions](https://github.com/Su-1003/collab-notes/discussions)；文档错误和改进建议可以通过 Issue 或 PR 提交。如何写清反馈、PR 描述与审查意见，见 [Issue、PR 描述与代码审查](docs/review-and-issues.md)。

## 内容要求

- 一个 PR 聚焦一个主题；中文说明优先，命令、参数和报错保留原文。
- 命令写明前提、适用分支和预期影响；区分本地未推送与公共历史，不把强推和丢弃改动当作默认解法。
- GitHub 平台行为附官方来源；区分官方说明、已复现结果与尚未验证的推测。
- 示例使用相对路径和占位符，避免真实邮箱、凭据、日志和私人截图。发布前完成 [隐私自查](docs/open-source-privacy-checklist.md)。
- 文档之间优先使用相对链接；新增或改名文档时同步更新 README 目录与相邻页面的入口；Mermaid 图应在 GitHub 预览中人工确认。

## 修改与验证

按 [日常协作指南](docs/daily-workflow.md) 创建主题分支。提交使用 `docs: ...`；检查配置改动可用 `ci: ...` 或 `chore: ...`。

### Markdown 格式

安装 Node.js 22 或更新版本后，在仓库根目录运行固定版本的检查：

```bash
npx --yes markdownlint-cli2@0.24.2
git diff --check
```

规则位于 [.markdownlint-cli2.jsonc](.markdownlint-cli2.jsonc)。保留中文长行和表格的可读性，不要求为了字符宽度手动折行。

### 本地链接与锚点

安装 [lychee v0.24.2](https://github.com/lycheeverse/lychee/releases/tag/lychee-v0.24.2)，在根目录执行：

```bash
lychee --offline --include-fragments --no-progress README.md CONTRIBUTING.md "docs/**/*.md" ".github/**/*.md"
```

该命令检查本地链接、图片路径与本地锚点；不检查外部 URL 的可访问性。新增外链需手动打开，确认目标内容仍支持文档结论。GitHub Actions 使用相同的工具版本和检查范围，外部站点暂时故障不会阻塞文档 PR。

### 提交 PR 前

- [ ] 已查看 diff，命令的前提和影响明确。
- [ ] Markdown 格式、本地链接与锚点检查通过。
- [ ] 新增或修改的命令已在临时仓库验证；无法复现的内容已明确标注。
- [ ] 已检查工作区、完整暂存区和待推源引用历史中的隐私。
- [ ] 已人工确认新增外链与 Mermaid 预览。

## 自动检查维护

[文档检查工作流](.github/workflows/docs.yml) 在 push、PR 和手动触发时运行，仅申请读取仓库内容的权限。第三方 Action 固定到完整 commit SHA，旁注对应版本；升级时同步验证本地命令和 CI。
