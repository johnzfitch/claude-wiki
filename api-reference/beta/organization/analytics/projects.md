---
title: "Projects (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/analytics/projects
description: "Get Project Usage"
updated: 2026-12-05
---

# Projects (Beta)

## Get Project Usage

**GET** `/v1/organizations/analytics/projects`

Get per-project activity for a given day, with cursor-based pagination.

Returns activity metrics for each project in the new projects experience,
sorted by project ID. Classic projects are reported by
`/apps/chat/projects` instead. Use `group_by[]` to break projects out per
member or per RBAC group, and `filter[]` to scope results; the parameter
descriptions list the supported dimensions. Available to organizations on
a Claude Enterprise plan. Requires an API key with the `read:analytics`
scope.

[Parameters, response and examples](projects/list.md)
