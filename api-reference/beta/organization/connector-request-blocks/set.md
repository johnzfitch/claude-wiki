---
title: "Set Connector Request Block (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/connector_request_blocks/set
description: "POST /v1/organizations/connector_request_blocks/{directory_connector_id}"
updated: 2026-12-09
---

# Set Connector Request Block (Beta)

**POST** `/v1/organizations/connector_request_blocks/{directory_connector_id}`

Block one directory connector for the organization, whether or not any member asked
for it.

Members can no longer ask for the connector, and every member waiting on it is denied,
as the Deny Connector Request endpoint does. The block is set whatever the Connector
Request's `status`. A block that is already present is left as it is and returned. Only
a connector that the connector directory lists and shows to the organization can be
blocked with this endpoint, and any other returns `404`. To block one that it no longer
shows, deny its Connector Request with `block`. A block on a connector that the
organization has enabled takes effect once the connector is removed.

Setting a block is done in steps that each take effect on their own. A `503` means the
call may have stopped part of the way: members it denied stay denied, no block was
recorded, and repeating the call finishes it. A `503` with error code
`block_not_recorded` means that every waiting member was denied but the block was not
recorded. Repeat the call to finish. If the directory has stopped showing the
connector meanwhile, the repeat returns `404`, and denying its Connector Request with
`block` sets the block instead.

**Accepted credentials:** an Admin API key with the `write:connector_requests` scope.

Every request must include the beta header `anthropic-beta: ce-connectors-2026-09-16`. A request without it returns `404`, exactly as if the endpoint did not exist. The Connectors API is in beta and is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

## Path parameters

- `directory_connector_id: string`

  ID of the connector's listing in the connector directory (prefixed `mcpd_`), the same ID as `directory_connector.id` on Connector Requests and Connector Request Blocks.

## Headers

- `"anthropic-beta": array of AnthropicBeta`

  This endpoint is in beta: requests must send `ce-connectors-2026-09-16` in this header.

  All values: [Anthropic Beta](../../../beta.md#anthropic-beta)

## Returns

- `BetaConnectorRequestBlock object`

  Stops the organization's members from asking for one directory connector. It has
  no ID of its own and is addressed by `directory_connector.id`.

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

## Errors

Any method can also return the general [HTTP errors](../../../errors.md).

Each code below is the value of `error.details.error_code` in the response body.

- `sandbox_egress_restricted` (HTTP status 403)

  The request came from a Claude sandbox with restricted network access, which is not allowed to make this request. Send it from outside the sandbox, or from a sandbox with unrestricted network access.

- `block_not_recorded` (HTTP status 503)

  The members waiting on the connector were denied, but the Connector Request Block could not be recorded. Repeat the request to finish.

## Example

```bash
curl https://api.anthropic.com/v1/organizations/connector_request_blocks/$DIRECTORY_CONNECTOR_ID \
    -X POST \
    -H 'Content-Length: 0' \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: ce-connectors-2026-09-16' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

### Response (200)

```json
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
```
