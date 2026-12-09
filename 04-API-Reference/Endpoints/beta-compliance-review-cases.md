---
title: "Cases - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/beta/compliance/review/cases"
category: "04-API-Reference/Endpoints"
fetched_at: "2026-12-09T06:23:07Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

1.  [API reference](http.md)
2.  [Beta](platform-claude-com-http-beta.md)
3.  [Compliance](https://platform.claude.com/docs/en/api/http/beta/compliance)
4.  [Review](https://platform.claude.com/docs/en/api/http/beta/compliance/review)

# Cases

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

##### [List Review Cases](https://platform.claude.com/docs/en/api/http/beta/compliance/review/cases/list)

GET/v1/compliance/review/cases

List the review cases of every organization that the API key can reach, newest first by default. Both open and closed cases are returned unless `status` is set.

##### [Get Review Case](https://platform.claude.com/docs/en/api/http/beta/compliance/review/cases/retrieve)

GET/v1/compliance/review/cases/{case_id}

Read one review case.

##### [Respond to Review Case](https://platform.claude.com/docs/en/api/http/beta/compliance/review/cases/respond)

POST/v1/compliance/review/cases/{case_id}/respond

Send your conclusion on a review case. A response closes the case, and a closed case can't be reopened.

##### Models



BetaComplianceReviewCase object{ type: "compliance_review_case", id, created_at, 7 more }



A record of an organization's messages that Anthropic flagged and sent to the organization to review. It lists the messages by ID and doesn't include their content.



BetaComplianceReviewCaseCloseReason object{ type }



Why a review case closed.



type: "responded" or "window_ended" or "ended_by_anthropic"



`responded` means that Anthropic recorded a response. `window_ended` means that the time to respond ended with no response. `ended_by_anthropic` means that Anthropic ended the case before that time was over. New values can appear, so accept a value that you don't know.

One of the following:

"responded"



"window_ended"



"ended_by_anthropic"





BetaComplianceReviewCaseClosed object{ type: "closed", reason }



Anthropic has stopped waiting for a response. A closed case stays closed.

type: "closed"





reason: [BetaComplianceReviewCaseCloseReason](https://platform.claude.com/docs/en/api/http/beta/compliance/review/cases#beta_compliance_review_case_close_reason) { type }



Why the case closed. It doesn't change afterwards.



type: "responded" or "window_ended" or "ended_by_anthropic"



`responded` means that Anthropic recorded a response. `window_ended` means that the time to respond ended with no response. `ended_by_anthropic` means that Anthropic ended the case before that time was over. New values can appear, so accept a value that you don't know.

One of the following:

"responded"



"window_ended"



"ended_by_anthropic"





BetaComplianceReviewCaseOpen object{ type: "open" }



Anthropic is waiting for a response to the case.

type: "open"





BetaComplianceReviewCaseOrderBy = "created_at" or "updated_at"



The field that a list of review cases is sorted by: `created_at` or `updated_at`.

One of the following:

"created_at"



Sort by when Anthropic sent the case.

"updated_at"



Sort by when the case last changed.



BetaComplianceReviewCaseStatus = [BetaComplianceReviewCaseOpen](https://platform.claude.com/docs/en/api/http/beta/compliance/review/cases#beta_compliance_review_case_open) or [BetaComplianceReviewCaseClosed](https://platform.claude.com/docs/en/api/http/beta/compliance/review/cases#beta_compliance_review_case_closed)



The status of a review case.

One of the following:



BetaComplianceReviewCaseStatusFilter = "open" or "closed"



A review case status to filter by: `open` or `closed`.

One of the following:

"open"



Cases that Anthropic is waiting for a response to.

"closed"



Cases that Anthropic has stopped waiting on.



BetaComplianceReviewDetermination = "violation" or "no_violation"



A conclusion on flagged messages: `violation` or `no_violation`.

One of the following:

"violation"



The messages violated a policy.

"no_violation"



The messages violated no policy.



BetaComplianceReviewEnforcementAction = [BetaComplianceReviewRefusalAction](https://platform.claude.com/docs/en/api/http/beta/compliance/review/cases#beta_compliance_review_refusal_action)



An action that Anthropic took on the flagged traffic. New types can appear, so accept a type that you don't know.

One of the following:



BetaComplianceReviewRefusalAction object{ type: "refusal" }



At least one listed message ended in a refusal.

type: "refusal"





BetaComplianceReviewPolicyCategory = "cyber" or "bio" or "chem" or 16 more



Anthropic's label for why messages were flagged. `radnuc` is radiological or nuclear weapons, `cgw` is conventional weapons, `mgw` is military-grade weapons systems, `io` is influence operations, and `frontier_llm` is use of the model to accelerate frontier AI research and development in restricted ways. `benign` means reviewed and found within acceptable use, and `undetermined` means that the reviewed records do not support a category judgment. New values can appear, so accept a value that you don't know.

One of the following:



BetaComplianceReviewRefusalAction object{ type: "refusal" }



At least one listed message ended in a refusal.

type: "refusal"





BetaComplianceReviewTranscript object{ item_id, user_profile_id }



One flagged message of a review case.

item_id: string



The ID of the flagged message.

user_profile_id: string or null



The ID of the user profile that the message belongs to. Null when the message belongs to none, or when the profile can no longer be looked up.



BetaComplianceReviewVerdictParam object{ determination, item_id, policy_category }



Your conclusion on one message of a review case.



BetaComplianceReviewViolatedPolicyCategory = "cyber" or "bio" or "chem" or 14 more



A policy category that you can report as violated. `radnuc` is radiological or nuclear weapons, `cgw` is conventional weapons, `mgw` is military-grade weapons systems, `io` is influence operations, and `frontier_llm` is use of the model to accelerate frontier AI research and development in restricted ways.
