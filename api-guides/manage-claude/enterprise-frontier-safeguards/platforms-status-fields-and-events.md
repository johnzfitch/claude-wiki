---
title: "Enterprise Frontier Safeguards status fields and events"
source_url: https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms-status-fields-and-events
description: "Look up a customer's status values, features, and status change events when you offer Enterprise Frontier Safeguards."
updated: 2026-12-18
---

# Enterprise Frontier Safeguards status fields and events

This page lists the [user profile](platforms.md#how-efs-for-your-customers-works) field and events that report your customers’ status in [Enterprise Frontier Safeguards (EFS)](platforms.md).

## The `programs.efs` field

A customer’s status is in `programs.efs` (csharp, go: `Programs.Efs`) when you retrieve their user profile with `GET /v1/user_profiles/{id}`. Listing user profiles returns that field as `null` (python, rust: `None`; ruby: `nil`; java: `Optional.empty()`).

(See `user_profile_efs_program` on `user_profiles` in [the API reference](../../../api-reference/user-profiles.md#user-profile-efs-program).)

For an approved user profile, `programs.efs` looks like this:

```json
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

The `status` field is `pending`, `active`, or `rejected`, as [Wait for Anthropic’s approval](platforms-onboard.md#3-wait-for-anthropics-approval) explains.

The `features` field says what the approval covers. Each feature’s `status` is `active` or `inactive`. These are the features and what each lets the customer’s traffic use:

* `data_retention_exemption`: Models that normally [require data retention](../api-and-data-retention.md#model-specific-data-retention-requirements)
* `cmek`: An [encryption key that you or the customer holds](customer-managed-keys.md)
* `storage`: A [bucket that you or the customer holds](customer-owned-storage.md)
* `human_review_exemption`: A workspace with [Anthropic Human Review turned off](human-review-and-access-transparency.md#turn-off-anthropic-human-review)

These rules apply to the field:

* For a customer you marked, all four features usually become `active` within seconds of approval, though it can take a few minutes.
* A feature can become `inactive` while `programs.efs.status` (csharp, go: `Programs.Efs.Status`) stays `active`.
* A status change doesn’t always update the user profile’s `updated_at` (java, php: `updatedAt`; csharp, go: `UpdatedAt`), so that field doesn’t show which customers to check again.
* The `programs.edc` field doesn’t apply. It reports [Enterprise Data Controls](human-review-and-access-transparency.md#human-review-and-access-transparency), which you can’t offer to your customers.

## Status change events

A `user_profile.program_status_updated` event says that a customer’s EFS status might have changed. Anthropic sends one, for example, when it approves or withdraws approval, when a feature becomes `inactive`, or after you [end EFS for a customer](platforms-offboard.md#remove-the-mark-and-keep-the-user-profile). To subscribe a webhook endpoint and act on each event, follow [Receive status change events](platforms-manage-customers.md#receive-status-change-events).

The event carries no status. Its `data.user_profile_id` names the customer’s user profile:

```json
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

You might get several events for one change, with different top-level `id` values, or an event with no visible change in `programs.efs` (csharp, go: `Programs.Efs`).

These changes send no event, so they need a [scheduled check](platforms-manage-customers.md#track-approval-status):

* A change to `pending` because you [mark a customer](platforms-onboard.md#2-create-and-mark-the-user-profile)
* A decline of a user profile without EFS approval
* A change before you register the webhook endpoint or while it’s disabled
* A change whose last delivery retry fails
* A user profile’s deletion

## More on EFS for your customers

- [Offer EFS to your customers](platforms.md): How it works, and which path fits.
- [Set up your organization](platforms-set-up.md): Terms, bucket, and workspaces, once.
- [Troubleshooting](platforms-troubleshooting.md): Refused changes, missing controls, and error codes.

## More reference

- [Workspace and platform rules](platforms-workspace-rules.md): Credentials, Access Transparency, and other platforms.
- [Bucket lookup and setup files](platforms-customer-bucket-setup-files.md): Find buckets, reuse a linked workspace, and review the files.
