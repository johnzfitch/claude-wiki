---
title: "Customer eligibility rules for Enterprise Frontier Safeguards"
source_url: https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms-eligibility-rules
description: "How written criteria and your mark work, and how to serve customers who don't get Enterprise Frontier Safeguards."
updated: 2026-12-18
---

# Customer eligibility rules for Enterprise Frontier Safeguards

Not every customer can get [Enterprise Frontier Safeguards (EFS)](platforms.md) through you. When you [onboard a customer](platforms-onboard.md), these rules set how you establish their eligibility and how you serve them without EFS.

## Criteria that Anthropic approved in writing

If Anthropic approved your eligibility criteria in writing, apply them to the customer first. Record the criteria, the date, and the result. If the customer meets them and has a [direct agreement with you](platforms-onboard.md#1-check-that-the-customer-is-eligible), [mark the customer as eligible](platforms-onboard.md#2-create-and-mark-the-user-profile) without the list. If they don’t meet the criteria, also check Anthropic’s [eligibility list](platforms-onboard.md#1-check-that-the-customer-is-eligible).

## Your mark and verification links

For a customer you marked, Anthropic accepts your mark in place of its own verification. On Claude Platform, you don’t create or send that customer a verification link for EFS. You also don’t need the [Verification Portal](https://portal.anthropic.com) link that the Claude Console might display when you add or mark a user profile.

## Customers who apply to Anthropic

If Anthropic told you that your customers apply directly, you don’t get the eligibility list or mark customers. On this path, each customer must hold their own bucket and key. Each customer also reviews their own Safety Cases.

For the steps, see [Onboard a customer who applies to Anthropic](platforms-onboard.md#onboard-a-customer-who-applies-to-anthropic).

## One request that creates and marks

To create and mark a [user profile](platforms.md#how-efs-for-your-customers-works) at once, add two things to the [create request](../user-profiles/attribute-requests.md#send-the-create-request):

* The `platform-efs-attestation-2026-11-05` beta
* The `policy_attestations` (java, php: `policyAttestations`; csharp, go: `PolicyAttestations`) from [Mark each eligible end customer](../user-profiles/check-eligibility.md#mark-each-eligible-end-customer)

Both are the same for EFS as for zero data retention (ZDR). In the SDK and the CLI, call the beta create method and pass the beta.

## Customers without EFS

For a customer who isn’t eligible or gets neither EFS nor ZDR from you, create a user profile if they have none, but don’t mark it. Their requests carry its ID and go through the [workspace without EFS](platforms-set-up.md#5-optional-create-a-workspace-for-customers-without-efs).

> [!WARNING]
> If [Access Transparency](../access-transparency.md) is on for the workspace without EFS or your whole organization, Anthropic can refuse these requests, because the user profile isn’t approved. Before you send them, ask your Anthropic account team how to serve these customers.

Never use the workspace with EFS on, because EFS applies to every request there and your bucket holds its safety data. For a customer who’s already on EFS, follow [Move a customer’s traffic off EFS](platforms-offboard.md#move-a-customers-traffic-off-efs).

## Customers who get ZDR instead of EFS

ZDR uses the same mark as EFS, but it has its own terms and workspace. To set them up and mark an eligible customer, follow [Check which end customers are eligible](../user-profiles/check-eligibility.md). If your customers apply to Anthropic directly, follow [Let end customers apply for zero data retention](../user-profiles/end-customer-applications.md) instead.

Anthropic can decline or withdraw ZDR for a customer you marked, and the workspace for ZDR traffic might still serve them with no error. Because the mark is shared, their status is in `programs.efs.status` (csharp, go: `Programs.Efs.Status`). [Track the status on a schedule](platforms-manage-customers.md#track-approval-status), and act on these results:

| Status | What to do |
| --- | --- |
| `rejected` | Stop ZDR, [remove their mark](../user-profiles/check-eligibility.md#if-you-need-to-remove-a-mark), and treat them as a [customer without EFS](#customers-without-efs). |
| `active`, but the [`data_retention_exemption` feature](platforms-status-fields-and-events.md#the-programsefs-field) stays `inactive` for more than a few minutes | Stop ZDR.<br>Keep the mark, because removing it ends their EFS approval. |
| `pending` after it was `active` | Stop ZDR. |

To stop ZDR, move their requests for models under your ZDR terms to [30-day retention](../user-profiles/check-eligibility.md#separate-eligible-traffic). The status doesn’t show every refusal, so do the same whenever Anthropic tells you to.

## Customers who serve Claude to their own customers

If a customer serves Claude to their own customers, the [onboarding steps](platforms-onboard.md) can give EFS only to that customer’s internal use. If they’re eligible and want it, have them tell you which requests are internal. To ask about EFS for their own customers, contact your Anthropic account team.

Use two user profiles for this customer, and record which is which:

* **Internal use:** Send these requests through a workspace with EFS on, with a user profile that the onboarding steps set up for this use only.
* **Their own customers:** Send these requests through the workspace without EFS, with the other user profile. Treat those customers together as one [customer without EFS](#customers-without-efs).

## Reference

- [Workspace and platform rules](platforms-workspace-rules.md): Credentials, Access Transparency, and other platforms.
- [Status fields and events](platforms-status-fields-and-events.md): Status values, features, and the change event.

## Related topics

- [Onboard a customer](platforms-onboard.md): Get a customer’s user profile approved.
- [End EFS for a customer](platforms-offboard.md): Move traffic, remove the mark, or delete the user profile.
