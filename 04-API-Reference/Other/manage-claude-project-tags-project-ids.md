---
title: "Project IDs for project tags - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/project-tags/project-ids"
category: "04-API-Reference/Other"
fetched_at: "2026-12-19T06:26:57Z"
tags: ["api"]
---

2.  [Classify cost with project tags](manage-claude-project-tags.md)

# Project IDs for project tags

Where to get claude.ai project IDs for the project tag endpoints, and how protected, upgraded, and archived projects behave.

This page lists the sources of project IDs for [project tags](manage-claude-project-tags.md) and the kinds of project that need special handling.

## Sources of project IDs



If you use the Compliance API, keep its `read:compliance_user_data` scope on a separate key, not on the one that sets project tags. A key with that scope can read every chat, file, and project in your organization.

For a classic project’s ID or for many IDs at once, use one of these sources:

- **Export CSV** on the [spend by project or tag](https://claude.ai/admin-settings/usage/projects) page under **Organization settings** in claude.ai
  - **What you need:** A role that can view spend by project
  - **What it lists:** Projects of both kinds with spend in the period that you choose, up to the last 30 days
  - **Where the ID is:** The **Project ID** column when you group by project
- [Get Chat Project Usage](../Admin/beta-organization-analytics-apps-chat-projects-list.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. for classic projects and [`GET /v1/organizations/analytics/projects`](manage-claude-analytics-api.md#how-metrics-are-defined) for the new projects experience, in the [Claude Enterprise Analytics API](manage-claude-analytics-api.md#get-access-to-the-claude-enterprise-analytics-api)
  - **What you need:** The Analytics API turned on and the `read:analytics` scope
  - **What it lists:** Projects with activity (for classic projects, chat activity) in the period that you ask for
  - **Where the ID is:** `project_id`
- [List projects](../Admin/compliance-apps-projects-list.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. in the [Compliance API](manage-claude-compliance-api.md)
  - **What you need:** The Compliance API turned on and the `read:compliance_user_data` scope
  - **What it lists:** Every project, including deleted classic projects and projects that nobody has used
  - **Where the ID is:** `id`

The CSV file shows **Private project** in place of the name of any project that isn’t open to your whole organization.

If you can’t get a classic project’s ID, someone who can edit the project can tag it in claude.ai.

## Which ID and Admin API key to use

These cases affect which ID and which Admin API key a request needs:

- **Projects in the new projects experience:** `claude_project_id` in the response holds the project’s `chan_` ID.
- **Archived projects:** An archived classic project might be one that was upgraded. See [Upgraded projects](#upgraded-projects).
- **Projects in linked organizations:** Each Claude organization linked under a parent organization needs its own Admin API key.

## Projects protected with trusted devices

A project in the new projects experience can be protected so that people can use it only on a device that they registered as trusted. This affects project tags in these ways:

- An Admin API key isn’t tied to a device. Requests for such a project’s tags return the same `404` error as for a deleted project.
- The project keeps its tags.
- No API shows which projects are protected.

If **Require trusted devices** is on, a private project that someone creates on a trusted device can start out protected. The setting is under **Remote sessions** on the [Capabilities](https://claude.ai/admin-settings/capabilities) page under **Organization settings** in claude.ai. The project stays protected if your organization later turns the setting off.

## Upgraded projects

An upgrade archives the classic project and creates the upgraded project, a project in the new projects experience with its own ID. This affects project tags in these ways:

- **Both IDs work:** You can use either ID with these endpoints.
- **New work runs in the upgraded project:** To tag that work, use the upgraded project’s ID. A tag set with the classic ID after the upgrade stays on the classic project and doesn’t reach the upgraded project.
- **No field links the two IDs:** Copy the upgraded project’s ID from its claude.ai URL after `/project/` and before any question mark, or see [Sources of project IDs](#sources-of-project-ids).
- **Tags normally carry over:** The upgraded project normally gets the classic project’s tags. Projects upgraded on or before November 30, 2026, might need their tags added again.
- **Older chats and sessions stay:** Usage from chats and sessions that started before the upgrade still counts under the classic project and its tags.

[PreviousClassify cost with project tags](manage-claude-project-tags.md)[NextProject tags troubleshooting](manage-claude-project-tags-troubleshooting.md)
