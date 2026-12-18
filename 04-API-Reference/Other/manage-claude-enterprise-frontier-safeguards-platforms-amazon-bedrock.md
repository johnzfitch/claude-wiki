---
title: "Offer Enterprise Frontier Safeguards on Amazon Bedrock - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms-amazon-bedrock"
category: "04-API-Reference/Other"
fetched_at: "2026-12-18T06:27:12Z"
tags: ["api", "bedrock", "enterprise"]
---

2.  [Enterprise Frontier Safeguards](manage-claude-enterprise-frontier-safeguards-overview.md)
3.  [For your customers (beta)](manage-claude-enterprise-frontier-safeguards-platforms.md)

# Offer Enterprise Frontier Safeguards on Amazon Bedrock

Become an Enterprise Frontier Safeguards platform on Amazon Bedrock, onboard each end customer, send their requests, and review Safety Cases.

[Enterprise Frontier Safeguards (EFS)](../../19-Reference/enterprise-frontier-safeguards.md) keeps retained prompts and responses in storage that the customer controls. This guide is for platforms: companies that serve Claude to their own customers (“end customers”) through Amazon Bedrock. The steps apply to [the models that EFS covers](manage-claude-enterprise-frontier-safeguards-platforms.md#availability). For background, see [Offer Enterprise Frontier Safeguards to your customers](manage-claude-enterprise-frontier-safeguards-platforms.md) and [what differs on Amazon Bedrock](#differences).

Each end customer who uses EFS is isolated in their own Bedrock project in your AWS account. You link that project to a user profile, which identifies the end customer to Anthropic. That way, Anthropic can isolate an issue with one end customer from the others.

## Prerequisites

You need the following:

- An AWS account for your customers’ traffic
- An AWS role whose permissions include `sts:GetWebIdentityToken` and `sts:TagGetWebIdentityToken`
- AWS CLI 2.42.0 or later
- An Anthropic organization, with the [`ant` CLI signed in](cli-sdks-libraries-cli-authentication.md) as an Organization Admin
- Permission to apply as a platform, from your Anthropic and AWS account teams

Do not use EFS for traffic that includes protected health information (PHI), even if you have a Business Associate Agreement (BAA) with your cloud provider. If your company has a BAA with Anthropic, EFS is not currently available for your organization on this platform.



Don’t use an AWS account that has EFS for your own traffic or one that has zero data retention. These steps turn off EFS and Enterprise Data Controls for the account, which could end its zero data retention too.

## 1. Become an EFS platform

### Apply

Turn on outbound identity federation in your AWS account, which lets AWS confirm to Anthropic that the account is yours:

```python
aws iam enable-outbound-web-identity-federation
```



Then, start the application:

```python
aws bedrock start-trusted-access-program-account-application \
  --program-identifier anthropic-efs-platform \
  --region us-east-1
```



Within an hour, open this link with the `applicationToken` from the response. Treat the link as a secret.

```
https://portal.anthropic.com/partner-login/aws#applicationToken=<application token>
```



The link opens the Verification Portal. After an AWS account is linked to an Anthropic organization there, you can’t unlink it yourself.

1.  Sign in to the Anthropic organization that will hold your user profiles.
2.  Link your AWS account and apply to be a platform.
3.  [Accept the EFS terms](manage-claude-enterprise-frontier-safeguards-platforms-set-up.md#sign-the-terms) for customer use, then return to this page.

### Wait for approval

Anthropic reviews your application. You’re approved when this returns the status `eligible`:

```python
aws bedrock get-trusted-access-program \
  --program-identifier anthropic-efs-platform \
  --region us-east-1
```



### Turn off EFS and Enterprise Data Controls for the account

EFS should be on only for the projects of eligible end customers. Each end customer must be isolated in their own project, and you attest to each one’s eligibility separately. Turning on EFS for your whole account or AWS Organization defeats that isolation. It can also make requests that don’t name a linked project fail with a 400 error.

Turn off both EFS and [Enterprise Data Controls](manage-claude-enterprise-frontier-safeguards-overview.md#enterprise-data-controls) so that your account doesn’t inherit them if your AWS Organization enrolls:

```python
aws bedrock put-trusted-access-program-account-enrollment \
  --program-identifier anthropic-efs \
  --opt-in disabled \
  --region us-east-1

aws bedrock put-trusted-access-program-account-enrollment \
  --program-identifier anthropic-edc \
  --opt-in disabled \
  --region us-east-1
```



### Enroll as a platform

Enroll your AWS account in the platform program:

```python
aws bedrock put-trusted-access-program-account-enrollment \
  --program-identifier anthropic-efs-platform \
  --opt-in enabled \
  --region us-east-1
```



## 2. Set up a bucket and key

For each [eligible end customer](#check-eligibility), decide who holds the S3 bucket and KMS key. Whoever holds them also [reviews Safety Cases](#review-safety-cases).

| End customer | Where their data is stored | Who reviews Safety Cases |
|:---|:---|:---|
| Eligible, you hold the bucket and key | Your bucket | You |
| Eligible, they hold the bucket and key | Their bucket | The end customer |
| [Not eligible](#without-efs) | Amazon’s storage | Amazon |

### Create the bucket and key

Whoever holds the bucket and key follows [AWS’s bucket and key instructions](https://docs.aws.amazon.com/bedrock/latest/userguide/anthropic-efs-enterprise-data-controls.html#efs-edc-setup) with these settings:

- **Account:** If you hold the bucket, use the AWS account that makes the requests. In any other account, your transcripts can leave out your system prompt and tool definitions.
- **Region:** Use the Region where you’ll create the end customer’s project.
- **Policies:** Set `aws:SourceAccount` in the bucket and key policies to your platform’s AWS account ID, not the end customer’s.
- **Notifications:** Set up S3 event notifications for `review-cases/` and `review-notices/` so that no Safety Case goes unnoticed.

Don’t set either of the following. AWS accepts such a bucket, but deliveries to it fail.

- An Object Lock default retention
- A bucket policy that denies uploads without an encryption header

### If the end customer holds the bucket and key

The end customer gives your AWS role this access so that you can [save the bucket on their project](#save-bucket-and-key):

- `s3:GetObject` and `s3:PutObject`, only on `amazon-bedrock-retention-storage-validation/*`
- `kms:GenerateDataKey` and `kms:Decrypt` on the key

The transcripts that the end customer receives leave out your system prompt and tool definitions. Don’t put their users’ content in the system prompt, because their reviewers won’t see it. For more, read [What your customer can see](manage-claude-enterprise-frontier-safeguards-platforms-customer-bucket.md#what-your-customer-can-see).

## 3. Onboard an end customer

Repeat this step for each end customer who uses EFS, after you’ve chosen or [set up their bucket and key](#bucket-and-key). If they already have a user profile, buy API access from you, or serve Claude to their own customers, first read [Other kinds of end customer](#other-end-customers).

### Check that they’re eligible

The [eligibility check](manage-claude-enterprise-frontier-safeguards-platforms-onboard.md#check-eligibility) is the same as on Claude Platform. Get the ID of Anthropic’s newest eligibility list, which starts with `elst_`:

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

page = client.beta.user_profiles.eligibility_lists.list(
    policy="efs_edc_20261119",
    limit=1,
)

for version in page.data:
    print(version.id, version.file.size_bytes, version.file.sha256)
```

[Download the list](../Endpoints/beta-user-profiles-eligibility-lists-download.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. to your own systems and [look for the end customer in it](manage-claude-user-profiles-check-eligibility.md#match-your-end-customers). Your Anthropic account team has a script for this. If the end customer isn’t on the list, ask your account team.

### Create their user profile

Create the profile and attest that the end customer is on the list. Use the list ID from the previous step:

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

profile = client.beta.user_profiles.create(
    name="Example Co",
    policy_attestations={
        "efs_edc_20261119": {
            "type": "list",
            "eligibility_list_id": "elst_011CZkZEw1jJdr7oATSiWoB2",
        },
    },
    betas=["platform-efs-attestation-2026-11-05"],
)

print(profile.id)
```

Store the profile’s ID, which starts with `uprof_`, as `PROFILE_ID`. Before you go on, [wait for Anthropic to approve the profile](manage-claude-enterprise-frontier-safeguards-platforms-onboard.md#check-status). Retrieve it and check that `programs.efs.status` is `active`:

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

### Create their project

Create a Bedrock project for this end customer alone:

```python
aws bedrock create-project \
  --name example-co \
  --data-retention mode=aws_review \
  --region us-east-1
```



Keep the project’s ID (`PROJECT_ID`) and ARN from the response.

Never reuse a project or user profile for another end customer.

### Link the project to the profile

Get a new application token for the project. The token lasts about an hour.

```python
aws bedrock start-trusted-access-program-project-application \
  --program-identifier anthropic-efs \
  --project-identifier "$PROJECT_ID" \
  --region us-east-1
```



Store the response’s `applicationToken` in the `APPLICATION_TOKEN` environment variable.

Then, link the project and the profile with a credential that belongs to an Organization Admin. The SDK has no method for this endpoint, so send a custom request. Put the profile’s ID in the path, and set `workspace_arn` to the project’s ARN, exactly as AWS returned it:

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

profile_id = "uprof_011CZkZCu8hGbp5mYRQgUmz9"

link = client.post(
    f"/v1/user_profiles/{profile_id}/providers/aws/bedrock_workspaces",
    cast_to=object,
    body={
        "workspace_arn": "arn:aws:bedrock:us-east-1:123456789012:project/proj_abc123def456",
        "application_token": os.environ["APPLICATION_TOKEN"],
    },
    options={
        "headers": {"anthropic-beta": "user-profiles-bedrock-workspaces-2026-10-21"},
    },
)

print(link)
```

A successful response has an ID that starts with `bewo_`.

### Save the bucket and key on the project

Save them on each project, not on your account. Use the key’s ARN, the bucket’s ARN, and the ID of the account that owns the bucket:

```python
aws bedrock put-project-data-retention-storage \
  --project-identifier "$PROJECT_ID" \
  --model-provider anthropic \
  --storage-destination customer_managed \
  --storage-configuration "kmsKeyArn=arn:aws:kms:us-east-1:111122223333:key/1234abcd-12ab-34cd-56ef-1234567890ab,s3BucketArn=arn:aws:s3:::amzn-s3-demo-bucket,s3BucketOwner=111122223333" \
  --region us-east-1
```



If AWS returns a `ConflictException`, Anthropic’s approval hasn’t reached AWS yet. Try again in a few minutes.

### Turn on EFS for the project

Enroll the project in EFS:

```python
aws bedrock put-trusted-access-program-project-enrollment \
  --program-identifier anthropic-efs \
  --project-identifier "$PROJECT_ID" \
  --opt-in enabled \
  --region us-east-1
```



## 4. Send requests

Send every EFS request to the `bedrock-runtime` endpoint in the project’s Region, and name both the project and its linked user profile. With a missing or different profile, the request fails with a 400 error. A request that names no project can be served without EFS and with no error.

With the Anthropic SDK, [install the latest version and its Bedrock package](../Guides/build-with-claude-claude-in-amazon-bedrock.md#install-an-sdk). Its `bedrock-runtime` client calls `InvokeModel`, so send the project ID in the `X-Amzn-Bedrock-ProjectIdentifier` header. The SDK’s workspace ID argument doesn’t name the project.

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
from anthropic import AnthropicBedrock

client = AnthropicBedrock(aws_region="us-east-1")

message = client.messages.create(
    model="us.anthropic.claude-fable-5-2",
    max_tokens=128,
    messages=[{"role": "user", "content": "Hello"}],
    user_profile_id="uprof_011CZkZCu8hGbp5mYRQgUmz9",
    extra_headers={"X-Amzn-Bedrock-ProjectIdentifier": "proj_abc123def456"},
)

print(message.content)
```

Each API, including its streaming version, takes the two IDs in its own way:

| API | Project ID | `user_profile_id` |
|:---|:---|:---|
| Messages | `anthropic-workspace-id` header | Body |
| `InvokeModel` | `X-Amzn-Bedrock-ProjectIdentifier` header | Body |
| `Converse` | `projectIdentifier` in the body | `additionalModelRequestFields` |

In an AWS SDK, pass the project ID as `projectIdentifier`. A request that names an end customer’s project can’t use an application inference profile.

## Review Safety Cases

When automated review finds possible misuse, a Case file appears in the bucket under `review-cases/`. It lists the flagged transcripts. Whoever holds the bucket should:

1.  Read the transcripts and [investigate the Safety Case](manage-claude-enterprise-frontier-safeguards-flagged-cases.md#investigate).
2.  Within 7 calendar days of the Case’s arrival, save a response as `review-responses/CASE_ID.json`, with the Case’s ID as `CASE_ID`. Use only the following fields, because a response with other fields is dropped.

```python
{
  "schema_version": 1,
  "case_id": "<id from the Case file>",
  "submitted_at": "2026-12-17T19:12:40Z",
  "determination": "no_violation",
  "policy_categories": [],
  "verdicts": []
}
```



For a violation, set `determination` to `violation` and copy the Case’s `policy_categories` that you confirmed, up to four. If none fits, use the category `other`.

If an end customer’s Safety Cases go unanswered and Anthropic can’t reach you, that end customer might lose access to [the models that EFS covers](manage-claude-enterprise-frontier-safeguards-platforms.md#availability). To ask for access back, contact your Anthropic account team.

## Keep access working

[Track each end customer’s approval status](manage-claude-enterprise-frontier-safeguards-platforms-manage-customers.md#respond-to-status-changes), and [use the newest eligibility list](manage-claude-enterprise-frontier-safeguards-platforms-manage-customers.md#check-for-new-versions) for new end customers.

If a key or bucket becomes unavailable, restore access within 24 hours. After that, the end customers who use that bucket and key can lose access to [the models that EFS covers](manage-claude-enterprise-frontier-safeguards-platforms.md#availability).

## Turn off EFS for an end customer

Without EFS, Amazon stores and reviews an end customer’s retained requests. When an end customer leaves EFS or loses approval, do the following:

1.  [Send their requests without a project](#without-efs).
2.  Repeat [Turn on EFS for the project](#turn-on-efs) with `--opt-in disabled`.

After that, requests that still name the project can fail with a 400 error.

## Other kinds of end customer

Some end customers need a change to their user profile:

[TABLE]

### If an end customer doesn’t use EFS

End customers without EFS don’t need a project. [Create their user profile](manage-claude-user-profiles-attribute-requests.md#send-the-create-request) without the attestation, and send only their [user profile ID](manage-claude-user-profiles-platforms.md#amazon-bedrock-models). If their requests are retained, Amazon stores and reviews them.

To serve them Claude Fable models, set your account’s retention mode in each Region that you use:

```python
aws bedrock put-account-data-retention --mode aws_review --region us-east-1
```



## What differs on Amazon Bedrock

The EFS pages that this page links to describe Claude Platform. Read them with these changes:

| Where a page describes | On Amazon Bedrock |
|:---|:---|
| A workspace with EFS on | Use the end customer’s project. |
| A workspace without EFS | [Send requests without a project](#without-efs). |
| Setting up storage | [Set it up through AWS](#bucket-and-key). |
| Getting Safety Cases | They come [only as files](#review-safety-cases). |
| Alerts for new Safety Cases | Use [S3 event notifications](#create-bucket-and-key). |

## More on EFS for your customers



[Offer EFS to your customers](manage-claude-enterprise-frontier-safeguards-platforms.md)

How it works, and which path fits.

[PreviousFor your internal organization](manage-claude-enterprise-frontier-safeguards-platforms-internal-organization.md)[NextOn Google Cloud (Google managed)](manage-claude-enterprise-frontier-safeguards-platforms-claude-on-google-cloud.md)
