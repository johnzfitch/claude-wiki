---
title: "Artifacts (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/analytics/artifacts
description: "Get Artifact Activity"
---

# Artifacts (Beta)

## Get Artifact Activity

**GET** `/v1/organizations/analytics/artifacts`

Get artifact-creation activity for a given day, broken out by MIME type.

Returns the full (`artifact_type`, `is_shared`) cube for the organization;
`next_page` is null except for grouped queries, which paginate. The cube
can be broken out per product, per member, or per RBAC group via
`group_by[]`, and scoped via `filter[]`. Requires an API key with the
`read:analytics` scope.

[Parameters, response and examples](artifacts/list.md)
