---
title: "Notices - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/beta/compliance/review/notices"
category: "04-API-Reference/Endpoints"
fetched_at: "2026-12-01T06:26:05Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

1.  [API reference](http.md)
2.  [Beta](platform-claude-com-http-beta.md)
3.  [Compliance](https://platform.claude.com/docs/en/api/http/beta/compliance)
4.  [Review](https://platform.claude.com/docs/en/api/http/beta/compliance/review)

# Notices

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

##### [List Review Notices](https://platform.claude.com/docs/en/api/http/beta/compliance/review/notices/list)

GET/v1/compliance/review/notices

List Anthropic's notices to the organizations that the API key can reach, newest first by default. A notice is returned only if the API key can read every case in its `case_ids`.

##### Models



BetaComplianceReviewNotice object{ type: "compliance_review_notice", id, case_ids, 5 more }



A message from Anthropic to an organization about its review cases or about the organization as a whole, such as a request to respond by a date, a warning, or a question. A notice doesn't change after Anthropic sends it.



BetaComplianceReviewNoticeKind object{ type }



The kind of a review notice.



type: "response_requested" or "warning" or "question"



`response_requested` asks you to respond to the cases in `case_ids`. For `warning` and `question`, `message` explains how to answer if an answer is needed. New values can appear, so accept a value that you don't know.
