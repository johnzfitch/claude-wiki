---
title: "Set up a customer's own bucket and key - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up"
category: "04-API-Reference/Other"
fetched_at: "2026-12-18T06:26:53Z"
tags: ["api"]
---

2.  [Enterprise Frontier Safeguards](manage-claude-enterprise-frontier-safeguards-overview.md)
3.  [For your customers (beta)](manage-claude-enterprise-frontier-safeguards-platforms.md)

# Set up a customer’s own bucket and key

Connect a bucket and key that your customer holds, and link a workspace with Enterprise Frontier Safeguards to that customer.

Object store

Amazon S3Google Cloud Storage

Configuration method

Claude ConsoleAdmin API

When a customer holds their own bucket with [Enterprise Frontier Safeguards (EFS)](manage-claude-enterprise-frontier-safeguards-platforms.md), you register their Amazon S3Google Cloud Storage bucket, and they create it and any key. Then, you link a workspace to them.

## Prerequisites

You need:

- **Platform:** Claude Platform. For other platforms, start from [EFS availability](manage-claude-enterprise-frontier-safeguards-platforms.md#availability).
- **Approved user profile:** You [onboarded the customer](manage-claude-enterprise-frontier-safeguards-platforms-onboard.md), and Anthropic approved their user profile.
- **Setup:** [Anthropic’s setup](manage-claude-enterprise-frontier-safeguards-platforms-set-up.md#anthropic-setup), including customer-managed keys if you register a customer’s key.
- **Role:** Organization Admin.
- **Bucket details:** From your customer, a new bucket name, its region, and their AWS account IDGoogle Cloud project number and project ID.

Before your customer picks a region, send them the [supported AWS regions](manage-claude-enterprise-frontier-safeguards-external-storage.md#create-the-bucket) and the check for an [AWS organization policy that blocks Anthropic](manage-claude-enterprise-frontier-safeguards-external-storage.md#if-an-aws-organization-policy-blocks-anthropic).

Before your customer picks a region, send them the [supported Cloud Storage regions](manage-claude-enterprise-frontier-safeguards-external-storage.md#supported-regions) and the [organization policies to check](manage-claude-enterprise-frontier-safeguards-external-storage.md#check-your-policies).

The calls are those in the [Admin API steps for customer-owned storage](manage-claude-enterprise-frontier-safeguards-external-storage.md), with the settings on this page. Use a credential from [Authenticate your requests](manage-claude-enterprise-frontier-safeguards-external-storage.md#api-authenticate)[Authenticate your Cloud Storage requests](manage-claude-enterprise-frontier-safeguards-external-storage.md#gcs-api-authenticate), not the one for [onboarding calls](manage-claude-enterprise-frontier-safeguards-platforms-workspace-rules.md#credentials). A Console Admin API key can register the bucket, but it can’t attach storage or create a workspace with storage attached.

## 1. Connect the customer’s bucket



Set the customer’s user profile when you connect the bucket. You can’t add it later, and without it, other customers’ data can end up in the bucket.

Before you connect the bucket, read [what your customer can see](manage-claude-enterprise-frontier-safeguards-platforms-customer-bucket.md#what-your-customer-can-see). During the beta, talk to your Anthropic account team before you attach a customer’s bucket or register their key. The attach can affect whether Transcripts and Safety Cases arrive in your organization’s buckets, including your own.

With **Organization** selected at the top of the Claude Console’s [Data retention](platform-claude-com-playground.md) page, follow **Connect storage** under **Storage destinations**. For a customer’s bucket, the dialog box needs two more things:

- Select **Use this storage destination exclusively for one of your customers** and their user profile. If the checkbox doesn’t appear, cancel and [register the bucket with the Admin API](#api-register).
- At **Create in AWS****Create in Google Cloud**, give your customer what the step shows.

Call `POST /v1/organizations/external_storage` and set `user_profile_id` to the customer’s user profile ID. Send this sample’s request, but replace its `provider_config` with the `gcp` one from [Register your bucket](manage-claude-enterprise-frontier-safeguards-external-storage.md#gcs-api-register).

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

Python



```python
client = anthropic.Anthropic()

storage = client.beta.organization.external_storage.create(
    display_name="Example Co retention",
    user_profile_id="uprof_011CZkZCu8hGbp5mYRQgUmz9",
    provider_config={
        "type": "aws",
        "account_id": "444455556666",
        "bucket_name": "exampleco-claude-retention",
        "region": "us-east-1",
    },
)

print(f"id: {storage.id}")
print(f"status: {storage.status.type}")
```

Then, [get the setup file and its commands](manage-claude-enterprise-frontier-safeguards-external-storage.md#get-the-setup-file)[get the Terraform file and commands](manage-claude-enterprise-frontier-safeguards-external-storage.md#gcs-api-get-the-setup-file) from the Claude Console for your customer to run.

Give your customer the [Cloud Storage setup steps](manage-claude-enterprise-frontier-safeguards-external-storage.md), the Terraform file, and the two `terraform` commands from the Console, which carry their user profile ID. Tell them two things:

- They do only the Google Cloud steps, with the file and commands that you give them. The rest of that page is yours, and they bring failures to you.
- Their folders are under `<organization ID>/<user profile ID>/`, not `<organization ID>/` as other EFS pages show. This covers the access that they grant reviewers, `safeguards-data/slab/`, and `review-responses/`, where Anthropic reads their responses to Safety Cases.

To review the file first, read the [Amazon S3 setup files](manage-claude-enterprise-frontier-safeguards-platforms-customer-bucket-setup-files.md#review-only). After your customer confirms that they ran the setup, wait 10 minutes for the grants to take effect, then click **Test setup**. If you closed the dialog box, click **Finish setup** beside the bucket first. You can’t select the bucket for a workspace until the test passes.

To review the file first, read the [Amazon S3 setup files](manage-claude-enterprise-frontier-safeguards-platforms-customer-bucket-setup-files.md#review-only). After your customer confirms that they ran the setup, wait 10 minutes for the grants to take effect, then [activate the bucket](manage-claude-enterprise-frontier-safeguards-external-storage.md#api-activate)[activate the customer’s bucket](manage-claude-enterprise-frontier-safeguards-external-storage.md#gcs-api-activate) as you would your own.

## 2. Optional: Send the key setup instructions

The customer’s key is [separate from the bucket’s key](manage-claude-enterprise-frontier-safeguards-customer-managed-keys.md#if-you-use-your-own-bucket) and protects only data written after [the key takes effect](manage-claude-cmek-how-it-works.md#when-your-key-takes-effect).

Copy or download `customer-key-setup.md`:

customer-key-setup.md





```` shiki
# Set up your own encryption key for Claude

Create a key in your own cloud account, and send its details to the company that
gave you these instructions. That company registers the key with Anthropic, and
Anthropic uses it to encrypt certain data at rest. To learn what the key
protects and what happens if you disable or delete it, see this page:
https://platform.claude.com/docs/en/manage-claude/cmek

Use these two IDs, which tie the key to your account with that company:

- Organization ID: <ORGANIZATION_UUID>
- User profile ID: <USER_PROFILE_ID>

Create a new key with the guide for your cloud. Skip the parts headed "In
Claude" and anything about the Claude Console, because that company handles
those. Wherever the guide asks for your Anthropic organization ID, use the
organization ID above, even if your company has its own. If the guide says to
contact Anthropic, contact that company.

## AWS KMS

1. Follow this guide, with two changes:
   https://platform.claude.com/docs/en/manage-claude/cmek-aws-kms
   - Don't limit the key to specific workspaces.
   - In the key policy, replace the `StringEquals` block with this one:

     ```json
     "StringEquals": {
       "kms:EncryptionContext:anthropic:org_uuid": ["<ORGANIZATION_UUID>"],
       "kms:EncryptionContext:anthropic:user_profile_id": ["<USER_PROFILE_ID>"]
     }
     ```

2. Send back the key's ARN.

## Google Cloud KMS

1. Follow this guide:
   https://platform.claude.com/docs/en/manage-claude/cmek-google-cloud-kms
   Where the guide adds the organization label, also add the label
   `anthropic-efs-user-profile`, set to the user profile ID in lowercase.
2. Send back the key's full resource name.

## Azure Key Vault

1. Follow this guide:
   https://platform.claude.com/docs/en/manage-claude/cmek-azure-key-vault
   Where the guide adds the organization tag, also add the tag
   `anthropic-efs-user-profile`, set to the user profile ID with its capitals
   kept.
2. Send back the vault URI, key name, and tenant ID.
````

Edit it in three places before you send it to your customer:

- Replace every `<ORGANIZATION_UUID>` with the ID of the organization that carries your customers’ traffic, not your [internal organization](manage-claude-enterprise-frontier-safeguards-platforms-internal-organization.md). It’s the UUID on the [organization settings](spending-rate-limits.md) page, without the `org_` prefix.
- Replace every `<USER_PROFILE_ID>` with the customer’s user profile ID.
- Add where to send the details.

## 3. Optional: Check and add the customer’s key



Accept only letters, digits, `:`, `/`, `.`, `-`, and `_` in the key values that a customer sends back. The `ant` CLI treats a value such as `@.env` as a file name and sends that file’s contents.

Anthropic doesn’t check who owns a key, and whoever owns it controls the encryption of your customer’s data. First, confirm that the AWS account, Google Cloud project, or Azure tenant in the values your customer sends back is theirs. Use your own records or a contact you already trust.

Follow **Add key** under **Encryption keys** on the [Data retention](platform-claude-com-playground.md) page, and select **Use this key exclusively for one of your customers**. If that checkbox doesn’t appear, close the dialog box and [add the key with the Admin API](#api-key).

[Create and validate the external key](manage-claude-cmek-admin-api.md#create-validate-attach), and also set `user_profile_id`. Stop before the attach step.

## 4. Create the linked workspace

[What EFS changes and the rule on protected health information](manage-claude-enterprise-frontier-safeguards-platforms-set-up.md#set-up-key-and-bucket) apply here too. Keep three more things in mind:

- You can’t change or remove the workspace’s customer. Never reuse the workspace and its user profile for another customer, or the new customer’s safety data goes to the first customer’s bucket and key.
- The bucket [is tied to your Anthropic organization](manage-claude-enterprise-frontier-safeguards-external-storage.md#before-you-begin)[is tied to your organization](manage-claude-enterprise-frontier-safeguards-external-storage.md#gcs-use-your-bucket-in-a-workspace) from its first successful attach.
- Attaching a key is permanent. You can’t delete Anthropic’s record of the key, even after you archive the workspace and delete the user profile.

If the customer already has a linked workspace, follow [Workspaces already linked to a customer](manage-claude-enterprise-frontier-safeguards-platforms-customer-bucket-setup-files.md#existing-linked-workspace). Otherwise, create a new workspace and move any existing traffic to it.

### Create the workspace

Follow **Create workspace** on the [Workspaces](platform-claude-com-settings-users.md) page. Select **Use this workspace exclusively for one of your customers**, **Enterprise Frontier Safeguards**, their bucket for [both storage settings](manage-claude-enterprise-frontier-safeguards-customer-owned-storage.md#the-two-storage-settings), and any key.

[Create the workspace](manage-claude-enterprise-frontier-safeguards-external-storage.md#api-create-workspace-attached)[Create the workspace](manage-claude-enterprise-frontier-safeguards-external-storage.md#gcs-api-create-workspace-attached) with a credential that can attach storage, and set these fields:

[TABLE]

If the request returns `baa_confirmation_required`, [create the workspace in the Claude Console](#console-workspace) instead.

## 5. Tell your customer what to expect

Tell your customer four things:

- Anthropic doesn’t notify them of a Safety Case, and you can’t respond for them. They set up [alerts for new files](manage-claude-enterprise-frontier-safeguards-safety-case-files.md#alerts) and answer with a [response file](manage-claude-enterprise-frontier-safeguards-safety-case-files.md#response-file), in the [customer’s own folders](#gcs-folders).
- New objects [can take a while to appear](manage-claude-enterprise-frontier-safeguards-external-storage.md#how-long-changes-take)[can take time to appear](manage-claude-enterprise-frontier-safeguards-external-storage.md#confirm-that-objects-arrive) in their bucket.
- If they need more time on a Safety Case, they tell you before its 7-day response period ends, as in [Reach out for help](manage-claude-enterprise-frontier-safeguards-flagged-cases.md#get-help).
- On Claude Platform, their Transcripts leave out your system prompt, tool definitions, MCP server definitions, and output schemas.

## Verify

Before you send real traffic, send test requests with the customer’s user profile ID through the linked workspace to [confirm that the attach took effect](manage-claude-enterprise-frontier-safeguards-external-storage.md#how-long-changes-take)[confirm that objects arrive](manage-claude-enterprise-frontier-safeguards-external-storage.md#confirm-that-objects-arrive). Your customer checks their bucket for the new objects, in the [customer’s own folders](#gcs-folders).

Then, send their requests through the linked workspace, with the [user profile ID on every request](manage-claude-enterprise-frontier-safeguards-platforms-onboard.md#name-the-customer). An unlinked workspace also accepts their requests but applies its own key, bucket, and retention settings to their data.

## Reference



[Bucket lookup and setup files](manage-claude-enterprise-frontier-safeguards-platforms-customer-bucket-setup-files.md)

Find buckets, reuse a linked workspace, and review the files.

[Workspace and platform rules](manage-claude-enterprise-frontier-safeguards-platforms-workspace-rules.md)

Credentials, Access Transparency, and other platforms.

## Related topics



[Use a customer’s own bucket and key](manage-claude-enterprise-frontier-safeguards-platforms-customer-bucket.md)

When it fits, and what your customer can see.



[Manage customers](manage-claude-enterprise-frontier-safeguards-platforms-manage-customers.md)

Approvals, Safety Cases, and failures.

[PreviousCustomer-held bucket](manage-claude-enterprise-frontier-safeguards-platforms-customer-bucket.md)[NextFor your internal organization](manage-claude-enterprise-frontier-safeguards-platforms-internal-organization.md)
