---
title: "Spend Limits"
source_url: https://platform.claude.com/docs/en/api/organization/spend_limits
description: "Effective, Increase Requests"
updated: 2026-12-14
---

# Spend Limits

## Domain types

### Spend Limit

- `SpendLimit object`

  A configured spend limit: a cap on metered spend for one scope and period.

  - `type: "spend_limit"`

    Object type. Always `spend_limit`.

    default: spend_limit

  - `id: string`

    Unique tagged ID of the spend limit (`spl_...`).

  - `amount: string or null`

    Limit amount as a non-negative integer decimal string in the minor unit of `currency` (cents for USD): "50000" is $500.00. `null` means no numeric cap is configured at this scope — see the effective report for whether a limit applies.

  - `auto_raise: SpendLimitAutoRaise or null`

    Read-only. The automatic raise on this limit, or `null` if it has none. Only a Claude Enterprise member's per-user limit can have one. The raise is set when the member's spend-limit increase request is approved automatically, and Anthropic reverts the limit some time after the raise's `expires_at`. Setting the limit to a different amount before the revert, through this API or in claude.ai, ends the raise for good: this field becomes `null` and the limit is not reverted, even if a later write sets the raised amount again. Setting the same amount leaves the raise in place, and the limit still reverts. A later period's automatic approval can start a new raise on the same limit.

    - `expires_at: string`

      RFC 3339 datetime at which the raise expires: the start of the limit's next period. The limit keeps the raised amount until Anthropic reverts it some time later, so this can be in the past.

      format: date-time

    - `reverts_to: SpendLimitAutoRaiseRevertsTo`

      What the revert does: restore the member's earlier per-user amount, or remove this limit so an inherited one applies again.

      - `SpendLimitAutoRaiseRevertsToAmount object`

        The member had a per-user limit before the raise. The revert restores
        this amount.

        - `type: "amount"`

          Always `amount` for this variant.

          default: amount

        - `amount: string`

          The per-user limit the member had before the raise, as a non-negative integer decimal string in the minor unit of the limit's `currency`.

      - `SpendLimitAutoRaiseRevertsToInherited object`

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

  - `period: SpendLimitPeriod`

    Length of the window the limit resets over. `amount` caps spend within each period.

    - `"daily"`
    - `"monthly"`
    - `"weekly"`
  - `scope: SpendLimitUserScope or SpendLimitSeatTierScope or SpendLimitRBACGroupScope or 4 more`

    What the limit applies to. A tagged union on `type`; each variant carries the identifier for its scope.

    - `SpendLimitUserScope object`

      Scope selecting a single member of the organization.

      - `type: "user"`

        Scope type. Always `user` for this scope.

        default: user

      - `user_id: string`

        Tagged ID of the member the spend limit applies to.

    - `SpendLimitSeatTierScope object`
      - `type: "seat_tier"`

        default: seat_tier

      - `seat_tier: string`
    - `SpendLimitRBACGroupScope object`
      - `type: "rbac_group"`

        default: rbac_group

      - `rbac_group_id: string`
    - `SpendLimitOrganizationServiceScope object`
      - `type: "organization_service"`

        default: organization_service

      - `service: string`
    - `SpendLimitOrganizationScope object`
      - `type: "organization"`

        default: organization

    - `SpendLimitWorkspaceScope object`

      Scope selecting one workspace of a Claude Console organization.

      - `type: "workspace"`

        Scope type. Always `workspace` for this scope.

        default: workspace

      - `workspace_id: string`

        Tagged ID of the workspace the spend limit applies to.

    - `SpendLimitUsageTierScope object`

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

### Spend Limit Auto Raise

- `SpendLimitAutoRaise object`

  An automatic raise on a per-user limit, set when a member's spend-limit
  increase request was approved automatically. Anthropic reverts the limit
  some time after `expires_at`, unless it is set to a different amount
  first.

  - `expires_at: string`

    RFC 3339 datetime at which the raise expires: the start of the limit's next period. The limit keeps the raised amount until Anthropic reverts it some time later, so this can be in the past.

    format: date-time

  - `reverts_to: SpendLimitAutoRaiseRevertsTo`

    What the revert does: restore the member's earlier per-user amount, or remove this limit so an inherited one applies again.

    - `SpendLimitAutoRaiseRevertsToAmount object`, described above
    - `SpendLimitAutoRaiseRevertsToInherited object`, described above
  - `spend_limit_increase_request_id: string`

    Tagged ID (`slir_...`) of the spend-limit increase request whose automatic approval set this limit.

### Spend Limit Auto Raise Reverts To

- `SpendLimitAutoRaiseRevertsTo = SpendLimitAutoRaiseRevertsToAmount or SpendLimitAutoRaiseRevertsToInherited`

  What the revert does: restore the member's earlier per-user amount, or remove this limit so an inherited one applies again.

  - `SpendLimitAutoRaiseRevertsToAmount object`, described above
  - `SpendLimitAutoRaiseRevertsToInherited object`, described above

### Spend Limit Auto Raise Reverts To Amount

- `SpendLimitAutoRaiseRevertsToAmount object`, described above

### Spend Limit Auto Raise Reverts To Inherited

- `SpendLimitAutoRaiseRevertsToInherited object`, described above

### Spend Limit Organization Scope

- `SpendLimitOrganizationScope object`
  - `type: "organization"`

    default: organization

### Spend Limit Organization Service Scope

- `SpendLimitOrganizationServiceScope object`
  - `type: "organization_service"`

    default: organization_service

  - `service: string`

### Spend Limit Period

- `SpendLimitPeriod = "daily" or "monthly" or "weekly"`
  - `"daily"`
  - `"monthly"`
  - `"weekly"`

### Spend Limit RBAC Group Scope

- `SpendLimitRBACGroupScope object`
  - `type: "rbac_group"`

    default: rbac_group

  - `rbac_group_id: string`

### Spend Limit Scoped API Key Actor

- `SpendLimitScopedAPIKeyActor object`

  A scoped Admin API key acting on behalf of the organization.

  - `type: "scoped_api_key_actor"`

    default: scoped_api_key_actor

  - `scoped_api_key_id: string`

### Spend Limit Seat Tier Scope

- `SpendLimitSeatTierScope object`
  - `type: "seat_tier"`

    default: seat_tier

  - `seat_tier: string`

### Spend Limit Usage Tier Scope

- `SpendLimitUsageTierScope object`, described above

### Spend Limit User Actor

- `SpendLimitUserActor object`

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

### Spend Limit User Scope

- `SpendLimitUserScope object`, described above

### Spend Limit Workspace Scope

- `SpendLimitWorkspaceScope object`, described above

### Spend Summary

- `SpendSummary object`

  Per-member effective-limit report row (`GET /spend_limits/effective`).

  - `actor: SpendLimitUserActor or SpendLimitScopedAPIKeyActor`
    - `SpendLimitUserActor object`, described above
    - `SpendLimitScopedAPIKeyActor object`

      A scoped Admin API key acting on behalf of the organization.

      - `type: "scoped_api_key_actor"`

        default: scoped_api_key_actor

      - `scoped_api_key_id: string`
  - `amount: string or null`

    Effective limit amount as a non-negative integer decimal string in the minor unit of `currency` (cents for USD). `null` means no limit applies for this row's `period` — each period resolves independently, so another period may still cap this member.

  - `auto_raise: SpendLimitAutoRaise or null`

    The `auto_raise` of the limit that `spend_limit_id` identifies: `null` unless `source` is the member's own per-user limit (type `user`) and that limit has an automatic raise.

    - `expires_at: string`

      RFC 3339 datetime at which the raise expires: the start of the limit's next period. The limit keeps the raised amount until Anthropic reverts it some time later, so this can be in the past.

      format: date-time

    - `reverts_to: SpendLimitAutoRaiseRevertsTo`

      What the revert does: restore the member's earlier per-user amount, or remove this limit so an inherited one applies again.

      - `SpendLimitAutoRaiseRevertsToAmount object`, described above
      - `SpendLimitAutoRaiseRevertsToInherited object`, described above
    - `spend_limit_increase_request_id: string`

      Tagged ID (`slir_...`) of the spend-limit increase request whose automatic approval set this limit.

  - `currency: string`

    ISO 4217 code of the organization's billing currency; the unit for `amount` and `period_to_date_spend`.

  - `period: SpendLimitPeriod`

    Period this row's effective limit and spend are reported for.

    - `"daily"`
    - `"monthly"`
    - `"weekly"`
  - `period_to_date_spend: string`

    The member's spend so far in the current period, as a non-negative decimal string in the minor unit of `currency` (cents for USD). May carry fractional minor units up to three decimal places (e.g. `"12050.5"`) — metered usage is not rounded to whole cents. Reads as `"0"` when the spend reading is temporarily unavailable.

  - `scope: SpendLimitUserScope or SpendLimitSeatTierScope or SpendLimitRBACGroupScope or 4 more`
    - `SpendLimitUserScope object`, described above
    - `SpendLimitSeatTierScope object`
      - `type: "seat_tier"`

        default: seat_tier

      - `seat_tier: string`
    - `SpendLimitRBACGroupScope object`
      - `type: "rbac_group"`

        default: rbac_group

      - `rbac_group_id: string`
    - `SpendLimitOrganizationServiceScope object`
      - `type: "organization_service"`

        default: organization_service

      - `service: string`
    - `SpendLimitOrganizationScope object`
      - `type: "organization"`

        default: organization

    - `SpendLimitWorkspaceScope object`, described above
    - `SpendLimitUsageTierScope object`, described above
  - `source: SpendLimitUserScope or SpendLimitSeatTierScope or SpendLimitRBACGroupScope or 4 more`
    - `SpendLimitUserScope object`

      Scope selecting a single member of the organization.

    - `SpendLimitSeatTierScope object`
    - `SpendLimitRBACGroupScope object`
    - `SpendLimitOrganizationServiceScope object`
    - `SpendLimitOrganizationScope object`
    - `SpendLimitWorkspaceScope object`

      Scope selecting one workspace of a Claude Console organization.

    - `SpendLimitUsageTierScope object`

      Scope of the monthly spend cap Anthropic sets for a Claude Console
      organization from its usage tier, or a higher cap Anthropic granted the
      organization. Read-only; its `created_at` and `updated_at` are the
      organization's creation time, so `amount` can change while `updated_at` stays
      the same.

  - `spend_limit_id: string`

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
