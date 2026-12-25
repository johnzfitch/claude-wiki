---
title: "Usage Report (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/analytics/usage_report
description: "Get Token Usage Over Time"
---

# Usage Report (Beta)

## Get Token Usage Over Time

**GET** `/v1/organizations/analytics/usage_report`

[Legacy] Get token usage over time across a date range.

Returns token usage bucketed by minute, hour, or day, optionally broken down by one or more `group_by[]` dimensions, such as product or model. Available to organizations on a Claude Enterprise plan. Requires an API key with the `read:analytics` scope.

This endpoint is one of the legacy Claude Enterprise usage and cost reports. For new integrations, use [`GET /v1/organizations/analytics/usage`](usage/list.md) in the Usage and Cost Analytics API instead. To move an existing integration, see [Migrate from the Claude Enterprise usage and cost reports](../../../../api-guides/manage-claude/usage-cost-analytics-api.md#migrate-from-the-claude-enterprise-usage-and-cost-reports).

[Parameters, response and examples](usage-report/list.md)
