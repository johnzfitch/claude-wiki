---
title: "Cases (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/compliance/review/cases
description: "List Review Cases, Respond to Review Case, Get Review Case"
updated: 2026-12-09
---

# Cases (Beta)

## List Review Cases

**GET** `/v1/compliance/review/cases`

List the review cases of every organization that the API key can reach, newest first by default. Both open and closed cases are returned unless `status` is set.

To sync, store the largest `updated_at` you have read, and send it as the at-or-after filter on `updated_at`, sorted by `updated_at` ascending. That finds new cases, newly closed cases, and cases with a new notice. Read every page, match results by `id`, and store the new largest value after the last page.

A request with the `anthropic-user-profile-id` header and no `user_profile_id` parameter returns a 400 error.

An Admin API key with the `read:compliance_review_cases` scope can call this endpoint.

[Parameters, response and examples](cases/list.md)

## Get Review Case

**GET** `/v1/compliance/review/cases/{case_id}`

Read one review case.

A case that the API key can't reach, or that Anthropic hasn't sent, returns the same 404 as a case that doesn't exist.

An Admin API key with the `read:compliance_review_cases` scope can call this endpoint.

[Parameters, response and examples](cases/retrieve.md)

## Respond to Review Case

**POST** `/v1/compliance/review/cases/{case_id}/respond`

Send your conclusion on a review case. A response closes the case, and a closed case can't be reopened.

Only the first response counts. A request is safe to send again: if the closed case has a response with the same field values, in any list order, the API returns 200 and changes nothing. If the closed case has a different response, or none, the API returns a 400 with `case_closed` in `error.details.error_code`.

If your end customer reviews this case instead of you, the API returns a 403 with `case_reviewed_by_end_customer` in `error.details.error_code`.

An Admin API key with the `write:compliance_review_cases` scope can call this endpoint.

[Parameters, response and examples](cases/respond.md)

## Domain types

### Beta Compliance Review Case

- `BetaComplianceReviewCase object`

  A record of an organization's messages that Anthropic flagged and sent to the organization to review. It lists the messages by ID and doesn't include their content.

  - `type: "compliance_review_case"`

    The object type, always `compliance_review_case`.

  - `id: string`

    The unique ID of the case (`rvc_...`).

  - `created_at: string`

    When Anthropic sent the case. The time you have to respond starts here.

    format: date-time

  - `enforcement_action: BetaComplianceReviewEnforcementAction or null`

    The action that Anthropic took before it sent the case. Null when none of this field's types applied to the case at that time.

    - `BetaComplianceReviewRefusalAction object`

      At least one listed message ended in a refusal.

      - `type: "refusal"`
  - `organization_id: string`

    The UUID of the organization that sent the flagged messages, which the case belongs to.

  - `policy_categories: array of BetaComplianceReviewPolicyCategory`

    Anthropic's labels for why the messages were flagged, such as `cyber` or `fraud`. There is at least one. New values can appear, so accept a value that you don't know.

    - `"cyber"`
    - `"bio"`
    - `"chem"`
    - `"radnuc"`
    - `"cgw"`
    - `"mgw"`
    - `"io"`
    - `"fraud"`
    - `"violent_extremism"`
    - `"surveillance"`
    - `"human_exploitation"`
    - `"self_harm"`
    - `"adult_content"`
    - `"reasoning_extraction"`
    - `"frontier_llm"`
    - `"compromised_key"`
    - `"benign"`
    - `"other"`
    - `"undetermined"`
  - `status: BetaComplianceReviewCaseStatus`

    Whether Anthropic is still waiting for a response.

    - `BetaComplianceReviewCaseOpen object`

      Anthropic is waiting for a response to the case.

      - `type: "open"`
    - `BetaComplianceReviewCaseClosed object`

      Anthropic has stopped waiting for a response. A closed case stays closed.

      - `type: "closed"`
      - `reason: BetaComplianceReviewCaseCloseReason`

        Why the case closed. It doesn't change afterwards.

        - `type: "responded" or "window_ended" or "ended_by_anthropic"`

          `responded` means that Anthropic recorded a response. `window_ended` means that the time to respond ended with no response. `ended_by_anthropic` means that Anthropic ended the case before that time was over. New values can appear, so accept a value that you don't know.

          - `"responded"`
          - `"window_ended"`
          - `"ended_by_anthropic"`
  - `transcripts: array of BetaComplianceReviewTranscript`

    The flagged messages. There is at least one, and the list isn't paginated.

    - `item_id: string`

      The ID of the flagged message.

    - `user_profile_id: string or null`

      The ID of the user profile that the message belongs to. Null when the message belongs to none, or when the profile can no longer be looked up.

  - `updated_at: string`

    When the case last changed. It changes when Anthropic sends the case, when the case closes, and when Anthropic sends a notice about the case.

    format: date-time

  - `workspace_id: string or null`

    The ID of the workspace that sent the flagged messages (`wrkspc_...`). Null when the messages have no workspace, and it can be null for the default workspace.

### Beta Compliance Review Case Close Reason

- `BetaComplianceReviewCaseCloseReason object`

  Why a review case closed.

  - `type: "responded" or "window_ended" or "ended_by_anthropic"`

    `responded` means that Anthropic recorded a response. `window_ended` means that the time to respond ended with no response. `ended_by_anthropic` means that Anthropic ended the case before that time was over. New values can appear, so accept a value that you don't know.

    - `"responded"`
    - `"window_ended"`
    - `"ended_by_anthropic"`

### Beta Compliance Review Case Closed

- `BetaComplianceReviewCaseClosed object`, described above

### Beta Compliance Review Case Open

- `BetaComplianceReviewCaseOpen object`

  Anthropic is waiting for a response to the case.

  - `type: "open"`

### Beta Compliance Review Case Order By

- `BetaComplianceReviewCaseOrderBy = "created_at" or "updated_at"`

  The field that a list of review cases is sorted by: `created_at` or `updated_at`.

  - `"created_at"`

    Sort by when Anthropic sent the case.

  - `"updated_at"`

    Sort by when the case last changed.

### Beta Compliance Review Case Status

- `BetaComplianceReviewCaseStatus = BetaComplianceReviewCaseOpen or BetaComplianceReviewCaseClosed`

  The status of a review case.

  - `BetaComplianceReviewCaseOpen object`

    Anthropic is waiting for a response to the case.

    - `type: "open"`
  - `BetaComplianceReviewCaseClosed object`, described above

### Beta Compliance Review Case Status Filter

- `BetaComplianceReviewCaseStatusFilter = "open" or "closed"`

  A review case status to filter by: `open` or `closed`.

  - `"open"`

    Cases that Anthropic is waiting for a response to.

  - `"closed"`

    Cases that Anthropic has stopped waiting on.

### Beta Compliance Review Determination

- `BetaComplianceReviewDetermination = "violation" or "no_violation"`

  A conclusion on flagged messages: `violation` or `no_violation`.

  - `"violation"`

    The messages violated a policy.

  - `"no_violation"`

    The messages violated no policy.

### Beta Compliance Review Enforcement Action

- `BetaComplianceReviewEnforcementAction = BetaComplianceReviewRefusalAction`

  An action that Anthropic took on the flagged traffic. New types can appear, so accept a type that you don't know.

  - `BetaComplianceReviewRefusalAction object`

    At least one listed message ended in a refusal.

    - `type: "refusal"`

### Beta Compliance Review Policy Category

- `BetaComplianceReviewPolicyCategory = "cyber" or "bio" or "chem" or 16 more`

  Anthropic's label for why messages were flagged. `radnuc` is radiological or nuclear weapons, `cgw` is conventional weapons, `mgw` is military-grade weapons systems, `io` is influence operations, and `frontier_llm` is use of the model to accelerate frontier AI research and development in restricted ways. `benign` means reviewed and found within acceptable use, and `undetermined` means that the reviewed records do not support a category judgment. New values can appear, so accept a value that you don't know.

  - `"cyber"`
  - `"bio"`
  - `"chem"`
  - `"radnuc"`
  - `"cgw"`
  - `"mgw"`
  - `"io"`
  - `"fraud"`
  - `"violent_extremism"`
  - `"surveillance"`
  - `"human_exploitation"`
  - `"self_harm"`
  - `"adult_content"`
  - `"reasoning_extraction"`
  - `"frontier_llm"`
  - `"compromised_key"`
  - `"benign"`
  - `"other"`
  - `"undetermined"`

### Beta Compliance Review Refusal Action

- `BetaComplianceReviewRefusalAction object`

  At least one listed message ended in a refusal.

  - `type: "refusal"`

### Beta Compliance Review Transcript

- `BetaComplianceReviewTranscript object`

  One flagged message of a review case.

  - `item_id: string`

    The ID of the flagged message.

  - `user_profile_id: string or null`

    The ID of the user profile that the message belongs to. Null when the message belongs to none, or when the profile can no longer be looked up.

### Beta Compliance Review Verdict Param

- `BetaComplianceReviewVerdictParam object`

  Your conclusion on one message of a review case.

  - `determination: BetaComplianceReviewDetermination`

    Your conclusion on this message.

    - `"violation"`

      The messages violated a policy.

    - `"no_violation"`

      The messages violated no policy.

  - `item_id: string`

    The `item_id` of one of the case's `transcripts`.

  - `policy_category: optional BetaComplianceReviewViolatedPolicyCategory or null`

    The policy category that this message violated, from the values that the request's `policy_categories` accepts. Optional with `violation`. Leave it out with `no_violation`.

    - `"cyber"`
    - `"bio"`
    - `"chem"`
    - `"radnuc"`
    - `"cgw"`
    - `"mgw"`
    - `"io"`
    - `"fraud"`
    - `"violent_extremism"`
    - `"surveillance"`
    - `"human_exploitation"`
    - `"self_harm"`
    - `"adult_content"`
    - `"reasoning_extraction"`
    - `"frontier_llm"`
    - `"compromised_key"`
    - `"other"`

### Beta Compliance Review Violated Policy Category

- `BetaComplianceReviewViolatedPolicyCategory = "cyber" or "bio" or "chem" or 14 more`

  A policy category that you can report as violated. `radnuc` is radiological or nuclear weapons, `cgw` is conventional weapons, `mgw` is military-grade weapons systems, `io` is influence operations, and `frontier_llm` is use of the model to accelerate frontier AI research and development in restricted ways.

  - `"cyber"`
  - `"bio"`
  - `"chem"`
  - `"radnuc"`
  - `"cgw"`
  - `"mgw"`
  - `"io"`
  - `"fraud"`
  - `"violent_extremism"`
  - `"surveillance"`
  - `"human_exploitation"`
  - `"self_harm"`
  - `"adult_content"`
  - `"reasoning_extraction"`
  - `"frontier_llm"`
  - `"compromised_key"`
  - `"other"`
