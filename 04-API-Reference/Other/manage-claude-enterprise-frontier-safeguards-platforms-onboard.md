---
title: "Onboard a customer to Enterprise Frontier Safeguards - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms-onboard"
category: "04-API-Reference/Other"
fetched_at: "2026-12-18T06:27:44Z"
tags: ["api", "enterprise"]
---

2.  [Enterprise Frontier Safeguards](manage-claude-enterprise-frontier-safeguards-overview.md)
3.  [For your customers (beta)](manage-claude-enterprise-frontier-safeguards-platforms.md)

# Onboard a customer to Enterprise Frontier Safeguards

Check that a customer is eligible, create and mark their user profile, wait for approval, and send their requests.

Onboarding asks Anthropic to approve a customer’s [user profile](manage-claude-enterprise-frontier-safeguards-platforms.md#how-it-works) for [Enterprise Frontier Safeguards (EFS)](manage-claude-enterprise-frontier-safeguards-platforms.md). Until that approval, Anthropic can refuse the customer’s requests in a workspace with EFS on.

If Anthropic told you that your customers apply directly, you don’t need the eligibility list or the matching script. Follow [Onboard a customer who applies to Anthropic](#customers-who-apply) in place of steps 1–3.

## Prerequisites

You need four things:

- **Setup:** Your organization is [set up to offer EFS](manage-claude-enterprise-frontier-safeguards-platforms-set-up.md).
- **Eligibility list:** The newest version of [Anthropic’s eligibility list](manage-claude-user-profiles-check-eligibility.md#download-with-the-api). Download each version once and store its ID. The requests are the same as for zero data retention (ZDR). You get access once you’re approved and have accepted the EFS terms.
- **Matching script:** The script and its instructions, from your Anthropic account team.
- **Credential:** A [credential for onboarding calls](manage-claude-enterprise-frontier-safeguards-platforms-workspace-rules.md#credentials) from the organization that carries your customers’ traffic, with the [Developer role or higher](manage-claude-user-profiles-attribute-requests.md#which-role-a-credential-needs).

## 1. Check that the customer is eligible

Only a customer who has a direct agreement with you can be eligible. Treat any other as a [customer without EFS](manage-claude-enterprise-frontier-safeguards-platforms-eligibility-rules.md#customers-without-efs).

If you have [criteria that Anthropic approved in writing](manage-claude-enterprise-frontier-safeguards-platforms-eligibility-rules.md#approved-criteria), apply them before the list.

Match the customer against the list on your own systems. Use the matching script, or apply the rules in its instructions with your own tools. The check doesn’t send Anthropic your customer list or any customer’s name.

For a customer with a direct agreement, the match has two outcomes:

- **On the list:** They’re eligible, so you can mark them. They have [nothing to complete with Anthropic](manage-claude-enterprise-frontier-safeguards-platforms-eligibility-rules.md#verify-with-anthropic).
- **Not on the list:** Ask your account team. Until Anthropic approves them, treat them as a [customer without EFS](manage-claude-enterprise-frontier-safeguards-platforms-eligibility-rules.md#customers-without-efs).

The list is confidential under your Agreement with Anthropic: use it only to check eligibility, and share it only with the people who need to see it within your organization to do that work.

## 2. Create and mark the user profile

Create a single user profile for each customer. Mark it as eligible, because being on the list doesn’t give EFS approval. If the customer serves Claude to their own customers, [use two user profiles](manage-claude-enterprise-frontier-safeguards-platforms-eligibility-rules.md#customers-who-serve-claude) instead.

Your mark covers only that customer, so don’t reuse the user profile for another one. A customer’s user profile shouldn’t change. If you need to change it, don’t change it more than once in any 30-day period.

By marking a customer, you tell Anthropic that you established their eligibility as the EFS terms require, and that you hold the required records. Anthropic might audit those records.

For a customer who [buys API access from you](manage-claude-user-profiles-attribute-requests.md#decide-who-gets-a-profile), create the user profile with the API, because the Claude Console can’t set `access_type`.

Claude ConsoleClaude Console

APIAPI

Claude Console

As an Organization Admin, follow **Add user profile** on the [User profiles](https://platform.claude.com/user-profiles) page, or open an existing user profile and turn on **EFS eligible**. If you matched an older list version, select it under **Eligibility list version**, because the newest is preselected.

If a control doesn’t appear, follow the [fixes for missing controls](manage-claude-enterprise-frontier-safeguards-platforms-troubleshooting.md#missing-controls).

API

If the customer has none, [create a user profile](manage-claude-user-profiles-attribute-requests.md#send-the-create-request). Then, [mark the user profile as eligible](manage-claude-user-profiles-check-eligibility.md#mark-each-eligible-end-customer) with the same request as for ZDR.

You can also [create and mark in one request](manage-claude-enterprise-frontier-safeguards-platforms-eligibility-rules.md#create-and-mark).

Store the user profile ID with your customer record.

## 3. Wait for Anthropic’s approval

Anthropic usually decides within seconds and can still decline a customer you marked. The Console shows **Pending** or **Rejected** but nothing for an approval. To see an approval, retrieve the user profile with `GET /v1/user_profiles/{id}` and read `programs.efs`:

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

profile = client.user_profiles.retrieve(profile_id)

print(profile.programs)
```

Then, act on `programs.efs.status`:

[TABLE]

If `programs.efs` is `None` or a feature stays `inactive`, follow the fixes for a [customer with no status](manage-claude-enterprise-frontier-safeguards-platforms-troubleshooting.md#no-status) or a [feature that stays inactive](manage-claude-enterprise-frontier-safeguards-platforms-troubleshooting.md#feature-stays-inactive).

If the customer holds their own key and bucket, [set up the customer’s bucket and key](manage-claude-enterprise-frontier-safeguards-platforms-customer-bucket-set-up.md) next.

## 4. Add the user profile ID to every request

Never send [protected health information](manage-claude-enterprise-frontier-safeguards-platforms-set-up.md#set-up-key-and-bucket) to a workspace with EFS on. For your first customer, [verify the setup](#test-your-setup) before you send real requests.

[Send the customer’s user profile ID](manage-claude-user-profiles-attribute-requests.md#attribute-each-request) in the `anthropic-user-profile-id` header, through the [workspace for that request](manage-claude-enterprise-frontier-safeguards-platforms-workspace-rules.md#choose-the-workspace):

| Request for | Send it through |
|----|----|
| A customer whose bucket you hold | The workspace with EFS on |
| A customer who holds their own bucket | The customer’s [linked workspace](manage-claude-enterprise-frontier-safeguards-platforms-customer-bucket-set-up.md#link-a-workspace) |
| A [customer who gets ZDR instead of EFS](manage-claude-enterprise-frontier-safeguards-platforms-eligibility-rules.md#customers-with-zdr) | The [workspace for ZDR traffic](manage-claude-user-profiles-check-eligibility.md#separate-eligible-traffic) |
| A [customer with neither EFS nor ZDR](manage-claude-enterprise-frontier-safeguards-platforms-eligibility-rules.md#customers-without-efs) | The workspace without EFS |
| Your own use | Your [internal organization](manage-claude-enterprise-frontier-safeguards-platforms-internal-organization.md), with no user profile ID |

For each response with a `msg_...` message ID, log that ID with the user profile ID. The log can help you trace [Safety Cases](manage-claude-enterprise-frontier-safeguards-platforms-manage-customers.md#your-customers-safety-cases) and [Access Transparency records](manage-claude-enterprise-frontier-safeguards-platforms-manage-customers.md#access-transparency) to a customer.

## Verify

If you hold the bucket, send test requests with the customer’s user profile ID through the workspace with EFS on. Anthropic attributes them to that customer, so use harmless test content.

The setup works when new objects appear under `slab/` or `safeguards-data/slab/` in your bucket. Wait 10 minutes after the first new object before you send real traffic. If none appear, follow the checks for an [Amazon S3 bucket](manage-claude-enterprise-frontier-safeguards-external-storage.md#how-long-changes-take) or a [Cloud Storage bucket](manage-claude-enterprise-frontier-safeguards-external-storage.md#confirm-that-objects-arrive).

Two cases use another check:

- **Another workspace already sends data to your bucket:** Follow the EFS setup guide’s [Check your setup](manage-claude-enterprise-frontier-safeguards-setup-console.md#check-your-setup) section.
- **The customer holds their own bucket:** Use the [check for a linked workspace](manage-claude-enterprise-frontier-safeguards-platforms-customer-bucket-set-up.md#check-the-result).

## Onboard a customer who applies to Anthropic

For [customers who apply to Anthropic](manage-claude-enterprise-frontier-safeguards-platforms-eligibility-rules.md#customers-who-apply), these steps replace steps 1–3. When you [set up your organization](manage-claude-enterprise-frontier-safeguards-platforms-set-up.md), accept the EFS terms, even if you accepted the ZDR terms.

For a [non-promptable offering](manage-claude-user-profiles-promptable-offerings.md), check [which customers you can serve with EFS](manage-claude-user-profiles-promptable-offerings-requirements.md#end-customers) before you send any links.

Until the last step, serve the customer as a [customer without EFS](manage-claude-enterprise-frontier-safeguards-platforms-eligibility-rules.md#customers-without-efs). These steps onboard one customer:

1.  If the customer has none, [create a user profile](manage-claude-user-profiles-attribute-requests.md#send-the-create-request) with `access_type` set to `application`. If they serve Claude to their own customers, [use two user profiles](manage-claude-enterprise-frontier-safeguards-platforms-eligibility-rules.md#customers-who-serve-claude).
2.  Send the customer [Apply from a vendor’s link](manage-claude-enterprise-frontier-safeguards-apply-from-a-link.md). Unless they tell you that they already linked the user profile for their internal use, [create an enrollment link](manage-claude-user-profiles-verification-portal.md#create-the-link) for it when they’re ready.
3.  On a schedule, [retrieve the user profile](#check-status) and check its `storage`, `cmek`, and `human_review_exemption` [feature statuses](manage-claude-enterprise-frontier-safeguards-platforms-status-fields-and-events.md#programs-field). All three become `active` after Anthropic approves the customer and the customer accepts the EFS terms in the Verification Portal. The response might not show a decline, so ask the customer where their application stands.
4.  [Set up the customer’s bucket and key](manage-claude-enterprise-frontier-safeguards-platforms-customer-bucket-set-up.md).
5.  Continue at [Add the user profile ID to every request](#name-the-customer).

Keep checking those three features. Use EFS for the customer only while they stay `active`. To end EFS, [move the traffic](manage-claude-enterprise-frontier-safeguards-platforms-offboard.md#move-off-efs).

## Reference

[Workspace and platform rules](manage-claude-enterprise-frontier-safeguards-platforms-workspace-rules.md)

Credentials, Access Transparency, and other platforms.



[Status fields and events](manage-claude-enterprise-frontier-safeguards-platforms-status-fields-and-events.md)

Status values, features, and the change event.

## Related topics



[Customer eligibility rules](manage-claude-enterprise-frontier-safeguards-platforms-eligibility-rules.md)

Approved criteria, marks, and customers without EFS.



[Manage customers](manage-claude-enterprise-frontier-safeguards-platforms-manage-customers.md)

Approvals, Safety Cases, and failures.



[Use a customer’s own bucket and key](manage-claude-enterprise-frontier-safeguards-platforms-customer-bucket.md)

When it fits, and what your customer can see.

[PreviousSet up your organization](manage-claude-enterprise-frontier-safeguards-platforms-set-up.md)[NextCustomer eligibility](manage-claude-enterprise-frontier-safeguards-platforms-eligibility-rules.md)
