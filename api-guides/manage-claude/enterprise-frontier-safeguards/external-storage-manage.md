---
title: "Manage customer-owned storage"
source_url: https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/external-storage-manage
description: "Check your bucket's status, fix the bucket if it stops working, and change or stop using it."
updated: 2026-12-18
---

# Manage customer-owned storage

> [!WARNING]
> Enterprise Frontier Safeguards is in beta. It’s available under your agreement with Anthropic, such as the Internal use only terms, the [Commercial Terms of Service](../../../company/legal/commercial-terms.md), and the [Service Specific Terms](../../../company/legal/service-specific-terms.md).

Use this page after a workspace uses [customer-owned storage](customer-owned-storage.md) with [Enterprise Frontier Safeguards](overview.md) (EFS). It covers how to check your bucket’s status, fix the bucket if it stops working, and change or stop using it.

## Bucket statuses

Find each bucket’s status under **Storage destinations** on the [Data retention](https://platform.claude.com/data-controls/retention) page in the Claude Console, with **Organization** selected at the top:

| Status | Meaning |
| --- | --- |
| **Needs setup** | [**Test setup**](external-storage.md#test-the-setup) (Amazon S3), [**Test setup**](external-storage.md#2-create-and-test-the-bucket) (Google Cloud Storage) hasn’t passed. |
| **Ready** | Your bucket passed **Test setup**, and no workspace uses it. |
| **Active** | A workspace is set to use it. |
| **Failed last check** | The most recent check didn’t pass. See [If your bucket stops working](#if-your-bucket-stops-working). |
| **Draining** | No workspace uses it now, but one did. (**Amazon S3:** [Keep your bucket, and Anthropic’s access to it](#change-or-stop-using-your-bucket).) (**Google Cloud Storage:** [Keep your bucket, and Anthropic’s access to it](external-storage.md#stop-using-your-bucket).) |
| **Deleting** | (**Amazon S3:** Anthropic is [finishing a delete](#delete-a-storage-destination) of this storage destination.) (**Google Cloud Storage:** Anthropic is finishing a delete of this storage destination.) You can’t use it. |

Anthropic checks a bucket before a workspace first uses it. Once a day, Anthropic also checks each bucket that a workspace uses or that shows as **Draining**. The daily check can pass while your bucket’s IAM roles for [Transcripts and Safety Cases](customer-owned-storage.md) fail.

If the daily check is inconclusive, the status and the last-checked time don’t change, even if your bucket has stopped working. A **Draining** bucket stays **Draining** even if it fails the check.

If a check fails, even for a **Draining** bucket, Anthropic usually emails the members of your organization who can manage encryption keys. On [Claude Models on Google Cloud (Anthropic managed)](../../build-with-claude/google-cloud/anthropic-managed.md#set-up-your-account) and [Claude Platform on AWS](../../build-with-claude/claude-platform-on-aws.md#set-up-your-account), Anthropic instead usually emails the person who completed your organization’s setup.

> **Admin API:**
>
> ## Check your bucket
>
> *Applies to: Amazon S3*
>
> These Admin API requests use the credentials in [Authenticate your requests](external-storage.md#authenticate-your-requests) on Set up customer-owned storage.
>
> Get one bucket to see its status:
>
> **cURL**
>
> ```bash
> curl https://api.anthropic.com/v1/organizations/external_storage/estrg_01SDCCSbTxrXDpWc1phhtcfK \
>   -H "authorization: Bearer $ANTHROPIC_AUTH_TOKEN" \
>   -H "anthropic-version: 2026-10-21" \
>   -H "anthropic-beta: efs-2026-10-01"
> ```
>
> **CLI**
>
> ```bash
> ant beta:organization:external-storage retrieve \
>   --external-storage-id estrg_01SDCCSbTxrXDpWc1phhtcfK
> ```
>
> **Python**
>
> ```python
> client = anthropic.Anthropic()
>
> storage = client.beta.organization.external_storage.retrieve(
>     "estrg_01SDCCSbTxrXDpWc1phhtcfK"
> )
>
> print(f"status: {storage.status.type}")
> ```
>
> **TypeScript**
>
> ```typescript
> const client = new Anthropic();
>
> const storage = await client.beta.organization.externalStorage.retrieve(
>   "estrg_01SDCCSbTxrXDpWc1phhtcfK"
> );
>
> console.log(`status: ${storage.status.type}`);
> ```
>
> **C#**
>
> ```csharp
> AnthropicClient client = new();
>
> var storage = await client.Beta.Organization.ExternalStorage.Retrieve(
>     "estrg_01SDCCSbTxrXDpWc1phhtcfK"
> );
>
> Console.WriteLine($"status: {storage.Status.Type.Raw()}");
> ```
>
> **Go**
>
> ```go
> client := anthropic.NewClient()
>
> storage, err := client.Beta.Organization.ExternalStorage.Get(
> 	context.Background(),
> 	"estrg_01SDCCSbTxrXDpWc1phhtcfK",
> 	anthropic.BetaOrganizationExternalStorageGetParams{},
> )
> if err != nil {
> 	log.Fatal(err)
> }
>
> fmt.Printf("status: %s\n", storage.Status.Type)
> ```
>
> **Java**
>
> ```java
> AnthropicClient client = AnthropicOkHttpClient.fromEnv();
>
> var storage = client.beta().organization().externalStorage()
>     .retrieve("estrg_01SDCCSbTxrXDpWc1phhtcfK");
>
> IO.println("status: " + storage.status().type());
> ```
>
> **PHP**
>
> ```php
> $client = new Client();
>
> $storage = $client->beta->organization->externalStorage->retrieve(
>     externalStorageID: 'estrg_01SDCCSbTxrXDpWc1phhtcfK',
> );
>
> echo "status: {$storage->status->type}\n";
> ```
>
> **Ruby**
>
> ```ruby
> client = Anthropic::Client.new
>
> storage = client.beta.organization.external_storage.retrieve("estrg_01SDCCSbTxrXDpWc1phhtcfK")
>
> puts "status: #{storage.status.type}"
> ```
>
> **Rust**
>
> ```rust
> // cargo add anthropic --features admin
> let client = Client::from_env()?;
>
> let external_storage = client.beta().organization().external_storage();
> let storage = external_storage
>     .retrieve("estrg_01SDCCSbTxrXDpWc1phhtcfK")
>     .await?;
>
> println!("status: {}", storage.status.kind());
> ```
>
> To list all your buckets, call `GET /v1/organizations/external_storage`. Results come newest first, 20 per page, or up to 1,000 per page if you pass `?limit=`. To get the next page, pass the response’s `next_page` as `?page=`.
>
> `status.type` tells you where your bucket is in its lifecycle. Each value matches a status the Claude Console shows under [Bucket statuses](#bucket-statuses):
>
> | API status | Console status | Meaning |
> | --- | --- | --- |
> | `pending_configuration` | Needs setup | Registered, not yet activated. |
> | `available` | Ready | Activated, and no workspace uses it. |
> | `active` | Active | At least one workspace is set to use it. |
> | `draining` | Draining | No workspace uses it now, but at least one did before. Keep your bucket, and Anthropic’s access to it, as [Change or stop using your bucket](#change-or-stop-using-your-bucket) describes. |
>
> For `available`, `active`, and `draining`, `status` also has two fields. `healthy` says whether your bucket passed its latest check, and `last_checked_at` says when that check ran. For `draining`, it also has `removal_started`, which is `true` once a delete has begun. The Claude Console then shows **Deleting**. For `available` and `active`, a `healthy` value of `false` shows as **Failed last check** in the Claude Console. See [If your bucket stops working](#if-your-bucket-stops-working).
>
> `healthy` and `last_checked_at` are set when your bucket is activated, and when it passes Anthropic’s check before it’s attached as `safeguards_storage`. On Claude Platform, the daily check also sets them when it reaches a result (see [Bucket statuses](#bucket-statuses)). If a day’s check reaches no result, they stay as they were, so `healthy` can stay `true` even if your bucket stops working. Don’t rely on these fields alone. To notice a failure, watch for new objects under `slab/` or `safeguards-data/slab/` while you send requests.

## If your bucket stops working

> **Amazon S3:**
>
> To fix a bucket that stops working, check [your bucket’s status](#bucket-statuses), then restore your bucket or its IAM roles as this section describes.
>
> If you selected your storage destination for a workspace in the last few hours and nothing has arrived under `slab/` or `safeguards-data/slab/`, [the change might not have taken effect](external-storage.md#confirm-that-the-change-took-effect).
>
> While Anthropic can’t write to a bucket that holds [Sealed Safety Data](customer-owned-storage.md#whats-stored-and-where), the following happens:
>
> * **Requests:** Requests keep working during a grace period of up to 24 hours. After that, Anthropic might refuse requests to the workspace.
> * **Your Sealed Safety Data:** Anthropic retries writes for a limited time. It doesn’t send the data to Anthropic-managed storage instead.
>
> To avoid losing data, keep the following in mind:
>
> * To notice a failure, watch for new objects under `slab/` or `safeguards-data/slab/` while you send requests. Don’t wait for an email about a failure, and don’t rely on [your bucket’s status](#bucket-statuses) alone.
> * Restore your bucket as soon as you can. If Anthropic can’t write to your bucket for more than about an hour, tell your Anthropic account team at once, and again when your bucket works. After you restore your bucket, Anthropic has to run a recovery, which isn’t guaranteed to succeed.
> * On Claude Platform, about 72 hours after Sealed Safety Data was sent, Anthropic deletes whatever it hasn’t recovered. On Claude Platform on AWS, the time can be shorter, so tell your Anthropic account team as soon as you notice a failure.
>
> How you restore your bucket depends on what changed:
>
> * **The IAM roles:** If something removed Anthropic’s access to your bucket, restore the roles exactly as they were.
>
>   * **CloudFormation:** Don’t delete or update your stack, and don’t create a second stack for this bucket. Instead, contact your Anthropic account team at once.
>   * **Terraform:** Run the apply command from the header of your bucket’s Terraform file again, in the same folder as before, with the same region and values. If you don’t have the folder, contact your Anthropic account team at once.
>   * **Your own tooling:** Create the roles again with the same names, and with the trust policies and permissions in the file from the **Connect storage** dialog. If you didn’t keep that file, contact your Anthropic account team.
>
> * **Your bucket’s KMS key, if someone disabled it:** Enable it again.
>
> * **Your bucket’s KMS key, if someone scheduled its deletion:** Cancel the deletion before the chosen waiting period of 7 to 30 days ends. Then, enable the key, because AWS leaves it disabled. After the waiting period, AWS KMS deletes the key, and nobody can read what it encrypted.
>
> * **An AWS organization policy:** If a policy now keeps Anthropic out, [add Anthropic’s AWS account to it](external-storage.md#add-anthropics-aws-account-to-the-policy).
>
> * **Your customer-managed key, if the workspace has one:** Follow [If your key stops working](customer-managed-keys.md#if-your-key-stops-working).
>
> If your roles have fixed names, such as `anthropic-efs-ingest`, restore that same setup, as this list describes. Don’t move it to a different setup file. For reference, use the file you deployed.

**Google Cloud Storage:** See [If your Cloud Storage bucket stops working](external-storage.md#if-your-bucket-stops-working). (**Admin API:** To get your bucket’s status, see [Check your bucket’s status](external-storage.md#check-your-buckets-status).)

## Change or stop using your bucket

*Applies to: Amazon S3*

To move to a new bucket or to stop using your bucket, follow the steps in this section. Either way, keep your old bucket, and Anthropic’s access to it, until everything in your bucket is past [the retention period](customer-owned-storage.md#how-long-sealed-safety-data-stays) and your bucket is no longer listed under [**Storage destinations**](#bucket-statuses). [Some objects stay in your bucket](#what-removes-data-from-your-bucket) after that.

Before you change or remove a workspace’s bucket, [respond to its open Safety Cases](flagged-cases.md#respond-to-a-safety-case) and [wait until they close](flagged-cases.md#after-you-respond). If you change or remove the bucket first, Anthropic might not read your [response file](safety-case-files.md#response-file).

While your bucket shows as **Draining**, keep the bucket, its versioning, its lifecycle rules, its KMS key, and its IAM roles in place. **Draining** doesn’t end by itself. It ends when you [delete the storage destination](#delete-a-storage-destination) or select the bucket for a workspace again. If you can’t delete it, talk to your Anthropic account team before you remove Anthropic’s access. On Claude Platform on AWS, you can’t delete a storage destination once a workspace has used it, so it keeps showing as **Draining**. Plan to keep your bucket and Anthropic’s access to it.

For as long as you keep your bucket, don’t disable its KMS key or schedule the key’s deletion. If you do, writes to your bucket and reads from it start to fail, so [restore the key](#if-your-bucket-stops-working).

If you delete a bucket that a workspace has used, don’t create it again under the same name while its storage destination is listed. [Set up a new bucket](#change-your-bucket) with a new name instead.

### Change your bucket

*Applies to: Amazon S3*

To move your workspaces to a new bucket, follow these steps. To move to a Google Cloud Storage bucket instead, talk to your Anthropic account team, because [Anthropic limits the number of buckets](external-storage.md#3-use-your-cloud-storage-bucket-in-a-workspace). On Claude Platform on AWS, ask your Anthropic account team before you change your bucket.

> [!WARNING]
> The move doesn’t take effect right away, as [Confirm that the change took effect](external-storage.md#confirm-that-the-change-took-effect) describes. New Sealed Safety Data can still go to your old bucket for a while, even after objects arrive in your new one. Keep your old bucket, and Anthropic’s access to it, as [Change or stop using your bucket](#change-or-stop-using-your-bucket) describes. If you remove either early, you can lose new data.

1. [Create and connect your new bucket](external-storage.md#create-and-connect-your-bucket). Create it with a stack of its own or, with Terraform, in a folder of its own. Don’t update your existing stack to point at a new bucket, or Anthropic loses access to your old bucket while it still holds your data.
2. In each workspace that uses your old bucket, [select your new bucket](setup-console.md#3-turn-on-efs-for-a-workspace) under **Sealed Safety Data storage** in the Claude Console. Don’t take your old bucket off the workspace first, or new Sealed Safety Data can go to Anthropic-managed storage. If the workspace also uses your old bucket under **Safety Case and Transcript storage**, select your new bucket under that setting too. Then, save.

**Admin API:** At step 1, [register](external-storage.md#register-your-bucket) and [activate](external-storage.md#4-activate-your-bucket) your new bucket. At step 2, [send the attach request](external-storage.md#attach-your-bucket-to-a-workspace) with your new bucket’s ID instead. If `transcripts_storage` names your old bucket, set it to the new bucket’s ID in the same request.

### Stop using your bucket

*Applies to: Claude Console*

To stop using your bucket, take it off each workspace first, and remove Anthropic’s access to your bucket last. A workspace that stops sending Sealed Safety Data to your bucket leaves EFS.

**1. Take your bucket off each workspace**

On the workspace’s [Data retention](https://platform.claude.com/data-controls/retention) page, select a card other than **Enterprise Frontier Safeguards**, and save. By default, the **Anthropic managed** card turns [Anthropic Human Review](human-review-and-access-transparency.md#turn-off-anthropic-human-review) back on. The [Glossary](faq.md#glossary) describes each card.

To stop only Transcripts and Safety Cases, select **Not copied to your storage** under **Safety Case and Transcript storage** instead. If the bucket still receives Sealed Safety Data, don’t follow the rest of these steps.

**2. Keep your bucket while it drains**

Once you’ve taken it off every workspace, your bucket shows as **Draining** in **Storage destinations**. Keep your bucket, and Anthropic’s access to it, while the status is **Draining**. To end **Draining**, [delete the storage destination](#delete-a-storage-destination). On Claude Platform on AWS, your bucket stays **Draining**, so plan to keep it and Anthropic’s access to it. Don’t do the next step until the delete finishes or your Anthropic account team tells you to. Transcripts and Safety Cases already in your bucket stay there until your bucket’s lifecycle rules expire them. See [What’s in the bucket](safety-case-files.md#whats-in-the-bucket).

**3. Remove Anthropic’s access**

To remove Anthropic’s access, remove your bucket’s IAM roles with the tool you used to create them. After you remove Anthropic’s access, Sealed Safety Data stays in your bucket until you delete it.

**CloudFormation**

Delete your bucket’s stack. The stack’s name is in your deploy command: `anthropic-storage-<RoleDigest>`, or `anthropic-storage-<organization ID>` for a setup with fixed role names. Deleting the stack keeps your bucket and its key.

**Terraform**

Remove only your bucket’s roles and their policies, so that you keep your data. In the folder that holds your bucket’s Terraform file, run the removal command from the Terraform file’s header with the region and the values you used at setup.

Expect warnings about `-target`. Check that every resource that the plan lists is an `aws_iam_role` or an `aws_iam_role_policy`, then type `yes`. A later apply creates the roles again.

**Your own tooling**

Delete that bucket’s IAM roles.

> [!WARNING]
> Once the roles are gone, don’t select your bucket for a workspace again until they’re back. On Claude Platform on AWS, or if your roles have fixed names, Anthropic doesn’t check a **Draining** bucket before the save, so the save can succeed even though Anthropic can’t write to your bucket. If you used CloudFormation, deploying the template again doesn’t restore Anthropic’s access, so contact your Anthropic account team before you select your bucket.

### Stop using your bucket

*Applies to: Admin API*

These Admin API requests use the credentials in [Authenticate your requests](external-storage.md#authenticate-your-requests) on Set up customer-owned storage.

To stop using your bucket, follow these steps in order:

1. Detach your bucket from each workspace.
2. Keep your bucket while it drains.
3. Delete its External Storage.
4. [Remove Anthropic’s access](#remove-anthropics-access).

To detach your bucket from a workspace, set each storage field that names your bucket to type `internal`. The fields are `inference_data_privacy.safeguards_storage` and `inference_data_privacy.transcripts_storage`, and you can set both in the same request. If you set `safeguards_storage` to type `internal`, the workspace comes off EFS. Once the change takes effect, its new Sealed Safety Data goes to Anthropic-managed storage, unless the workspace returns to Legacy Zero Data Retention (ZDR). Anthropic might refuse a detach that leaves [Anthropic Human Review](human-review-and-access-transparency.md#turn-off-anthropic-human-review) off. So, the following request also sets `inference_data_privacy.human_review` to type `enabled`, which turns Anthropic Human Review back on:

**cURL**

```bash
curl https://api.anthropic.com/v1/organizations/workspaces/wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ \
  -H "authorization: Bearer $ANTHROPIC_AUTH_TOKEN" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: efs-2026-10-01" \
  -H "content-type: application/json" \
  -d '{
    "inference_data_privacy": {
      "safeguards_storage": {
        "type": "internal"
      },
      "human_review": {
        "type": "enabled"
      }
    }
  }'
```

**CLI**

```bash
ant beta:organization:workspaces update \
  --workspace-id wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ \
  --beta efs-2026-10-01 <<YAML
inference_data_privacy:
  safeguards_storage:
    type: internal
  human_review:
    type: enabled
YAML
```

**Python**

```python
client = anthropic.Anthropic()

workspace = client.beta.organization.workspaces.update(
    "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ",
    inference_data_privacy={
        "safeguards_storage": {"type": "internal"},
        "human_review": {"type": "enabled"},
    },
    betas=["efs-2026-10-01"],
)

privacy = workspace.inference_data_privacy
if privacy and privacy.safeguards_storage:
    print(f"safeguards_storage: {privacy.safeguards_storage.type}")
```

**TypeScript**

```typescript
const client = new Anthropic();

const workspace = await client.beta.organization.workspaces.update(
  "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ",
  {
    inference_data_privacy: {
      safeguards_storage: { type: "internal" },
      human_review: { type: "enabled" }
    },
    betas: ["efs-2026-10-01"]
  }
);

const type = workspace.inference_data_privacy?.safeguards_storage?.type;
console.log(`safeguards_storage: ${type}`);
```

**C#**

```csharp
using Anthropic.Models.Beta.Organization.Workspaces;

AnthropicClient client = new();

var workspace = await client.Beta.Organization.Workspaces.Update(
    "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ",
    new()
    {
        InferenceDataPrivacy = new()
        {
            SafeguardsStorage = new BetaInternalStorageParam(),
            HumanReview = new() { Type = BetaAnthropicHumanReviewParamType.Enabled },
        },
        Betas = ["efs-2026-10-01"],
    }
);

var type = workspace.InferenceDataPrivacy?.SafeguardsStorage?.Type.Raw();
Console.WriteLine($"safeguards_storage: {type}");
```

**Go**

```go
client := anthropic.NewClient()

internal := anthropic.NewBetaInternalStorageParam()
workspace, err := client.Beta.Organization.Workspaces.Update(
	context.Background(),
	"wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ",
	anthropic.BetaOrganizationWorkspaceUpdateParams{
		InferenceDataPrivacy: anthropic.BetaInferenceDataPrivacyUpdateParam{
			SafeguardsStorage: anthropic.BetaStorageMemberParamUnion{OfInternal: &internal},
			HumanReview: anthropic.BetaAnthropicHumanReviewParam{
				Type: anthropic.BetaAnthropicHumanReviewParamTypeEnabled,
			},
		},
		Betas: []anthropic.AnthropicBeta{"efs-2026-10-01"},
	},
)
if err != nil {
	log.Fatal(err)
}

fmt.Printf("safeguards_storage: %s\n", workspace.InferenceDataPrivacy.SafeguardsStorage.Type)
```

**Java**

```java
import com.anthropic.models.beta.organization.workspaces.BetaAnthropicHumanReviewParam;
import com.anthropic.models.beta.organization.workspaces.BetaInferenceDataPrivacyUpdateParam;
import com.anthropic.models.beta.organization.workspaces.BetaInternalStorageParam;
import com.anthropic.models.beta.organization.workspaces.WorkspaceUpdateParams;

void main() {
    AnthropicClient client = AnthropicOkHttpClient.fromEnv();

    var params = WorkspaceUpdateParams.builder()
        .inferenceDataPrivacy(BetaInferenceDataPrivacyUpdateParam.builder()
            .safeguardsStorage(BetaInternalStorageParam.builder().build())
            .humanReview(BetaAnthropicHumanReviewParam.builder()
                .type(BetaAnthropicHumanReviewParam.Type.ENABLED)
                .build())
            .build())
        .addBeta("efs-2026-10-01")
        .build();
    var workspace = client.beta().organization().workspaces()
        .update("wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ", params);

    IO.println("safeguards_storage: " + workspace.inferenceDataPrivacy()
        .flatMap(privacy -> privacy.safeguardsStorage())
        .map(storage -> storage.type().asString())
        .orElse(null));
}
```

**PHP**

```php
$client = new Client();

$workspace = $client->beta->organization->workspaces->update(
    workspaceID: 'wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ',
    inferenceDataPrivacy: [
        'safeguardsStorage' => ['type' => 'internal'],
        'humanReview' => ['type' => 'enabled'],
    ],
    betas: ['efs-2026-10-01'],
);

echo "safeguards_storage: {$workspace->inferenceDataPrivacy?->safeguardsStorage?->type}\n";
```

**Ruby**

```ruby
client = Anthropic::Client.new

workspace = client.beta.organization.workspaces.update(
  "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ",
  inference_data_privacy: {
    safeguards_storage: {
      type: :internal
    },
    human_review: {
      type: :enabled
    }
  },
  betas: ["efs-2026-10-01"]
)

puts "safeguards_storage: #{workspace.inference_data_privacy&.safeguards_storage&.type}"
```

**Rust**

```rust
use anthropic::{
    Client,
    types::beta::{
        AnthropicBeta,
        organization::workspaces::{
            BetaAnthropicHumanReviewParam, BetaAnthropicHumanReviewParamType,
            BetaInferenceDataPrivacyUpdateParam, BetaStorageMemberParam, WorkspaceUpdateParams,
        },
    },
};

#[tokio::main]
async fn main() -> anthropic::Result<()> {
    let client = Client::from_env()?;

    let storage = BetaStorageMemberParam::internal();
    let review = BetaAnthropicHumanReviewParam::new(BetaAnthropicHumanReviewParamType::Enabled);
    let privacy = BetaInferenceDataPrivacyUpdateParam::new()
        .safeguards_storage(storage)
        .human_review(review);
    let params = WorkspaceUpdateParams::new("wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ")
        .inference_data_privacy(privacy)
        .add_beta(AnthropicBeta::Efs2026_10_01);
    let workspaces = client.beta().organization().workspaces();
    let workspace = workspaces.update(params).await?;

    if let Some(privacy) = workspace.inference_data_privacy
        && let Some(storage) = privacy.safeguards_storage
    {
        println!("safeguards_storage: {}", storage.kind());
    }
    Ok(())
}
```

If [your organization’s policy](setup-console.md#4-set-a-policy-for-new-workspaces) requires customer-owned storage or requires Anthropic Human Review to be off, Anthropic refuses this request with `workspace_policy_violation` for a workspace that keeps Sealed Safety Data. Change the policy first, then send the request.

Like an attach, a detach [doesn’t take effect right away](external-storage.md#confirm-that-the-change-took-effect).

After the last detach, your bucket’s status becomes `draining`. The status doesn’t leave `draining` by itself. It leaves when you attach the bucket again or delete its External Storage. Keep your bucket and Anthropic’s access to it until the delete finishes. If you can’t delete the External Storage, talk to your Anthropic account team before you remove Anthropic’s access. [Delete a storage destination](#delete-a-storage-destination) says who can delete it and what to do first.

Then, delete your bucket’s External Storage. The External Storage is Anthropic’s record of your bucket, not your bucket itself. What happens depends on your bucket’s status:

* `pending_configuration` or `available`: Anthropic deletes the External Storage at once.
* `active`: Anthropic refuses the delete.
* `draining`: The first call returns a 400 error with `external_storage_in_use`. [Get the External Storage](#api-check). If `status.removal_started` is `false`, the error’s message says what to do. If it’s `true`, you can’t undo the removal. Send the delete again every few minutes until it succeeds, which can take about 30 minutes. If it’s still refused after an hour, contact your Anthropic account team. A 503 error means that nothing changed, so try again later.

If [your organization’s policy](setup-console.md#4-set-a-policy-for-new-workspaces) lists this bucket, Anthropic refuses the delete until you remove the bucket from the policy. Once a workspace has used your bucket, treat your bucket name, KMS key, and IAM roles as [tied to your organization](external-storage.md#before-you-begin).

**cURL**

```bash
curl -X DELETE https://api.anthropic.com/v1/organizations/external_storage/estrg_01SDCCSbTxrXDpWc1phhtcfK \
  -H "authorization: Bearer $ANTHROPIC_AUTH_TOKEN" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: efs-2026-10-01"
```

**CLI**

```bash
ant beta:organization:external-storage delete \
  --external-storage-id estrg_01SDCCSbTxrXDpWc1phhtcfK
```

**Python**

```python
client = anthropic.Anthropic()

deleted = client.beta.organization.external_storage.delete(
    "estrg_01SDCCSbTxrXDpWc1phhtcfK"
)

print(f"id: {deleted.id}")
```

**TypeScript**

```typescript
const client = new Anthropic();

const deleted = await client.beta.organization.externalStorage.delete(
  "estrg_01SDCCSbTxrXDpWc1phhtcfK"
);

console.log(`id: ${deleted.id}`);
```

**C#**

```csharp
AnthropicClient client = new();

var deleted = await client.Beta.Organization.ExternalStorage.Delete(
    "estrg_01SDCCSbTxrXDpWc1phhtcfK"
);

Console.WriteLine($"id: {deleted.ID}");
```

**Go**

```go
client := anthropic.NewClient()

deleted, err := client.Beta.Organization.ExternalStorage.Delete(
	context.Background(),
	"estrg_01SDCCSbTxrXDpWc1phhtcfK",
	anthropic.BetaOrganizationExternalStorageDeleteParams{},
)
if err != nil {
	log.Fatal(err)
}

fmt.Printf("id: %s\n", deleted.ID)
```

**Java**

```java
AnthropicClient client = AnthropicOkHttpClient.fromEnv();

var deleted = client.beta().organization().externalStorage()
    .delete("estrg_01SDCCSbTxrXDpWc1phhtcfK");

IO.println("id: " + deleted.id());
```

**PHP**

```php
$client = new Client();

$deleted = $client->beta->organization->externalStorage->delete(
    externalStorageID: 'estrg_01SDCCSbTxrXDpWc1phhtcfK',
);

echo "id: {$deleted->id}\n";
```

**Ruby**

```ruby
client = Anthropic::Client.new

deleted = client.beta.organization.external_storage.delete("estrg_01SDCCSbTxrXDpWc1phhtcfK")

puts "id: #{deleted.id}"
```

**Rust**

```rust
let client = Client::from_env()?;

let external_storage = client.beta().organization().external_storage();
let deleted = external_storage
    .delete("estrg_01SDCCSbTxrXDpWc1phhtcfK")
    .await?;

println!("id: {}", deleted.external_storage_id);
```

#### Remove Anthropic’s access

To remove Anthropic’s access, remove your bucket’s IAM roles with the tool you used to create them. After you remove Anthropic’s access, Sealed Safety Data stays in your bucket until you delete it. In a bucket that holds Transcripts and Safety Cases, the lifecycle rules keep expiring those files until you change the rules.

**CloudFormation**

Delete your bucket’s stack. The stack’s name is in your deploy command: `anthropic-storage-<RoleDigest>`, or `anthropic-storage-<organization ID>` for a setup with fixed role names. Deleting the stack keeps your bucket and its key.

**Terraform**

Remove only your bucket’s roles and their policies, so that you keep your data. In the folder that holds your bucket’s Terraform file, run the removal command from the Terraform file’s header with the region and the values you used at setup.

Expect warnings about `-target`. Check that every resource that the plan lists is an `aws_iam_role` or an `aws_iam_role_policy`, then type `yes`. A later apply creates the roles again.

`terraform destroy` without `-target` fails and destroys nothing, because the key, the bucket, its settings, and its bucket policy carry `prevent_destroy`.

**Your own tooling**

Delete that bucket’s IAM roles.

> [!WARNING]
> Once the roles are gone, don’t select your bucket for a workspace again until they’re back. On Claude Platform on AWS, or if your roles have fixed names, Anthropic doesn’t check a **Draining** bucket before the save, so the save can succeed even though Anthropic can’t write to your bucket. If you used CloudFormation, deploying the template again doesn’t restore Anthropic’s access, so contact your Anthropic account team before you select your bucket.

> **Google Cloud Storage:**
>
> Talk to your Anthropic account team before you move to a new bucket, because [Anthropic limits the number of buckets](external-storage.md#3-use-your-cloud-storage-bucket-in-a-workspace).
>
> See [how to stop using your bucket](external-storage.md#stop-using-your-bucket).

## Delete a storage destination

*Applies to: Amazon S3*

To end Anthropic’s use of a bucket that shows as **Draining**, delete its storage destination. On Claude Platform on AWS, you can’t delete a storage destination once a workspace has used it. On Claude Platform, you can delete one for an Amazon S3 bucket only if Anthropic’s records show that your organization uses Claude for internal tools alone. If you can’t delete it, talk to your Anthropic account team before you remove Anthropic’s access. You can’t undo a delete.

> **Claude Platform:**
>
> Before you delete it, do the following:
>
> * **Wait until `slab/` and `media/` are empty,** at the top of the bucket and under `safeguards-data/`. Most of what’s there leaves by itself a few days after [the retention period](customer-owned-storage.md#how-long-sealed-safety-data-stays) ends for the last data sent there. Don’t delete anything before then. You’d lose data, and Anthropic doesn’t warn you. If [objects stay](#what-removes-data-from-your-bucket) after that, delete them without a version ID. Old versions and delete markers count too, so wait for the lifecycle rules to clear them, at least 3 days after each delete.
> * **Keep Anthropic’s access** until the delete finishes, because Anthropic looks in the bucket first.
>
> > **Warning:** Deleting a storage destination removes nothing from your bucket. Transcripts, Safety Cases, and your team’s responses can still be there, and anyone with access to the bucket and its key can read them. Empty the bucket, including earlier file versions, before anyone uses it for customer-owned storage again.
>
> **Claude Console:** Under **Storage destinations** on the [Data retention](https://platform.claude.com/data-controls/retention) page, select **Delete** in the row’s menu. If the Claude Console refuses the delete, its message says why. If the row is still listed after a few minutes, select **Finish deleting** in its menu. If it’s still listed after an hour, contact your Anthropic account team. Once the row has gone, follow the last step of [Stop using your bucket](#stop-using-your-bucket) to remove Anthropic’s access. You can then delete your bucket.
>
> **Admin API:** Send the delete request, as [Stop using your bucket](#stop-using-your-bucket) describes. It takes more than one call. Once it succeeds, [remove Anthropic’s access](#remove-anthropics-access). You can then delete your bucket.

## What removes data from your bucket

*Applies to: Amazon S3*

**Claude Platform:** Anthropic deletes objects under `slab/` and `media/` through the [maintenance role](external-storage.md#3-create-the-iam-roles). Anthropic deletes an object under `slab/` only after everything in that object is past its retention period.

If your bucket uses `safeguards-data/`, this section and [What protects object versions in your bucket](#what-protects-object-versions-in-your-bucket) apply to the same prefixes under `safeguards-data/`.

Because your bucket keeps versions, a delete by the maintenance role only adds a delete marker, and the old version stays. The lifecycle rules permanently delete each old version at least 3 days later, and then remove the delete marker.

Some objects stay in your bucket, because no lifecycle rule in the setup files deletes them:

* **Under `slab/`:** Anthropic looks through each day’s objects for ones to delete, but only for a limited number of days. An object that it hasn’t deleted by then stays in your bucket.
* **Under `slab-manifest/`:** Anthropic’s software never deletes objects under this prefix, so they build up.
* **Under `media/`:** An interrupted or repeated write can leave objects that Anthropic no longer tracks. They stay encrypted. A monthly cleanup looks for them, but it can leave them in place.

Leave the objects Anthropic writes as they are, including these leftover objects while a workspace uses your bucket. If you can’t keep them, contact your Anthropic account team, unless you’re [deleting the storage destination](#delete-a-storage-destination).

Change your bucket’s lifecycle rules only by setting [`ReviewExpiryDays`](external-storage.md#template-reference). Don’t turn on S3 Object Lock or add a lifecycle rule that expires or archives objects. If you do, your bucket fails [**Test setup**](external-storage.md#test-the-setup) and [Anthropic’s daily check](#bucket-statuses).

### What protects object versions in your bucket

*Applies to: Amazon S3*

Only the lifecycle rules can permanently delete an object version under `slab/`. This holds as long as versioning is on and the bucket policy keeps its `NobodyHardDeletesSlabVersions` statement. The statement denies `s3:DeleteObjectVersion` under `slab/` to every person and role, Anthropic’s included.

Anthropic’s roles can’t change the bucket policy, versioning, or the lifecycle rules.

The bucket policy has no statement like `NobodyHardDeletesSlabVersions` for other prefixes. The media-erasure role can permanently delete object versions under `media/`. The transcripts and review roles can permanently delete Transcripts, Safety Cases, summaries, and Safety Notices, but not your team’s responses.

**Google Cloud Storage:** Your bucket’s own lifecycle rules delete each object of Sealed Safety Data after it’s 28 days old. Don’t change them.

## Anthropic’s calls in AWS CloudTrail

*Applies to: Amazon S3*

Each time Anthropic assumes one of your roles, AWS CloudTrail records the call in your account. You can find those records in CloudTrail **Event history**:

* **Where to look:** Look in `us-east-2`. **Event history** shows one AWS region at a time and keeps those records for 90 days with no setup.
* **What a record shows:** Each record carries a source identity that names the kind of work, and every later call in that session carries it too.
* **What Event history leaves out:** **Event history** doesn’t show reads, writes, and deletes of objects, which are Amazon S3 data events. To have CloudTrail record them, turn on data event logging for your bucket. AWS charges for that logging.

### Calls from Test setup and the daily check

**Test setup** and the [daily check](#bucket-statuses) send requests with the external ID or the source identity missing or wrong. Your roles must refuse them, so those refusals are expected. If a role refuses a request that has your external ID and a source identity that the role accepts, that refusal isn’t expected. It might mean that [an AWS organization policy blocks Anthropic](external-storage.md#1-update-your-aws-organizations-policies).

## Troubleshooting

*Applies to: Admin API*

**Every setup request returns an error or says that inference_data_privacy isn’t a valid field**

The requests that set up External Storage return an error until your organization has [access to Enterprise Frontier Safeguards](setup-console.md#1-get-access). They also return one when they don’t send the beta header. With an OAuth bearer token, they also return one when the token lacks the `org:admin` scope. Without the header, the attach and detach requests return a different error, saying that `inference_data_privacy` isn’t a valid field. If that happens with access and the header in place, contact your Anthropic account team.

**The activate request returns failed checks**

> **Amazon S3:**
>
> If a check fails, the request returns a 400 error with `error.details.error_code` set to `storage_verification_failed`. `error.details.failed_checks` lists each problem as an object with `check`, `role`, and `message`. Fix each problem that `failed_checks` lists and call activate again. The `already_registered` check has its own fix, later in this item.
>
> If the first `message` starts with “Anthropic could not assume the verify role”, check the following in order:
>
> 1. Look at the names of your IAM roles. A new bucket whose roles have fixed names, such as `anthropic-efs-ingest`, fails this check. For such a bucket, delete this External Storage, [register a new bucket name](external-storage.md#register-your-bucket), and use the file from [Get your setup file](external-storage.md#get-your-setup-file).
> 2. Otherwise, check that you created your setup from the file in [Get your setup file](external-storage.md#get-your-setup-file).
> 3. Check whether [an AWS organization policy is blocking Anthropic](external-storage.md#1-update-your-aws-organizations-policies).
>
> If `failed_checks` holds one object with `check` set to `already_registered`, another Anthropic organization has used part of this setup, or the bucket name is in use in a different AWS account. External Storage of a deleted organization can still count as one of these uses.
>
> If another organization has used this AWS account, you can keep the account. First, check that you deployed the file from [Get your setup file](external-storage.md#get-your-setup-file) for this bucket, then call activate again.
>
> If the check still fails, or no other organization has used this AWS account, use a new bucket name, with a key and roles of its own, and [register the new bucket](external-storage.md#register-your-bucket). If the new bucket fails in the same way, tell your Anthropic account team.
>
> [The attach request](external-storage.md#attach-your-bucket-to-a-workspace) can fail with the `already_registered` check too. If the check fails for `safeguards_storage`, the fix is the same. If the check fails for `transcripts_storage`, contact your Anthropic account team. If your roles have fixed names, an `already_registered` failure at attach can also mean that another organization has used this AWS account.
>
> If Anthropic refuses your bucket’s AWS account ID, bucket name, or region, the activate request returns a 400 error with no `error.details.error_code`. Its `message` says what to do.
>
> If the activate request or [the attach request](external-storage.md#attach-your-bucket-to-a-workspace) returns a 503 error with no `error.details.error_code`, Anthropic couldn’t run its check, so try again in a few minutes. If it keeps happening, tell your Anthropic account team.

> **Google Cloud Storage:**
>
> If a check fails, the request returns a 400 error with `error.details.error_code` set to `storage_verification_failed`. Do what each `message` in `error.details.failed_checks` says. If you apply again, wait 10 minutes. Then, send the request again. If a `message` says to create new External Storage, activate the new one instead. For common failures, see [If an apply or Test setup fails](external-storage.md#if-an-apply-or-test-setup-fails) and [Update a bucket from an earlier setup file](external-storage.md#update-a-bucket-from-an-earlier-setup-file).
>
> If Anthropic refuses your bucket’s region, project number, or bucket name, the request returns a 400 error with no `error.details.error_code`. Its `message` says what to do.
>
> If the request returns a 503 error with no `error.details.error_code`, Anthropic couldn’t run its check, so try again in a few minutes. If it keeps happening, tell your Anthropic account team.

**The attach request returns an error about Anthropic’s approval**

Anthropic can approve customer-owned storage for your whole organization or for chosen workspaces. This request can return two errors about that approval, and in both cases nothing changes. Registering your bucket and activating it can return the same two codes. No workspace is involved at those steps, so the message is about your organization’s approval, not a workspace’s.

| What you get | What it means | What to do |
| --- | --- | --- |
| A 400 error with `error.details.error_code` set to `grant_required` | Anthropic’s approval doesn’t cover this workspace. The message says the workspace isn’t approved to use External Storage and to contact your Anthropic account team. | Ask your Anthropic account team to have the workspace approved, then send the request again. |
| A 503 error with `error.details.error_code` set to `authorization_check_unavailable`, and a `Retry-After` header | Anthropic’s approval couldn’t be checked at that moment. | Wait the number of seconds in the `Retry-After` header, then send the same request again. |

Before you contact your Anthropic account team, check that an Organization Admin has [accepted the EFS and Enterprise Data Controls terms](setup-console.md#1-get-access). A new approval can take a short while to reach the API, so a request sent right after you get it can still return `grant_required`. Send it again, and contact your Anthropic account team if it keeps happening.

The attach request can also return `approval_required`. To get Anthropic’s approval to turn off Anthropic Human Review, see [Set up Enterprise Frontier Safeguards on Claude Platform](setup-console.md#1-get-access).

**The attach request refuses your bucket in transcripts_storage**

The request returns a 400 error. A failed check changes nothing, so a `safeguards_storage` in the same request isn’t attached either. What to do depends on the error:

* If `error.details.error_code` is `storage_verification_failed` and `error.details.failed_checks` holds one object whose `check` is `transcripts_support`, (**Amazon S3:** sending the request again doesn’t help. The object’s `message` says why. [Troubleshooting for customer-owned storage](external-storage.md#troubleshooting) says what to do.) (**Google Cloud Storage:** do what the object’s `message` says, then send the request again.)
* If `check` is `already_registered`, or the error says that storage can’t be attached for transcripts yet, contact your Anthropic account team.
* For any other check, fix what its `message` says and send the request again.

In each case, you can send the same request without `transcripts_storage`. If Anthropic accepts that request, only `safeguards_storage` is attached. If the request without `transcripts_storage` returns `transcripts_storage_required`, use a bucket that can receive Transcripts and Safety Cases, or contact your Anthropic account team.

**Your bucket’s default encryption key changed**

> **Amazon S3:**
>
> If your bucket’s default encryption key changed after you activated the bucket and no workspace uses the bucket yet, Anthropic refuses the attach, because it checks the bucket again at that point. To use another key with IAM roles you created with your own tooling, follow these steps:
>
> 1. Delete this External Storage.
> 2. Let every role except `media-erasure` use the new key, including where the `transcripts` and `review` roles’ write conditions name the key.
> 3. In the new key’s policy, let Amazon S3 call `kms:GenerateDataKey`, as the key policy in your setup file does, so that S3 Inventory can deliver its daily reports.
> 4. Set your bucket’s default encryption to the new key, named by its key ARN. The key must meet the requirements for the bucket’s key in the **Your own tooling** tab of [Create your bucket and its KMS key](external-storage.md#2-create-your-bucket-and-its-kms-key).
> 5. Register your bucket again and activate it.
>
> Anthropic’s CloudFormation template and Terraform file set the roles up for one key and have no supported way to use another. For a setup with fixed role names, such as `anthropic-efs-ingest`, don’t register the same bucket again. Create a new bucket with the file from [Get your setup file](external-storage.md#get-your-setup-file).

> **Google Cloud Storage:**
>
> The setup file sets your bucket’s default key, so don’t change it. Each time you attach your bucket to a workspace, Anthropic checks that the default key is the one the bucket had when you activated it. If it isn’t, the attach request returns a 400 error with `error.details.error_code` set to `storage_verification_failed` and an `encryption` check in `error.details.failed_checks`.
>
> To set the key back, apply again from the same folder with the same values. Check that the plan destroys nothing. Then, send the attach request again. Objects written under the other key stay encrypted with it, so keep that key enabled.
>
> If you can’t set the key back or you want to use another key, contact your Anthropic account team. Do this before you register a new bucket with a new name and apply a new setup file from a new empty folder.

**Only some of a workspace request’s changes were saved**

If the response says some of the request’s changes might have been saved and others not, read its message. If it says to set `safeguards_storage` (java, php: `safeguardsStorage`; csharp, go: `SafeguardsStorage`) to `none` first, do that. Then, send the same request again. Changes already saved aren’t repeated.

If a create request returns `workspace_created_incomplete`, don’t send it again. The workspace already exists, and a second create makes a second workspace. Follow the response’s message instead. It usually says to update the workspace that `error.details.workspace_id` names. If your organization has Legacy Zero Data Retention (ZDR) and the message says to update the workspace, archive that workspace and create a new one instead.
