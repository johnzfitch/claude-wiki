---
title: "Get Cost Report (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/cost_report/retrieve
description: "GET /v1/organizations/cost_report"
updated: 2026-12-06
---

# Get Cost Report (Beta)

**GET** `/v1/organizations/cost_report`

[Legacy] Get a report of your organization's Claude API costs in USD, aggregated into daily buckets.

This endpoint is part of the legacy Usage and Cost API. For new integrations, use [`GET /v1/organizations/analytics/cost`](../analytics/cost/list.md) in the Usage and Cost Analytics API instead. To move an existing integration, see [Migrate from the Usage and Cost API](../../../../api-guides/manage-claude/usage-cost-analytics-api.md#migrate-from-the-usage-and-cost-api).

## Query parameters

- `starting_at: string`

  Time buckets that start on or after this RFC 3339 timestamp will be returned.
  Each time bucket will be snapped to the start of the minute/hour/day in UTC.

  format: date-time

- `bucket_width: optional "1d"`

  Time granularity of the response data.

  default: 1d

- `ending_at: optional string`

  Time buckets that end before this RFC 3339 timestamp will be returned.

  format: date-time

- `"group_by[]": optional array of "description" or "workspace_id"`

  Group by any subset of the available options.

  - `"description"`
  - `"workspace_id"`
- `limit: optional number`

  Maximum number of time buckets to return in the response.

  default: 7, minimum: 1, maximum: 31

- `page: optional string`

  Optionally set to the `next_page` token from the previous response.

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../../versioning.md).

- `"anthropic-beta": optional array of AnthropicBeta`

  Optional header to specify the beta version(s) you want to use.

  All values: [Anthropic Beta](../../../beta.md#anthropic-beta)

## Returns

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

## Errors

Any method can also return the general [HTTP errors](../../../errors.md).

Each code below is the value of `error.details.error_code` in the response body.

- `report_page_too_large` (HTTP status 400)

  The requested page of the report has more usage than one page can hold. Send a lower `limit` and page through the rest.

- `too_many_report_groups` (HTTP status 400)

  A day in the report has usage in more groups than the report can return. The error message names the endpoint to use instead.

## Example

```bash
curl -G https://api.anthropic.com/v1/organizations/cost_report \
    -H 'anthropic-version: 2026-10-21' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY" \
    -d 'starting_at=2024-10-30T23:58:27.427722Z'
```

### Response (200)

```json
{
  "data": [
    {
      "ending_at": "2025-08-02T00:00:00Z",
      "results": [
        {
          "amount": "123.78912",
          "context_window": "0-200k",
          "cost_type": "tokens",
          "currency": "USD",
          "description": "Claude Opus 5.5 Usage - Input Tokens",
          "inference_geo": "global",
          "model": "claude-opus-5-5",
          "service_tier": "standard",
          "speed": "standard",
          "token_type": "cache_creation.ephemeral_1h_input_tokens",
          "workspace_id": "wrkspc_01AbCdEfGhJkLmNpQrStUvWx"
        }
      ],
      "starting_at": "2025-08-01T00:00:00Z"
    }
  ],
  "has_more": true,
  "next_page": "page_MjAyNS0wNS0xNFQwMDowMDowMFo="
}
```
