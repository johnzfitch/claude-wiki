---
title: "The Usage and Cost Analytics API is now available in beta"
source_url: https://claude.com/changelog/usage-cost-analytics-api
description: "The new API reports token usage and cost for Claude Console and Claude Enterprise through the same endpoints, in beta. The older reports are now legacy."
published: 2026-10-29
---

# The Usage and Cost Analytics API is now available in beta

The new API reports token usage and cost for Claude Console and Claude Enterprise through the same endpoints, in beta. The older reports are now legacy.

The Usage and Cost Analytics API is now available in beta, reporting token usage and cost for [Claude Console](https://platform.claude.com/cost) and Claude Enterprise organizations through the same endpoints.

Filter and group by model, workspace, API key (Console only), or the user or service account behind each request, and split results into daily, hourly, or per-minute buckets.

Requests need the `analytics-usage-cost-2026-08-24` header, and data typically refreshes within 4 hours but can take up to 24. The Usage and Cost API, and the usage and cost report endpoints of the Claude Enterprise Analytics API, are now legacy. All of them remain supported, and the docs show how to migrate.

- **Launch stage:** Beta
- **Product:** Claude, Claude Platform
- **Feature:** Usage and billing
- **Department:** IT and admins, Finance
- **Account type:** Enterprise, API
- **Related links:** [Docs](../../api-guides/manage-claude/usage-cost-analytics-api.md), [Move from Usage API](../../api-guides/manage-claude/usage-cost-analytics-api.md#migrate-from-the-usage-and-cost-api), [Move Enterprise reports](../../api-guides/manage-claude/usage-cost-analytics-api.md#migrate-from-the-claude-enterprise-usage-and-cost-reports)
