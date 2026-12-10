---
github: minor
agent: patch
---
`github` can now watch specific repositories (`--repos owner/repo,...`) directly for new and updated issues and pull requests without GitHub Watch, adds `pulls_and_issues`, `pulls` and `issues` wake policies, and includes pull request file diffs and recent issue/PR comments in `github.read`. Connected channel accounts now deliver events to the Behavior Tree by default without triggering `unhandled_world` on unaddressed traffic, and inject their space vocabulary into shared-space turns.
<!-- zh -->
`github` 渠道现支持直接监听指定仓库（`--repos owner/repo,...`）的新增与更新 Issue 和 Pull Request（无需开启 GitHub Watch），新增 `pulls_and_issues`、`pulls`、`issues` 唤醒策略，并在 `github.read` 中返回 PR 变更文件补丁与近期评论列表。已连接的渠道账号默认将事件送达行为树且不会在未点名消息上误触发 `unhandled_world`，并在共享空间回合自动注入空间动作词表。
