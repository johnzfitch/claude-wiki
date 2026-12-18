---
title: "Offer Enterprise Frontier Safeguards on Claude Models on Google Cloud (Google managed) - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms-claude-on-google-cloud"
category: "04-API-Reference/Other"
fetched_at: "2026-12-18T06:27:43Z"
tags: ["api", "enterprise", "rag"]
---

2.  [Enterprise Frontier Safeguards](manage-claude-enterprise-frontier-safeguards-overview.md)
3.  [For your customers (beta)](manage-claude-enterprise-frontier-safeguards-platforms.md)

# Offer Enterprise Frontier Safeguards on Claude Models on Google Cloud (Google managed)

Set up your Google Cloud project as an Enterprise Frontier Safeguards platform, onboard each end customer, and send their requests.

This guide is for platforms: companies that serve Claude to their own customers (“end customers”) from a Google Cloud project. With [Enterprise Frontier Safeguards (EFS)](manage-claude-enterprise-frontier-safeguards-overview.md), retained prompts and responses are stored in a Cloud Storage bucket in your own project. EFS is in beta, which Google Cloud calls Preview. For background, see [Offer Enterprise Frontier Safeguards to your customers](manage-claude-enterprise-frontier-safeguards-platforms.md).

Each end customer has their own [user profile](manage-claude-user-profiles.md), and you send its ID on every request you make for them. That way, an issue with one end customer can be isolated from the others.

You do steps 1 to 3 once, and step 4 for each end customer.

## Prerequisites

You need four things:

- **Anthropic organization:** One on the [Claude Console](platform-claude-com-playground.md), created as a company and not through Google Cloud Marketplace.
- **Google Cloud project:** One with no production traffic, only for end customers with EFS, where you have the Owner role.
- **Role:** Organization Admin in that Anthropic organization.
- **Tools:** The gcloud CLI (signed in with `gcloud auth login`), the [`ant` CLI](cli-sdks-libraries-cli-quickstart.md#installation), `jq`, and Terraform 1.9 or later.

If you use [domain-restricted sharing or VPC Service Controls](#google-cloud-restrictions), talk to your Anthropic account team first.

Do not use EFS for traffic that includes protected health information (PHI), even if you have a Business Associate Agreement (BAA) with your cloud provider. If your company has a BAA with Anthropic, EFS is not currently available for your organization on this platform.

## 1. Get access

Link your projects first, and then ask for Anthropic’s approval.

### Link your Google Cloud projects



You can’t unlink a project yourself, so check which Anthropic organization you’re signed in to on the Verification Portal.

Don’t use a project that already serves production traffic, because its requests can be refused during setup. If another of your Anthropic organizations uses the project, ask your account team first.

Your buckets and encryption key can be in the project that calls Claude or in another one. Link each project you’ll use:

1.  In the [Verification Portal](https://portal.anthropic.com), open **Linked accounts** and click **Link account**.
2.  Select **Google Cloud** and enter your project ID.
3.  Run the gcloud commands that the portal shows and click **I’ve granted access**.
4.  Select **Customer use** and click **Verify**.

### Get approved

Ask your Anthropic account team to approve your organization as an EFS platform. Tell them your organization’s name, whether you’ll use your own encryption key, and the number of each project that will call Claude with EFS:

```python
gcloud projects describe PROJECT_ID --format='value(projectNumber)'
```



When they ask, [accept the EFS terms](manage-claude-enterprise-frontier-safeguards-platforms-set-up.md#sign-the-terms) for customer use.

Once you’re approved, they send you the Terraform module for your buckets. Unpack it, and check the files as `module/cms-setup/README.md` describes:

```python
mkdir module && tar -xf download.tar -C module
```



## 2. Set up storage

You create the buckets and an optional key in Google Cloud, and then tell Anthropic to use them.

### Choose your regions

A region is a group of endpoints. Each one you use needs its own bucket in the location shown:

| Region   | Endpoints it covers | Bucket location |
|:---------|:--------------------|:----------------|
| `us`     | US multi-region     | `us-west3`      |
| `eu`     | EU multi-region     | `europe-west4`  |
| `global` | Global              | `us-east4`      |

To use a regional endpoint, ask your account team first. EFS doesn’t cover batch prediction, and the [other EFS limits](manage-claude-enterprise-frontier-safeguards-setup-google-cloud-agent-platform.md) also apply. Google lists the [models that EFS covers](https://docs.cloud.google.com/gemini/platform/models/partner-models/claude/enterprise-frontier-safeguards).

### Create your buckets



A bucket’s name must be globally unique, and you can’t change its name or location later.

Turn on these services in each project that will hold a bucket or key:

```python
gcloud services enable \
  storage.googleapis.com cloudkms.googleapis.com iam.googleapis.com \
  --project=BUCKET_PROJECT_ID
```



Save this as `main.tf` next to the `module` folder, with a bucket for [each region you chose](#choose-regions). Your organization ID is in the Console’s [organization settings](spending-rate-limits.md).

main.tf





```python
module "anthropic_cms" {
  source           = "./module/cms-setup"
  project_id       = "BUCKET_PROJECT_ID"
  anthropic_org_id = "YOUR_ANTHROPIC_ORGANIZATION_ID"
  contents         = "records_transcripts_cases"

  buckets = {
    us = {
      name           = "YOUR_BUCKET_US"
      location       = "us-west3"
      endpoint_group = "us"
    }
  }
}

output "anthropic_enrollment" { value = module.anthropic_cms.enrollment }
```

Keep the `contents` line so that you can [review possible misuse](#review-safety-cases). Your bucket then holds records (encrypted copies of prompts and responses), Safety Cases, and readable text copies of flagged prompts and responses.

Create the buckets:

```python
gcloud auth application-default login
terraform init
terraform plan -out=efs.plan
terraform apply efs.plan
```



### Set up bucket notifications

Set up [Pub/Sub notifications](https://cloud.google.com/storage/docs/pubsub-notifications) on each bucket so that you don’t miss a [Safety Case to review](#review-safety-cases) or a [Safety Notice](manage-claude-enterprise-frontier-safeguards-safety-case-files.md#notice):

```python
gcloud services enable pubsub.googleapis.com --project=BUCKET_PROJECT_ID

gcloud storage buckets notifications create gs://YOUR_BUCKET \
  --topic=efs-cases --event-types=OBJECT_FINALIZE \
  --object-prefix=review-cases/ --project=BUCKET_PROJECT_ID

gcloud storage buckets notifications create gs://YOUR_BUCKET \
  --topic=efs-cases --event-types=OBJECT_FINALIZE \
  --object-prefix=review-notices/ --project=BUCKET_PROJECT_ID
```



Each new or updated file now sends a message to the `efs-cases` topic. To get alerts, [create a subscription](https://cloud.google.com/pubsub/docs/create-subscription) for your ticketing or on-call tool.

### Sign in as an admin

The rest of this step calls the Admin API. A Console Admin API key can’t save buckets or keys, so sign in with [admin access](cli-sdks-libraries-cli-authentication.md#admin-access):

```python
unset ANTHROPIC_API_KEY
ant auth login --profile admin --admin
export ANTHROPIC_AUTH_TOKEN=$(ant auth print-credentials \
  --profile admin --access-token)
```



The token is short-lived. If a call returns a 401 error, run the `export` command again.

### Optional: Create your own encryption key

With your own key, you can cut off access to the encrypted records by disabling it, which also [stops end customers’ requests](#keep-access-working). The key doesn’t protect the readable text copies and Safety Cases, which use the bucket’s own encryption.

One key can serve several regions. Create a key ring and key in a `LOCATION` that fits your data residency rules:

```python
gcloud kms keyrings create KEY_RING \
  --project=KEY_PROJECT_ID --location=LOCATION

gcloud kms keys create KEY \
  --project=KEY_PROJECT_ID --keyring=KEY_RING --location=LOCATION \
  --purpose=encryption --protection-level=hsm
```



Give the EFS key service access to the key. Run these commands for each region that the key serves, with `ar-us`, `ar-eu`, or `ar-global` in the address:

```python
gcloud kms keys add-iam-policy-binding KEY \
  --project=KEY_PROJECT_ID --keyring=KEY_RING --location=LOCATION \
  --member=serviceAccount:cmek-service@pinnacle-antfort-ar-us.iam.gserviceaccount.com \
  --role=roles/cloudkms.cryptoKeyEncrypterDecrypter

gcloud kms keys add-iam-policy-binding KEY \
  --project=KEY_PROJECT_ID --keyring=KEY_RING --location=LOCATION \
  --member=serviceAccount:cmek-service@pinnacle-antfort-ar-us.iam.gserviceaccount.com \
  --role=roles/cloudkms.viewer
```



Then, register the key and save the ID in the response, which starts with `ekey_`:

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

external_key = client.organization.external_keys.create(
    display_name="efs-google-cloud-us",
    provider_config={
        "type": "gcp",
        "key_name": "projects/KEY_PROJECT_ID/locations/LOCATION/keyRings/KEY_RING/cryptoKeys/KEY",
    },
)

print(external_key.id)
```

### Save your buckets and keys

Tell Anthropic which buckets and keys to use with the [data controls API](../Admin/beta-organization-providers-google-projects-data-controls.md). The call takes three things:

- **Project:** The number of the project that calls Claude.
- **Buckets:** Each region’s bucket name and project number, from Terraform’s output.
- **Key:** Your key’s ID for each region. If you didn’t create one, leave out the customer-managed encryption key (CMEK) settings.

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
project_number = "123456789012"

client = anthropic.Anthropic()

controls = client.beta.organization.providers.google.projects.data_controls.update(
    project_number,
    cmek={
        "type": "enabled",
        "external_key_ids": {"us": "ekey_011CZkZFr7KpXc4nMgSvQh3w"},
    },
    storage={
        "type": "enabled",
        "buckets": {
            "us": {
                "project_number": "BUCKET_PROJECT_NUMBER",
                "bucket_name": "YOUR_BUCKET_US",
            },
        },
    },
)

print(controls)
```

Anthropic then checks each bucket and key, which usually takes about half an hour. Retrieve the settings until each has the status `active`. If a check fails, fix what the response names and save the settings again.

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
project_number = "123456789012"

client = anthropic.Anthropic()

controls = client.beta.organization.providers.google.projects.data_controls.retrieve(
    project_number
)

print(controls)
```

## 3. Turn on EFS

With your storage active, check two Google settings and enroll the project.

### Turn off Google’s data retention and sharing settings



Google’s data retention and data sharing settings must be off for Claude models in every project you linked. Otherwise, Anthropic can retain that project’s requests outside your bucket.

If your projects are new, skip this section, because both settings start off.

If you use the [Cyber Verification Program](manage-claude-enterprise-frontier-safeguards-cyber-verification-program.md#agent-platform), ask your account team before you change either setting.

This command turns both off for one model. Run it for each project, model, and endpoint where either is on, with that endpoint’s `HOST` and `LOCATION`, such as `aiplatform.us.rep.googleapis.com` and `us`:

```python
curl "https://HOST/v1beta1/projects/PROJECT_ID/locations/LOCATION/publishers/anthropic/models/MODEL:setPublisherModelConfig" \
  -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  -H "content-type: application/json" \
  -d '{
    "publisherModelConfig": {
      "claudeFeatureConfig": {"advancedAiEnabled": false},
      "dataSharingEnabledProvider": "MODEL_PROVIDER_UNSPECIFIED"
    },
    "updateMask": "claudeFeatureConfig.advancedAiEnabled,dataSharingEnabledProvider"
  }'
```



### Enroll your project

For the project that calls Claude, turn on EFS with Anthropic and then with Google:

1.  In the Verification Portal, open **Enterprise Frontier Safeguards** under **Programs**. Under **Google Cloud projects**, turn on your project. If it isn’t listed, ask your account team.
2.  Ask your Anthropic account team to have Google enroll your project in EFS.
3.  Once that team confirms, turn on the `aiplatform.googleapis.com` service and enable the models you’ll use in Model Garden.
4.  Wait 15 minutes before you send requests.

## 4. Onboard an end customer

These steps are for a new end customer who uses your product and your bucket. For anyone else, read [Special cases](#special-cases) first.

Before the first end customer, unset `ANTHROPIC_AUTH_TOKEN` and [leave the admin profile](cli-sdks-libraries-cli-authentication.md#admin-access). Then, [sign in with the CLI](cli-sdks-libraries-cli-authentication.md) to your default workspace or use another [credential for onboarding calls](manage-claude-enterprise-frontier-safeguards-platforms-workspace-rules.md#credentials).

### Check that they’re eligible

[Download Anthropic’s eligibility list](manage-claude-user-profiles-check-eligibility.md#download-with-the-api) and [match the end customer against it](manage-claude-user-profiles-check-eligibility.md#match-your-end-customers). Keep the list’s ID, which starts with `elst_`. If they aren’t on the list, ask your account team.

Most linked pages are written for Claude Platform, where a workspace separates EFS traffic from other traffic. Here, your Google Cloud project separates them.

### Create their user profile

The following call creates the profile and marks it as eligible, as [Create and mark the user profile](manage-claude-enterprise-frontier-safeguards-platforms-onboard.md#mark-eligible) describes. Pass the list’s ID and your [default workspace’s ID](manage-claude-workspaces.md#how-workspaces-work).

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
workspace_id = "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ"

client = anthropic.Anthropic()

profile = client.beta.user_profiles.create(
    name="Example Co",
    policy_attestations={
        "efs_edc_20261119": {
            "type": "list",
            "eligibility_list_id": "elst_011CZkZEw1jJdr7oATSiWoB2",
        },
    },
    workspace_id=workspace_id,
    betas=["platform-efs-attestation-2026-11-05"],
)

print(profile.id)
```

### Check their status

Store the profile’s ID, which starts with `uprof_`, as `PROFILE_ID`. Before you send requests, retrieve the profile and check that `programs.efs.status` is `active`:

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

If the status is `pending`, check again later. If it’s `rejected`, that end customer can’t use EFS. For each status, see [Wait for Anthropic’s approval](manage-claude-enterprise-frontier-safeguards-platforms-onboard.md#check-status).

### Send their requests

Send the profile’s ID in the `anthropic-user-profile-id` header, which the SDK sets from a parameter. If you forward end customers’ headers, overwrite this one.

If you use the SDK, [install its Google Cloud support](../Guides/build-with-claude-claude-models-on-google-cloud-google-managed.md#install-an-sdk-for-accessing-vertex-ai) first. Use your project ID and an endpoint in a region where you saved a bucket, such as `us`. Make the first request a test, and [check that it reaches your bucket](#verify) before you send real traffic.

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
from anthropic import AnthropicVertex

project_id = "my-project"
profile_id = "uprof_011CZkZCu8hGbp5mYRQgUmz9"

client = AnthropicVertex(project_id=project_id, region="us")

message = client.messages.create(
    model="claude-fable-5-2",
    max_tokens=256,
    messages=[{"role": "user", "content": "Hello"}],
    user_profile_id=profile_id,
)

print(message)
```

## Verify

Within a few minutes of your test request, a new file should appear in your bucket:

```python
gcloud storage ls --long --recursive gs://YOUR_BUCKET_US/slab/
```



### If the request fails

Check the error:

- **`storage_bucket_required`:** Check that the region’s bucket is active and that you [turned on EFS for the project](#turn-on-efs).
- **`storage_not_approved`:** Check that the request names an active profile. A new profile can take a minute or more to reach Google Cloud.

## Review Safety Cases

When automated review finds possible misuse, a [Safety Case](manage-claude-enterprise-frontier-safeguards-flagged-cases.md) appears in `gs://YOUR_BUCKET/review-cases/`. Respond within 7 calendar days, or [Anthropic may take action](manage-claude-enterprise-frontier-safeguards-flagged-cases.md#enforcement). To respond:

1.  [Investigate the Safety Case](manage-claude-enterprise-frontier-safeguards-flagged-cases.md#investigate).
2.  Save a [response file](manage-claude-enterprise-frontier-safeguards-safety-case-files.md#response-file) in the same bucket, at `gs://YOUR_BUCKET/review-responses/CASE_ID.json`, where `CASE_ID` is the Safety Case’s `id`.

Claude Models on Google Cloud (Google managed) differs from the linked pages in three ways:

- The paths are the ones shown here, with no organization ID.
- A Safety Case’s ID is a UUID that doesn’t start with `rvc_`.
- The Safety Cases API isn’t available.

## Keep access working

All end customers in your project share its bucket and key for each region. If either is unavailable, it affects every end customer who uses it, and no one else.

- **Bucket unavailable:** Restore access and tell your account team right away. After a grace period of up to 24 hours, those end customers’ requests to the [models that EFS covers](https://docs.cloud.google.com/gemini/platform/models/partner-models/claude/enterprise-frontier-safeguards) are refused. Records that can’t be written within 72 hours are lost.
- **Key unavailable:** Within about an hour, those end customers’ requests to any Claude model can be refused, until the key works again.

### Replace a bucket or key



After you replace a key or bucket, [keep the old one working](manage-claude-enterprise-frontier-safeguards-setup-google-cloud-agent-platform.md#keep-an-old-key-or-bucket-working) until it expires. Anthropic still needs it for the data already stored.

To replace a bucket:

1.  Respond to its open Safety Cases and wait until they close.
2.  Add a second module block and output to `main.tf` under new names, and [run the Terraform commands again](#create-buckets).
3.  [Set up the new bucket’s notifications](#set-up-notifications).
4.  [Sign in as an admin](#sign-in) and [save the new bucket](#save-buckets-and-keys).

To replace a key, [create another key](#create-key) and save it the same way.

## Special cases

Onboarding changes in these cases:

| Case | What to do |
|:---|:---|
| The end customer already has a user profile | [Mark it as eligible](manage-claude-user-profiles-check-eligibility.md#mark-each-eligible-end-customer) instead of creating one. |
| They [buy API access from you](manage-claude-user-profiles-attribute-requests.md#decide-who-gets-a-profile) | Create their profile with `access_type` set to `passthrough`. |
| They serve Claude to their own customers | Follow the [customer eligibility rules](manage-claude-enterprise-frontier-safeguards-platforms-eligibility-rules.md). |
| They need their own bucket | Follow [If an end customer holds the key and bucket](#end-customer-keys-and-buckets). |
| The people who use your product can’t prompt the model | Follow the [rules for those products](manage-claude-user-profiles-check-eligibility.md#if-your-end-users-cant-prompt-the-model). |

### If you use domain-restricted sharing or VPC Service Controls

Domain-restricted sharing and VPC Service Controls can block setup. If you use either, talk to your Anthropic account team first. Your Google Cloud account team can help too.

A VPC Service Controls perimeter must allow the EFS service accounts. They’re listed in `cms-setup/accounts.tf` in the [Terraform module](#get-approved), and in the commands that [link a project](#link-projects) and [give access to your key](#create-key).

### If a request shouldn’t use EFS

On the [models that EFS covers](https://docs.cloud.google.com/gemini/platform/models/partner-models/claude/enterprise-frontier-safeguards), your EFS project refuses requests without an active profile. Use other projects for your own traffic and for end customers without EFS.

### If an end customer holds the key and bucket

Ask your account team for the full steps first. You set the key and bucket on the end customer’s user profile with the data controls API, which is in beta. Their Safety Cases go to their bucket.

These rules apply when an end customer holds their own key and bucket:

- **Before you set a key or bucket:** The end customer proves that they own the Google Cloud project that holds it, and Anthropic approves the end customer. Until then, setting it returns a 400 error.
- **Projects that send requests:** Don’t use the project where you saved your bucket. Ask your account team to set up the projects that send the end customer’s Messages API requests. Those projects must have no EFS bucket set, and no other organization can use them for EFS. Otherwise, the requests might fail, or the end customer’s data might never reach their bucket.
- **Project that holds the buckets:** A project can hold EFS buckets for only one organization, and buckets that you set on a profile count as yours. If another organization has had EFS buckets there in the last 33 days, have the end customer use a separate project. That organization might be the end customer’s own or another platform’s.



After you replace, remove, or turn off a key or bucket through this API, its holder must keep it working in Google Cloud. Anthropic still needs it for the data already stored. [Keep an old key or bucket working](manage-claude-enterprise-frontier-safeguards-setup-google-cloud-agent-platform.md#keep-an-old-key-or-bucket-working) says for how long.

To update the settings, use the credential of a user or service account that has the admin role in your Anthropic organization. The [API reference](../Endpoints/beta-user-profiles-providers-google-data-controls.md) has the calls. If they return a 404 error, ask your account team.

## More on EFS for your customers



[Offer EFS to your customers](manage-claude-enterprise-frontier-safeguards-platforms.md)

How EFS for your customers works.



[Track approval status](manage-claude-enterprise-frontier-safeguards-platforms-manage-customers.md#respond-to-status-changes)

Find out when an end customer’s approval changes.



[Use the newest eligibility list](manage-claude-enterprise-frontier-safeguards-platforms-manage-customers.md#check-for-new-versions)

What a new version means for your end customers.



[End EFS for a customer](manage-claude-enterprise-frontier-safeguards-platforms-offboard.md#remove-a-mark)

Move their traffic and remove the eligibility mark.

[PreviousOn Amazon Bedrock](manage-claude-enterprise-frontier-safeguards-platforms-amazon-bedrock.md)[NextTroubleshoot Enterprise Frontier Safeguards for your customers](manage-claude-enterprise-frontier-safeguards-platforms-troubleshooting.md)
