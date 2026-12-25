---
title: "List Connector Request Blocks (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/connector_request_blocks/list
description: "GET /v1/organizations/connector_request_blocks"
updated: 2026-12-09
---

# List Connector Request Blocks (Beta)

**GET** `/v1/organizations/connector_request_blocks`

List the organization's Connector Request Blocks, the most recently set first.

A Connector Request Block stops the organization's members from asking for one directory
connector in claude.ai. It is identified by `directory_connector.id` and has no ID of
its own. A block is set with the Set Connector Request Block endpoint, by denying a
Connector Request with `block`, or by an owner who declines the connector with a block
in claude.ai, and it does not expire. It is removed with the Delete Connector Request
Block endpoint, by approving the connector's Connector Request, or when an owner enables
the connector in claude.ai. A block can exist for a connector that nobody asked for,
and is independent of a Connector Request's `status`.

**Accepted credentials:** an Admin API key with the `read:connectors` or `read:org_audit` scope, or a Compliance Access Key with the `read:compliance_org_data` scope. That scope is accepted only while the Compliance API is enabled.

Every request must include the beta header `anthropic-beta: ce-connectors-2026-09-16`. A request without it returns `404`, exactly as if the endpoint did not exist. The Connectors API is in beta and is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

## Query parameters

- `limit: optional number`

  Page size; default 20, max 1000.

  default: 20, minimum: 1, maximum: 1000

- `organization_id: optional string`

  For a `read:compliance_org_data` or `read:org_audit` key created for all of a parent organization's linked organizations: a child organization of that parent to read instead of the organization the key was created in, given as the organization's UUID or its `org_`-prefixed ID. A value that is neither returns a 400; an organization that is not a child of the key's parent, or where the Connectors API is not available, returns a 404. Any other key may pass only its own organization's ID here; another organization returns a 404. A key with no organization of its own must always pass `organization_id`.

- `page: optional string`

  Opaque cursor from a previous response's `next_page`.

## Headers

- `"anthropic-beta": array of AnthropicBeta`

  This endpoint is in beta: requests must send `ce-connectors-2026-09-16` in this header.

  All values: [Anthropic Beta](../../../beta.md#anthropic-beta)

## Returns

- `data: array of BetaConnectorRequestBlock`
  - `type: "connector_request_block"`

    Object type. Always `connector_request_block`.

    default: connector_request_block

  - `created_at: string`

    RFC 3339 datetime string: when the block was last set. Setting a block through this API when one is already present does not change it, and an owner who declines the connector with a block again in claude.ai moves it.

    format: date-time

  - `directory_connector: BetaDirectoryConnector`

    The blocked directory connector. When the connector directory does not show the listing to the organization, only `id` is set.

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

- `next_page: string or null`

  Token to provide in as `page` in the subsequent request to retrieve the next page of data.

## Example

```bash
curl https://api.anthropic.com/v1/organizations/connector_request_blocks \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: ce-connectors-2026-09-16' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

### Response (200)

```json
{
  "data": [
    {
      "created_at": "2019-12-27T18:11:19.117Z",
      "directory_connector": {
        "id": "id",
        "description": "description",
        "directory_url": "directory_url",
        "name": "name",
        "type": "directory_connector",
        "url": "url"
      },
      "type": "connector_request_block"
    }
  ],
  "next_page": "next_page"
}
```
