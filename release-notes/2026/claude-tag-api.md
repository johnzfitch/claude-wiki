---
title: "Claude Tag API is now available to manage Slack settings from code"
source_url: https://claude.com/changelog/claude-tag-api
description: "New endpoints for Claude Enterprise let you read and change Claude Tag settings on channels and workspaces. In beta."
published: 2026-10-23
---

# Claude Tag API is now available to manage Slack settings from code

New endpoints for Claude Enterprise let you read and change Claude Tag settings on channels and workspaces. In beta.

You can now manage Claude Tag from your own systems with the Claude Tag API. Turn Claude on channel by channel from an approval workflow, keep your configuration in version control, or audit what applies in every Slack channel, including where each setting comes from.

The `/v1/organizations/claude_tag/` endpoints are in beta for Claude Enterprise, with the `experimental-claude-tag-2026-10-21` header. Your Primary Owner creates an [Admin API key](https://claude.ai/admin-settings/api-access) in claude.ai with the `read:claude_tag` or `write:claude_tag` scope. It isn't currently available to Claude Console organizations.

- **Launch stage:** Beta
- **Product:** Claude, Claude Tag
- **Feature:** Admin controls
- **Surface:** Slack
- **Department:** IT and admins
- **Account type:** Enterprise
- **Related links:** [Create an Admin API key](https://claude.ai/admin-settings/api-access), [Docs](../../api-guides/manage-claude/claude-tag-api.md), [Claude Tag docs](../../claude-apps/claude-tag/overview.md)
