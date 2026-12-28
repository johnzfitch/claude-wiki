---
title: "Set up your organization to offer Enterprise Frontier Safeguards"
source_url: https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms-set-up
description: "Accept the terms, connect your bucket, and create the workspaces that carry your customers' traffic. You do this once."
updated: 2026-12-18
---

# Set up your organization to offer Enterprise Frontier Safeguards

These steps prepare your organization to [offer Enterprise Frontier Safeguards (EFS) to your customers](platforms.md) on Claude Platform. Some settings can’t be undone, so the order matters.

On Amazon Bedrock, follow [Offer Enterprise Frontier Safeguards on Amazon Bedrock](platforms-amazon-bedrock.md) instead. For other platforms, start from [EFS availability](platforms.md#availability).

## Prerequisites

As an Organization Admin, do every step in the organization that carries your customers’ traffic. You need:

* **Approval:** Anthropic approved your company to [offer EFS](platforms.md#who-can-offer-efs). Not every approved company can offer it for a [promptable offering](platforms.md#can-end-users-send-open-ended-prompts-and-get-open-ended-output).
* **Your path:** You [chose a path](platforms.md#choose-your-path), because steps 3 and 4 depend on who holds the key and bucket.

**Admin API:** Steps 3 and 4 follow the [Admin API steps for customer-owned storage](external-storage.md). Use a credential from [Authenticate your requests](external-storage.md#authenticate-your-requests), not the one for [onboarding calls](platforms-workspace-rules.md#credentials-for-onboarding-calls).

## 1. Accept the EFS terms

Before you accept, read [what getting access to EFS changes](setup-console.md#what-getting-access-changes) and [what can block EFS for your internal organization](platforms-internal-organization.md#what-can-block-efs-for-your-internal-organization). If your customers’ traffic includes protected health information (PHI), first plan to [split traffic with PHI](platforms-workspace-rules.md#traffic-that-includes-phi).

If your company has both a Business Associate Agreement (BAA) with Anthropic and Legacy Zero Data Retention (ZDR), [use EFS in a new organization](setup-console.md#if-your-company-has-or-needs-a-baa). Don’t confirm that your current organization is free of PHI, either in the Verification Portal or through your account team.

Keep your customers’ traffic in one organization and your own internal use of Claude in another. Separate workspaces in one organization aren’t enough.

In the [Verification Portal](https://portal.anthropic.com), these choices are hard or impossible to reverse:

* **Customer use:** The **Enterprise Frontier Safeguards** card under **Programs** should mention your customers. If it doesn’t, choose **Customer use** when the portal asks, before you accept. You can’t [switch back from Customer use](setup-console.md#accept-the-terms) yourself. If that choice isn’t offered, stop and [ask your account team](platforms.md#who-can-offer-efs).
* **Internal organization:** The card’s setup steps can [create or link your internal organization](platforms-internal-organization.md#1-create-or-link-your-internal-organization), and that link can’t be undone.
* **PHI:** Confirming that an organization doesn’t process protected health information (PHI) [rules out HIPAA readiness](setup-console.md#keep-phi-out-of-efs) for it. An organization that processes PHI doesn’t get EFS. If the portal creates or links another organization for customer use, do the remaining steps in that one. If yours processes PHI and the portal offers no other, stop and ask your account team.

If you haven’t yet, accept the current terms on the portal’s **Enterprise Frontier Safeguards** card. They cover your own use of EFS and your customers’ use. Any other terms card is for separate terms. Follow the EFS card’s setup steps until they send you to the Claude Console.

## 2. Check your access

In the Claude Console, select the organization that carries your customers’ traffic. On the [Programs](https://platform.claude.com/settings/programs) page, look for a **Configure** button on **Enterprise Frontier Safeguards**. The button means that the organization has access to EFS. If it’s missing, reload the page after a few minutes.

[Customer-managed keys](customer-managed-keys.md) are optional, and access to them can take a day longer. To use your key or a customer’s, select **Organization** on the [Data retention](https://platform.claude.com/data-controls/retention) page. Wait for **Encryption keys** to appear there before you register the key or create the workspace.

Before you continue, check these cases:

| Case | What to do |
| --- | --- |
| **Configure** is still missing. | Check the [cases that need another step](setup-console.md#accept-the-terms). |
| The organization has or once had EFS only for your own use. | Have your Anthropic account team confirm that you can offer EFS to your customers.<br>Without an account team, contact the [Anthropic sales team](../../../product/contact-sales.md). |
| You want to use a key, and **Encryption keys** is still missing after a day. | Ask your account team or [contact support](../../../help/account/get-support.md). |

## 3. Connect your bucket

Skip steps 3 and 4 if all your customers [hold their own key and bucket](platforms-customer-bucket.md).

Use a bucket that can receive [Transcripts and Safety Cases](external-storage.md#transcripts-and-safety-cases-in-your-bucket). Transcripts are readable copies of prompts and responses. Without such a bucket, you get no Safety Cases for requests that carry a user profile ID.

**Claude Console:** With **Organization** selected at the top of the Console’s [Data retention](https://platform.claude.com/data-controls/retention) page, follow **Connect storage** under **Storage destinations** with your cloud team. [Set up customer-owned storage](external-storage.md) covers the part in your cloud account. [Create and register your customer-managed key](customer-managed-keys.md) if you use one.

> **Admin API:**
>
> [Set up customer-owned storage](external-storage.md) covers the part in your cloud account. In the Admin API steps, use these settings:
>
> * **[Register the bucket](external-storage.md#register-your-bucket):** Send no user profile ID.
> * **[Create and validate your key](../cmek-admin-api.md#create-validate-and-attach-the-key):** If you use one, stop before the attach step.

## 4. Create the workspace that has EFS on

Turning on EFS for a new or existing workspace turns off Anthropic Human Review, an Anthropic team’s review of what safety monitoring finds. It also has these effects:

| Area | Effect |
| --- | --- |
| Batches and agents | With [Human Review off](human-review-and-access-transparency.md#turn-off-anthropic-human-review), the workspace refuses some features, such as new message batches and Claude Managed Agents sessions.<br>Existing sessions stop accepting new messages. |
| Access Transparency | [Access Transparency turns on](platforms-workspace-rules.md#when-and-where-access-transparency-turns-on) permanently for the workspace.<br>It records when Anthropic personnel access [covered data](../access-transparency.md#what-access-transparency-covers). It might record nothing for up to 2 hours after it turns on. |
| Claude Code data sharing | Turning off Human Review ends Claude Code data sharing in the [Development Partner Program](../../../claude-code/data-usage.md#development-partner-program) for your whole organization. |
| Bucket and key | After you attach your bucket, no other Anthropic organization can use it for customer-owned storage.<br>Attaching a customer-managed key is permanent. |

### Create the workspace

> [!WARNING]
> EFS is not a [HIPAA-eligible service](../api-and-data-retention.md#hipaa-readiness) and is not covered under your Business Associate Agreement (BAA). Do not send protected health information (PHI) to a workspace that uses EFS.

This rule includes PHI that you send on behalf of your customers. [Plan your setup](setup-console.md#plan-your-setup) says where to run workloads with PHI.

To use a workspace that already exists, follow [Existing workspaces and Legacy ZDR](platforms-workspace-rules.md#existing-workspaces-and-legacy-zdr) instead. If it carries traffic, some requests can stay uncovered by Access Transparency for as long as they’re kept.

> **Claude Console:**
>
> Follow **Create workspace** on the [Workspaces](https://platform.claude.com/settings/workspaces) page. Select **Enterprise Frontier Safeguards**, your bucket for [both storage settings](customer-owned-storage.md#the-two-storage-settings), and your key if you use one.
>
> If the page asks a question about your end users, answer it with the test in [Promptable and non-promptable offerings](../user-profiles/promptable-offerings.md#classify-an-offering). If you answer **No**, pick a [user profile for your whole application](platforms-whole-application.md) or let setup create one, which sends Anthropic your answer.

> **Admin API:**
>
> The Claude Console can request approval of a [user profile for your whole application](platforms-whole-application.md). If you need that approval, [create the workspace in the Console](#create-the-workspace).
>
> Otherwise, [create the workspace with the Admin API](external-storage.md#create-a-workspace-with-your-bucket-already-attached) and set both `safeguards_storage` (java, php: `safeguardsStorage`; csharp, go: `SafeguardsStorage`) and `transcripts_storage` (java, php: `transcriptsStorage`; csharp, go: `TranscriptsStorage`) to your bucket. If you use a key, also set `external_key_id` (java: `externalKeyId`; php: `externalKeyID`; csharp, go: `ExternalKeyID`). If the request returns `baa_confirmation_required`, [create the workspace in the Claude Console](#create-the-workspace) instead.
>
> If the two storage fields name different buckets, Transcripts and Safety Cases might not arrive, so [use the same bucket](external-storage.md#send-transcripts-and-safety-cases-to-a-bucket).

## 5. Optional: Create a workspace for customers without EFS

Before you serve a customer who [isn’t eligible for EFS](platforms.md#which-customers-can-get-efs), create a separate workspace with EFS off and [Human Review](human-review-and-access-transparency.md) on. There, models that [require 30-day data retention](../api-and-data-retention.md#model-specific-data-retention-requirements) need the **Anthropic managed** card, the Console’s option for storage that Anthropic runs.

## Verify

In the workspace’s side panel on the [Workspaces](https://platform.claude.com/settings/workspaces) page, check that **Case review by** reads **My organization** or **My organization (approved user profiles only)**.

Before you send real traffic, [confirm that the bucket change took effect](external-storage.md#confirm-that-the-change-took-effect). Until then, Sealed Safety Data might go to Anthropic-managed storage.

Send [test requests](platforms-onboard.md#verify) only after Anthropic approves your first user profile. To get that approval, [onboard your first customer](platforms-onboard.md) or [use one user profile for your whole application](platforms-whole-application.md).

## More on EFS for your customers

- [Offer EFS to your customers](platforms.md): How it works, and which path fits.
- [Troubleshooting](platforms-troubleshooting.md): Refused changes, missing controls, and error codes.

## Reference

- [Workspace and platform rules](platforms-workspace-rules.md): Credentials, Access Transparency, and other platforms.
- [Status fields and events](platforms-status-fields-and-events.md): Status values, features, and the change event.
