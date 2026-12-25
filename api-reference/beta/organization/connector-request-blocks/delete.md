---
title: "Delete Connector Request Block (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/connector_request_blocks/delete
description: "DELETE /v1/organizations/connector_request_blocks/{directory_connector_id}"
updated: 2026-12-09
---

# Delete Connector Request Block (Beta)

**DELETE** `/v1/organizations/connector_request_blocks/{directory_connector_id}`

Remove the organization's Connector Request Block for one directory connector, so that
members can ask for the connector again.

Nothing else changes: members waiting on the connector keep waiting, and the connector
is not enabled. Returns `404` when the connector is not blocked, including when its
block was already removed.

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

- `BetaDeletedConnectorRequestBlock object`
  - `type: "connector_request_block_deleted"`

    Object type. Always `connector_request_block_deleted`.

    default: connector_request_block_deleted

  - `directory_connector_id: string`

    The directory connector whose block was removed (prefixed `mcpd_`).

## Errors

Any method can also return the general [HTTP errors](../../../errors.md).

Each code below is the value of `error.details.error_code` in the response body.

- `sandbox_egress_restricted` (HTTP status 403)

  The request came from a Claude sandbox with restricted network access, which is not allowed to make this request. Send it from outside the sandbox, or from a sandbox with unrestricted network access.

## Example

```bash
curl https://api.anthropic.com/v1/organizations/connector_request_blocks/$DIRECTORY_CONNECTOR_ID \
    -X DELETE \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: ce-connectors-2026-09-16' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

### Response (200)

```json
{
  "directory_connector_id": "directory_connector_id",
  "type": "connector_request_block_deleted"
}
```
