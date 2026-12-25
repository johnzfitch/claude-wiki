---
title: "Enterprise organizations can now delete Claude Tag sessions"
source_url: https://claude.com/changelog/delete-claude-tag-sessions
description: "Enterprise organizations can now delete Claude Tag sessions automatically after a set period of inactivity, or one at a time through a beta Compliance API endpoint."
published: 2026-12-04
---

# Enterprise organizations can now delete Claude Tag sessions

Enterprise organizations can now delete Claude Tag sessions automatically after a set period of inactivity, or one at a time through a beta Compliance API endpoint.

Enterprise organizations can now delete Claude Tag sessions, along with their transcripts, so they keep only what they need. Set **Retention period for Claude Tag sessions** in [**Organization settings > Data and privacy**](https://claude.ai/admin-settings/data-privacy-controls), and the setting can delete sessions that stay inactive longer than that period.

To delete a single session started in Slack, send a `DELETE` request with its ID to the beta [Compliance API](../../api-guides/manage-claude/compliance-api-access.md) endpoint.

Deleting a Claude Tag session stops any work still running in it, you lose any output that isn't saved yet, and you can't restore the session.

- **Product:** Claude Tag
- **Feature:** Admin controls, Security and compliance
- **Department:** IT and admins
- **Account type:** Enterprise
- **Related links:** [Docs](../../claude-apps/claude-tag/concepts/data-lifecycle.md)
