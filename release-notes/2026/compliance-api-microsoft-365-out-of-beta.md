---
title: "Compliance API transcripts of Microsoft 365 sessions are now generally available"
source_url: https://claude.com/changelog/compliance-api-microsoft-365-out-of-beta
description: "The Compliance API's local session endpoints are now generally available for Claude for Microsoft 365 sessions in Excel, PowerPoint, Word, and Outlook."
published: 2026-09-24
---

# Compliance API transcripts of Microsoft 365 sessions are now generally available

The Compliance API's local session endpoints are now generally available for Claude for Microsoft 365 sessions in Excel, PowerPoint, Word, and Outlook.

The Compliance API's local session endpoints are now generally available for Claude for Microsoft 365 sessions in Excel, PowerPoint, Word, and Outlook, so you can build retention and review on them alongside Cowork and Claude Code.

**Note**

One thing changes in what you get back: the Activity Feed no longer returns file names, project document names, or artifact titles, including on activities recorded before this change.

To look up a name from the ID on an activity, use a [Compliance Access Key](https://claude.ai/admin-settings/api-access) with the `read:compliance_user_data` scope.

- **Launch stage:** Generally available
- **Product:** Claude
- **Feature:** Security and compliance
- **Surface:** Claude for Microsoft 365
- **Department:** Security, Legal
- **Account type:** Enterprise
- **Related links:** [Docs](../../api-guides/manage-claude/compliance-sessions.md#sessions-on-users-machines-local-sessions), [Activity Feed docs](../../api-guides/manage-claude/compliance-activity-feed.md#understand-the-activity-object), [Release notes](../../api-guides/release-notes/overview.md#september-24-2026)
