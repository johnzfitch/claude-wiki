---
title: "Deny Connector Request - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/beta/organization/connector_requests/deny"
category: "04-API-Reference/Admin"
fetched_at: "2026-12-09T06:23:09Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

1.  [API reference](../Endpoints/http.md)
2.  [Beta](../Endpoints/platform-claude-com-http-beta.md)
3.  [Organization](platform-claude-com-http-beta-organization.md)
4.  [Connector Requests](https://platform.claude.com/docs/en/api/http/beta/organization/connector_requests)

# Deny Connector Request

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

POST/v1/organizations/connector_requests/{directory_connector_id}/deny

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Deny the organization's Connector Request for one directory connector: every member waiting on it is denied, and with `block` the connector is also blocked, so that members can no longer ask for it.

The denial uses this key as `resolved_by` and one new `resolution_id`. Members are not emailed, and claude.ai shows them the outcome. The call is also accepted as a retry while the Connector Request is `denied`, and then sets the block if `block` is true and no block is set yet. While the Connector Request is `approved`, the call returns a `400` with error code `connector_request_approved`. Set a Connector Request Block instead if members should not be able to ask for the connector again.

Denying is done in steps that each take effect on their own. A `503` means the call may have stopped part of the way: members it denied stay denied, and repeating the call finishes it. A `503` with error code `block_not_recorded` means that the members were denied but the block was not recorded. Repeat the call to finish.

**Accepted credentials:** an Admin API key with the `write:connector_requests` scope.

Every request must include the beta header `anthropic-beta: ce-connectors-2026-09-16`. A request without it returns `404`, exactly as if the endpoint did not exist. The Connectors API is in beta and is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

##### Path parameters

directory_connector_id: string



ID of the connector's listing in the connector directory (prefixed `mcpd_`), the same ID as `directory_connector.id` on Connector Requests and Connector Request Blocks.

##### Headers



"anthropic-beta": array of [AnthropicBeta](../Endpoints/platform-claude-com-http-beta.md#anthropic_beta)



This endpoint is in beta: requests must send `ce-connectors-2026-09-16` in this header.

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

##### Body

block: optional boolean



Also set a Connector Request Block on the connector, so that members can no longer ask for it. Defaults to `false`.

##### Returns



BetaConnectorRequest object{ type: "connector_request", blocked, connector_id, 7 more }



The requests the organization's current members made for one directory connector, gathered into one object. It has no ID of its own and is addressed by `directory_connector.id`.

##### Errors

Any method can also return the general [HTTP errors](../Endpoints/errors.md).

Each code below is the value of `error.details.error_code` in the response body.



HTTP status 400error_code: "connector_request_approved"



The Connector Request is already approved and no member is waiting on it, so it cannot be denied. Set a Connector Request Block if members should not be able to ask for the connector again.



HTTP status 400error_code: "too_many_connector_requests"



There are more connector requests than this endpoint can read in one call, and retrying will not help. The message says which filter, if any, narrows the call.



HTTP status 403error_code: "sandbox_egress_restricted"



The request came from a Claude sandbox with restricted network access, which is not allowed to make this request. Send it from outside the sandbox, or from a sandbox with unrestricted network access.



HTTP status 503error_code: "block_not_recorded"



The members waiting on the connector were denied, but the Connector Request Block could not be recorded. Repeat the request to finish.

Deny Connector Request

cURL



```python
curl https://api.anthropic.com/v1/organizations/connector_requests/$DIRECTORY_CONNECTOR_ID/deny \
    -X POST \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: ce-connectors-2026-09-16' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

Response 200







```python
{
  "blocked": true,
  "connector_id": "connector_id",
  "created_at": "2019-12-27T18:11:19.117Z",
  "directory_connector": {
    "id": "id",
    "description": "description",
    "directory_url": "directory_url",
    "name": "name",
    "type": "directory_connector",
    "url": "url"
  },
  "latest_requested_at": "2019-12-27T18:11:19.117Z",
  "resolution_id": "resolution_id",
  "resolved_at": "2019-12-27T18:11:19.117Z",
  "resolved_by": {
    "email_address": "email_address",
    "name": "name",
    "type": "user_actor",
    "user_id": "user_id"
  },
  "status": "approved",
  "type": "connector_request"
}
```

##### Response examples

Response 200







```python
{
  "blocked": true,
  "connector_id": "connector_id",
  "created_at": "2019-12-27T18:11:19.117Z",
  "directory_connector": {
    "id": "id",
    "description": "description",
    "directory_url": "directory_url",
    "name": "name",
    "type": "directory_connector",
    "url": "url"
  },
  "latest_requested_at": "2019-12-27T18:11:19.117Z",
  "resolution_id": "resolution_id",
  "resolved_at": "2019-12-27T18:11:19.117Z",
  "resolved_by": {
    "email_address": "email_address",
