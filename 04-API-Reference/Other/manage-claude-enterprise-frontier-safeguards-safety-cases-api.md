---
title: "Safety Cases API - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/safety-cases-api"
category: "04-API-Reference/Other"
fetched_at: "2026-12-18T06:27:14Z"
tags: ["api"]
---

2.  [Safety Cases](manage-claude-enterprise-frontier-safeguards-flagged-cases.md)

# Safety Cases API

List, read, and respond to Safety Cases over HTTP with the Compliance API.

Feature of  
- [Enterprise Frontier Safeguards](manage-claude-enterprise-frontier-safeguards-overview.md)

Status  
Beta

Models  
- All models

APIs  
- Messages API

Platforms  
- Claude API
- Claude Platform on AWS
- Google CloudAnthropic managed

[Availability details](#feature-availability)[Details](#feature-availability)

Cloud platform

Cloud platform: Claude PlatformClaude Platform on AWSClaude Models on Google Cloud (Anthropic managed)Claude PlatformClaude Platform on AWSGoogle Cloud (Anthropic managed)

Suppose Anthropic sends you a Safety Case, and your team has 7 calendar days to notice it, investigate, and respond. With the Safety Cases API, your own tools can find each new Safety Case, read its flagged messages, and send your team’s response.

The API is in beta and is part of the [Compliance API](manage-claude-compliance-api.md). To learn which Safety Cases you get and how your team reviews them, see [Review Safety Cases](manage-claude-enterprise-frontier-safeguards-flagged-cases.md).



Enterprise Frontier Safeguards is in beta. It’s available under your agreement with Anthropic, such as the Internal use only terms, the [Commercial Terms of Service](https://www.anthropic.com/legal/commercial-terms), and the [Service Specific Terms](https://www.anthropic.com/legal/service-specific-terms).

## Get access

To get access to the Safety Cases API:

1.  **Turn on the Compliance API.** If it’s off, see [Set up the Compliance API](manage-claude-compliance-api-access.md#set-up-the-compliance-api).
2.  **Create a Console Admin API key.** While the Safety Cases API is available to your organization, every such key that you create gets access to it. For that reason, limit who can create and hold these keys. As an organization admin, follow [Create a key for a Claude Console organization](manage-claude-admin-api-keys.md#create-a-key-for-a-claude-console-organization). There are no scopes to select.

A key gets this access only if you create it while the API is available to your organization. An earlier key never gains it, and a test organization’s keys don’t get it.

To test the key, [list your Safety Cases](#poll) with it:

| Response | What it means and what to do |
|:---|:---|
| 200, even with an empty list | Your key can list Safety Cases. |
| 401, 403, or 404 | Your key can’t list Safety Cases. Check that you sent the whole key, then create another Console Admin API key and try again. |
| 403 or 404 with the new key | The API isn’t available to your organization. |
| 403, after your organization joins a parent organization | Keys that you created before then lose access. Create another Console Admin API key. |

Delete any Console Admin API keys that you don’t need.

The key reaches only its own organization’s Safety Cases and messages, even under a parent organization. It’s a full Console Admin API key, and it gets these three scopes automatically:

| Scope | What it allows |
|:---|:---|
| `read:compliance_review_cases` | List and read Safety Cases and Safety Notices, which never hold a message’s prompt or response. |
| `read:compliance_review_items` | Read the prompt, response, and sender of a flagged message. |
| `write:compliance_review_cases` | Respond to a Safety Case. |

Other keys can also read this data:

- **Safety Cases and Safety Notices:** Where the API is available, keys with [`read:org_audit`](manage-claude-enterprise-admin-api-key-scopes.md#across-several-apis) can read only their own organization’s Safety Cases and Safety Notices. They can do this only if that organization has a parent organization.
- **Flagged messages:** In some organizations, keys with `read:org_audit` can also read the flagged messages, and so can keys with `read:compliance_user_data`. Some of these keys reach the flagged messages of every organization under their parent organization.

1.  **Turn on the Compliance API.** If it’s off, see [Set up the Compliance API](manage-claude-compliance-api-access.md#set-up-the-compliance-api).
2.  **Allow the IAM actions.** The calling IAM principal needs the [IAM actions for Safety Cases](../Endpoints/claude-platform-on-aws-iam-actions.md#safety-cases) and the [two AWS STS actions](../Guides/build-with-claude-claude-platform-on-aws.md#iam-policies) that every caller needs. The Safety Case actions cover every workspace, so limit who gets them.
3.  **Choose a base URL.** Use any region’s [base URL](../Guides/build-with-claude-claude-platform-on-aws.md#making-requests), because each one returns the Safety Cases of every region.
4.  **Authenticate with your [AWS credentials](../Guides/build-with-claude-claude-platform-on-aws.md#authentication).** You don’t need the `anthropic-workspace-id` header.
5.  **Adapt the samples.** This page’s samples send a Console Admin API key to `https://api.anthropic.com`. Use your own credentials and base URL in each one, as the samples in [Making requests on Claude Platform on AWS](../Guides/build-with-claude-claude-platform-on-aws.md#making-requests) do.

To test your access, [list your Safety Cases](#poll). A 200 response means that you can list them, even if the list is empty.

1.  **Turn on the Compliance API.** If it’s off, see [Set up the Compliance API](manage-claude-compliance-api-access.md#set-up-the-compliance-api).
2.  **Grant the IAM permissions.** The caller needs the [permissions for Safety Cases](../Endpoints/claude-models-on-google-cloud-anthropic-managed-iam-permissions.md#compliance), which `roles/claude.admin` includes. The permissions cover every workspace, so limit who gets them.
3.  **Use the [base URL without the workspace](../Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md#making-requests).** Append the API’s path to it, such as `/v1/compliance/review/cases`.
4.  **Authenticate with your [Google Cloud credentials](../Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md#authentication).**
5.  **Adapt the samples.** This page’s samples send a Console Admin API key to `https://api.anthropic.com`. Use your own credentials and base URL in each one, as the samples in [Making requests on Claude Models on Google Cloud (Anthropic managed)](../Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md#making-requests) do.

To test your access, [list your Safety Cases](#poll). A 200 response means that you can list them, even if the list is empty.

Send the [`anthropic-version`](../Endpoints/versioning.md) header on every request. If a request fails, see [Safety Cases API troubleshooting](manage-claude-enterprise-frontier-safeguards-safety-cases-api-troubleshooting.md).

## Poll for Safety Cases

Check the Safety Cases API regularly for new Safety Cases, so that you can respond promptly.

On your first run, leave `updated_at[gte]` out. Then, store the largest `updated_at` you have read, and send it as `updated_at[gte]` on the next run:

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
client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_ADMIN_KEY"])

cases = client.beta.compliance.review.cases.list(
    updated_at_gte="2026-11-23T18:15:34Z",
    order_by="updated_at",
    order="asc",
    limit=100,
)

# Automatically fetches more pages as needed, so `limit` sets the page size, not the total.
for case in cases:
    print(case.id, case.status.type, case.updated_at)
```

Response



```python
{
  "data": [
    {
      "type": "compliance_review_case",
      "id": "rvc_01Hq3Zt8KpWv5NcR2yLbXs7D",
      "organization_id": "abcdef01-2345-6789-abcd-ef0123456789",
      "status": { "type": "open" },
      "created_at": "2026-11-23T18:42:07.106255Z",
      "updated_at": "2026-11-23T18:42:07.106255Z",
      "workspace_id": "wrkspc_01AbCdEfGhJkLmNpQrStUvWx",
      "policy_categories": ["cyber"],
      "enforcement_action": null,
      "transcripts": [
        {
          "item_id": "msg_01XFDUDYJgAACzvnptvVoYEL",
          "user_profile_id": null
        }
      ]
    }
  ],
  "next_page": null
}
```

This request returns Safety Cases that opened, closed, or got a Safety Notice since that time. To read one Safety Case, send `GET /v1/compliance/review/cases/{case_id}`.

Follow these recommendations when you build a polling job:

- **Read every page.** To read the next page, send `next_page` as `page` until the request returns `next_page` as `null`. A page can be short or empty while `next_page` is set.
- **Don’t keep `next_page` between runs.** It works only within one list result, and the API refuses it with a 400 error if the filters or the order differ.
- **Update your copy of each Safety Case by `id`.** The API also returns Safety Cases slightly older than the time you send, and returns one again when it closes or gets a Safety Notice.
- **Filter on `updated_at`, not `created_at`.** A filter on `created_at` misses a Safety Case that closes or gets a Safety Notice after you first read it, and it can miss a new one.

A closed Safety Case has `status.type` set to `closed`, and `status.reason.type` says why:

| `status.reason.type` | What it means |
|:---|:---|
| `responded` | Anthropic has your response. |
| `window_ended` | Anthropic got no valid response within 7 calendar days of `created_at`. |
| `ended_by_anthropic` | Anthropic ended the Safety Case before that. |

Anthropic can add fields, `policy_categories` values, `enforcement_action` types, and close reasons, so accept the ones you don’t know.

### Poll for Safety Notices

A Safety Notice is a message from Anthropic about one or more of your Safety Cases or about your organization as a whole. It can ask for an answer by a set time. Its `kind.type` says what kind it is:

| `kind.type` | What it is |
|:---|:---|
| `response_requested` | A request to respond. To answer, [respond to the Safety Case](#respond). |
| `warning` | A warning. |
| `question` | A question. To answer, contact your Anthropic account team. |

Anthropic can add other kinds, so accept the ones you don’t know. Don’t rely on a Safety Notice to remind you of an open Safety Case: one with no file in your Case bucket gets no automatic reminder.

To read Safety Notices, poll `GET /v1/compliance/review/notices`:

- **Send `created_at[gte]` and `order=asc`,** and store the largest `created_at` you have read. Safety Notices have no `updated_at` or `order_by`, and they never change.
- **Read every page,** as you do for Safety Cases.
- **Match Safety Notices by `id`,** because results can repeat.

A list of Safety Notices looks like this:

Response



```python
{
  "data": [
    {
      "type": "compliance_review_notice",
      "id": "rvn_01Jt5Yw2MnQx8VbK4zRcHd6F",
      "organization_id": "abcdef01-2345-6789-abcd-ef0123456789",
      "case_ids": ["rvc_01Hq3Zt8KpWv5NcR2yLbXs7D"],
      "kind": { "type": "response_requested" },
      "created_at": "2026-11-27T18:00:00Z",
      "message": "Anthropic has found no valid response to the Case in case_ids. Review the Case and write your response file before the time in respond_by. If you wrote a valid response file in the last hour, ignore this notice.",
      "respond_by": "2026-11-30T18:42:07Z"
    }
  ],
  "next_page": null
}
```

`respond_by` is `null` if the Safety Notice has no deadline. A [Safety Notice file](manage-claude-enterprise-frontier-safeguards-safety-case-files.md#notice) has the same fields, without `type` and `organization_id`, and with `schema_version`.

### How the fields differ from the file

Anthropic can also write Safety Cases to a bucket in your own cloud account, as [Safety Case files](manage-claude-enterprise-frontier-safeguards-safety-case-files.md). The files are another way to read and respond to Safety Cases. The files use the API’s field names, with these differences:

| In the API | In the [Safety Case file](manage-claude-enterprise-frontier-safeguards-safety-case-files.md#safety-case-file) |
|:---|:---|
| `type`, `organization_id` | Not in the file |
| `transcripts[].user_profile_id` is `null` if there’s none or if the message is more than 28 days old | The key is left out if there’s none |
| Not in the API | `schema_version`, `transcripts[].object_key`, `derived_data_object_keys` |
| A closed Safety Case always has a `status.reason` | `status.reason` can be `null` |
| `updated_at` also changes when a Safety Notice names the Safety Case | `updated_at` changes only when Anthropic writes the file |
| Times with fractions of a second | Times in whole seconds. `created_at` can be slightly earlier. |

## Read a message

To investigate a Safety Case, read the flagged messages that it lists in `transcripts`.

Messages expire, so read and save each one as soon as the Safety Case arrives. A read returns the message’s expiry time in `content_expires_at`. That time is at most 28 days after the message’s own `created_at`, and an open Safety Case doesn’t extend it. A message can stop being readable before that time.

To read a message, send its `item_id`:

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
client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_ADMIN_KEY"])

item = client.beta.compliance.review.items.retrieve("msg_01XFDUDYJgAACzvnptvVoYEL")

print(item.to_json())
```

The response holds the message and the sender that Anthropic recorded:

Response



```python
{
  "type": "compliance_review_item",
  "id": "msg_01XFDUDYJgAACzvnptvVoYEL",
  "organization_id": "abcdef01-2345-6789-abcd-ef0123456789",
  "created_at": "2026-11-23T17:58:12.482913Z",
  "content_expires_at": "2026-12-21T17:58:12.482913Z",
  "workspace_id": "wrkspc_01AbCdEfGhJkLmNpQrStUvWx",
  "actor": {
    "type": "user_actor",
    "user_id": "user_01JkWm4Rt7YpXc2NvBq9sZdH",
    "email_address": "user@example.com"
  },
  "user_profile_id": null,
  "read_reason": { "type": "safeguards_review" },
  "details": {
    "type": "message",
    "message_id": "msg_01XFDUDYJgAACzvnptvVoYEL",
    "model": "claude-opus-5-5",
    "content": {
      "type": "create_message",
      "request": {
        "model": "claude-opus-5-5",
        "max_tokens": 1024,
        "messages": [{ "role": "user", "content": "Hello, Claude" }]
      },
      "response": {
        "id": "msg_01XFDUDYJgAACzvnptvVoYEL",
        "type": "message",
        "role": "assistant",
        "content": [{ "type": "text", "text": "Hello! How can I help you today?" }]
      }
    },
    "content_unavailable_reason": null
  }
}
```

`details.content` holds the stored request and response. Its `response` is `null` if no response was stored. The content isn’t an exact copy, because Anthropic makes these changes:

- Cuts some URLs to their host
- Redacts MCP server tokens
- Removes thinking blocks
- Can replace an image or a document with resized images or a placeholder

Anthropic can add other `actor`, `read_reason`, and `content_unavailable_reason` types, so accept the ones you don’t know. If a read returns an error or no content, see [Safety Cases API troubleshooting](manage-claude-enterprise-frontier-safeguards-safety-cases-api-troubleshooting.md).

### Identify the sender

Anthropic records at most one sender for each message, in `actor`. If Anthropic recorded no sender, `actor` is `null`.

The type of `actor` depends on the sender:

| Sender | `actor` |
|:---|:---|
| A [personal key](manage-claude-api-keys.md#key-types) or a user’s sign-in | A `user_actor`, with the account’s `user_id` and `email_address` |
| A workspace key | An `api_actor`, with the key’s `api_key_id` |
| A service account | A `service_account_actor`, with its `service_account_id` |

A `user_actor` identifies the account, not the person who wrote the prompt. `email_address` is always `null` in an organization with no parent organization, and it can be `null` in others.

The sender is a `federated_actor`, which names the AWS caller:

| Field | What it holds |
|:---|:---|
| `provider.signed_principal` | The IAM principal’s ARN, which AWS signs. |
| `subject` | The caller’s identifier. If it’s a role session’s ARN, the caller might have chosen the session name. |

The sender is a `federated_actor`, which names the Google Cloud caller:

| Field                     | What it holds           |
|:--------------------------|:------------------------|
| `subject`                 | The caller’s identifier |
| `provider.project_number` | The project’s number    |

To find the person who wrote the prompt, use your own logs (see [Log message IDs](manage-claude-enterprise-frontier-safeguards-flagged-cases.md#log-message-ids)).

### Limits on message reads

Whether you can read a message that you sent with a user profile depends on the key:

- **A Console Admin API key** can’t read such a message. That request returns a 404 error. Anthropic writes the message’s [Transcript](manage-claude-enterprise-frontier-safeguards-safety-case-files.md#transcript) to the workspace’s Case bucket, if it has one.
- **Other keys** can read such a message in some organizations (see [Get access](#get-access)).

With a key that can read such a message, what you send in the `anthropic-user-profile-id` header depends on the message:

- **A message with a user profile:** Send the user profile’s ID. A missing ID or another user profile’s ID returns a 404 error.
- **Any other message:** Leave the header out. A read that sends an ID returns a 404 error.

These limits apply to every read:

- **Listed messages:** You can read a message only if one of your Safety Cases lists it.
- **User profiles:** You can’t read a message that you sent with a user profile. If the workspace has a Case bucket, use the message’s [Transcript](manage-claude-enterprise-frontier-safeguards-safety-case-files.md#transcript) in that bucket.
- **Rate limit:** Your organization can send 40 message reads per minute. Reads over that limit return a 429 error.

Leave the `anthropic-user-profile-id` header out of every message read, because a read that sends it fails.

## Respond to a Safety Case

After you investigate a Safety Case, respond to tell Anthropic what you found. [Respond to a Safety Case](manage-claude-enterprise-frontier-safeguards-flagged-cases.md#respond-to-a-case) says what a response confirms, and [If you don’t respond](manage-claude-enterprise-frontier-safeguards-flagged-cases.md#if-you-dont-respond) says what happens without one.



A response closes the Safety Case, so you can’t change your response later.

Send one request within 7 calendar days of the Safety Case’s `created_at`:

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
client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_ADMIN_KEY"])

case = client.beta.compliance.review.cases.respond(
    "rvc_01Hq3Zt8KpWv5NcR2yLbXs7D",
    determination="violation",
    policy_categories=["cyber"],
)

print(case.status.type)
```

`determination` is required, `policy_categories` is required with `violation`, and `verdicts` is optional:

| Field | What to send |
|:---|:---|
| `determination` | `violation` or `no_violation`, for the Safety Case as a whole |
| `policy_categories` | With `violation`, one to four categories that you confirmed, such as `cyber`, or `other` if none fits. `benign` and `undetermined` return a 400 error. With `no_violation`, leave it out or send an empty list. |
| `verdicts` | To judge messages separately, a list with an `item_id`, a `determination`, and a `policy_category` (a category or `null`, and always `null` with `no_violation`) for each. |

A 200 response returns the closed Safety Case, with `status.reason.type` set to `responded`. That confirms that Anthropic has received your response.

Anthropic counts the first response, whether it arrives through the API or as a file:

| What you send next | What the API returns |
|:---|:---|
| The same response again | A 200 response. Nothing changes, so it’s safe to retry. |
| Any other valid response to a closed Safety Case | A 400 error with `error.details.error_code` set to `case_closed`. |

## Availability

Cloud platform  
Cloud platform: Claude API

Availability requirements for Safety Cases API are the same across all supported platforms.

Claude API

Status  
Beta

API  
- Messages API

Models  
- All models

Claude Platform on AWS

Status  
Beta

API  
- Messages API

Models  
- All models

Claude Models on Google Cloud (Anthropic managed)

Status  
Beta

API  
- Messages API

Models  
- All models

[PreviousSafety Case files](manage-claude-enterprise-frontier-safeguards-safety-case-files.md)[NextSafety Cases API troubleshooting](manage-claude-enterprise-frontier-safeguards-safety-cases-api-troubleshooting.md)
