---
title: "List Tunnels (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/tunnels/list
description: "GET /v1/tunnels"
---

# List Tunnels (Beta)

**GET** `/v1/tunnels`

The Tunnels API is in research preview. It requires the `anthropic-beta: mcp-tunnels-2026-06-22` header and may change without a deprecation period. It supersedes the Admin API endpoints at `/v1/organizations/tunnels`, which remain available during a migration window.

Lists tunnels. Results are ordered by creation time, newest first; archived tunnels are excluded unless include_archived is set.

## Query parameters

- `include_archived: optional boolean`

  Whether to include archived tunnels in the results. Defaults to false.

- `limit: optional number`

  Maximum number of tunnels to return per page. Defaults to 20, maximum 1000.

  format: int32

- `page: optional string`

  Opaque pagination cursor from a previous `list_tunnels` response.

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../versioning.md).

- `"anthropic-beta": optional array of AnthropicBeta`

  This endpoint is in beta: requests must send `mcp-tunnels-2026-06-22` in this header.

  All values: [Anthropic Beta](../../beta.md#anthropic-beta)

- `"anthropic-workspace-id": optional string`

  Optional header to select the Workspace for this request. The value is a Workspace ID (for example, `wrkspc_011CZkZaBF1tNoB5wlCeusgy`).

  Only needed for credentials that can act on more than one Workspace. A credential that belongs to a specific Workspace may omit it; if sent, it must match that Workspace.

## Returns

- `data: array of BetaTunnel`

  List of tunnels, ordered by created_at descending.

  - `type: "tunnel"`
  - `id: string`

    Unique identifier for the tunnel, prefixed with `tnl_`.

  - `archived_at: string or null`

    RFC 3339 datetime string indicating when the tunnel was archived. Null if it is not archived.

    format: date-time

  - `created_at: string`

    RFC 3339 datetime string indicating when the tunnel was created.

    format: date-time

  - `display_name: string or null`

    Human-readable name for the tunnel (1-255 characters). Null if unset or withheld.

  - `domain: string`

    Anthropic-assigned hostname for the tunnel. MCP server URLs whose host is a subdomain of this value are routed through the tunnel. Globally unique and never reused, even after the tunnel is archived.

- `next_page: string or null`

  Pagination cursor for the next page, or null if no more results.

## Example

```bash
curl https://api.anthropic.com/v1/tunnels \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: mcp-tunnels-2026-06-22' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

### Response (200)

```json
{
  "data": [
    {
      "id": "id",
      "archived_at": "2019-12-27T18:11:19.117Z",
      "created_at": "2019-12-27T18:11:19.117Z",
      "display_name": "display_name",
      "domain": "domain",
      "type": "tunnel"
    }
  ],
  "next_page": "next_page"
}
```
