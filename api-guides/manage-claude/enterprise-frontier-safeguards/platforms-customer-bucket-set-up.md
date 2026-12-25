---
title: "Set up a customer's own bucket and key"
source_url: https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket-set-up
description: "Connect a bucket and key that your customer holds, and link a workspace with Enterprise Frontier Safeguards to that customer."
updated: 2026-12-18
---

# Set up a customer's own bucket and key

When a customer holds their own bucket with [Enterprise Frontier Safeguards (EFS)](platforms.md), you register their Amazon S3 (Amazon S3), Google Cloud Storage (Google Cloud Storage) bucket, and they create it and any key. Then, you link a workspace to them.

## Prerequisites

You need:

* **Platform:** Claude Platform. For other platforms, start from [EFS availability](platforms.md#availability).
* **Approved user profile:** You [onboarded the customer](platforms-onboard.md), and Anthropic approved their user profile.
* **Access:** You [checked your organization’s access](platforms-set-up.md#2-check-your-access) to EFS and, if you register a customer’s key, to customer-managed keys.
* **Role:** Organization Admin.
* **Bucket details:** From your customer, a new bucket name, its region, and their AWS account ID (Amazon S3), Google Cloud project number and project ID (Google Cloud Storage).

**Amazon S3:** Before your customer picks a region, send them the [supported AWS regions](external-storage.md#2-create-your-bucket-and-its-kms-key) and the check for an [AWS organization policy that blocks Anthropic](external-storage.md#1-update-your-aws-organizations-policies).

**Google Cloud Storage:** Before your customer picks a region, send them the [supported Cloud Storage regions](external-storage.md#supported-regions) and the [organization policies to check](external-storage.md#1-check-your-google-cloud-organization-policies).

**Admin API:** The calls are those in the [Admin API steps for customer-owned storage](external-storage.md), with the settings on this page. Use a credential from [Authenticate your requests](external-storage.md#authenticate-your-requests) (Amazon S3), [Authenticate your Cloud Storage requests](external-storage.md#authenticate-your-requests) (Google Cloud Storage), not the one for [onboarding calls](platforms-workspace-rules.md#credentials-for-onboarding-calls). A Console Admin API key can register the bucket, but it can’t attach storage or create a workspace with storage attached.

## 1. Connect the customer’s bucket

> [!WARNING]
> Set the customer’s user profile when you connect the bucket. You can’t add it later, and without it, other customers’ data can end up in the bucket.

Before you connect the bucket, read [what your customer can see](platforms-customer-bucket.md#what-your-customer-can-see). During the beta, talk to your Anthropic account team before you attach a customer’s bucket or register their key. The attach can affect whether Transcripts and Safety Cases arrive in your organization’s buckets, including your own.

> **Claude Console:**
>
> With **Organization** selected at the top of the Claude Console’s [Data retention](https://platform.claude.com/data-controls/retention) page, follow **Connect storage** under **Storage destinations**. For a customer’s bucket, the dialog box needs two more things:
>
> * Select **Use this storage destination exclusively for one of your customers** and their user profile. If the checkbox doesn’t appear, cancel and [register the bucket with the Admin API](#1-connect-the-customers-bucket).
> * At **Create in AWS** (Amazon S3), **Create in Google Cloud** (Google Cloud Storage), give your customer what the step shows.

> **Admin API:**
>
> Call `POST /v1/organizations/external_storage` and set `user_profile_id` (java: `userProfileId`; php: `userProfileID`; csharp, go: `UserProfileID`) to the customer’s user profile ID. (**Google Cloud Storage:** Send this sample’s request, but replace its `provider_config` (java, php: `providerConfig`; csharp, go: `ProviderConfig`) with the `gcp` one from [Register your bucket](external-storage.md#register-your-bucket).)
>
> This request sends a Console Admin API key from `$ANTHROPIC_ADMIN_KEY`.
>
> **cURL**
>
> ```bash
> curl https://api.anthropic.com/v1/organizations/external_storage \
>   -H "x-api-key: $ANTHROPIC_ADMIN_KEY" \
>   -H "anthropic-version: 2026-10-21" \
>   -H "anthropic-beta: efs-2026-10-01" \
>   -H "content-type: application/json" \
>   -d '{
>     "display_name": "Example Co retention",
>     "user_profile_id": "uprof_011CZkZCu8hGbp5mYRQgUmz9",
>     "provider_config": {
>       "type": "aws",
>       "account_id": "444455556666",
>       "bucket_name": "exampleco-claude-retention",
>       "region": "us-east-1"
>     }
>   }'
> ```
>
> **CLI**
>
> ```bash
> ant beta:organization:external-storage create \
>   --display-name "Example Co retention" \
>   --user-profile-id uprof_011CZkZCu8hGbp5mYRQgUmz9 \
>   --provider-config '{type: aws, account_id: "444455556666", bucket_name: exampleco-claude-retention, region: us-east-1}'
> ```
>
> **Python**
>
> ```python
> client = anthropic.Anthropic()
>
> storage = client.beta.organization.external_storage.create(
>     display_name="Example Co retention",
>     user_profile_id="uprof_011CZkZCu8hGbp5mYRQgUmz9",
>     provider_config={
>         "type": "aws",
>         "account_id": "444455556666",
>         "bucket_name": "exampleco-claude-retention",
>         "region": "us-east-1",
>     },
> )
>
> print(f"id: {storage.id}")
> print(f"status: {storage.status.type}")
> ```
>
> **TypeScript**
>
> ```typescript
> const client = new Anthropic();
>
> const storage = await client.beta.organization.externalStorage.create({
>   display_name: "Example Co retention",
>   user_profile_id: "uprof_011CZkZCu8hGbp5mYRQgUmz9",
>   provider_config: {
>     type: "aws",
>     account_id: "444455556666",
>     bucket_name: "exampleco-claude-retention",
>     region: "us-east-1"
>   }
> });
>
> console.log(`id: ${storage.id}`);
> console.log(`status: ${storage.status.type}`);
> ```
>
> **C#**
>
> ```csharp
> using Anthropic.Models.Beta.Organization.ExternalStorage;
>
> AnthropicClient client = new();
>
> var storage = await client.Beta.Organization.ExternalStorage.Create(new()
> {
>     DisplayName = "Example Co retention",
>     UserProfileID = "uprof_011CZkZCu8hGbp5mYRQgUmz9",
>     ProviderConfig = new BetaAwsExternalStorageConfigParam
>     {
>         AccountID = "444455556666",
>         BucketName = "exampleco-claude-retention",
>         Region = "us-east-1",
>     },
> });
>
> Console.WriteLine($"id: {storage.ID}");
> Console.WriteLine($"status: {storage.Status.Type.Raw()}");
> ```
>
> **Go**
>
> ```go
> client := anthropic.NewClient()
>
> storage, err := client.Beta.Organization.ExternalStorage.New(
> 	context.Background(),
> 	anthropic.BetaOrganizationExternalStorageNewParams{
> 		DisplayName:   anthropic.String("Example Co retention"),
> 		UserProfileID: anthropic.String("uprof_011CZkZCu8hGbp5mYRQgUmz9"),
> 		ProviderConfig: anthropic.BetaOrganizationExternalStorageNewParamsProviderConfigUnion{
> 			OfAWS: &anthropic.BetaAWSExternalStorageConfigParam{
> 				AccountID:  "444455556666",
> 				BucketName: "exampleco-claude-retention",
> 				Region:     "us-east-1",
> 			},
> 		},
> 	},
> )
> if err != nil {
> 	log.Fatal(err)
> }
>
> fmt.Printf("id: %s\n", storage.ID)
> fmt.Printf("status: %s\n", storage.Status.Type)
> ```
>
> **Java**
>
> ```java
> import com.anthropic.models.beta.organization.externalstorage.BetaAwsExternalStorageConfigParam;
> import com.anthropic.models.beta.organization.externalstorage.ExternalStorageCreateParams;
>
> void main() {
>     AnthropicClient client = AnthropicOkHttpClient.fromEnv();
>
>     var params = ExternalStorageCreateParams.builder()
>         .displayName("Example Co retention")
>         .userProfileId("uprof_011CZkZCu8hGbp5mYRQgUmz9")
>         .providerConfig(BetaAwsExternalStorageConfigParam.builder()
>             .accountId("444455556666")
>             .bucketName("exampleco-claude-retention")
>             .region("us-east-1")
>             .build())
>         .build();
>     var storage = client.beta().organization().externalStorage().create(params);
>
>     IO.println("id: " + storage.id());
>     IO.println("status: " + storage.status().type());
> }
> ```
>
> **PHP**
>
> ```php
> $client = new Client();
>
> $storage = $client->beta->organization->externalStorage->create(
>     displayName: 'Example Co retention',
>     userProfileID: 'uprof_011CZkZCu8hGbp5mYRQgUmz9',
>     providerConfig: [
>         'type' => 'aws',
>         'accountID' => '444455556666',
>         'bucketName' => 'exampleco-claude-retention',
>         'region' => 'us-east-1',
>     ],
> );
>
> echo "id: {$storage->id}\n";
> echo "status: {$storage->status->type}\n";
> ```
>
> **Ruby**
>
> ```ruby
> client = Anthropic::Client.new
>
> storage = client.beta.organization.external_storage.create(
>   display_name: "Example Co retention",
>   user_profile_id: "uprof_011CZkZCu8hGbp5mYRQgUmz9",
>   provider_config: {
>     type: :aws,
>     account_id: "444455556666",
>     bucket_name: "exampleco-claude-retention",
>     region: "us-east-1"
>   }
> )
>
> puts "id: #{storage.id}"
> puts "status: #{storage.status.type}"
> ```
>
> **Rust**
>
> ```rust
> // cargo add anthropic --features admin
> use anthropic::{
>     Client,
>     types::beta::organization::external_storage::{
>         BetaAwsExternalStorageConfigParam, ExternalStorageCreateParams,
>     },
> };
>
> #[tokio::main]
> async fn main() -> anthropic::Result<()> {
>     let client = Client::from_env()?;
>
>     let provider_config = BetaAwsExternalStorageConfigParam::builder()
>         .account_id("444455556666")
>         .bucket_name("exampleco-claude-retention")
>         .region("us-east-1")
>         .build();
>     let params = ExternalStorageCreateParams::new(provider_config)
>         .display_name("Example Co retention")
>         .user_profile_id("uprof_011CZkZCu8hGbp5mYRQgUmz9");
>     let external_storage = client.beta().organization().external_storage();
>     let storage = external_storage.create(params).await?;
>
>     println!("id: {}", storage.id);
>     println!("status: {}", storage.status.kind());
>     Ok(())
> }
> ```
>
> Then, [get the setup file and its commands](external-storage.md#get-your-setup-file) (Amazon S3), [get the Terraform file and commands](external-storage.md#get-the-terraform-file) (Google Cloud Storage) from the Claude Console for your customer to run.

> **Google Cloud Storage:**
>
> Give your customer the [Cloud Storage setup steps](external-storage.md), the Terraform file, and the two `terraform` commands from the Console, which carry their user profile ID. Tell them two things:
>
> * They do only the Google Cloud steps, with the file and commands that you give them. The rest of that page is yours, and they bring failures to you.
> * Their folders are under `<organization ID>/<user profile ID>/`, not `<organization ID>/` as other EFS pages show. This covers the access that they grant reviewers, `safeguards-data/slab/`, and `review-responses/`, where Anthropic reads their responses to Safety Cases.

**Claude Console:** (**Amazon S3:** To review the file first, read the [Amazon S3 setup files](platforms-customer-bucket-setup-files.md#amazon-s3-setup-files).) After your customer confirms that they ran the setup, wait 10 minutes for the grants to take effect, then (Google Cloud Storage) click **Test setup**. If you closed the dialog box, click **Finish setup** beside the bucket first. You can’t select the bucket for a workspace until the test passes.

**Admin API:** (**Amazon S3:** To review the file first, read the [Amazon S3 setup files](platforms-customer-bucket-setup-files.md#amazon-s3-setup-files).) After your customer confirms that they ran the setup, wait 10 minutes for the grants to take effect, then (Google Cloud Storage) [activate the bucket](external-storage.md#4-activate-your-bucket) (Amazon S3), [activate the customer’s bucket](external-storage.md#activate-your-bucket) (Google Cloud Storage) as you would your own.

## 2. Optional: Send the key setup instructions

The customer’s key is [separate from the bucket’s key](customer-managed-keys.md#if-you-use-customer-owned-storage) and protects only data written after [the key takes effect](../cmek-how-it-works.md#when-your-key-takes-effect).

Copy or download `customer-key-setup.md`:

**`customer-key-setup.md`**

````markdown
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

* Replace every `<ORGANIZATION_UUID>` with the ID of the organization that carries your customers’ traffic, not your [internal organization](platforms-internal-organization.md). It’s the UUID on the [organization settings](https://platform.claude.com/settings/organization) page, without the `org_` prefix.
* Replace every `<USER_PROFILE_ID>` with the customer’s user profile ID.
* Add where to send the details.

## 3. Optional: Check and add the customer’s key

> **Admin API:**
>
> > **Warning:** Accept only letters, digits, `:`, `/`, `.`, `-`, and `_` in the key values that a customer sends back. The `ant` CLI treats a value such as `@.env` as a file name and sends that file’s contents.

Anthropic doesn’t check who owns a key, and whoever owns it controls the encryption of your customer’s data. First, confirm that the AWS account, Google Cloud project, or Azure tenant in the values your customer sends back is theirs. Use your own records or a contact you already trust.

**Claude Console:** Follow **Add key** under **Encryption keys** on the [Data retention](https://platform.claude.com/data-controls/retention) page, and select **Use this key exclusively for one of your customers**. If that checkbox doesn’t appear, close the dialog box and [add the key with the Admin API](#3-optional-check-and-add-the-customers-key).

**Admin API:** [Create and validate the external key](../cmek-admin-api.md#create-validate-and-attach-the-key), and also set `user_profile_id` (java: `userProfileId`; php: `userProfileID`; csharp, go: `UserProfileID`). Stop before the attach step.

## 4. Create the linked workspace

Before you create the workspace, read [what EFS changes and the rule against protected health information](platforms-set-up.md#4-create-the-workspace-that-has-efs-on). One change is that [Access Transparency](platforms-workspace-rules.md#when-and-where-access-transparency-turns-on) turns on permanently for the workspace. Keep three more things in mind:

* You can’t change or remove the workspace’s customer. Never reuse the workspace and its user profile for another customer, or the new customer’s safety data goes to the first customer’s bucket and key.
* The bucket [is tied to your Anthropic organization](external-storage.md#before-you-begin) (Amazon S3), [is tied to your organization](external-storage.md#3-use-your-cloud-storage-bucket-in-a-workspace) (Google Cloud Storage) from its first successful attach.
* Attaching a key is permanent. You can’t delete Anthropic’s record of the key, even after you archive the workspace and delete the user profile.

If the customer already has a linked workspace, follow [Workspaces already linked to a customer](platforms-customer-bucket-setup-files.md#workspaces-already-linked-to-a-customer). Otherwise, create a new workspace and move any existing traffic to it.

### Create the workspace

**Claude Console:** Follow **Create workspace** on the [Workspaces](https://platform.claude.com/settings/workspaces) page. Select **Use this workspace exclusively for one of your customers**, **Enterprise Frontier Safeguards**, their bucket for [both storage settings](customer-owned-storage.md#the-two-storage-settings), and any key.

> **Admin API:**
>
> [Create the workspace](external-storage.md#create-a-workspace-with-your-bucket-already-attached) (Amazon S3), [Create the workspace](external-storage.md#attach-your-bucket-to-a-workspace) (Google Cloud Storage) with a credential that can attach storage, and set these fields:
>
> | Field | Value |
> | --- | --- |
> | `user_profile_id` (java: `userProfileId`; php: `userProfileID`; csharp, go: `UserProfileID`) | The customer’s user profile ID, which [links the workspace](../user-profiles/attribute-requests.md#if-a-workspace-has-a-user-profile-attached) |
> | `safeguards_storage` (java, php: `safeguardsStorage`; csharp, go: `SafeguardsStorage`)<br>`transcripts_storage` (java, php: `transcriptsStorage`; csharp, go: `TranscriptsStorage`) | The bucket that you registered, in both |
> | `external_key_id` (java: `externalKeyId`; php: `externalKeyID`; csharp, go: `ExternalKeyID`) | The key, if you registered one |
>
> If the request returns `baa_confirmation_required`, [create the workspace in the Claude Console](#create-the-workspace) instead.

## 5. Tell your customer what to expect

Tell your customer four things:

* Anthropic doesn’t notify them of a Safety Case, and you can’t respond for them. They set up [alerts for new files](safety-case-files.md#alerts-for-new-files) and answer with a [response file](safety-case-files.md#response-file), in the [customer’s own folders](#1-connect-the-customers-bucket) (Google Cloud Storage).
* New objects [can take a while to appear](external-storage.md#confirm-that-the-change-took-effect) (Amazon S3), [can take time to appear](external-storage.md#confirm-that-objects-arrive) (Google Cloud Storage) in their bucket.
* If they need more time on a Safety Case, they tell you before its 7-day response period ends, as in [Reach out for help](flagged-cases.md#reach-out-for-help).
* On Claude Platform, their Transcripts leave out your system prompt, tool definitions, MCP server definitions, and output schemas.

## Verify

Before you send real traffic, send test requests with the customer’s user profile ID through the linked workspace to [confirm that the attach took effect](external-storage.md#confirm-that-the-change-took-effect) (Amazon S3), [confirm that objects arrive](external-storage.md#confirm-that-objects-arrive) (Google Cloud Storage). Your customer checks their bucket for the new objects, in the [customer’s own folders](#1-connect-the-customers-bucket) (Google Cloud Storage).

Then, send their requests through the linked workspace, with the [user profile ID on every request](platforms-onboard.md#4-add-the-user-profile-id-to-every-request). An unlinked workspace also accepts their requests but applies its own key, bucket, and retention settings to their data.

## Reference

- [Bucket lookup and setup files](platforms-customer-bucket-setup-files.md): Find buckets, reuse a linked workspace, and review the files.
- [Workspace and platform rules](platforms-workspace-rules.md): Credentials, Access Transparency, and other platforms.

## Related topics

- [Use a customer’s own bucket and key](platforms-customer-bucket.md): When it fits, and what your customer can see.
- [Manage customers](platforms-manage-customers.md): Approvals, Safety Cases, and failures.
