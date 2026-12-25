---
title: "List Connectors (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/connectors/list
description: "GET /v1/organizations/connectors"
updated: 2026-12-09
---

# List Connectors (Beta)

**GET** `/v1/organizations/connectors`

List the organization's Connectors, the most recently added first.

A Connector is a remote MCP server the organization has added for its members: from
the connector directory in claude.ai, as a custom connector by URL, by approving a
Connector Request, or added by Anthropic (see `created_by`). A removed connector is not
listed. `enabled` is the owner's on/off switch, and `tool_policies` are the most the
owner lets members allow for each tool, with `*` as the connector-wide default. What
each RBAC Role grants for a connector is on the List Connector RBAC Roles endpoint.

**Accepted credentials:** an Admin API key with the `read:connectors` or `read:org_audit` scope, or a Compliance Access Key with the `read:compliance_org_data` scope. That scope is accepted only while the Compliance API is enabled.

Every request must include the beta header `anthropic-beta: ce-connectors-2026-09-16`. A request without it returns `404`, exactly as if the endpoint did not exist. The Connectors API is in beta and is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

## Query parameters

- `"created_at[gt]": optional string`

  RFC 3339 timestamp bound; combine [gte], [gt], [lte], [lt].

  format: date-time

- `"created_at[gte]": optional string`

  RFC 3339 timestamp bound; combine [gte], [gt], [lte], [lt].

  format: date-time

- `"created_at[lt]": optional string`

  RFC 3339 timestamp bound; combine [gte], [gt], [lte], [lt].

  format: date-time

- `"created_at[lte]": optional string`

  RFC 3339 timestamp bound; combine [gte], [gt], [lte], [lt].

  format: date-time

- `"directory_connector_ids[]": optional array of string`

  Only connectors added from these directory listings (prefixed `mcpd_`); at most 100.

- `enabled: optional boolean`

  Only connectors whose `enabled` switch has this value.

- `installation_source: optional "custom" or "directory"`

  Only connectors added this way: `directory` or `custom`.

  - `"custom"`
  - `"directory"`
- `limit: optional number`

  Page size; default 20, max 100.

  default: 20, minimum: 1, maximum: 100

- `organization_id: optional string`

  For a `read:compliance_org_data` or `read:org_audit` key created for all of a parent organization's linked organizations: a child organization of that parent to read instead of the organization the key was created in, given as the organization's UUID or its `org_`-prefixed ID. A value that is neither returns a 400; an organization that is not a child of the key's parent, or where the Connectors API is not available, returns a 404. Any other key may pass only its own organization's ID here; another organization returns a 404. A key with no organization of its own must always pass `organization_id`.

- `page: optional string`

  Opaque cursor from a previous response's `next_page`.

## Headers

- `"anthropic-beta": array of AnthropicBeta`

  This endpoint is in beta: requests must send `ce-connectors-2026-09-16` in this header.

  All values: [Anthropic Beta](../../../beta.md#anthropic-beta)

## Returns

- `data: array of BetaConnector`
  - `type: "connector"`

    Object type. Always `connector`.

    default: connector

  - `id: string`

    Tagged ID of the connector (`mcpsrv_` prefix).

  - `created_at: string`

    RFC 3339 datetime string: when the organization added the connector.

    format: date-time

  - `created_by: BetaConnectorUserActor or BetaConnectorAPIActor or BetaConnectorSystemActor or null`

    Who added the connector: a `user_actor` for a member, an `api_actor` for an Admin API key, or a `system_actor` for an automated Anthropic process (see its `service`). null when this is not known: a connector at the URL of one of the default connectors Anthropic adds to organizations, added before 2026-07-01 UTC, when either Anthropic or a member may have added it; or, rarely, one added by an account that no longer exists. A `user_actor`'s `name` and `email_address` are null once the person has left the organization or deleted their account.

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

    - `BetaConnectorSystemActor object`

      An automated Anthropic process, acting without a member or an API key.

      - `type: "system_actor"`

        Actor type. Always `system_actor`.

        default: system_actor

      - `service: string or null`

        Which Anthropic process acted: `default-connectors`, which adds an organization's default connectors, or `connector-migration`, which turned the organization's earlier Google integrations (Gmail, Google Calendar, Google Drive) into connectors. Always set on a Connector.

  - `directory_connector: BetaDirectoryConnector or null`

    The directory listing the connector was added from; null for a custom connector.

    - `type: "directory_connector"`

      Object type. Always `directory_connector`.

      default: directory_connector

    - `id: string`

      Tagged ID of the directory listing (`mcpd_` prefix). The same for every organization; distinct from the `mcpsrv_` ID an organization's enabled connector has.

    - `description: string or null`

      The listing's one-line description; null when the listing gives none, or once delisted.

    - `directory_url: string or null`

      The listing's page in the connector directory on claude.ai; null when the listing has no page yet, or once delisted.

    - `name: string or null`

      The listing's display name as members see it; when the directory no longer lists the connector, the name it last gave it, or null.

    - `url: string or null`

      The origin (scheme://host[:port]) of the server's URL, never its path or query; null when the listing has no fixed URL (none, or one chosen at enable time), or once delisted.

  - `enabled: boolean`

    The owner's on/off switch: false exactly when `tool_policies` has a `*` entry of `blocked`.

  - `installation_source: "custom" or "directory"`

    `directory` when added from a directory listing, otherwise `custom`.

    - `"custom"`
    - `"directory"`
  - `managed_auth: boolean`

    Whether managed sign-in through the organization's identity provider is on.

  - `name: string or null`

    Display name; null when it cannot currently be read.

  - `tool_policies: array of BetaConnectorToolPolicy`

    The most the owner lets members allow for each tool. A tool without an entry is unrestricted; `*` comes first, then entries by `tool_name`, each name once.

    - `max_permission: "allow" or "ask" or "blocked"`

      The most a member may choose for the tool: `allow` (Claude calls it without asking), `ask` (the member approves each call) or `blocked` (the tool cannot be used).

      - `"allow"`
      - `"ask"`
      - `"blocked"`
    - `tool_name: string`

      The tool's name, or `*` for the connector-wide default.

  - `updated_at: string`

    RFC 3339 datetime string: when the connector's name, URL or other settings last changed. Setting a tool restriction alone does not change it.

    format: date-time

  - `updated_by: BetaConnectorUserActor or BetaConnectorAPIActor or null`

    Who last changed the connector's own settings; null until someone has, or when the last change was Anthropic's. A `user_actor`'s `name` and `email_address` follow the same rule as on `created_by`.

    - `BetaConnectorUserActor object`

      A member of the organization, by identity only: their user ID, name and
      email address.

    - `BetaConnectorAPIActor object`

      The Admin API key that acted, identified by its ID.

  - `url: string or null`

    The origin (scheme://host[:port]) of the connector's URL, never its path or query; null when the stored URL has no publishable origin.

- `next_page: string or null`

  Token to provide in as `page` in the subsequent request to retrieve the next page of data.

## Errors

Any method can also return the general [HTTP errors](../../../errors.md).

Each code below is the value of `error.details.error_code` in the response body.

- `too_many_connectors` (HTTP status 400)

  The organization has more connectors than this endpoint can list or, with the `enabled` filter, more connector tool restrictions than it can filter by, and retrying will not help. The message says whether listing without `enabled` will.

## Example

```bash
curl https://api.anthropic.com/v1/organizations/connectors \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: ce-connectors-2026-09-16' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

### Response (200)

```json
{
  "data": [
    {
      "id": "id",
      "created_at": "2019-12-27T18:11:19.117Z",
      "created_by": {
        "email_address": "email_address",
        "name": "name",
        "type": "user_actor",
        "user_id": "user_id"
      },
      "directory_connector": {
        "id": "id",
        "description": "description",
        "directory_url": "directory_url",
        "name": "name",
        "type": "directory_connector",
        "url": "url"
      },
      "enabled": true,
      "installation_source": "custom",
      "managed_auth": true,
      "name": "name",
      "tool_policies": [
        {
          "max_permission": "allow",
          "tool_name": "tool_name"
        }
      ],
      "type": "connector",
      "updated_at": "2019-12-27T18:11:19.117Z",
      "updated_by": {
        "email_address": "email_address",
        "name": "name",
        "type": "user_actor",
        "user_id": "user_id"
      },
      "url": "url"
    }
  ],
  "next_page": "next_page"
}
```
