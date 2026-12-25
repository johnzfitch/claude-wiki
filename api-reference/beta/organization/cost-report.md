---
title: "Cost Report (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/cost_report
description: "Get Cost Report"
---

# Cost Report (Beta)

## Get Cost Report

**GET** `/v1/organizations/cost_report`

[Legacy] Get a report of your organization's Claude API costs in USD, aggregated into daily buckets.

This endpoint is part of the legacy Usage and Cost API. For new integrations, use [`GET /v1/organizations/analytics/cost`](analytics/cost/list.md) in the Usage and Cost Analytics API instead. To move an existing integration, see [Migrate from the Usage and Cost API](../../../api-guides/manage-claude/usage-cost-analytics-api.md#migrate-from-the-usage-and-cost-api).

[Parameters, response and examples](cost-report/retrieve.md)

## Domain types

### Beta Cost Report

- `BetaCostReport object`
  - `data: array of object`

    List of time buckets for this page, oldest first: one per `bucket_width` interval, including intervals with no costs (their `results` list is empty). A page holds at most `limit` buckets.

    - `ending_at: string`

      End of the time bucket (exclusive) in RFC 3339 format.

      format: date-time

    - `results: array of object`

      List of cost items for this time bucket. There may be multiple items if one or more `group_by[]` parameters are specified.

      - `amount: string`

        Cost amount in lowest currency units (e.g. cents) as a decimal string. For example, `"123.45"` in `"USD"` represents `$1.23`.

      - `context_window: BetaAnalyticsContextWindow or null`

        Input context window used. `null` if not grouping by description or for non-token costs.

        - `"0-200k"`
        - `"200k-1M"`
      - `cost_type: "code_execution" or "session_usage" or "tokens" or "web_search" or null`

        Type of cost. `null` if not grouping by description.

        - `"code_execution"`
        - `"session_usage"`
        - `"tokens"`
        - `"web_search"`
      - `currency: string`

        Currency code for the cost amount. Currently always `"USD"`.

      - `description: string or null`

        Description of the cost item. `null` if not grouping by description.

      - `inference_geo: BetaAnalyticsInferenceGeoFilter or null`

        Inference geo used matching requests' `inference_geo` parameter if set, otherwise the workspace's `default_inference_geo`.
        For models that do not support specifying `inference_geo` the value is `"not_available"`. Always `null` if not grouping by inference geo.

        - `"global"`
        - `"not_available"`
        - `"us"`
      - `model: string or null`

        Model name used. `null` if not grouping by description, for non-token costs, or for token costs with no model ID.

      - `service_tier: "batch" or "standard" or null`

        Service tier used. `null` if not grouping by description or for non-token costs.

        - `"batch"`
        - `"standard"`
      - `speed: "standard" or "fast" or null`

        Speed used. `null` if not grouping by description, or for non-token costs.

        - `"standard"`
        - `"fast"`
      - `token_type: BetaAnalyticsTokenType or null`

        Type of token. `null` if not grouping by description or for non-token costs.

        - `"cache_creation.ephemeral_1h_input_tokens"`
        - `"cache_creation.ephemeral_5m_input_tokens"`
        - `"cache_read_input_tokens"`
        - `"output_tokens"`
        - `"uncached_input_tokens"`
      - `workspace_id: string or null`

        ID of the Workspace this cost is associated with. `null` if not grouping by workspace or for the default workspace.

    - `starting_at: string`

      Start of the time bucket (inclusive) in RFC 3339 format.

      format: date-time

  - `has_more: boolean`

    Indicates if there are more results.

  - `next_page: string or null`

    Opaque cursor for the next page, or `null` when `has_more` is false. Pass it as the `page` parameter in the next request.
