# Issue、PR 描述与代码审查

把改动推上远端只是开始。Issue 要让别人知道问题是什么，PR 描述要说明改动的理由与证据，审查则是在合并前由另一个人检查范围、正确性和影响。下面是一套适用于本仓库文档、也能用于代码仓库的最低协作惯例。

## 1. 先选对载体，别让信息散落

| 你要做的事 | 先到哪里 | 写什么 |
| --- | --- | --- |
| 报告可复现的错误或难以理解的文档内容 | Issue | 位置、原文或现象、期望结果、依据或复现步骤 |
| 提出尚未定案的方案、征集做法 | Discussions | 使用场景、已有尝试、需要讨论的分歧 |
| 已有具体改动，需要评审或合入 | Pull Request | 为什么改、改了什么、怎样验证；未完成时用 Draft |
| 范围明确的小修正，如错别字、失效链接 | 直接 Pull Request | 可以不为小修先开 Issue，但仍要写清改动和验证 |

本仓库提供了 [文档反馈模板](../.github/ISSUE_TEMPLATE/doc-feedback.yml) 和 [PR 模板](../.github/pull_request_template.md)。模板只是最低字段提示，不要只写标题就提交。发新 Issue 或 PR 前先搜索已有内容；能补充在原讨论里的，就不另开重复线程。

## 2. Issue：让人不必追问就能复现

标题直接写受影响的页面或观察到的现象；一个 Issue 聚焦一个可以独立处理的问题。正文至少交代：

- **位置与原文**：文件名、章节或链接；引用出错的原句，让读者无需猜“哪里有问题”。
- **现象与期望**：现在会怎样、你认为应该怎样。若涉及命令，写清执行前的状态与具体操作。
- **依据**：是官方文档的规定、你实际复现的结果，还是尚待验证的推测。文档写错就贴官方来源；命令写错就给版本、终端和完整报错。
- **补充材料**：必要的日志、截图或最小示例。原始报错用代码块保留关键字，方便搜索和定位。

提改进建议时，先说明遇到的场景和当前不便，再提出期望；不要把个人偏好写成平台规则。提交前移除 token、cookie、真实邮箱、姓名、学号、私钥、带用户名的本机绝对路径等隐私信息，用占位符和脱敏后的日志代替，详见 [开源发布隐私自查清单](open-source-privacy-checklist.md)。

## 3. PR 描述：回答为什么改、改了什么、如何确认

使用 [PR 模板](../.github/pull_request_template.md)，至少把三块写实：

- **改动与原因**：先说解决的问题和关联 Issue，再说本次实际改了什么。实现或范围有变化时更新描述，不留下已经过时的计划。
- **验证**：写出真正执行过的检查、环境与结果；例如 Markdown 格式、链接检查通过，Mermaid 已在预览中确认。没有执行的检查不要写“已通过”，无法验证的部分直接注明。
- **影响**：是否改变既有约定、需要其他贡献者额外做什么、哪些内容明确不在本 PR 范围内。纯文档改动也值得说清读者会看到什么变化。

一个 PR 围绕一个主题；顺手发现的另一件事，除非是修正本次引入的问题，否则单独开 PR 或 Issue。描述应当让审查者不必翻聊天记录就能理解来龙去脉。

如果改动还没完成、或只是想先展示方向，使用 **Draft PR**（`gh pr create --draft`）。Draft PR 不能被合并；准备接收正式反馈时，先确认描述与验证覆盖当前差异，再点 **Ready for review**。范围后来又明显变化时，可以改回 Draft 并说明还在等什么。

### 用关闭关键词关联 Issue

在 PR 描述或提交信息中写入 GitHub 支持的关闭关键词，例如：

```text
Fixes #12
```

关键词只有在 PR 的目标分支是仓库**默认分支**时才会生效。合并到默认分支后，GitHub 会关闭关联的 Issue；若 PR 指向其他分支，关键词会被忽略。多个 Issue 要各写一次，例如 `Fixes #12, closes #34`；跨仓库则写 `Fixes owner/repo#100`。只想引用而不自动关闭时，使用普通链接或 `Refs #12`，并说明二者的关系。

自动关闭节省的是收尾操作，不代表问题已经验证解决。合并前确认改动确实回应了 Issue；关闭词也不能代替“为什么这样改”的说明。

## 4. 审查：先理解目标，再检查改动

拥有仓库读取权限即可参与评论和审查；能否被请求审查、批准是否足够合并，则取决于仓库权限与分支规则。建议按以下顺序：

1. 先读 Issue 和 PR 描述，确认目标、非目标与约束。
2. 看**整个 PR 的 diff**（Files changed），不要只看最近一次提交；需要时切到 PR 分支运行检查，或点开被引用的官方来源核对。
3. 把发现分成会导致错误、超出范围或带来隐私风险的问题，以及措辞、命名等非阻断建议。每条意见指出具体位置、理由和可执行的下一步，不只说“感觉不对”。

提交审查时，GitHub 提供三种结论：

| 结论 | 什么时候选 | 对作者的含义 |
| --- | --- | --- |
| Comment | 一般反馈、提问或非阻断建议 | 没有明确批准，也不必然要求合并前修改 |
| Approve | 没有合并前必须解决的问题 | 同意按当前改动合入 |
| Request changes | 有明确问题应在合并前处理 | 先修改，或在有依据的解释达成一致后重新请求审查 |

`Request changes` 是否真的阻止合并，取决于仓库的规则集或分支保护配置；即使仍能点合并，也不应跳过已提出的阻断问题。若仓库启用了“新提交后旧批准失效”，追加修改后需要重新审查；作者应主动点 **Re-request review**，并在评论中指出重点看哪里。

审查文档时，重点核对结论有没有依据、命令的前提与影响是否写对、互链与 Mermaid 是否可用、有没有新增隐私信息。审查代码时，再核对边界与错误路径、测试覆盖、兼容性、权限和数据安全。只留一句“LGTM”不是有效审查。

## 5. 把意见处理完，而不是只让页面变绿

- **逐条回应**：说明已在哪个提交修改、为什么不采纳，或哪里还不清楚。追加实质修改并重新请求审查；不要只推新提交却让旧问题无人应答。
- **采纳建议**：GitHub 的建议修改可单条 **Commit suggestion**，也可用 **Add suggestion to batch** 合成一个提交。采纳会在 PR 分支产生新提交；按官方说明，建议者会因此成为共同作者，署名规则见 [提交署名与 Co-authored-by](commit-and-coauthor.md)。提交前仍要检查建议本身是否正确，不要盲点。
- **处理后再解决对话**：修改完成或解释得到认可后，再 Resolve conversation。不要替别人点掉尚未回答的问题来清空待办；不同意时给证据或反例，仍未达成一致可请维护者裁决，不对人下判断。
- **超范围的意见另开 Issue**：本次 PR 只完成原主题，后续事项用新 Issue 跟踪，并在 PR 里说明为什么不属于本次改动。

合并前，确认目标分支正确、最新提交上的必需检查已通过、应处理的审查意见都有结论，再按 [PR 流程与合并策略](pr-merge-strategies.md) 选择合并方式。批准和绿灯只说明满足了仓库的门槛，不等于每个细节都已被验证；实质修改后要重新核对。

## 官方依据

- [GitHub：Pull request reviews](https://docs.github.com/en/pull-requests/reference/pull-request-reviews)
- [GitHub：Approving a pull request with required reviews](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/approving-a-pull-request-with-required-reviews)
- [GitHub：Reviewing proposed changes in a pull request](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/reviewing-proposed-changes-in-a-pull-request)
- [GitHub：Incorporating feedback in your pull request](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/incorporating-feedback-in-your-pull-request)
- [GitHub：Linking a pull request to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue)
- [GitHub：Pull requests — Draft pull requests](https://docs.github.com/en/pull-requests/reference/pull-requests#draft-pull-requests)
- [GitHub：Creating an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/creating-an-issue)

[返回首页](../README.md) · [日常协作操作指南](daily-workflow.md) · [PR 流程与合并策略](pr-merge-strategies.md)
