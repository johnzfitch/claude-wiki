---
title: "Review (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/compliance/review
description: "Cases, Items, Notices"
updated: 2026-12-01
---

# Review (Beta)

## Domain types

### Beta Compliance Review Order

- `BetaComplianceReviewOrder = "asc" or "desc"`

  A sort direction: `asc` or `desc`.

  - `"asc"`

    Oldest first.

  - `"desc"`

    Newest first.

## Review › Cases

### List Review Cases

**GET** `/v1/compliance/review/cases`

List the review cases of every organization that the API key can reach, newest first by default. Both open and closed cases are returned unless `status` is set.

To sync, store the largest `updated_at` you have read, and send it as the at-or-after filter on `updated_at`, sorted by `updated_at` ascending. That finds new cases, newly closed cases, and cases with a new notice. Read every page, match results by `id`, and store the new largest value after the last page.

A request with the `anthropic-user-profile-id` header and no `user_profile_id` parameter returns a 400 error.

An Admin API key with the `read:compliance_review_cases` scope can call this endpoint.

[Parameters, response and examples](review/cases/list.md)

### Get Review Case

**GET** `/v1/compliance/review/cases/{case_id}`

Read one review case.

A case that the API key can't reach, or that Anthropic hasn't sent, returns the same 404 as a case that doesn't exist.

An Admin API key with the `read:compliance_review_cases` scope can call this endpoint.

[Parameters, response and examples](review/cases/retrieve.md)

### Respond to Review Case

**POST** `/v1/compliance/review/cases/{case_id}/respond`

Send your conclusion on a review case. A response closes the case, and a closed case can't be reopened.

Only the first response counts. A request is safe to send again: if the closed case has a response with the same field values, in any list order, the API returns 200 and changes nothing. If the closed case has a different response, or none, the API returns a 400 with `case_closed` in `error.details.error_code`.

If your end customer reviews this case instead of you, the API returns a 403 with `case_reviewed_by_end_customer` in `error.details.error_code`.

An Admin API key with the `write:compliance_review_cases` scope can call this endpoint.

[Parameters, response and examples](review/cases/respond.md)

## Review › Notices

### List Review Notices

**GET** `/v1/compliance/review/notices`

List Anthropic's notices to the organizations that the API key can reach, newest first by default. A notice is returned only if the API key can read every case in its `case_ids`.

To poll, store the largest `created_at` you have read, and send it as the at-or-after filter on `created_at`. Read every page, match results by `id`, and store the new largest value after the last page.

An Admin API key with the `read:compliance_review_cases` scope can call this endpoint.

[Parameters, response and examples](review/notices/list.md)

## Review › Items

### Get Review Item

**GET** `/v1/compliance/review/items/{item_id}`

Get a message that Anthropic flagged for your organization to review, including its request and response. If the message was recorded with a user profile, send the profile's ID in the `anthropic-user-profile-id` header.

In a Claude Console organization, use an OAuth token with the `flagged_messages:read` scope. Its user or service account must have the Admin role.

For a Compliance Access Key, use the `read:compliance_review_items` scope. If the key belongs to a parent organization or to an organization under one, you can use `read:compliance_user_data` or `read:org_audit` instead.

You'll get the same 404 whether the message doesn't exist, isn't flagged or can't be read with your credential. You may also get a 404 if a flagged message is outside your credential's organization or belongs to your end customer's user profile or Workspace.

If your encryption key or storage bucket refuses the read, you'll get a 400 with `error.details.error_code` set to `cmek_key_disabled`, `storage_bucket_unreadable` or `customer_storage_refusal_unattributed`.

[Parameters, response and examples](review/items/retrieve.md)
