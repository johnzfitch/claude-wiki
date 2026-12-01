---
title: "Review - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/beta/compliance/review"
category: "04-API-Reference/Endpoints"
fetched_at: "2026-12-01T06:25:39Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

1.  [API reference](http.md)
2.  [Beta](platform-claude-com-http-beta.md)
3.  [Compliance](https://platform.claude.com/docs/en/api/http/beta/compliance)

# Review

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

##### Models



BetaComplianceReviewOrder = "asc" or "desc"



A sort direction: `asc` or `desc`.

One of the following:

"asc"



Oldest first.

"desc"



Newest first.

#### Review[Cases](https://platform.claude.com/docs/en/api/http/beta/compliance/review/cases)

##### [List Review Cases](https://platform.claude.com/docs/en/api/http/beta/compliance/review/cases/list)

GET/v1/compliance/review/cases

List the review cases of every organization that the API key can reach, newest first by default. Both open and closed cases are returned unless `status` is set.

##### [Get Review Case](https://platform.claude.com/docs/en/api/http/beta/compliance/review/cases/retrieve)

GET/v1/compliance/review/cases/{case_id}

Read one review case.

##### [Respond to Review Case](https://platform.claude.com/docs/en/api/http/beta/compliance/review/cases/respond)

POST/v1/compliance/review/cases/{case_id}/respond

Send your conclusion on a review case. A response closes the case, and a closed case can't be reopened.

#### Review[Notices](https://platform.claude.com/docs/en/api/http/beta/compliance/review/notices)

##### [List Review Notices](https://platform.claude.com/docs/en/api/http/beta/compliance/review/notices/list)

GET/v1/compliance/review/notices

List Anthropic's notices to the organizations that the API key can reach, newest first by default. A notice is returned only if the API key can read every case in its `case_ids`.

#### Review[Items](https://platform.claude.com/docs/en/api/http/beta/compliance/review/items)

##### [Get Review Item](https://platform.claude.com/docs/en/api/http/beta/compliance/review/items/retrieve)

GET/v1/compliance/review/items/{item_id}

Read one message that Anthropic flagged for your organization to review, with its request and response.
