---
title: "The Compliance API returns Claude Tag sessions"
source_url: https://claude.com/changelog/compliance-api-claude-tag
description: "Transcripts of Claude Tag sessions started in Slack, with the key and scope you already use. In beta."
published: 2026-11-03
---

# The Compliance API returns Claude Tag sessions

Transcripts of Claude Tag sessions started in Slack, with the key and scope you already use. In beta.

What people hand to Claude in Slack can be part of the same compliance review as their chats and Cowork sessions. The Compliance API's remote session endpoints return transcripts of Claude Tag sessions started in Slack, in beta for Claude Enterprise organizations, including sessions on a self-hosted runner pool.

Use your existing [Compliance Access Key](https://claude.ai/admin-settings/api-access) with the `read:compliance_user_data` scope, with nothing else to turn on.

Sessions started by a mention belong to Claude's agent rather than a person, so a list filtered by `user_ids[]` leaves them out.

**Important**

Removing a channel from Claude Tag deletes its transcripts, so export what you must keep first.

- **Launch stage:** Beta
- **Product:** Claude, Claude Tag
- **Feature:** Security and compliance
- **Surface:** Slack
- **Department:** Security, Legal
- **Account type:** Enterprise
- **Related links:** [Docs](../../api-guides/manage-claude/compliance-sessions.md), [Compliance API docs](../../api-guides/manage-claude/compliance-api.md)
