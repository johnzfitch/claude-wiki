---
title: "Auto-delete idle sessions in Claude Desktop on third-party (3P)"
source_url: https://claude.com/changelog/desktop-3p-session-retention
description: "Admins of Claude Desktop on third-party (3P) can now choose how many days idle sessions stay on people's devices before they're deleted."
published: 2026-09-10
---

# Auto-delete idle sessions in Claude Desktop on third-party (3P)

Admins of Claude Desktop on third-party (3P) can now choose how many days idle sessions stay on people's devices before they're deleted.

You can now have idle chat, Cowork, and Code sessions permanently deleted from people's devices automatically, along with the files the app stored for them, after a number of days you choose.

To start, set `chatSessionRetentionDays`, `coworkSessionRetentionDays`, or `codeSessionRetentionDays` to a number of days, one setting per kind of session; sessions are kept for any kind whose setting you leave unset.

Session retention is available now for organizations that run [Claude Desktop on third-party (3P)](../../claude-apps/third-party/claude-desktop/overview.md), which sends model inference through a provider the organization configures.

See the [docs](../../claude-apps/third-party/claude-desktop/data-storage.md) for more details.

- **Product:** Claude
- **Feature:** Admin controls
- **Surface:** Desktop
- **Department:** IT and admins
- **Related links:** [Docs](../../claude-apps/third-party/claude-desktop/data-storage.md#automatic-deletion-of-idle-sessions), [Release notes docs](../../claude-apps/cowork/changelog.md)
