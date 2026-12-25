---
title: "List Organization Webhook Endpoints (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/webhooks/list
description: "GET /v1/organizations/webhooks"
updated: 2026-11-30
---

# List Organization Webhook Endpoints (Beta)

**GET** `/v1/organizations/webhooks`

List the organization's webhook endpoints.

An organization webhook endpoint belongs to the organization rather than to one of its workspaces. The list does not include webhook endpoints that
belong to a workspace.

Every request must include the beta header `anthropic-beta: webhooks-2026-10-07`. A request without it returns `404`, exactly as if this API did not exist. Anthropic turns organization webhook endpoints on for each organization; until yours is on, requests also return `404`. Organization webhook endpoints are in beta and are not available to organizations with HIPAA readiness enabled.

## Query parameters

- `after_id: optional string`

  ID of the object to use as a cursor for pagination. When provided, returns the page of results immediately after this object.

- `before_id: optional string`

  ID of a webhook endpoint to use as a cursor. Returns the first `limit` endpoints that come before it in list order, not the `limit` endpoints just before it.

- `limit: optional number`

  Number of items to return per page, up to `100`. The default, `0`, means `20`.

  default: 0, minimum: 0, maximum: 100

- `order: optional "asc" or "desc"`

  Sort order by `created_at`. Defaults to `desc`, newest first.

  - `"asc"`
  - `"desc"`

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../../versioning.md).

- `"anthropic-beta": array of AnthropicBeta`

  This endpoint is in beta: requests must send `webhooks-2026-10-07` in this header.

  All values: [Anthropic Beta](../../../beta.md#anthropic-beta)

## Returns

- `data: array of BetaOrganizationWebhookEndpoint`

  The organization webhook endpoints on this page.

  - `id: string`

    ID of the webhook endpoint.

  - `created_at: string`

    When the endpoint was created, in RFC 3339 format.

    format: date-time

  - `description: string`

    Notes about the endpoint. An empty string when none were given.

  - `disabled_reason: string`

    Why Anthropic disabled the endpoint automatically. An empty string when the endpoint is enabled, or when you disabled it.

  - `enabled_events: array of "external_key.failed" or "external_key.recovered" or "external_storage.failed" or 4 more`

    The event types delivered to the endpoint.

    - `"external_key.failed"`
    - `"external_key.recovered"`
    - `"external_storage.failed"`
    - `"external_storage.recovered"`
    - `"user_profile.enforcement_action_opened"`
    - `"user_profile.enforcement_action_resolved"`
    - `"user_profile.program_status_updated"`
  - `name: string`

    A short label for the endpoint. An empty string when none was given.

  - `state: BetaOrganizationWebhookEndpointState`

    Whether deliveries are sent to the endpoint.

    - `"disabled"`
    - `"enabled"`
  - `updated_at: string`

    When the endpoint was last changed, in RFC 3339 format.

    format: date-time

  - `url: string`

    The HTTPS URL that deliveries are sent to.

- `has_more: boolean`

  Whether more endpoints follow this page in list order. With `before_id`, only endpoints before the cursor count.

- `first_id: optional string or null`

  First ID in the `data` list.

- `last_id: optional string or null`

  Last ID in the `data` list. Can be used as the `after_id` for the next page.

## Example

```bash
curl https://api.anthropic.com/v1/organizations/webhooks \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: webhooks-2026-10-07' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

### Response (200)

```json
{
  "data": [
    {
      "id": "id",
      "created_at": "2019-12-27T18:11:19.117Z",
      "description": "description",
      "disabled_reason": "disabled_reason",
      "enabled_events": [
        "external_key.failed"
      ],
      "name": "name",
      "state": "disabled",
      "updated_at": "2019-12-27T18:11:19.117Z",
      "url": "url"
    }
  ],
  "has_more": true,
  "first_id": "first_id",
  "last_id": "last_id"
}
```
