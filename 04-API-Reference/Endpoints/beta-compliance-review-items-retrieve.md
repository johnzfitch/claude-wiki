---
title: "Get Review Item - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/beta/compliance/review/items/retrieve"
category: "04-API-Reference/Endpoints"
fetched_at: "2026-12-09T06:23:15Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

1.  [API reference](http.md)
2.  [Beta](platform-claude-com-http-beta.md)
3.  [Compliance](https://platform.claude.com/docs/en/api/http/beta/compliance)
4.  [Review](https://platform.claude.com/docs/en/api/http/beta/compliance/review)
5.  [Items](https://platform.claude.com/docs/en/api/http/beta/compliance/review/items)

# Get Review Item

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

GET/v1/compliance/review/items/{item_id}

Read one message that Anthropic flagged for your organization to review, with its request and response.

A message that the API key can't read, or that isn't flagged, returns the same 404 as one that doesn't exist. For a message recorded with a user profile, send that profile's ID in the `anthropic-user-profile-id` header. A flagged message can also return 404 if it belongs to another organization than the key's own, or to your end customer's user profile or Workspace.

If your encryption key or storage bucket refuses the read, the API returns a 400 with `cmek_key_disabled`, `storage_bucket_unreadable` or `customer_storage_refusal_unattributed` in `error.details.error_code`.

The API key must have the `read:compliance_review_items`, `read:compliance_user_data` or `read:org_audit` scope. A key of an organization with no parent organization must have `read:compliance_review_items`.

##### Path parameters

item_id: string



The ID of the item. For a message, its ID as the client received it or as a review case lists it, such as `msg_...`.

##### Headers



"anthropic-version": optional string



The version of the Claude API you want to use.

Read more about versioning and our version history [here](versioning.md).



"anthropic-beta": optional array of [AnthropicBeta](platform-claude-com-http-beta.md#anthropic_beta)



Optional header to specify the beta version(s) you want to use.

One of the following:

string



"computer-use-2024-10-22"



"computer-use-2025-01-24"



"output-128k-2025-02-19"



"mcp-client-2025-04-04"



"mcp-client-2025-11-20"



"dev-full-thinking-2025-05-14"



"interleaved-thinking-2025-05-14"



"code-execution-2025-05-22"



"context-1m-2025-08-07"



"context-management-2025-06-27"



"model-context-window-exceeded-2025-08-26"



"fast-mode-2026-02-01"



"output-300k-2026-03-24"



"user-profiles-2026-03-24"



"user-profiles-2026-08-18"



"user-profiles-2026-09-04"



"advisor-tool-2026-03-01"



"managed-agents-2026-04-01"



"dreaming-2026-04-21"



"thinking-token-count-2026-05-13"



"server-side-fallback-2026-06-01"



"server-side-fallback-2026-07-01"



"fallback-credit-2026-06-01"



"fallback-credit-2026-07-01"



"agent-memory-2026-07-22"



"mid-conversation-tool-changes-2026-07-01"



"compact-2026-01-12"



"computer-use-2025-11-24"



"mcp-tunnels-2026-06-22"



"structured-outputs-2025-11-13"



"task-budgets-2026-03-13"



"thinking-display-updates-2026-08-18"



"mid-conversation-output-config-2026-07-01"



"thinking-binding-controls-2026-08-01"



"mid-conversation-system-clear-at-2026-08-21"



"compact-2026-09-04"



"inline-tools-2026-09-15"



"mcp-client-2026-09-15"



"ce-plugins-2026-09-01"



"spend-limit-reads-2026-09-26"



"telemetry-destinations-2026-08-11"



"webhooks-2026-10-07"



"admin-user-sign-out-2026-10-08"



"message-threads-2026-08-12"



"analytics-usage-cost-2026-08-24"



"experimental-claude-tag-2026-10-21"



"ce-claude-code-managed-settings-2026-10-06"



"ce-connectors-2026-09-16"



"efs-2026-10-01"



"google-managed-data-controls-2026-09-01"



"platform-efs-attestation-2026-11-05"



"user-profiles-billing-2026-10-01"





"message-batches-2024-09-24"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"prompt-caching-2024-07-31"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"pdfs-2024-09-25"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"token-counting-2024-11-01"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"token-efficient-tools-2025-02-19"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"files-api-2025-04-14"⁠Deprecated



Sending this value selects the beta response shapes. Removing it moves you to the current shapes, so follow the migration steps: <https://platform.claude.com/docs/en/build-with-claude/files#migrate-from-files-api-2025-04-14>



"extended-cache-ttl-2025-04-11"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"skills-2025-10-02"⁠Deprecated



Sending this value selects the beta response shapes. Removing it moves you to the current shapes, so follow the migration steps: <https://platform.claude.com/docs/en/build-with-claude/skills-guide#migrate-from-skills-2025-10-02>



"cache-diagnosis-2026-04-07"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"ce-user-management-2026-07-13"⁠Deprecated



This value is no longer needed. Remove it from your requests.

"anthropic-user-profile-id": optional string



The ID of the user profile that the message was recorded with (`uprof_...`). Send it for a message recorded with a user profile, and leave it out for a message recorded with none.

##### Returns



BetaComplianceReviewItem object{ type: "compliance_review_item", id, actor, 7 more }



One stored item that the organization it belongs to can read for review.

Get Review Item

cURL



```python
curl https://api.anthropic.com/v1/compliance/review/items/$ITEM_ID \
    -H 'anthropic-version: 2026-10-21' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

Response 200







```python
{
  "id": "id",
  "actor": {
    "email_address": "email_address",
    "type": "user_actor",
    "user_id": "user_id"
  },
  "content_expires_at": "2019-12-27T18:11:19.117Z",
  "created_at": "2019-12-27T18:11:19.117Z",
  "details": {
    "content": {
      "request": {
        "foo": "bar"
      },
      "response": {
        "id": "msg_013Zva2CMHLNnXjNJJKqJ2EF",
        "container": {
          "id": "container_011CpZohnwH4vuy7gazohgSP",
          "expires_at": "2019-12-27T18:11:19.117Z",
          "skills": [
            {
              "skill_id": "pdf",
              "type": "anthropic",
              "version": "latest"
            }
          ]
        },
        "content": [
          {
            "citations": null,
            "text": "Hi! My name is Claude.",
            "type": "text"
          }
        ],
        "context_management": {
          "applied_edits": [
            {
              "cleared_input_tokens": 0,
              "cleared_tool_uses": 0,
              "type": "clear_tool_uses_20250919"
            }
          ]
        },
        "diagnostics": null,
        "model": "claude-opus-5-5",
        "role": "assistant",
        "stop_details": null,
        "stop_reason": "end_turn",
        "stop_sequence": null,
        "type": "message",
        "usage": {
          "cache_creation": {
            "ephemeral_1h_input_tokens": 0,
            "ephemeral_5m_input_tokens": 0
          },
          "cache_creation_input_tokens": 2051,
          "cache_read_input_tokens": 2051,
          "fallback_credit": {
            "status": {
              "type": "redeemed"
            }
          },
          "inference_geo": "global",
          "input_tokens": 2095,
          "iterations": [
            {
              "cache_creation": {
                "ephemeral_1h_input_tokens": 0,
                "ephemeral_5m_input_tokens": 0
              },
              "cache_creation_input_tokens": 0,
              "cache_read_input_tokens": 0,
              "input_tokens": 0,
              "model": "claude-fable-5-2",
              "output_tokens": 0,
              "type": "message"
            }
          ],
          "output_tokens": 503,
          "output_tokens_details": {
            "thinking_tokens": 0
          },
          "server_tool_use": {
            "web_fetch_requests": 2,
            "web_search_requests": 0
          },
          "service_tier": "standard",
          "speed": "standard"
        },
        "input_transformations": [
          {
            "path": "path",
            "reason": "model_binding_mismatch",
            "type": "thinking_dropped"
          }
        ]
      },
      "type": "create_message"
    },
    "content_unavailable_reason": {
      "type": "not_captured"
    },
    "model": "model",
    "type": "message"
  },
  "organization_id": "organization_id",
  "read_reason": {
    "type": "safeguards_review"
  },
  "type": "compliance_review_item",
  "user_profile_id": "user_profile_id",
  "workspace_id": "workspace_id"
}
```

##### Response examples

Response 200







```python
{
  "id": "id",
  "actor": {
    "email_address": "email_address",
    "type": "user_actor",
    "user_id": "user_id"
  },
  "content_expires_at": "2019-12-27T18:11:19.117Z",
  "created_at": "2019-12-27T18:11:19.117Z",
  "details": {
    "content": {
      "request": {
        "foo": "bar"
      },
      "response": {
        "id": "msg_013Zva2CMHLNnXjNJJKqJ2EF",
        "container": {
          "id": "container_011CpZohnwH4vuy7gazohgSP",
          "expires_at": "2019-12-27T18:11:19.117Z",
          "skills": [
            {
              "skill_id": "pdf",
              "type": "anthropic",
              "version": "latest"
            }
          ]
        },
        "content": [
          {
            "citations": null,
            "text": "Hi! My name is Claude.",
            "type": "text"
          }
        ],
        "context_management": {
          "applied_edits": [
            {
              "cleared_input_tokens": 0,
              "cleared_tool_uses": 0,
              "type": "clear_tool_uses_20250919"
            }
          ]
        },
        "diagnostics": null,
        "model": "claude-opus-5-5",
        "role": "assistant",
        "stop_details": null,
        "stop_reason": "end_turn",
        "stop_sequence": null,
        "type": "message",
        "usage": {
          "cache_creation": {
            "ephemeral_1h_input_tokens": 0,
            "ephemeral_5m_input_tokens": 0
          },
          "cache_creation_input_tokens": 2051,
          "cache_read_input_tokens": 2051,
          "fallback_credit": {
            "status": {
              "type": "redeemed"
            }
          },
          "inference_geo": "global",
          "input_tokens": 2095,
          "iterations": [
            {
              "cache_creation": {
                "ephemeral_1h_input_tokens": 0,
                "ephemeral_5m_input_tokens": 0
              },
              "cache_creation_input_tokens": 0,
              "cache_read_input_tokens": 0,
              "input_tokens": 0,
              "model": "claude-fable-5-2",
              "output_tokens": 0,
              "type": "message"
            }
          ],
          "output_tokens": 503,
          "output_tokens_details": {
            "thinking_tokens": 0
          },
          "server_tool_use": {
            "web_fetch_requests": 2,
            "web_search_requests": 0
          },
          "service_tier": "standard",
          "speed": "standard"
        },
        "input_transformations": [
          {
            "path": "path",
            "reason": "model_binding_mismatch",
            "type": "thinking_dropped"
          }
        ]
      },
      "type": "create_message"
    },
    "content_unavailable_reason": {
      "type": "not_captured"
    },
    "model": "model",
    "type": "message"
  },
  "organization_id": "organization_id",
  "read_reason": {
    "type": "safeguards_review"
  },
  "type": "compliance_review_item",
  "user_profile_id": "user_profile_id",
  "workspace_id": "workspace_id"
