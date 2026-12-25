---
title: "Webhooks (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/webhooks
description: "Create Organization Webhook Endpoint, Delete Organization Webhook Endpoint, List Organization Webhook Endpoints, Regenerate Organization Webhook Endpoint Signing Secret, Get Organization Webhook Endpoint, Update Organization Webhook Endpoint"
---

# Webhooks (Beta)

## Create Organization Webhook Endpoint

**POST** `/v1/organizations/webhooks`

Create an organization webhook endpoint.

An organization webhook endpoint belongs to the organization rather than to one of its workspaces. An organization can have at most 32 organization
webhook endpoints, enabled or disabled.

The response includes the endpoint's signing secret. No read returns it, so store
it when you receive it.

Every request must include the beta header `anthropic-beta: webhooks-2026-10-07`. A request without it returns `404`, exactly as if this API did not exist. Anthropic turns organization webhook endpoints on for each organization; until yours is on, requests also return `404`. Organization webhook endpoints are in beta and are not available to organizations with HIPAA readiness enabled.

[Parameters, response and examples](webhooks/create.md)

## List Organization Webhook Endpoints

**GET** `/v1/organizations/webhooks`

List the organization's webhook endpoints.

An organization webhook endpoint belongs to the organization rather than to one of its workspaces. The list does not include webhook endpoints that
belong to a workspace.

Every request must include the beta header `anthropic-beta: webhooks-2026-10-07`. A request without it returns `404`, exactly as if this API did not exist. Anthropic turns organization webhook endpoints on for each organization; until yours is on, requests also return `404`. Organization webhook endpoints are in beta and are not available to organizations with HIPAA readiness enabled.

[Parameters, response and examples](webhooks/list.md)

## Get Organization Webhook Endpoint

**GET** `/v1/organizations/webhooks/{webhook_endpoint_id}`

Retrieve an organization webhook endpoint by ID.

Every request must include the beta header `anthropic-beta: webhooks-2026-10-07`. A request without it returns `404`, exactly as if this API did not exist. Anthropic turns organization webhook endpoints on for each organization; until yours is on, requests also return `404`. Organization webhook endpoints are in beta and are not available to organizations with HIPAA readiness enabled.

[Parameters, response and examples](webhooks/retrieve.md)

## Update Organization Webhook Endpoint

**POST** `/v1/organizations/webhooks/{webhook_endpoint_id}`

Update an organization webhook endpoint. Only the fields you send are changed.

Every request must include the beta header `anthropic-beta: webhooks-2026-10-07`. A request without it returns `404`, exactly as if this API did not exist. Anthropic turns organization webhook endpoints on for each organization; until yours is on, requests also return `404`. Organization webhook endpoints are in beta and are not available to organizations with HIPAA readiness enabled.

[Parameters, response and examples](webhooks/update.md)

## Delete Organization Webhook Endpoint

**DELETE** `/v1/organizations/webhooks/{webhook_endpoint_id}`

Delete an organization webhook endpoint.

Every request must include the beta header `anthropic-beta: webhooks-2026-10-07`. A request without it returns `404`, exactly as if this API did not exist. Anthropic turns organization webhook endpoints on for each organization; until yours is on, requests also return `404`. Organization webhook endpoints are in beta and are not available to organizations with HIPAA readiness enabled.

[Parameters, response and examples](webhooks/delete.md)

## Regenerate Organization Webhook Endpoint Signing Secret

**POST** `/v1/organizations/webhooks/{webhook_endpoint_id}/regenerate_signing_secret`

Replace an organization webhook endpoint's signing secret. The old secret stops
working immediately. The new secret is returned only in this response.

Every request must include the beta header `anthropic-beta: webhooks-2026-10-07`. A request without it returns `404`, exactly as if this API did not exist. Anthropic turns organization webhook endpoints on for each organization; until yours is on, requests also return `404`. Organization webhook endpoints are in beta and are not available to organizations with HIPAA readiness enabled.

[Parameters, response and examples](webhooks/regenerate-signing-secret.md)

## Domain types

### Beta Deleted Organization Webhook Endpoint

- `BetaDeletedOrganizationWebhookEndpoint object`

  A deleted organization webhook endpoint.

  - `type: "webhook_endpoint_deleted"`

    Always `webhook_endpoint_deleted`.

    default: webhook_endpoint_deleted

  - `webhook_endpoint_id: string`

    ID of the deleted webhook endpoint.

  - `id: string`

    **Deprecated**: Use `webhook_endpoint_id` instead; `id` always has the same value.

    ID of the deleted webhook endpoint.

### Beta New Organization Webhook Endpoint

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

### Beta Organization Webhook Endpoint

- `BetaOrganizationWebhookEndpoint object`

  A webhook endpoint that belongs to the organization rather than to one of
  its workspaces.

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

### Beta Organization Webhook Endpoint Signing Secret

- `BetaOrganizationWebhookEndpointSigningSecret object`

  An organization webhook endpoint's new signing secret.

  - `signing_secret: string`

    The new signing secret. Deliveries are signed with it from now on, and no other response returns it.

### Beta Organization Webhook Endpoint State

- `BetaOrganizationWebhookEndpointState = "disabled" or "enabled"`

  Whether deliveries are sent to an organization webhook endpoint.

  - `"disabled"`
  - `"enabled"`
