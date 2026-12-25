---
title: "Safety Cases API troubleshooting"
source_url: https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/safety-cases-api-troubleshooting
description: "Fix Safety Cases API requests that fail, and investigate flagged messages that you can't read."
updated: 2026-12-24
---

# Safety Cases API troubleshooting

Find your symptom by what the [Safety Cases API](safety-cases-api.md) returned. A message read is a request to [read a flagged message](safety-cases-api.md#read-a-message). For an error that isn’t listed here, see [Handle Compliance API errors](../compliance-errors.md).

## Every request returns a 400 error

Check both of these:

* The Compliance API is on. To turn it on, see [Set up the Compliance API](../compliance-api-access.md#set-up-the-compliance-api).
* Each request sends the [`anthropic-version`](../../../api-reference/versioning.md) header.

## You can’t list Safety Cases

If the request returns a 401, 403, or 404 error, check your setup against each step in [Get access](safety-cases-api.md#get-access).

## A request returns a 429 or 503 error

Retry the request later. (**Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed):** Keep message reads within their [rate limit](safety-cases-api.md#limits-on-message-reads).)

## A message read returns a 400 error

Find `error.details.error_code` in the following list, fix the cause, and try again:

* **`cmek_key_disabled`:** Your customer-managed key refused the read. See [`cmek_key_disabled`](../cmek-troubleshooting.md#cmek_key_disabled).
* **`storage_bucket_unreadable`:** Your bucket refused the read. See [If your bucket stops working](external-storage-manage.md#if-your-bucket-stops-working).
* **`customer_storage_refusal_unattributed`:** Your customer-managed key or your bucket refused the read. Anthropic can’t tell which, so check both.

If the error continues, [contact your Anthropic account team](flagged-cases.md#reach-out-for-help).

## A message read returns a 401 error

Your credential is invalid, expired, or revoked, so get a new one.

**Claude Platform:** That credential is an [access token for flagged messages](safety-cases-api.md#read-a-message). Unset `ANTHROPIC_AUTH_TOKEN` if it holds an old token.

## A message read returns a 403 error

**Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed):** Check your setup against each step in [Get access](safety-cases-api.md#get-access).

> **Claude Platform:**
>
> Send an [access token for flagged messages](safety-cases-api.md#read-a-message). It needs the `flagged_messages:read` scope, and its user or service account needs the admin role. Unset `ANTHROPIC_API_KEY` and `ANTHROPIC_AUTH_TOKEN` if they hold other credentials.
>
> If your organization has an [IP allowlist](../ip-allowlist.md), send the request from an address on it.

## Every message read returns a 404 error

**Claude Platform:** Send an [access token for flagged messages](safety-cases-api.md#read-a-message). A Developer API key returns this error. Unset `ANTHROPIC_API_KEY` and `ANTHROPIC_AUTH_TOKEN` if they hold other credentials.

Check your requests against the [limits on message reads](safety-cases-api.md#limits-on-message-reads), and try again later. If the errors continue, [contact your Anthropic account team](flagged-cases.md#reach-out-for-help) about these possible causes:

* Anthropic hasn’t turned on message reads for your organization.
* Your organization no longer has Anthropic’s approval to [turn off Anthropic Human Review](human-review-and-access-transparency.md#turn-off-anthropic-human-review).

## Some message reads return a 404 error

Check the request against the [limits on message reads](safety-cases-api.md#limits-on-message-reads). Then, try again later, because the error can be temporary. If you still can’t read the message, [investigate it another way](#you-still-cant-read-a-message).

The possible causes of a lasting error include these:

* **Claude Platform:** The message has expired or is no longer flagged.
* **Claude Platform:** None of your Safety Cases lists the message.
* **Claude Platform:** You sent the message with a [user profile](../user-profiles.md), and your credential can’t read such messages.
* **Claude Platform:** The `anthropic-user-profile-id` header doesn’t match the message.
* **Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed):** The message has expired or is no longer flagged.
* **Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed):** None of your Safety Cases lists the message.
* **Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed):** You sent the message with a [user profile](../user-profiles.md).
* **Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed):** You sent the message before the workspace started using its [safety data bucket](faq.md#glossary).
* **Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed):** You sent the message before message reads became available on your platform.
* **Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed):** The message has no stored copy. A read of such a message can return either this error or [no content](#a-message-read-returns-no-content).

## A message read keeps returning a 503 error

If the workspace has a customer-managed key, check that key (see [Troubleshoot CMEK](../cmek-troubleshooting.md)). If you still can’t read the message, [investigate it another way](#you-still-cant-read-a-message).

**Claude Platform on AWS:** A message that you sent before the workspace started using its [safety data bucket](faq.md#glossary) can keep returning this error.

## A message read returns no content

Investigate the message with your own logs (see [Log message IDs](flagged-cases.md#best-practices)).

When Anthropic can’t return a message’s text, `details.content` is `null`, and `details.model` can be `null` too. `details.content_unavailable_reason.type` says why:

* **`not_captured`:** No copy was stored.
* **`stored_copy_unavailable`:** Anthropic can’t return the stored copy.

## You still can’t read a message

If the workspace has a [Case bucket](faq.md#glossary), look for the message’s [Transcript](safety-case-files.md#transcript) in that bucket. The [Safety Case file](safety-case-files.md#safety-case-file) gives the Transcript’s location in `transcripts[].object_key`.

If there’s no Transcript, use your own logs. Either way, [respond to the Safety Case](flagged-cases.md#respond-to-a-safety-case) within its 7 days.
