---
title: "Users (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/analytics/users
description: "List User Activity"
---

# Users (Beta)

## List User Activity

**GET** `/v1/organizations/analytics/users`

Get per-user activity for a given day, with cursor-based pagination.

Returns activity metrics for each user in the organization, sorted by email
address. Use `group_by[]` for per-RBAC-group aggregates, or `filter[]` to
scope results to specific members, groups, or a chat project. Available
to organizations on a Claude Enterprise plan. Requires an API key with
the `read:analytics` scope.

[Parameters, response and examples](users/list.md)
