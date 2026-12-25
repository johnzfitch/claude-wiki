---
title: "IP Allowlist (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/ip_allowlist
description: "Get IP Allowlist, Replace IP Allowlist"
updated: 2026-12-10
---

# IP Allowlist (Beta)

## Get IP Allowlist

**GET** `/v1/organizations/ip_allowlist`

Retrieve the organization's IP allowlist and whether it is enforced.

**Accepted credentials:** in a Claude Enterprise organization, an organization-level Admin API key with the `read:ip_allowlist`, `write:ip_allowlist` or `read:org_audit` scope. In a Claude Console organization, an Admin API key, an OAuth access token with the `org:admin` scope, or a personal key or service account key that isn't scoped to a workspace and whose linked account has the admin role.

While the list is enforced and holds a range, a request from an address outside it returns `403`.

Every request must include the beta header `anthropic-beta: admin-ip-allowlist-2026-10-22`. A request without it, or from an organization not enabled for this beta, returns `404`. The IP Allowlist API is in beta and is available to Claude Enterprise and Claude Console organizations. It is not available to organizations managed through a cloud provider.

[Parameters, response and examples](ip-allowlist/retrieve.md)

## Replace IP Allowlist

**POST** `/v1/organizations/ip_allowlist`

Replace the organization's IP allowlist with a new list, in one atomic write. Ranges the request leaves out are removed. This does not turn enforcement on or off.

Send the `ip_ranges_version` from the read the change is based on. If the list has changed since then and the request would change it, the request returns `409` with the error code `ip_allowlist_version_mismatch`: read the list again, reapply your change to it, and send the new version.

While the list is enforced, it cannot be empty and must include the address the request comes from. Only that address is checked, so a replace can shut out your other systems. A change normally applies within about 15 minutes and can take longer. Until then, a removed range can still be accepted and an added one refused, so wait before you move traffic to a new range.

A request cannot grow the list past 1,000 ranges, and a new range can be no broader than `/8` in IPv4 or `/32` in IPv6. One request can add and remove up to 450 ranges in total, so make a larger change over several requests.

An SDK can retry a request by itself, so an error can follow an attempt that applied. Wait a few seconds and read the list before you retry.

**Accepted credentials:** in a Claude Enterprise organization, an organization-level Admin API key with the `write:ip_allowlist` scope. In a Claude Console organization, an Admin API key, an OAuth access token with the `org:admin` scope, or a personal key or service account key that isn't scoped to a workspace and whose linked account has the admin role.

While the list is enforced and holds a range, a request from an address outside it returns `403`.

Every request must include the beta header `anthropic-beta: admin-ip-allowlist-2026-10-22`. A request without it, or from an organization not enabled for this beta, returns `404`. The IP Allowlist API is in beta and is available to Claude Enterprise and Claude Console organizations. It is not available to organizations managed through a cloud provider.

[Parameters, response and examples](ip-allowlist/update.md)

## Domain types

### Beta IP Allowlist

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

### Beta IP Allowlist Admin Access

- `BetaIPAllowlistAdminAccess = BetaIPAllowlistAdminAccessAnyAddress or BetaIPAllowlistAdminAccessListedAddressesOnly`
  - `BetaIPAllowlistAdminAccessAnyAddress object`

    People who manage the list may open its settings page from any address.

    - `type: "any_address"`

      default: any_address

  - `BetaIPAllowlistAdminAccessListedAddressesOnly object`

    People who manage the list must open its settings page from a listed address.

    - `type: "listed_addresses_only"`

      default: listed_addresses_only

### Beta IP Allowlist Admin Access Any Address

- `BetaIPAllowlistAdminAccessAnyAddress object`

  People who manage the list may open its settings page from any address.

  - `type: "any_address"`

    default: any_address

### Beta IP Allowlist Admin Access Listed Addresses Only

- `BetaIPAllowlistAdminAccessListedAddressesOnly object`

  People who manage the list must open its settings page from a listed address.

  - `type: "listed_addresses_only"`

    default: listed_addresses_only

### Beta IP Allowlist Busy Error Details

- `BetaIPAllowlistBusyErrorDetails object`
  - `error_code: "ip_allowlist_busy"`

### Beta IP Allowlist Cannot Remove Last Range Error Details

- `BetaIPAllowlistCannotRemoveLastRangeErrorDetails object`
  - `error_code: "ip_allowlist_cannot_remove_last_range"`

### Beta IP Allowlist Changes Disabled Error Details

- `BetaIPAllowlistChangesDisabledErrorDetails object`
  - `error_code: "ip_allowlist_changes_disabled"`

### Beta IP Allowlist Duplicate Range Error Details

- `BetaIPAllowlistDuplicateRangeErrorDetails object`
  - `error_code: "ip_allowlist_duplicate_range"`
  - `ip_range: string`

    The network, normalized.

### Beta IP Allowlist Enforcement

- `BetaIPAllowlistEnforcement = BetaIPAllowlistEnforcementEnabled or BetaIPAllowlistEnforcementDisabled`
  - `BetaIPAllowlistEnforcementEnabled object`, described above
  - `BetaIPAllowlistEnforcementDisabled object`

    The organization's allowlist is not enforced.

    - `type: "disabled"`

      default: disabled

### Beta IP Allowlist Enforcement Disabled

- `BetaIPAllowlistEnforcementDisabled object`

  The organization's allowlist is not enforced.

  - `type: "disabled"`

    default: disabled

### Beta IP Allowlist Enforcement Enabled

- `BetaIPAllowlistEnforcementEnabled object`, described above

### Beta IP Allowlist Range Too Broad Error Details

- `BetaIPAllowlistRangeTooBroadErrorDetails object`
  - `error_code: "ip_allowlist_range_too_broad"`
  - `ip_range: string`

    The range, normalized.

  - `min_prefix_length: number`

    The shortest prefix accepted for the range's IP version.

### Beta IP Allowlist Too Many Changes Error Details

- `BetaIPAllowlistTooManyChangesErrorDetails object`
  - `added: number`

    The number of ranges the request adds.

  - `error_code: "ip_allowlist_too_many_changes"`
  - `max_changes: number`

    The most changes one request can make.

  - `removed: number`

    The number of ranges the request removes.

### Beta IP Allowlist Too Many Ranges Error Details

- `BetaIPAllowlistTooManyRangesErrorDetails object`
  - `error_code: "ip_allowlist_too_many_ranges"`
  - `max_ranges: number`

    The most ranges the list can hold.

### Beta IP Allowlist Version Mismatch Error Details

- `BetaIPAllowlistVersionMismatchErrorDetails object`
  - `error_code: "ip_allowlist_version_mismatch"`

### Beta IP Allowlist Would Lock Out Error Details

- `BetaIPAllowlistWouldLockOutErrorDetails object`
  - `current_ip: string`

    The address the request came from.

  - `error_code: "ip_allowlist_would_lock_out"`

## Errors

### ip_allowlist_cannot_remove_last_range

HTTP status 400

- `error_code: "ip_allowlist_cannot_remove_last_range"`

  The list cannot be empty while it is enforced. Add a range, or turn enforcement off first.

  - `details: BetaIPAllowlistCannotRemoveLastRangeErrorDetails`
    - `error_code: "ip_allowlist_cannot_remove_last_range"`

### ip_allowlist_duplicate_range

HTTP status 400

- `error_code: "ip_allowlist_duplicate_range"`

  Two elements of `ip_ranges` are the same network.

  - `details: BetaIPAllowlistDuplicateRangeErrorDetails`
    - `error_code: "ip_allowlist_duplicate_range"`
    - `ip_range: string`

      The network, normalized.

### ip_allowlist_range_too_broad

HTTP status 400

- `error_code: "ip_allowlist_range_too_broad"`

  A range the request adds is broader than the API accepts.

  - `details: BetaIPAllowlistRangeTooBroadErrorDetails`
    - `error_code: "ip_allowlist_range_too_broad"`
    - `ip_range: string`

      The range, normalized.

    - `min_prefix_length: number`

      The shortest prefix accepted for the range's IP version.

### ip_allowlist_too_many_changes

HTTP status 400

- `error_code: "ip_allowlist_too_many_changes"`

  The request adds and removes more ranges than one request can. Make the change over several requests.

  - `details: BetaIPAllowlistTooManyChangesErrorDetails`
    - `added: number`

      The number of ranges the request adds.

    - `error_code: "ip_allowlist_too_many_changes"`
    - `max_changes: number`

      The most changes one request can make.

    - `removed: number`

      The number of ranges the request removes.

### ip_allowlist_too_many_ranges

HTTP status 400

- `error_code: "ip_allowlist_too_many_ranges"`

  The list would grow past the most ranges it can hold.

  - `details: BetaIPAllowlistTooManyRangesErrorDetails`
    - `error_code: "ip_allowlist_too_many_ranges"`
    - `max_ranges: number`

      The most ranges the list can hold.

### ip_allowlist_would_lock_out

HTTP status 400

- `error_code: "ip_allowlist_would_lock_out"`

  The list is enforced, and the new list leaves out the address the request came from.

  - `details: BetaIPAllowlistWouldLockOutErrorDetails`
    - `current_ip: string`

      The address the request came from.

    - `error_code: "ip_allowlist_would_lock_out"`

### ip_allowlist_changes_disabled

HTTP status 403

- `error_code: "ip_allowlist_changes_disabled"`

  Anthropic sets this organization's IP allowlist, so only Anthropic support can change it.

  - `details: BetaIPAllowlistChangesDisabledErrorDetails`
    - `error_code: "ip_allowlist_changes_disabled"`

### ip_allowlist_busy

HTTP status 409

- `error_code: "ip_allowlist_busy"`

  Other changes to the organization were in progress, so nothing was saved. Repeat the request.

  - `details: BetaIPAllowlistBusyErrorDetails`
    - `error_code: "ip_allowlist_busy"`

### ip_allowlist_version_mismatch

HTTP status 409

- `error_code: "ip_allowlist_version_mismatch"`

  The list has changed since `ip_ranges_version` was read, so nothing was saved. Read the list again.

  - `details: BetaIPAllowlistVersionMismatchErrorDetails`
    - `error_code: "ip_allowlist_version_mismatch"`
