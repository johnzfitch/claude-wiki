---
title: "Manage customers on Enterprise Frontier Safeguards - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms-manage-customers"
category: "04-API-Reference/Other"
fetched_at: "2026-12-18T06:26:53Z"
tags: ["api", "enterprise"]
---

2.  [Enterprise Frontier Safeguards](manage-claude-enterprise-frontier-safeguards-overview.md)
3.  [For your customers (beta)](manage-claude-enterprise-frontier-safeguards-platforms.md)

# Manage customers on Enterprise Frontier Safeguards

Track approvals, review Safety Cases, trace access records, and respond when a customer’s key or bucket fails.

Anthropic can withdraw a customer’s approval for [Enterprise Frontier Safeguards (EFS)](manage-claude-enterprise-frontier-safeguards-platforms.md), then refuse their requests in a workspace with EFS on. Regular checks after you [onboard a customer](manage-claude-enterprise-frontier-safeguards-platforms-onboard.md) catch a change like that sooner than failed requests do.

## Track approval status

On a schedule, retrieve each customer’s [user profile](manage-claude-enterprise-frontier-safeguards-platforms.md#how-it-works) and read `programs.efs`, as in [Wait for Anthropic’s approval](manage-claude-enterprise-frontier-safeguards-platforms-onboard.md#check-status). [Status change events](#receive-status-change-events) let you check sooner but don’t cover every change, so keep the schedule.

| What you read | What to do |
|----|----|
| `programs.efs.status` is `rejected` | [Move the customer’s traffic off EFS](manage-claude-enterprise-frontier-safeguards-platforms-offboard.md#move-off-efs). |
| `programs.efs` is `None` after you removed the [eligibility mark](manage-claude-enterprise-frontier-safeguards-platforms-onboard.md#mark-eligible) | This is expected. |
| `programs.efs` is `None`, and you didn’t remove the mark | Follow [A customer has no status](manage-claude-enterprise-frontier-safeguards-platforms-troubleshooting.md#no-status). |
| A [feature you rely on](manage-claude-enterprise-frontier-safeguards-platforms-status-fields-and-events.md#programs-field) is `inactive` | If you didn’t remove the mark, ask your Anthropic account team. |

For a customer who gets zero data retention (ZDR) instead of EFS, follow the [rules for stopping ZDR](manage-claude-enterprise-frontier-safeguards-platforms-eligibility-rules.md#customers-with-zdr) in place of the `rejected` and `inactive` rows.

### Receive status change events

Organization webhooks are available only on Claude Platform, and an organization approved to offer EFS usually doesn’t need to request access to them. These steps get you an event when a customer’s status might have changed:

1.  1

    ### Subscribe to the event

    Subscribe an organization webhook endpoint to **Program status updated** in the Claude Console, or list `user_profile.program_status_updated` in `enabled_events` with the API. For registering an endpoint, verifying signatures, and handling duplicate events, follow [Organization webhooks](manage-claude-organization-webhooks.md).

2.  2

    ### Handle each event

    On each event, retrieve the user profile that `data.user_profile_id` names, and act on its `programs.efs` as in [Track approval status](#respond-to-status-changes). That status can be newer than the event. A 404 error on that request means the user profile was deleted.

The [status change event reference](manage-claude-enterprise-frontier-safeguards-platforms-status-fields-and-events.md#status-change-events) lists the event’s fields and the changes it doesn’t report. If registering an endpoint returns a 403 or 404 error, follow the [webhook registration fixes](manage-claude-enterprise-frontier-safeguards-platforms-troubleshooting.md#webhook-errors).

## Use the newest eligibility list

[Check for a new version](manage-claude-user-profiles-check-eligibility.md#when-theres-a-new-version) of the [eligibility list](manage-claude-enterprise-frontier-safeguards-platforms-onboard.md#check-eligibility), and use it for customers you haven’t marked yet.

A customer who was eligible when you first served them with EFS stays eligible, even if they come off the list, unless Anthropic tells you otherwise.

## Review your customers’ Safety Cases

When you [hold a customer’s bucket](manage-claude-enterprise-frontier-safeguards-platforms.md#choose-who-holds-keys-and-buckets), your team follows [Review Safety Cases](manage-claude-enterprise-frontier-safeguards-flagged-cases.md). To narrow your [poll for Safety Cases](manage-claude-enterprise-frontier-safeguards-safety-cases-api.md#poll) to that customer, add their user profile ID as the `user_profile_id` query parameter. The filter can miss a Safety Case. To check, list without it and match `transcripts[].user_profile_id`.

To find a message’s customer, look up the message ID in your [log of message IDs](manage-claude-enterprise-frontier-safeguards-platforms-onboard.md#name-the-customer).



A Safety Case that names one customer’s user profile can list other customers’ messages too. Before you show it to that customer, keep only the messages you sent with their user profile.

A customer who holds their own bucket reviews their own Safety Cases, and you can’t respond to those. You’re still your customers’ contact for Safety Cases, and the [Enterprise Frontier Safeguards FAQ](manage-claude-enterprise-frontier-safeguards-faq.md) doesn’t cover a company that gets EFS through you.

## Trace an Access Transparency record to a customer

Access Transparency records go to your [Compliance API Activity Feed](manage-claude-compliance-activity-feed.md), not directly to your customers. [Check Access Transparency](manage-claude-enterprise-frontier-safeguards-human-review-and-access-transparency.md#check-access-transparency) there.

To find a record’s customer, read its `user_profile_id`. If it has none, match its `resource_details.id`, the message ID, against your log. A record with neither field doesn’t name a customer.

On Claude Platform, there is currently no [Access Transparency](manage-claude-access-transparency.md) record for safety data in a bucket, so your customers’ [Sealed Safety Data](manage-claude-enterprise-frontier-safeguards-customer-owned-storage.md#what-is-stored) has none.

## Tell a customer when their key or bucket fails

When a key is revoked or disabled, or a bucket fails its [daily check](manage-claude-enterprise-frontier-safeguards-external-storage-manage.md#bucket-health), Anthropic usually emails your organization, not your customer. Tell a customer who holds that key or bucket, so they can fix the failure in their cloud account. Don’t count on the email alone. Ask customers with their own bucket to check that new objects keep arriving.

On Claude Platform, you can also subscribe to [encryption key events](manage-claude-organization-webhooks.md#encryption-key-events) and [customer-owned storage events](manage-claude-organization-webhooks.md#customer-owned-storage-events). Recovery works as for any [failed key](manage-claude-enterprise-frontier-safeguards-customer-managed-keys.md#if-your-key-stops-working) or [failed bucket](manage-claude-enterprise-frontier-safeguards-external-storage-manage.md#if-your-bucket-stops-working).

## Reference



[Status fields and events](manage-claude-enterprise-frontier-safeguards-platforms-status-fields-and-events.md)

Status values, features, and the change event.



[Bucket lookup and setup files](manage-claude-enterprise-frontier-safeguards-platforms-customer-bucket-setup-files.md)

Find buckets, reuse a linked workspace, and review the files.

## Related topics



[End EFS for a customer](manage-claude-enterprise-frontier-safeguards-platforms-offboard.md)

Move traffic, remove the mark, or delete the user profile.



[Troubleshooting](manage-claude-enterprise-frontier-safeguards-platforms-troubleshooting.md)

Refused changes, missing controls, and error codes.

[PreviousWhole-application profile](manage-claude-enterprise-frontier-safeguards-platforms-whole-application.md)[NextEnd EFS for a customer](manage-claude-enterprise-frontier-safeguards-platforms-offboard.md)
