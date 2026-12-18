---
title: "Customer-owned storage - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/customer-owned-storage"
category: "04-API-Reference/Other"
fetched_at: "2026-12-18T06:26:50Z"
tags: ["api", "rag"]
---

2.  [Enterprise Frontier Safeguards](manage-claude-enterprise-frontier-safeguards-overview.md)

# Customer-owned storage

Keep data in a bucket in your own cloud account.

Cloud platform

Cloud platform: Claude PlatformClaude Platform on AWSClaude Models on Google Cloud (Anthropic managed)Claude PlatformClaude Platform on AWSGoogle Cloud (Anthropic managed)

Object store

Amazon S3Google Cloud Storage



Enterprise Frontier Safeguards is in beta. It’s available under your agreement with Anthropic, such as the Internal use only terms, the [Commercial Terms of Service](https://www.anthropic.com/legal/commercial-terms), and the [Service Specific Terms](https://www.anthropic.com/legal/service-specific-terms).

With Enterprise Frontier Safeguards (EFS), you bring your own storage and store your own data, under your own access policies and audit logging. Anthropic deletes prompts and responses promptly after the relevant response has been generated and they are written to your bucket. You provide storage for:

Customer-owned storage keeps a workspace’s data in a bucket in your own cloud account, not in Anthropic-managed storage. Enterprise Frontier Safeguards (EFS) requires it for Sealed Safety Data. For Transcripts and Safety Cases, it’s required on [Claude Models on Google Cloud (Anthropic managed)](../Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md). Three categories of data can go into your bucket:

Customer-owned storage keeps a workspace’s Sealed Safety Data and Transcripts in a bucket in your own cloud account, not in Anthropic-managed storage. Enterprise Frontier Safeguards (EFS) requires it for Sealed Safety Data. For Transcripts and Safety Cases, it’s optional on Claude Platform. Three categories of data can go into your bucket:

- **[Sealed Safety Data](#what-is-stored):** Prompts, responses, and model reasoning, encrypted in Anthropic’s format.
- **Transcript:** A readable copy of a prompt and response, for your team to read.
- **Safety Correspondence:** Safety Cases, Safety Notices, and your Safety Case Responses. Never prompts and responses. Your team reviews Safety Cases as [Review Safety Cases](manage-claude-enterprise-frontier-safeguards-flagged-cases.md) describes.

You create the Amazon S3 bucket, an encryption key, and roles in your own cloud account. The key encrypts the bucket, and the roles give Anthropic access to it.You create the Google Cloud Storage bucket, an encryption key, custom roles, and grants to Anthropic’s accounts in your own cloud account. The key encrypts the bucket, and the grants give Anthropic access to it. Your account’s logs record each time Anthropic assumes one of your roles (see [Anthropic’s calls in AWS CloudTrail](manage-claude-enterprise-frontier-safeguards-external-storage-manage.md#cloudtrail)). You can remove Anthropic’s access. For Sealed Safety Data, requests in the affected workspace may then be refused until access is restored. To remove it, follow the steps in [Stop using your bucket](manage-claude-enterprise-frontier-safeguards-external-storage-manage.md#stop-using-your-bucket) in order.To remove it, follow the steps in [Stop using your bucket](manage-claude-enterprise-frontier-safeguards-external-storage.md#gcs-stop-using-your-bucket) in order.

Anthropic doesn’t charge for customer-owned storage, but your cloud provider bills you for storage, reads, writes, and key operations, plus any applicable network transfer.



[Set up Enterprise Frontier Safeguards on Claude Platform on AWS](manage-claude-enterprise-frontier-safeguards-setup-claude-platform-on-aws.md)

Turn on Enterprise Frontier Safeguards for a workspace and choose its storage and key.



[Set up customer-owned storage](manage-claude-enterprise-frontier-safeguards-external-storage.md)

Create your bucket, its key, and its roles, then connect them in the Claude Console.



[Set up customer-owned storage on Google Cloud Storage](manage-claude-enterprise-frontier-safeguards-external-storage.md#google-cloud-storage)

Create your bucket, its key, and its roles, then connect them in the Claude Console.



[Set up Enterprise Frontier Safeguards on Claude Models on Google Cloud (Anthropic managed)](manage-claude-enterprise-frontier-safeguards-setup-claude-models-on-google-cloud.md)

Turn on Enterprise Frontier Safeguards for a workspace and choose its storage and key.



[Manage customer-owned storage](manage-claude-enterprise-frontier-safeguards-external-storage-manage.md)

Check your bucket’s status, fix a bucket that stops working, and change or stop using it.



[If your bucket stops working](manage-claude-enterprise-frontier-safeguards-external-storage.md#gcs-if-your-bucket-stops-working)

Fix a bucket that stops working, or stop using it.



[Set up customer-owned storage with the Admin API](manage-claude-enterprise-frontier-safeguards-external-storage.md)

Register, activate, and attach your bucket with the Admin API. You still get the setup file from the Claude Console.

## What’s stored, and where

The three data categories differ in who can read them and in what happens if Anthropic can’t write to your bucket. [Transcripts and Safety Cases in your bucket](manage-claude-enterprise-frontier-safeguards-external-storage.md#case-and-transcript-bucket) says which buckets can receive Transcripts and Safety Cases.[Use your Cloud Storage bucket in a workspace](manage-claude-enterprise-frontier-safeguards-external-storage.md#gcs-use-your-bucket-in-a-workspace) says how to select your bucket for Transcripts and Safety Cases.EFS requires your bucket for Transcripts and Safety Cases too.EFS requires your bucket for Transcripts and Safety Cases too.

| Data category | Who can read it | If Anthropic can’t write to your bucket |
|:---|:---|:---|
| Sealed Safety Data: prompts, responses, and model reasoning, encrypted in Anthropic’s format. | Your team can’t read it, even in storage you own. It’s for automated safety monitoring. For the detail, see [When does automated safety monitoring access your data?](manage-claude-enterprise-frontier-safeguards-human-review-and-access-transparency.md#who-at-anthropic-can-access-your-data) | Requests to the workspace keep working during a [grace period of up to 24 hours](manage-claude-enterprise-frontier-safeguards-external-storage-manage.md#if-your-bucket-stops-working). After that, Anthropic might refuse them. Anthropic retries writes for a limited time and doesn’t send that data to Anthropic-managed storage instead. Tell your Anthropic account team as soon as you notice a failure, because Anthropic deletes data that hasn’t reached your bucket. On Claude Platform, it deletes that data about 72 hours after the request. On any other platform, it can do so as early as about a day after the request.Requests to the workspace keep working during a grace period of up to 24 hours. After that, Anthropic might refuse them. Anthropic retries a failed write. Restore your bucket within about 46 hours of the request and keep each workspace on it, or you can lose that data. Anthropic stops retrying by about 72 hours after the request, then deletes the data. Nobody can recover that data, and it doesn’t go to Anthropic-managed storage. Tell your Anthropic account team as soon as you notice a failure. See [If your bucket stops working](manage-claude-enterprise-frontier-safeguards-external-storage.md#gcs-if-your-bucket-stops-working). |
| Transcripts of your prompts and responses. The Transcripts might include requests that never lead to a Safety Case, so plan who can read your bucket. | Your team. Anthropic writes them in a form your team can read. | A failure of this storage alone doesn’t block requests. You don’t receive Transcripts or Safety Cases there while Anthropic can’t write to it. |
| Safety Correspondence: Safety Cases, Safety Notices, and your Safety Case Responses. | Your team, and Anthropic (see the paragraph after this table). | The same as for Transcripts. |

Safety Cases, Safety Notices, and your Safety Case Responses (together, Safety Correspondence) never contain your prompts or responses. A Safety Case contains identifiers and details, such as status, timestamps, policy categories, any enforcement action taken, and references to the related Transcripts. Anthropic can read Safety Cases and your Safety Case Responses in your bucket through [the review role](manage-claude-enterprise-frontier-safeguards-external-storage.md#create-the-roles), but its identities can’t read your Transcripts or write or change your Safety Case Responses.Anthropic can read Safety Cases and your Safety Case Responses in your bucket, but its identities can’t read your Transcripts or write or change your Safety Case Responses. Wherever your Safety Cases are delivered, Anthropic also keeps a record of Safety Correspondence, which authorized Anthropic personnel can read. That record doesn’t contain prompts or responses.

### The two storage settings

A workspace on the **Enterprise Frontier Safeguards** card has two storage settings:

- **Sealed Safety Data storage** sets where Anthropic sends Sealed Safety Data. It’s required, and it offers only your own storage.
- **Safety Case and Transcript storage** sets where Anthropic sends Transcripts and Safety Cases. It’s optional. Without a bucket under it, your team gets Safety Cases only if your organization has [access to the Safety Cases API](manage-claude-enterprise-frontier-safeguards-safety-cases-api.md#get-access). **Not copied to your storage** means that Anthropic doesn’t copy them to your storage. If the bucket under **Sealed Safety Data storage** [can receive them](manage-claude-enterprise-frontier-safeguards-external-storage.md#case-and-transcript-bucket), you can select it too, when you first save or later.If the Data retention page shows that setting, you can select the same bucket when you first save or later. See [Use your Cloud Storage bucket in a workspace](manage-claude-enterprise-frontier-safeguards-external-storage.md#gcs-use-your-bucket-in-a-workspace).EFS requires it. See [Set up Enterprise Frontier Safeguards on Claude Platform on AWS](manage-claude-enterprise-frontier-safeguards-setup-claude-platform-on-aws.md). **Not copied to your storage** means that Anthropic doesn’t copy them to your storage.EFS requires it. See [Set up Enterprise Frontier Safeguards on Claude Models on Google Cloud (Anthropic managed)](manage-claude-enterprise-frontier-safeguards-setup-claude-models-on-google-cloud.md). **Not copied to your storage** means that Anthropic doesn’t copy them to your storage.

Transcripts and Safety Cases go to the same bucket, and you can’t choose one without the other.

### How long Sealed Safety Data stays

Sealed Safety Data stays in your bucket for a limited number of days after you send the request. That time is the retention period, and it’s up to 28 days.

Sealed Safety Data stays in your bucket for a limited number of days after you send the request. That time is the retention period, and it’s up to 28 days.

The retention period for Sealed Safety Data is up to 28 days after you send the request.

Your bucket’s own lifecycle rules delete each object of Sealed Safety Data after it’s 28 days old and permanently remove it at least a day later.

Anthropic deletes an object from your bucket once everything in it is past the retention period. You don’t set up any cleanup. [Old versions and some objects stay longer](manage-claude-enterprise-frontier-safeguards-external-storage-manage.md#what-removes-data).

[PreviousEnterprise Frontier Safeguards FAQ](manage-claude-enterprise-frontier-safeguards-faq.md)[NextSet up customer-owned storage](manage-claude-enterprise-frontier-safeguards-external-storage.md)
