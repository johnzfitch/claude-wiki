---
title: "Skills (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/analytics/skills
description: "Get Skill Usage"
---

# Skills (Beta)

## Get Skill Usage

**GET** `/v1/organizations/analytics/skills`

Get per-skill usage for a given day, with cursor-based pagination.

Returns skill usage metrics for the organization, sorted by skill name.
Use `group_by[]` to break usage out per member, per RBAC group, or per
product surface, and `filter[]` to scope results; the parameter
descriptions list the supported dimensions. Available to organizations
on a Claude Enterprise plan. Requires an API key with the
`read:analytics` scope.

[Parameters, response and examples](skills/list.md)
