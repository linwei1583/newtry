# DSH Agent 端到端演示

这个文件由本机的 **DeepSeek Harness** agent 在一次完整流程演示中创建，用来验证：

- 通过 SSH 克隆仓库
- 新建分支并提交
- 推送到远端
- 用 `gh` 发起 Pull Request

演示时间：2026-12-06
执行的命令（摘要）：

```bash
git clone git@github.com:linwei1583/newtry.git
git checkout -b demo/dsh-agent-flow
git add docs/agent-demo.md
git commit -m "docs: add DSH agent end-to-end demo note"
git push -u origin demo/dsh-agent-flow
gh pr create --base master --head demo/dsh-agent-flow
```

这个 PR 只新增本文件，不改动 `app.js`、`index.html`、`styles.css` 和 `scripts/`，也不会影响数据更新工作流（它的触发条件是推送到 `master`，PR 不触发）。

合并后如需清理，直接删除本文件即可。
