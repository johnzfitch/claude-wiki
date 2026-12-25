---
title: "Spend Limits (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/spend_limits
description: "Delete Spend Limit, Effective, Increase Requests, List Spend Limits, Get Spend Limit, Set Spend Limit"
updated: 2026-12-06
---

# Spend Limits (Beta)

## Set Spend Limit

**POST** `/v1/organizations/spend_limits`

Set a spend limit.

Upsert keyed on (scope, period): setting a limit that already exists
overwrites it in place. A Claude Enterprise organization sets `user`
limits. Its seat-tier, group, and organization-level defaults are configured
in claude.ai. A Claude Console organization sets `organization` and
`workspace` limits, which are monthly and always carry an amount. Setting those
limits is in an early access preview. To request access, contact your
Anthropic account team.

[Parameters, response and examples](spend-limits/set.md)

## Get Spend Limit

**GET** `/v1/organizations/spend_limits/{spend_limit_id}`

Retrieve a spend limit by ID.

[Parameters, response and examples](spend-limits/retrieve.md)

## Delete Spend Limit

**DELETE** `/v1/organizations/spend_limits/{spend_limit_id}`

Delete a spend limit.

For a Claude Enterprise organization, this deletes a per-user override, and
the member falls back to any inherited spend limit at that period. Its
seat-tier, group, and organization-level rows cannot be deleted via this
endpoint. A Claude Console organization deletes its organization and
workspace limits, but not its `usage_tier` limit. Deleting organization and
workspace limits through the API is in an early access preview.

[Parameters, response and examples](spend-limits/delete.md)

## List Spend Limits

**GET** `/v1/organizations/spend_limits`

List the organization's spend limits.

A Claude Console organization's limits, including any read-only `usage_tier`
limit, come newest first. Listing them is in an early access preview. To
request access, contact your Anthropic account team. A Claude Enterprise
organization's limits are grouped by scope type, in the order `organization`,
`seat_tier`, `rbac_group`, `organization_service`, `user`; within a type they
come in a fixed order that is not creation order.

[Parameters, response and examples](spend-limits/list.md)

## Domain types

### Beta Spend Limit

- `BetaSpendLimit object`

  A configured spend limit: a cap on metered spend for one scope and period.

  - `type: "spend_limit"`

    Object type. Always `spend_limit`.

    default: spend_limit

  - `id: string`

    Unique tagged ID of the spend limit (`spl_...`).

  - `amount: string or null`

    Limit amount as a non-negative integer decimal string in the minor unit of `currency` (cents for USD): "50000" is $500.00. `null` means no numeric cap is configured at this scope — see the effective report for whether a limit applies.

  - `auto_raise: BetaSpendLimitAutoRaise or null`

    Read-only. The automatic raise on this limit, or `null` if it has none. Only a Claude Enterprise member's per-user limit can have one. The raise is set when the member's spend-limit increase request is approved automatically, and Anthropic reverts the limit some time after the raise's `expires_at`. Setting the limit to a different amount before the revert, through this API or in claude.ai, ends the raise for good: this field becomes `null` and the limit is not reverted, even if a later write sets the raised amount again. Setting the same amount leaves the raise in place, and the limit still reverts. A later period's automatic approval can start a new raise on the same limit.

    - `expires_at: string`

      RFC 3339 datetime at which the raise expires: the start of the limit's next period. The limit keeps the raised amount until Anthropic reverts it some time later, so this can be in the past.

      format: date-time

    - `reverts_to: BetaSpendLimitAutoRaiseRevertsTo`

      What the revert does: restore the member's earlier per-user amount, or remove this limit so an inherited one applies again.

      - `BetaSpendLimitAutoRaiseRevertsToAmount object`

        The member had a per-user limit before the raise. The revert restores
        this amount.

        - `type: "amount"`

          Always `amount` for this variant.

          default: amount

        - `amount: string`

          The per-user limit the member had before the raise, as a non-negative integer decimal string in the minor unit of the limit's `currency`.

      - `BetaSpendLimitAutoRaiseRevertsToInherited object`

        The member had no per-user limit for this period before the raise. The
        revert removes this limit, and any inherited limit applies again.

        - `type: "inherited"`

          Always `inherited` for this variant.

          default: inherited

    - `spend_limit_increase_request_id: string`

      Tagged ID (`slir_...`) of the spend-limit increase request whose automatic approval set this limit.

  - `created_at: string`

    RFC 3339 datetime at which the spend limit was created.

    format: date-time

  - `currency: string`

    ISO 4217 code of the organization's billing currency; the unit for `amount`.

  - `is_enabled: boolean`

    Read-only. `false` when extra usage is switched off for this organization (`organization` limit); `amount` is kept and applies again when it's switched back on. Always `true` for other limits.

  - `period: BetaSpendLimitPeriod`

    Length of the window the limit resets over. `amount` caps spend within each period.

    - `"daily"`
    - `"monthly"`
    - `"weekly"`
  - `scope: BetaSpendLimitUserScope or BetaSpendLimitSeatTierScope or BetaSpendLimitRBACGroupScope or 4 more`

    What the limit applies to. A tagged union on `type`; each variant carries the identifier for its scope.

    - `BetaSpendLimitUserScope object`

      Scope selecting a single member of the organization.

      - `type: "user"`

        Scope type. Always `user` for this scope.

        default: user

      - `user_id: string`

        Tagged ID of the member the spend limit applies to.

    - `BetaSpendLimitSeatTierScope object`
      - `type: "seat_tier"`

        default: seat_tier

      - `seat_tier: string`
    - `BetaSpendLimitRBACGroupScope object`
      - `type: "rbac_group"`

        default: rbac_group

      - `rbac_group_id: string`
    - `BetaSpendLimitOrganizationServiceScope object`
      - `type: "organization_service"`

        default: organization_service

      - `service: string`
    - `BetaSpendLimitOrganizationScope object`
      - `type: "organization"`

        default: organization

    - `BetaSpendLimitWorkspaceScope object`

      Scope selecting one workspace of a Claude Console organization.

      - `type: "workspace"`

        Scope type. Always `workspace` for this scope.

        default: workspace

      - `workspace_id: string`

        Tagged ID of the workspace the spend limit applies to.

    - `BetaSpendLimitUsageTierScope object`

      Scope of the monthly spend cap Anthropic sets for a Claude Console
      organization from its usage tier, or a higher cap Anthropic granted the
      organization. Read-only; its `created_at` and `updated_at` are the
      organization's creation time, so `amount` can change while `updated_at` stays
      the same.

      - `type: "usage_tier"`

        Scope type. Always `usage_tier` for this scope.

        default: usage_tier

  - `updated_at: string`

    RFC 3339 datetime at which the spend limit was last modified.

    format: date-time

### Beta Spend Limit Auto Raise

- `BetaSpendLimitAutoRaise object`

  An automatic raise on a per-user limit, set when a member's spend-limit
  increase request was approved automatically. Anthropic reverts the limit
  some time after `expires_at`, unless it is set to a different amount
  first.

  - `expires_at: string`

    RFC 3339 datetime at which the raise expires: the start of the limit's next period. The limit keeps the raised amount until Anthropic reverts it some time later, so this can be in the past.

    format: date-time

  - `reverts_to: BetaSpendLimitAutoRaiseRevertsTo`

    What the revert does: restore the member's earlier per-user amount, or remove this limit so an inherited one applies again.

    - `BetaSpendLimitAutoRaiseRevertsToAmount object`, described above
    - `BetaSpendLimitAutoRaiseRevertsToInherited object`, described above
  - `spend_limit_increase_request_id: string`

    Tagged ID (`slir_...`) of the spend-limit increase request whose automatic approval set this limit.

### Beta Spend Limit Auto Raise Reverts To

- `BetaSpendLimitAutoRaiseRevertsTo = BetaSpendLimitAutoRaiseRevertsToAmount or BetaSpendLimitAutoRaiseRevertsToInherited`

  What the revert does: restore the member's earlier per-user amount, or remove this limit so an inherited one applies again.

  - `BetaSpendLimitAutoRaiseRevertsToAmount object`, described above
  - `BetaSpendLimitAutoRaiseRevertsToInherited object`, described above

### Beta Spend Limit Auto Raise Reverts To Amount

- `BetaSpendLimitAutoRaiseRevertsToAmount object`, described above

### Beta Spend Limit Auto Raise Reverts To Inherited

- `BetaSpendLimitAutoRaiseRevertsToInherited object`, described above

### Beta Spend Limit Organization Scope

- `BetaSpendLimitOrganizationScope object`
  - `type: "organization"`

    default: organization

### Beta Spend Limit Organization Service Scope

- `BetaSpendLimitOrganizationServiceScope object`
  - `type: "organization_service"`

    default: organization_service

  - `service: string`

### Beta Spend Limit Period

- `BetaSpendLimitPeriod = "daily" or "monthly" or "weekly"`
  - `"daily"`
  - `"monthly"`
  - `"weekly"`

### Beta Spend Limit RBAC Group Scope

- `BetaSpendLimitRBACGroupScope object`
  - `type: "rbac_group"`

    default: rbac_group

  - `rbac_group_id: string`

### Beta Spend Limit Scoped API Key Actor

- `BetaSpendLimitScopedAPIKeyActor object`

  A scoped Admin API key acting on behalf of the organization.

  - `type: "scoped_api_key_actor"`

    default: scoped_api_key_actor

  - `scoped_api_key_id: string`

### Beta Spend Limit Seat Tier Scope

- `BetaSpendLimitSeatTierScope object`
  - `type: "seat_tier"`

    default: seat_tier

  - `seat_tier: string`

### Beta Spend Limit Usage Tier Scope

- `BetaSpendLimitUsageTierScope object`, described above

### Beta Spend Limit User Actor

- `BetaSpendLimitUserActor object`

  A user within the organization. `name` and `email_address` are
  null when the underlying account is unavailable or has been deleted;
  `deleted` is true only for deleted accounts.

  - `type: "user_actor"`

    Actor type. Always `user_actor`.

    default: user_actor

  - `deleted: boolean`

    True only when the underlying account has been deleted.

    default: false

  - `email_address: string or null`

    The user's email address. Null when the account is unavailable or has been deleted.

  - `name: string or null`

    The user's current display name. Null when the account is unavailable, has been deleted, or has no name set.

  - `user_id: string`

    Tagged ID of the user.

### Beta Spend Limit User Scope

- `BetaSpendLimitUserScope object`, described above

### Beta Spend Limit Workspace Scope

- `BetaSpendLimitWorkspaceScope object`, described above

### Beta Spend Limits Admin API Writes Not Enabled Error Details

- `BetaSpendLimitsAdminAPIWritesNotEnabledErrorDetails object`
  - `error_code: "spend_limits_admin_api_writes_not_enabled"`

### Beta Spend Summary

- `BetaSpendSummary object`

  Per-member effective-limit report row (`GET /spend_limits/effective`).

  - `actor: BetaSpendLimitUserActor or BetaSpendLimitScopedAPIKeyActor`
    - `BetaSpendLimitUserActor object`, described above
    - `BetaSpendLimitScopedAPIKeyActor object`

      A scoped Admin API key acting on behalf of the organization.

      - `type: "scoped_api_key_actor"`

        default: scoped_api_key_actor

      - `scoped_api_key_id: string`
  - `amount: string or null`

    Effective limit amount as a non-negative integer decimal string in the minor unit of `currency` (cents for USD). `null` means no limit applies for this row's `period` — each period resolves independently, so another period may still cap this member.

  - `auto_raise: BetaSpendLimitAutoRaise or null`

    The `auto_raise` of the limit that `spend_limit_id` identifies: `null` unless `source` is the member's own per-user limit (type `user`) and that limit has an automatic raise.

    - `expires_at: string`

      RFC 3339 datetime at which the raise expires: the start of the limit's next period. The limit keeps the raised amount until Anthropic reverts it some time later, so this can be in the past.

      format: date-time

    - `reverts_to: BetaSpendLimitAutoRaiseRevertsTo`

      What the revert does: restore the member's earlier per-user amount, or remove this limit so an inherited one applies again.

      - `BetaSpendLimitAutoRaiseRevertsToAmount object`, described above
      - `BetaSpendLimitAutoRaiseRevertsToInherited object`, described above
    - `spend_limit_increase_request_id: string`

      Tagged ID (`slir_...`) of the spend-limit increase request whose automatic approval set this limit.

  - `currency: string`

    ISO 4217 code of the organization's billing currency; the unit for `amount` and `period_to_date_spend`.

  - `period: BetaSpendLimitPeriod`

    Period this row's effective limit and spend are reported for.

    - `"daily"`
    - `"monthly"`
    - `"weekly"`
  - `period_to_date_spend: string`

    The member's spend so far in the current period, as a non-negative decimal string in the minor unit of `currency` (cents for USD). May carry fractional minor units up to three decimal places (e.g. `"12050.5"`) — metered usage is not rounded to whole cents. Reads as `"0"` when the spend reading is temporarily unavailable.

  - `scope: BetaSpendLimitUserScope or BetaSpendLimitSeatTierScope or BetaSpendLimitRBACGroupScope or 4 more`
    - `BetaSpendLimitUserScope object`, described above
    - `BetaSpendLimitSeatTierScope object`
      - `type: "seat_tier"`

        default: seat_tier

      - `seat_tier: string`
    - `BetaSpendLimitRBACGroupScope object`
      - `type: "rbac_group"`

        default: rbac_group

      - `rbac_group_id: string`
    - `BetaSpendLimitOrganizationServiceScope object`
      - `type: "organization_service"`

        default: organization_service

      - `service: string`
    - `BetaSpendLimitOrganizationScope object`
      - `type: "organization"`

        default: organization

    - `BetaSpendLimitWorkspaceScope object`, described above
    - `BetaSpendLimitUsageTierScope object`, described above
  - `source: BetaSpendLimitUserScope or BetaSpendLimitSeatTierScope or BetaSpendLimitRBACGroupScope or 4 more`
    - `BetaSpendLimitUserScope object`

      Scope selecting a single member of the organization.

    - `BetaSpendLimitSeatTierScope object`
    - `BetaSpendLimitRBACGroupScope object`
    - `BetaSpendLimitOrganizationServiceScope object`
    - `BetaSpendLimitOrganizationScope object`
    - `BetaSpendLimitWorkspaceScope object`

      Scope selecting one workspace of a Claude Console organization.

    - `BetaSpendLimitUsageTierScope object`

      Scope of the monthly spend cap Anthropic sets for a Claude Console
      organization from its usage tier, or a higher cap Anthropic granted the
      organization. Read-only; its `created_at` and `updated_at` are the
      organization's creation time, so `amount` can change while `updated_at` stays
      the same.

  - `spend_limit_id: string`

### Spend Limit Delete Response

- `SpendLimitDeleteResponse object`

  Fields: see [Delete Spend Limit (Beta)](spend-limits/delete.md).

## Errors

### spend_limits_admin_api_writes_not_enabled

HTTP status 403

- `error_code: "spend_limits_admin_api_writes_not_enabled"`

  The organization cannot retrieve, set or delete spend limits with an Admin API credential.

  - `details: BetaSpendLimitsAdminAPIWritesNotEnabledErrorDetails`
    - `error_code: "spend_limits_admin_api_writes_not_enabled"`

## Spend Limits › Effective

### List Effective Spend Limits

**GET** `/v1/organizations/spend_limits/effective`

List each member's effective spend limit and period-to-date spend.

Returns one row per (member, period) the member resolves a spend limit
for, with the `source` scope the spend limit was inherited from.
Paginates by member, so a member's periods never split across pages.
Supported for Claude Enterprise organizations only, not for Claude Console
organizations.

[Parameters, response and examples](spend-limits/effective/list.md)

## Spend Limits › Increase Requests

### List Spend Limit Increase Requests

**GET** `/v1/organizations/spend_limit_increase_requests`

List spend limit increase requests, most recent first.

Pending requests include a live `spend_summary` for the requester.
Requests whose requester is no longer a member are excluded.

[Parameters, response and examples](spend-limits/increase-requests/list.md)

### Get Spend Limit Increase Request

**GET** `/v1/organizations/spend_limit_increase_requests/{spend_limit_increase_request_id}`

Retrieve a spend limit increase request.

While `pending`, the response includes a live `spend_summary` for the
requester at the request's period.

[Parameters, response and examples](spend-limits/increase-requests/retrieve.md)

### Approve Spend Limit Increase Request

**POST** `/v1/organizations/spend_limit_increase_requests/{spend_limit_increase_request_id}/approve`

Approve a pending spend limit increase request.

Writes a per-user spend limit at `amount` for the requester and
transitions the request to `approved`. `period` defaults to the period
the member was blocked on. Anthropic emails the requester unless
`suppress_notification` is set.

[Parameters, response and examples](spend-limits/increase-requests/approve.md)

### Deny Spend Limit Increase Request

**POST** `/v1/organizations/spend_limit_increase_requests/{spend_limit_increase_request_id}/deny`

Deny a pending spend limit increase request.

Idempotent on `denied`; denying an already-`approved` request returns
400. Anthropic emails the requester unless `suppress_notification` is set.

[Parameters, response and examples](spend-limits/increase-requests/deny.md)
