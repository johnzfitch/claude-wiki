---
title: "List Connector Request Requesters (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/connector_requests/requesters/list
description: "GET /v1/organizations/connector_requests/{directory_connector_id}/requesters"
updated: 2026-12-09
---

# List Connector Request Requesters (Beta)

**GET** `/v1/organizations/connector_requests/{directory_connector_id}/requesters`

List the members who asked for one directory connector, one entry per request, newest
first.

A member who asked again after a decision has one entry per request, and only current
members' requests are listed. The entries that one decision answered share its
`resolution_id`, so filter by `resolution_ids[]` to list the members one decision
answered. Returns `404` when no current member of the organization has asked for the
connector.

**Accepted credentials:** an Admin API key with the `read:connectors` or `read:org_audit` scope, or a Compliance Access Key with the `read:compliance_org_data` scope. That scope is accepted only while the Compliance API is enabled.

Every request must include the beta header `anthropic-beta: ce-connectors-2026-09-16`. A request without it returns `404`, exactly as if the endpoint did not exist. The Connectors API is in beta and is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

## Path parameters

- `directory_connector_id: string`

  ID of the connector's listing in the connector directory (prefixed `mcpd_`), the same ID as `directory_connector.id` on Connector Requests and Connector Request Blocks.

## Query parameters

- `"actor_ids[]": optional array of string`

  Only these members' requests (user IDs, prefixed `user_`); at most 100.

- `limit: optional number`

  Page size; default 20, max 100.

  default: 20, minimum: 1, maximum: 100

- `organization_id: optional string`

  For a `read:compliance_org_data` or `read:org_audit` key created for all of a parent organization's linked organizations: a child organization of that parent to read instead of the organization the key was created in, given as the organization's UUID or its `org_`-prefixed ID. A value that is neither returns a 400; an organization that is not a child of the key's parent, or where the Connectors API is not available, returns a 404. Any other key may pass only its own organization's ID here; another organization returns a 404. A key with no organization of its own must always pass `organization_id`.

- `page: optional string`

  Opaque cursor from a previous response's `next_page`.

- `"resolution_ids[]": optional array of string`

  Only the requests these decisions answered (`resolution_id` values, prefixed `rsln_`); at most 100.

- `"status[]": optional array of BetaConnectorRequestStatus`

  Only requests with these statuses. Omit for all.

  - `"approved"`
  - `"denied"`
  - `"pending"`

## Headers

- `"anthropic-beta": array of AnthropicBeta`

  This endpoint is in beta: requests must send `ce-connectors-2026-09-16` in this header.

  All values: [Anthropic Beta](../../../../beta.md#anthropic-beta)

## Returns

- `data: array of BetaConnectorRequestRequester`
  - `type: "connector_request_requester"`

    Object type. Always `connector_request_requester`.

    default: connector_request_requester

  - `actor: BetaConnectorUserActor or BetaConnectorAPIActor`

    The member who asked, as a `user_actor`.

    - `BetaConnectorUserActor object`

      A member of the organization, by identity only: their user ID, name and
      email address.

      - `type: "user_actor"`

        Actor type. Always `user_actor`.

        default: user_actor

      - `email_address: string or null`

        The member's email address; null if the account was deleted.

      - `name: string or null`

        The member's full name; null if not set or the account was deleted.

      - `user_id: string`

        Tagged ID of the user (`user_` prefix).

    - `BetaConnectorAPIActor object`

      The Admin API key that acted, identified by its ID.

      - `type: "api_actor"`

        Actor type. Always `api_actor`.

        default: api_actor

      - `api_key_id: string`

        Tagged ID of the API key (`apikey_` prefix).

  - `created_at: string`

    RFC 3339 datetime string: when the member asked.

    format: date-time

  - `directory_connector_id: string`

    The Connector Request this entry belongs to: the directory connector's ID (prefixed `mcpd_`).

  - `resolution_id: string or null`

    Identifies the decision that answered this request (prefixed `rsln_`), as on a Connector Request's `resolution_id`, and null in the same cases.

  - `resolved_at: string or null`

    RFC 3339 datetime string: when this request was decided; null while `pending`.

    format: date-time

  - `resolved_by: BetaConnectorRequestResolvedBy or null`

    Who decided this request, as on a Connector Request's `resolved_by`, and null in the same cases.

    - `BetaConnectorUserActor object`

      A member of the organization, by identity only: their user ID, name and
      email address.

    - `BetaConnectorAPIActor object`

      The Admin API key that acted, identified by its ID.

  - `status: BetaConnectorRequestStatus`

    `pending` until this request is decided, then `approved` or `denied`.

    - `"approved"`
    - `"denied"`
    - `"pending"`
- `next_page: string or null`

  Token to provide in as `page` in the subsequent request to retrieve the next page of data.

## Errors

Any method can also return the general [HTTP errors](../../../../errors.md).

Each code below is the value of `error.details.error_code` in the response body.

- `too_many_connector_requests` (HTTP status 400)

  There are more connector requests than this endpoint can read in one call, and retrying will not help. The message says which filter, if any, narrows the call.

## Example

```bash
curl https://api.anthropic.com/v1/organizations/connector_requests/$DIRECTORY_CONNECTOR_ID/requesters \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: ce-connectors-2026-09-16' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

### Response (200)

```json
{
  "data": [
    {
      "actor": {
        "email_address": "email_address",
        "name": "name",
        "type": "user_actor",
        "user_id": "user_id"
      },
      "created_at": "2019-12-27T18:11:19.117Z",
      "directory_connector_id": "directory_connector_id",
      "resolution_id": "resolution_id",
      "resolved_at": "2019-12-27T18:11:19.117Z",
      "resolved_by": {
        "email_address": "email_address",
        "name": "name",
        "type": "user_actor",
        "user_id": "user_id"
      },
      "status": "approved",
      "type": "connector_request_requester"
    }
  ],
  "next_page": "next_page"
}
```
