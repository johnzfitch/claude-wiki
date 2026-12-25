---
title: "Apps (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/analytics/apps
description: "Chat"
---

# Apps (Beta)

## Apps › Chat › Projects

### Get Chat Project Usage

**GET** `/v1/organizations/analytics/apps/chat/projects`

Get per-project activity for a given day, with cursor-based pagination.

Returns activity metrics for each project in the organization, sorted by
project ID. Use `group_by[]` to break projects out per member or per RBAC
group, and `filter[]` to scope results; the parameter descriptions list the
supported dimensions. Available to organizations on a Claude Enterprise
plan. Requires an API key with the `read:analytics` scope.

[Parameters, response and examples](apps/chat/projects/list.md)
