---
title: "Notices (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/compliance/review/notices
description: "List Review Notices"
updated: 2026-12-01
---

# Notices (Beta)

## List Review Notices

**GET** `/v1/compliance/review/notices`

List Anthropic's notices to the organizations that the API key can reach, newest first by default. A notice is returned only if the API key can read every case in its `case_ids`.

To poll, store the largest `created_at` you have read, and send it as the at-or-after filter on `created_at`. Read every page, match results by `id`, and store the new largest value after the last page.

An Admin API key with the `read:compliance_review_cases` scope can call this endpoint.

[Parameters, response and examples](notices/list.md)

## Domain types

### Beta Compliance Review Notice

- `BetaComplianceReviewNotice object`

  A message from Anthropic to an organization about its review cases or about the organization as a whole, such as a request to respond by a date, a warning, or a question. A notice doesn't change after Anthropic sends it.

  - `type: "compliance_review_notice"`

    The object type, always `compliance_review_notice`.

  - `id: string`

    The unique ID of the notice (`rvn_...`).

  - `case_ids: array of string`

    The IDs of the cases that the notice is about (`rvc_...`). Empty when the notice is about the whole organization.

  - `created_at: string`

    When Anthropic sent the notice.

    format: date-time

  - `kind: BetaComplianceReviewNoticeKind`

    What kind of notice this is.

    - `type: "response_requested" or "warning" or "question"`

      `response_requested` asks you to respond to the cases in `case_ids`. For `warning` and `question`, `message` explains how to answer if an answer is needed. New values can appear, so accept a value that you don't know.

      - `"response_requested"`
      - `"warning"`
      - `"question"`
  - `message: string`

    The text of the notice.

  - `organization_id: string`

    The UUID of the organization that the notice is for.

  - `respond_by: string or null`

    The time by which Anthropic asks for an answer. Null when there is no deadline. Missing it changes nothing on a case, and the time to respond to a case can end before it.

    format: date-time

### Beta Compliance Review Notice Kind

- `BetaComplianceReviewNoticeKind object`

  The kind of a review notice.

  - `type: "response_requested" or "warning" or "question"`

    `response_requested` asks you to respond to the cases in `case_ids`. For `warning` and `question`, `message` explains how to answer if an answer is needed. New values can appear, so accept a value that you don't know.

    - `"response_requested"`
    - `"warning"`
    - `"question"`
