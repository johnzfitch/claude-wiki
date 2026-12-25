---
title: "Activities"
source_url: https://platform.claude.com/docs/en/api/compliance/activities
description: "Query compliance activities"
---

# Activities

## Query compliance activities

**GET** `/v1/compliance/activities`

List compliance activities for the authenticated tenant.

The tenant is the caller's parent organization, or — for an organization
with no parent — the organization itself. Returns a paginated list of
compliance activities that can be filtered by various criteria.

Some sign-in, failed sign-in, and sign-out activities, and some changes to
the parent organization's security settings, apply to several
organizations. The feed records a copy of such an activity for each
organization it applies to. A key restricted to one organization returns
that organization's copies. A copy has its own `id`, and its
`organization_id` and `organization_uuid` identify the organization it was
copied to. A key for the parent organization never returns copies, even
when the request filters by `organization_ids[]`.

A page can hold fewer than `limit` activities while `has_more` is `true`,
so keep paging until `has_more` is `false`.

[Parameters, response and examples](activities/list.md)

## Domain types

### Activity List Response

- `ActivityListResponse = AbuseDecisionReceived or AccountDeleted or AccountMigrationCompleted or 707 more`

  Fields: see [Query compliance activities](activities/list.md).
