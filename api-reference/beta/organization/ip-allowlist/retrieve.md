---
title: "Get IP Allowlist (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/ip_allowlist/retrieve
description: "GET /v1/organizations/ip_allowlist"
updated: 2026-12-10
---

# Get IP Allowlist (Beta)

**GET** `/v1/organizations/ip_allowlist`

Retrieve the organization's IP allowlist and whether it is enforced.

**Accepted credentials:** in a Claude Enterprise organization, an organization-level Admin API key with the `read:ip_allowlist`, `write:ip_allowlist` or `read:org_audit` scope. In a Claude Console organization, an Admin API key, an OAuth access token with the `org:admin` scope, or a personal key or service account key that isn't scoped to a workspace and whose linked account has the admin role.

While the list is enforced and holds a range, a request from an address outside it returns `403`.

Every request must include the beta header `anthropic-beta: admin-ip-allowlist-2026-10-22`. A request without it, or from an organization not enabled for this beta, returns `404`. The IP Allowlist API is in beta and is available to Claude Enterprise and Claude Console organizations. It is not available to organizations managed through a cloud provider.

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../../versioning.md).

- `"anthropic-beta": array of AnthropicBeta`

  This endpoint is in beta: requests must send `admin-ip-allowlist-2026-10-22` in this header.

  All values: [Anthropic Beta](../../../beta.md#anthropic-beta)

## Returns

- `BetaIPAllowlist object`

  The organization's IP allowlist.

  - `type: "ip_allowlist"`

    default: ip_allowlist

  - `enforcement: BetaIPAllowlistEnforcement`

    Whether the list is enforced. Read-only: turn enforcement on or off in the organization's settings.

    - `BetaIPAllowlistEnforcementEnabled object`

      The organization's allowlist is enforced.

      - `type: "enabled"`

        default: enabled

      - `admin_access: BetaIPAllowlistAdminAccess`

        Whether people who manage the list may open its settings page from an address outside it, where that page is available. This does not exempt API keys.

        - `BetaIPAllowlistAdminAccessAnyAddress object`

          People who manage the list may open its settings page from any address.

          - `type: "any_address"`

            default: any_address

        - `BetaIPAllowlistAdminAccessListedAddressesOnly object`

          People who manage the list must open its settings page from a listed address.

          - `type: "listed_addresses_only"`

            default: listed_addresses_only

    - `BetaIPAllowlistEnforcementDisabled object`

      The organization's allowlist is not enforced.

      - `type: "disabled"`

        default: disabled

  - `ip_ranges: array of string`

    The allowed ranges in CIDR notation, sorted by their text.

  - `ip_ranges_version: string`

    An opaque version of `ip_ranges`. Send it with a replace, so that the replace cannot overwrite a change made since this read.

## Errors

Any method can also return the general [HTTP errors](../../../errors.md).

Each code below is the value of `error.details.error_code` in the response body.

- `organization_type_not_supported` (HTTP status 400)

  The endpoint does not support the organization's type. Each endpoint's description says which organization types it supports.

- `ip_not_in_allowed_range` (HTTP status 403)

  The organization's IP allowlist is enforced, and the request came from an address outside it or from an unknown address.

- `sandbox_egress_restricted` (HTTP status 403)

  The request came from a Claude sandbox with restricted network access, which is not allowed to make this request. Send it from outside the sandbox, or from a sandbox with unrestricted network access.

## Example

```bash
curl https://api.anthropic.com/v1/organizations/ip_allowlist \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: admin-ip-allowlist-2026-10-22' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

### Response (200)

```json
{
  "enforcement": {
    "admin_access": {
      "type": "any_address"
    },
    "type": "enabled"
  },
  "ip_ranges": [
    "192.0.2.0/24",
    "2001:db8::/48"
  ],
  "ip_ranges_version": "308c1d686d21b8f5ba8ad995ce27a5c68ffb2278b0979e6446406b4fdb02a5ae",
  "type": "ip_allowlist"
}
```
