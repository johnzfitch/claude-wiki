---
title: "User Usage Report (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/analytics/user_usage_report
description: "Get Per-User Token Usage"
---

# User Usage Report (Beta)

## Get Per-User Token Usage

**GET** `/v1/organizations/analytics/user_usage_report`

[Legacy] Get per-user token usage across a date range.

Returns usage per user, ranked by the chosen token metric; `group_by[]` or `bucket_width` splits a user across several rows. Use this to see which users consume the most tokens. Only usage attributed to a user account is included, so usage with no user account, such as Code Review usage and Claude Tag usage in Slack channels, is left out. Claude Tag one-to-one direct messages are included, with product `claude-tag`, only for members who have connected a Claude account. To see all usage by product, call `GET /v1/organizations/analytics/usage_report` with `group_by[]=product`. Available to organizations on a Claude Enterprise plan. Requires an API key with the `read:analytics` scope.

This endpoint is one of the legacy Claude Enterprise usage and cost reports. For new integrations, use [`GET /v1/organizations/analytics/usage`](usage/list.md) in the Usage and Cost Analytics API instead. To move an existing integration, see [Migrate from the Claude Enterprise usage and cost reports](../../../../api-guides/manage-claude/usage-cost-analytics-api.md#migrate-from-the-claude-enterprise-usage-and-cost-reports).

[Parameters, response and examples](user-usage-report/list.md)
