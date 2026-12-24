---
title: "Safety Cases API troubleshooting - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/safety-cases-api-troubleshooting"
category: "04-API-Reference/Other"
fetched_at: "2026-12-24T06:23:58Z"
tags: ["api"]
---

2.  [Safety Cases](manage-claude-enterprise-frontier-safeguards-flagged-cases.md)

# Safety Cases API troubleshooting

Fix Safety Cases API requests that fail, and investigate flagged messages that you can’t read.

Cloud platform

Cloud platform: Claude PlatformClaude Platform on AWSClaude Models on Google Cloud (Anthropic managed)Claude PlatformClaude Platform on AWSGoogle Cloud (Anthropic managed)

Find your symptom by what the [Safety Cases API](manage-claude-enterprise-frontier-safeguards-safety-cases-api.md) returned. A message read is a request to [read a flagged message](manage-claude-enterprise-frontier-safeguards-safety-cases-api.md#read-a-message). For an error that isn’t listed here, see [Handle Compliance API errors](manage-claude-compliance-errors.md).

## Every request returns a 400 error

Check both of these:

- The Compliance API is on. To turn it on, see [Set up the Compliance API](manage-claude-compliance-api-access.md#set-up-the-compliance-api).
- Each request sends the [`anthropic-version`](../Endpoints/versioning.md) header.

## You can’t list Safety Cases

If the request returns a 401, 403, or 404 error, check your setup against each step in [Get access](manage-claude-enterprise-frontier-safeguards-safety-cases-api.md#get-access).

## A request returns a 429 or 503 error

Retry the request later. Keep message reads within their [rate limit](manage-claude-enterprise-frontier-safeguards-safety-cases-api.md#read-limits).

## A message read returns a 400 error

Find `error.details.error_code` in the following list, fix the cause, and try again:

- **`cmek_key_disabled`:** Your customer-managed key refused the read. See [`cmek_key_disabled`](manage-claude-cmek-troubleshooting.md#cmek-key-disabled).
- **`storage_bucket_unreadable`:** Your bucket refused the read. See [If your bucket stops working](manage-claude-enterprise-frontier-safeguards-external-storage-manage.md#if-your-bucket-stops-working).
- **`customer_storage_refusal_unattributed`:** Your customer-managed key or your bucket refused the read. Anthropic can’t tell which, so check both.

If the error continues, [contact your Anthropic account team](manage-claude-enterprise-frontier-safeguards-flagged-cases.md#get-help).

## A message read returns a 401 error

Your credential is invalid, expired, or revoked, so get a new one.

That credential is an [access token for flagged messages](manage-claude-enterprise-frontier-safeguards-safety-cases-api.md#read-a-message). Unset `ANTHROPIC_AUTH_TOKEN` if it holds an old token.

## A message read returns a 403 error

Check your setup against each step in [Get access](manage-claude-enterprise-frontier-safeguards-safety-cases-api.md#get-access).

Send an [access token for flagged messages](manage-claude-enterprise-frontier-safeguards-safety-cases-api.md#read-a-message). It needs the `flagged_messages:read` scope, and its user or service account needs the admin role. Unset `ANTHROPIC_API_KEY` and `ANTHROPIC_AUTH_TOKEN` if they hold other credentials.

If your organization has an [IP allowlist](manage-claude-ip-allowlist.md), send the request from an address on it.

## Every message read returns a 404 error

Send an [access token for flagged messages](manage-claude-enterprise-frontier-safeguards-safety-cases-api.md#read-a-message). A Developer API key returns this error. Unset `ANTHROPIC_API_KEY` and `ANTHROPIC_AUTH_TOKEN` if they hold other credentials.

Check your requests against the [limits on message reads](manage-claude-enterprise-frontier-safeguards-safety-cases-api.md#read-limits), and try again later. If the errors continue, [contact your Anthropic account team](manage-claude-enterprise-frontier-safeguards-flagged-cases.md#get-help) about these possible causes:

- Anthropic hasn’t turned on message reads for your organization.
- Your organization no longer has Anthropic’s approval to [turn off Anthropic Human Review](manage-claude-enterprise-frontier-safeguards-human-review-and-access-transparency.md#turn-off-anthropic-human-review).

## Some message reads return a 404 error

Check the request against the [limits on message reads](manage-claude-enterprise-frontier-safeguards-safety-cases-api.md#read-limits). Then, try again later, because the error can be temporary. If you still can’t read the message, [investigate it another way](#unreadable-message).

The possible causes of a lasting error include these:

- The message has expired or is no longer flagged.
- None of your Safety Cases lists the message.
- You sent the message with a [user profile](manage-claude-user-profiles.md), and your credential can’t read such messages.
- The `anthropic-user-profile-id` header doesn’t match the message.

- The message has expired or is no longer flagged.
- None of your Safety Cases lists the message.
- You sent the message with a [user profile](manage-claude-user-profiles.md).
- You sent the message before the workspace started using its [safety data bucket](manage-claude-enterprise-frontier-safeguards-faq.md#glossary).
- You sent the message before message reads became available on your platform.
- The message has no stored copy. A read of such a message can return either this error or [no content](#read-no-content).

## A message read keeps returning a 503 error

If the workspace has a customer-managed key, check that key (see [Troubleshoot CMEK](manage-claude-cmek-troubleshooting.md)). If you still can’t read the message, [investigate it another way](#unreadable-message).

A message that you sent before the workspace started using its [safety data bucket](manage-claude-enterprise-frontier-safeguards-faq.md#glossary) can keep returning this error.

## A message read returns no content

Investigate the message with your own logs (see [Log message IDs](manage-claude-enterprise-frontier-safeguards-flagged-cases.md#log-message-ids)).

When Anthropic can’t return a message’s text, `details.content` is `null`, and `details.model` can be `null` too. `details.content_unavailable_reason.type` says why:

- **`not_captured`:** No copy was stored.
- **`stored_copy_unavailable`:** Anthropic can’t return the stored copy.

## You still can’t read a message

If the workspace has a [Case bucket](manage-claude-enterprise-frontier-safeguards-faq.md#glossary), look for the message’s [Transcript](manage-claude-enterprise-frontier-safeguards-safety-case-files.md#transcript) in that bucket. The [Safety Case file](manage-claude-enterprise-frontier-safeguards-safety-case-files.md#safety-case-file) gives the Transcript’s location in `transcripts[].object_key`.

If there’s no Transcript, use your own logs. Either way, [respond to the Safety Case](manage-claude-enterprise-frontier-safeguards-flagged-cases.md#respond-to-a-case) within its 7 days.

[PreviousSafety Cases API](manage-claude-enterprise-frontier-safeguards-safety-cases-api.md)[NextEncryption keys (CMEK)](manage-claude-cmek.md)
