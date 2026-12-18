---
title: "Enterprise Frontier Safeguards status fields and events - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms-status-fields-and-events"
category: "04-API-Reference/Other"
fetched_at: "2026-12-18T06:26:54Z"
tags: ["api", "enterprise"]
---

2.  [Enterprise Frontier Safeguards](manage-claude-enterprise-frontier-safeguards-overview.md)
3.  [For your customers (beta)](manage-claude-enterprise-frontier-safeguards-platforms.md)

# Enterprise Frontier Safeguards status fields and events

Look up a customer’s status values, features, and status change events when you offer Enterprise Frontier Safeguards.

This page lists the [user profile](manage-claude-enterprise-frontier-safeguards-platforms.md#how-it-works) field and events that report your customers’ status in [Enterprise Frontier Safeguards (EFS)](manage-claude-enterprise-frontier-safeguards-platforms.md).

## The `programs.efs` field

A customer’s status is in `programs.efs` when you retrieve their user profile with `GET /v1/user_profiles/{id}`. Listing user profiles returns that field as `None`.



UserProfileEfsProgram object{ features, status }

A user profile's standing in Enterprise Frontier Safeguards, a program under which Anthropic approves the entity the profile represents and may approve any of the program's features.



features: map\[[UserProfileEfsFeature](https://platform.claude.com/docs/en/api/http/user_profiles#user_profile_efs_feature) { status }\]

The program's features, keyed by feature: `data_retention_exemption` (use of models that normally require data retention, without the data being retained), `cmek` (customer-managed encryption keys) and `storage` (customer-owned storage). Every feature that the caller's organization may read has a key, whether or not it is approved; a missing key does not mean that the feature is inactive. Anthropic may add features; ignore a key you do not recognize.



status: "active" or "inactive"

`active` when Anthropic has approved the entity the profile represents to use the feature, otherwise `inactive`. `active` does not mean that the feature is set up or switched on, which is a separate step.

One of the following:

"active"

"inactive"



status: [UserProfileProgramStatus](https://platform.claude.com/docs/en/api/http/user_profiles#user_profile_program_status)

Anthropic's decision on the entity the profile represents: `pending` while it is awaited, `active` once Anthropic has approved the entity for the program, or `rejected` once Anthropic has declined or has removed the entity from the program. `active` does not mean that any one feature is approved: read the feature you need in `features`.

One of the following:

"active"

The profile is in the program.

"pending"

The profile is not in the program yet, and something is still awaited.

"rejected"

The profile is not in the program and nothing is awaited: Anthropic has declined, or has withdrawn an earlier approval.

For an approved user profile, `programs.efs` looks like this:

```python
{
  "status": "active",
  "features": {
    "data_retention_exemption": { "status": "active" },
    "cmek": { "status": "active" },
    "storage": { "status": "active" },
    "human_review_exemption": { "status": "active" }
  }
}
```



The `status` field is `pending`, `active`, or `rejected`, as [Wait for Anthropic’s approval](manage-claude-enterprise-frontier-safeguards-platforms-onboard.md#check-status) explains.

The `features` field says what the approval covers. Each feature’s `status` is `active` or `inactive`. These are the features and what each lets the customer’s traffic use:

- `data_retention_exemption`: Models that normally [require data retention](manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements)
- `cmek`: An [encryption key that you or the customer holds](manage-claude-enterprise-frontier-safeguards-customer-managed-keys.md)
- `storage`: A [bucket that you or the customer holds](manage-claude-enterprise-frontier-safeguards-customer-owned-storage.md)
- `human_review_exemption`: A workspace with [Anthropic Human Review turned off](manage-claude-enterprise-frontier-safeguards-human-review-and-access-transparency.md#turn-off-anthropic-human-review)

These rules apply to the field:

- For a customer you marked, all four features usually become `active` within seconds of approval, though it can take a few minutes.
- A feature can become `inactive` while `programs.efs.status` stays `active`.
- A status change doesn’t always update the user profile’s `updated_at`, so that field doesn’t show which customers to check again.
- The `programs.edc` field doesn’t apply. It reports [Enterprise Data Controls](manage-claude-enterprise-frontier-safeguards-human-review-and-access-transparency.md#enterprise-data-controls), which you can’t offer to your customers.

## Status change events

A `user_profile.program_status_updated` event says that a customer’s EFS status might have changed. Anthropic sends one, for example, when it approves or withdraws approval, when a feature becomes `inactive`, or after you [end EFS for a customer](manage-claude-enterprise-frontier-safeguards-platforms-offboard.md#remove-a-mark). To subscribe a webhook endpoint and act on each event, follow [Receive status change events](manage-claude-enterprise-frontier-safeguards-platforms-manage-customers.md#receive-status-change-events).

The event carries no status. Its `data.user_profile_id` names the customer’s user profile:

```python
{
  "type": "event",
  "id": "whe_8c1d3e7a2f9b4d6e0a5c7f1b3d9e2a4c",
  "created_at": "2026-11-20T17:02:41Z",
  "data": {
    "type": "user_profile.program_status_updated",
    "user_profile_id": "uprof_011CZkZCu8hGbp5mYRQgUmz9",
    "id": "uprof_011CZkZCu8hGbp5mYRQgUmz9",
    "organization_id": "org_011CZkZBj9RsYd3wNcHvKq6t"
  }
}
```



You might get several events for one change, with different top-level `id` values, or an event with no visible change in `programs.efs`.

These changes send no event, so they need a [scheduled check](manage-claude-enterprise-frontier-safeguards-platforms-manage-customers.md#respond-to-status-changes):

- A change to `pending` because you [mark a customer](manage-claude-enterprise-frontier-safeguards-platforms-onboard.md#mark-eligible)
- A decline of a user profile without EFS approval
- A change before you register the webhook endpoint or while it’s disabled
- A change whose last delivery retry fails
- A user profile’s deletion

## More on EFS for your customers



[Offer EFS to your customers](manage-claude-enterprise-frontier-safeguards-platforms.md)

How it works, and which path fits.



[Set up your organization](manage-claude-enterprise-frontier-safeguards-platforms-set-up.md)

Terms, bucket, and workspaces, once.



[Troubleshooting](manage-claude-enterprise-frontier-safeguards-platforms-troubleshooting.md)

Refused changes, missing controls, and error codes.

## More reference

[Workspace and platform rules](manage-claude-enterprise-frontier-safeguards-platforms-workspace-rules.md)

Credentials, Access Transparency, and other platforms.



[Bucket lookup and setup files](manage-claude-enterprise-frontier-safeguards-platforms-customer-bucket-setup-files.md)

Find buckets, reuse a linked workspace, and review the files.

[PreviousWorkspaces and platforms](manage-claude-enterprise-frontier-safeguards-platforms-workspace-rules.md)[NextBucket lookup and files](manage-claude-enterprise-frontier-safeguards-platforms-customer-bucket-setup-files.md)
