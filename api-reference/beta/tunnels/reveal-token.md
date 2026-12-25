---
title: "Reveal Tunnel Token (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/tunnels/reveal_token
description: "POST /v1/tunnels/{tunnel_id}/reveal_token"
---

# Reveal Tunnel Token (Beta)

**POST** `/v1/tunnels/{tunnel_id}/reveal_token`

The Tunnels API is in research preview. It requires the `anthropic-beta: mcp-tunnels-2026-06-22` header and may change without a deprecation period. It supersedes the Admin API endpoints at `/v1/organizations/tunnels`, which remain available during a migration window.

Reveals a tunnel's connector token. The value is fetched live on each call; Anthropic does not store it. Repeated calls return the same value until the token is rotated. Exposed as POST so the token does not appear in intermediary access logs.

## Path parameters

- `tunnel_id: string`

  ID of the tunnel (`tnl_...`).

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

- `BetaTunnelToken object`

  A tunnel's connector token.

  - `type: "tunnel_token"`
  - `id: string`

    Stable identifier for the current token value. Changes when the token is rotated.

  - `tunnel_token: string`

    The connector token used to run the tunnel. Treat as a credential.

## Example

```bash
curl https://api.anthropic.com/v1/tunnels/$TUNNEL_ID/reveal_token \
    -X POST \
    -H 'Content-Length: 0' \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: mcp-tunnels-2026-06-22' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

### Response (200)

```json
{
  "id": "id",
  "tunnel_token": "tunnel_token",
  "type": "tunnel_token"
}
```
