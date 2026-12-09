---
title: "Items - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/beta/compliance/review/items"
category: "04-API-Reference/Endpoints"
fetched_at: "2026-12-09T06:23:08Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

1.  [API reference](http.md)
2.  [Beta](platform-claude-com-http-beta.md)
3.  [Compliance](https://platform.claude.com/docs/en/api/http/beta/compliance)
4.  [Review](https://platform.claude.com/docs/en/api/http/beta/compliance/review)

# Items

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

##### [Get Review Item](https://platform.claude.com/docs/en/api/http/beta/compliance/review/items/retrieve)

GET/v1/compliance/review/items/{item_id}

Read one message that Anthropic flagged for your organization to review, with its request and response.

##### Models



BetaComplianceReviewActor = [BetaComplianceReviewUserActor](https://platform.claude.com/docs/en/api/http/beta/compliance/review/items#beta_compliance_review_user_actor) or [BetaComplianceReviewAPIActor](https://platform.claude.com/docs/en/api/http/beta/compliance/review/items#beta_compliance_review_api_actor) or [BetaComplianceReviewServiceAccountActor](https://platform.claude.com/docs/en/api/http/beta/compliance/review/items#beta_compliance_review_service_account_actor)



Who a message is attributed to.

One of the following:



BetaComplianceReviewAPIActor object{ type: "api_actor", api_key_id }



An API key, when the message is attributed to no user or service account.

type: "api_actor"



api_key_id: string



The ID of the API key (`apikey_...`).



BetaComplianceReviewContentNotCaptured object{ type: "not_captured" }



No copy of the message was stored.

type: "not_captured"





BetaComplianceReviewContentUnavailableReason = [BetaComplianceReviewContentNotCaptured](https://platform.claude.com/docs/en/api/http/beta/compliance/review/items#beta_compliance_review_content_not_captured) or [BetaComplianceReviewStoredCopyUnavailable](https://platform.claude.com/docs/en/api/http/beta/compliance/review/items#beta_compliance_review_stored_copy_unavailable)



Why a message's content isn't returned.

One of the following:



BetaComplianceReviewContentNotCaptured object{ type: "not_captured" }



No copy of the message was stored.

type: "not_captured"





BetaComplianceReviewStoredCopyUnavailable object{ type: "stored_copy_unavailable" }



A copy of the message was stored and can't be returned.

type: "stored_copy_unavailable"





BetaComplianceReviewCreateMessageContent object{ type: "create_message", request, response }



A request to create a message, and its response.

type: "create_message"



request: map\[unknown\]



The `POST /v1/messages` request body, without thinking blocks or unpublished fields. For a user's message from an Anthropic app, such as Claude Code, `system` is a placeholder.



response: [BetaMessage](platform-claude-com-http-beta-messages.md#beta_message) { type: "message", id, container, 10 more } or null



The model's `Message`, without thinking blocks or unpublished fields. Null when no response was stored, for example because the client disconnected.



BetaComplianceReviewItem object{ type: "compliance_review_item", id, actor, 7 more }



One stored item that the organization it belongs to can read for review.



BetaComplianceReviewItemDetails = [BetaComplianceReviewMessageDetails](https://platform.claude.com/docs/en/api/http/beta/compliance/review/items#beta_compliance_review_message_details)



What is particular to one kind of review item.

One of the following:



BetaComplianceReviewMessageDetails object{ type: "message", content, content_unavailable_reason, model }



A message sent to Claude.



BetaComplianceReviewMessageContent = [BetaComplianceReviewCreateMessageContent](https://platform.claude.com/docs/en/api/http/beta/compliance/review/items#beta_compliance_review_create_message_content)



The stored copy of one call.

One of the following:



BetaComplianceReviewCreateMessageContent object{ type: "create_message", request, response }



A request to create a message, and its response.

type: "create_message"



request: map\[unknown\]



The `POST /v1/messages` request body, without thinking blocks or unpublished fields. For a user's message from an Anthropic app, such as Claude Code, `system` is a placeholder.



response: [BetaMessage](platform-claude-com-http-beta-messages.md#beta_message) { type: "message", id, container, 10 more } or null



The model's `Message`, without thinking blocks or unpublished fields. Null when no response was stored, for example because the client disconnected.



BetaComplianceReviewMessageDetails object{ type: "message", content, content_unavailable_reason, model }



A message sent to Claude.



BetaComplianceReviewReadReason = [BetaComplianceReviewSafeguardsReason](https://platform.claude.com/docs/en/api/http/beta/compliance/review/items#beta_compliance_review_safeguards_reason)



Why a review item is readable.

One of the following:



BetaComplianceReviewSafeguardsReason object{ type: "safeguards_review" }



Anthropic flagged the item for your organization to review.

type: "safeguards_review"





BetaComplianceReviewSafeguardsReason object{ type: "safeguards_review" }



Anthropic flagged the item for your organization to review.

type: "safeguards_review"





BetaComplianceReviewServiceAccountActor object{ type: "service_account_actor", service_account_id }



A service account.

type: "service_account_actor"



service_account_id: string



The ID of the service account (`svac_...`).



BetaComplianceReviewStoredCopyUnavailable object{ type: "stored_copy_unavailable" }



A copy of the message was stored and can't be returned.

type: "stored_copy_unavailable"





BetaComplianceReviewUserActor object{ type: "user_actor", email_address, user_id }



A user: the signed-in user who sent the message, the user that the sending API key is linked to, or the creator of a key in a Claude Code Workspace.

type: "user_actor"



email_address: string or null



The user's email address. Set only for a current member of an organization that the API key can read.

user_id: string



The ID of the user (`user_...`).
