---
title: "Compliance teams can now get transcripts of sessions on people's own machines"
source_url: https://claude.com/changelog/compliance-api-local-sessions-beta
description: "The Compliance API now returns transcripts of Cowork and Claude Code sessions that run on your users' machines. In beta."
published: 2026-08-11
---

# Compliance teams can now get transcripts of sessions on people's own machines

The Compliance API now returns transcripts of Cowork and Claude Code sessions that run on your users' machines. In beta.

Cowork and Claude Code sessions on users' machines can now be part of your audit process, with some exceptions. The Compliance API returns transcripts of those sessions, in beta for Enterprise organizations.

List sessions across the organization, fetch one session's metadata, or pull its transcript, with your existing [Compliance Access Key](https://claude.ai/admin-settings/api-access).

Separately, Claude API responses carry an `anthropic-workspace-id` header naming the workspace the request resolved to.

- **Launch stage:** Beta
- **Product:** Claude, Claude Code
- **Feature:** Security and compliance
- **Surface:** Desktop
- **Department:** Security, Legal
- **Account type:** Enterprise, API
- **Related links:** [Docs](../../api-guides/manage-claude/compliance-sessions.md#sessions-on-users-machines-local-sessions), [Workspace header docs](../../api-guides/manage-claude/workspaces.md#identify-the-workspace-behind-an-api-response)
