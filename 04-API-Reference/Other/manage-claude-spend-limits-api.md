---
title: "Spend Limits API - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/spend-limits-api"
category: "04-API-Reference/Other"
fetched_at: "2026-12-22T06:28:15Z"
tags: ["api"]
---

# Spend Limits API

Set a spend limit on each Claude Enterprise member, see where each member’s spend limit is inherited from, and review or act on members’ requests for a higher limit.

The Spend Limits API lets you set a spend limit on each Claude Enterprise member, see where each member’s spend limit is inherited from, and review or act on members’ requests for a higher limit.

For per-user and time-bucketed usage and cost *reporting*, see [Analytics APIs](manage-claude-analytics-api.md) or the [Usage and Cost Analytics API](manage-claude-usage-cost-analytics-api.md).



**Enterprise Admin API key required**

These endpoints require an Enterprise Admin API key. `GET` endpoints need the `read:spend_limits` scope, and `POST` and `DELETE` endpoints need the `write:spend_limits` scope.

Your primary owner creates the key in claude.ai and selects its scopes. See [Create a key for a Claude Enterprise organization](manage-claude-admin-api-keys.md#create-a-key-for-a-claude-enterprise-organization) on the Admin API keys and tokens page. In a cURL request, pass the key in the `x-api-key` header, together with the `anthropic-version` header ([API versions](../Endpoints/versioning.md)).



The Spend Limits API is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations.

## Overview

The API exposes eight endpoints across two resources:

[TABLE]

## Prerequisites

Your organization must be on a Claude Enterprise plan. See [How am I billed for my Enterprise plan?](https://support.claude.com/en/articles/11526368) to find out whether your plan is usage-based or seat-based.

- **Usage-based Enterprise plans:** You don’t need to set up [usage credits](https://support.claude.com/en/articles/12005970).
- **Seat-based Enterprise plans:** Turn on usage credits in [claude.ai Organization settings](https://claude.ai/admin-settings/usage). The toggle is labeled **Turn on usage credits** or **Enable extra usage**. For the steps, see [Manage usage credits for Team and seat-based Enterprise plans](https://support.claude.com/en/articles/12005970). If you can’t turn on the toggle, ask your primary owner, an organization owner, or your Anthropic account team for help.

The SDK exposes these endpoints under `client.beta.organization.spend_limits`, and the `ant` CLI under `ant beta:organization:spend-limits`. Both send the `anthropic-version` header for you. The examples read the Admin API key from the `ANTHROPIC_API_KEY` environment variable. The SDK and the CLI fetch more pages for you as you go through the results, so `limit` sets the page size, not the total (see [Pagination](#pagination)).

## Quick start

List every member’s effective monthly spend limit and period-to-date spend:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

LanguagePython

Python



```python
client = anthropic.Anthropic()

effective_limits = client.beta.organization.spend_limits.effective.list(limit=20)

for effective_limit in effective_limits:
    scope = effective_limit.scope
    if scope.type == "user":
        amount = effective_limit.amount or "unlimited"
        print(f"{scope.user_id}: {effective_limit.period_to_date_spend} of {amount}")
```

## Key concepts

### The spend limit hierarchy

An **effective spend limit** applies to each member’s spend, resolved from a hierarchy of scope levels. When a member has no per-user override, they inherit the spend limit configured for their group (if your organization uses group-based limits), their seat tier, or the organization-wide default. A group spend limit is a per-member default: each member inheriting it is gated against their own spend, not a pooled group budget.

Reading `GET /v1/organizations/spend_limits/effective` returns every current member with their resolved effective spend limit, where that limit was resolved from (`source`), and their period-to-date spend. Setting a per-user override with `POST /v1/organizations/spend_limits` pins a member to a specific spend limit regardless of what they would otherwise inherit. Deleting the override returns them to the inherited spend limit (or leaves them unlimited if none exists).

The `source` field on each member’s row tells you which level their spend limit resolved from: `user` (a per-user override), `seat_tier`, `rbac_group`, or `organization`. Treat scope types as an open set; fall through on unknown values rather than failing.

### Period

`period` is the recurring window over which the spend limit is enforced and spend resets. A spend limit is identified by its `(scope, period)` pair. The only supported period is `monthly`; monthly spend resets at 00:00 UTC on the first of each calendar month. Treat `period` as an open set.

### Amounts and currency

All monetary values are strings in **minor units of the organization’s billing currency** (cents, for USD). For example, `"50000"` represents \$500.00 USD. Parse as a decimal and divide by 100 to display dollars; avoid binary floating-point for large values.

`amount` is **nullable**. In a member’s effective row, `null` means **unlimited** (no spend limit) and `"0"` means the member cannot use Claude beyond their plan’s included usage. On a configured spend-limit row (as returned by `GET /v1/organizations/spend_limits/{id}`), `null` only means no numeric spend limit is set; read the member’s effective row to distinguish unlimited from included-usage-only.

`period_to_date_spend` is the member’s spend accrued since the start of the current `period`, in the same minor-unit format; it might include a fractional part (for example, `"41280.125"`). It might read as `"0"` if the spend reading is temporarily unavailable; treat it as informational, not transactional.

### Increase request lifecycle

A **spend limit increase request** is created when a member clicks **Request more usage** in claude.ai. Requests are not created through this API. A request’s `status` is one of:

| Status | Meaning |
|----|----|
| `pending` | Awaiting admin action. The request normally carries a live `spend_summary` so you can see the member’s current effective spend limit and period-to-date spend while deciding; `spend_summary` might be `null` if it could not be computed. |
| `approved` | The request was resolved with approval: either an admin approved it explicitly, another admin action raised the member’s spend limit, or Anthropic support raised a spend limit on the organization’s behalf. `spend_summary` is `null`. |
| `denied` | An admin declined. `spend_summary` is `null`. The member can send a new request right away; only a `pending` request blocks a new one. An admin can still raise the member’s spend limit directly at any time. |

Both `approved` and `denied` are terminal. A member has at most one `pending` request at a time.

Approving with `POST /v1/organizations/spend_limit_increase_requests/{id}/approve` writes the same per-user spend limit row that `POST /v1/organizations/spend_limits` writes. Setting a spend limit directly does **not** transition a pending request; use the approve endpoint to resolve a request.

By default, Anthropic emails the member when their request is approved or denied. Pass `suppress_notification: true` on approve or deny to suppress that email (for example, when your own system notifies the member).

## Versioning

Send the `anthropic-version` header on every request; see [API versions](../Endpoints/versioning.md) for the available versions.

## Rate limiting

All eight endpoints share a single per-organization limit of **60 requests per minute**. Requests over the limit return **429 Too Many Requests**.

## Pagination

`GET /v1/organizations/spend_limits/effective` and `GET /v1/organizations/spend_limit_increase_requests` are paginated with an **opaque cursor**. The first request returns up to `limit` rows plus a `next_page` cursor; pass that cursor unchanged as the `page` parameter on the next request, and repeat until `next_page` is `null`.

**Do not change query parameters mid-sequence.** Cursors are bound to the filters that issued them. If you change `user_ids[]`, `period[]`, `status[]`, or `actor_ids[]` and pass an old cursor, you’ll get a 400 with *“cursor does not match current query parameters”*. Start a new sequence from the first page instead.

## Serializing list parameters

List parameters use bracket notation: repeat the parameter name with `[]` for each value.

```
user_ids[]=user_01AbCdEfGh&user_ids[]=user_01JkLmNoPq
```



## Error responses

Error responses follow the standard shape documented in [Claude API errors](../Endpoints/errors.md). Quote the `request_id` from the response body when contacting support.

## Spend limits

### List each member’s effective spend limit

`GET /v1/organizations/spend_limits/effective` returns one row per current member, reflecting each member’s effective spend limit, its `source` in the scope hierarchy, and their `period_to_date_spend`. Requires the `read:spend_limits` scope.

For complete parameter details and response schemas, see [List effective spend limits](../Admin/beta-organization-spend-limits-effective-list.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. in the API reference.

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

LanguagePython

Python



```python
client = anthropic.Anthropic()

effective_limits = client.beta.organization.spend_limits.effective.list(limit=20)

for effective_limit in effective_limits:
    scope = effective_limit.scope
    if scope.type == "user":
        amount = effective_limit.amount or "unlimited"
        print(f"{scope.user_id}: {effective_limit.period_to_date_spend} of {amount}")
```

```python
{
  "data": [
    {
      "scope": { "type": "user", "user_id": "user_01AbCdEfGh" },
      "actor": {
        "type": "user_actor",
        "user_id": "user_01AbCdEfGh",
        "name": "Jane Smith",
        "email_address": "jane@example.com",
        "deleted": false
      },
      "amount": "50000",
      "currency": "USD",
      "period": "monthly",
      "source": { "type": "seat_tier", "seat_tier": "enterprise_standard" },
      "spend_limit_id": "spl_01XyZaBcDeFgHiJkLmNoPq",
      "period_to_date_spend": "31402.5"
    }
  ],
  "next_page": "page_..."
}
```



### Get a single spend limit

`GET /v1/organizations/spend_limits/{spend_limit_id}` returns one configured spend limit by ID. Use it to inspect the row that a `spend_limit_id` field referenced. Requires the `read:spend_limits` scope.

For complete parameter details and response schemas, see [Retrieve a spend limit](../Admin/beta-organization-spend-limits-retrieve.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. in the API reference.

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

LanguagePython

Python



```python
client = anthropic.Anthropic()

spend_limit = client.beta.organization.spend_limits.retrieve(
    "spl_01AbCdEfGhIjKlMnOpQrSt"
)

amount = spend_limit.amount or "none"
print(f"id: {spend_limit.id}")
print(f"amount: {amount}")
```

### Set a per-user override

`POST /v1/organizations/spend_limits` sets a per-user spend limit override. This is an upsert keyed on `(scope, period)`: setting a limit for a user and period that already has one overwrites it in place. This endpoint accepts only `scope.type: "user"`; seat-tier, group, and organization-level defaults are configured in claude.ai settings. Requires the `write:spend_limits` scope.

For complete parameter details and response schemas, see [Create a spend limit](../Admin/beta-organization-spend-limits-set.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. in the API reference.

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

LanguagePython

Python



```python
client = anthropic.Anthropic()

spend_limit = client.beta.organization.spend_limits.set(
    scope={"type": "user", "user_id": "user_01AbCdEfGh"}, amount="75000"
)

print(f"id: {spend_limit.id}")
print(f"amount: {spend_limit.amount}")
```

```python
{
  "type": "spend_limit",
  "id": "spl_01RsTuVwXyZaBcDeFgHiJk",
  "created_at": "2026-05-11T10:02:44Z",
  "updated_at": "2026-05-11T10:02:44Z",
  "scope": { "type": "user", "user_id": "user_01AbCdEfGh" },
  "amount": "75000",
  "currency": "USD",
  "period": "monthly"
}
```



### Remove a per-user override

`DELETE /v1/organizations/spend_limits/{spend_limit_id}` removes a per-user override, after which the member falls back to any inherited seat-tier, group, or organization default. Seat-tier, group, and organization-level rows cannot be deleted through this endpoint. Requires the `write:spend_limits` scope.

For complete parameter details and response schemas, see [Delete a spend limit](../Admin/beta-organization-spend-limits-delete.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. in the API reference.

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

LanguagePython

Python



```python
client = anthropic.Anthropic()

deleted_spend_limit = client.beta.organization.spend_limits.delete(
    "spl_01RsTuVwXyZaBcDeFgHiJk"
)

print(f"id: {deleted_spend_limit.id}")
```

## Spend limit increase requests

### List increase requests

`GET /v1/organizations/spend_limit_increase_requests` lists requests, most recent first. Filter by `status[]` (`pending`, `approved`, `denied`) and `actor_ids[]`. The list excludes requests whose requester is no longer a member of the organization. Requires the `read:spend_limits` scope.

For complete parameter details and response schemas, see [List spend limit increase requests](../Admin/beta-organization-spend-limits-increase-requests-list.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. in the API reference.

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

LanguagePython

Python



```python
client = anthropic.Anthropic()

increase_requests = client.beta.organization.spend_limits.increase_requests.list(
    status=["pending"], limit=50
)

for increase_request in increase_requests:
    print(f"{increase_request.id}: {increase_request.status}")
```

Each pending request carries a live `spend_summary` showing the requester’s current effective spend limit and period-to-date spend, enough to decide without a separate lookup.

### Get a single increase request

`GET /v1/organizations/spend_limit_increase_requests/{id}` returns one request by ID. Requires the `read:spend_limits` scope.

For complete parameter details and response schemas, see [Retrieve a spend limit increase request](../Admin/beta-organization-spend-limits-increase-requests-retrieve.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. in the API reference.

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

LanguagePython

Python



```python
client = anthropic.Anthropic()

increase_request = client.beta.organization.spend_limits.increase_requests.retrieve(
    "slir_01AbCdEfGhIjKlMnOpQrSt"
)

print(f"id: {increase_request.id}")
print(f"status: {increase_request.status}")
```

### Approve an increase request

`POST /v1/organizations/spend_limit_increase_requests/{id}/approve` approves a pending request: it writes a per-user spend limit at the admin-supplied `amount` for the requester and transitions the request to `approved`. The request does not carry a requested amount; you supply the new spend limit on approval. Requires the `write:spend_limits` scope.

For complete parameter details and response schemas, see [Approve a spend limit increase request](../Admin/beta-organization-spend-limits-increase-requests-approve.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. in the API reference.

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

LanguagePython

Python



```python
client = anthropic.Anthropic()

increase_request = client.beta.organization.spend_limits.increase_requests.approve(
    "slir_01AbCdEfGhIjKlMnOpQrSt", amount="75000", suppress_notification=True
)

print(f"id: {increase_request.id}")
print(f"status: {increase_request.status}")
```

### Deny an increase request

`POST /v1/organizations/spend_limit_increase_requests/{id}/deny` denies a pending request. Idempotent on `denied`: denying an already-denied request returns 200 with the existing resource. The endpoint rejects an attempt to deny an already-approved request so automation can distinguish a retry from a conflicting decision. Requires the `write:spend_limits` scope.

For complete parameter details and response schemas, see [Deny a spend limit increase request](../Admin/beta-organization-spend-limits-increase-requests-deny.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. in the API reference.

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

LanguagePython

Python



```python
client = anthropic.Anthropic()

increase_request = client.beta.organization.spend_limits.increase_requests.deny(
    "slir_01AbCdEfGhIjKlMnOpQrSt", suppress_notification=True
)

print(f"id: {increase_request.id}")
print(f"status: {increase_request.status}")
```

## Example workflows

Some of these workflows combine the Spend Limits API with the cost endpoint of the [Usage and Cost Analytics API](manage-claude-usage-cost-analytics-api.md). The cost endpoint reports your organization’s spend across a date range and can group it by member. Start there to find which members to look at. Then, read the spend limit that applies to each of them with `GET /v1/organizations/spend_limits/effective`.

The cost endpoint also requires `read:analytics`. The examples use one Admin API key that has the scopes of every API they call. The primary owner [selects these scopes when creating the key](manage-claude-enterprise-admin-api-key-scopes.md#choose-scopes-for-a-claude-enterprise-key).

All monetary values on both APIs are decimal strings in minor units, such as cents. See [Amounts and currency](#amounts-and-currency).

Both APIs paginate with an opaque cursor. Set an explicit `limit` and go through every page to cover the whole organization. For the Spend Limits endpoints, see [Pagination](#pagination).

### Automate the increase-request review flow

Run a scheduled job that fetches pending requests, applies your organization’s approval policy, and resolves each one.

1.  List pending requests:

    cURL
    CLI
    Python
    TypeScript
    C#
    Go
    Java
    PHP
    Ruby
    Rust

    LanguagePython

    Python
    

    ``` shiki
    client = anthropic.Anthropic()

    increase_requests = client.beta.organization.spend_limits.increase_requests.list(
        status=["pending"], limit=100
    )

    for increase_request in increase_requests:
        print(f"{increase_request.id}: {increase_request.status}")
    ```

    Each request carries the requester’s `actor.user_id` and a live `spend_summary` with their current effective `amount` and `period_to_date_spend`, enough to decide without a separate lookup.

2.  Apply your policy. For example, auto-approve when the member’s current `amount` is below a threshold, and route larger caps for manual review.

3.  Resolve each request. To approve, supply the new cap:

    cURL
    CLI
    Python
    TypeScript
    C#
    Go
    Java
    PHP
    Ruby
    Rust

    LanguagePython

    Python
    

    ``` shiki
    client = anthropic.Anthropic()

    increase_request = client.beta.organization.spend_limits.increase_requests.approve(
        "slir_01AbCdEfGhIjKlMnOpQrSt", amount="75000", suppress_notification=True
    )

    print(f"id: {increase_request.id}")
    print(f"status: {increase_request.status}")
    ```

    To deny, call the [deny endpoint](#deny-an-increase-request) with the same ID instead. Pass `suppress_notification: true` when your own system notifies the requester.

### Identify members close to their spend limit

Find members approaching their cap so you can raise it before they’re blocked.

1.  Pull each member’s month-to-date spend from the Usage and Cost Analytics API (one row for each member, highest spend first by default):

    cURL
    CLI
    Python
    TypeScript
    C#
    Go
    Java
    PHP
    Ruby
    Rust

    LanguagePython

    Python
    

    ``` shiki
    client = anthropic.Anthropic()

    cost_rows = client.beta.organization.analytics.cost.list(
        starting_at="2026-06-01T00:00:00Z",
        actor_types=["user_actor"],
        group_by=["actor"],
        limit=1000,
    )

    for cost_row in cost_rows:
        actor = cost_row.group.actor
        if actor is not None and actor.type == "user_actor":
            print(f"{actor.user_id}: {cost_row.cost.amount}")
    ```

    Each row contains `group.actor.user_id`, `group.actor.email_address`, and `cost.amount` (the member’s spend in minor units of the row’s `cost.currency`, such as cents).

2.  For the top spenders (or everyone above a dollar threshold), fetch effective caps in batches:

    cURL
    CLI
    Python
    TypeScript
    C#
    Go
    Java
    PHP
    Ruby
    Rust

    LanguagePython

    Python
    

    ``` shiki
    client = anthropic.Anthropic()

    effective_limits = client.beta.organization.spend_limits.effective.list(
        user_ids=["user_01AbCdEfGh", "user_01JkLmNoPq"], limit=100
    )

    for effective_limit in effective_limits:
        scope = effective_limit.scope
        if scope.type == "user":
            amount = effective_limit.amount or "unlimited"
            print(f"{scope.user_id}: {effective_limit.period_to_date_spend} of {amount}")
    ```

    Each row returns the cap as `amount` (`null` = unlimited, `"0"` = included usage only) alongside `period_to_date_spend`.

3.  For each member with a positive cap, compute `period_to_date_spend / amount` and flag those at or above your threshold (for example, 80 percent). Treat a `"0"` cap as already at-limit. There is no server-side filter for this ratio.

4.  Act on flagged members: raise the cap with `POST /v1/organizations/spend_limits`, approve a pending increase request if one exists, or contact the member.

### Find members with rapidly changing usage

Surface members whose spend has jumped week over week.

1.  Pull per-member daily cost for the trailing 2 weeks from the Usage and Cost Analytics API:

    cURL
    CLI
    Python
    TypeScript
    C#
    Go
    Java
    PHP
    Ruby
    Rust

    LanguagePython

    Python
    

    ``` shiki
    client = anthropic.Anthropic()

    cost_rows = client.beta.organization.analytics.cost.list(
        starting_at="2026-06-09T00:00:00Z",
        ending_at="2026-06-23T00:00:00Z",
        time_bucket_width="1d",
        actor_types=["user_actor"],
        group_by=["actor"],
        limit=1000,
    )

    for cost_row in cost_rows:
        actor = cost_row.group.actor
        if actor is not None and actor.type == "user_actor":
            print(f"{actor.user_id} {cost_row.starting_at}: {cost_row.cost.amount}")
    ```

    With `time_bucket_width` set, each member has one row for each day with usage. Go through every page to collect every member’s full series.

2.  Group rows by `group.actor.user_id`. For each member, sum the most recent 7 days and the prior 7 days. Flag members whose recent week exceeds the prior week by your chosen multiple (for example, three). Cost for recent days can still change, and the last day might be partial (see [Data freshness](manage-claude-usage-cost-analytics-api.md#data-freshness)). To leave that day out, set both dates 1 day earlier in step 1.

3.  Act on flagged members: adjust the cap with `POST /v1/organizations/spend_limits`, or contact the member.

### Temporarily raise a member’s spend limit during an incident

Give an incident responder room to work while an incident is open: raise their spend cap when the incident starts, and roll it back after the incident closes. Gate the raise on your incident management system, for example, by requiring a live incident ID with the member assigned to it.

1.  Read the member’s current cap, and record it for the rollback:

    cURL
    CLI
    Python
    TypeScript
    C#
    Go
    Java
    PHP
    Ruby
    Rust

    LanguagePython

    Python
    

    ``` shiki
    client = anthropic.Anthropic()

    effective_limits = client.beta.organization.spend_limits.effective.list(
        user_ids=["user_01AbCdEfGh"], period=["monthly"]
    )

    for effective_limit in effective_limits:
        scope = effective_limit.scope
        if scope.type == "user":
            amount = effective_limit.amount or "unlimited"
            print(f"{scope.user_id}: {effective_limit.period_to_date_spend} of {amount}")
    ```

2.  Raise the cap:

    cURL
    CLI
    Python
    TypeScript
    C#
    Go
    Java
    PHP
    Ruby
    Rust

    LanguagePython

    Python
    

    ``` shiki
    client = anthropic.Anthropic()

    spend_limit = client.beta.organization.spend_limits.set(
        scope={"type": "user", "user_id": "user_01AbCdEfGh"},
        amount="500000",
        period="monthly",
    )

    print(f"id: {spend_limit.id}")
    print(f"amount: {spend_limit.amount}")
    ```

3.  If responders need broader access during an incident, pre-provision an incident-responders group whose [custom role](manage-claude-user-management.md#custom-roles) grants it, and add the member for the duration:

    cURL
    CLI
    Python
    TypeScript
    C#
    Go
    Java
    PHP
    Ruby
    Rust

    LanguagePython

    Python
    

    ``` shiki
    client = anthropic.Anthropic()

    member = client.beta.organization.rbac_groups.members.add(
        "rbac_group_01UvWxYzAbCdEfGhIjKlMn", user_id="user_01AbCdEfGh"
    )

    print(f"user_id: {member.user_id}")
    print(f"rbac_group_id: {member.rbac_group_id}")
    ```

    See [User management](manage-claude-user-management.md#groups) for the group endpoints.

4.  When your incident system marks the incident closed, roll both changes back: restore the spend limit you recorded in step 1 (or delete the override with `DELETE /v1/organizations/spend_limits/{spend_limit_id}` if the member had none), and remove the member from the group with `DELETE /v1/organizations/rbac_groups/{rbac_group_id}/members/{user_id}`.

## Frequently asked questions

### Does setting a spend limit directly resolve a member’s pending increase request?

No. `POST /v1/organizations/spend_limits` writes the override but leaves the pending request untouched. Use `POST /v1/organizations/spend_limit_increase_requests/{id}/approve` to resolve the request and write the override in one call.

### What happens when you delete a per-user override?

The member falls back to whatever they’d inherit from the hierarchy: their group, seat-tier, or organization default. If no default exists at any level, the member is unlimited.

### Can you set a seat-tier or organization-wide default through this API?

No. Only per-user overrides can be written through this API. Seat-tier, group, and organization-level defaults are configured in claude.ai Organization settings.

### Why does `period_to_date_spend` sometimes read as `"0"` for an active member?

The spend reading can be temporarily unavailable, in which case the field reads `"0"` rather than erroring. Treat it as informational.

## See also

[Spend Limits API reference](../Admin/beta-organization-spend-limits.md)

Generated request and response schemas for every Spend Limits API endpoint.

[Spend Limit Increase Requests API reference](../Admin/beta-organization-spend-limits-increase-requests.md)

Generated request and response schemas for the increase-request endpoints.

[Usage and Cost Analytics API](manage-claude-usage-cost-analytics-api.md)

Track token usage and costs for your organization.

[PreviousClaude Code Analytics API](manage-claude-claude-code-analytics-api.md)[NextClassify cost with project tags](manage-claude-project-tags.md)
