---
title: "Connector Request Blocks (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/connector_request_blocks
description: "Delete Connector Request Block, List Connector Request Blocks, Get Connector Request Block, Set Connector Request Block"
updated: 2026-12-09
---

# Connector Request Blocks (Beta)

## List Connector Request Blocks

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

[Parameters, response and examples](connector-request-blocks/list.md)

## Get Connector Request Block

**GET** `/v1/organizations/connector_request_blocks/{directory_connector_id}`

Retrieve the organization's Connector Request Block for one directory connector.

Returns `404` when the connector is not blocked.

**Accepted credentials:** an Admin API key with the `read:connectors` or `read:org_audit` scope, or a Compliance Access Key with the `read:compliance_org_data` scope. That scope is accepted only while the Compliance API is enabled.

Every request must include the beta header `anthropic-beta: ce-connectors-2026-09-16`. A request without it returns `404`, exactly as if the endpoint did not exist. The Connectors API is in beta and is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](connector-request-blocks/retrieve.md)

## Set Connector Request Block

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

[Parameters, response and examples](connector-request-blocks/set.md)

## Delete Connector Request Block

**DELETE** `/v1/organizations/connector_request_blocks/{directory_connector_id}`

Remove the organization's Connector Request Block for one directory connector, so that
members can ask for the connector again.

Nothing else changes: members waiting on the connector keep waiting, and the connector
is not enabled. Returns `404` when the connector is not blocked, including when its
block was already removed.

**Accepted credentials:** an Admin API key with the `write:connector_requests` scope.

Every request must include the beta header `anthropic-beta: ce-connectors-2026-09-16`. A request without it returns `404`, exactly as if the endpoint did not exist. The Connectors API is in beta and is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](connector-request-blocks/delete.md)

## Domain types

### Beta Block Not Recorded Error Details

- `BetaBlockNotRecordedErrorDetails object`
  - `error_code: "block_not_recorded"`

### Beta Block Not Removed Error Details

- `BetaBlockNotRemovedErrorDetails object`
  - `error_code: "block_not_removed"`

### Beta Connector Request Block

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

### Beta Deleted Connector Request Block

- `BetaDeletedConnectorRequestBlock object`
  - `type: "connector_request_block_deleted"`

    Object type. Always `connector_request_block_deleted`.

    default: connector_request_block_deleted

  - `directory_connector_id: string`

    The directory connector whose block was removed (prefixed `mcpd_`).

## Errors

### block_not_recorded

HTTP status 503

- `error_code: "block_not_recorded"`

  The members waiting on the connector were denied, but the Connector Request Block could not be recorded. Repeat the request to finish.

  - `details: BetaBlockNotRecordedErrorDetails`
    - `error_code: "block_not_recorded"`

### block_not_removed

HTTP status 503

- `error_code: "block_not_removed"`

  The connector was enabled and the Connector Request approved, but its Connector Request Block could not be removed. Repeat the request, or delete the block, to finish.

  - `details: BetaBlockNotRemovedErrorDetails`
    - `error_code: "block_not_removed"`
