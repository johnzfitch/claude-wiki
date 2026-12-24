---
title: "Set up your organization to offer Enterprise Frontier Safeguards - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms-set-up"
category: "04-API-Reference/Other"
fetched_at: "2026-12-18T06:26:57Z"
tags: ["api", "enterprise"]
---

2.  [Enterprise Frontier Safeguards](manage-claude-enterprise-frontier-safeguards-overview.md)
3.  [For your customers (beta)](manage-claude-enterprise-frontier-safeguards-platforms.md)

# Set up your organization to offer Enterprise Frontier Safeguards

Accept the terms, connect your bucket, and create the workspaces that carry your customers’ traffic. You do this once.

Configuration method

Claude ConsoleAdmin API

These steps prepare your organization to [offer Enterprise Frontier Safeguards (EFS) to your customers](manage-claude-enterprise-frontier-safeguards-platforms.md) on Claude Platform. Some settings can’t be undone, so the order matters.

On Amazon Bedrock, follow [Offer Enterprise Frontier Safeguards on Amazon Bedrock](manage-claude-enterprise-frontier-safeguards-platforms-amazon-bedrock.md) instead. For other platforms, start from [EFS availability](manage-claude-enterprise-frontier-safeguards-platforms.md#availability).

## Prerequisites

As an Organization Admin, do every step in the organization that carries your customers’ traffic. You need:

- **Approval:** Anthropic approved your company to [offer EFS](manage-claude-enterprise-frontier-safeguards-platforms.md#become-a-platform-provider).
- **Your path:** You [chose a path](manage-claude-enterprise-frontier-safeguards-platforms.md#choose-your-path), because steps 3 and 4 depend on who holds the key and bucket.

Steps 3 and 4 follow the [Admin API steps for customer-owned storage](manage-claude-enterprise-frontier-safeguards-external-storage.md). Use a credential from [Authenticate your requests](manage-claude-enterprise-frontier-safeguards-external-storage.md#api-authenticate), not the one for [onboarding calls](manage-claude-enterprise-frontier-safeguards-platforms-workspace-rules.md#credentials).

## 1. Accept the EFS terms

Before you accept, read [what getting access to EFS changes](manage-claude-enterprise-frontier-safeguards-setup-console.md#what-getting-access-changes) and [what can block EFS for your internal organization](manage-claude-enterprise-frontier-safeguards-platforms-internal-organization.md#what-can-block-efs-for-the-internal-organization). If your customers’ traffic includes protected health information (PHI), first plan to [split traffic with PHI](manage-claude-enterprise-frontier-safeguards-platforms-workspace-rules.md#traffic-with-phi).

If your company has both a Business Associate Agreement (BAA) with Anthropic and Legacy Zero Data Retention (ZDR), [use EFS in a new organization](manage-claude-enterprise-frontier-safeguards-setup-console.md#baa). Don’t confirm that your current organization is free of PHI, either in the Verification Portal or through your account team.

Keep your customers’ traffic in one organization and your own internal use of Claude in another. Separate workspaces in one organization aren’t enough.

In the [Verification Portal](https://portal.anthropic.com), these choices are hard or impossible to reverse:

- **Customer use:** The **Enterprise Frontier Safeguards** card under **Programs** should mention your customers. If it doesn’t, choose **Customer use** when the portal asks, before you accept. You can’t [switch back from Customer use](manage-claude-enterprise-frontier-safeguards-setup-console.md#accept-the-terms-steps) yourself. If that choice isn’t offered, stop and [ask your account team](manage-claude-enterprise-frontier-safeguards-platforms.md#become-a-platform-provider).
- **Internal organization:** The card’s setup steps can [create or link your internal organization](manage-claude-enterprise-frontier-safeguards-platforms-internal-organization.md#create-or-link-the-internal-organization), and that link can’t be undone.
- **PHI:** Confirming that an organization doesn’t process protected health information (PHI) [rules out HIPAA readiness](manage-claude-enterprise-frontier-safeguards-setup-console.md#phi) for it. An organization that processes PHI doesn’t get EFS. If the portal creates or links another organization for customer use, do the remaining steps in that one. If yours processes PHI and the portal offers no other, stop and ask your account team.

Accepting the card’s current terms covers your own use of EFS and your customers’ use. Any other terms card is for separate terms. Follow the card’s setup steps, but stop before **Configure in the Claude Console** until your account team confirms [Anthropic’s setup](#anthropic-setup).

## 2. Wait for Anthropic’s setup

During the beta, wait for Anthropic to set up your organization. Anthropic Human Review is an Anthropic team’s review of what safety monitoring finds. Access Transparency records when Anthropic personnel access covered data.



Until Anthropic confirms the setup, no Organization Admin should register a bucket, attach a key, turn on EFS, or turn off [Anthropic Human Review](manage-claude-enterprise-frontier-safeguards-human-review-and-access-transparency.md#turn-off-anthropic-human-review). Each can turn on [Access Transparency](manage-claude-access-transparency.md) permanently for your whole organization.

Ask your Anthropic account team to confirm each setup you need:

- Turning on EFS, which turns off Human Review
- [Customer-managed keys](manage-claude-enterprise-frontier-safeguards-customer-managed-keys.md), yours or a customer’s, which can take a day longer

If the **Enterprise Frontier Safeguards** card on the Claude Console’s [Programs](https://platform.claude.com/settings/programs) page shows **Approval pending**, contact your account team.

## 3. Connect your bucket

Skip steps 3 and 4 if all your customers [hold their own key and bucket](manage-claude-enterprise-frontier-safeguards-platforms-customer-bucket.md).

Use a bucket that can receive [Transcripts and Safety Cases](manage-claude-enterprise-frontier-safeguards-external-storage.md#case-and-transcript-bucket). Transcripts are readable copies of prompts and responses. Without such a bucket, you get no Safety Cases for requests that carry a user profile ID.

With **Organization** selected at the top of the Console’s [Data retention](platform-claude-com-playground.md) page, follow **Connect storage** under **Storage destinations** with your cloud team. [Set up customer-owned storage](manage-claude-enterprise-frontier-safeguards-external-storage.md) covers the part in your cloud account. [Create and register your customer-managed key](manage-claude-enterprise-frontier-safeguards-customer-managed-keys.md) if you use one.

[Set up customer-owned storage](manage-claude-enterprise-frontier-safeguards-external-storage.md) covers the part in your cloud account. In the Admin API steps, use these settings:

- **[Register the bucket](manage-claude-enterprise-frontier-safeguards-external-storage.md#api-register):** Send no user profile ID.
- **[Create and validate your key](manage-claude-cmek-admin-api.md#create-validate-attach):** If you use one, stop before the attach step.

## 4. Create the workspace that has EFS on

Creating this workspace with EFS on turns Human Review off and has these effects:

[TABLE]

### Create the workspace



EFS is not a [HIPAA-eligible service](manage-claude-api-and-data-retention.md#hipaa-readiness) and is not covered under your Business Associate Agreement (BAA). Do not send protected health information (PHI) to a workspace that uses EFS.

This rule includes PHI that you send on behalf of your customers. [Plan your setup](manage-claude-enterprise-frontier-safeguards-setup-console.md#plan-your-setup) says where to run workloads with PHI.

To use a workspace that already exists, follow [Existing workspaces and Legacy ZDR](manage-claude-enterprise-frontier-safeguards-platforms-workspace-rules.md#existing-workspaces) instead. If it carries traffic, some requests can stay uncovered by Access Transparency for as long as they’re kept.

Follow **Create workspace** on the [Workspaces](platform-claude-com-settings-users.md) page. Select **Enterprise Frontier Safeguards**, your bucket for [both storage settings](manage-claude-enterprise-frontier-safeguards-customer-owned-storage.md#the-two-storage-settings), and your key if you use one.

If the page asks a question about your end users, answer it with the test in [Promptable and non-promptable offerings](manage-claude-user-profiles-promptable-offerings.md#classify-an-offering). If you answer **No**, pick a [user profile for your whole application](manage-claude-enterprise-frontier-safeguards-platforms-whole-application.md) or let setup create one, which sends Anthropic your answer.

[Create the workspace](manage-claude-enterprise-frontier-safeguards-external-storage.md#api-create-workspace-attached) and set both `safeguards_storage` and `transcripts_storage` to your bucket. If you use a key, also set `external_key_id`. If the request returns `baa_confirmation_required`, [create the workspace in the Claude Console](#console-workspace) instead.

If the two storage fields name different buckets, Transcripts and Safety Cases might not arrive, so [use the same bucket](manage-claude-enterprise-frontier-safeguards-external-storage.md#api-attach-transcripts).

## 5. Optional: Create a workspace for customers without EFS

Before you serve a customer who [isn’t eligible](manage-claude-enterprise-frontier-safeguards-platforms.md#confirm-eligibility), create a separate workspace with EFS off and Human Review on. There, models that [require 30-day data retention](manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements) need the **Anthropic managed** card, the Console’s option for storage that Anthropic runs.

## Verify

In the workspace’s side panel on the [Workspaces](platform-claude-com-settings-users.md) page, check that **Case review by** reads **My organization** or **My organization (approved user profiles only)**.

Before you send real traffic, [confirm that the bucket change took effect](manage-claude-enterprise-frontier-safeguards-external-storage.md#how-long-changes-take). Until then, Sealed Safety Data might go to Anthropic-managed storage.

Send [test requests](manage-claude-enterprise-frontier-safeguards-platforms-onboard.md#test-your-setup) only after Anthropic approves your first user profile. To get that approval, [onboard your first customer](manage-claude-enterprise-frontier-safeguards-platforms-onboard.md) or [use one user profile for your whole application](manage-claude-enterprise-frontier-safeguards-platforms-whole-application.md).

## More on EFS for your customers



[Offer EFS to your customers](manage-claude-enterprise-frontier-safeguards-platforms.md)

How it works, and which path fits.



[Troubleshooting](manage-claude-enterprise-frontier-safeguards-platforms-troubleshooting.md)

Refused changes, missing controls, and error codes.

## Reference

[Workspace and platform rules](manage-claude-enterprise-frontier-safeguards-platforms-workspace-rules.md)

Credentials, Access Transparency, and other platforms.



[Status fields and events](manage-claude-enterprise-frontier-safeguards-platforms-status-fields-and-events.md)

Status values, features, and the change event.

[PreviousFor your customers (beta)](manage-claude-enterprise-frontier-safeguards-platforms.md)[NextOnboard a customer](manage-claude-enterprise-frontier-safeguards-platforms-onboard.md)
