---
title: "Workspace and platform rules for offering Enterprise Frontier Safeguards - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms-workspace-rules"
category: "04-API-Reference/Other"
fetched_at: "2026-12-18T06:26:58Z"
tags: ["api", "enterprise"]
---

2.  [Enterprise Frontier Safeguards](manage-claude-enterprise-frontier-safeguards-overview.md)
3.  [For your customers (beta)](manage-claude-enterprise-frontier-safeguards-platforms.md)

# Workspace and platform rules for offering Enterprise Frontier Safeguards

Look up credentials, workspace choice, Access Transparency, existing workspaces, and other platforms when you offer Enterprise Frontier Safeguards.

This page lists the credential, workspace, and platform rules for offering [Enterprise Frontier Safeguards (EFS)](manage-claude-enterprise-frontier-safeguards-platforms.md) to your customers.

## Credentials for onboarding calls

Onboarding calls are the user profile and eligibility list calls that [onboard a customer](manage-claude-enterprise-frontier-safeguards-platforms-onboard.md). They work with a credential for any workspace in the organization that carries your customers’ traffic.

Use one of these credentials:

- **On your own machine:** [CLI sign-in](cli-sdks-libraries-cli-authentication.md)
- **For a workload:** A [Workload Identity Federation](manage-claude-workload-identity-federation.md#set-up-federation) token with the `workspace:developer` scope

## The workspace for a request

A Messages API request goes through the workspace that its credential acts on. A request through the wrong workspace can succeed without EFS. Choose that workspace by the kind of credential:

- **CLI sign-in:** [Sign in under a CLI profile for that workspace](cli-sdks-libraries-cli-authentication.md#switch-between-workspaces), activate it with `ant profile activate <profile>`, and confirm with `ant auth status`.
- **Federation token:** If your federation rule covers more than one workspace, set `workspace_id` in the [federation token exchange](manage-claude-workload-identity-federation.md#authenticate-from-your-workload).
- **A credential for more than one workspace:** Choose the workspace with the `anthropic-workspace-id` header.
- **A Developer API key for one workspace:** The [key’s scope](manage-claude-api-keys.md#scope) sets the workspace.

## When and where Access Transparency turns on

Access Transparency is a Compliance API record of access to your data by Anthropic personnel, for [everything that Access Transparency covers](manage-claude-access-transparency.md#what-access-transparency-covers). What turns it on, and where, differs from the rules on the [Access Transparency](manage-claude-access-transparency.md) page and in the EFS guide’s [Check Access Transparency](manage-claude-enterprise-frontier-safeguards-human-review-and-access-transparency.md#check-access-transparency) section.

These rules apply on Claude Platform, Claude Platform on AWS, and Claude Models on Google Cloud (Anthropic managed). After [Anthropic’s setup](manage-claude-enterprise-frontier-safeguards-platforms-set-up.md#anthropic-setup), Access Transparency turns on permanently for one workspace at a time in the organization that carries your customers’ traffic:

| Topic | Rule |
|:---|:---|
| What turns it on | Turning on EFS or turning off [Anthropic Human Review](manage-claude-enterprise-frontier-safeguards-human-review-and-access-transparency.md#turn-off-anthropic-human-review) for a workspace, new or existing. Registering a bucket turns nothing on. |
| Where it’s on | That workspace only. Your other workspaces get no records unless Access Transparency is already on for your whole organization. |
| When it starts recording | Up to 2 hours after it turns on, in new workspaces too. Access in those hours might get no record. |
| A new workspace | A workspace you create with EFS on has Access Transparency on before its first request, but recording can still start up to 2 hours later. |
| A workspace that already carries traffic | Requests sent soon after Access Transparency turns on can stay uncovered for as long as they’re kept. Moving that traffic to a new workspace avoids this lasting gap. |

## Existing workspaces and Legacy ZDR

If the workspace is linked to one customer, follow the [rules for linked workspaces](manage-claude-enterprise-frontier-safeguards-platforms-customer-bucket-setup-files.md#existing-linked-workspace). If it’s on [Legacy zero data retention (Legacy ZDR)](manage-claude-enterprise-frontier-safeguards-faq.md#glossary), you can’t turn on EFS for it, so [create a new workspace](manage-claude-enterprise-frontier-safeguards-platforms-set-up.md#set-up-key-and-bucket).

Otherwise, these steps turn on EFS in any existing workspace except the Default Workspace:

1.  1

    ### Check what changes

    Read [what turning on EFS changes](manage-claude-enterprise-frontier-safeguards-platforms-set-up.md#set-up-key-and-bucket). If the workspace carries traffic, also read [when Access Transparency turns on](#when-it-turns-on).

2.  2

    ### Get the user profiles approved

    If the workspace carries traffic, get its customers’ user profiles approved and [send their IDs](manage-claude-enterprise-frontier-safeguards-platforms-onboard.md#name-the-customer). Move any other traffic out. Once EFS is on, Anthropic can refuse requests without an approved ID.

3.  3

    ### Turn on EFS

    On the workspace’s **Data retention** page in the Claude Console, select **Enterprise Frontier Safeguards**, your bucket for [both storage settings](manage-claude-enterprise-frontier-safeguards-customer-owned-storage.md#the-two-storage-settings), and your key if you use one. Then, save. If the page asks about your end users, answer as in [Create the workspace](manage-claude-enterprise-frontier-safeguards-platforms-set-up.md#console-workspace).

    With the Admin API, turn on EFS in one request that [attaches the bucket and turns off Human Review](manage-claude-enterprise-frontier-safeguards-external-storage.md#api-attach). In that request, [name the same bucket in both storage fields](manage-claude-enterprise-frontier-safeguards-external-storage.md#api-attach-transcripts), `safeguards_storage` and `transcripts_storage`.

## Traffic that includes PHI

To [keep protected health information (PHI) out of EFS](manage-claude-enterprise-frontier-safeguards-setup-console.md#phi), use two organizations for your customers’ traffic:

- **Current organization:** Continues to carry traffic with PHI and doesn’t get EFS.
- **Second organization:** Carries traffic without PHI. It’s set to **Customer use** and is separate from your internal organization.

If the Verification Portal offers an organization for customer use, create or link the second organization there. Otherwise, ask your Anthropic account team. After you accept the terms, set up EFS and onboard customers in the second organization.

## Setup on other platforms

On Claude Models on Google Cloud (Anthropic managed) and Claude Platform on AWS, an [approved company](manage-claude-enterprise-frontier-safeguards-platforms.md#become-a-platform-provider) doesn’t need to request access to EFS. These steps start the setup:

1.  1

    ### Accept the terms

    As an admin, go to the Console’s [Programs](https://platform.claude.com/settings/programs) page and click **Open Verification Portal**. Then, follow [Accept the terms on Claude Models on Google Cloud (Anthropic managed)](manage-claude-enterprise-frontier-safeguards-setup-claude-models-on-google-cloud.md#accept-the-terms) or [Accept the terms on Claude Platform on AWS](manage-claude-enterprise-frontier-safeguards-setup-claude-platform-on-aws.md#accept-the-terms).

2.  2

    ### Wait for your account team

    Contact your Anthropic account team for the next setup steps. Don’t start them until the team confirms [Anthropic’s setup](manage-claude-enterprise-frontier-safeguards-platforms-set-up.md#anthropic-setup).

Four more things differ on these platforms:

- To use EFS for your own team’s work in an [internal organization](manage-claude-enterprise-frontier-safeguards-platforms-internal-organization.md), contact your account team instead of using the portal.
- To use [one user profile for your whole application](manage-claude-enterprise-frontier-safeguards-platforms-whole-application.md), ask your account team before you create any user profiles.
- To set up a customer’s [own bucket and key](manage-claude-enterprise-frontier-safeguards-platforms-customer-bucket.md), ask your account team for the steps before the customer creates anything.
- To get the [eligibility list](manage-claude-enterprise-frontier-safeguards-platforms-onboard.md#check-eligibility), download it with the API from a Claude Platform organization that’s approved to offer EFS and has accepted the EFS terms. Your account team can also send the file.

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



[Status fields and events](manage-claude-enterprise-frontier-safeguards-platforms-status-fields-and-events.md)

Status values, features, and the change event.



[Bucket lookup and setup files](manage-claude-enterprise-frontier-safeguards-platforms-customer-bucket-setup-files.md)

Find buckets, reuse a linked workspace, and review the files.

[PreviousTroubleshoot Enterprise Frontier Safeguards for your customers](manage-claude-enterprise-frontier-safeguards-platforms-troubleshooting.md)[NextStatus fields and events](manage-claude-enterprise-frontier-safeguards-platforms-status-fields-and-events.md)
