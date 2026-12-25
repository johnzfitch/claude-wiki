---
title: "Create Organization Webhook Endpoint (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/webhooks/create
description: "POST /v1/organizations/webhooks"
updated: 2026-11-30
---

# Create Organization Webhook Endpoint (Beta)

**POST** `/v1/organizations/webhooks`

Create an organization webhook endpoint.

An organization webhook endpoint belongs to the organization rather than to one of its workspaces. An organization can have at most 32 organization
webhook endpoints, enabled or disabled.

The response includes the endpoint's signing secret. No read returns it, so store
it when you receive it.

Every request must include the beta header `anthropic-beta: webhooks-2026-10-07`. A request without it returns `404`, exactly as if this API did not exist. Anthropic turns organization webhook endpoints on for each organization; until yours is on, requests also return `404`. Organization webhook endpoints are in beta and are not available to organizations with HIPAA readiness enabled.

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../../versioning.md).

- `"anthropic-beta": array of AnthropicBeta`

  This endpoint is in beta: requests must send `webhooks-2026-10-07` in this header.

  All values: [Anthropic Beta](../../../beta.md#anthropic-beta)

## Body parameters

- `enabled_events: array of "external_key.failed" or "external_key.recovered" or "external_storage.failed" or 4 more`

  The event types to deliver to the endpoint. Must list at least one.

  - `"external_key.failed"`
  - `"external_key.recovered"`
  - `"external_storage.failed"`
  - `"external_storage.recovered"`
  - `"user_profile.enforcement_action_opened"`
  - `"user_profile.enforcement_action_resolved"`
  - `"user_profile.program_status_updated"`
- `url: string`

  The HTTPS URL that deliveries are sent to.

  minLength: 1

- `description: optional string`

  Notes about the endpoint.

- `name: optional string`

  A short label for the endpoint.

## Returns

- `BetaNewOrganizationWebhookEndpoint object`

  A new organization webhook endpoint, with its signing secret.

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

  - `signing_secret: string`

    The secret Anthropic signs deliveries to the endpoint with (prefix `whsec_`). No other response returns it, so store it now. To replace it, regenerate the signing secret.

  - `state: BetaOrganizationWebhookEndpointState`

    Whether deliveries are sent to the endpoint.

    - `"disabled"`
    - `"enabled"`
  - `updated_at: string`

    When the endpoint was last changed, in RFC 3339 format.

    format: date-time

  - `url: string`

    The HTTPS URL that deliveries are sent to.

## Example

```bash
curl https://api.anthropic.com/v1/organizations/webhooks \
    -H 'Content-Type: application/json' \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: webhooks-2026-10-07' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY" \
    -d '{
          "enabled_events": [
            "user_profile.enforcement_action_opened",
            "user_profile.enforcement_action_resolved"
          ],
          "url": "https://example.com/anthropic-webhooks",
          "name": "Enforcement actions"
        }'
```

### Response (200)

```json
{
  "id": "id",
  "created_at": "2019-12-27T18:11:19.117Z",
  "description": "description",
  "disabled_reason": "disabled_reason",
  "enabled_events": [
    "external_key.failed"
  ],
  "name": "name",
  "signing_secret": "signing_secret",
  "state": "disabled",
  "updated_at": "2019-12-27T18:11:19.117Z",
  "url": "url"
}
```
