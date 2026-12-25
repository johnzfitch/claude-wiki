---
title: "Suspend session deletion ends December 17"
source_url: https://claude.com/changelog/suspend-session-deletion-ends-december-17
description: "Suspend session deletion in Claude Desktop on third-party clouds stops working on December 17. To keep the idle sessions it kept, set all three retention periods to 3,650 days first."
published: 2026-11-03
---

# Suspend session deletion ends December 17

Suspend session deletion in Claude Desktop on third-party clouds stops working on December 17. To keep the idle sessions it kept, set all three retention periods to 3,650 days first.

If you're an admin of Claude Desktop on a third-party cloud and use Suspend session deletion (`sessionRetentionHold`), act before 12 pm PT on December 17, 2026, or the idle sessions it kept are deleted for good. From then, [version 4.16336.0 and later](../../claude-apps/third-party/claude-desktop/configuration-changelog.md) ignore the setting, and your retention periods apply.

Chats are deleted with their files, Cowork tasks with their uploads and outputs, and Code sessions with their conversation. Uncommitted work in a chosen folder, projects, and memory stay. Users see no warning in the app.

To keep the sessions, update your configuration in this order:

1. Set `chatSessionRetentionDays`, `coworkSessionRetentionDays`, and `codeSessionRetentionDays` to 3,650 days in the configuration that sets them, and in each per-group policy that sets any of them.
2. Once devices have the new periods, remove `sessionRetentionHold`.

- **Launch stage:** Deprecated
- **Product:** Claude
- **Feature:** Admin controls
- **Surface:** Desktop
- **Department:** IT and admins
- **Related links:** [Docs](../../claude-apps/third-party/claude-desktop/configuration.md#tasksessionretentiondays), [Release notes](../../claude-apps/third-party/claude-desktop/configuration-changelog.md)
