---
title: "Manage customers on Enterprise Frontier Safeguards"
source_url: https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers
description: "Track approvals, review Safety Cases, trace access records, and respond when a customer's key or bucket fails."
updated: 2026-12-18
---

# Manage customers on Enterprise Frontier Safeguards

Anthropic can withdraw a customer’s approval for [Enterprise Frontier Safeguards (EFS)](platforms.md), then refuse their requests in a workspace with EFS on. Regular checks after you [onboard a customer](platforms-onboard.md) catch a change like that sooner than failed requests do.

## Track approval status

On a schedule, retrieve each customer’s [user profile](platforms.md#how-efs-for-your-customers-works) and read `programs.efs` (csharp, go: `Programs.Efs`), as in [Wait for Anthropic’s approval](platforms-onboard.md#3-wait-for-anthropics-approval). [Status change events](#receive-status-change-events) let you check sooner but don’t cover every change, so keep the schedule.

| What you read | What to do |
| --- | --- |
| `programs.efs.status` (csharp, go: `Programs.Efs.Status`) is `rejected` | [Move the customer’s traffic off EFS](platforms-offboard.md#move-a-customers-traffic-off-efs). |
| `programs.efs` (csharp, go: `Programs.Efs`) is `null` (python, rust: `None`; ruby: `nil`; java: `Optional.empty()`) after you removed the [eligibility mark](platforms-onboard.md#2-create-and-mark-the-user-profile) | This is expected. |
| `programs.efs` (csharp, go: `Programs.Efs`) is `null` (python, rust: `None`; ruby: `nil`; java: `Optional.empty()`), and you didn’t remove the mark | Follow [A customer has no status](platforms-troubleshooting.md#a-customer-has-no-status). |
| A [feature you rely on](platforms-status-fields-and-events.md#the-programsefs-field) is `inactive` | If you didn’t remove the mark, ask your Anthropic account team. |

For a customer who gets zero data retention (ZDR) instead of EFS, follow the [rules for stopping ZDR](platforms-eligibility-rules.md#customers-who-get-zdr-instead-of-efs) in place of the `rejected` and `inactive` rows.

### Receive status change events

Organization webhooks are available only on Claude Platform, and an organization approved to offer EFS usually doesn’t need to request access to them. These steps get you an event when a customer’s status might have changed:

**1. Subscribe to the event**

Subscribe an organization webhook endpoint to **Program status updated** in the Claude Console, or list `user_profile.program_status_updated` in `enabled_events` (java, php: `enabledEvents`; csharp, go: `EnabledEvents`) with the API. For registering an endpoint, verifying signatures, and handling duplicate events, follow [Organization webhooks](../organization-webhooks.md).

**2. Handle each event**

On each event, retrieve the user profile that `data.user_profile_id` names, and act on its `programs.efs` (csharp, go: `Programs.Efs`) as in [Track approval status](#track-approval-status). That status can be newer than the event. A 404 error on that request means the user profile was deleted.

The [status change event reference](platforms-status-fields-and-events.md#status-change-events) lists the event’s fields and the changes it doesn’t report. If registering an endpoint returns a 403 or 404 error, follow the [webhook registration fixes](platforms-troubleshooting.md#registering-a-webhook-endpoint-returns-a-403-or-404-error).

## Use the newest eligibility list

[Check for a new version](../user-profiles/check-eligibility.md#when-theres-a-new-version) of the [eligibility list](platforms-onboard.md#1-check-that-the-customer-is-eligible), and use it for customers you haven’t marked yet.

A customer who was eligible when you first served them with EFS stays eligible, even if they come off the list, unless Anthropic tells you otherwise.

## Review your customers’ Safety Cases

When you [hold a customer’s bucket](platforms.md#who-holds-the-key-and-bucket), your team follows [Review Safety Cases](flagged-cases.md). To narrow your [poll for Safety Cases](safety-cases-api.md#poll-for-safety-cases) to that customer, add their user profile ID as the `user_profile_id` (java: `userProfileId`; php: `userProfileID`; csharp, go: `UserProfileID`) query parameter. The filter can miss a Safety Case. To check, list without it and match `transcripts[].user_profile_id` (java: `transcripts[].userProfileId`; php: `transcripts[].userProfileID`; csharp, go: `Transcripts[].UserProfileID`).

To find a message’s customer, look up the message ID in your [log of message IDs](platforms-onboard.md#4-add-the-user-profile-id-to-every-request).

> [!WARNING]
> A Safety Case that names one customer’s user profile can list other customers’ messages too. Before you show it to that customer, keep only the messages you sent with their user profile.

A customer who holds their own bucket reviews their own Safety Cases, and you can’t respond to those. You’re still your customers’ contact for Safety Cases, and the [Enterprise Frontier Safeguards FAQ](faq.md) doesn’t cover a company that gets EFS through you.

## Trace an Access Transparency record to a customer

Access Transparency records go to your [Compliance API Activity Feed](../compliance-activity-feed.md), not directly to your customers. [Check Access Transparency](human-review-and-access-transparency.md#check-access-transparency) there.

To find a record’s customer, read its `user_profile_id`. If it has none, match its `resource_details.id`, the message ID, against your log. A record with neither field doesn’t name a customer.

On Claude Platform, there is currently no [Access Transparency](../access-transparency.md) record for safety data in a bucket, so your customers’ [Sealed Safety Data](customer-owned-storage.md#whats-stored-and-where) has none.

## Tell a customer when their key or bucket fails

When a key is revoked or disabled, or a bucket fails its [daily check](external-storage-manage.md#bucket-statuses), Anthropic usually emails your organization, not your customer. Tell a customer who holds that key or bucket, so they can fix the failure in their cloud account. Don’t count on the email alone. Ask customers with their own bucket to check that new objects keep arriving.

On Claude Platform, you can also subscribe to [encryption key events](../organization-webhooks.md#encryption-key-events) and [customer-owned storage events](../organization-webhooks.md#customer-owned-storage-events). Recovery works as for any [failed key](customer-managed-keys.md#if-your-key-stops-working) or [failed bucket](external-storage-manage.md#if-your-bucket-stops-working).

## Reference

- [Status fields and events](platforms-status-fields-and-events.md): Status values, features, and the change event.
- [Bucket lookup and setup files](platforms-customer-bucket-setup-files.md): Find buckets, reuse a linked workspace, and review the files.

## Related topics

- [End EFS for a customer](platforms-offboard.md): Move traffic, remove the mark, or delete the user profile.
- [Troubleshooting](platforms-troubleshooting.md): Refused changes, missing controls, and error codes.
