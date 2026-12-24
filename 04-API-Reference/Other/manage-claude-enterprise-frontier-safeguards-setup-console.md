---
title: "Set up Enterprise Frontier Safeguards on Claude Platform - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/setup-console"
category: "04-API-Reference/Other"
fetched_at: "2026-12-18T06:27:45Z"
tags: ["api", "enterprise"]
---

2.  [Enterprise Frontier Safeguards](manage-claude-enterprise-frontier-safeguards-overview.md)

# Set up Enterprise Frontier Safeguards on Claude Platform

Turn on Enterprise Frontier Safeguards for a Claude Platform workspace and choose its storage and key.

Cloud platform

Cloud platform: Claude PlatformClaude Platform



Enterprise Frontier Safeguards is in beta. It’s available under your agreement with Anthropic, such as the Internal use only terms, the [Commercial Terms of Service](https://www.anthropic.com/legal/commercial-terms), and the [Service Specific Terms](https://www.anthropic.com/legal/service-specific-terms).

You set up [Enterprise Frontier Safeguards](manage-claude-enterprise-frontier-safeguards-overview.md) (EFS) in the Claude Console. EFS applies to every request to every model in a [workspace](manage-claude-workspaces.md) where you turn it on. To decide which workspaces should use it, see [Plan your setup](#plan-your-setup).

Setup has five parts:

1.  Get access.
2.  Add cloud resources: your storage buckets and encryption keys.
3.  Turn on EFS for a workspace.
4.  Optionally, set a policy for new workspaces.
5.  Check your setup.

## Plan your setup

Plan your setup first, because you can’t undo some of the choices.

First, decide which [workspaces](manage-claude-workspaces.md) use Enterprise Frontier Safeguards. On Claude Platform, EFS covers [every request to every model in a workspace](manage-claude-enterprise-frontier-safeguards-overview.md#workspace-scope). To use EFS for only some traffic, use separate workspaces. The Default Workspace can’t use EFS.

### Keep PHI out of EFS

On Claude Platform, accepting the terms gives access to EFS only to organizations that don’t process protected health information (PHI). A Business Associate Agreement (BAA) with Anthropic doesn’t change that.



EFS is not a [HIPAA-eligible service](manage-claude-api-and-data-retention.md#hipaa-readiness) and is not covered under your Business Associate Agreement (BAA). Do not send protected health information (PHI) to a workspace that uses EFS.

In the [Verification Portal](https://portal.anthropic.com), you confirm which organizations don’t process PHI. Creating or linking an organization there usually includes that confirmation. Anthropic keeps a record of it, which has three effects:

- **PHI stays out of the whole organization.** A separate workspace isn’t enough, so run those workloads in an organization that doesn’t get EFS.
- **The organization can’t turn on [HIPAA readiness](manage-claude-api-and-data-retention.md#hipaa-readiness).**
- **Only [Anthropic support](../../15-Claude-AI-Features/how-to-get-support.md) can remove the record.** Removing it can end the organization’s access to EFS and make its API requests fail.

### If your company has or needs a BAA

With a BAA, where you run EFS and workloads with PHI depends on [Legacy Zero Data Retention (ZDR)](manage-claude-enterprise-frontier-safeguards-faq.md#glossary). To check what your BAA covers, see the [HIPAA Implementation Guide](https://trust.anthropic.com/resources).

| Your company has | Run EFS in | Run workloads with PHI in |
|:---|:---|:---|
| Legacy ZDR that your BAA coverage relies on | A new organization | Your Legacy ZDR workspace, in an organization without the [no-PHI record](#phi) |
| Legacy ZDR that your BAA coverage doesn’t rely on | A new organization | A separate organization with HIPAA readiness turned on |
| No Legacy ZDR | An organization with no PHI in any workspace | A separate organization with HIPAA readiness turned on |

With Legacy ZDR, contact your Anthropic account team about the new organization before you accept the terms.



With a BAA and Legacy ZDR, your current organization might already hold PHI, so keep the no-PHI record off it. Don’t answer **No** to its PHI question, don’t link it from another organization, and don’t request the record.

HIPAA readiness needs a BAA with Anthropic. With one, EFS is not currently available on Claude Models on Google Cloud (Google managed) or Amazon Bedrock. If you already use EFS there, ask your Anthropic account team before you turn on HIPAA readiness.

### Check your other choices

Then, check which steps you can undo and what else each step changes. Only a [customer-managed key](manage-claude-enterprise-frontier-safeguards-customer-managed-keys.md) is optional.

| Step | Can you undo it? | What else it changes |
|:---|:---|:---|
| Get access for an organization | Not by yourself. To remove your organization’s access, contact your Anthropic account team. | Turns on the [Compliance API](manage-claude-compliance-api.md) for your organization. Getting access doesn’t turn EFS on for any workspace. |
| [Attach a customer-managed key](manage-claude-enterprise-frontier-safeguards-customer-managed-keys.md#attach-a-customer-managed-key) | No. It’s permanent. | Can permanently turn on [Access Transparency](manage-claude-enterprise-frontier-safeguards-human-review-and-access-transparency.md#check-access-transparency). Also turns off some features. See [what changes with a key](manage-claude-cmek-coverage-claude-platform.md#turned-off-or-changed). |
| Use [customer-owned storage](manage-claude-enterprise-frontier-safeguards-external-storage.md) | Partly. You can [change or stop using your bucket](manage-claude-enterprise-frontier-safeguards-external-storage-manage.md#change-or-stop-using-your-bucket), but stopping takes the workspace off EFS. | Can permanently turn on Access Transparency. Needs Anthropic [Human Review](manage-claude-enterprise-frontier-safeguards-human-review-and-access-transparency.md#turn-off-anthropic-human-review) off, so people at your organization must review [Safety Cases](manage-claude-enterprise-frontier-safeguards-flagged-cases.md#where-cases-arrive). Plan to use the bucket with [one Anthropic organization only](manage-claude-enterprise-frontier-safeguards-external-storage.md#before-you-begin). |

Finally, answer these questions:

### Where should my bucket be, and what does it cost?

Choose the cloud account and region for your bucket before you start:

- **Amazon S3:** See [Create and connect your bucket](manage-claude-enterprise-frontier-safeguards-external-storage.md#create-the-bucket-and-roles) and the [supported AWS regions](manage-claude-enterprise-frontier-safeguards-external-storage.md#create-the-bucket). Anthropic recommends `us-east-1`.
- **Google Cloud Storage:** See [what the bucket and its project need](manage-claude-enterprise-frontier-safeguards-external-storage.md#gcs-before-you-begin) and the [supported regions](manage-claude-enterprise-frontier-safeguards-external-storage.md#supported-regions).

If your AWS organization blocks outside accounts with resource control policies (RCPs), ask early for [an exception for Anthropic’s AWS account](manage-claude-enterprise-frontier-safeguards-external-storage.md#if-an-aws-organization-policy-blocks-anthropic).

Anthropic doesn’t charge for EFS, but your cloud provider bills you for storage, reads, writes, and key operations, plus any applicable network transfer. Anthropic reads and writes your bucket from its own regions, which can affect your network transfer costs.

### Who on my team needs to be involved?

To set up EFS and review Safety Cases afterward, you need these people:

| Who | What they do |
|:---|:---|
| A cloud admin | Runs a setup file from the Claude Console that creates the bucket and a key and gives Anthropic access, for [Amazon S3](manage-claude-enterprise-frontier-safeguards-external-storage.md#create-the-bucket-and-roles) or [Google Cloud Storage](manage-claude-enterprise-frontier-safeguards-external-storage.md#gcs-create-the-bucket). |
| An Organization Admin | In the Claude Console, connects the bucket, turns on EFS for each workspace, and attaches any key. |
| Your reviewers | [Review Safety Cases](manage-claude-enterprise-frontier-safeguards-flagged-cases.md). |

## Before you begin

To set up Enterprise Frontier Safeguards, you need the following:

- The Organization Admin role in the Claude Console.

## 1. Get access

To get access on Claude Platform, an Organization Admin accepts the terms for your organization. Accepting the terms also enables an Organization Admin to turn off Anthropic Human Review. If your Anthropic account team has already given your organization access, skip this section.



Accepting the terms turns on the Compliance API for your organization, and for any other eligible organization linked to your [Verification Portal](https://portal.anthropic.com) profile.

### What getting access changes

Only eligible organizations can get Enterprise Frontier Safeguards. If Anthropic hasn’t approved yours, [apply for Enterprise Frontier Safeguards](manage-claude-enterprise-frontier-safeguards-apply.md) first. These limits apply:

- EFS is for your organization’s internal use only, unless Anthropic approves your company to [offer EFS to your customers](manage-claude-enterprise-frontier-safeguards-platforms.md).
- An organization with [HIPAA readiness](manage-claude-api-and-data-retention.md#hipaa-readiness) turned on can’t get EFS.
- You can’t combine EFS with some Anthropic access programs, so tell your Anthropic account team or [Anthropic support](../../15-Claude-AI-Features/how-to-get-support.md) which programs your organizations use. You can combine it with the [Cyber Verification Program](manage-claude-enterprise-frontier-safeguards-cyber-verification-program.md).

Accepting the terms changes more than the workspaces you plan to use. Read these main changes before you accept:

### You can’t turn off Access Transparency once it’s on

[Access Transparency](manage-claude-enterprise-frontier-safeguards-human-review-and-access-transparency.md#check-access-transparency) records Anthropic personnel access to [the data that it covers](manage-claude-access-transparency.md#what-access-transparency-covers). When it turns on, and for which workspaces, depends on where you use Claude:

- **Claude Platform or Claude Models on Google Cloud (Anthropic managed):** It turns on for your whole organization the first time you start connecting a bucket, attach a customer-managed key, or turn off Anthropic Human Review.
- **Claude Platform on AWS:** It turns on for one workspace at a time, when you turn on EFS for the workspace or attach a customer-managed key to it.
- **Any of these, if you offer EFS to your customers:** [Different Access Transparency rules](manage-claude-enterprise-frontier-safeguards-platforms-workspace-rules.md#when-it-turns-on) apply only in the organization that carries your customers’ traffic, and only after Anthropic sets up that organization.

To find out which of your organizations and workspaces have Access Transparency, ask your Anthropic account team.

### The Compliance API turns on and starts recording activity

You can’t turn the Compliance API off yourself in a Claude Console organization that has Enterprise Frontier Safeguards. An organization that’s linked to your [Verification Portal](https://portal.anthropic.com) profile after you accept can get the Compliance API too.

If a Claude Console organization has a [parent organization](manage-claude-compliance-api-access.md#which-key-do-you-need), the Compliance API doesn’t spread to that parent or to the other organizations under it. To learn which key reads the organization’s activity, see [Linked Claude Console organizations with Enterprise Frontier Safeguards](manage-claude-compliance-api-access.md#linked-organizations-with-efs).

### Anthropic can copy data to your storage

Getting access also means that workspaces that are configured to retain data, either in Anthropic-managed storage or in your own bucket, may keep copies of your API requests and responses. Your team can read a copy only if you connect **Safety Case and Transcript storage** or if Anthropic [flags it for your review](manage-claude-enterprise-frontier-safeguards-flagged-cases.md). Reconfiguring workspace or organization settings later doesn’t remove copies already kept.

### Prepare for the program requirements

Before you accept the terms, the Verification Portal can ask you to confirm that your company will meet these requirements:

- Respond to Anthropic’s alerts within 48 hours and report back within 7 days.
- Use phishing-resistant multi-factor authentication.
- Separate traffic with workspaces within 2 weeks. For [**Customer use**](#accept-the-terms-steps), separate it with [user profiles](manage-claude-user-profiles.md) too.

To check what a requirement covers, ask your Anthropic account team or [contact support](../../15-Claude-AI-Features/how-to-get-support.md) before you accept.

### Accept the terms

The Verification Portal can ask how your company uses your organization and other organizations linked to it, and whether each one [processes PHI](#phi). It asks before you accept the terms. Your answer about use can take effect immediately:

- **Internal use:** Only your team uses Claude, such as for coding help.
- **Customer use:** People outside your business use your product or service, even if it’s free or your end users cannot prompt the model. Switching to **Customer use** ends access that’s only for internal use and can block some requests.



You can’t switch from **Customer use** back to **Internal use** yourself, and you can’t remove a record that an organization doesn’t process PHI. [Contact support](../../15-Claude-AI-Features/how-to-get-support.md).

If one organization has both uses, choose **Customer use**. The portal can create or link a separate **Internal use** organization for you. Either way, it links the two organizations, and that link can’t be undone. Then, move internal traffic to the **Internal use** organization.

To accept the terms, go to the [Programs](https://platform.claude.com/settings/programs) page in the Claude Console and click **Accept terms** on the **Enterprise Frontier Safeguards** card. If you don’t see **Accept terms** there, sign in to the [Verification Portal](https://portal.anthropic.com), select your organization, and click **Accept terms**.

If your organization has access, the [Programs](https://platform.claude.com/settings/programs) page shows **Enterprise Frontier Safeguards** with a **Configure** button.

Some cases need another step:

- If the portal’s **Enterprise Frontier Safeguards** card shows **Apply**, go to [Apply for Enterprise Frontier Safeguards](manage-claude-enterprise-frontier-safeguards-apply.md).
- If the card shows **View**, your company already applied, so see [Wait for the decision](manage-claude-enterprise-frontier-safeguards-apply.md#wait-for-the-decision) on that page.
- If a linked organization doesn’t process PHI but has no access to EFS, click **Change** at the end of the portal’s **Enterprise Frontier Safeguards** page and answer the PHI question. If you don’t see **Change** or the question, ask your account team. If you have a BAA and Legacy ZDR, read [If your company has or needs a BAA](#baa) first.
- Support handles some switches from **Internal use** to **Customer use**. Examples include organizations whose company accepted the terms and organizations with [Cyber Verification Program](../../21-Account-Support/cyber-verification-program-claude-help-center.md) access or any form of [zero data retention](manage-claude-api-and-data-retention.md).
- If you can’t sign in to the portal or none of these cases explains why you have no access, ask your Anthropic account team or [contact support](../../15-Claude-AI-Features/how-to-get-support.md).

## 2. Add cloud resources

To use Enterprise Frontier Safeguards, you need your own bucket. Your own encryption key is optional. Without one, a workspace uses an Anthropic-managed key. To add your bucket and key, go to the [Data retention](platform-claude-com-playground.md) page in the Claude Console and select **Organization** at the top of the page.

To use your own key, create a [customer-managed key](manage-claude-enterprise-frontier-safeguards-customer-managed-keys.md) in your own key management service, then register it with Anthropic under **Encryption keys**.

To set up your bucket for [customer-owned storage](manage-claude-enterprise-frontier-safeguards-external-storage.md), follow the steps for your cloud provider:

- **Amazon S3:** Follow [Set up customer-owned storage on Amazon S3](manage-claude-enterprise-frontier-safeguards-external-storage.md#amazon-s3) to the end of [Create and connect your bucket](manage-claude-enterprise-frontier-safeguards-external-storage.md#create-the-bucket-and-roles).
- **Google Cloud Storage:** Follow [Set up customer-owned storage on Google Cloud Storage](manage-claude-enterprise-frontier-safeguards-external-storage.md#google-cloud-storage) to the end of [Create and test the bucket](manage-claude-enterprise-frontier-safeguards-external-storage.md#gcs-create-the-bucket).

Workspaces can use your bucket once **Test setup** passes.

## 3. Turn on EFS for a workspace

To turn on Enterprise Frontier Safeguards for a workspace, go to the [Data retention](platform-claude-com-playground.md) page in the Claude Console. Select **Enterprise Frontier Safeguards** for the workspace first, then your storage, then your own key if you want one, and save.

With EFS, Anthropic Human Review is always off, so your organization is responsible for reviewing any [Safety Cases](manage-claude-enterprise-frontier-safeguards-flagged-cases.md) that Anthropic sends you. When you save, the Claude Console turns [Anthropic Human Review](manage-claude-enterprise-frontier-safeguards-human-review-and-access-transparency.md#turn-off-anthropic-human-review) off for the workspace.

Decide who on your team reviews Safety Cases. To learn how Safety Cases reach your team, see [Get Safety Cases](manage-claude-enterprise-frontier-safeguards-flagged-cases.md#prepare).

Some organizations that already have access to EFS have one more step. It applies if your organization has both a [Legacy Zero Data Retention (ZDR)](manage-claude-enterprise-frontier-safeguards-faq.md#glossary) arrangement and a Business Associate Agreement (BAA) with Anthropic. Each time you turn on EFS for a workspace, the Claude Console shows a required checkbox about protected health information.

1.  1

    ### Select Enterprise Frontier Safeguards

    To select the **Enterprise Frontier Safeguards** card as you create a workspace, first read the rest of this part. Then, create the workspace on the [Workspaces](platform-claude-com-settings-users.md) page and select **Enterprise Frontier Safeguards**, your storage, and your key if you use one. Then, go to [Check your setup](#check-your-setup).

    If you can’t select your bucket as you create the workspace, check that it passed **Test setup**. If that doesn’t help, or the Claude Console doesn’t finish creating the workspace, contact your Anthropic account team.

    To select the card for a workspace that you already have, switch from **Organization** to the workspace at the top of the [Data retention](platform-claude-com-playground.md) page. You can’t select **Enterprise Frontier Safeguards** for the Default Workspace.

    If the workspace handles PHI, don’t move it to EFS. See [Keep PHI out of EFS](#phi).

    Otherwise, select the **Enterprise Frontier Safeguards** card. If the Claude Console marks the card **Ineligible**, the badge’s tooltip says why and what to do.

2.  2

    ### Select your storage

    
    Until [your bucket selection takes effect](manage-claude-enterprise-frontier-safeguards-external-storage.md#how-long-changes-take), Sealed Safety Data might go to Anthropic-managed storage, even from a new workspace, and even if your organization has a Legacy Zero Data Retention (ZDR) arrangement. Send only test requests with no sensitive data to this workspace until 10 minutes after the first new object arrives under `slab/` or `safeguards-data/slab/` in your bucket.

    One exception is an existing workspace on **Legacy ZDR** that gets its first bucket in this step. Until your bucket selection takes effect, Anthropic retains no more of that workspace’s data than on Legacy ZDR.

    Select your bucket under **Sealed Safety Data storage**. The Claude Console can’t create a workspace with **Enterprise Frontier Safeguards** without one. Optionally, select it under **Safety Case and Transcript storage** too, now or later. A workspace has two storage settings:

    - **Sealed Safety Data storage:** Sets where Anthropic sends [Sealed Safety Data](manage-claude-enterprise-frontier-safeguards-customer-owned-storage.md#what-is-stored): prompts, responses, and model reasoning, encrypted in Anthropic’s format. Your team can’t read Sealed Safety Data, even in your own bucket.
    - **Safety Case and Transcript storage:** Sets where Anthropic sends Transcripts and Safety Cases for your team to read. To receive them in your bucket, see [Transcripts and Safety Cases in your bucket](manage-claude-enterprise-frontier-safeguards-external-storage.md#case-and-transcript-bucket).

    If you leave **Safety Case and Transcript storage** at **Not copied to your storage**, your team gets Safety Cases only if your organization has [access to the Safety Cases API](manage-claude-enterprise-frontier-safeguards-safety-cases-api.md#get-access).

    Once a workspace uses your bucket, the bucket is tied to this organization. Treat the tie as permanent. For a Google Cloud Storage bucket, also read [Use your Cloud Storage bucket in a workspace](manage-claude-enterprise-frontier-safeguards-external-storage.md#gcs-use-your-bucket-in-a-workspace) before you save.

    
    Check that the Compliance API is on before you send requests, and keep it on. Requests that you send while it’s off have no Transcript, so your team can’t review them later. To find the setting, see [Set up the Compliance API](manage-claude-compliance-api-access.md#set-up-the-compliance-api).

3.  3

    ### Attach a customer-managed key

    To encrypt your data with your own key, select the key under **Encryption key**. You can select a key once you’ve [created and registered it](manage-claude-enterprise-frontier-safeguards-customer-managed-keys.md#attach-a-customer-managed-key). Attaching a key is permanent, so read the [limitations of customer-managed keys](manage-claude-cmek.md#what-you-commit-to) before you save.

    On a workspace that already serves traffic, the key can take up to a day to take effect after you save.

    A key also turns off some features. See [what changes with a key](manage-claude-cmek-coverage-claude-platform.md#turned-off-or-changed).

## 4. Set a policy for new workspaces

Optionally, you can set an organization-wide policy so that new workspaces use EFS controls. With a policy, you select the settings for new workspaces. You can require that [Anthropic Human Review](manage-claude-enterprise-frontier-safeguards-human-review-and-access-transparency.md#turn-off-anthropic-human-review) is on or off (under **Who reviews flagged cases?**), require customer-owned storage or a customer-managed key, or name a specific bucket or key.

[Register a key](#add-cloud-resources) or [add a bucket](manage-claude-enterprise-frontier-safeguards-external-storage.md) before you require them, or no one can create a workspace that keeps Sealed Safety Data.

To set or change the policy, select **Organization** at the top of the [Data retention](platform-claude-com-playground.md) page in the Claude Console and find **Policy for new workspaces**.

The policy applies to new workspaces and doesn’t change workspaces that already exist. To change an existing workspace, see [Turn on EFS for a workspace](#turn-on-efs-for-a-workspace). If a request to create or change a workspace breaks the policy, Anthropic refuses it.

## 5. Check your setup

Send test requests with no sensitive data to the workspace. New objects appear under `slab/` or `safeguards-data/slab/` in the bucket that you selected under **Sealed Safety Data storage**, once [your bucket selection takes effect](manage-claude-enterprise-frontier-safeguards-external-storage.md#how-long-changes-take). Wait 10 minutes after the first new object before you send real traffic. If another workspace already sends data to this bucket, new objects don’t show that this change took effect, so ask your Anthropic account team before you send real traffic.

## Check who reaches your bucket and key

To see who reaches your Amazon S3 bucket and your customer-managed key, check your own logs. If you find another caller, contact your Anthropic account team.

- **Amazon S3 bucket:** Open **Event history** in AWS CloudTrail in `us-east-2`, even if your bucket is in another region. Every `AssumeRole` call into the IAM roles that your setup created should come from the Anthropic AWS account that your setup file named. The Claude Console’s setup files name account `804820989669`. To log reads, writes, and deletes of objects too, see [Anthropic’s calls in AWS CloudTrail](manage-claude-enterprise-frontier-safeguards-external-storage-manage.md#cloudtrail).
- **Customer-managed key:** Once [your key takes effect](manage-claude-cmek-how-it-works.md#when-your-key-takes-effect), your key’s audit log shows calls from Anthropic, but not one for each request. Every call outside your team should come from the identity that [the setup page for your key’s service](manage-claude-cmek.md#set-it-up) names. In AWS CloudTrail, that identity shows `userIdentity.accountId` `915198916910` and a `userIdentity.principalId` that ends in `:anthropic-cmek`.

## Next steps



[Review Safety Cases](manage-claude-enterprise-frontier-safeguards-flagged-cases.md)

Receive, investigate, and respond to the Safety Cases that Anthropic sends.



[If your key stops working](manage-claude-enterprise-frontier-safeguards-customer-managed-keys.md#if-your-key-stops-working)

What happens to requests, and what to do.



[If your bucket stops working](manage-claude-enterprise-frontier-safeguards-external-storage-manage.md#if-your-bucket-stops-working)

What happens to your data, and how to recover.



[Change or stop using your bucket](manage-claude-enterprise-frontier-safeguards-external-storage-manage.md#change-or-stop-using-your-bucket)

Move to a new bucket or take a workspace off EFS.

[PreviousApply from a vendor's link](manage-claude-enterprise-frontier-safeguards-apply-from-a-link.md)[NextCyber Verification Program](manage-claude-enterprise-frontier-safeguards-cyber-verification-program.md)
