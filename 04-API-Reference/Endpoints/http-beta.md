---
title: "Beta - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/beta"
category: "04-API-Reference/Endpoints"
fetched_at: "2026-12-14T06:30:36Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

1.  [API reference](http.md)

# Beta

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

##### Models



AnthropicBeta = string or "computer-use-2024-10-22" or "computer-use-2025-01-24" or "output-128k-2025-02-19" or 61 more



Beta names you can send in the `anthropic-beta` header.

See [Beta headers](beta-headers.md) for how to send them and where to find the name a feature needs.

One of the following:



BetaAPIErrorObject object{ type: "api_error", message }





type: "api_error"



The broad category of the error.

defaultapi_error



message: string



A human-readable explanation of the error. Its wording can change, so don't match on it.

defaultInternal server error



BetaAuthenticationErrorObject object{ type: "authentication_error", message }





type: "authentication_error"



The broad category of the error.

defaultauthentication_error



message: string



A human-readable explanation of the error. Its wording can change, so don't match on it.

defaultAuthentication error



BetaBillingErrorObject object{ type: "billing_error", message }





type: "billing_error"



The broad category of the error.

defaultbilling_error



message: string



A human-readable explanation of the error. Its wording can change, so don't match on it.

defaultBilling error



BetaCMEKNotApprovedErrorDetails object{ error_code }



error_code: "cmek_not_approved"





BetaCMEKNotRuledOutErrorDetails object{ error_code }



error_code: "cmek_not_ruled_out"





BetaCMEKOperationUnsupportedErrorDetails object{ error_code }



error_code: "cmek_operation_unsupported"



BetaCurrency = "USD"





BetaErrorObject = [BetaInvalidRequestErrorObject](platform-claude-com-http-beta.md#beta_invalid_request_error_object) or [BetaAuthenticationErrorObject](platform-claude-com-http-beta.md#beta_authentication_error_object) or [BetaBillingErrorObject](platform-claude-com-http-beta.md#beta_billing_error_object) or 6 more



One of the following:



BetaErrorResponse object{ type: "error", error, request_id }





type: "error"



defaulterror



error: [BetaErrorObject](platform-claude-com-http-beta.md#beta_error_object)



One of the following:

request_id: string or null





BetaExternalKeyNotFoundErrorDetails object{ error_code }



error_code: "external_key_not_found"





BetaExternalKeyProviderMismatchErrorDetails object{ error_code }



error_code: "external_key_provider_mismatch"





BetaGatewayTimeoutErrorObject object{ type: "timeout_error", message }





type: "timeout_error"



The broad category of the error.

defaulttimeout_error



message: string



A human-readable explanation of the error. Its wording can change, so don't match on it.

defaultRequest timeout



BetaGCPProjectControlledByAnotherOrganizationErrorDetails object{ error_code }



error_code: "gcp_project_controlled_by_another_organization"





BetaGCPProjectNotVerifiedErrorDetails object{ error_code }



error_code: "gcp_project_not_verified"





BetaInvalidRequestErrorObject object{ type: "invalid_request_error", message }





type: "invalid_request_error"



The broad category of the error.

defaultinvalid_request_error



message: string



A human-readable explanation of the error. Its wording can change, so don't match on it.

defaultInvalid request



BetaIPNotInAllowedRangeErrorDetails object{ error_code }



error_code: "ip_not_in_allowed_range"





BetaMCPServerNameInvalidErrorDetails object{ error_code }



error_code: "mcp_server_name_invalid"





BetaMonetaryAmount object{ amount, currency }



A monetary amount in a specific currency.



amount: string



Amount in minor units of the currency, as an integer decimal string with no leading zeros: "2500" is \$25.00 and "50" is fifty cents. A string rather than a number so no float rounding is ever applied.

maxLength19

pattern^(0\|\[1-9\]\d\*)\$

currency: [BetaCurrency](platform-claude-com-http-beta.md#beta_currency)



Uppercase ISO-4217 currency code. `USD` is the only currency currently supported; the accepted set is closed and grows only when a new currency is priced.



BetaNotFoundErrorObject object{ type: "not_found_error", message }





type: "not_found_error"



The broad category of the error.

defaultnot_found_error



message: string



A human-readable explanation of the error. Its wording can change, so don't match on it.

defaultNot found



BetaOrganizationNotEnrolledInBetaErrorDetails object{ error_code }



error_code: "organization_not_enrolled_in_beta"





BetaOverloadedErrorObject object{ type: "overloaded_error", message }





type: "overloaded_error"



The broad category of the error.

defaultoverloaded_error



message: string



A human-readable explanation of the error. Its wording can change, so don't match on it.

defaultOverloaded



BetaPermissionErrorObject object{ type: "permission_error", message }





type: "permission_error"



The broad category of the error.

defaultpermission_error



message: string



A human-readable explanation of the error. Its wording can change, so don't match on it.

defaultPermission denied



BetaRateLimitErrorObject object{ type: "rate_limit_error", message }





type: "rate_limit_error"



The broad category of the error.

defaultrate_limit_error



message: string



A human-readable explanation of the error. Its wording can change, so don't match on it.

defaultRate limited



BetaRegionNotSupportedErrorDetails object{ error_code }



error_code: "region_not_supported"





BetaRemoteSessionsNotEnabledErrorDetails object{ error_code }



error_code: "remote_sessions_not_enabled"





BetaRequestBodyTimeoutErrorDetails object{ error_code }



error_code: "request_body_timeout"





BetaStorageInUseErrorDetails object{ error_code }



error_code: "storage_in_use"





BetaStorageNotApprovedErrorDetails object{ error_code }



error_code: "storage_not_approved"





BetaUnsupportedCharsetErrorDetails object{ error_code }



error_code: "unsupported_charset"



##### Errors



HTTP status 400error_code: "cmek_not_approved"



Anthropic has not approved customer-managed encryption keys for the organization, project or user profile this request applies to, or has paused or withdrawn its approval. If you did not expect this, contact Anthropic.



details: [BetaCMEKNotApprovedErrorDetails](platform-claude-com-http-beta.md#beta_cmek_not_approved_error_details) { error_code }



error_code: "cmek_not_approved"





HTTP status 400error_code: "cmek_not_ruled_out"



The request is not supported for an organization that may use customer-managed encryption keys.



details: [BetaCMEKNotRuledOutErrorDetails](platform-claude-com-http-beta.md#beta_cmek_not_ruled_out_error_details) { error_code }



error_code: "cmek_not_ruled_out"





HTTP status 400error_code: "cmek_operation_unsupported"



The request is not supported for an organization that uses customer-managed encryption keys.



details: [BetaCMEKOperationUnsupportedErrorDetails](platform-claude-com-http-beta.md#beta_cmek_operation_unsupported_error_details) { error_code }



error_code: "cmek_operation_unsupported"





HTTP status 400error_code: "external_key_not_found"



The organization has no active External Key with this ID. The message names the field.



details: [BetaExternalKeyNotFoundErrorDetails](platform-claude-com-http-beta.md#beta_external_key_not_found_error_details) { error_code }



error_code: "external_key_not_found"





HTTP status 400error_code: "external_key_provider_mismatch"



The External Key is held by a key management service that this endpoint does not take. The message names the field and the service it takes.



details: [BetaExternalKeyProviderMismatchErrorDetails](platform-claude-com-http-beta.md#beta_external_key_provider_mismatch_error_details) { error_code }



error_code: "external_key_provider_mismatch"





HTTP status 400error_code: "gcp_project_not_verified"



The organization has not proved that it owns the Google Cloud project that holds the key or bucket. The message names the field.



details: [BetaGCPProjectNotVerifiedErrorDetails](platform-claude-com-http-beta.md#beta_gcp_project_not_verified_error_details) { error_code }



error_code: "gcp_project_not_verified"





HTTP status 400error_code: "mcp_server_name_invalid"



The model does not accept the name of an MCP server that the request names, in `mcp_servers` or in an `mcp_tool_use` block. Rename the server everywhere the request names it, then retry.



details: [BetaMCPServerNameInvalidErrorDetails](platform-claude-com-http-beta.md#beta_mcp_server_name_invalid_error_details) { error_code }



error_code: "mcp_server_name_invalid"





HTTP status 400error_code: "organization_not_enrolled_in_beta"



The beta that the endpoint requires is not enabled for the organization. The message names the beta value.



details: [BetaOrganizationNotEnrolledInBetaErrorDetails](platform-claude-com-http-beta.md#beta_organization_not_enrolled_in_beta_error_details) { error_code }



error_code: "organization_not_enrolled_in_beta"





HTTP status 400error_code: "region_not_supported"



The request names a region code that the control does not take from this organization. The message names the field.



details: [BetaRegionNotSupportedErrorDetails](platform-claude-com-http-beta.md#beta_region_not_supported_error_details) { error_code }



error_code: "region_not_supported"





HTTP status 400error_code: "request_body_timeout"



The request body did not finish arriving in time, so nothing was done. Send a smaller body, or send it over a faster connection.



details: [BetaRequestBodyTimeoutErrorDetails](platform-claude-com-http-beta.md#beta_request_body_timeout_error_details) { error_code }



error_code: "request_body_timeout"





HTTP status 400error_code: "storage_not_approved"



Anthropic has not approved keeping data in a customer-owned storage bucket for the organization, project or user profile this request applies to, or has paused or withdrawn its approval. If you did not expect this, contact Anthropic.



details: [BetaStorageNotApprovedErrorDetails](platform-claude-com-http-beta.md#beta_storage_not_approved_error_details) { error_code }



error_code: "storage_not_approved"





HTTP status 400error_code: "unsupported_charset"



The request's `Content-Type` header names a charset other than UTF-8, ISO-8859-1 or US-ASCII. Send the request with no charset, or with one of these.



details: [BetaUnsupportedCharsetErrorDetails](platform-claude-com-http-beta.md#beta_unsupported_charset_error_details) { error_code }



error_code: "unsupported_charset"





HTTP status 403error_code: "ip_not_in_allowed_range"



The organization's IP allowlist is enforced, and the request came from an address outside it or from an unknown address.



details: [BetaIPNotInAllowedRangeErrorDetails](platform-claude-com-http-beta.md#beta_ip_not_in_allowed_range_error_details) { error_code }



error_code: "ip_not_in_allowed_range"





HTTP status 403error_code: "remote_sessions_not_enabled"



Remote sessions are not enabled for the organization.



details: [BetaRemoteSessionsNotEnabledErrorDetails](platform-claude-com-http-beta.md#beta_remote_sessions_not_enabled_error_details) { error_code }



error_code: "remote_sessions_not_enabled"





HTTP status 409error_code: "gcp_project_controlled_by_another_organization"



Another organization has data controls turned on for this Google Cloud project, or turned them off recently. The message says how long to wait.



details: [BetaGCPProjectControlledByAnotherOrganizationErrorDetails](platform-claude-com-http-beta.md#beta_gcp_project_controlled_by_another_organization_error_details) { error_code }



error_code: "gcp_project_controlled_by_another_organization"





HTTP status 409error_code: "storage_in_use"



The bucket is already in use, or was in use recently. Name a different bucket.



details: [BetaStorageInUseErrorDetails](platform-claude-com-http-beta.md#beta_storage_in_use_error_details) { error_code }



error_code: "storage_in_use"



#### Beta[Models](platform-claude-com-http-beta-models.md)

##### [List Models](platform-claude-com-http-beta-models-list.md)

GET/v1/models

List available models.

##### [Get a Model](platform-claude-com-http-beta-models-retrieve.md)

GET/v1/models/{model_id}

Get a specific model.

#### Beta[Messages](platform-claude-com-http-beta-messages.md)

##### [Create a Message](http-beta-messages-create.md)

POST/v1/messages

Send a structured list of input messages with text and/or image content, and the model will generate the next message in the conversation.

##### [Count tokens in a Message](platform-claude-com-http-beta-messages-count-tokens.md)

POST/v1/messages/count_tokens

Count the number of tokens in a Message.

#### BetaMessages[Batches](https://platform.claude.com/docs/en/api/http/beta/messages/batches)

##### [Create a Message Batch](https://platform.claude.com/docs/en/api/http/beta/messages/batches/create)

POST/v1/messages/batches

Send a batch of Message creation requests.

##### [Retrieve a Message Batch](https://platform.claude.com/docs/en/api/http/beta/messages/batches/retrieve)

GET/v1/messages/batches/{message_batch_id}

This endpoint is idempotent and can be used to poll for Message Batch completion. To access the results of a Message Batch, make a request to the `results_url` field in the response.

##### [List Message Batches](https://platform.claude.com/docs/en/api/http/beta/messages/batches/list)

GET/v1/messages/batches

List all Message Batches within a Workspace. Most recently created batches are returned first.

##### [Cancel a Message Batch](https://platform.claude.com/docs/en/api/http/beta/messages/batches/cancel)

POST/v1/messages/batches/{message_batch_id}/cancel

Batches may be canceled any time before processing ends. Once cancellation is initiated, the batch enters a `canceling` state, at which time the system may complete any in-progress, non-interruptible requests before finalizing cancellation.

##### [Delete a Message Batch](https://platform.claude.com/docs/en/api/http/beta/messages/batches/delete)

DELETE/v1/messages/batches/{message_batch_id}

##### [Retrieve Message Batch results](https://platform.claude.com/docs/en/api/http/beta/messages/batches/results)

GET/v1/messages/batches/{message_batch_id}/results

Streams the results of a Message Batch as a `.jsonl` file.

#### Beta[Agents](https://platform.claude.com/docs/en/api/http/beta/agents)

##### [Create Agent](https://platform.claude.com/docs/en/api/http/beta/agents/create)

POST/v1/agents

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [List Agents](https://platform.claude.com/docs/en/api/http/beta/agents/list)

GET/v1/agents

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Get Agent](https://platform.claude.com/docs/en/api/http/beta/agents/retrieve)

GET/v1/agents/{agent_id}

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Update Agent](https://platform.claude.com/docs/en/api/http/beta/agents/update)

POST/v1/agents/{agent_id}

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Archive Agent](https://platform.claude.com/docs/en/api/http/beta/agents/archive)

POST/v1/agents/{agent_id}/archive

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

#### BetaAgents[Versions](https://platform.claude.com/docs/en/api/http/beta/agents/versions)

##### [List Agent Versions](https://platform.claude.com/docs/en/api/http/beta/agents/versions/list)

GET/v1/agents/{agent_id}/versions

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

#### Beta[Environments](https://platform.claude.com/docs/en/api/http/beta/environments)

##### [Create Environment](https://platform.claude.com/docs/en/api/http/beta/environments/create)

POST/v1/environments

Create a new environment with the specified configuration.

##### [List Environments](https://platform.claude.com/docs/en/api/http/beta/environments/list)

GET/v1/environments

List environments with pagination support.

##### [Get Environment](https://platform.claude.com/docs/en/api/http/beta/environments/retrieve)

GET/v1/environments/{environment_id}

Retrieve a specific environment by ID.

##### [Update Environment](https://platform.claude.com/docs/en/api/http/beta/environments/update)

POST/v1/environments/{environment_id}

Update an existing environment's configuration.

##### [Delete Environment](https://platform.claude.com/docs/en/api/http/beta/environments/delete)

DELETE/v1/environments/{environment_id}

Delete an environment by ID. Returns a confirmation of the deletion.

##### [Archive Environment](https://platform.claude.com/docs/en/api/http/beta/environments/archive)

POST/v1/environments/{environment_id}/archive

Archive an environment by ID. Archived environments cannot be used to create new sessions.

#### BetaEnvironments[Work](https://platform.claude.com/docs/en/api/http/beta/environments/work)

##### [Get Work Item](https://platform.claude.com/docs/en/api/http/beta/environments/work/retrieve)

GET/v1/environments/{environment_id}/work/{work_id}

Retrieve detailed information about a specific work item.

##### [Poll for Work](https://platform.claude.com/docs/en/api/http/beta/environments/work/poll)

GET/v1/environments/{environment_id}/work/poll

Note: these endpoints are called automatically by the pre-built environment worker provided in the SDKs and CLI, for orchestrating sessions with self-hosted sandbox environments. They are included here as a reference; you do not need to invoke them directly.

##### [Acknowledge Work](https://platform.claude.com/docs/en/api/http/beta/environments/work/ack)

POST/v1/environments/{environment_id}/work/{work_id}/ack

Note: these endpoints are called automatically by the pre-built environment worker provided in the SDKs and CLI, for orchestrating sessions with self-hosted sandbox environments. They are included here as a reference; you do not need to invoke them directly.

##### [Record Heartbeat](https://platform.claude.com/docs/en/api/http/beta/environments/work/heartbeat)

POST/v1/environments/{environment_id}/work/{work_id}/heartbeat

Note: these endpoints are called automatically by the pre-built environment worker provided in the SDKs and CLI, for orchestrating sessions with self-hosted sandbox environments. They are included here as a reference; you do not need to invoke them directly.

##### [Stop Work](https://platform.claude.com/docs/en/api/http/beta/environments/work/stop)

POST/v1/environments/{environment_id}/work/{work_id}/stop

Stop a work item, initiating graceful or forced shutdown.

##### [List Work Items](https://platform.claude.com/docs/en/api/http/beta/environments/work/list)

GET/v1/environments/{environment_id}/work

List work items in an environment.

##### [Update Work Item](https://platform.claude.com/docs/en/api/http/beta/environments/work/update)

POST/v1/environments/{environment_id}/work/{work_id}

Update work item metadata with merge semantics.

##### [Get Queue Statistics](https://platform.claude.com/docs/en/api/http/beta/environments/work/stats)

GET/v1/environments/{environment_id}/work/stats

Get statistics about the work queue for an environment.

#### Beta[Sessions](https://platform.claude.com/docs/en/api/http/beta/sessions)

##### [Create Session](https://platform.claude.com/docs/en/api/http/beta/sessions/create)

POST/v1/sessions

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [List Sessions](https://platform.claude.com/docs/en/api/http/beta/sessions/list)

GET/v1/sessions

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Get Session](https://platform.claude.com/docs/en/api/http/beta/sessions/retrieve)

GET/v1/sessions/{session_id}

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Update Session](https://platform.claude.com/docs/en/api/http/beta/sessions/update)

POST/v1/sessions/{session_id}

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Delete Session](https://platform.claude.com/docs/en/api/http/beta/sessions/delete)

DELETE/v1/sessions/{session_id}

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Archive Session](https://platform.claude.com/docs/en/api/http/beta/sessions/archive)

POST/v1/sessions/{session_id}/archive

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

#### BetaSessions[Events](https://platform.claude.com/docs/en/api/http/beta/sessions/events)

##### [List Events](https://platform.claude.com/docs/en/api/http/beta/sessions/events/list)

GET/v1/sessions/{session_id}/events

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Send Events](https://platform.claude.com/docs/en/api/http/beta/sessions/events/send)

POST/v1/sessions/{session_id}/events

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Stream Events](https://platform.claude.com/docs/en/api/http/beta/sessions/events/stream)

GET/v1/sessions/{session_id}/events/stream

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

#### BetaSessions[Resources](https://platform.claude.com/docs/en/api/http/beta/sessions/resources)

##### [Add Session Resource](https://platform.claude.com/docs/en/api/http/beta/sessions/resources/add)

POST/v1/sessions/{session_id}/resources

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [List Session Resources](https://platform.claude.com/docs/en/api/http/beta/sessions/resources/list)

GET/v1/sessions/{session_id}/resources

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Get Session Resource](https://platform.claude.com/docs/en/api/http/beta/sessions/resources/retrieve)

GET/v1/sessions/{session_id}/resources/{resource_id}

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Update Session Resource](https://platform.claude.com/docs/en/api/http/beta/sessions/resources/update)

POST/v1/sessions/{session_id}/resources/{resource_id}

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Delete Session Resource](https://platform.claude.com/docs/en/api/http/beta/sessions/resources/delete)

DELETE/v1/sessions/{session_id}/resources/{resource_id}

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

#### BetaSessions[Threads](https://platform.claude.com/docs/en/api/http/beta/sessions/threads)

##### [List Session Threads](https://platform.claude.com/docs/en/api/http/beta/sessions/threads/list)

GET/v1/sessions/{session_id}/threads

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Get Session Thread](https://platform.claude.com/docs/en/api/http/beta/sessions/threads/retrieve)

GET/v1/sessions/{session_id}/threads/{thread_id}

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Archive Session Thread](https://platform.claude.com/docs/en/api/http/beta/sessions/threads/archive)

POST/v1/sessions/{session_id}/threads/{thread_id}/archive

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

#### BetaSessionsThreads[Events](https://platform.claude.com/docs/en/api/http/beta/sessions/threads/events)

##### [List Session Thread Events](https://platform.claude.com/docs/en/api/http/beta/sessions/threads/events/list)

GET/v1/sessions/{session_id}/threads/{thread_id}/events

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Stream Session Thread Events](https://platform.claude.com/docs/en/api/http/beta/sessions/threads/events/stream)

GET/v1/sessions/{session_id}/threads/{thread_id}/stream

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

#### Beta[Deployments](https://platform.claude.com/docs/en/api/http/beta/deployments)

##### [Create Deployment](https://platform.claude.com/docs/en/api/http/beta/deployments/create)

POST/v1/deployments

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [List Deployments](https://platform.claude.com/docs/en/api/http/beta/deployments/list)

GET/v1/deployments

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Get Deployment](https://platform.claude.com/docs/en/api/http/beta/deployments/retrieve)

GET/v1/deployments/{deployment_id}

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Update Deployment](https://platform.claude.com/docs/en/api/http/beta/deployments/update)

POST/v1/deployments/{deployment_id}

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Archive Deployment](https://platform.claude.com/docs/en/api/http/beta/deployments/archive)

POST/v1/deployments/{deployment_id}/archive

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Run Deployment Now](https://platform.claude.com/docs/en/api/http/beta/deployments/run)

POST/v1/deployments/{deployment_id}/run

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Pause Deployment](https://platform.claude.com/docs/en/api/http/beta/deployments/pause)

POST/v1/deployments/{deployment_id}/pause

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Unpause Deployment](https://platform.claude.com/docs/en/api/http/beta/deployments/unpause)

POST/v1/deployments/{deployment_id}/unpause

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

#### Beta[Deployment Runs](https://platform.claude.com/docs/en/api/http/beta/deployment_runs)

##### [List Deployment Runs](https://platform.claude.com/docs/en/api/http/beta/deployment_runs/list)

GET/v1/deployment_runs

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Get Deployment Run](https://platform.claude.com/docs/en/api/http/beta/deployment_runs/retrieve)

GET/v1/deployment_runs/{deployment_run_id}

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

#### Beta[Vaults](https://platform.claude.com/docs/en/api/http/beta/vaults)

##### [Create a Vault](https://platform.claude.com/docs/en/api/http/beta/vaults/create)

POST/v1/vaults

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [List Vaults](https://platform.claude.com/docs/en/api/http/beta/vaults/list)

GET/v1/vaults

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Retrieve a Vault](https://platform.claude.com/docs/en/api/http/beta/vaults/retrieve)

GET/v1/vaults/{vault_id}

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Update a Vault](https://platform.claude.com/docs/en/api/http/beta/vaults/update)

POST/v1/vaults/{vault_id}

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Delete a Vault](https://platform.claude.com/docs/en/api/http/beta/vaults/delete)

DELETE/v1/vaults/{vault_id}

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Archive a Vault](https://platform.claude.com/docs/en/api/http/beta/vaults/archive)

POST/v1/vaults/{vault_id}/archive

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

#### BetaVaults[Credentials](https://platform.claude.com/docs/en/api/http/beta/vaults/credentials)

##### [Create a Credential](https://platform.claude.com/docs/en/api/http/beta/vaults/credentials/create)

POST/v1/vaults/{vault_id}/credentials

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [List Credentials](https://platform.claude.com/docs/en/api/http/beta/vaults/credentials/list)

GET/v1/vaults/{vault_id}/credentials

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Retrieve a Credential](https://platform.claude.com/docs/en/api/http/beta/vaults/credentials/retrieve)

GET/v1/vaults/{vault_id}/credentials/{credential_id}

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Update a Credential](https://platform.claude.com/docs/en/api/http/beta/vaults/credentials/update)

POST/v1/vaults/{vault_id}/credentials/{credential_id}

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Delete a Credential](https://platform.claude.com/docs/en/api/http/beta/vaults/credentials/delete)

DELETE/v1/vaults/{vault_id}/credentials/{credential_id}

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Archive a Credential](https://platform.claude.com/docs/en/api/http/beta/vaults/credentials/archive)

POST/v1/vaults/{vault_id}/credentials/{credential_id}/archive

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Validate an MCP OAuth Credential](https://platform.claude.com/docs/en/api/http/beta/vaults/credentials/mcp_oauth_validate)

POST/v1/vaults/{vault_id}/credentials/{credential_id}/mcp_oauth_validate

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

#### Beta[Memory Stores](https://platform.claude.com/docs/en/api/http/beta/memory_stores)

##### [Create a Memory Store](https://platform.claude.com/docs/en/api/http/beta/memory_stores/create)

POST/v1/memory_stores

Requires `anthropic-beta: ``agent-memory-2026-07-22` or `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [List Memory Stores](https://platform.claude.com/docs/en/api/http/beta/memory_stores/list)

GET/v1/memory_stores

Requires `anthropic-beta: ``agent-memory-2026-07-22` or `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Retrieve a Memory Store](https://platform.claude.com/docs/en/api/http/beta/memory_stores/retrieve)

GET/v1/memory_stores/{memory_store_id}

Requires `anthropic-beta: ``agent-memory-2026-07-22` or `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Update a Memory Store](https://platform.claude.com/docs/en/api/http/beta/memory_stores/update)

POST/v1/memory_stores/{memory_store_id}

Requires `anthropic-beta: ``agent-memory-2026-07-22` or `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Delete a Memory Store](https://platform.claude.com/docs/en/api/http/beta/memory_stores/delete)

DELETE/v1/memory_stores/{memory_store_id}

Requires `anthropic-beta: ``agent-memory-2026-07-22` or `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Archive a Memory Store](https://platform.claude.com/docs/en/api/http/beta/memory_stores/archive)

POST/v1/memory_stores/{memory_store_id}/archive

Requires `anthropic-beta: ``agent-memory-2026-07-22` or `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

#### BetaMemory Stores[Memories](https://platform.claude.com/docs/en/api/http/beta/memory_stores/memories)

##### [Create a Memory](https://platform.claude.com/docs/en/api/http/beta/memory_stores/memories/create)

POST/v1/memory_stores/{memory_store_id}/memories

Requires `anthropic-beta: ``agent-memory-2026-07-22` or `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [List Memories](https://platform.claude.com/docs/en/api/http/beta/memory_stores/memories/list)

GET/v1/memory_stores/{memory_store_id}/memories

Requires `anthropic-beta: ``agent-memory-2026-07-22` or `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Retrieve a Memory](https://platform.claude.com/docs/en/api/http/beta/memory_stores/memories/retrieve)

GET/v1/memory_stores/{memory_store_id}/memories/{memory_id}

Requires `anthropic-beta: ``agent-memory-2026-07-22` or `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Update a Memory](https://platform.claude.com/docs/en/api/http/beta/memory_stores/memories/update)

POST/v1/memory_stores/{memory_store_id}/memories/{memory_id}

Requires `anthropic-beta: ``agent-memory-2026-07-22` or `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Delete a Memory](https://platform.claude.com/docs/en/api/http/beta/memory_stores/memories/delete)

DELETE/v1/memory_stores/{memory_store_id}/memories/{memory_id}

Requires `anthropic-beta: ``agent-memory-2026-07-22` or `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

#### BetaMemory Stores[Memory Versions](https://platform.claude.com/docs/en/api/http/beta/memory_stores/memory_versions)

##### [List Memory Versions](https://platform.claude.com/docs/en/api/http/beta/memory_stores/memory_versions/list)

GET/v1/memory_stores/{memory_store_id}/memory_versions

Requires `anthropic-beta: ``agent-memory-2026-07-22` or `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Retrieve a Memory Version](https://platform.claude.com/docs/en/api/http/beta/memory_stores/memory_versions/retrieve)

GET/v1/memory_stores/{memory_store_id}/memory_versions/{memory_version_id}

Requires `anthropic-beta: ``agent-memory-2026-07-22` or `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Redact a Memory Version](https://platform.claude.com/docs/en/api/http/beta/memory_stores/memory_versions/redact)

POST/v1/memory_stores/{memory_store_id}/memory_versions/{memory_version_id}/redact

Requires `anthropic-beta: ``agent-memory-2026-07-22` or `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

#### Beta[Files](platform-claude-com-http-beta-files.md)

##### [Upload File](platform-claude-com-http-beta-files-upload.md)

POST/v1/files

##### [List Files](platform-claude-com-http-beta-files-list.md)

GET/v1/files

##### [Download File](platform-claude-com-http-beta-files-download.md)

GET/v1/files/{file_id}/content

##### [Get File Metadata](platform-claude-com-http-beta-files-retrieve-metadata.md)

GET/v1/files/{file_id}

##### [Delete File](platform-claude-com-http-beta-files-delete.md)

DELETE/v1/files/{file_id}

#### Beta[Skills](platform-claude-com-http-beta-skills.md)

##### [Create Skill](platform-claude-com-http-beta-skills-create.md)

POST/v1/skills

##### [List Skills](platform-claude-com-http-beta-skills-list.md)

GET/v1/skills

##### [Get Skill](platform-claude-com-http-beta-skills-retrieve.md)

GET/v1/skills/{skill_id}

##### [Delete Skill](platform-claude-com-http-beta-skills-delete.md)

DELETE/v1/skills/{skill_id}

#### BetaSkills[Versions](https://platform.claude.com/docs/en/api/http/beta/skills/versions)

##### [Create Skill Version](https://platform.claude.com/docs/en/api/http/beta/skills/versions/create)

POST/v1/skills/{skill_id}/versions

##### [List Skill Versions](https://platform.claude.com/docs/en/api/http/beta/skills/versions/list)

GET/v1/skills/{skill_id}/versions

##### [Download Skill Version Content](https://platform.claude.com/docs/en/api/http/beta/skills/versions/download)

GET/v1/skills/{skill_id}/versions/{version}/content

Download a skill version's content as a zip archive.

##### [Get Skill Version](https://platform.claude.com/docs/en/api/http/beta/skills/versions/retrieve)

GET/v1/skills/{skill_id}/versions/{version}

##### [Delete Skill Version](https://platform.claude.com/docs/en/api/http/beta/skills/versions/delete)

DELETE/v1/skills/{skill_id}/versions/{version}

#### Beta[User Profiles](platform-claude-com-http-beta-user-profiles.md)

Register the end customers that your platform serves, so each request can name who it's for. To get started, see the [User profiles guide](../Other/manage-claude-user-profiles.md).

##### [Create User Profile](platform-claude-com-http-beta-user-profiles-create.md)

POST/v1/user_profiles

Register one of your end customers and get the ID to send on the requests you make for them.

##### [List User Profiles](platform-claude-com-http-beta-user-profiles-list.md)

GET/v1/user_profiles

List the user profiles in your organization, newest first by default.

##### [Get User Profile](platform-claude-com-http-beta-user-profiles-retrieve.md)

GET/v1/user_profiles/{user_profile_id}

Get a user profile by ID to check the details stored for it.

##### [Update User Profile](platform-claude-com-http-beta-user-profiles-update.md)

POST/v1/user_profiles/{user_profile_id}

Change the details of a user profile, leaving the fields that you don't send as they are.

##### [Delete User Profile](https://platform.claude.com/docs/en/api/http/beta/user_profiles/delete)

DELETE/v1/user_profiles/{user_profile_id}

Delete a user profile, for example when the end customer closes their account.

##### [Create Enrollment URL](platform-claude-com-http-beta-user-profiles-create-enrollment-url.md)

POST/v1/user_profiles/{user_profile_id}/enrollment_url

Create a link that sends the profile's end customer to the Verification Portal from Claude Platform on AWS.

#### BetaUser Profiles[Action URLs](https://platform.claude.com/docs/en/api/http/beta/user_profiles/action_urls)

##### [Create Action URL](https://platform.claude.com/docs/en/api/http/beta/user_profiles/action_urls/create)

POST/v1/user_profiles/{user_profile_id}/action_urls

Create a link that sends the profile's end customer to the Verification Portal.

#### BetaUser Profiles[Eligibility Lists](https://platform.claude.com/docs/en/api/http/beta/user_profiles/eligibility_lists)

##### [List Eligibility Lists](https://platform.claude.com/docs/en/api/http/beta/user_profiles/eligibility_lists/list)

GET/v1/user_profiles/eligibility_lists

Requires `anthropic-beta: ``platform-efs-attestation-2026-11-05`. Learn [how to send beta headers](beta-headers.md).

List the versions of the eligibility list that `policy` names, newest first. To learn whether the newest version has changed from the one you hold, send `limit=1` and compare the `id`. Only platforms that Anthropic has approved for this can call it.

##### [Get Eligibility List](https://platform.claude.com/docs/en/api/http/beta/user_profiles/eligibility_lists/retrieve)

GET/v1/user_profiles/eligibility_lists/{eligibility_list_id}

Requires `anthropic-beta: ``platform-efs-attestation-2026-11-05`. Learn [how to send beta headers](beta-headers.md).

Read one version of an eligibility list. Only platforms that Anthropic has approved for this can call it.

##### [Download Eligibility List](https://platform.claude.com/docs/en/api/http/beta/user_profiles/eligibility_lists/download)

GET/v1/user_profiles/eligibility_lists/{eligibility_list_id}/content

Requires `anthropic-beta: ``platform-efs-attestation-2026-11-05`. Learn [how to send beta headers](beta-headers.md).

Download the file of one version of an eligibility list. Compare the copy's length and SHA-256 with the version's `file.size_bytes` and `file.sha256`, and download again if either differs. Only platforms that Anthropic has approved for this can call it.

#### BetaUser ProfilesProvidersGoogle[Data Controls](https://platform.claude.com/docs/en/api/http/beta/user_profiles/providers/google/data_controls)

##### [Get Google-Managed Data Controls](https://platform.claude.com/docs/en/api/http/beta/user_profiles/providers/google/data_controls/retrieve)

GET/v1/user_profiles/{user_profile_id}/providers/google/data_controls

Requires `anthropic-beta: ``google-managed-data-controls-2026-09-01`. Learn [how to send beta headers](beta-headers.md).

Get the profile's encryption keys and storage buckets for Claude on Google Cloud's Agent Platform, with each region's status.

##### [Update Google-Managed Data Controls](https://platform.claude.com/docs/en/api/http/beta/user_profiles/providers/google/data_controls/update)

POST/v1/user_profiles/{user_profile_id}/providers/google/data_controls

Requires `anthropic-beta: ``google-managed-data-controls-2026-09-01`. Learn [how to send beta headers](beta-headers.md).

Turn a control on or off, or change the key or bucket set for a region. Controls and regions that you leave out stay as they are.

#### Beta[Dreams](https://platform.claude.com/docs/en/api/http/beta/dreams)

##### [Create a Dream](https://platform.claude.com/docs/en/api/http/beta/dreams/create)

POST/v1/dreams

Requires `anthropic-beta: ``dreaming-2026-04-21`. Learn [how to send beta headers](beta-headers.md).

Start an asynchronous job that uses past sessions to produce a reorganized version of a memory store and get back the dream to poll for the result.

##### [List Dreams](https://platform.claude.com/docs/en/api/http/beta/dreams/list)

GET/v1/dreams

Requires `anthropic-beta: ``dreaming-2026-04-21`. Learn [how to send beta headers](beta-headers.md).

List the dreams in the workspace, newest first.

##### [Get a Dream](https://platform.claude.com/docs/en/api/http/beta/dreams/retrieve)

GET/v1/dreams/{dream_id}

Requires `anthropic-beta: ``dreaming-2026-04-21`. Learn [how to send beta headers](beta-headers.md).

Get a dream by ID to check its status, output memory store, and token usage.

##### [Cancel a Dream](https://platform.claude.com/docs/en/api/http/beta/dreams/cancel)

POST/v1/dreams/{dream_id}/cancel

Requires `anthropic-beta: ``dreaming-2026-04-21`. Learn [how to send beta headers](beta-headers.md).

Stop a `pending` or `running` dream.

##### [Archive a Dream](https://platform.claude.com/docs/en/api/http/beta/dreams/archive)

POST/v1/dreams/{dream_id}/archive

Requires `anthropic-beta: ``dreaming-2026-04-21`. Learn [how to send beta headers](beta-headers.md).

Hide a `completed`, `failed`, or `canceled` dream from the default list of dreams.

#### Beta[Tunnels](platform-claude-com-http-beta-tunnels.md)

##### [Create Tunnel](platform-claude-com-http-beta-tunnels-create.md)

POST/v1/tunnels

Requires `anthropic-beta: ``mcp-tunnels-2026-06-22`. Learn [how to send beta headers](beta-headers.md).

The Tunnels API is in research preview. It requires the `anthropic-beta: mcp-tunnels-2026-06-22` header and may change without a deprecation period. It supersedes the Admin API endpoints at `/v1/organizations/tunnels`, which remain available during a migration window.

##### [Get Tunnel](platform-claude-com-http-beta-tunnels-retrieve.md)

GET/v1/tunnels/{tunnel_id}

Requires `anthropic-beta: ``mcp-tunnels-2026-06-22`. Learn [how to send beta headers](beta-headers.md).

The Tunnels API is in research preview. It requires the `anthropic-beta: mcp-tunnels-2026-06-22` header and may change without a deprecation period. It supersedes the Admin API endpoints at `/v1/organizations/tunnels`, which remain available during a migration window.

##### [List Tunnels](platform-claude-com-http-beta-tunnels-list.md)

GET/v1/tunnels

Requires `anthropic-beta: ``mcp-tunnels-2026-06-22`. Learn [how to send beta headers](beta-headers.md).

The Tunnels API is in research preview. It requires the `anthropic-beta: mcp-tunnels-2026-06-22` header and may change without a deprecation period. It supersedes the Admin API endpoints at `/v1/organizations/tunnels`, which remain available during a migration window.

##### [Archive Tunnel](platform-claude-com-http-beta-tunnels-archive.md)

POST/v1/tunnels/{tunnel_id}/archive

Requires `anthropic-beta: ``mcp-tunnels-2026-06-22`. Learn [how to send beta headers](beta-headers.md).

The Tunnels API is in research preview. It requires the `anthropic-beta: mcp-tunnels-2026-06-22` header and may change without a deprecation period. It supersedes the Admin API endpoints at `/v1/organizations/tunnels`, which remain available during a migration window.

##### [Reveal Tunnel Token](platform-claude-com-http-beta-tunnels-reveal-token.md)

POST/v1/tunnels/{tunnel_id}/reveal_token

Requires `anthropic-beta: ``mcp-tunnels-2026-06-22`. Learn [how to send beta headers](beta-headers.md).

The Tunnels API is in research preview. It requires the `anthropic-beta: mcp-tunnels-2026-06-22` header and may change without a deprecation period. It supersedes the Admin API endpoints at `/v1/organizations/tunnels`, which remain available during a migration window.

##### [Rotate Tunnel Token](platform-claude-com-http-beta-tunnels-rotate-token.md)

POST/v1/tunnels/{tunnel_id}/rotate_token

Requires `anthropic-beta: ``mcp-tunnels-2026-06-22`. Learn [how to send beta headers](beta-headers.md).

The Tunnels API is in research preview. It requires the `anthropic-beta: mcp-tunnels-2026-06-22` header and may change without a deprecation period. It supersedes the Admin API endpoints at `/v1/organizations/tunnels`, which remain available during a migration window.

#### BetaTunnels[Certificates](https://platform.claude.com/docs/en/api/http/beta/tunnels/certificates)

##### [Create Tunnel Certificate](https://platform.claude.com/docs/en/api/http/beta/tunnels/certificates/create)

POST/v1/tunnels/{tunnel_id}/certificates

Requires `anthropic-beta: ``mcp-tunnels-2026-06-22`. Learn [how to send beta headers](beta-headers.md).

The Tunnels API is in research preview. It requires the `anthropic-beta: mcp-tunnels-2026-06-22` header and may change without a deprecation period. It supersedes the Admin API endpoints at `/v1/organizations/tunnels`, which remain available during a migration window.

##### [Get Tunnel Certificate](https://platform.claude.com/docs/en/api/http/beta/tunnels/certificates/retrieve)

GET/v1/tunnels/{tunnel_id}/certificates/{certificate_id}

Requires `anthropic-beta: ``mcp-tunnels-2026-06-22`. Learn [how to send beta headers](beta-headers.md).

The Tunnels API is in research preview. It requires the `anthropic-beta: mcp-tunnels-2026-06-22` header and may change without a deprecation period. It supersedes the Admin API endpoints at `/v1/organizations/tunnels`, which remain available during a migration window.

##### [List Tunnel Certificates](https://platform.claude.com/docs/en/api/http/beta/tunnels/certificates/list)

GET/v1/tunnels/{tunnel_id}/certificates

Requires `anthropic-beta: ``mcp-tunnels-2026-06-22`. Learn [how to send beta headers](beta-headers.md).

The Tunnels API is in research preview. It requires the `anthropic-beta: mcp-tunnels-2026-06-22` header and may change without a deprecation period. It supersedes the Admin API endpoints at `/v1/organizations/tunnels`, which remain available during a migration window.

##### [Archive Tunnel Certificate](https://platform.claude.com/docs/en/api/http/beta/tunnels/certificates/archive)

POST/v1/tunnels/{tunnel_id}/certificates/{certificate_id}/archive

Requires `anthropic-beta: ``mcp-tunnels-2026-06-22`. Learn [how to send beta headers](beta-headers.md).

The Tunnels API is in research preview. It requires the `anthropic-beta: mcp-tunnels-2026-06-22` header and may change without a deprecation period. It supersedes the Admin API endpoints at `/v1/organizations/tunnels`, which remain available during a migration window.

#### BetaComplianceReview[Cases](https://platform.claude.com/docs/en/api/http/beta/compliance/review/cases)

##### [List Review Cases](https://platform.claude.com/docs/en/api/http/beta/compliance/review/cases/list)

GET/v1/compliance/review/cases

List the review cases of every organization that the API key can reach, newest first by default. Both open and closed cases are returned unless `status` is set.

##### [Get Review Case](https://platform.claude.com/docs/en/api/http/beta/compliance/review/cases/retrieve)

GET/v1/compliance/review/cases/{case_id}

Read one review case.

##### [Respond to Review Case](https://platform.claude.com/docs/en/api/http/beta/compliance/review/cases/respond)

POST/v1/compliance/review/cases/{case_id}/respond

Send your conclusion on a review case. A response closes the case, and a closed case can't be reopened.

#### BetaComplianceReview[Notices](https://platform.claude.com/docs/en/api/http/beta/compliance/review/notices)

##### [List Review Notices](https://platform.claude.com/docs/en/api/http/beta/compliance/review/notices/list)

GET/v1/compliance/review/notices

List Anthropic's notices to the organizations that the API key can reach, newest first by default. A notice is returned only if the API key can read every case in its `case_ids`.

#### BetaComplianceReview[Items](https://platform.claude.com/docs/en/api/http/beta/compliance/review/items)

##### [Get Review Item](https://platform.claude.com/docs/en/api/http/beta/compliance/review/items/retrieve)

GET/v1/compliance/review/items/{item_id}

Read one message that Anthropic flagged for your organization to review, with its request and response.

#### Beta[Organization](../Admin/platform-claude-com-http-beta-organization.md)

##### [Get Current Organization](../Admin/http-beta-organization-retrieve.md)

GET/v1/organizations/me

Retrieve information about the organization associated with the authenticated API key.

#### BetaOrganization[API Keys](https://platform.claude.com/docs/en/api/http/beta/organization/api_keys)

##### [List API Keys](https://platform.claude.com/docs/en/api/http/beta/organization/api_keys/list)

GET/v1/organizations/api_keys

##### [Retrieve API Key (Admin API)](https://platform.claude.com/docs/en/api/http/beta/organization/api_keys/retrieve)

GET/v1/organizations/api_keys/{api_key_id}

Retrieve information about a single API key in your organization, looked up by its ID. This Admin API endpoint requires an Admin API key, is intended for programmatic key management, and never returns the key's secret value. To view or create your own API keys, go to [API keys](../Other/platform-claude-com-playground.md) in the Claude Console.

##### [Update API Key](https://platform.claude.com/docs/en/api/http/beta/organization/api_keys/update)

POST/v1/organizations/api_keys/{api_key_id}

#### BetaOrganization[External Keys](https://platform.claude.com/docs/en/api/http/beta/organization/external_keys)

##### [Create External Key](https://platform.claude.com/docs/en/api/http/beta/organization/external_keys/create)

POST/v1/organizations/external_keys

Create an external key config owned by the caller's organization.

##### [List External Keys](https://platform.claude.com/docs/en/api/http/beta/organization/external_keys/list)

GET/v1/organizations/external_keys

List external key configs in the caller's organization.

##### [Get External Key](https://platform.claude.com/docs/en/api/http/beta/organization/external_keys/retrieve)

GET/v1/organizations/external_keys/{external_key_id}

Retrieve a single external key config in the caller's organization by ID.

##### [Update External Key](https://platform.claude.com/docs/en/api/http/beta/organization/external_keys/update)

POST/v1/organizations/external_keys/{external_key_id}

Partially update an external key config. Omitted fields are left unchanged.

##### [Delete External Key](https://platform.claude.com/docs/en/api/http/beta/organization/external_keys/delete)

DELETE/v1/organizations/external_keys/{external_key_id}

Delete an external key config.

##### [Validate External Key](https://platform.claude.com/docs/en/api/http/beta/organization/external_keys/validate)

POST/v1/organizations/external_keys/{external_key_id}/validate

Validate an external key config against the customer's KMS.

#### BetaOrganizationFederation[Issuers](https://platform.claude.com/docs/en/api/http/beta/organization/federation/issuers)

##### [Create Federation Issuer](https://platform.claude.com/docs/en/api/http/beta/organization/federation/issuers/create)

POST/v1/organizations/federation_issuers

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [List Federation Issuers](https://platform.claude.com/docs/en/api/http/beta/organization/federation/issuers/list)

GET/v1/organizations/federation_issuers

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [Get Federation Issuer](https://platform.claude.com/docs/en/api/http/beta/organization/federation/issuers/retrieve)

GET/v1/organizations/federation_issuers/{federation_issuer_id}

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [Update Federation Issuer](https://platform.claude.com/docs/en/api/http/beta/organization/federation/issuers/update)

POST/v1/organizations/federation_issuers/{federation_issuer_id}

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [Archive Federation Issuer](https://platform.claude.com/docs/en/api/http/beta/organization/federation/issuers/archive)

POST/v1/organizations/federation_issuers/{federation_issuer_id}/archive

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

#### BetaOrganizationFederation[Rules](https://platform.claude.com/docs/en/api/http/beta/organization/federation/rules)

##### [Create Federation Rule](https://platform.claude.com/docs/en/api/http/beta/organization/federation/rules/create)

POST/v1/organizations/federation_rules

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [List Federation Rules](https://platform.claude.com/docs/en/api/http/beta/organization/federation/rules/list)

GET/v1/organizations/federation_rules

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [Get Federation Rule](https://platform.claude.com/docs/en/api/http/beta/organization/federation/rules/retrieve)

GET/v1/organizations/federation_rules/{federation_rule_id}

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [Update Federation Rule](https://platform.claude.com/docs/en/api/http/beta/organization/federation/rules/update)

POST/v1/organizations/federation_rules/{federation_rule_id}

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [Archive Federation Rule](https://platform.claude.com/docs/en/api/http/beta/organization/federation/rules/archive)

POST/v1/organizations/federation_rules/{federation_rule_id}/archive

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

#### BetaOrganizationFederationRules[Workspaces](https://platform.claude.com/docs/en/api/http/beta/organization/federation/rules/workspaces)

##### [Add Federation Rule Workspace](https://platform.claude.com/docs/en/api/http/beta/organization/federation/rules/workspaces/add)

POST/v1/organizations/federation_rules/{federation_rule_id}/workspaces

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [List Federation Rule Workspaces](https://platform.claude.com/docs/en/api/http/beta/organization/federation/rules/workspaces/list)

GET/v1/organizations/federation_rules/{federation_rule_id}/workspaces

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [Remove Federation Rule Workspace](https://platform.claude.com/docs/en/api/http/beta/organization/federation/rules/workspaces/remove)

DELETE/v1/organizations/federation_rules/{federation_rule_id}/workspaces/{workspace_id}

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

#### BetaOrganization[Invites](https://platform.claude.com/docs/en/api/http/beta/organization/invites)

##### [Create Invite](https://platform.claude.com/docs/en/api/http/beta/organization/invites/create)

POST/v1/organizations/invites

Invite a user to join the organization by email.

##### [List Invites](https://platform.claude.com/docs/en/api/http/beta/organization/invites/list)

GET/v1/organizations/invites

List the organization's invites.

##### [Get Invite](https://platform.claude.com/docs/en/api/http/beta/organization/invites/retrieve)

GET/v1/organizations/invites/{invite_id}

Retrieve an invite by ID.

##### [Delete Invite](https://platform.claude.com/docs/en/api/http/beta/organization/invites/delete)

DELETE/v1/organizations/invites/{invite_id}

Delete a pending invite.

#### BetaOrganization[Service Accounts](https://platform.claude.com/docs/en/api/http/beta/organization/service_accounts)

##### [Create Service Account](https://platform.claude.com/docs/en/api/http/beta/organization/service_accounts/create)

POST/v1/organizations/service_accounts

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [List Service Accounts](https://platform.claude.com/docs/en/api/http/beta/organization/service_accounts/list)

GET/v1/organizations/service_accounts

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [Get Service Account](https://platform.claude.com/docs/en/api/http/beta/organization/service_accounts/retrieve)

GET/v1/organizations/service_accounts/{service_account_id}

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [Update Service Account](https://platform.claude.com/docs/en/api/http/beta/organization/service_accounts/update)

POST/v1/organizations/service_accounts/{service_account_id}

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [Archive Service Account](https://platform.claude.com/docs/en/api/http/beta/organization/service_accounts/archive)

POST/v1/organizations/service_accounts/{service_account_id}/archive

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

#### BetaOrganizationService Accounts[Workspaces](https://platform.claude.com/docs/en/api/http/beta/organization/service_accounts/workspaces)

##### [Add Workspace To Service Account](https://platform.claude.com/docs/en/api/http/beta/organization/service_accounts/workspaces/add)

POST/v1/organizations/service_accounts/{service_account_id}/workspaces

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [List Workspaces For Service Account](https://platform.claude.com/docs/en/api/http/beta/organization/service_accounts/workspaces/list)

GET/v1/organizations/service_accounts/{service_account_id}/workspaces

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [Remove Workspace From Service Account](https://platform.claude.com/docs/en/api/http/beta/organization/service_accounts/workspaces/remove)

DELETE/v1/organizations/service_accounts/{service_account_id}/workspaces/{workspace_id}

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

#### BetaOrganization[External Storage](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage)

##### [Create External Storage](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage/create)

POST/v1/organizations/external_storage

Requires `anthropic-beta: ``efs-2026-10-01`. Learn [how to send beta headers](beta-headers.md).

Register a bucket in the organization's own cloud account. It is saved as `pending_configuration` and verified when activated.

##### [List External Storage](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage/list)

GET/v1/organizations/external_storage

Requires `anthropic-beta: ``efs-2026-10-01`. Learn [how to send beta headers](beta-headers.md).

List the organization's External Storage, newest first.

##### [Get External Storage](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage/retrieve)

GET/v1/organizations/external_storage/{external_storage_id}

Requires `anthropic-beta: ``efs-2026-10-01`. Learn [how to send beta headers](beta-headers.md).

Get one External Storage in the organization.

##### [Update External Storage](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage/update)

POST/v1/organizations/external_storage/{external_storage_id}

Requires `anthropic-beta: ``efs-2026-10-01`. Learn [how to send beta headers](beta-headers.md).

Rename External Storage or clear its name, in any status.

##### [Delete External Storage](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage/delete)

DELETE/v1/organizations/external_storage/{external_storage_id}

Requires `anthropic-beta: ``efs-2026-10-01`. Learn [how to send beta headers](beta-headers.md).

Delete External Storage. Storage that is pending configuration, available, or active but never attached is deleted at once, unless an Enterprise Frontier Safeguards workspace policy lists it. Other storage gets a 400 that says what to do next. On `draining` storage that 400 can mean this delete started a removal that can't be undone. To check, get the storage: if `status.removal_started` is true, delete it again later to finish.

##### [Activate External Storage](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage/activate)

POST/v1/organizations/external_storage/{external_storage_id}/activate

Requires `anthropic-beta: ``efs-2026-10-01`. Learn [how to send beta headers](beta-headers.md).

Verify pending External Storage and make it available. Storage that is already available, active or draining comes back unchanged, without any check.

#### BetaOrganizationProvidersGoogleProjects[Data Controls](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls)

##### [Get Google-Managed Project Data Controls](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls/retrieve)

GET/v1/organizations/providers/google/projects/{project_number}/data_controls

Requires `anthropic-beta: ``google-managed-data-controls-2026-09-01`. Learn [how to send beta headers](beta-headers.md).

Get a Google Cloud project's encryption keys and storage buckets for Claude on Google Cloud's Agent Platform, with each region's status.

##### [Update Google-Managed Project Data Controls](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls/update)

POST/v1/organizations/providers/google/projects/{project_number}/data_controls

Requires `anthropic-beta: ``google-managed-data-controls-2026-09-01`. Learn [how to send beta headers](beta-headers.md).

Turn a control on or off, or change the key or bucket set for a region. Controls and regions that you leave out stay as they are.

#### BetaOrganization[Users](https://platform.claude.com/docs/en/api/http/beta/organization/users)

##### [List Users](https://platform.claude.com/docs/en/api/http/beta/organization/users/list)

GET/v1/organizations/users

List the organization's members.

##### [Get User](https://platform.claude.com/docs/en/api/http/beta/organization/users/retrieve)

GET/v1/organizations/users/{user_id}

Retrieve a member of the organization by user ID.

##### [Update User](https://platform.claude.com/docs/en/api/http/beta/organization/users/update)

POST/v1/organizations/users/{user_id}

Update a member's organization role.

##### [Remove User](https://platform.claude.com/docs/en/api/http/beta/organization/users/remove)

DELETE/v1/organizations/users/{user_id}

Remove a member from the organization.

##### [Sign Out User](https://platform.claude.com/docs/en/api/http/beta/organization/users/sign_out)

POST/v1/organizations/users/{user_id}/sign_out

Requires `anthropic-beta: ``admin-user-sign-out-2026-10-08`. Learn [how to send beta headers](beta-headers.md).

Sign a member out of Claude everywhere, without removing them from the organization. This ends their sign-in sessions and removes their trusted devices wherever they use Claude, including other organizations and individual plans. It also ends the OAuth tokens issued to them for this organization, so apps such as Claude Code must sign in again.

#### BetaOrganization[Workspaces](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces)

##### [List Workspaces](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/list)

GET/v1/organizations/workspaces

##### [Create Workspace](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/create)

POST/v1/organizations/workspaces

##### [Get Workspace](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/retrieve)

GET/v1/organizations/workspaces/{workspace_id}

##### [Update Workspace](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/update)

POST/v1/organizations/workspaces/{workspace_id}

##### [Archive Workspace](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/archive)

POST/v1/organizations/workspaces/{workspace_id}/archive

#### BetaOrganizationWorkspaces[Rate Limits](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/rate_limits)

##### [List Workspace Rate Limits](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/rate_limits/list)

GET/v1/organizations/workspaces/{workspace_id}/rate_limits

List a workspace's rate limits.

##### [Set Workspace Rate Limits](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/rate_limits/update)

POST/v1/organizations/workspaces/{workspace_id}/rate_limits/{rate_limit_id}

Set or clear rate-limit overrides for one rate-limit group in a workspace.

#### BetaOrganizationWorkspaces[Members](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/members)

##### [List Workspace Members](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/members/list)

GET/v1/organizations/workspaces/{workspace_id}/members

##### [Create Workspace Member](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/members/add)

POST/v1/organizations/workspaces/{workspace_id}/members

##### [Get Workspace Member](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/members/retrieve)

GET/v1/organizations/workspaces/{workspace_id}/members/{user_id}

##### [Update Workspace Member](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/members/update)

POST/v1/organizations/workspaces/{workspace_id}/members/{user_id}

##### [Delete Workspace Member](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/members/remove)

DELETE/v1/organizations/workspaces/{workspace_id}/members/{user_id}

#### BetaOrganizationWorkspaces[Service Accounts](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/service_accounts)

##### [List Service Account Workspace Members](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/service_accounts/list)

GET/v1/organizations/workspaces/{workspace_id}/service_accounts

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [Create Service Account Workspace Member](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/service_accounts/add)

POST/v1/organizations/workspaces/{workspace_id}/service_accounts

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [Get Service Account Workspace Member](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/service_accounts/retrieve)

GET/v1/organizations/workspaces/{workspace_id}/service_accounts/{service_account_id}

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [Update Service Account Workspace Member](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/service_accounts/update)

POST/v1/organizations/workspaces/{workspace_id}/service_accounts/{service_account_id}

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [Delete Service Account Workspace Member](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/service_accounts/remove)

DELETE/v1/organizations/workspaces/{workspace_id}/service_accounts/{service_account_id}

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

#### BetaOrganization[Rate Limits](https://platform.claude.com/docs/en/api/http/beta/organization/rate_limits)

##### [List Organization Rate Limits](https://platform.claude.com/docs/en/api/http/beta/organization/rate_limits/list)

GET/v1/organizations/rate_limits

List Messages API rate limits for your organization.

#### BetaOrganization[Compliance Settings](https://platform.claude.com/docs/en/api/http/beta/organization/compliance_settings)

##### [Get Compliance Settings](https://platform.claude.com/docs/en/api/http/beta/organization/compliance_settings/retrieve)

GET/v1/organizations/compliance_settings

Retrieve your organization's Compliance Settings.

##### [Update Compliance Settings](https://platform.claude.com/docs/en/api/http/beta/organization/compliance_settings/update)

POST/v1/organizations/compliance_settings

Update your organization's Compliance Settings.

#### BetaOrganization[IP Allowlist](https://platform.claude.com/docs/en/api/http/beta/organization/ip_allowlist)

##### [Get IP Allowlist](https://platform.claude.com/docs/en/api/http/beta/organization/ip_allowlist/retrieve)

GET/v1/organizations/ip_allowlist

Requires `anthropic-beta: ``admin-ip-allowlist-2026-10-22`. Learn [how to send beta headers](beta-headers.md).

Retrieve the organization's IP allowlist and whether it is enforced.

##### [Replace IP Allowlist](https://platform.claude.com/docs/en/api/http/beta/organization/ip_allowlist/update)

POST/v1/organizations/ip_allowlist

Requires `anthropic-beta: ``admin-ip-allowlist-2026-10-22`. Learn [how to send beta headers](beta-headers.md).

Replace the organization's IP allowlist with a new list, in one atomic write. Ranges the request leaves out are removed. This does not turn enforcement on or off.

#### BetaOrganization[Usage Report](https://platform.claude.com/docs/en/api/http/beta/organization/usage_report)

##### [Get Messages Usage Report](https://platform.claude.com/docs/en/api/http/beta/organization/usage_report/retrieve_messages)

GET/v1/organizations/usage_report/messages

\[Legacy\] Get a report of your organization's Messages API usage, aggregated into time buckets.

##### [Get Claude Code Usage Report](https://platform.claude.com/docs/en/api/http/beta/organization/usage_report/retrieve_claude_code)

GET/v1/organizations/usage_report/claude_code

Retrieve daily aggregated usage metrics for Claude Code users. Enables organizations to analyze developer productivity and build custom dashboards.

#### BetaOrganization[Cost Report](https://platform.claude.com/docs/en/api/http/beta/organization/cost_report)

##### [Get Cost Report](https://platform.claude.com/docs/en/api/http/beta/organization/cost_report/retrieve)

GET/v1/organizations/cost_report

\[Legacy\] Get a report of your organization's Claude API costs in USD, aggregated into daily buckets.

#### BetaOrganization[MCP Tunnels](https://platform.claude.com/docs/en/api/http/beta/organization/mcp_tunnels)

##### [List Tunnels](https://platform.claude.com/docs/en/api/http/beta/organization/mcp_tunnels/list)

Deprecated

GET/v1/organizations/tunnels

Requires `anthropic-beta: ``mcp-tunnels-2026-05-19`. Learn [how to send beta headers](beta-headers.md).

**Deprecated.** This Admin API endpoint is superseded by `/v1/tunnels` on the Claude API and will be removed after a migration window. New integrations should use [`/v1/tunnels`](http-beta-tunnels.md) with the `anthropic-beta: mcp-tunnels-2026-06-22` header and a WIF token carrying the `workspace:manage_tunnels` scope. Existing integrations continue to work with the `mcp-tunnels-2026-05-19` header and `org:manage_tunnels` scope during the migration window.

##### [Get Tunnel](https://platform.claude.com/docs/en/api/http/beta/organization/mcp_tunnels/retrieve)

Deprecated

GET/v1/organizations/tunnels/{tunnel_id}

Requires `anthropic-beta: ``mcp-tunnels-2026-05-19`. Learn [how to send beta headers](beta-headers.md).

**Deprecated.** This Admin API endpoint is superseded by `/v1/tunnels` on the Claude API and will be removed after a migration window. New integrations should use [`/v1/tunnels`](http-beta-tunnels.md) with the `anthropic-beta: mcp-tunnels-2026-06-22` header and a WIF token carrying the `workspace:manage_tunnels` scope. Existing integrations continue to work with the `mcp-tunnels-2026-05-19` header and `org:manage_tunnels` scope during the migration window.

##### [Archive Tunnel](https://platform.claude.com/docs/en/api/http/beta/organization/mcp_tunnels/archive)

Deprecated

POST/v1/organizations/tunnels/{tunnel_id}/archive

Requires `anthropic-beta: ``mcp-tunnels-2026-05-19`. Learn [how to send beta headers](beta-headers.md).

**Deprecated.** This Admin API endpoint is superseded by `/v1/tunnels` on the Claude API and will be removed after a migration window. New integrations should use [`/v1/tunnels`](http-beta-tunnels.md) with the `anthropic-beta: mcp-tunnels-2026-06-22` header and a WIF token carrying the `workspace:manage_tunnels` scope. Existing integrations continue to work with the `mcp-tunnels-2026-05-19` header and `org:manage_tunnels` scope during the migration window.

##### [Reveal Tunnel Token](https://platform.claude.com/docs/en/api/http/beta/organization/mcp_tunnels/reveal_token)

Deprecated

POST/v1/organizations/tunnels/{tunnel_id}/reveal_token

Requires `anthropic-beta: ``mcp-tunnels-2026-05-19`. Learn [how to send beta headers](beta-headers.md).

**Deprecated.** This Admin API endpoint is superseded by `/v1/tunnels` on the Claude API and will be removed after a migration window. New integrations should use [`/v1/tunnels`](http-beta-tunnels.md) with the `anthropic-beta: mcp-tunnels-2026-06-22` header and a WIF token carrying the `workspace:manage_tunnels` scope. Existing integrations continue to work with the `mcp-tunnels-2026-05-19` header and `org:manage_tunnels` scope during the migration window.

##### [Rotate Tunnel Token](https://platform.claude.com/docs/en/api/http/beta/organization/mcp_tunnels/rotate_token)

Deprecated

POST/v1/organizations/tunnels/{tunnel_id}/rotate_token

Requires `anthropic-beta: ``mcp-tunnels-2026-05-19`. Learn [how to send beta headers](beta-headers.md).

**Deprecated.** This Admin API endpoint is superseded by `/v1/tunnels` on the Claude API and will be removed after a migration window. New integrations should use [`/v1/tunnels`](http-beta-tunnels.md) with the `anthropic-beta: mcp-tunnels-2026-06-22` header and a WIF token carrying the `workspace:manage_tunnels` scope. Existing integrations continue to work with the `mcp-tunnels-2026-05-19` header and `org:manage_tunnels` scope during the migration window.

#### BetaOrganizationMCP Tunnels[Tunnel Certificates](https://platform.claude.com/docs/en/api/http/beta/organization/mcp_tunnels/tunnel_certificates)

##### [Create Tunnel Certificate](https://platform.claude.com/docs/en/api/http/beta/organization/mcp_tunnels/tunnel_certificates/create)

Deprecated

POST/v1/organizations/tunnels/{tunnel_id}/certificates

Requires `anthropic-beta: ``mcp-tunnels-2026-05-19`. Learn [how to send beta headers](beta-headers.md).

**Deprecated.** This Admin API endpoint is superseded by `/v1/tunnels` on the Claude API and will be removed after a migration window. New integrations should use [`/v1/tunnels`](http-beta-tunnels.md) with the `anthropic-beta: mcp-tunnels-2026-06-22` header and a WIF token carrying the `workspace:manage_tunnels` scope. Existing integrations continue to work with the `mcp-tunnels-2026-05-19` header and `org:manage_tunnels` scope during the migration window.

##### [List Tunnel Certificates](https://platform.claude.com/docs/en/api/http/beta/organization/mcp_tunnels/tunnel_certificates/list)

Deprecated

GET/v1/organizations/tunnels/{tunnel_id}/certificates

Requires `anthropic-beta: ``mcp-tunnels-2026-05-19`. Learn [how to send beta headers](beta-headers.md).

**Deprecated.** This Admin API endpoint is superseded by `/v1/tunnels` on the Claude API and will be removed after a migration window. New integrations should use [`/v1/tunnels`](http-beta-tunnels.md) with the `anthropic-beta: mcp-tunnels-2026-06-22` header and a WIF token carrying the `workspace:manage_tunnels` scope. Existing integrations continue to work with the `mcp-tunnels-2026-05-19` header and `org:manage_tunnels` scope during the migration window.

##### [Get Tunnel Certificate](https://platform.claude.com/docs/en/api/http/beta/organization/mcp_tunnels/tunnel_certificates/retrieve)

Deprecated

GET/v1/organizations/tunnels/{tunnel_id}/certificates/{certificate_id}

Requires `anthropic-beta: ``mcp-tunnels-2026-05-19`. Learn [how to send beta headers](beta-headers.md).

**Deprecated.** This Admin API endpoint is superseded by `/v1/tunnels` on the Claude API and will be removed after a migration window. New integrations should use [`/v1/tunnels`](http-beta-tunnels.md) with the `anthropic-beta: mcp-tunnels-2026-06-22` header and a WIF token carrying the `workspace:manage_tunnels` scope. Existing integrations continue to work with the `mcp-tunnels-2026-05-19` header and `org:manage_tunnels` scope during the migration window.

##### [Archive Tunnel Certificate](https://platform.claude.com/docs/en/api/http/beta/organization/mcp_tunnels/tunnel_certificates/archive)

Deprecated

POST/v1/organizations/tunnels/{tunnel_id}/certificates/{certificate_id}/archive

Requires `anthropic-beta: ``mcp-tunnels-2026-05-19`. Learn [how to send beta headers](beta-headers.md).

**Deprecated.** This Admin API endpoint is superseded by `/v1/tunnels` on the Claude API and will be removed after a migration window. New integrations should use [`/v1/tunnels`](http-beta-tunnels.md) with the `anthropic-beta: mcp-tunnels-2026-06-22` header and a WIF token carrying the `workspace:manage_tunnels` scope. Existing integrations continue to work with the `mcp-tunnels-2026-05-19` header and `org:manage_tunnels` scope during the migration window.

#### BetaOrganizationAnalytics[Summaries](../Admin/http-beta-organization-analytics-summaries.md)

##### [Get Activity Summaries](../Admin/http-beta-organization-analytics-summaries-list.md)

GET/v1/organizations/analytics/summaries

Get organization-wide activity summaries for a date range.

#### BetaOrganizationAnalytics[Users](../Admin/platform-claude-com-http-beta-organization-analytics-users.md)

##### [List User Activity](../Admin/platform-claude-com-http-beta-organization-analytics-users-list.md)

GET/v1/organizations/analytics/users

Get per-user activity for a given day, with cursor-based pagination.

#### BetaOrganizationAnalyticsAppsChat[Projects](../Admin/http-beta-organization-analytics-apps-chat-projects.md)

##### [Get Chat Project Usage](../Admin/http-beta-organization-analytics-apps-chat-projects-list.md)

GET/v1/organizations/analytics/apps/chat/projects

Get per-project activity for a given day, with cursor-based pagination.

#### BetaOrganizationAnalytics[Projects](https://platform.claude.com/docs/en/api/http/beta/organization/analytics/projects)

##### [Get Project Usage](https://platform.claude.com/docs/en/api/http/beta/organization/analytics/projects/list)

GET/v1/organizations/analytics/projects

Get per-project activity for a given day, with cursor-based pagination.

#### BetaOrganizationAnalytics[Connectors](../Admin/http-beta-organization-analytics-connectors.md)

##### [Get Connector Usage](../Admin/platform-claude-com-http-beta-organization-analytics-connectors-list.md)

GET/v1/organizations/analytics/connectors

Get per-connector usage for a given day, with cursor-based pagination.

#### BetaOrganizationAnalytics[Plugins](../Admin/platform-claude-com-http-beta-organization-analytics-plugins.md)

##### [Get Plugin Usage](../Admin/platform-claude-com-http-beta-organization-analytics-plugins-list.md)

GET/v1/organizations/analytics/plugins

Get per-plugin install + invocation usage for a given day, with pagination.

#### BetaOrganizationAnalytics[Skills](../Admin/http-beta-organization-analytics-skills.md)

##### [Get Skill Usage](../Admin/platform-claude-com-http-beta-organization-analytics-skills-list.md)

GET/v1/organizations/analytics/skills

Get per-skill usage for a given day, with cursor-based pagination.

#### BetaOrganizationAnalytics[Artifacts](../Admin/http-beta-organization-analytics-artifacts.md)

##### [Get Artifact Activity](../Admin/platform-claude-com-http-beta-organization-analytics-artifacts-list.md)

GET/v1/organizations/analytics/artifacts

Get artifact-creation activity for a given day, broken out by MIME type.

#### BetaOrganizationAnalytics[Usage](../Admin/platform-claude-com-http-beta-organization-analytics-usage.md)

##### [Get Token Usage By Dimension](../Admin/platform-claude-com-http-beta-organization-analytics-usage-list.md)

GET/v1/organizations/analytics/usage

Requires `anthropic-beta: ``analytics-usage-cost-2026-08-24`. Learn [how to send beta headers](beta-headers.md).

Get token usage across a date range, broken out by dimension.

#### BetaOrganizationAnalytics[Cost](../Admin/platform-claude-com-http-beta-organization-analytics-cost.md)

##### [Get Cost By Dimension](../Admin/platform-claude-com-http-beta-organization-analytics-cost-list.md)

GET/v1/organizations/analytics/cost

Requires `anthropic-beta: ``analytics-usage-cost-2026-08-24`. Learn [how to send beta headers](beta-headers.md).

Get cost in USD across a date range, broken out by dimension.

#### BetaOrganizationAnalytics[Usage Report](../Admin/http-beta-organization-analytics-usage-report.md)

##### [Get Token Usage Over Time](../Admin/http-beta-organization-analytics-usage-report-list.md)

GET/v1/organizations/analytics/usage_report

\[Legacy\] Get token usage over time across a date range.

#### BetaOrganizationAnalytics[User Usage Report](../Admin/http-beta-organization-analytics-user-usage-report.md)

##### [Get Per-User Token Usage](../Admin/http-beta-organization-analytics-user-usage-report-list.md)

GET/v1/organizations/analytics/user_usage_report

\[Legacy\] Get per-user token usage across a date range.

#### BetaOrganizationAnalytics[Cost Report](../Admin/http-beta-organization-analytics-cost-report.md)

##### [Get Cost Over Time](../Admin/http-beta-organization-analytics-cost-report-list.md)

GET/v1/organizations/analytics/cost_report

\[Legacy\] Get cost in USD over time across a date range.

#### BetaOrganizationAnalytics[User Cost Report](../Admin/http-beta-organization-analytics-user-cost-report.md)

##### [Get Per-User Cost](../Admin/http-beta-organization-analytics-user-cost-report-list.md)

GET/v1/organizations/analytics/user_cost_report

\[Legacy\] Get per-user cost in USD across a date range.

#### BetaOrganization[Spend Limits](https://platform.claude.com/docs/en/api/http/beta/organization/spend_limits)

##### [Set Spend Limit](https://platform.claude.com/docs/en/api/http/beta/organization/spend_limits/set)

POST/v1/organizations/spend_limits

Set a spend limit.

##### [Get Spend Limit](https://platform.claude.com/docs/en/api/http/beta/organization/spend_limits/retrieve)

GET/v1/organizations/spend_limits/{spend_limit_id}

Retrieve a spend limit by ID.

##### [Delete Spend Limit](https://platform.claude.com/docs/en/api/http/beta/organization/spend_limits/delete)

DELETE/v1/organizations/spend_limits/{spend_limit_id}

Delete a spend limit.

##### [List Spend Limits](https://platform.claude.com/docs/en/api/http/beta/organization/spend_limits/list)

GET/v1/organizations/spend_limits

Requires `anthropic-beta: ``spend-limit-reads-2026-09-26`. Learn [how to send beta headers](beta-headers.md).

List the organization's spend limits.

#### BetaOrganizationSpend Limits[Effective](https://platform.claude.com/docs/en/api/http/beta/organization/spend_limits/effective)

##### [List Effective Spend Limits](https://platform.claude.com/docs/en/api/http/beta/organization/spend_limits/effective/list)

GET/v1/organizations/spend_limits/effective

List each member's effective spend limit and period-to-date spend.

#### BetaOrganizationSpend Limits[Increase Requests](https://platform.claude.com/docs/en/api/http/beta/organization/spend_limits/increase_requests)

##### [List Spend Limit Increase Requests](https://platform.claude.com/docs/en/api/http/beta/organization/spend_limits/increase_requests/list)

GET/v1/organizations/spend_limit_increase_requests

List spend limit increase requests, most recent first.

##### [Get Spend Limit Increase Request](https://platform.claude.com/docs/en/api/http/beta/organization/spend_limits/increase_requests/retrieve)

GET/v1/organizations/spend_limit_increase_requests/{spend_limit_increase_request_id}

Retrieve a spend limit increase request.

##### [Approve Spend Limit Increase Request](https://platform.claude.com/docs/en/api/http/beta/organization/spend_limits/increase_requests/approve)

POST/v1/organizations/spend_limit_increase_requests/{spend_limit_increase_request_id}/approve

Approve a pending spend limit increase request.

##### [Deny Spend Limit Increase Request](https://platform.claude.com/docs/en/api/http/beta/organization/spend_limits/increase_requests/deny)

POST/v1/organizations/spend_limit_increase_requests/{spend_limit_increase_request_id}/deny

Deny a pending spend limit increase request.

#### BetaOrganization[RBAC Groups](https://platform.claude.com/docs/en/api/http/beta/organization/rbac_groups)

##### [Create RBAC Group](https://platform.claude.com/docs/en/api/http/beta/organization/rbac_groups/create)

POST/v1/organizations/rbac_groups

Create an RBAC Group in the Claude Enterprise tenant. Groups created via the API have source type `"direct"`.

##### [List RBAC Groups](https://platform.claude.com/docs/en/api/http/beta/organization/rbac_groups/list)

GET/v1/organizations/rbac_groups

List RBAC Groups in the Claude Enterprise tenant.

##### [Get RBAC Group](https://platform.claude.com/docs/en/api/http/beta/organization/rbac_groups/retrieve)

GET/v1/organizations/rbac_groups/{rbac_group_id}

Retrieve an RBAC Group by ID.

##### [Update RBAC Group](https://platform.claude.com/docs/en/api/http/beta/organization/rbac_groups/update)

POST/v1/organizations/rbac_groups/{rbac_group_id}

Update an RBAC Group's name. Groups provisioned by an identity provider (source type `"scim"`) cannot be modified via the API.

##### [Delete RBAC Group](https://platform.claude.com/docs/en/api/http/beta/organization/rbac_groups/delete)

DELETE/v1/organizations/rbac_groups/{rbac_group_id}

Delete an RBAC Group. Groups provisioned by an identity provider (source type `"scim"`) cannot be deleted via the API while a directory is connected.

#### BetaOrganizationRBAC Groups[Members](https://platform.claude.com/docs/en/api/http/beta/organization/rbac_groups/members)

##### [List RBAC Group Members](https://platform.claude.com/docs/en/api/http/beta/organization/rbac_groups/members/list)

GET/v1/organizations/rbac_groups/{rbac_group_id}/members

List members of an RBAC Group.

##### [Add RBAC Group Member](https://platform.claude.com/docs/en/api/http/beta/organization/rbac_groups/members/add)

POST/v1/organizations/rbac_groups/{rbac_group_id}/members

Add a User to an RBAC Group. Membership of groups provisioned by an identity provider (source type `"scim"`) cannot be modified via the API.

##### [Remove RBAC Group Member](https://platform.claude.com/docs/en/api/http/beta/organization/rbac_groups/members/remove)

DELETE/v1/organizations/rbac_groups/{rbac_group_id}/members/{user_id}

Remove a User from an RBAC Group. Membership of groups provisioned by an identity provider (source type `"scim"`) cannot be modified via the API.

#### BetaOrganization[RBAC Roles](https://platform.claude.com/docs/en/api/http/beta/organization/rbac_roles)

##### [List RBAC Roles](https://platform.claude.com/docs/en/api/http/beta/organization/rbac_roles/list)

GET/v1/organizations/rbac_roles

List RBAC Roles in the organization.

##### [Get RBAC Role](https://platform.claude.com/docs/en/api/http/beta/organization/rbac_roles/retrieve)

GET/v1/organizations/rbac_roles/{rbac_role_id}

Retrieve an RBAC Role by ID.

#### BetaOrganizationRBAC Roles[Permissions](https://platform.claude.com/docs/en/api/http/beta/organization/rbac_roles/permissions)

##### [List RBAC Role Permissions](https://platform.claude.com/docs/en/api/http/beta/organization/rbac_roles/permissions/list)

GET/v1/organizations/rbac_roles/{rbac_role_id}/permissions

List the permissions an RBAC Role grants.

#### BetaOrganization[Plugins](https://platform.claude.com/docs/en/api/http/beta/organization/plugins)

##### [Create Plugin](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/create)

POST/v1/organizations/plugins

Requires `anthropic-beta: ``ce-plugins-2026-09-01`. Learn [how to send beta headers](beta-headers.md).

Create an organization-owned Plugin and its first version by uploading the version's files.

##### [Get Plugin](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/retrieve)

GET/v1/organizations/plugins/{plugin_id}

Requires `anthropic-beta: ``ce-plugins-2026-09-01`. Learn [how to send beta headers](beta-headers.md).

Retrieve a Plugin by ID.

##### [Update Plugin](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/update)

POST/v1/organizations/plugins/{plugin_id}

Requires `anthropic-beta: ``ce-plugins-2026-09-01`. Learn [how to send beta headers](beta-headers.md).

Change which stored version of an organization-owned Plugin is served to members, for example to roll back to an earlier one. This pins the served version: later uploads through this API are stored but no longer change what is served, and pinning cannot currently be undone, here or in claude.ai.

##### [List Plugins](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/list)

GET/v1/organizations/plugins

Requires `anthropic-beta: ``ce-plugins-2026-09-01`. Learn [how to send beta headers](beta-headers.md).

List the Plugins created under the organization, newest first: those in the organization's own plugin marketplaces and those in members' personal plugin marketplaces.

##### [Delete Plugin](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/delete)

DELETE/v1/organizations/plugins/{plugin_id}

Requires `anthropic-beta: ``ce-plugins-2026-09-01`. Learn [how to send beta headers](beta-headers.md).

Permanently delete a Plugin and every version it holds, exactly as when an administrator deletes it in claude.ai. The Plugin may belong to the organization or to a member, including a member who has since left the organization. Do not delete a Plugin only because your pipeline did not create it: a member or an administrator might have added it in claude.ai.

#### BetaOrganizationPlugins[Versions](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/versions)

##### [Create Plugin Version](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/versions/create)

POST/v1/organizations/plugins/{plugin_id}/versions

Requires `anthropic-beta: ``ce-plugins-2026-09-01`. Learn [how to send beta headers](beta-headers.md).

Add a version to an organization-owned Plugin by uploading the new version's files; it becomes the version served to members unless the Plugin's served version has been pinned.

##### [List Plugin Versions](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/versions/list)

GET/v1/organizations/plugins/{plugin_id}/versions

Requires `anthropic-beta: ``ce-plugins-2026-09-01`. Learn [how to send beta headers](beta-headers.md).

List a Plugin's versions, newest first.

##### [Get Plugin Version](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/versions/retrieve)

GET/v1/organizations/plugins/{plugin_id}/versions/{version}

Requires `anthropic-beta: ``ce-plugins-2026-09-01`. Learn [how to send beta headers](beta-headers.md).

Retrieve one version of a Plugin by its ID, or the Plugin's newest version.

##### [Download Plugin Version Archive](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/versions/download)

GET/v1/organizations/plugins/{plugin_id}/versions/{version}/content

Requires `anthropic-beta: ``ce-plugins-2026-09-01`. Learn [how to send beta headers](beta-headers.md).

Download one version's `.zip` archive, exactly as stored. Downloads of Plugins from members' personal plugin marketplaces can be recorded on the Compliance API activity feed.

#### BetaOrganizationPlugins[Installation Settings](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/installation_settings)

##### [List Plugin Installation Settings](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/installation_settings/list)

GET/v1/organizations/plugins/{plugin_id}/installation_settings

Requires `anthropic-beta: ``ce-plugins-2026-09-01`. Learn [how to send beta headers](beta-headers.md).

List an organization-owned Plugin's installation settings, which say which members it is for, most recently created first.

##### [Set Plugin Installation Setting](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/installation_settings/set)

POST/v1/organizations/plugins/{plugin_id}/installation_settings/{target}

Requires `anthropic-beta: ``ce-plugins-2026-09-01`. Learn [how to send beta headers](beta-headers.md).

Set or change an organization-owned Plugin's installation setting for the whole organization or for one RBAC Group.

##### [Remove Plugin Installation Setting](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/installation_settings/remove)

DELETE/v1/organizations/plugins/{plugin_id}/installation_settings/{target}

Requires `anthropic-beta: ``ce-plugins-2026-09-01`. Learn [how to send beta headers](beta-headers.md).

Remove an organization-owned Plugin's own installation setting for the whole organization or for one RBAC Group.

#### BetaOrganizationPlugins[Shares](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/shares)

##### [List Plugin Shares](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/shares/list)

GET/v1/organizations/plugins/{plugin_id}/shares

Requires `anthropic-beta: ``ce-plugins-2026-09-01`. Learn [how to send beta headers](beta-headers.md).

List the shares the owner of a member-owned Plugin has given — to every member of the organization, to an RBAC Group, or to one member — most recently granted first.

#### BetaOrganization[Plugin Marketplaces](https://platform.claude.com/docs/en/api/http/beta/organization/plugin_marketplaces)

##### [List Plugin Marketplaces](https://platform.claude.com/docs/en/api/http/beta/organization/plugin_marketplaces/list)

GET/v1/organizations/plugin_marketplaces

Requires `anthropic-beta: ``ce-plugins-2026-09-01`. Learn [how to send beta headers](beta-headers.md).

List the plugin marketplaces Plugins live in, newest first: the organization's own and its members' personal ones.

##### [Get Plugin Marketplace](https://platform.claude.com/docs/en/api/http/beta/organization/plugin_marketplaces/retrieve)

GET/v1/organizations/plugin_marketplaces/{marketplace_id}

Requires `anthropic-beta: ``ce-plugins-2026-09-01`. Learn [how to send beta headers](beta-headers.md).

Retrieve a plugin marketplace by ID.

##### [Update Plugin Marketplace](https://platform.claude.com/docs/en/api/http/beta/organization/plugin_marketplaces/update)

POST/v1/organizations/plugin_marketplaces/{marketplace_id}

Requires `anthropic-beta: ``ce-plugins-2026-09-01`. Learn [how to send beta headers](beta-headers.md).

Set the default installation setting of one of the organization's own plugin marketplaces. Every Plugin in it without a setting of its own gets this default as its organization-wide setting, including Plugins added later.

##### [Validate Plugin Marketplace Repository](https://platform.claude.com/docs/en/api/http/beta/organization/plugin_marketplaces/validate_repository)

POST/v1/organizations/plugin_marketplaces/validate_repository

Requires `anthropic-beta: ``ce-plugins-2026-09-01`. Learn [how to send beta headers](beta-headers.md).

Check whether a plugin marketplace held in a public GitHub repository would synchronize into claude.ai, without connecting or storing it.

##### [Validate Plugin Marketplace Archive](https://platform.claude.com/docs/en/api/http/beta/organization/plugin_marketplaces/validate_archive)

POST/v1/organizations/plugin_marketplaces/validate_archive

Requires `anthropic-beta: ``ce-plugins-2026-09-01`. Learn [how to send beta headers](beta-headers.md).

Check whether a plugin marketplace, uploaded as a `.zip` of the marketplace directory, would synchronize into claude.ai, without connecting or storing it.

#### BetaOrganization[Connectors](https://platform.claude.com/docs/en/api/http/beta/organization/connectors)

##### [List Connectors](https://platform.claude.com/docs/en/api/http/beta/organization/connectors/list)

GET/v1/organizations/connectors

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](beta-headers.md).

List the organization's Connectors, the most recently added first.

##### [Get Connector](https://platform.claude.com/docs/en/api/http/beta/organization/connectors/retrieve)

GET/v1/organizations/connectors/{connector_id}

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](beta-headers.md).

Retrieve one of the organization's Connectors by ID.

#### BetaOrganizationConnectors[RBAC Roles](https://platform.claude.com/docs/en/api/http/beta/organization/connectors/rbac_roles)

##### [List Connector RBAC Roles](https://platform.claude.com/docs/en/api/http/beta/organization/connectors/rbac_roles/list)

GET/v1/organizations/connectors/{connector_id}/rbac_roles

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](beta-headers.md).

List what each of the organization's RBAC Roles grants for one Connector.

#### BetaOrganization[Connector Requests](https://platform.claude.com/docs/en/api/http/beta/organization/connector_requests)

##### [List Connector Requests](https://platform.claude.com/docs/en/api/http/beta/organization/connector_requests/list)

GET/v1/organizations/connector_requests

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](beta-headers.md).

List the organization's Connector Requests, the most recently requested first.

##### [Get Connector Request](https://platform.claude.com/docs/en/api/http/beta/organization/connector_requests/retrieve)

GET/v1/organizations/connector_requests/{directory_connector_id}

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](beta-headers.md).

Retrieve the organization's Connector Request for one directory connector.

##### [Approve Connector Request](https://platform.claude.com/docs/en/api/http/beta/organization/connector_requests/approve)

POST/v1/organizations/connector_requests/{directory_connector_id}/approve

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](beta-headers.md).

Approve the organization's Connector Request for one directory connector: enable the connector for the organization and approve every member waiting on it.

##### [Deny Connector Request](https://platform.claude.com/docs/en/api/http/beta/organization/connector_requests/deny)

POST/v1/organizations/connector_requests/{directory_connector_id}/deny

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](beta-headers.md).

Deny the organization's Connector Request for one directory connector: every member waiting on it is denied, and with `block` the connector is also blocked, so that members can no longer ask for it.

#### BetaOrganizationConnector Requests[Requesters](https://platform.claude.com/docs/en/api/http/beta/organization/connector_requests/requesters)

##### [List Connector Request Requesters](https://platform.claude.com/docs/en/api/http/beta/organization/connector_requests/requesters/list)

GET/v1/organizations/connector_requests/{directory_connector_id}/requesters

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](beta-headers.md).

List the members who asked for one directory connector, one entry per request, newest first.

#### BetaOrganization[Connector Request Blocks](https://platform.claude.com/docs/en/api/http/beta/organization/connector_request_blocks)

##### [List Connector Request Blocks](https://platform.claude.com/docs/en/api/http/beta/organization/connector_request_blocks/list)

GET/v1/organizations/connector_request_blocks

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](beta-headers.md).

List the organization's Connector Request Blocks, the most recently set first.

##### [Get Connector Request Block](https://platform.claude.com/docs/en/api/http/beta/organization/connector_request_blocks/retrieve)

GET/v1/organizations/connector_request_blocks/{directory_connector_id}

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](beta-headers.md).

Retrieve the organization's Connector Request Block for one directory connector.

##### [Set Connector Request Block](https://platform.claude.com/docs/en/api/http/beta/organization/connector_request_blocks/set)

POST/v1/organizations/connector_request_blocks/{directory_connector_id}

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](beta-headers.md).

Block one directory connector for the organization, whether or not any member asked for it.

##### [Delete Connector Request Block](https://platform.claude.com/docs/en/api/http/beta/organization/connector_request_blocks/delete)

DELETE/v1/organizations/connector_request_blocks/{directory_connector_id}

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](beta-headers.md).

Remove the organization's Connector Request Block for one directory connector, so that members can ask for the connector again.

#### BetaOrganization[Telemetry Destinations](https://platform.claude.com/docs/en/api/http/beta/organization/telemetry_destinations)

##### [Create a Telemetry Destination](https://platform.claude.com/docs/en/api/http/beta/organization/telemetry_destinations/create)

POST/v1/organizations/telemetry_destinations

Requires `anthropic-beta: ``telemetry-destinations-2026-08-11`. Learn [how to send beta headers](beta-headers.md).

Register an OpenTelemetry destination for the organization.

##### [List Telemetry Destinations](https://platform.claude.com/docs/en/api/http/beta/organization/telemetry_destinations/list)

GET/v1/organizations/telemetry_destinations

Requires `anthropic-beta: ``telemetry-destinations-2026-08-11`. Learn [how to send beta headers](beta-headers.md).

List the organization's destinations, newest first, optionally only those that cover given workspaces.

##### [Retrieve a Telemetry Destination](https://platform.claude.com/docs/en/api/http/beta/organization/telemetry_destinations/retrieve)

GET/v1/organizations/telemetry_destinations/{destination_id}

Requires `anthropic-beta: ``telemetry-destinations-2026-08-11`. Learn [how to send beta headers](beta-headers.md).

Read a destination's configuration, state, and most recent delivery results.

##### [Update a Telemetry Destination](https://platform.claude.com/docs/en/api/http/beta/organization/telemetry_destinations/update)

POST/v1/organizations/telemetry_destinations/{destination_id}

Requires `anthropic-beta: ``telemetry-destinations-2026-08-11`. Learn [how to send beta headers](beta-headers.md).

Change a telemetry destination's settings, its state, or which workspaces it covers.

##### [Delete a Telemetry Destination](https://platform.claude.com/docs/en/api/http/beta/organization/telemetry_destinations/delete)

DELETE/v1/organizations/telemetry_destinations/{destination_id}

Requires `anthropic-beta: ``telemetry-destinations-2026-08-11`. Learn [how to send beta headers](beta-headers.md).

Delete a destination and its workspace list.

##### [Test a Telemetry Destination](https://platform.claude.com/docs/en/api/http/beta/organization/telemetry_destinations/test)

POST/v1/organizations/telemetry_destinations/{destination_id}/test

Requires `anthropic-beta: ``telemetry-destinations-2026-08-11`. Learn [how to send beta headers](beta-headers.md).

Send one test span, named `anthropic.test`, to the destination with its registered headers, once and without retries, and report the destination's answer. The response is 200 whether or not the destination answered with a 2xx status: its `result` has the type `success`, or the type `failure` and the reason in `error`. The destination's configuration, `state` and `delivery_health` do not change. A disabled destination can be tested too. Wait 10 seconds between tests of one destination; a request that comes sooner may be answered with status 429.

#### BetaOrganizationTelemetry Destinations[Workspaces](https://platform.claude.com/docs/en/api/http/beta/organization/telemetry_destinations/workspaces)

##### [List Telemetry Destination Workspaces](https://platform.claude.com/docs/en/api/http/beta/organization/telemetry_destinations/workspaces/list)

GET/v1/organizations/telemetry_destinations/{destination_id}/workspaces

Requires `anthropic-beta: ``telemetry-destinations-2026-08-11`. Learn [how to send beta headers](beta-headers.md).

List the workspaces on a destination's workspace list, newest entry first.

##### [Add a Telemetry Destination Workspace](https://platform.claude.com/docs/en/api/http/beta/organization/telemetry_destinations/workspaces/add)

POST/v1/organizations/telemetry_destinations/{destination_id}/workspaces/{workspace_id}

Requires `anthropic-beta: ``telemetry-destinations-2026-08-11`. Learn [how to send beta headers](beta-headers.md).

Add one workspace to a destination's workspace list.

##### [Remove a Telemetry Destination Workspace](https://platform.claude.com/docs/en/api/http/beta/organization/telemetry_destinations/workspaces/remove)

DELETE/v1/organizations/telemetry_destinations/{destination_id}/workspaces/{workspace_id}

Requires `anthropic-beta: ``telemetry-destinations-2026-08-11`. Learn [how to send beta headers](beta-headers.md).

Remove one workspace from a destination's workspace list.

#### BetaOrganization[Webhooks](https://platform.claude.com/docs/en/api/http/beta/organization/webhooks)

##### [Create Organization Webhook Endpoint](https://platform.claude.com/docs/en/api/http/beta/organization/webhooks/create)

POST/v1/organizations/webhooks

Requires `anthropic-beta: ``webhooks-2026-10-07`. Learn [how to send beta headers](beta-headers.md).

Create an organization webhook endpoint.

##### [List Organization Webhook Endpoints](https://platform.claude.com/docs/en/api/http/beta/organization/webhooks/list)

GET/v1/organizations/webhooks

Requires `anthropic-beta: ``webhooks-2026-10-07`. Learn [how to send beta headers](beta-headers.md).

List the organization's webhook endpoints.

##### [Get Organization Webhook Endpoint](https://platform.claude.com/docs/en/api/http/beta/organization/webhooks/retrieve)

GET/v1/organizations/webhooks/{webhook_endpoint_id}

Requires `anthropic-beta: ``webhooks-2026-10-07`. Learn [how to send beta headers](beta-headers.md).

Retrieve an organization webhook endpoint by ID.

##### [Update Organization Webhook Endpoint](https://platform.claude.com/docs/en/api/http/beta/organization/webhooks/update)

POST/v1/organizations/webhooks/{webhook_endpoint_id}

Requires `anthropic-beta: ``webhooks-2026-10-07`. Learn [how to send beta headers](beta-headers.md).

Update an organization webhook endpoint. Only the fields you send are changed.

##### [Delete Organization Webhook Endpoint](https://platform.claude.com/docs/en/api/http/beta/organization/webhooks/delete)

DELETE/v1/organizations/webhooks/{webhook_endpoint_id}

Requires `anthropic-beta: ``webhooks-2026-10-07`. Learn [how to send beta headers](beta-headers.md).

Delete an organization webhook endpoint.

##### [Regenerate Organization Webhook Endpoint Signing Secret](https://platform.claude.com/docs/en/api/http/beta/organization/webhooks/regenerate_signing_secret)

POST/v1/organizations/webhooks/{webhook_endpoint_id}/regenerate_signing_secret

Requires `anthropic-beta: ``webhooks-2026-10-07`. Learn [how to send beta headers](beta-headers.md).

Replace an organization webhook endpoint's signing secret. The old secret stops working immediately. The new secret is returned only in this response.

#### BetaOrganizationApps[Project Tag Keys](https://platform.claude.com/docs/en/api/http/beta/organization/apps/project_tag_keys)

##### [List Project Tag Keys](https://platform.claude.com/docs/en/api/http/beta/organization/apps/project_tag_keys/list)

GET/v1/organizations/apps/project_tag_keys

Requires `anthropic-beta: ``ce-project-tags-2026-10-09`. Learn [how to send beta headers](beta-headers.md).

List the organization's tag keys, newest first.

##### [Get Project Tag Key](https://platform.claude.com/docs/en/api/http/beta/organization/apps/project_tag_keys/retrieve)

GET/v1/organizations/apps/project_tag_keys/{project_tag_key_id}

Requires `anthropic-beta: ``ce-project-tags-2026-10-09`. Learn [how to send beta headers](beta-headers.md).

Retrieve a tag key, archived or not.

#### BetaOrganizationAppsProject Tag Keys[Values](https://platform.claude.com/docs/en/api/http/beta/organization/apps/project_tag_keys/values)

##### [List Project Tag Values](https://platform.claude.com/docs/en/api/http/beta/organization/apps/project_tag_keys/values/list)

GET/v1/organizations/apps/project_tag_keys/{project_tag_key_id}/values

Requires `anthropic-beta: ``ce-project-tags-2026-10-09`. Learn [how to send beta headers](beta-headers.md).

List the values on a tag key's list, ordered by their lower-case form.

##### [Add Project Tag Value](https://platform.claude.com/docs/en/api/http/beta/organization/apps/project_tag_keys/values/create)

POST/v1/organizations/apps/project_tag_keys/{project_tag_key_id}/values

Requires `anthropic-beta: ``ce-project-tags-2026-10-09`. Learn [how to send beta headers](beta-headers.md).

Add a value to a tag key's list. A value that's already on the list is returned unchanged. If it's archived, it stays archived, so check `archived_at` in the response.

#### BetaOrganizationAppsProjects[Tags](https://platform.claude.com/docs/en/api/http/beta/organization/apps/projects/tags)

##### [Get Project Tags](https://platform.claude.com/docs/en/api/http/beta/organization/apps/projects/tags/retrieve)

GET/v1/organizations/apps/projects/{claude_project_id}/tags

Requires `anthropic-beta: ``ce-project-tags-2026-10-09`. Learn [how to send beta headers](beta-headers.md).

Retrieve a project's tags.

##### [Update Project Tags](https://platform.claude.com/docs/en/api/http/beta/organization/apps/projects/tags/update)

POST/v1/organizations/apps/projects/{claude_project_id}/tags

Requires `anthropic-beta: ``ce-project-tags-2026-10-09`. Learn [how to send beta headers](beta-headers.md).

Set or remove a project's tags, merging the changes into the tags it has. Values for keys you don't name are kept.

#### BetaOrganizationClaude CodeManaged Settings[Configuration](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/configuration)

##### [Get Claude Code Managed Settings Configuration](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/configuration/retrieve)

GET/v1/organizations/claude_code/managed_settings/configuration

Requires `anthropic-beta: ``ce-claude-code-managed-settings-2026-10-06`. Learn [how to send beta headers](beta-headers.md).

Retrieve the organization's Claude Code managed settings mode and RBAC Group order.

##### [Update Claude Code Managed Settings Configuration](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/configuration/update)

POST/v1/organizations/claude_code/managed_settings/configuration

Requires `anthropic-beta: ``ce-claude-code-managed-settings-2026-10-06`. Learn [how to send beta headers](beta-headers.md).

Change the organization's Claude Code managed settings mode, the RBAC Group order, or both, in one atomic write.

#### BetaOrganizationClaude CodeManaged Settings[RBAC Groups](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/rbac_groups)

##### [List RBAC Group Claude Code Managed Settings](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/rbac_groups/list)

GET/v1/organizations/claude_code/managed_settings/rbac_groups

Requires `anthropic-beta: ``ce-claude-code-managed-settings-2026-10-06`. Learn [how to send beta headers](beta-headers.md).

List the RBAC Groups that have Claude Code managed settings, highest precedence first.

##### [Get RBAC Group Claude Code Managed Settings](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/rbac_groups/retrieve)

GET/v1/organizations/claude_code/managed_settings/rbac_groups/{rbac_group_id}

Requires `anthropic-beta: ``ce-claude-code-managed-settings-2026-10-06`. Learn [how to send beta headers](beta-headers.md).

Retrieve an RBAC Group's Claude Code managed settings.

##### [Set RBAC Group Claude Code Managed Settings](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/rbac_groups/set)

POST/v1/organizations/claude_code/managed_settings/rbac_groups/{rbac_group_id}

Requires `anthropic-beta: ``ce-claude-code-managed-settings-2026-10-06`. Learn [how to send beta headers](beta-headers.md).

Create or replace an RBAC Group's Claude Code managed settings.

##### [Delete RBAC Group Claude Code Managed Settings](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/rbac_groups/delete)

DELETE/v1/organizations/claude_code/managed_settings/rbac_groups/{rbac_group_id}

Requires `anthropic-beta: ``ce-claude-code-managed-settings-2026-10-06`. Learn [how to send beta headers](beta-headers.md).

Delete an RBAC Group's Claude Code managed settings and remove the group from `rbac_group_order`.

#### BetaOrganizationClaude CodeManaged Settings[RBAC Group Default](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/rbac_group_default)

##### [Get RBAC Group Default Claude Code Managed Settings](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/rbac_group_default/retrieve)

GET/v1/organizations/claude_code/managed_settings/rbac_group_default

Requires `anthropic-beta: ``ce-claude-code-managed-settings-2026-10-06`. Learn [how to send beta headers](beta-headers.md).

Retrieve the default Claude Code managed settings, which members who belong to no RBAC Group in `rbac_group_order` receive in `rbac_groups` mode.

##### [Update RBAC Group Default Claude Code Managed Settings](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/rbac_group_default/update)

POST/v1/organizations/claude_code/managed_settings/rbac_group_default

Requires `anthropic-beta: ``ce-claude-code-managed-settings-2026-10-06`. Learn [how to send beta headers](beta-headers.md).

Set or replace the default Claude Code managed settings, or clear them with `null`.

#### BetaOrganizationClaude Tag[Slack Channels](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/slack_channels)

##### [Set Up Slack Channel](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/slack_channels/create)

POST/v1/organizations/claude_tag/slack_channels

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](beta-headers.md).

Set a Slack channel up for Claude Tag and return it with its identifier. If the channel is already set up, whether in claude.ai, by Claude's first use in it or by an earlier request, the existing channel is returned, so the request can be repeated. `settings`, when sent, is applied as an update applies it. Before a channel is set up, Claude's Slack app confirms with Slack that the channel is in the workspace, is not archived and is visible to the app; a channel that fails the confirmation returns 404. Setting the channel up and applying `settings` are two steps: when the second is refused, the response is the refusal, the channel stays set up with every setting unset, and the error's `details.slack_channel_id` holds the channel's identifier.

##### [List Slack Channels](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/slack_channels/list)

GET/v1/organizations/claude_tag/slack_channels

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](beta-headers.md).

List the set-up Slack channels of one Slack workspace, newest first by `created_at`. A channel that is not set up is not listed: Slack holds the full list of a workspace's channels. Pass `slack_channel_id` as well to look one channel up by its Slack identifiers: `data` then holds that channel, or is empty when it is not set up, and `limit` and `page` are ignored. A workspace that the organization owns only through a Slack Enterprise Grid returns 404 until it is set up. With `include_inherited=true` each channel's `settings` holds what applies in it, and the request fails with 503 rather than resolve against a settings level that could not be read. A `page` cursor resumes only a request with the same `include_inherited`.

##### [Get Slack Channel](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/slack_channels/retrieve)

GET/v1/organizations/claude_tag/slack_channels/{id}

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](beta-headers.md).

Get one Slack channel and its settings. By default `settings` holds what the channel itself stores: a setting that is null there is not set on the channel and is inherited. With `include_inherited=true`, `settings` holds what applies in the channel once the settings levels above it are taken into account, and the request fails with 503 rather than resolve against a settings level that could not be read. Either way `sources` names the settings level each value comes from, so a caller tells the channel's own value from an inherited one by its source, not by whether it is null.

##### [Update Slack Channel](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/slack_channels/update)

POST/v1/organizations/claude_tag/slack_channels/{id}

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](beta-headers.md).

Change the settings a Slack channel stores. The update is partial: a setting left out is unchanged, and a setting sent as null is cleared, so the channel inherits it. If any value is refused, no setting in the request is stored. A group direct message takes no settings and returns 400.

##### [Remove Slack Channel](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/slack_channels/delete)

DELETE/v1/organizations/claude_tag/slack_channels/{id}

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](beta-headers.md).

Remove a Slack channel from Claude Tag. This deletes the channel's stored settings and its Bundle Targets at once, and then, in the background, the channel's sessions and their transcripts, its memory, its routines and the artifacts published from it. None of it can be restored. The channel in Slack and its messages are unchanged. The request is refused with 400 and `error.details.error_code` `slack_channel_enabled` while `enabled` resolves to `true` for the channel, as a read with `include_inherited=true` returns it: set `enabled` to `false` on the channel first. This guards against removing a channel in use by mistake; it is not a way to keep Claude out, because the removal deletes the channel's own `enabled: false` with its other settings, after which the channel inherits again and Claude's next use of it can set it up anew with a new identifier. The identifier returns 404 as soon as the request returns, so a repeated removal returns 404. A group direct message returns 400, and so does a channel that holds configuration this API does not manage.

#### BetaOrganizationClaude Tag[Slack Workspaces](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/slack_workspaces)

##### [List Slack Workspaces](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/slack_workspaces/list)

GET/v1/organizations/claude_tag/slack_workspaces

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](beta-headers.md).

List the set-up Slack workspaces the organization owns, newest first by `created_at`. Pass `slack_workspace_id` to look one workspace up by its Slack identifier: `data` then holds that workspace, or is empty when it is not set up. A workspace of a Slack Enterprise Grid the organization has connected returns 404 until it is set up. With `include_inherited=true` each workspace's `settings` holds what applies in it, and the request fails with 503 rather than resolve against a settings level that could not be read. A `page` cursor resumes only a request with the same `include_inherited`.

##### [Get Slack Workspace](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/slack_workspaces/retrieve)

GET/v1/organizations/claude_tag/slack_workspaces/{id}

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](beta-headers.md).

Get one Slack workspace and its settings. By default `settings` holds what the workspace itself stores: a setting that is null there is not set on the workspace and is inherited. With `include_inherited=true`, `settings` holds what applies in the workspace once the organization's Slack defaults are taken into account, and the request fails with 503 rather than resolve against a settings level that could not be read. Either way `sources` names the settings level each value comes from.

##### [Update Slack Workspace](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/slack_workspaces/update)

POST/v1/organizations/claude_tag/slack_workspaces/{id}

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](beta-headers.md).

Change the settings a Slack workspace stores. The update is partial: a setting left out is unchanged, and a setting sent as null is cleared, so the workspace inherits it. If any value is refused, no setting in the request is stored.

#### BetaOrganizationClaude Tag[Bundles](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/bundles)

##### [List Bundles](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/bundles/list)

GET/v1/organizations/claude_tag/bundles

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](beta-headers.md).

List the organization's Bundles, newest first by `created_at`. A Bundle that Claude Tag manages for itself is not listed.

##### [Get Bundle](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/bundles/retrieve)

GET/v1/organizations/claude_tag/bundles/{bundle_id}

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](beta-headers.md).

Get one Bundle. What the Bundle grants is not returned. Get Bundle Plugins and Get Bundle Repositories return its Plugins and repositories.

##### [Update Bundle](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/bundles/update)

POST/v1/organizations/claude_tag/bundles/{bundle_id}

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](beta-headers.md).

Change a Bundle's instructions. The update is partial: a field left out is unchanged, and `instructions` sent as null or as an empty string clears them. The later of two updates wins. Sessions that start after the change use the new instructions; sessions already running keep the ones they started with. Some Bundles are managed in claude.ai, and an update of one returns 400.

#### BetaOrganizationClaude TagBundles[Plugins](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/bundles/plugins)

##### [Get Bundle Plugins](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/bundles/plugins/retrieve)

GET/v1/organizations/claude_tag/bundles/{bundle_id}/plugins

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](beta-headers.md).

Get the identifiers of the Plugins a Bundle holds.

##### [Update Bundle Plugins](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/bundles/plugins/update)

POST/v1/organizations/claude_tag/bundles/{bundle_id}/plugins

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](beta-headers.md).

Replace the Plugins a Bundle holds. `plugin_ids` replaces the whole list, null or an empty list clears it, and leaving it out changes nothing. Each Plugin the update adds must be available to the organization; one the Bundle already holds can always be kept. The later of two updates wins. Some Bundles are managed in claude.ai, and an update of one returns 400.

#### BetaOrganizationClaude TagBundles[Repositories](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/bundles/repositories)

##### [Get Bundle Repositories](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/bundles/repositories/retrieve)

GET/v1/organizations/claude_tag/bundles/{bundle_id}/repositories

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](beta-headers.md).

Get the GitHub repositories a Bundle grants Claude read and write access to, by their current names. Read-only access, access to a personal account's repositories, and access that Claude's GitHub App cannot use now are not returned.

##### [Update Bundle Repositories](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/bundles/repositories/update)

POST/v1/organizations/claude_tag/bundles/{bundle_id}/repositories

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](beta-headers.md).

Replace the GitHub repositories a Bundle grants Claude read and write access to. `repositories` left out changes nothing, and null or an empty list clears them. An entry the Bundle does not hold must be available to the organization. Access that a read does not return is left as it is, except that adding `owner/*` removes access to a repository that Claude's GitHub App no longer reaches in that GitHub organization. The later of two updates wins. Some Bundles are managed in claude.ai, and an update of one returns 400.

#### BetaOrganizationClaude TagBundles[Targets](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/bundles/targets)

##### [List Bundle Targets](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/bundles/targets/list)

GET/v1/organizations/claude_tag/bundles/{bundle_id}/targets

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](beta-headers.md).

List the Slack channels and Slack workspaces a Bundle is attached to, newest first by `created_at`. Only channels and workspaces the organization owns are listed; a Bundle that is attached to anything else has no Bundle Target for it.

##### [Attach Bundle](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/bundles/targets/create)

POST/v1/organizations/claude_tag/bundles/{bundle_id}/targets

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](beta-headers.md).

Attach a Bundle to a Slack channel or a Slack workspace. A Bundle attached to a workspace can be used in the workspace and in every channel in it. Attaching a Bundle to a channel or workspace it is already attached to returns the existing Bundle Target. The channel or workspace must be set up: attaching never sets a channel up. A group direct message takes no Bundle and returns 400.

##### [Get Bundle Target](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/bundles/targets/retrieve)

GET/v1/organizations/claude_tag/bundles/{bundle_id}/targets/{target_id}

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](beta-headers.md).

Get one Bundle Target. Returns 404 when `target_id` is the identifier of another Bundle's Bundle Target, or the Bundle Target was detached.

##### [Detach Bundle](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/bundles/targets/delete)

DELETE/v1/organizations/claude_tag/bundles/{bundle_id}/targets/{target_id}

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](beta-headers.md).

Detach a Bundle from a Slack channel or a Slack workspace. A repeated detach returns 404.

#### BetaBedrock[Agents](https://platform.claude.com/docs/en/api/http/beta/bedrock/agents)

To set up the client, see [Claude Managed Agents for Amazon Bedrock](../Other/managed-agents-amazon-bedrock.md).

##### [Create Agent](https://platform.claude.com/docs/en/api/http/beta/bedrock/agents/create)

POST/anthropic/v1/agents

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [List Agents](https://platform.claude.com/docs/en/api/http/beta/bedrock/agents/list)

GET/anthropic/v1/agents

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Get Agent](https://platform.claude.com/docs/en/api/http/beta/bedrock/agents/retrieve)

GET/anthropic/v1/agents/{agent_id}

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Update Agent](https://platform.claude.com/docs/en/api/http/beta/bedrock/agents/update)

POST/anthropic/v1/agents/{agent_id}

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Archive Agent](https://platform.claude.com/docs/en/api/http/beta/bedrock/agents/archive)

POST/anthropic/v1/agents/{agent_id}/archive

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

#### BetaBedrockAgents[Versions](https://platform.claude.com/docs/en/api/http/beta/bedrock/agents/versions)

##### [List Agent Versions](https://platform.claude.com/docs/en/api/http/beta/bedrock/agents/versions/list)

GET/anthropic/v1/agents/{agent_id}/versions

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

#### BetaBedrock[Sessions](https://platform.claude.com/docs/en/api/http/beta/bedrock/sessions)

To set up the client, see [Claude Managed Agents for Amazon Bedrock](../Other/managed-agents-amazon-bedrock.md).

##### [Create Session](https://platform.claude.com/docs/en/api/http/beta/bedrock/sessions/create)

POST/anthropic/v1/sessions

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

Creates a session. In a session that has an `s3_mount` or `s3_object` resource, `initial_events` start the sandbox, and the request does not wait for it: if the sandbox does not start, the session is still created. In such a session, `session.error` events report a failed mount or copy, or a `working_directory` that cannot be created, and can report other causes. Messages the session accepted in `initial_events` are kept if the sandbox does not start, so do not send them again. In a session with no S3 resource and no S3 skills folder, a request with `initial_events` can wait for the sandbox and fail if it does not start.

##### [List Sessions](https://platform.claude.com/docs/en/api/http/beta/bedrock/sessions/list)

GET/anthropic/v1/sessions

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Get Session](https://platform.claude.com/docs/en/api/http/beta/bedrock/sessions/retrieve)

GET/anthropic/v1/sessions/{session_id}

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Update Session](https://platform.claude.com/docs/en/api/http/beta/bedrock/sessions/update)

POST/anthropic/v1/sessions/{session_id}

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Delete Session](https://platform.claude.com/docs/en/api/http/beta/bedrock/sessions/delete)

DELETE/anthropic/v1/sessions/{session_id}

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Archive Session](https://platform.claude.com/docs/en/api/http/beta/bedrock/sessions/archive)

POST/anthropic/v1/sessions/{session_id}/archive

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

#### BetaBedrockSessions[Events](https://platform.claude.com/docs/en/api/http/beta/bedrock/sessions/events)

##### [List Events](https://platform.claude.com/docs/en/api/http/beta/bedrock/sessions/events/list)

GET/anthropic/v1/sessions/{session_id}/events

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Send Events](https://platform.claude.com/docs/en/api/http/beta/bedrock/sessions/events/send)

POST/anthropic/v1/sessions/{session_id}/events

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

Sends events to the session. Unless it holds only `user.interrupt` events, the request starts the session's sandbox if none is running. In a session that has an `s3_mount` or `s3_object` resource, the request does not wait for the sandbox: if the sandbox does not start, the request still succeeds. In such a session, `session.error` events report a failed mount or copy, or a `working_directory` that cannot be created, and can report other causes. Messages the session accepted are kept if the sandbox does not start, so do not send them again. In a session with no S3 resource and no S3 skills folder, the request can wait for the sandbox and fail if it does not start.

##### [Stream Events](https://platform.claude.com/docs/en/api/http/beta/bedrock/sessions/events/stream)

GET/anthropic/v1/sessions/{session_id}/events/stream

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

#### BetaBedrockSessions[Threads](https://platform.claude.com/docs/en/api/http/beta/bedrock/sessions/threads)

##### [List Session Threads](https://platform.claude.com/docs/en/api/http/beta/bedrock/sessions/threads/list)

GET/anthropic/v1/sessions/{session_id}/threads

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Get Session Thread](https://platform.claude.com/docs/en/api/http/beta/bedrock/sessions/threads/retrieve)

GET/anthropic/v1/sessions/{session_id}/threads/{thread_id}

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Archive Session Thread](https://platform.claude.com/docs/en/api/http/beta/bedrock/sessions/threads/archive)

POST/anthropic/v1/sessions/{session_id}/threads/{thread_id}/archive

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

#### BetaBedrockSessionsThreads[Events](https://platform.claude.com/docs/en/api/http/beta/bedrock/sessions/threads/events)

##### [List Session Thread Events](https://platform.claude.com/docs/en/api/http/beta/bedrock/sessions/threads/events/list)

GET/anthropic/v1/sessions/{session_id}/threads/{thread_id}/events

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Stream Session Thread Events](https://platform.claude.com/docs/en/api/http/beta/bedrock/sessions/threads/events/stream)

GET/anthropic/v1/sessions/{session_id}/threads/{thread_id}/stream

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

#### BetaBedrock[Memory Stores](https://platform.claude.com/docs/en/api/http/beta/bedrock/memory_stores)

To set up the client, see [Claude Managed Agents for Amazon Bedrock](../Other/managed-agents-amazon-bedrock.md).

##### [Create a Memory Store](https://platform.claude.com/docs/en/api/http/beta/bedrock/memory_stores/create)

POST/anthropic/v1/memory_stores

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [List Memory Stores](https://platform.claude.com/docs/en/api/http/beta/bedrock/memory_stores/list)

GET/anthropic/v1/memory_stores

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Retrieve a Memory Store](https://platform.claude.com/docs/en/api/http/beta/bedrock/memory_stores/retrieve)

GET/anthropic/v1/memory_stores/{memory_store_id}

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Update a Memory Store](https://platform.claude.com/docs/en/api/http/beta/bedrock/memory_stores/update)

POST/anthropic/v1/memory_stores/{memory_store_id}

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Delete a Memory Store](https://platform.claude.com/docs/en/api/http/beta/bedrock/memory_stores/delete)

DELETE/anthropic/v1/memory_stores/{memory_store_id}

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Archive a Memory Store](https://platform.claude.com/docs/en/api/http/beta/bedrock/memory_stores/archive)

POST/anthropic/v1/memory_stores/{memory_store_id}/archive

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

#### BetaBedrockMemory Stores[Memories](https://platform.claude.com/docs/en/api/http/beta/bedrock/memory_stores/memories)

##### [Create a Memory](https://platform.claude.com/docs/en/api/http/beta/bedrock/memory_stores/memories/create)

POST/anthropic/v1/memory_stores/{memory_store_id}/memories

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [List Memories](https://platform.claude.com/docs/en/api/http/beta/bedrock/memory_stores/memories/list)

GET/anthropic/v1/memory_stores/{memory_store_id}/memories

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Retrieve a Memory](https://platform.claude.com/docs/en/api/http/beta/bedrock/memory_stores/memories/retrieve)

GET/anthropic/v1/memory_stores/{memory_store_id}/memories/{memory_id}

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Update a Memory](https://platform.claude.com/docs/en/api/http/beta/bedrock/memory_stores/memories/update)

POST/anthropic/v1/memory_stores/{memory_store_id}/memories/{memory_id}

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Delete a Memory](https://platform.claude.com/docs/en/api/http/beta/bedrock/memory_stores/memories/delete)

DELETE/anthropic/v1/memory_stores/{memory_store_id}/memories/{memory_id}

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

#### BetaBedrockMemory Stores[Memory Versions](https://platform.claude.com/docs/en/api/http/beta/bedrock/memory_stores/memory_versions)

##### [List Memory Versions](https://platform.claude.com/docs/en/api/http/beta/bedrock/memory_stores/memory_versions/list)

GET/anthropic/v1/memory_stores/{memory_store_id}/memory_versions

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Retrieve a Memory Version](https://platform.claude.com/docs/en/api/http/beta/bedrock/memory_stores/memory_versions/retrieve)

GET/anthropic/v1/memory_stores/{memory_store_id}/memory_versions/{memory_version_id}

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Redact a Memory Version](https://platform.claude.com/docs/en/api/http/beta/bedrock/memory_stores/memory_versions/redact)

POST/anthropic/v1/memory_stores/{memory_store_id}/memory_versions/{memory_version_id}/redact

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).
