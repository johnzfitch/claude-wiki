---
title: "Beta"
source_url: https://platform.claude.com/docs/en/api/beta
description: "Agents, Bedrock, Compliance, Deployment Runs, Deployments, Dreams, Environments, Files, Memory Stores, Messages, Models, Organization, Sessions, Skills, Tunnels, User Profiles, Vaults, Webhooks"
updated: 2026-12-14
---

# Beta

## Domain types

### Anthropic Beta

- `AnthropicBeta = string or "computer-use-2024-10-22" or "computer-use-2025-01-24" or "output-128k-2025-02-19" or 54 more`

  Beta names you can send in the `anthropic-beta` header.

  See [Beta headers](beta-headers.md) for how to send them and where to find the name a feature needs.

  - `string`
  - `"computer-use-2024-10-22"`
  - `"computer-use-2025-01-24"`
  - `"output-128k-2025-02-19"`
  - `"mcp-client-2025-04-04"`
  - `"mcp-client-2025-11-20"`
  - `"dev-full-thinking-2025-05-14"`
  - `"interleaved-thinking-2025-05-14"`
  - `"code-execution-2025-05-22"`
  - `"context-1m-2025-08-07"`
  - `"context-management-2025-06-27"`
  - `"model-context-window-exceeded-2025-08-26"`
  - `"fast-mode-2026-02-01"`
  - `"output-300k-2026-03-24"`
  - `"user-profiles-2026-03-24"`
  - `"user-profiles-2026-08-18"`
  - `"user-profiles-2026-09-04"`
  - `"advisor-tool-2026-03-01"`
  - `"managed-agents-2026-04-01"`
  - `"dreaming-2026-04-21"`
  - `"thinking-token-count-2026-05-13"`
  - `"server-side-fallback-2026-06-01"`
  - `"server-side-fallback-2026-07-01"`
  - `"fallback-credit-2026-06-01"`
  - `"fallback-credit-2026-07-01"`
  - `"agent-memory-2026-07-22"`
  - `"mid-conversation-tool-changes-2026-07-01"`
  - `"compact-2026-01-12"`
  - `"computer-use-2025-11-24"`
  - `"mcp-tunnels-2026-06-22"`
  - `"structured-outputs-2025-11-13"`
  - `"task-budgets-2026-03-13"`
  - `"thinking-display-updates-2026-08-18"`
  - `"mid-conversation-output-config-2026-07-01"`
  - `"thinking-binding-controls-2026-08-01"`
  - `"mid-conversation-system-clear-at-2026-08-21"`
  - `"compact-2026-09-04"`
  - `"inline-tools-2026-09-15"`
  - `"mcp-client-2026-09-15"`
  - `"ce-plugins-2026-09-01"`
  - `"spend-limit-reads-2026-09-26"`
  - `"telemetry-destinations-2026-08-11"`
  - `"webhooks-2026-10-07"`
  - `"admin-user-sign-out-2026-10-08"`
  - `"message-threads-2026-08-12"`
  - `"analytics-usage-cost-2026-08-24"`
  - `"experimental-claude-tag-2026-10-21"`
  - `"admin-ip-allowlist-2026-10-22"`
  - `"ce-claude-code-managed-settings-2026-10-06"`
  - `"ce-connectors-2026-09-16"`
  - `"ce-project-tags-2026-10-09"`
  - `"efs-2026-10-01"`
  - `"google-managed-data-controls-2026-09-01"`
  - `"mcp-client-2026-11-21"`
  - `"platform-efs-attestation-2026-11-05"`
  - `"resumption-2026-10-08"`
  - `"thinking-display-titles-2026-12-01"`
  - `"user-profiles-billing-2026-10-01"`

### Beta API Error Object

- `BetaAPIErrorObject object`
  - `type: "api_error"`

    The broad category of the error.

    default: api_error

  - `message: string`

    A human-readable explanation of the error. Its wording can change, so don't match on it.

    default: Internal server error

### Beta Authentication Error Object

- `BetaAuthenticationErrorObject object`
  - `type: "authentication_error"`

    The broad category of the error.

    default: authentication_error

  - `message: string`

    A human-readable explanation of the error. Its wording can change, so don't match on it.

    default: Authentication error

### Beta Billing Error Object

- `BetaBillingErrorObject object`
  - `type: "billing_error"`

    The broad category of the error.

    default: billing_error

  - `message: string`

    A human-readable explanation of the error. Its wording can change, so don't match on it.

    default: Billing error

### Beta CMEK Not Ruled Out Error Details

- `BetaCMEKNotRuledOutErrorDetails object`
  - `error_code: "cmek_not_ruled_out"`

### Beta CMEK Operation Unsupported Error Details

- `BetaCMEKOperationUnsupportedErrorDetails object`
  - `error_code: "cmek_operation_unsupported"`

### Beta Credential Already Exists Error Details

- `BetaCredentialAlreadyExistsErrorDetails object`
  - `credential_id: string`

    That credential's identifier, starting with `apc_`.

  - `error_code: "credential_already_exists"`

### Beta Credential Auth Required Error Details

- `BetaCredentialAuthRequiredErrorDetails object`
  - `error_code: "credential_auth_required"`

### Beta Credential Host In Use Error Details

- `BetaCredentialHostInUseErrorDetails object`
  - `credential_id: string`

    That credential's identifier, starting with `apc_`.

  - `error_code: "credential_host_in_use"`

### Beta Credential Host Not Allowed Error Details

- `BetaCredentialHostNotAllowedErrorDetails object`
  - `error_code: "credential_host_not_allowed"`

### Beta Credential Host Restricted Error Details

- `BetaCredentialHostRestrictedErrorDetails object`
  - `error_code: "credential_host_restricted"`

### Beta Credential Limit Exceeded Error Details

- `BetaCredentialLimitExceededErrorDetails object`
  - `error_code: "credential_limit_exceeded"`

### Beta Credential Read Only Error Details

- `BetaCredentialReadOnlyErrorDetails object`
  - `error_code: "credential_read_only"`

### Beta Currency

- `BetaCurrency = "USD"`

### Beta Error Object

- `BetaErrorObject = BetaInvalidRequestErrorObject or BetaAuthenticationErrorObject or BetaBillingErrorObject or 6 more`
  - `BetaInvalidRequestErrorObject object`
    - `type: "invalid_request_error"`

      The broad category of the error.

      default: invalid_request_error

    - `message: string`

      A human-readable explanation of the error. Its wording can change, so don't match on it.

      default: Invalid request

  - `BetaAuthenticationErrorObject object`, described above
  - `BetaBillingErrorObject object`, described above
  - `BetaPermissionErrorObject object`
    - `type: "permission_error"`

      The broad category of the error.

      default: permission_error

    - `message: string`

      A human-readable explanation of the error. Its wording can change, so don't match on it.

      default: Permission denied

  - `BetaNotFoundErrorObject object`
    - `type: "not_found_error"`

      The broad category of the error.

      default: not_found_error

    - `message: string`

      A human-readable explanation of the error. Its wording can change, so don't match on it.

      default: Not found

  - `BetaRateLimitErrorObject object`
    - `type: "rate_limit_error"`

      The broad category of the error.

      default: rate_limit_error

    - `message: string`

      A human-readable explanation of the error. Its wording can change, so don't match on it.

      default: Rate limited

  - `BetaGatewayTimeoutErrorObject object`
    - `type: "timeout_error"`

      The broad category of the error.

      default: timeout_error

    - `message: string`

      A human-readable explanation of the error. Its wording can change, so don't match on it.

      default: Request timeout

  - `BetaAPIErrorObject object`, described above
  - `BetaOverloadedErrorObject object`
    - `type: "overloaded_error"`

      The broad category of the error.

      default: overloaded_error

    - `message: string`

      A human-readable explanation of the error. Its wording can change, so don't match on it.

      default: Overloaded

### Beta Error Response

- `BetaErrorResponse object`
  - `type: "error"`

    default: error

  - `error: BetaErrorObject`
    - `BetaInvalidRequestErrorObject object`, described above
    - `BetaAuthenticationErrorObject object`, described above
    - `BetaBillingErrorObject object`, described above
    - `BetaPermissionErrorObject object`, described above
    - `BetaNotFoundErrorObject object`, described above
    - `BetaRateLimitErrorObject object`, described above
    - `BetaGatewayTimeoutErrorObject object`, described above
    - `BetaAPIErrorObject object`, described above
    - `BetaOverloadedErrorObject object`, described above
  - `request_id: string or null`

### Beta External Key Not Found Error Details

- `BetaExternalKeyNotFoundErrorDetails object`
  - `error_code: "external_key_not_found"`

### Beta External Key Provider Mismatch Error Details

- `BetaExternalKeyProviderMismatchErrorDetails object`
  - `error_code: "external_key_provider_mismatch"`

### Beta Gateway Timeout Error Object

- `BetaGatewayTimeoutErrorObject object`, described above

### Beta GCP Project Controlled By Another Organization Error Details

- `BetaGCPProjectControlledByAnotherOrganizationErrorDetails object`
  - `error_code: "gcp_project_controlled_by_another_organization"`

### Beta GCP Project Not Verified Error Details

- `BetaGCPProjectNotVerifiedErrorDetails object`
  - `error_code: "gcp_project_not_verified"`

### Beta Invalid Request Error Object

- `BetaInvalidRequestErrorObject object`, described above

### Beta IP Not In Allowed Range Error Details

- `BetaIPNotInAllowedRangeErrorDetails object`
  - `error_code: "ip_not_in_allowed_range"`

### Beta MCP Server Name Invalid Error Details

- `BetaMCPServerNameInvalidErrorDetails object`
  - `error_code: "mcp_server_name_invalid"`

### Beta Monetary Amount

- `BetaMonetaryAmount object`

  A monetary amount in a specific currency.

  - `amount: string`

    Amount in minor units of the currency, as an integer decimal string with no leading zeros: "2500" is $25.00 and "50" is fifty cents. A string rather than a number so no float rounding is ever applied.

    maxLength: 19, pattern: `^(0|[1-9]\d*)$`

  - `currency: BetaCurrency`

    Uppercase ISO-4217 currency code. `USD` is the only currency currently supported; the accepted set is closed and grows only when a new currency is priced.

### Beta Not Found Error Object

- `BetaNotFoundErrorObject object`, described above

### Beta Organization MCP Servers Disabled Error Details

- `BetaOrganizationMCPServersDisabledErrorDetails object`
  - `error_code: "organization_mcp_servers_disabled"`

### Beta Organization Not Enrolled In Beta Error Details

- `BetaOrganizationNotEnrolledInBetaErrorDetails object`
  - `error_code: "organization_not_enrolled_in_beta"`

### Beta Overloaded Error Object

- `BetaOverloadedErrorObject object`, described above

### Beta Permission Error Object

- `BetaPermissionErrorObject object`, described above

### Beta Rate Limit Error Object

- `BetaRateLimitErrorObject object`, described above

### Beta Region Not Supported Error Details

- `BetaRegionNotSupportedErrorDetails object`
  - `error_code: "region_not_supported"`

### Beta Remote Sessions Not Enabled Error Details

- `BetaRemoteSessionsNotEnabledErrorDetails object`
  - `error_code: "remote_sessions_not_enabled"`

### Beta Request Body Timeout Error Details

- `BetaRequestBodyTimeoutErrorDetails object`
  - `error_code: "request_body_timeout"`

### Beta Storage In Use Error Details

- `BetaStorageInUseErrorDetails object`
  - `error_code: "storage_in_use"`

## Errors

### cmek_not_ruled_out

HTTP status 400

- `error_code: "cmek_not_ruled_out"`

  The request is not supported for an organization that may use customer-managed encryption keys.

  - `details: BetaCMEKNotRuledOutErrorDetails`
    - `error_code: "cmek_not_ruled_out"`

### cmek_operation_unsupported

HTTP status 400

- `error_code: "cmek_operation_unsupported"`

  The request is not supported for an organization that uses customer-managed encryption keys.

  - `details: BetaCMEKOperationUnsupportedErrorDetails`
    - `error_code: "cmek_operation_unsupported"`

### credential_auth_required

HTTP status 400

- `error_code: "credential_auth_required"`

  The update lets the credential match a request that it did not match before, or changes a setting in `auth`, and leaves the secret out.

  - `details: BetaCredentialAuthRequiredErrorDetails`
    - `error_code: "credential_auth_required"`

### credential_host_not_allowed

HTTP status 400

- `error_code: "credential_host_not_allowed"`

  The request includes a host that no credential may reach.

  - `details: BetaCredentialHostNotAllowedErrorDetails`
    - `error_code: "credential_host_not_allowed"`

### credential_host_restricted

HTTP status 400

- `error_code: "credential_host_restricted"`

  The organization has a network rule that blocks requests to a host in the request or requires approval for them.

  - `details: BetaCredentialHostRestrictedErrorDetails`
    - `error_code: "credential_host_restricted"`

### credential_limit_exceeded

HTTP status 400

- `error_code: "credential_limit_exceeded"`

  The Bundle holds as many credentials as it can. Only a create returns this.

  - `details: BetaCredentialLimitExceededErrorDetails`
    - `error_code: "credential_limit_exceeded"`

### credential_read_only

HTTP status 400

- `error_code: "credential_read_only"`

  The credential is read-only: it is changed in claude.ai.

  - `details: BetaCredentialReadOnlyErrorDetails`
    - `error_code: "credential_read_only"`

### external_key_not_found

HTTP status 400

- `error_code: "external_key_not_found"`

  The organization has no active External Key with this ID. The message names the field.

  - `details: BetaExternalKeyNotFoundErrorDetails`
    - `error_code: "external_key_not_found"`

### external_key_provider_mismatch

HTTP status 400

- `error_code: "external_key_provider_mismatch"`

  The External Key is held by a key management service that this endpoint does not take. The message names the field and the service it takes.

  - `details: BetaExternalKeyProviderMismatchErrorDetails`
    - `error_code: "external_key_provider_mismatch"`

### gcp_project_not_verified

HTTP status 400

- `error_code: "gcp_project_not_verified"`

  The organization has not proved that it owns the Google Cloud project that holds the key or bucket. The message names the field.

  - `details: BetaGCPProjectNotVerifiedErrorDetails`
    - `error_code: "gcp_project_not_verified"`

### mcp_server_name_invalid

HTTP status 400

- `error_code: "mcp_server_name_invalid"`

  The model does not accept the name of an MCP server that the request names, in `mcp_servers` or in an `mcp_tool_use` block. Rename the server everywhere the request names it, then retry.

  - `details: BetaMCPServerNameInvalidErrorDetails`
    - `error_code: "mcp_server_name_invalid"`

### organization_not_enrolled_in_beta

HTTP status 400

- `error_code: "organization_not_enrolled_in_beta"`

  The beta that the endpoint requires is not enabled for the organization. The message names the beta value.

  - `details: BetaOrganizationNotEnrolledInBetaErrorDetails`
    - `error_code: "organization_not_enrolled_in_beta"`

### region_not_supported

HTTP status 400

- `error_code: "region_not_supported"`

  The request names a region code that the control does not take from this organization. The message names the field.

  - `details: BetaRegionNotSupportedErrorDetails`
    - `error_code: "region_not_supported"`

### request_body_timeout

HTTP status 400

- `error_code: "request_body_timeout"`

  The request body did not finish arriving in time, so nothing was done. Send a smaller body, or send it over a faster connection.

  - `details: BetaRequestBodyTimeoutErrorDetails`
    - `error_code: "request_body_timeout"`

### ip_not_in_allowed_range

HTTP status 403

- `error_code: "ip_not_in_allowed_range"`

  The organization's IP allowlist is enforced, and the request came from an address outside it or from an unknown address.

  - `details: BetaIPNotInAllowedRangeErrorDetails`
    - `error_code: "ip_not_in_allowed_range"`

### organization_mcp_servers_disabled

HTTP status 403

- `error_code: "organization_mcp_servers_disabled"`

  An admin of the organization has turned off MCP servers in the Console, so the request cannot use `mcp_servers`.

  - `details: BetaOrganizationMCPServersDisabledErrorDetails`
    - `error_code: "organization_mcp_servers_disabled"`

### remote_sessions_not_enabled

HTTP status 403

- `error_code: "remote_sessions_not_enabled"`

  Remote sessions are not enabled for the organization.

  - `details: BetaRemoteSessionsNotEnabledErrorDetails`
    - `error_code: "remote_sessions_not_enabled"`

### credential_already_exists

HTTP status 409

- `error_code: "credential_already_exists"`

  Another credential of the Bundle has the same `allowed_hosts` and `path_prefixes`.

  - `details: BetaCredentialAlreadyExistsErrorDetails`
    - `credential_id: string`

      That credential's identifier, starting with `apc_`.

    - `error_code: "credential_already_exists"`

### credential_host_in_use

HTTP status 409

- `error_code: "credential_host_in_use"`

  `allowed_hosts` covers a host that a read-only credential of the Bundle also covers.

  - `details: BetaCredentialHostInUseErrorDetails`
    - `credential_id: string`

      That credential's identifier, starting with `apc_`.

    - `error_code: "credential_host_in_use"`

### gcp_project_controlled_by_another_organization

HTTP status 409

- `error_code: "gcp_project_controlled_by_another_organization"`

  Another organization has data controls turned on for this Google Cloud project, or turned them off recently. The message says how long to wait.

  - `details: BetaGCPProjectControlledByAnotherOrganizationErrorDetails`
    - `error_code: "gcp_project_controlled_by_another_organization"`

### storage_in_use

HTTP status 409

- `error_code: "storage_in_use"`

  The bucket is already in use, or was in use recently. Name a different bucket.

  - `details: BetaStorageInUseErrorDetails`
    - `error_code: "storage_in_use"`

## Beta › Models

### List Models

**GET** `/v1/models`

List available models.

The Models API response can be used to determine which models are available for use in the API. More recently released models are listed first.

[Parameters, response and examples](beta/models/list.md)

### Get a Model

**GET** `/v1/models/{model_id}`

Get a specific model.

The Models API response can be used to determine information about a specific model or resolve a model alias to a model ID.

[Parameters, response and examples](beta/models/retrieve.md)

## Beta › Messages

### Create a Message

**POST** `/v1/messages`

Send a structured list of input messages with text and/or image content, and the model will generate the next message in the conversation.

The Messages API can be used for either single queries or stateless multi-turn conversations.

Learn more about the Messages API in our [user guide](../api-guides/get-started.md)

[Parameters, response and examples](beta/messages/create.md)

### Count tokens in a Message

**POST** `/v1/messages/count_tokens`

Count the number of tokens in a Message.

The Token Count API can be used to count the number of tokens in a Message, including tools, images, and documents, without creating it.

Learn more about token counting in our [user guide](../api-guides/build-with-claude/token-counting.md)

[Parameters, response and examples](beta/messages/count-tokens.md)

## Beta › Messages › Batches

### Create a Message Batch

**POST** `/v1/messages/batches`

Send a batch of Message creation requests.

The Message Batches API can be used to process multiple Messages API requests at once. Once a Message Batch is created, it begins processing immediately. Batches can take up to 24 hours to complete.

Learn more about the Message Batches API in our [user guide](../api-guides/build-with-claude/batch-processing.md)

[Parameters, response and examples](beta/messages/batches/create.md)

### Retrieve a Message Batch

**GET** `/v1/messages/batches/{message_batch_id}`

This endpoint is idempotent and can be used to poll for Message Batch completion. To access the results of a Message Batch, make a request to the `results_url` field in the response.

Learn more about the Message Batches API in our [user guide](../api-guides/build-with-claude/batch-processing.md)

[Parameters, response and examples](beta/messages/batches/retrieve.md)

### List Message Batches

**GET** `/v1/messages/batches`

List all Message Batches within a Workspace. Most recently created batches are returned first.

Learn more about the Message Batches API in our [user guide](../api-guides/build-with-claude/batch-processing.md)

[Parameters, response and examples](beta/messages/batches/list.md)

### Cancel a Message Batch

**POST** `/v1/messages/batches/{message_batch_id}/cancel`

Batches may be canceled any time before processing ends. Once cancellation is initiated, the batch enters a `canceling` state, at which time the system may complete any in-progress, non-interruptible requests before finalizing cancellation.

The number of canceled requests is specified in `request_counts`. To determine which requests were canceled, check the individual results within the batch. Note that cancellation may not result in any canceled requests if they were non-interruptible.

Learn more about the Message Batches API in our [user guide](../api-guides/build-with-claude/batch-processing.md)

[Parameters, response and examples](beta/messages/batches/cancel.md)

### Delete a Message Batch

**DELETE** `/v1/messages/batches/{message_batch_id}`

Delete a Message Batch.

Message Batches can only be deleted once they've finished processing. If you'd like to delete an in-progress batch, you must first cancel it.

Learn more about the Message Batches API in our [user guide](../api-guides/build-with-claude/batch-processing.md)

[Parameters, response and examples](beta/messages/batches/delete.md)

### Retrieve Message Batch results

**GET** `/v1/messages/batches/{message_batch_id}/results`

Streams the results of a Message Batch as a `.jsonl` file.

Each line in the file is a JSON object containing the result of a single request in the Message Batch. Results are not guaranteed to be in the same order as requests. Use the `custom_id` field to match results to requests.

Learn more about the Message Batches API in our [user guide](../api-guides/build-with-claude/batch-processing.md)

[Parameters, response and examples](beta/messages/batches/results.md)

## Beta › Agents

### Create Agent

**POST** `/v1/agents`

Create Agent

[Parameters, response and examples](beta/agents/create.md)

### List Agents

**GET** `/v1/agents`

List Agents

[Parameters, response and examples](beta/agents/list.md)

### Get Agent

**GET** `/v1/agents/{agent_id}`

Get Agent

[Parameters, response and examples](beta/agents/retrieve.md)

### Update Agent

**POST** `/v1/agents/{agent_id}`

Update Agent

[Parameters, response and examples](beta/agents/update.md)

### Archive Agent

**POST** `/v1/agents/{agent_id}/archive`

Archive Agent

[Parameters, response and examples](beta/agents/archive.md)

## Beta › Agents › Versions

### List Agent Versions

**GET** `/v1/agents/{agent_id}/versions`

List Agent Versions

[Parameters, response and examples](beta/agents/versions/list.md)

## Beta › Environments

### Create Environment

**POST** `/v1/environments`

Create a new environment with the specified configuration.

[Parameters, response and examples](beta/environments/create.md)

### List Environments

**GET** `/v1/environments`

List environments with pagination support.

[Parameters, response and examples](beta/environments/list.md)

### Get Environment

**GET** `/v1/environments/{environment_id}`

Retrieve a specific environment by ID.

[Parameters, response and examples](beta/environments/retrieve.md)

### Update Environment

**POST** `/v1/environments/{environment_id}`

Update an existing environment's configuration.

[Parameters, response and examples](beta/environments/update.md)

### Delete Environment

**DELETE** `/v1/environments/{environment_id}`

Delete an environment by ID. Returns a confirmation of the deletion.

[Parameters, response and examples](beta/environments/delete.md)

### Archive Environment

**POST** `/v1/environments/{environment_id}/archive`

Archive an environment by ID. Archived environments cannot be used to create new sessions.

[Parameters, response and examples](beta/environments/archive.md)

## Beta › Environments › Work

### Get Work Item

**GET** `/v1/environments/{environment_id}/work/{work_id}`

Retrieve detailed information about a specific work item.

This endpoint accepts a Claude API key. It rejects the environment key and the work item's `secret`. On [Claude Platform on AWS](../api-guides/build-with-claude/claude-platform-on-aws.md) or [Claude Models on Google Cloud (Anthropic managed)](../api-guides/build-with-claude/google-cloud/anthropic-managed.md), use that platform's credentials instead.

[Parameters, response and examples](beta/environments/work/retrieve.md)

### Poll for Work

**GET** `/v1/environments/{environment_id}/work/poll`

Note: these endpoints are called automatically by the pre-built environment worker provided in the SDKs and CLI, for orchestrating sessions with self-hosted sandbox environments. They are included here as a reference; you do not need to invoke them directly.

Long poll for work items in the queue.

[Parameters, response and examples](beta/environments/work/poll.md)

### Acknowledge Work

**POST** `/v1/environments/{environment_id}/work/{work_id}/ack`

Note: these endpoints are called automatically by the pre-built environment worker provided in the SDKs and CLI, for orchestrating sessions with self-hosted sandbox environments. They are included here as a reference; you do not need to invoke them directly.

Acknowledge receipt of a work item, transitioning it from 'queued' to 'starting' and removing it from the queue.

[Parameters, response and examples](beta/environments/work/ack.md)

### Record Heartbeat

**POST** `/v1/environments/{environment_id}/work/{work_id}/heartbeat`

Note: these endpoints are called automatically by the pre-built environment worker provided in the SDKs and CLI, for orchestrating sessions with self-hosted sandbox environments. They are included here as a reference; you do not need to invoke them directly.

Record a heartbeat for a work item to maintain the lease.

[Parameters, response and examples](beta/environments/work/heartbeat.md)

### Stop Work

**POST** `/v1/environments/{environment_id}/work/{work_id}/stop`

Stop a work item, initiating graceful or forced shutdown.

[Parameters, response and examples](beta/environments/work/stop.md)

### List Work Items

**GET** `/v1/environments/{environment_id}/work`

List work items in an environment.

This endpoint accepts the environment key as a bearer token. It rejects a Claude API key. On [Claude Platform on AWS](../api-guides/build-with-claude/claude-platform-on-aws.md) or [Claude Models on Google Cloud (Anthropic managed)](../api-guides/build-with-claude/google-cloud/anthropic-managed.md), use that platform's credentials instead.

[Parameters, response and examples](beta/environments/work/list.md)

### Update Work Item

**POST** `/v1/environments/{environment_id}/work/{work_id}`

Update work item metadata with merge semantics.

This endpoint accepts a Claude API key. It rejects the environment key and the work item's `secret`. On [Claude Platform on AWS](../api-guides/build-with-claude/claude-platform-on-aws.md) or [Claude Models on Google Cloud (Anthropic managed)](../api-guides/build-with-claude/google-cloud/anthropic-managed.md), use that platform's credentials instead.

[Parameters, response and examples](beta/environments/work/update.md)

### Get Queue Statistics

**GET** `/v1/environments/{environment_id}/work/stats`

Get statistics about the work queue for an environment.

[Parameters, response and examples](beta/environments/work/stats.md)

## Beta › Sessions

### Create Session

**POST** `/v1/sessions`

Create Session

[Parameters, response and examples](beta/sessions/create.md)

### List Sessions

**GET** `/v1/sessions`

List Sessions

[Parameters, response and examples](beta/sessions/list.md)

### Get Session

**GET** `/v1/sessions/{session_id}`

Get Session

[Parameters, response and examples](beta/sessions/retrieve.md)

### Update Session

**POST** `/v1/sessions/{session_id}`

Update Session

[Parameters, response and examples](beta/sessions/update.md)

### Delete Session

**DELETE** `/v1/sessions/{session_id}`

Delete Session

[Parameters, response and examples](beta/sessions/delete.md)

### Archive Session

**POST** `/v1/sessions/{session_id}/archive`

Archive Session

[Parameters, response and examples](beta/sessions/archive.md)

## Beta › Sessions › Events

### List Events

**GET** `/v1/sessions/{session_id}/events`

List Events

[Parameters, response and examples](beta/sessions/events/list.md)

### Send Events

**POST** `/v1/sessions/{session_id}/events`

Send Events

[Parameters, response and examples](beta/sessions/events/send.md)

### Stream Events

**GET** `/v1/sessions/{session_id}/events/stream`

Stream Events

[Parameters, response and examples](beta/sessions/events/stream.md)

## Beta › Sessions › Resources

### Add Session Resource

**POST** `/v1/sessions/{session_id}/resources`

Add Session Resource

[Parameters, response and examples](beta/sessions/resources/add.md)

### List Session Resources

**GET** `/v1/sessions/{session_id}/resources`

List Session Resources

[Parameters, response and examples](beta/sessions/resources/list.md)

### Get Session Resource

**GET** `/v1/sessions/{session_id}/resources/{resource_id}`

Get Session Resource

[Parameters, response and examples](beta/sessions/resources/retrieve.md)

### Update Session Resource

**POST** `/v1/sessions/{session_id}/resources/{resource_id}`

Update Session Resource

[Parameters, response and examples](beta/sessions/resources/update.md)

### Delete Session Resource

**DELETE** `/v1/sessions/{session_id}/resources/{resource_id}`

Delete Session Resource

[Parameters, response and examples](beta/sessions/resources/delete.md)

## Beta › Sessions › Threads

### List Session Threads

**GET** `/v1/sessions/{session_id}/threads`

List Session Threads

[Parameters, response and examples](beta/sessions/threads/list.md)

### Get Session Thread

**GET** `/v1/sessions/{session_id}/threads/{thread_id}`

Get Session Thread

[Parameters, response and examples](beta/sessions/threads/retrieve.md)

### Archive Session Thread

**POST** `/v1/sessions/{session_id}/threads/{thread_id}/archive`

Archive Session Thread

[Parameters, response and examples](beta/sessions/threads/archive.md)

## Beta › Sessions › Threads › Events

### List Session Thread Events

**GET** `/v1/sessions/{session_id}/threads/{thread_id}/events`

List Session Thread Events

[Parameters, response and examples](beta/sessions/threads/events/list.md)

### Stream Session Thread Events

**GET** `/v1/sessions/{session_id}/threads/{thread_id}/stream`

Stream Session Thread Events

[Parameters, response and examples](beta/sessions/threads/events/stream.md)

## Beta › Deployments

### Create Deployment

**POST** `/v1/deployments`

Create Deployment

[Parameters, response and examples](beta/deployments/create.md)

### List Deployments

**GET** `/v1/deployments`

List Deployments

[Parameters, response and examples](beta/deployments/list.md)

### Get Deployment

**GET** `/v1/deployments/{deployment_id}`

Get Deployment

[Parameters, response and examples](beta/deployments/retrieve.md)

### Update Deployment

**POST** `/v1/deployments/{deployment_id}`

Update Deployment

[Parameters, response and examples](beta/deployments/update.md)

### Archive Deployment

**POST** `/v1/deployments/{deployment_id}/archive`

Archive Deployment

[Parameters, response and examples](beta/deployments/archive.md)

### Run Deployment Now

**POST** `/v1/deployments/{deployment_id}/run`

Run Deployment Now

[Parameters, response and examples](beta/deployments/run.md)

### Pause Deployment

**POST** `/v1/deployments/{deployment_id}/pause`

Pause Deployment

[Parameters, response and examples](beta/deployments/pause.md)

### Unpause Deployment

**POST** `/v1/deployments/{deployment_id}/unpause`

Unpause Deployment

[Parameters, response and examples](beta/deployments/unpause.md)

## Beta › Deployment Runs

### List Deployment Runs

**GET** `/v1/deployment_runs`

List Deployment Runs

[Parameters, response and examples](beta/deployment-runs/list.md)

### Get Deployment Run

**GET** `/v1/deployment_runs/{deployment_run_id}`

Get Deployment Run

[Parameters, response and examples](beta/deployment-runs/retrieve.md)

## Beta › Vaults

### Create a Vault

**POST** `/v1/vaults`

Create a Vault

[Parameters, response and examples](beta/vaults/create.md)

### List Vaults

**GET** `/v1/vaults`

List Vaults

[Parameters, response and examples](beta/vaults/list.md)

### Retrieve a Vault

**GET** `/v1/vaults/{vault_id}`

Retrieve a Vault

[Parameters, response and examples](beta/vaults/retrieve.md)

### Update a Vault

**POST** `/v1/vaults/{vault_id}`

Update a Vault

[Parameters, response and examples](beta/vaults/update.md)

### Delete a Vault

**DELETE** `/v1/vaults/{vault_id}`

Delete a Vault

[Parameters, response and examples](beta/vaults/delete.md)

### Archive a Vault

**POST** `/v1/vaults/{vault_id}/archive`

Archive a Vault

[Parameters, response and examples](beta/vaults/archive.md)

## Beta › Vaults › Credentials

### Create a Credential

**POST** `/v1/vaults/{vault_id}/credentials`

Create a Credential

[Parameters, response and examples](beta/vaults/credentials/create.md)

### List Credentials

**GET** `/v1/vaults/{vault_id}/credentials`

List Credentials

[Parameters, response and examples](beta/vaults/credentials/list.md)

### Retrieve a Credential

**GET** `/v1/vaults/{vault_id}/credentials/{credential_id}`

Retrieve a Credential

[Parameters, response and examples](beta/vaults/credentials/retrieve.md)

### Update a Credential

**POST** `/v1/vaults/{vault_id}/credentials/{credential_id}`

Update a Credential

[Parameters, response and examples](beta/vaults/credentials/update.md)

### Delete a Credential

**DELETE** `/v1/vaults/{vault_id}/credentials/{credential_id}`

Delete a Credential

[Parameters, response and examples](beta/vaults/credentials/delete.md)

### Archive a Credential

**POST** `/v1/vaults/{vault_id}/credentials/{credential_id}/archive`

Archive a Credential

[Parameters, response and examples](beta/vaults/credentials/archive.md)

### Validate an MCP OAuth Credential

**POST** `/v1/vaults/{vault_id}/credentials/{credential_id}/mcp_oauth_validate`

Validate an MCP OAuth Credential

[Parameters, response and examples](beta/vaults/credentials/mcp-oauth-validate.md)

## Beta › Memory Stores

### Create a Memory Store

**POST** `/v1/memory_stores`

Create a Memory Store

[Parameters, response and examples](beta/memory-stores/create.md)

### List Memory Stores

**GET** `/v1/memory_stores`

List Memory Stores

[Parameters, response and examples](beta/memory-stores/list.md)

### Retrieve a Memory Store

**GET** `/v1/memory_stores/{memory_store_id}`

Retrieve a Memory Store

[Parameters, response and examples](beta/memory-stores/retrieve.md)

### Update a Memory Store

**POST** `/v1/memory_stores/{memory_store_id}`

Update a Memory Store

[Parameters, response and examples](beta/memory-stores/update.md)

### Delete a Memory Store

**DELETE** `/v1/memory_stores/{memory_store_id}`

Delete a Memory Store

[Parameters, response and examples](beta/memory-stores/delete.md)

### Archive a Memory Store

**POST** `/v1/memory_stores/{memory_store_id}/archive`

Archive a Memory Store

[Parameters, response and examples](beta/memory-stores/archive.md)

## Beta › Memory Stores › Memories

### Create a Memory

**POST** `/v1/memory_stores/{memory_store_id}/memories`

Create a Memory

[Parameters, response and examples](beta/memory-stores/memories/create.md)

### List Memories

**GET** `/v1/memory_stores/{memory_store_id}/memories`

List Memories

[Parameters, response and examples](beta/memory-stores/memories/list.md)

### Retrieve a Memory

**GET** `/v1/memory_stores/{memory_store_id}/memories/{memory_id}`

Retrieve a Memory

[Parameters, response and examples](beta/memory-stores/memories/retrieve.md)

### Update a Memory

**POST** `/v1/memory_stores/{memory_store_id}/memories/{memory_id}`

Update a Memory

[Parameters, response and examples](beta/memory-stores/memories/update.md)

### Delete a Memory

**DELETE** `/v1/memory_stores/{memory_store_id}/memories/{memory_id}`

Delete a Memory

[Parameters, response and examples](beta/memory-stores/memories/delete.md)

## Beta › Memory Stores › Memory Versions

### List Memory Versions

**GET** `/v1/memory_stores/{memory_store_id}/memory_versions`

List Memory Versions

[Parameters, response and examples](beta/memory-stores/memory-versions/list.md)

### Retrieve a Memory Version

**GET** `/v1/memory_stores/{memory_store_id}/memory_versions/{memory_version_id}`

Retrieve a Memory Version

[Parameters, response and examples](beta/memory-stores/memory-versions/retrieve.md)

### Redact a Memory Version

**POST** `/v1/memory_stores/{memory_store_id}/memory_versions/{memory_version_id}/redact`

Redact a Memory Version

[Parameters, response and examples](beta/memory-stores/memory-versions/redact.md)

## Beta › Files

### Upload File

**POST** `/v1/files`

Upload File

[Parameters, response and examples](beta/files/upload.md)

### List Files

**GET** `/v1/files`

List Files

[Parameters, response and examples](beta/files/list.md)

### Download File

**GET** `/v1/files/{file_id}/content`

Download File

[Parameters, response and examples](beta/files/download.md)

### Get File Metadata

**GET** `/v1/files/{file_id}`

Get File Metadata

[Parameters, response and examples](beta/files/retrieve-metadata.md)

### Delete File

**DELETE** `/v1/files/{file_id}`

Delete File

[Parameters, response and examples](beta/files/delete.md)

## Beta › Skills

### Create Skill

**POST** `/v1/skills`

Create Skill

[Parameters, response and examples](beta/skills/create.md)

### List Skills

**GET** `/v1/skills`

List Skills

[Parameters, response and examples](beta/skills/list.md)

### Get Skill

**GET** `/v1/skills/{skill_id}`

Get Skill

[Parameters, response and examples](beta/skills/retrieve.md)

### Delete Skill

**DELETE** `/v1/skills/{skill_id}`

Delete Skill

[Parameters, response and examples](beta/skills/delete.md)

## Beta › Skills › Versions

### Create Skill Version

**POST** `/v1/skills/{skill_id}/versions`

Create Skill Version

[Parameters, response and examples](beta/skills/versions/create.md)

### List Skill Versions

**GET** `/v1/skills/{skill_id}/versions`

List Skill Versions

[Parameters, response and examples](beta/skills/versions/list.md)

### Download Skill Version Content

**GET** `/v1/skills/{skill_id}/versions/{version}/content`

Download a skill version's content as a zip archive.

[Parameters, response and examples](beta/skills/versions/download.md)

### Get Skill Version

**GET** `/v1/skills/{skill_id}/versions/{version}`

Get Skill Version

[Parameters, response and examples](beta/skills/versions/retrieve.md)

### Delete Skill Version

**DELETE** `/v1/skills/{skill_id}/versions/{version}`

Delete Skill Version

[Parameters, response and examples](beta/skills/versions/delete.md)

## Beta › User Profiles

Register the end customers that your platform serves, so each request can name who it's for. To get started, see the [User profiles guide](../api-guides/manage-claude/user-profiles.md).

### Create User Profile

**POST** `/v1/user_profiles`

Register one of your end customers and get the ID to send on the requests you make for them.

See the [User profiles guide](../api-guides/manage-claude/user-profiles.md#create-a-profile-for-each-end-customer) for what to send.

[Parameters, response and examples](beta/user-profiles/create.md)

### List User Profiles

**GET** `/v1/user_profiles`

List the user profiles in your organization, newest first by default.

See the [User profiles guide](../api-guides/manage-claude/user-profiles.md) for how to set up and manage profiles.

[Parameters, response and examples](beta/user-profiles/list.md)

### Get User Profile

**GET** `/v1/user_profiles/{user_profile_id}`

Get a user profile by ID to check the details stored for it.

See the [User profiles guide](../api-guides/manage-claude/user-profiles.md) for how to set up and manage profiles.

[Parameters, response and examples](beta/user-profiles/retrieve.md)

### Update User Profile

**POST** `/v1/user_profiles/{user_profile_id}`

Change the details of a user profile, leaving the fields that you don't send as they are.

See the [User profiles guide](../api-guides/manage-claude/user-profiles.md#update-a-profile) for how each field is updated.

[Parameters, response and examples](beta/user-profiles/update.md)

### Delete User Profile

**DELETE** `/v1/user_profiles/{user_profile_id}`

Delete a user profile, for example when the end customer closes their account.

Stop sending the profile's ID first. See the [User profiles guide](../api-guides/manage-claude/user-profiles.md#delete-a-profile) for what happens after a delete.

[Parameters, response and examples](beta/user-profiles/delete.md)

### Create Enrollment URL

**POST** `/v1/user_profiles/{user_profile_id}/enrollment_url`

Create a link that sends the profile's end customer to the Verification Portal from Claude Platform on AWS.

On the Claude API, create an action URL instead. See [Send an end customer a link to the Verification Portal](../api-guides/manage-claude/user-profiles-verification-portal.md) for when to create the link and what the end customer sees.

[Parameters, response and examples](beta/user-profiles/create-enrollment-url.md)

## Beta › User Profiles › Action URLs

### Create Action URL

**POST** `/v1/user_profiles/{user_profile_id}/action_urls`

Create a link that sends the profile's end customer to the Verification Portal.

See [Send an end customer a link to the Verification Portal](../api-guides/manage-claude/user-profiles-verification-portal.md) for when to create the link and what the end customer sees.

[Parameters, response and examples](beta/user-profiles/action-urls/create.md)

## Beta › User Profiles › Eligibility Lists

### List Eligibility Lists

**GET** `/v1/user_profiles/eligibility_lists`

List the versions of the eligibility list that `policy` names, newest first. To learn whether the newest version has changed from the one you hold, send `limit=1` and compare the `id`. Only platforms that Anthropic has approved for this can call it.

[Parameters, response and examples](beta/user-profiles/eligibility-lists/list.md)

### Get Eligibility List

**GET** `/v1/user_profiles/eligibility_lists/{eligibility_list_id}`

Read one version of an eligibility list. Only platforms that Anthropic has approved for this can call it.

[Parameters, response and examples](beta/user-profiles/eligibility-lists/retrieve.md)

### Download Eligibility List

**GET** `/v1/user_profiles/eligibility_lists/{eligibility_list_id}/content`

Download the file of one version of an eligibility list. Compare the copy's length and SHA-256 with the version's `file.size_bytes` and `file.sha256`, and download again if either differs. Only platforms that Anthropic has approved for this can call it.

[Parameters, response and examples](beta/user-profiles/eligibility-lists/download.md)

## Beta › User Profiles › Providers › Google › Data Controls

### Get Google-Managed Data Controls

**GET** `/v1/user_profiles/{user_profile_id}/providers/google/data_controls`

Get the profile's encryption keys and storage buckets for Claude on Google Cloud's Agent Platform, with each region's status.

[Parameters, response and examples](beta/user-profiles/providers/google/data-controls/retrieve.md)

### Update Google-Managed Data Controls

**POST** `/v1/user_profiles/{user_profile_id}/providers/google/data_controls`

Turn a control on or off, or change the key or bucket set for a region. Controls and regions that you leave out stay as they are.

[Parameters, response and examples](beta/user-profiles/providers/google/data-controls/update.md)

## Beta › Dreams

### Create a Dream

**POST** `/v1/dreams`

Start an asynchronous job that uses past sessions to produce a reorganized version of a memory store and get back the dream to poll for the result.

By default the dream writes its result to a new memory store and doesn't change the input memory store. The response has `status` set to `pending` and an empty `outputs` array. Poll the dream until `status` is `completed`, `failed`, or `canceled`.

See the [Dreams guide](../api-guides/managed-agents/dreams.md#create-a-dream) to learn more about creating dreams.

[Parameters, response and examples](beta/dreams/create.md)

### List Dreams

**GET** `/v1/dreams`

List the dreams in the workspace, newest first.

Archived dreams are left out unless `include_archived` is `true`.

See the [Dreams guide](../api-guides/managed-agents/dreams.md#list-dreams) for how to page through dreams.

[Parameters, response and examples](beta/dreams/list.md)

### Get a Dream

**GET** `/v1/dreams/{dream_id}`

Get a dream by ID to check its status, output memory store, and token usage.

Archived dreams are returned too.

See the [Dreams guide](../api-guides/managed-agents/dreams.md#track-progress) for how to poll a dream and what each status means.

[Parameters, response and examples](beta/dreams/retrieve.md)

### Cancel a Dream

**POST** `/v1/dreams/{dream_id}/cancel`

Stop a `pending` or `running` dream.

The response shows `status` as `canceled`, unless the dream reached `completed` or `failed` first. `usage` can keep changing after the response. Canceling a `canceled` dream returns it unchanged. Canceling a `completed` or `failed` dream returns a 400 error.

See the [Dreams guide](../api-guides/managed-agents/dreams.md#cancel-a-dream) to learn more about canceling dreams.

[Parameters, response and examples](beta/dreams/cancel.md)

### Archive a Dream

**POST** `/v1/dreams/{dream_id}/archive`

Hide a `completed`, `failed`, or `canceled` dream from the default list of dreams.

Archiving a `pending` or `running` dream returns a 400 error, so cancel it first. Archiving an archived dream returns it unchanged. An archived dream can still be fetched by ID. Archiving can't be undone.

See the [Dreams guide](../api-guides/managed-agents/dreams.md#archive-a-dream) to learn more about archiving dreams.

[Parameters, response and examples](beta/dreams/archive.md)

## Beta › Tunnels

### Create Tunnel

**POST** `/v1/tunnels`

The Tunnels API is in research preview. It requires the `anthropic-beta: mcp-tunnels-2026-06-22` header and may change without a deprecation period. It supersedes the Admin API endpoints at `/v1/organizations/tunnels`, which remain available during a migration window.

Creates a tunnel. Creation allocates a fresh hostname and provisions the tunnel; it is not idempotent. The new tunnel rejects MCP traffic until at least one CA certificate is added.

[Parameters, response and examples](beta/tunnels/create.md)

### Get Tunnel

**GET** `/v1/tunnels/{tunnel_id}`

The Tunnels API is in research preview. It requires the `anthropic-beta: mcp-tunnels-2026-06-22` header and may change without a deprecation period. It supersedes the Admin API endpoints at `/v1/organizations/tunnels`, which remain available during a migration window.

Fetches a tunnel by ID.

[Parameters, response and examples](beta/tunnels/retrieve.md)

### List Tunnels

**GET** `/v1/tunnels`

The Tunnels API is in research preview. It requires the `anthropic-beta: mcp-tunnels-2026-06-22` header and may change without a deprecation period. It supersedes the Admin API endpoints at `/v1/organizations/tunnels`, which remain available during a migration window.

Lists tunnels. Results are ordered by creation time, newest first; archived tunnels are excluded unless include_archived is set.

[Parameters, response and examples](beta/tunnels/list.md)

### Archive Tunnel

**POST** `/v1/tunnels/{tunnel_id}/archive`

The Tunnels API is in research preview. It requires the `anthropic-beta: mcp-tunnels-2026-06-22` header and may change without a deprecation period. It supersedes the Admin API endpoints at `/v1/organizations/tunnels`, which remain available during a migration window.

Archives a tunnel. Archival is irreversible: every non-archived certificate on the tunnel is archived in the same operation, the hostname is retired and never re-allocated, and the tunnel token is invalidated. Retrying against an already-archived tunnel changes nothing and returns the tunnel.

[Parameters, response and examples](beta/tunnels/archive.md)

### Reveal Tunnel Token

**POST** `/v1/tunnels/{tunnel_id}/reveal_token`

The Tunnels API is in research preview. It requires the `anthropic-beta: mcp-tunnels-2026-06-22` header and may change without a deprecation period. It supersedes the Admin API endpoints at `/v1/organizations/tunnels`, which remain available during a migration window.

Reveals a tunnel's connector token. The value is fetched live on each call; Anthropic does not store it. Repeated calls return the same value until the token is rotated. Exposed as POST so the token does not appear in intermediary access logs.

[Parameters, response and examples](beta/tunnels/reveal-token.md)

### Rotate Tunnel Token

**POST** `/v1/tunnels/{tunnel_id}/rotate_token`

The Tunnels API is in research preview. It requires the `anthropic-beta: mcp-tunnels-2026-06-22` header and may change without a deprecation period. It supersedes the Admin API endpoints at `/v1/organizations/tunnels`, which remain available during a migration window.

Rotates a tunnel's connector token. Rotation invalidates the current token for new connections and returns a fresh value; established connections are not severed. A connector restarted after rotation must use the new value.

[Parameters, response and examples](beta/tunnels/rotate-token.md)

## Beta › Tunnels › Certificates

### Create Tunnel Certificate

**POST** `/v1/tunnels/{tunnel_id}/certificates`

The Tunnels API is in research preview. It requires the `anthropic-beta: mcp-tunnels-2026-06-22` header and may change without a deprecation period. It supersedes the Admin API endpoints at `/v1/organizations/tunnels`, which remain available during a migration window.

Registers a public CA certificate on a tunnel. Anthropic verifies the gateway's server certificate against this CA when it terminates the inner TLS session. A tunnel holds at most two non-archived certificates.

[Parameters, response and examples](beta/tunnels/certificates/create.md)

### Get Tunnel Certificate

**GET** `/v1/tunnels/{tunnel_id}/certificates/{certificate_id}`

The Tunnels API is in research preview. It requires the `anthropic-beta: mcp-tunnels-2026-06-22` header and may change without a deprecation period. It supersedes the Admin API endpoints at `/v1/organizations/tunnels`, which remain available during a migration window.

Fetches a tunnel certificate by ID.

[Parameters, response and examples](beta/tunnels/certificates/retrieve.md)

### List Tunnel Certificates

**GET** `/v1/tunnels/{tunnel_id}/certificates`

The Tunnels API is in research preview. It requires the `anthropic-beta: mcp-tunnels-2026-06-22` header and may change without a deprecation period. It supersedes the Admin API endpoints at `/v1/organizations/tunnels`, which remain available during a migration window.

Lists the certificates registered on a tunnel. Archived certificates are excluded unless include_archived is set.

[Parameters, response and examples](beta/tunnels/certificates/list.md)

### Archive Tunnel Certificate

**POST** `/v1/tunnels/{tunnel_id}/certificates/{certificate_id}/archive`

The Tunnels API is in research preview. It requires the `anthropic-beta: mcp-tunnels-2026-06-22` header and may change without a deprecation period. It supersedes the Admin API endpoints at `/v1/organizations/tunnels`, which remain available during a migration window.

Archives a tunnel certificate, removing it from the set Anthropic trusts for the tunnel. The certificate record is retained. Archiving the last non-archived certificate is permitted; the tunnel rejects MCP traffic until a new certificate is added.

[Parameters, response and examples](beta/tunnels/certificates/archive.md)

## Beta › Compliance › Review › Cases

### List Review Cases

**GET** `/v1/compliance/review/cases`

List the review cases of every organization that the API key can reach, newest first by default. Both open and closed cases are returned unless `status` is set.

To sync, store the largest `updated_at` you have read, and send it as the at-or-after filter on `updated_at`, sorted by `updated_at` ascending. That finds new cases, newly closed cases, and cases with a new notice. Read every page, match results by `id`, and store the new largest value after the last page.

A request with the `anthropic-user-profile-id` header and no `user_profile_id` parameter returns a 400 error.

An Admin API key with the `read:compliance_review_cases` scope can call this endpoint.

[Parameters, response and examples](beta/compliance/review/cases/list.md)

### Get Review Case

**GET** `/v1/compliance/review/cases/{case_id}`

Read one review case.

A case that the API key can't reach, or that Anthropic hasn't sent, returns the same 404 as a case that doesn't exist.

An Admin API key with the `read:compliance_review_cases` scope can call this endpoint.

[Parameters, response and examples](beta/compliance/review/cases/retrieve.md)

### Respond to Review Case

**POST** `/v1/compliance/review/cases/{case_id}/respond`

Send your conclusion on a review case. A response closes the case, and a closed case can't be reopened.

Only the first response counts. A request is safe to send again: if the closed case has a response with the same field values, in any list order, the API returns 200 and changes nothing. If the closed case has a different response, or none, the API returns a 400 with `case_closed` in `error.details.error_code`.

If your end customer reviews this case instead of you, the API returns a 403 with `case_reviewed_by_end_customer` in `error.details.error_code`.

An Admin API key with the `write:compliance_review_cases` scope can call this endpoint.

[Parameters, response and examples](beta/compliance/review/cases/respond.md)

## Beta › Compliance › Review › Notices

### List Review Notices

**GET** `/v1/compliance/review/notices`

List Anthropic's notices to the organizations that the API key can reach, newest first by default. A notice is returned only if the API key can read every case in its `case_ids`.

To poll, store the largest `created_at` you have read, and send it as the at-or-after filter on `created_at`. Read every page, match results by `id`, and store the new largest value after the last page.

An Admin API key with the `read:compliance_review_cases` scope can call this endpoint.

[Parameters, response and examples](beta/compliance/review/notices/list.md)

## Beta › Compliance › Review › Items

### Get Review Item

**GET** `/v1/compliance/review/items/{item_id}`

Get a message that Anthropic flagged for your organization to review, including its request and response. If the message was recorded with a user profile, send the profile's ID in the `anthropic-user-profile-id` header.

In a Claude Console organization, use an OAuth token with the `flagged_messages:read` scope. Its user or service account must have the Admin role.

For a Compliance Access Key, use the `read:compliance_review_items` scope. If the key belongs to a parent organization or to an organization under one, you can use `read:compliance_user_data` or `read:org_audit` instead.

You'll get the same 404 whether the message doesn't exist, isn't flagged or can't be read with your credential. You may also get a 404 if a flagged message is outside your credential's organization or belongs to your end customer's user profile or Workspace.

If your encryption key or storage bucket refuses the read, you'll get a 400 with `error.details.error_code` set to `cmek_key_disabled`, `storage_bucket_unreadable` or `customer_storage_refusal_unattributed`.

[Parameters, response and examples](beta/compliance/review/items/retrieve.md)

## Beta › Organization

### Get Current Organization

**GET** `/v1/organizations/me`

Retrieve information about the organization associated with the authenticated API key.

[Parameters, response and examples](beta/organization/retrieve.md)

## Beta › Organization › API Keys

### List API Keys

**GET** `/v1/organizations/api_keys`

List API Keys

[Parameters, response and examples](beta/organization/api-keys/list.md)

### Retrieve API Key (Admin API)

**GET** `/v1/organizations/api_keys/{api_key_id}`

Retrieve information about a single API key in your organization, looked up by its ID. This Admin API endpoint requires an Admin API key, is intended for programmatic key management, and never returns the key's secret value. To view or create your own API keys, go to [API keys](https://platform.claude.com/keys/api-keys) in the Claude Console.

[Parameters, response and examples](beta/organization/api-keys/retrieve.md)

### Update API Key

**POST** `/v1/organizations/api_keys/{api_key_id}`

Update API Key

[Parameters, response and examples](beta/organization/api-keys/update.md)

## Beta › Organization › External Keys

### Create External Key

**POST** `/v1/organizations/external_keys`

Create an external key config owned by the caller's organization.

[Parameters, response and examples](beta/organization/external-keys/create.md)

### List External Keys

**GET** `/v1/organizations/external_keys`

List external key configs in the caller's organization.

Results are ordered by creation time (newest first). Use the
`next_page` cursor from the response to fetch subsequent pages.

[Parameters, response and examples](beta/organization/external-keys/list.md)

### Get External Key

**GET** `/v1/organizations/external_keys/{external_key_id}`

Retrieve a single external key config in the caller's organization by ID.

[Parameters, response and examples](beta/organization/external-keys/retrieve.md)

### Update External Key

**POST** `/v1/organizations/external_keys/{external_key_id}`

Partially update an external key config. Omitted fields are left unchanged.

`display_name` is always editable. `geo` and `provider_config` cannot
be changed once any workspace references this config, and a Google Cloud
key's provider and `key_name` cannot be changed at all.

[Parameters, response and examples](beta/organization/external-keys/update.md)

### Delete External Key

**DELETE** `/v1/organizations/external_keys/{external_key_id}`

Delete an external key config.

The request is rejected if any workspace still references this config.

[Parameters, response and examples](beta/organization/external-keys/delete.md)

### Validate External Key

**POST** `/v1/organizations/external_keys/{external_key_id}/validate`

Validate an external key config against the customer's KMS.

Anthropic performs an encrypt/decrypt roundtrip against the configured
KMS key and waits up to 30 seconds for the result. The response status is
`success` if the roundtrip succeeded, or `failure` with an error
message if it failed or timed out.

[Parameters, response and examples](beta/organization/external-keys/validate.md)

## Beta › Organization › Federation › Issuers

### Create Federation Issuer

**POST** `/v1/organizations/federation_issuers`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../api-guides/manage-claude/wif-admin-api.md).

Register an OIDC issuer that Anthropic will trust for workload identity
federation in your organization.

The `jwks` field controls how the issuer's signing keys are obtained and
takes one of three shapes selected by `type`: `discovery` (resolve keys
through OIDC discovery), `explicit_url` (fetch keys from a fixed JWKS
URL), or `inline` (provide a static key set). When `jwks.type` is
`discovery` and no `discovery_base` is set, the issuer URL must be
publicly reachable over HTTPS so Anthropic can fetch the discovery
document; for `explicit_url` and `inline` modes the issuer URL is only
matched as the JWT's `iss` claim and is not fetched.

[Parameters, response and examples](beta/organization/federation/issuers/create.md)

### List Federation Issuers

**GET** `/v1/organizations/federation_issuers`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../api-guides/manage-claude/wif-admin-api.md).

List federation issuers in your organization.

Archived issuers are excluded unless `include_archived=true`.

[Parameters, response and examples](beta/organization/federation/issuers/list.md)

### Get Federation Issuer

**GET** `/v1/organizations/federation_issuers/{federation_issuer_id}`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../api-guides/manage-claude/wif-admin-api.md).

Retrieve a federation issuer by its ID (`fdis_...`).

[Parameters, response and examples](beta/organization/federation/issuers/retrieve.md)

### Update Federation Issuer

**POST** `/v1/organizations/federation_issuers/{federation_issuer_id}`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../api-guides/manage-claude/wif-admin-api.md).

Partially update a federation issuer.

Setting `jwks` replaces the full JWKS shape at once. Archived issuers
cannot be updated; this returns 400. Create a new issuer instead.

To update an issuer that backs a rule with a scope other than
`workspace:developer` or `workspace:inference`, you may need a Console
session. See [Permissions and
constraints](../api-guides/manage-claude/wif-admin-api.md#permissions-and-constraints).

[Parameters, response and examples](beta/organization/federation/issuers/update.md)

### Archive Federation Issuer

**POST** `/v1/organizations/federation_issuers/{federation_issuer_id}/archive`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../api-guides/manage-claude/wif-admin-api.md).

Archive a federation issuer.

Idempotent; re-archiving returns the issuer with its original
`archived_at`. Rejected with 400 if any live (non-archived) federation
rule still references the issuer; archive those rules first (a rule's
issuer cannot be changed), or recreate them against another issuer.

[Parameters, response and examples](beta/organization/federation/issuers/archive.md)

## Beta › Organization › Federation › Rules

### Create Federation Rule

**POST** `/v1/organizations/federation_rules`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../api-guides/manage-claude/wif-admin-api.md).

Create a federation rule owned by your organization.

The referenced issuer and the target service account must already exist
in the same organization; invalid references are rejected with a 400
error. The workspace reference is validated. Membership is not checked
at rule creation: token exchange resolves a single enabled workspace per
call and is rejected unless the target service account is a member of
that workspace (it is implicitly a member of the default workspace).
Rules on well-known shared issuers (GitHub Actions, GitLab, Buildkite,
Terraform Cloud, Google) must constrain tenant identity via an
identity-bearing claim, a tenant-pinning subject prefix (such as
`repo:YOUR_ORG/...`), or a CEL condition referencing one of those
identity claims (e.g. `claims.repository_owner`). With an OAuth token, you can
manage rules whose `oauth_scope` is `workspace:developer` or
`workspace:inference`. For other scopes, you may need a Console session. See
[Permissions and
constraints](../api-guides/manage-claude/wif-admin-api.md#permissions-and-constraints).

[Parameters, response and examples](beta/organization/federation/rules/create.md)

### List Federation Rules

**GET** `/v1/organizations/federation_rules`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../api-guides/manage-claude/wif-admin-api.md).

List federation rules in your organization.

Optionally filter by issuer with `issuer_id`. Archived rules are excluded
unless `include_archived=true`.

[Parameters, response and examples](beta/organization/federation/rules/list.md)

### Get Federation Rule

**GET** `/v1/organizations/federation_rules/{federation_rule_id}`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../api-guides/manage-claude/wif-admin-api.md).

Retrieve a federation rule by its ID (`fdrl_...`).

[Parameters, response and examples](beta/organization/federation/rules/retrieve.md)

### Update Federation Rule

**POST** `/v1/organizations/federation_rules/{federation_rule_id}`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../api-guides/manage-claude/wif-admin-api.md).

Partially update a federation rule.

`issuer_id` is immutable. `match` and `target` are replaced as whole
objects when set. Referenced service accounts and workspaces must exist
in your organization; invalid references are rejected with a 400 error.
Archived rules cannot be updated; this returns 400. Create a new rule
instead. Rules on well-known shared issuers (GitHub Actions, GitLab,
Buildkite, Terraform Cloud, Google) must constrain tenant identity via
an identity-bearing claim, a tenant-pinning subject prefix (such as
`repo:YOUR_ORG/...`), or a CEL condition referencing one of those
identity claims (e.g. `claims.repository_owner`). On these issuers the
requirement is re-checked on every update; if an existing rule's stored
match does not yet constrain tenant identity, any update (even a rename
or description change) must also supply a conforming `match` in the same
request. With an OAuth token, you can
manage rules whose `oauth_scope` is `workspace:developer` or
`workspace:inference`. For other scopes, you may need a Console session. See
[Permissions and
constraints](../api-guides/manage-claude/wif-admin-api.md#permissions-and-constraints).

[Parameters, response and examples](beta/organization/federation/rules/update.md)

### Archive Federation Rule

**POST** `/v1/organizations/federation_rules/{federation_rule_id}/archive`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../api-guides/manage-claude/wif-admin-api.md).

Archive a federation rule.

Token exchange through this rule stops immediately. Idempotent;
re-archiving returns the rule with its original `archived_at`. Archiving
clears the rule's workspace targeting (`workspace_id` and
`workspace_ids` are emptied). Tokens already minted before archive
remain valid until they expire. With an OAuth token, you can
manage rules whose `oauth_scope` is `workspace:developer` or
`workspace:inference`. For other scopes, you may need a Console session. See
[Permissions and
constraints](../api-guides/manage-claude/wif-admin-api.md#permissions-and-constraints).

[Parameters, response and examples](beta/organization/federation/rules/archive.md)

## Beta › Organization › Federation › Rules › Workspaces

### Add Federation Rule Workspace

**POST** `/v1/organizations/federation_rules/{federation_rule_id}/workspaces`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../api-guides/manage-claude/wif-admin-api.md).

Enable a federation rule for a workspace.

Idempotent; re-enabling returns the existing enablement. The rule and
workspace must both belong to your organization. Membership of the
rule's target service account in this workspace is not checked at
enablement: token exchange into this workspace is rejected unless the
target is a member (it is implicitly a member of the default workspace).
Archived rules are rejected with 400. With an OAuth token, you can
manage rules whose `oauth_scope` is `workspace:developer` or
`workspace:inference`. For other scopes, you may need a Console session. See
[Permissions and
constraints](../api-guides/manage-claude/wif-admin-api.md#permissions-and-constraints).

[Parameters, response and examples](beta/organization/federation/rules/workspaces/add.md)

### List Federation Rule Workspaces

**GET** `/v1/organizations/federation_rules/{federation_rule_id}/workspaces`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../api-guides/manage-claude/wif-admin-api.md).

List workspaces where this federation rule is enabled.

Returns all workspace enablements in a single response; the `limit` and
`page` parameters are accepted but have no effect, and `next_page` is
always `null`. Returns explicit per-workspace enablements only; for
rules with `applies_to_all_workspaces` or a legacy single
`workspace_id`, check those fields on the rule itself.

[Parameters, response and examples](beta/organization/federation/rules/workspaces/list.md)

### Remove Federation Rule Workspace

**DELETE** `/v1/organizations/federation_rules/{federation_rule_id}/workspaces/{workspace_id}`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../api-guides/manage-claude/wif-admin-api.md).

Disable a federation rule for a workspace.

Idempotent; succeeds even if the enablement was already removed. With an
OAuth token, you can manage rules whose `oauth_scope` is
`workspace:developer` or `workspace:inference`. For other scopes, you may
need a Console session. See [Permissions and
constraints](../api-guides/manage-claude/wif-admin-api.md#permissions-and-constraints).

[Parameters, response and examples](beta/organization/federation/rules/workspaces/remove.md)

## Beta › Organization › Invites

### Create Invite

**POST** `/v1/organizations/invites`

Invite a user to join the organization by email.

On plans that draw members from a finite pool of purchased seats, the invite automatically consumes a seat from the lowest tier with availability; there is no seat-tier parameter. When no seat is free the request fails with a 400 error rather than purchasing a seat.

[Parameters, response and examples](beta/organization/invites/create.md)

### List Invites

**GET** `/v1/organizations/invites`

List the organization's invites.

[Parameters, response and examples](beta/organization/invites/list.md)

### Get Invite

**GET** `/v1/organizations/invites/{invite_id}`

Retrieve an invite by ID.

[Parameters, response and examples](beta/organization/invites/retrieve.md)

### Delete Invite

**DELETE** `/v1/organizations/invites/{invite_id}`

Delete a pending invite.

[Parameters, response and examples](beta/organization/invites/delete.md)

## Beta › Organization › Service Accounts

### Create Service Account

**POST** `/v1/organizations/service_accounts`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../api-guides/manage-claude/wif-admin-api.md).

Create a service account.

A service account is a named workload identity that federation rules
target. `organization_role` is `developer` (default) or `admin`. A token
with `org:admin` scope can do only what the service account's roles allow.
To create an `admin`-role service account, you may need an interactive
credential (a user OAuth token or a Console session). See [Permissions and
constraints](../api-guides/manage-claude/wif-admin-api.md#permissions-and-constraints).

[Parameters, response and examples](beta/organization/service-accounts/create.md)

### List Service Accounts

**GET** `/v1/organizations/service_accounts`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../api-guides/manage-claude/wif-admin-api.md).

List service accounts in the caller's organization.

Results are ordered by creation time, newest first. Use `limit` and the
`next_page` cursor to paginate; set `include_archived=true` to include
archived service accounts.

[Parameters, response and examples](beta/organization/service-accounts/list.md)

### Get Service Account

**GET** `/v1/organizations/service_accounts/{service_account_id}`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../api-guides/manage-claude/wif-admin-api.md).

Retrieve a service account by its ID (`svac_...`).

[Parameters, response and examples](beta/organization/service-accounts/retrieve.md)

### Update Service Account

**POST** `/v1/organizations/service_accounts/{service_account_id}`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../api-guides/manage-claude/wif-admin-api.md).

Update a service account.

Only `description` and `organization_role` are mutable; `name` cannot be
changed. Archived service accounts cannot be updated; this returns 400.
To set `organization_role` to `admin` (even when unchanged), you may need an
interactive credential (a user OAuth token or a Console session). See
[Permissions and
constraints](../api-guides/manage-claude/wif-admin-api.md#permissions-and-constraints).

[Parameters, response and examples](beta/organization/service-accounts/update.md)

### Archive Service Account

**POST** `/v1/organizations/service_accounts/{service_account_id}/archive`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../api-guides/manage-claude/wif-admin-api.md).

Archive a service account.

Idempotent; re-archiving returns the service account with its original
`archived_at`. Rejected with 400 if any live (non-archived) federation
rule still targets this service account, same as issuer archival; archive
those rules first or change their target to another service account.

[Parameters, response and examples](beta/organization/service-accounts/archive.md)

## Beta › Organization › Service Accounts › Workspaces

### Add Workspace To Service Account

**POST** `/v1/organizations/service_accounts/{service_account_id}/workspaces`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../api-guides/manage-claude/wif-admin-api.md).

Add a service account to a workspace with the given `workspace_role`.

Mirror of `POST /workspaces/{workspace_id}/service_accounts`, addressed
from the service-account side; both create the same membership. If the
service account is already an explicit member of the workspace, its
`workspace_role` is replaced with the value supplied here. Archived
workspaces return 400. Archived service accounts cannot be added and are
rejected.

[Parameters, response and examples](beta/organization/service-accounts/workspaces/add.md)

### List Workspaces For Service Account

**GET** `/v1/organizations/service_accounts/{service_account_id}/workspaces`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../api-guides/manage-claude/wif-admin-api.md).

List the workspaces a service account is a member of.

Each entry includes the service account's `workspace_role` in that
workspace. Use `limit` and the `next_page` cursor to paginate. When the
service account has no explicit default-workspace membership, the
implicit (`implicit: true`) membership is returned as the first entry on
the first page; with `limit=1` the first page may return up to 2 entries
(the implicit entry plus one explicit membership) so a pagination cursor
can be derived. Memberships are returned only while
the service account is active. Without a `page` cursor, an archived
service account returns an empty list. A `page` cursor that does not
match an active membership returns a 400 invalid-request error. A cursor
stops matching when the membership is removed, the workspace is deleted,
or the service account is archived. Restart pagination from the first
page to recover.

[Parameters, response and examples](beta/organization/service-accounts/workspaces/list.md)

### Remove Workspace From Service Account

**DELETE** `/v1/organizations/service_accounts/{service_account_id}/workspaces/{workspace_id}`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../api-guides/manage-claude/wif-admin-api.md).

Remove a service account from a workspace.

Mirror of `DELETE /workspaces/{workspace_id}/service_accounts/{service_account_id}`,
addressed from the service-account side. Removal is idempotent (returns
200 even if the membership was already removed). A DELETE against the
implicit default-workspace membership returns 200 but is a no-op and the
membership persists; deleting an explicit default-workspace row reverts
to the implicit `workspace_user` membership. Archived workspaces return
400.

[Parameters, response and examples](beta/organization/service-accounts/workspaces/remove.md)

## Beta › Organization › External Storage

### Create External Storage

**POST** `/v1/organizations/external_storage`

Register a bucket in the organization's own cloud account. It is saved
as `pending_configuration` and verified when activated.

[Parameters, response and examples](beta/organization/external-storage/create.md)

### List External Storage

**GET** `/v1/organizations/external_storage`

List the organization's External Storage, newest first.

[Parameters, response and examples](beta/organization/external-storage/list.md)

### Get External Storage

**GET** `/v1/organizations/external_storage/{external_storage_id}`

Get one External Storage in the organization.

[Parameters, response and examples](beta/organization/external-storage/retrieve.md)

### Update External Storage

**POST** `/v1/organizations/external_storage/{external_storage_id}`

Rename External Storage or clear its name, in any status.

[Parameters, response and examples](beta/organization/external-storage/update.md)

### Delete External Storage

**DELETE** `/v1/organizations/external_storage/{external_storage_id}`

Delete External Storage. Storage that is pending configuration, available, or active
but never attached is deleted at once, unless an Enterprise Frontier Safeguards workspace
policy lists it. Other storage gets a 400 that says what to do next. On `draining`
storage that 400 can mean this delete started a removal that can't be undone. To check,
get the storage: if `status.removal_started` is true, delete it again later to finish.

[Parameters, response and examples](beta/organization/external-storage/delete.md)

### Activate External Storage

**POST** `/v1/organizations/external_storage/{external_storage_id}/activate`

Verify pending External Storage and make it available. Storage that is
already available, active or draining comes back unchanged, without any
check.

[Parameters, response and examples](beta/organization/external-storage/activate.md)

## Beta › Organization › Providers › Google › Projects › Data Controls

### Get Google-Managed Project Data Controls

**GET** `/v1/organizations/providers/google/projects/{project_number}/data_controls`

Get a Google Cloud project's encryption keys and storage buckets for Claude on Google Cloud's Agent Platform, with each region's status.

Your organization must have proved that it owns the project.

[Parameters, response and examples](beta/organization/providers/google/projects/data-controls/retrieve.md)

### Update Google-Managed Project Data Controls

**POST** `/v1/organizations/providers/google/projects/{project_number}/data_controls`

Turn a control on or off, or change the key or bucket set for a region. Controls and regions that you leave out stay as they are.

Your organization must have proved that it owns the project. Only one organization at a time can have controls turned on for a project.

**Requires a credential that identifies a user or a service account**: an OAuth access token with the `org:admin` scope, or an organization-scoped API key that belongs to a user or service account whose organization role can update these controls. The `admin`, `owner` and `primary_owner` roles can. An Admin API key gets a `403` error.

[Parameters, response and examples](beta/organization/providers/google/projects/data-controls/update.md)

## Beta › Organization › Users

### List Users

**GET** `/v1/organizations/users`

List the organization's members.

[Parameters, response and examples](beta/organization/users/list.md)

### Get User

**GET** `/v1/organizations/users/{user_id}`

Retrieve a member of the organization by user ID.

[Parameters, response and examples](beta/organization/users/retrieve.md)

### Update User

**POST** `/v1/organizations/users/{user_id}`

Update a member's organization role.

[Parameters, response and examples](beta/organization/users/update.md)

### Remove User

**DELETE** `/v1/organizations/users/{user_id}`

Remove a member from the organization.

[Parameters, response and examples](beta/organization/users/remove.md)

### Sign Out User

**POST** `/v1/organizations/users/{user_id}/sign_out`

Sign a member out of Claude everywhere, without removing them from the organization. This ends their sign-in sessions and removes their trusted devices wherever they use Claude, including other organizations and individual plans. It also ends the OAuth tokens issued to them for this organization, so apps such as Claude Code must sign in again.

A token can take up to an hour to stop working, though it almost always stops at once. The member keeps their role and can sign in again right away. To keep them out, remove them from the organization or, if your organization uses single sign-on, block them in your identity provider. Signing out does not end API keys, OAuth tokens that were not issued for this organization, or the member's Claude Code cloud sessions and routines.

You cannot sign out the organization's primary owner or the person your API key or token acts for, and a request to sign out another owner, a member with owner permissions, or a membership admin may be refused. A refused request returns a `400` or `403` error that says why. If the request returns `503`, send it again to finish; anything already ended stays ended.

Every request must include the beta header `anthropic-beta: admin-user-sign-out-2026-10-08`. A request without it returns `400`. Sign-out is in beta for Claude Enterprise organizations. In an organization where it is not enabled, a request returns `400` with `error_code` `organization_not_enrolled_in_beta`. In a Claude Enterprise organization, an API key needs the `write:members` scope; a key without it gets `403`.

[Parameters, response and examples](beta/organization/users/sign-out.md)

## Beta › Organization › Workspaces

### List Workspaces

**GET** `/v1/organizations/workspaces`

List Workspaces

[Parameters, response and examples](beta/organization/workspaces/list.md)

### Create Workspace

**POST** `/v1/organizations/workspaces`

Create Workspace

[Parameters, response and examples](beta/organization/workspaces/create.md)

### Get Workspace

**GET** `/v1/organizations/workspaces/{workspace_id}`

Get Workspace

[Parameters, response and examples](beta/organization/workspaces/retrieve.md)

### Update Workspace

**POST** `/v1/organizations/workspaces/{workspace_id}`

Update Workspace

[Parameters, response and examples](beta/organization/workspaces/update.md)

### Archive Workspace

**POST** `/v1/organizations/workspaces/{workspace_id}/archive`

Archive Workspace

[Parameters, response and examples](beta/organization/workspaces/archive.md)

## Beta › Organization › Workspaces › Rate Limits

### List Workspace Rate Limits

**GET** `/v1/organizations/workspaces/{workspace_id}/rate_limits`

List a workspace's rate limits.

By default, returns only the groups and limiter types that have a
workspace-level override. With `include_inherited=true`, returns every
group with organization-level limits the workspace can see, listing for
each the values it inherits from the organization as well as its own
overrides. Each value's `source` says which it is.

When `limit` is omitted, every matching entry is returned in a single
page; when `limit` truncates the result, follow `next_page` to fetch
the remaining entries.

[Parameters, response and examples](beta/organization/workspaces/rate-limits/list.md)

### Set Workspace Rate Limits

**POST** `/v1/organizations/workspaces/{workspace_id}/rate_limits/{rate_limit_id}`

Set or clear rate-limit overrides for one rate-limit group in a workspace.

Only the limiter types named in `limits` change: an integer `value` sets
that type's override and `null` clears it. Types not named keep their
current value. A value above the organization's own limit is stored, but
the organization limit still applies, so the lower of the two is
enforced.

Returns the targeted group's entry with this request applied, in the shape
`GET /v1/organizations/workspaces/{workspace_id}/rate_limits` returns.
Changes take effect within about an hour.

[Parameters, response and examples](beta/organization/workspaces/rate-limits/update.md)

## Beta › Organization › Workspaces › Members

### List Workspace Members

**GET** `/v1/organizations/workspaces/{workspace_id}/members`

List Workspace Members

[Parameters, response and examples](beta/organization/workspaces/members/list.md)

### Create Workspace Member

**POST** `/v1/organizations/workspaces/{workspace_id}/members`

Create Workspace Member

[Parameters, response and examples](beta/organization/workspaces/members/add.md)

### Get Workspace Member

**GET** `/v1/organizations/workspaces/{workspace_id}/members/{user_id}`

Get Workspace Member

[Parameters, response and examples](beta/organization/workspaces/members/retrieve.md)

### Update Workspace Member

**POST** `/v1/organizations/workspaces/{workspace_id}/members/{user_id}`

Update Workspace Member

[Parameters, response and examples](beta/organization/workspaces/members/update.md)

### Delete Workspace Member

**DELETE** `/v1/organizations/workspaces/{workspace_id}/members/{user_id}`

Delete Workspace Member

[Parameters, response and examples](beta/organization/workspaces/members/remove.md)

## Beta › Organization › Workspaces › Service Accounts

### List Service Account Workspace Members

**GET** `/v1/organizations/workspaces/{workspace_id}/service_accounts`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../api-guides/manage-claude/wif-admin-api.md).

List the service accounts that are members of a workspace.

Each entry includes the service account's `workspace_role`. Use `limit`
and the `next_page` cursor to paginate. Archived workspaces return 400;
use `GET /service_accounts/{id}/workspaces` to audit memberships of an
archived workspace. The implicit default-workspace membership is not
included in this list. Memberships of archived service accounts are
omitted from the results.

[Parameters, response and examples](beta/organization/workspaces/service-accounts/list.md)

### Create Service Account Workspace Member

**POST** `/v1/organizations/workspaces/{workspace_id}/service_accounts`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../api-guides/manage-claude/wif-admin-api.md).

Add a service account to a workspace with the given `workspace_role`.

The role determines what the service account can do in the workspace and
which workspace-scoped permissions it can be granted when authenticating
through federation. Every service account is already an implicit
`workspace_user` member of the default workspace; adding it explicitly
assigns a chosen role. If the service account is already an explicit
member of the workspace, its `workspace_role` is replaced with the
value supplied here. Archived workspaces return 400. Archived service
accounts cannot be added and are rejected.

[Parameters, response and examples](beta/organization/workspaces/service-accounts/add.md)

### Get Service Account Workspace Member

**GET** `/v1/organizations/workspaces/{workspace_id}/service_accounts/{service_account_id}`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../api-guides/manage-claude/wif-admin-api.md).

Retrieve a service account's membership in a workspace.

Returns the membership record, including the service account's
`workspace_role` in this workspace. Archived workspaces return 400. For
the default workspace, returns the implicit (`implicit: true`)
membership when no explicit membership exists; an explicitly added
membership is returned with its assigned role. An archived service
account returns 404.

[Parameters, response and examples](beta/organization/workspaces/service-accounts/retrieve.md)

### Update Service Account Workspace Member

**POST** `/v1/organizations/workspaces/{workspace_id}/service_accounts/{service_account_id}`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../api-guides/manage-claude/wif-admin-api.md).

Change a service account's role in a workspace.

The new `workspace_role` replaces the current one. Only explicit
memberships can be updated; to set a role on the implicit
default-workspace membership, add the service account explicitly with
`POST /workspaces/{workspace_id}/service_accounts`. Archived workspaces
return 400. Archived service accounts cannot be updated and are
rejected.

[Parameters, response and examples](beta/organization/workspaces/service-accounts/update.md)

### Delete Service Account Workspace Member

**DELETE** `/v1/organizations/workspaces/{workspace_id}/service_accounts/{service_account_id}`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../api-guides/manage-claude/wif-admin-api.md).

Remove a service account from a workspace.

Removal is idempotent (returns 200 even if the membership was already
removed). A DELETE against the implicit default-workspace membership
returns 200 but is a no-op and the membership persists; deleting an
explicit default-workspace row reverts to the implicit `workspace_user`
membership. Archived workspaces return 400.

[Parameters, response and examples](beta/organization/workspaces/service-accounts/remove.md)

## Beta › Organization › Rate Limits

### List Organization Rate Limits

**GET** `/v1/organizations/rate_limits`

List Messages API rate limits for your organization.

Each entry corresponds to one rate-limit group (either a model family
or an API-surface category such as the Message Batches API or the web
search tool) and contains the set of limiter values that apply to it.

When `limit` is omitted, every matching entry is returned in a single
page; when `limit` truncates the result, follow `next_page` to fetch
the remaining entries.

[Parameters, response and examples](beta/organization/rate-limits/list.md)

## Beta › Organization › Compliance Settings

### Get Compliance Settings

**GET** `/v1/organizations/compliance_settings`

Retrieve your organization's Compliance Settings.

Compliance Settings is a singleton resource: there is exactly one per
organization, addressed without an identifier. The `state` field reflects
whether the Compliance API is enabled. An organization with a parent
organization reads the state inherited from the parent's configuration.

[Parameters, response and examples](beta/organization/compliance-settings/retrieve.md)

### Update Compliance Settings

**POST** `/v1/organizations/compliance_settings`

Update your organization's Compliance Settings.

Setting `state` to `enabled` turns on the Compliance API and begins
capturing organization activity events. Setting it to `disabled` turns
both off. Access Transparency events are an exception: they are still
captured while the Compliance API is disabled, and the Compliance API
activity feed returns them once it is enabled again. `state` reflects
whether the Compliance API is enabled.

A request that sets `state` to its current value succeeds and leaves the
resource unchanged. Automated provisioning never disables compliance
settings.

A `disabled` request that would turn the Compliance API off can be refused
with a 400 error (`error_code` `compliance_api_in_use`) if the organization
has a feature that requires it. The error message says which feature.

[Parameters, response and examples](beta/organization/compliance-settings/update.md)

## Beta › Organization › IP Allowlist

### Get IP Allowlist

**GET** `/v1/organizations/ip_allowlist`

Retrieve the organization's IP allowlist and whether it is enforced.

**Accepted credentials:** in a Claude Enterprise organization, an organization-level Admin API key with the `read:ip_allowlist`, `write:ip_allowlist` or `read:org_audit` scope. In a Claude Console organization, an Admin API key, an OAuth access token with the `org:admin` scope, or a personal key or service account key that isn't scoped to a workspace and whose linked account has the admin role.

While the list is enforced and holds a range, a request from an address outside it returns `403`.

Every request must include the beta header `anthropic-beta: admin-ip-allowlist-2026-10-22`. A request without it, or from an organization not enabled for this beta, returns `404`. The IP Allowlist API is in beta and is available to Claude Enterprise and Claude Console organizations. It is not available to organizations managed through a cloud provider.

[Parameters, response and examples](beta/organization/ip-allowlist/retrieve.md)

### Replace IP Allowlist

**POST** `/v1/organizations/ip_allowlist`

Replace the organization's IP allowlist with a new list, in one atomic write. Ranges the request leaves out are removed. This does not turn enforcement on or off.

Send the `ip_ranges_version` from the read the change is based on. If the list has changed since then and the request would change it, the request returns `409` with the error code `ip_allowlist_version_mismatch`: read the list again, reapply your change to it, and send the new version.

While the list is enforced, it cannot be empty and must include the address the request comes from. Only that address is checked, so a replace can shut out your other systems. A change normally applies within about 15 minutes and can take longer. Until then, a removed range can still be accepted and an added one refused, so wait before you move traffic to a new range.

A request cannot grow the list past 1,000 ranges, and a new range can be no broader than `/8` in IPv4 or `/32` in IPv6. One request can add and remove up to 450 ranges in total, so make a larger change over several requests.

An SDK can retry a request by itself, so an error can follow an attempt that applied. Wait a few seconds and read the list before you retry.

**Accepted credentials:** in a Claude Enterprise organization, an organization-level Admin API key with the `write:ip_allowlist` scope. In a Claude Console organization, an Admin API key, an OAuth access token with the `org:admin` scope, or a personal key or service account key that isn't scoped to a workspace and whose linked account has the admin role.

While the list is enforced and holds a range, a request from an address outside it returns `403`.

Every request must include the beta header `anthropic-beta: admin-ip-allowlist-2026-10-22`. A request without it, or from an organization not enabled for this beta, returns `404`. The IP Allowlist API is in beta and is available to Claude Enterprise and Claude Console organizations. It is not available to organizations managed through a cloud provider.

[Parameters, response and examples](beta/organization/ip-allowlist/update.md)

## Beta › Organization › Usage Report

### Get Messages Usage Report

**GET** `/v1/organizations/usage_report/messages`

[Legacy] Get a report of your organization's Messages API usage, aggregated into time buckets.

This endpoint is part of the legacy Usage and Cost API. For new integrations, use [`GET /v1/organizations/analytics/usage`](beta/organization/analytics/usage/list.md) in the Usage and Cost Analytics API instead. To move an existing integration, see [Migrate from the Usage and Cost API](../api-guides/manage-claude/usage-cost-analytics-api.md#migrate-from-the-usage-and-cost-api).

[Parameters, response and examples](beta/organization/usage-report/retrieve-messages.md)

### Get Claude Code Usage Report

**GET** `/v1/organizations/usage_report/claude_code`

Retrieve daily aggregated usage metrics for Claude Code users.
Enables organizations to analyze developer productivity and build custom dashboards.

[Parameters, response and examples](beta/organization/usage-report/retrieve-claude-code.md)

## Beta › Organization › Cost Report

### Get Cost Report

**GET** `/v1/organizations/cost_report`

[Legacy] Get a report of your organization's Claude API costs in USD, aggregated into daily buckets.

This endpoint is part of the legacy Usage and Cost API. For new integrations, use [`GET /v1/organizations/analytics/cost`](beta/organization/analytics/cost/list.md) in the Usage and Cost Analytics API instead. To move an existing integration, see [Migrate from the Usage and Cost API](../api-guides/manage-claude/usage-cost-analytics-api.md#migrate-from-the-usage-and-cost-api).

[Parameters, response and examples](beta/organization/cost-report/retrieve.md)

## Beta › Organization › MCP Tunnels

### List Tunnels

**GET** `/v1/organizations/tunnels`

**Deprecated**

**Deprecated.** This Admin API endpoint is superseded by `/v1/tunnels` on the Claude API and will be removed after a migration window. New integrations should use [`/v1/tunnels`](beta/tunnels.md) with the `anthropic-beta: mcp-tunnels-2026-06-22` header and a WIF token carrying the `workspace:manage_tunnels` scope. Existing integrations continue to work with the `mcp-tunnels-2026-05-19` header and `org:manage_tunnels` scope during the migration window.

List the organization's tunnels.

Results span the caller's organization, ordered by creation time
(newest first). Use `workspace_id` to filter to a single workspace;
archived tunnels are excluded unless `include_archived` is set.

[Parameters, response and examples](beta/organization/mcp-tunnels/list.md)

### Get Tunnel

**GET** `/v1/organizations/tunnels/{tunnel_id}`

**Deprecated**

**Deprecated.** This Admin API endpoint is superseded by `/v1/tunnels` on the Claude API and will be removed after a migration window. New integrations should use [`/v1/tunnels`](beta/tunnels.md) with the `anthropic-beta: mcp-tunnels-2026-06-22` header and a WIF token carrying the `workspace:manage_tunnels` scope. Existing integrations continue to work with the `mcp-tunnels-2026-05-19` header and `org:manage_tunnels` scope during the migration window.

Retrieve a single tunnel in the caller's organization by ID.

[Parameters, response and examples](beta/organization/mcp-tunnels/retrieve.md)

### Archive Tunnel

**POST** `/v1/organizations/tunnels/{tunnel_id}/archive`

**Deprecated**

**Deprecated.** This Admin API endpoint is superseded by `/v1/tunnels` on the Claude API and will be removed after a migration window. New integrations should use [`/v1/tunnels`](beta/tunnels.md) with the `anthropic-beta: mcp-tunnels-2026-06-22` header and a WIF token carrying the `workspace:manage_tunnels` scope. Existing integrations continue to work with the `mcp-tunnels-2026-05-19` header and `org:manage_tunnels` scope during the migration window.

Archive a tunnel. Archival is irreversible.

Every non-archived certificate on the tunnel is archived in the same
operation, the hostname is retired and never re-allocated, and the
tunnel token is invalidated. Retrying against an already-archived
tunnel changes nothing and returns the tunnel.

[Parameters, response and examples](beta/organization/mcp-tunnels/archive.md)

### Reveal Tunnel Token

**POST** `/v1/organizations/tunnels/{tunnel_id}/reveal_token`

**Deprecated**

**Deprecated.** This Admin API endpoint is superseded by `/v1/tunnels` on the Claude API and will be removed after a migration window. New integrations should use [`/v1/tunnels`](beta/tunnels.md) with the `anthropic-beta: mcp-tunnels-2026-06-22` header and a WIF token carrying the `workspace:manage_tunnels` scope. Existing integrations continue to work with the `mcp-tunnels-2026-05-19` header and `org:manage_tunnels` scope during the migration window.

Return the tunnel's current connection token.

The value is fetched live on each call; Anthropic does not store it.
Repeated calls return the same value until the token is rotated.
Exposed as `POST` so the token does not appear in intermediary
access logs.

[Parameters, response and examples](beta/organization/mcp-tunnels/reveal-token.md)

### Rotate Tunnel Token

**POST** `/v1/organizations/tunnels/{tunnel_id}/rotate_token`

**Deprecated**

**Deprecated.** This Admin API endpoint is superseded by `/v1/tunnels` on the Claude API and will be removed after a migration window. New integrations should use [`/v1/tunnels`](beta/tunnels.md) with the `anthropic-beta: mcp-tunnels-2026-06-22` header and a WIF token carrying the `workspace:manage_tunnels` scope. Existing integrations continue to work with the `mcp-tunnels-2026-05-19` header and `org:manage_tunnels` scope during the migration window.

Invalidate the tunnel's current token for new connections and return a fresh value.

Established connections are not severed by rotation; a connector
restarted after rotation must use the new value. An optional
`reason` is captured for operational context.

[Parameters, response and examples](beta/organization/mcp-tunnels/rotate-token.md)

## Beta › Organization › MCP Tunnels › Tunnel Certificates

### Create Tunnel Certificate

**POST** `/v1/organizations/tunnels/{tunnel_id}/certificates`

**Deprecated**

**Deprecated.** This Admin API endpoint is superseded by `/v1/tunnels` on the Claude API and will be removed after a migration window. New integrations should use [`/v1/tunnels`](beta/tunnels.md) with the `anthropic-beta: mcp-tunnels-2026-06-22` header and a WIF token carrying the `workspace:manage_tunnels` scope. Existing integrations continue to work with the `mcp-tunnels-2026-05-19` header and `org:manage_tunnels` scope during the migration window.

Register a public CA certificate for the tunnel.

Anthropic verifies the gateway's server certificate against this CA
when it terminates the inner TLS session. The PEM body must contain
exactly one X.509 certificate and no private-key material. A tunnel
holds at most two non-archived certificates.

[Parameters, response and examples](beta/organization/mcp-tunnels/tunnel-certificates/create.md)

### List Tunnel Certificates

**GET** `/v1/organizations/tunnels/{tunnel_id}/certificates`

**Deprecated**

**Deprecated.** This Admin API endpoint is superseded by `/v1/tunnels` on the Claude API and will be removed after a migration window. New integrations should use [`/v1/tunnels`](beta/tunnels.md) with the `anthropic-beta: mcp-tunnels-2026-06-22` header and a WIF token carrying the `workspace:manage_tunnels` scope. Existing integrations continue to work with the `mcp-tunnels-2026-05-19` header and `org:manage_tunnels` scope during the migration window.

List the certificates registered on a tunnel.

Archived certificates are excluded unless `include_archived` is set.

[Parameters, response and examples](beta/organization/mcp-tunnels/tunnel-certificates/list.md)

### Get Tunnel Certificate

**GET** `/v1/organizations/tunnels/{tunnel_id}/certificates/{certificate_id}`

**Deprecated**

**Deprecated.** This Admin API endpoint is superseded by `/v1/tunnels` on the Claude API and will be removed after a migration window. New integrations should use [`/v1/tunnels`](beta/tunnels.md) with the `anthropic-beta: mcp-tunnels-2026-06-22` header and a WIF token carrying the `workspace:manage_tunnels` scope. Existing integrations continue to work with the `mcp-tunnels-2026-05-19` header and `org:manage_tunnels` scope during the migration window.

Retrieve a single certificate registered on a tunnel by ID.

[Parameters, response and examples](beta/organization/mcp-tunnels/tunnel-certificates/retrieve.md)

### Archive Tunnel Certificate

**POST** `/v1/organizations/tunnels/{tunnel_id}/certificates/{certificate_id}/archive`

**Deprecated**

**Deprecated.** This Admin API endpoint is superseded by `/v1/tunnels` on the Claude API and will be removed after a migration window. New integrations should use [`/v1/tunnels`](beta/tunnels.md) with the `anthropic-beta: mcp-tunnels-2026-06-22` header and a WIF token carrying the `workspace:manage_tunnels` scope. Existing integrations continue to work with the `mcp-tunnels-2026-05-19` header and `org:manage_tunnels` scope during the migration window.

Archive a certificate, removing it from the set Anthropic trusts for this tunnel.

The certificate record is retained. Archiving the last non-archived
certificate is permitted; the tunnel rejects MCP traffic until a new
certificate is added.

[Parameters, response and examples](beta/organization/mcp-tunnels/tunnel-certificates/archive.md)

## Beta › Organization › Analytics › Summaries

### Get Activity Summaries

**GET** `/v1/organizations/analytics/summaries`

Get organization-wide activity summaries for a date range.

Returns one entry per day from `starting_date` (inclusive) to `ending_date`
(exclusive) in `data`, the same `data` / `next_page` envelope as the other
analytics list endpoints; the series is currently returned in full, so
`next_page` is always null.
Data is typically available with a 1-day lag and may be revised by a few
percent over the following days: when `ending_date` is omitted it
defaults to the most recent available day + 1, so the last entry covers
the most recent available day. The series can be scoped to an RBAC group
via `filter[]=rbac_group_id:{id}`. Available to organizations on a Claude
Enterprise plan. Requires an API key with the `read:analytics` scope.

[Parameters, response and examples](beta/organization/analytics/summaries/list.md)

## Beta › Organization › Analytics › Users

### List User Activity

**GET** `/v1/organizations/analytics/users`

Get per-user activity for a given day, with cursor-based pagination.

Returns activity metrics for each user in the organization, sorted by email
address. Use `group_by[]` for per-RBAC-group aggregates, or `filter[]` to
scope results to specific members, groups, or a chat project. Available
to organizations on a Claude Enterprise plan. Requires an API key with
the `read:analytics` scope.

[Parameters, response and examples](beta/organization/analytics/users/list.md)

## Beta › Organization › Analytics › Apps › Chat › Projects

### Get Chat Project Usage

**GET** `/v1/organizations/analytics/apps/chat/projects`

Get per-project activity for a given day, with cursor-based pagination.

Returns activity metrics for each project in the organization, sorted by
project ID. Use `group_by[]` to break projects out per member or per RBAC
group, and `filter[]` to scope results; the parameter descriptions list the
supported dimensions. Available to organizations on a Claude Enterprise
plan. Requires an API key with the `read:analytics` scope.

[Parameters, response and examples](beta/organization/analytics/apps/chat/projects/list.md)

## Beta › Organization › Analytics › Projects

### Get Project Usage

**GET** `/v1/organizations/analytics/projects`

Get per-project activity for a given day, with cursor-based pagination.

Returns activity metrics for each project in the new projects experience,
sorted by project ID. Classic projects are reported by
`/apps/chat/projects` instead. Use `group_by[]` to break projects out per
member or per RBAC group, and `filter[]` to scope results; the parameter
descriptions list the supported dimensions. Available to organizations on
a Claude Enterprise plan. Requires an API key with the `read:analytics`
scope.

[Parameters, response and examples](beta/organization/analytics/projects/list.md)

## Beta › Organization › Analytics › Connectors

### Get Connector Usage

**GET** `/v1/organizations/analytics/connectors`

Get per-connector usage for a given day, with cursor-based pagination.

Returns connector usage metrics for the organization, sorted by connector
name. Connector names are normalized from their various sources — for
example, "Atlassian MCP server" and "mcp-atlassian" both appear as
"atlassian". Use `group_by[]` to break usage out per member, per RBAC
group, or per product surface, and `filter[]` to scope results; the
parameter descriptions list the supported dimensions. Available to
organizations on a Claude Enterprise plan. Requires an API key with the
`read:analytics` scope.

[Parameters, response and examples](beta/organization/analytics/connectors/list.md)

## Beta › Organization › Analytics › Plugins

### Get Plugin Usage

**GET** `/v1/organizations/analytics/plugins`

Get per-plugin install + invocation usage for a given day, with pagination.

Returns plugin usage metrics for the organization across Claude Code,
Cowork, and Chat and Cowork unified (Cowork's features inside claude.ai
chat), sorted by plugin name. The `plugin_name` value `third-party` is an
aggregate bucket, not a plugin: it collects plugin activity, from any
surface, for which the reporting client did not provide a plugin name — so
an organization's own plugins can contribute both to their own named rows
and to this bucket.

The `plugin_name` value `anthropic-skills` is usually not a plugin that
members installed. It collects use of skills that the Claude desktop app
adds to some of the Cowork and Claude Code sessions it runs, such as
Anthropic's built-in skills and skills enabled on a member's account.
Skills used in chat or in cloud sessions almost never add to this row. So
it can fall even when skill use does not, for example when work moves to
chat or cloud sessions after Chat and Cowork unified is turned on.

Skill use recorded without any plugin is in no `/plugins` row.
`third-party` does not collect it, because that row is for plugins whose
name was not provided. Outside those desktop sessions, this can include
skills enabled on a member's account. Use `/skills` to track skill use.

Use `group_by[]` to break usage out per member, per RBAC group, or per
product surface, and `filter[]` to scope results; the parameter
descriptions list the supported dimensions. Requires an API key with the
`read:analytics` scope. `starting_date` / `ending_date` select
range-rollup mode like `/skills`.

[Parameters, response and examples](beta/organization/analytics/plugins/list.md)

## Beta › Organization › Analytics › Skills

### Get Skill Usage

**GET** `/v1/organizations/analytics/skills`

Get per-skill usage for a given day, with cursor-based pagination.

Returns skill usage metrics for the organization, sorted by skill name.
Use `group_by[]` to break usage out per member, per RBAC group, or per
product surface, and `filter[]` to scope results; the parameter
descriptions list the supported dimensions. Available to organizations
on a Claude Enterprise plan. Requires an API key with the
`read:analytics` scope.

[Parameters, response and examples](beta/organization/analytics/skills/list.md)

## Beta › Organization › Analytics › Artifacts

### Get Artifact Activity

**GET** `/v1/organizations/analytics/artifacts`

Get artifact-creation activity for a given day, broken out by MIME type.

Returns the full (`artifact_type`, `is_shared`) cube for the organization;
`next_page` is null except for grouped queries, which paginate. The cube
can be broken out per product, per member, or per RBAC group via
`group_by[]`, and scoped via `filter[]`. Requires an API key with the
`read:analytics` scope.

[Parameters, response and examples](beta/organization/analytics/artifacts/list.md)

## Beta › Organization › Analytics › Usage

### Get Token Usage By Dimension

**GET** `/v1/organizations/analytics/usage`

Get token usage across a date range, broken out by dimension.

Returns one row per combination of the requested `group_by[]`
dimensions (and time bucket, when `time_bucket_width` is set) that has
usage in the range, ranked by the `order_by` metric or ordered by time
bucket; every combination is returned across pages. With no `group_by[]`
and no `time_bucket_width`, a single row aggregates the whole range.
Includes all usage, whether or not it is attributable to a seat user.
Requires an API key with the `read:analytics` scope, or an Admin API key.
This endpoint is in beta and is not available to organizations with HIPAA
readiness enabled: their API requests return a 400 error. A parent
organization's report across its child organizations leaves out the child
organizations that have HIPAA readiness enabled. If the parent has child
organizations and all of them have HIPAA readiness enabled, the request
returns a 400 error.

[Parameters, response and examples](beta/organization/analytics/usage/list.md)

## Beta › Organization › Analytics › Cost

### Get Cost By Dimension

**GET** `/v1/organizations/analytics/cost`

Get cost in USD across a date range, broken out by dimension.

Returns one row per combination of the requested `group_by[]`
dimensions (and time bucket, when `time_bucket_width` is set) that has
cost in the range, ranked by spend or ordered by time bucket; every
combination is returned across pages. With no `group_by[]` and no
`time_bucket_width`, a single row aggregates the whole range. Includes
all cost, whether or not it is attributable to a seat user. Requires an
API key with the `read:analytics` scope, or an Admin API key. This
endpoint is in beta and is not available to organizations with HIPAA
readiness enabled: their API requests return a 400 error. A parent
organization's report across its child organizations leaves out the child
organizations that have HIPAA readiness enabled. If the parent has child
organizations and all of them have HIPAA readiness enabled, the request
returns a 400 error.

[Parameters, response and examples](beta/organization/analytics/cost/list.md)

## Beta › Organization › Analytics › Usage Report

### Get Token Usage Over Time

**GET** `/v1/organizations/analytics/usage_report`

[Legacy] Get token usage over time across a date range.

Returns token usage bucketed by minute, hour, or day, optionally broken down by one or more `group_by[]` dimensions, such as product or model. Available to organizations on a Claude Enterprise plan. Requires an API key with the `read:analytics` scope.

This endpoint is one of the legacy Claude Enterprise usage and cost reports. For new integrations, use [`GET /v1/organizations/analytics/usage`](beta/organization/analytics/usage/list.md) in the Usage and Cost Analytics API instead. To move an existing integration, see [Migrate from the Claude Enterprise usage and cost reports](../api-guides/manage-claude/usage-cost-analytics-api.md#migrate-from-the-claude-enterprise-usage-and-cost-reports).

[Parameters, response and examples](beta/organization/analytics/usage-report/list.md)

## Beta › Organization › Analytics › User Usage Report

### Get Per-User Token Usage

**GET** `/v1/organizations/analytics/user_usage_report`

[Legacy] Get per-user token usage across a date range.

Returns usage per user, ranked by the chosen token metric; `group_by[]` or `bucket_width` splits a user across several rows. Use this to see which users consume the most tokens. Only usage attributed to a user account is included, so usage with no user account, such as Code Review usage and Claude Tag usage in Slack channels, is left out. Claude Tag one-to-one direct messages are included, with product `claude-tag`, only for members who have connected a Claude account. To see all usage by product, call `GET /v1/organizations/analytics/usage_report` with `group_by[]=product`. Available to organizations on a Claude Enterprise plan. Requires an API key with the `read:analytics` scope.

This endpoint is one of the legacy Claude Enterprise usage and cost reports. For new integrations, use [`GET /v1/organizations/analytics/usage`](beta/organization/analytics/usage/list.md) in the Usage and Cost Analytics API instead. To move an existing integration, see [Migrate from the Claude Enterprise usage and cost reports](../api-guides/manage-claude/usage-cost-analytics-api.md#migrate-from-the-claude-enterprise-usage-and-cost-reports).

[Parameters, response and examples](beta/organization/analytics/user-usage-report/list.md)

## Beta › Organization › Analytics › Cost Report

### Get Cost Over Time

**GET** `/v1/organizations/analytics/cost_report`

[Legacy] Get cost in USD over time across a date range.

Returns cost bucketed by minute, hour, or day, optionally broken down by one or more `group_by[]` dimensions, such as model or cost type. Available to organizations on a Claude Enterprise plan. Requires an API key with the `read:analytics` scope.

This endpoint is one of the legacy Claude Enterprise usage and cost reports. For new integrations, use [`GET /v1/organizations/analytics/cost`](beta/organization/analytics/cost/list.md) in the Usage and Cost Analytics API instead. To move an existing integration, see [Migrate from the Claude Enterprise usage and cost reports](../api-guides/manage-claude/usage-cost-analytics-api.md#migrate-from-the-claude-enterprise-usage-and-cost-reports).

[Parameters, response and examples](beta/organization/analytics/cost-report/list.md)

## Beta › Organization › Analytics › User Cost Report

### Get Per-User Cost

**GET** `/v1/organizations/analytics/user_cost_report`

[Legacy] Get per-user cost in USD across a date range.

Returns cost per user, ranked by spend; `group_by[]` or `bucket_width` splits a user across several rows. Use this to see which users account for the most cost. Only cost attributed to a user account is included, so cost with no user account, such as Code Review usage and Claude Tag usage in Slack channels, is left out. Claude Tag one-to-one direct messages are included, with product `claude-tag`, only for members who have connected a Claude account. To see all cost by product, call `GET /v1/organizations/analytics/cost_report` with `group_by[]=product`. Available to organizations on a Claude Enterprise plan. Requires an API key with the `read:analytics` scope.

This endpoint is one of the legacy Claude Enterprise usage and cost reports. For new integrations, use [`GET /v1/organizations/analytics/cost`](beta/organization/analytics/cost/list.md) in the Usage and Cost Analytics API instead. To move an existing integration, see [Migrate from the Claude Enterprise usage and cost reports](../api-guides/manage-claude/usage-cost-analytics-api.md#migrate-from-the-claude-enterprise-usage-and-cost-reports).

[Parameters, response and examples](beta/organization/analytics/user-cost-report/list.md)

## Beta › Organization › Spend Limits

### Set Spend Limit

**POST** `/v1/organizations/spend_limits`

Set a spend limit.

Upsert keyed on (scope, period): setting a limit that already exists
overwrites it in place. A Claude Enterprise organization sets `user`
limits. Its seat-tier, group, and organization-level defaults are configured
in claude.ai. A Claude Console organization sets `organization` and
`workspace` limits, which are monthly and always carry an amount. Setting those
limits is in an early access preview. To request access, contact your
Anthropic account team.

[Parameters, response and examples](beta/organization/spend-limits/set.md)

### Get Spend Limit

**GET** `/v1/organizations/spend_limits/{spend_limit_id}`

Retrieve a spend limit by ID.

[Parameters, response and examples](beta/organization/spend-limits/retrieve.md)

### Delete Spend Limit

**DELETE** `/v1/organizations/spend_limits/{spend_limit_id}`

Delete a spend limit.

For a Claude Enterprise organization, this deletes a per-user override, and
the member falls back to any inherited spend limit at that period. Its
seat-tier, group, and organization-level rows cannot be deleted via this
endpoint. A Claude Console organization deletes its organization and
workspace limits, but not its `usage_tier` limit. Deleting organization and
workspace limits through the API is in an early access preview.

[Parameters, response and examples](beta/organization/spend-limits/delete.md)

### List Spend Limits

**GET** `/v1/organizations/spend_limits`

List the organization's spend limits.

A Claude Console organization's limits, including any read-only `usage_tier`
limit, come newest first. Listing them is in an early access preview. To
request access, contact your Anthropic account team. A Claude Enterprise
organization's limits are grouped by scope type, in the order `organization`,
`seat_tier`, `rbac_group`, `organization_service`, `user`; within a type they
come in a fixed order that is not creation order.

[Parameters, response and examples](beta/organization/spend-limits/list.md)

## Beta › Organization › Spend Limits › Effective

### List Effective Spend Limits

**GET** `/v1/organizations/spend_limits/effective`

List each member's effective spend limit and period-to-date spend.

Returns one row per (member, period) the member resolves a spend limit
for, with the `source` scope the spend limit was inherited from.
Paginates by member, so a member's periods never split across pages.
Supported for Claude Enterprise organizations only, not for Claude Console
organizations.

[Parameters, response and examples](beta/organization/spend-limits/effective/list.md)

## Beta › Organization › Spend Limits › Increase Requests

### List Spend Limit Increase Requests

**GET** `/v1/organizations/spend_limit_increase_requests`

List spend limit increase requests, most recent first.

Pending requests include a live `spend_summary` for the requester.
Requests whose requester is no longer a member are excluded.

[Parameters, response and examples](beta/organization/spend-limits/increase-requests/list.md)

### Get Spend Limit Increase Request

**GET** `/v1/organizations/spend_limit_increase_requests/{spend_limit_increase_request_id}`

Retrieve a spend limit increase request.

While `pending`, the response includes a live `spend_summary` for the
requester at the request's period.

[Parameters, response and examples](beta/organization/spend-limits/increase-requests/retrieve.md)

### Approve Spend Limit Increase Request

**POST** `/v1/organizations/spend_limit_increase_requests/{spend_limit_increase_request_id}/approve`

Approve a pending spend limit increase request.

Writes a per-user spend limit at `amount` for the requester and
transitions the request to `approved`. `period` defaults to the period
the member was blocked on. Anthropic emails the requester unless
`suppress_notification` is set.

[Parameters, response and examples](beta/organization/spend-limits/increase-requests/approve.md)

### Deny Spend Limit Increase Request

**POST** `/v1/organizations/spend_limit_increase_requests/{spend_limit_increase_request_id}/deny`

Deny a pending spend limit increase request.

Idempotent on `denied`; denying an already-`approved` request returns
400. Anthropic emails the requester unless `suppress_notification` is set.

[Parameters, response and examples](beta/organization/spend-limits/increase-requests/deny.md)

## Beta › Organization › RBAC Groups

### Create RBAC Group

**POST** `/v1/organizations/rbac_groups`

Create an RBAC Group in the Claude Enterprise tenant. Groups created via the API have source type `"direct"`.

The RBAC Groups API is available to Claude Enterprise organizations only.

[Parameters, response and examples](beta/organization/rbac-groups/create.md)

### List RBAC Groups

**GET** `/v1/organizations/rbac_groups`

List RBAC Groups in the Claude Enterprise tenant.

The RBAC Groups API is available to Claude Enterprise organizations only.

[Parameters, response and examples](beta/organization/rbac-groups/list.md)

### Get RBAC Group

**GET** `/v1/organizations/rbac_groups/{rbac_group_id}`

Retrieve an RBAC Group by ID.

The RBAC Groups API is available to Claude Enterprise organizations only.

[Parameters, response and examples](beta/organization/rbac-groups/retrieve.md)

### Update RBAC Group

**POST** `/v1/organizations/rbac_groups/{rbac_group_id}`

Update an RBAC Group's name. Groups provisioned by an identity provider (source type `"scim"`) cannot be modified via the API.

The RBAC Groups API is available to Claude Enterprise organizations only.

[Parameters, response and examples](beta/organization/rbac-groups/update.md)

### Delete RBAC Group

**DELETE** `/v1/organizations/rbac_groups/{rbac_group_id}`

Delete an RBAC Group. Groups provisioned by an identity provider (source type `"scim"`) cannot be deleted via the API while a directory is connected.

The RBAC Groups API is available to Claude Enterprise organizations only.

[Parameters, response and examples](beta/organization/rbac-groups/delete.md)

## Beta › Organization › RBAC Groups › Members

### List RBAC Group Members

**GET** `/v1/organizations/rbac_groups/{rbac_group_id}/members`

List members of an RBAC Group.

The RBAC Groups API is available to Claude Enterprise organizations only.

[Parameters, response and examples](beta/organization/rbac-groups/members/list.md)

### Add RBAC Group Member

**POST** `/v1/organizations/rbac_groups/{rbac_group_id}/members`

Add a User to an RBAC Group. Membership of groups provisioned by an identity provider (source type `"scim"`) cannot be modified via the API.

The RBAC Groups API is available to Claude Enterprise organizations only.

[Parameters, response and examples](beta/organization/rbac-groups/members/add.md)

### Remove RBAC Group Member

**DELETE** `/v1/organizations/rbac_groups/{rbac_group_id}/members/{user_id}`

Remove a User from an RBAC Group. Membership of groups provisioned by an identity provider (source type `"scim"`) cannot be modified via the API.

The RBAC Groups API is available to Claude Enterprise organizations only.

[Parameters, response and examples](beta/organization/rbac-groups/members/remove.md)

## Beta › Organization › RBAC Roles

### List RBAC Roles

**GET** `/v1/organizations/rbac_roles`

List RBAC Roles in the organization.

The RBAC Roles API is available to Claude Enterprise organizations only.

[Parameters, response and examples](beta/organization/rbac-roles/list.md)

### Get RBAC Role

**GET** `/v1/organizations/rbac_roles/{rbac_role_id}`

Retrieve an RBAC Role by ID.

The RBAC Roles API is available to Claude Enterprise organizations only.

[Parameters, response and examples](beta/organization/rbac-roles/retrieve.md)

## Beta › Organization › RBAC Roles › Permissions

### List RBAC Role Permissions

**GET** `/v1/organizations/rbac_roles/{rbac_role_id}/permissions`

List the permissions an RBAC Role grants.

The RBAC Roles API is available to Claude Enterprise organizations only.

[Parameters, response and examples](beta/organization/rbac-roles/permissions/list.md)

## Beta › Organization › Plugins

### Create Plugin

**POST** `/v1/organizations/plugins`

Create an organization-owned Plugin and its first version by uploading the
version's files.

The upload is `multipart/form-data`: the version's files (`files`, each part sent
as `files[]`), with an optional `marketplace_id` and `release_notes`. The manifest's `name` becomes the
Plugin's `name`, and `display_name`, `description` and `manifest_version` come
from the manifest too.

`name` may contain lowercase letters (from any alphabet), digits, and hyphens, up
to 64 characters. Uppercase letters, spaces, underscores, and other punctuation are
rejected.

The `name` must be unique within the marketplace: a name already taken
returns a 409 with `error_code` `plugin_name_taken` and, when a Plugin holds it,
that Plugin's ID in `details.plugin_id`. A Plugin going into the organization's
library marketplace is also refused with a 409 when one of its skills has the name of
an organization skill that this API does not list: `error_code`
`skill_name_taken`, with that name in `details.skill_name`; rename the skill, or
remove the organization skill in claude.ai. A 503 with `error_code`
`registration_pending` means the Plugin and its version were stored (their IDs are
in `details`) but are not yet usable in claude.ai: do not retry the create (the
retry would return `plugin_name_taken`); create a version on the stored Plugin
instead, which completes it.

For a worked example, see [Create a plugin](../api-guides/manage-claude/plugins-api.md#create-a-plugin)
in the Plugins API guide.

**Accepted credentials:** an Admin API key with the `write:plugins` scope.

**Rate limit:** 60 requests per minute per organization, shared by all Plugins API requests that create, change, or delete something.

The `anthropic-beta: ce-plugins-2026-09-01` header is accepted but not required. A request without it must send `anthropic-version`. The Plugins API is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/plugins/create.md)

### Get Plugin

**GET** `/v1/organizations/plugins/{plugin_id}`

Retrieve a Plugin by ID.

**Accepted credentials:** an Admin API key with the `read:plugins` or `read:org_audit` scope, or a Compliance Access Key with the `read:compliance_org_data` scope. That scope is accepted only while the Compliance API is enabled.

**Rate limit:** 300 requests per minute for the organization the key was created in (the parent organization, if the key has no organization of its own), shared by all Plugins API `GET` and validation requests.

The `anthropic-beta: ce-plugins-2026-09-01` header is accepted but not required. A request without it must send `anthropic-version`. The Plugins API is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/plugins/retrieve.md)

### Update Plugin

**POST** `/v1/organizations/plugins/{plugin_id}`

Change which stored version of an organization-owned Plugin is served to members,
for example to roll back to an earlier one. This pins the served version: later
uploads through this API are stored but no longer change what is served, and pinning
cannot currently be undone, here or in claude.ai.

A version from claude.ai might still change what is served: see [Versions and the served version](../api-guides/manage-claude/plugins-api.md#versions-and-the-served-version)
in the Plugins API guide.

Pass the version as `served_version_id`: an earlier one to roll back, a later one to
start serving a version that was stored without being served, or the one already
served to pin it without changing what is served. No new version is created.

When the organization has content scanning enabled, a version whose
`content_scan.status` is `processing` is refused with a 409 (`error_code`
`scan_pending`; retry once the scan finishes). A version whose `content_scan.status`
is `errored`, or whose `content_scan.assessment` is `fail` or `unknown`, is refused
with a 400 (`error_code` `scan_failed`); a `warn` is accepted. If the scan outcome
cannot be read at that moment, the request fails with a retryable 503 instead.
When the Plugin is in the organization's
library marketplace, a version other than the one served is also refused with a 409
when it would add a skill with the name of an organization skill that this API does
not list: `error_code` `skill_name_taken`, with that name in
`details.skill_name`. A member-owned Plugin cannot be updated here (403).

This endpoint does not write installation settings; they are written at
`/v1/organizations/plugins/{plugin_id}/installation_settings/{target}`.

**Accepted credentials:** an Admin API key with the `write:plugins` scope.

**Rate limit:** 60 requests per minute per organization, shared by all Plugins API requests that create, change, or delete something.

The `anthropic-beta: ce-plugins-2026-09-01` header is accepted but not required. A request without it must send `anthropic-version`. The Plugins API is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/plugins/update.md)

### List Plugins

**GET** `/v1/organizations/plugins`

List the Plugins created under the organization, newest first: those in the
organization's own plugin marketplaces and those in members' personal plugin
marketplaces.

Plugins in members' personal marketplaces are listed with the same detail as the
organization's own, and their files can be downloaded through the version archive
endpoint. Those downloads can be recorded on the Compliance API activity feed; the
version archive endpoint says when.

**Accepted credentials:** an Admin API key with the `read:plugins` or `read:org_audit` scope, or a Compliance Access Key with the `read:compliance_org_data` scope. That scope is accepted only while the Compliance API is enabled.

**Rate limit:** 300 requests per minute for the organization the key was created in (the parent organization, if the key has no organization of its own), shared by all Plugins API `GET` and validation requests.

The `anthropic-beta: ce-plugins-2026-09-01` header is accepted but not required. A request without it must send `anthropic-version`. The Plugins API is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/plugins/list.md)

### Delete Plugin

**DELETE** `/v1/organizations/plugins/{plugin_id}`

Permanently delete a Plugin and every version it holds, exactly as when an
administrator deletes it in claude.ai. The Plugin may belong to the organization or
to a member, including a member who has since left the organization. Do not delete a
Plugin only because your pipeline did not create it: a member or an administrator
might have added it in claude.ai.

An organization-owned Plugin's installation settings go with it; a member-owned
Plugin's shares are withdrawn and its owner no longer has it.

To take an organization-owned Plugin out of use reversibly, set its
organization-wide installation setting to `not_available` instead (and
remove or change any group settings, which override it for their members). Only a
Plugin in a `manual` marketplace can be deleted here; one synchronized from a
repository is removed by removing it from the repository (400).

**Accepted credentials:** an Admin API key with the `write:plugins` scope.

**Rate limit:** 60 requests per minute per organization, shared by all Plugins API requests that create, change, or delete something.

The `anthropic-beta: ce-plugins-2026-09-01` header is accepted but not required. A request without it must send `anthropic-version`. The Plugins API is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/plugins/delete.md)

## Beta › Organization › Plugins › Versions

### Create Plugin Version

**POST** `/v1/organizations/plugins/{plugin_id}/versions`

Add a version to an organization-owned Plugin by uploading the new version's
files; it becomes the version served to members unless the Plugin's served version
has been pinned.

The upload is the same `multipart/form-data` as creating a Plugin: the version's
files (`files`, each part sent as `files[]`) and optional `release_notes`. The uploaded manifest's `name`
must equal the Plugin's `name`. Returns the stored version; read the Plugin back to
see which version it serves.

Only a Plugin in a `manual` marketplace takes uploads; a Plugin synchronized from
a repository gets its versions from the repository. When the Plugin is in the
organization's library marketplace, a version that adds a skill with the name of an
organization skill that this API does not list is refused with a 409: `error_code`
`skill_name_taken`, with that name in `details.skill_name`. A 503 with `error_code`
`registration_pending` means the version was stored but is not yet usable; a later
version create on the Plugin completes it.

For a worked example, see [Create a version](../api-guides/manage-claude/plugins-api.md#create-a-version)
in the Plugins API guide.

**Accepted credentials:** an Admin API key with the `write:plugins` scope.

**Rate limit:** 60 requests per minute per organization, shared by all Plugins API requests that create, change, or delete something.

The `anthropic-beta: ce-plugins-2026-09-01` header is accepted but not required. A request without it must send `anthropic-version`. The Plugins API is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/plugins/versions/create.md)

### List Plugin Versions

**GET** `/v1/organizations/plugins/{plugin_id}/versions`

List a Plugin's versions, newest first.

The first item of the first page is the version the Plugin's `latest_version_id`
refers to.

**Accepted credentials:** an Admin API key with the `read:plugins` or `read:org_audit` scope, or a Compliance Access Key with the `read:compliance_org_data` scope. That scope is accepted only while the Compliance API is enabled.

**Rate limit:** 300 requests per minute for the organization the key was created in (the parent organization, if the key has no organization of its own), shared by all Plugins API `GET` and validation requests.

The `anthropic-beta: ce-plugins-2026-09-01` header is accepted but not required. A request without it must send `anthropic-version`. The Plugins API is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/plugins/versions/list.md)

### Get Plugin Version

**GET** `/v1/organizations/plugins/{plugin_id}/versions/{version}`

Retrieve one version of a Plugin by its ID, or the Plugin's newest version.

**Accepted credentials:** an Admin API key with the `read:plugins` or `read:org_audit` scope, or a Compliance Access Key with the `read:compliance_org_data` scope. That scope is accepted only while the Compliance API is enabled.

**Rate limit:** 300 requests per minute for the organization the key was created in (the parent organization, if the key has no organization of its own), shared by all Plugins API `GET` and validation requests.

The `anthropic-beta: ce-plugins-2026-09-01` header is accepted but not required. A request without it must send `anthropic-version`. The Plugins API is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/plugins/versions/retrieve.md)

### Download Plugin Version Archive

**GET** `/v1/organizations/plugins/{plugin_id}/versions/{version}/content`

Download one version's `.zip` archive, exactly as stored. Downloads of Plugins from
members' personal plugin marketplaces can be recorded on the Compliance API activity
feed.

The response body is the archive (`Content-Type: application/zip`), sent as an
attachment whose filename is derived from the Plugin's name; name saved files from
the IDs in the request path, since that filename is not unique.

**Accepted credentials:** an Admin API key with the `read:plugins` or `read:org_audit` scope, or a Compliance Access Key with the `read:compliance_org_data` scope. That scope is accepted only while the Compliance API is enabled.

Every read scope above (`read:plugins`, `read:org_audit`, and
`read:compliance_org_data`) can download the files of plugins in members' personal
marketplaces, including files that claude.ai's admin settings do not show, and a
`read:org_audit` or `read:compliance_org_data` key created for all of your parent
organization's linked organizations can do this in any organization under it that has
access to this API, by passing `organization_id`. The Compliance API activity feed can
record such a download as a `claude_plugin_archive_accessed` event, which identifies
the key, the plugin, the version, and the member. It does so only while activity
events are captured for the plugin's organization, and a record is not guaranteed even
then. The files are served whether or not the download is recorded. Downloads of
organization-owned plugins are not recorded.

**Rate limit:** 300 requests per minute for the organization the key was created in (the parent organization, if the key has no organization of its own), shared by all Plugins API `GET` and validation requests.

The `anthropic-beta: ce-plugins-2026-09-01` header is accepted but not required. A request without it must send `anthropic-version`. The Plugins API is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/plugins/versions/download.md)

## Beta › Organization › Plugins › Installation Settings

### List Plugin Installation Settings

**GET** `/v1/organizations/plugins/{plugin_id}/installation_settings`

List an organization-owned Plugin's installation settings, which say which
members it is for, most recently created first.

The list holds the Plugin's own organization-wide setting (absent while the Plugin
inherits its marketplace's default) and each RBAC Group's own setting. A
member-owned Plugin has shares instead, so this path returns 404 for one.

**Accepted credentials:** an Admin API key with the `read:plugins` or `read:org_audit` scope, or a Compliance Access Key with the `read:compliance_org_data` scope. That scope is accepted only while the Compliance API is enabled.

**Rate limit:** 300 requests per minute for the organization the key was created in (the parent organization, if the key has no organization of its own), shared by all Plugins API `GET` and validation requests.

The `anthropic-beta: ce-plugins-2026-09-01` header is accepted but not required. A request without it must send `anthropic-version`. The Plugins API is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/plugins/installation-settings/list.md)

### Set Plugin Installation Setting

**POST** `/v1/organizations/plugins/{plugin_id}/installation_settings/{target}`

Set or change an organization-owned Plugin's installation setting for the whole
organization or for one RBAC Group.

Writing the value a target already holds of its own changes nothing.

A member-owned Plugin has shares instead of installation settings, so this path
returns 404 for one.

Send a Plugin's installation-setting writes one at a time. If several writes for the
same Plugin arrive at the same time, the server handles them one after another and
can answer some of them with `503` instead of applying them. That `503` carries
`x-should-retry: true`, and the write is safe to repeat: wait a second or two, then
send it again.

**Accepted credentials:** an Admin API key with the `write:plugins` scope.

**Rate limit:** 60 requests per minute per organization, shared by all Plugins API requests that create, change, or delete something.

The `anthropic-beta: ce-plugins-2026-09-01` header is accepted but not required. A request without it must send `anthropic-version`. The Plugins API is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/plugins/installation-settings/update.md)

### Remove Plugin Installation Setting

**DELETE** `/v1/organizations/plugins/{plugin_id}/installation_settings/{target}`

Remove an organization-owned Plugin's own installation setting for the whole
organization or for one RBAC Group.

Removing the `organization` target returns the Plugin to its marketplace's default
installation setting and leaves the groups' settings in place. Removing a group's
setting makes the group's members fall back to the Plugin's organization-wide setting
or to the settings of their other groups.

A target that holds no setting of its own returns 404 (a Plugin that already inherits
its marketplace's default holds no `organization` setting), and so does a member-owned
Plugin.

A removal counts as one of the Plugin's installation-setting writes: send all of those
writes one at a time. If several arrive for the same Plugin at the same time, the server
handles them one after another and can answer some of them with `503` and
`x-should-retry: true` instead of applying them; wait a second or two and send the
removal again. A `404` on the repeat means the setting is already gone.

**Accepted credentials:** an Admin API key with the `write:plugins` scope.

**Rate limit:** 60 requests per minute per organization, shared by all Plugins API requests that create, change, or delete something.

The `anthropic-beta: ce-plugins-2026-09-01` header is accepted but not required. A request without it must send `anthropic-version`. The Plugins API is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/plugins/installation-settings/remove.md)

## Beta › Organization › Plugins › Shares

### List Plugin Shares

**GET** `/v1/organizations/plugins/{plugin_id}/shares`

List the shares the owner of a member-owned Plugin has given — to every member of
the organization, to an RBAC Group, or to one member — most recently granted first.

Shares are read-only in this API: members give and withdraw them in claude.ai. The
Plugin's `owner` gave each share listed. An organization-owned Plugin has installation
settings instead of shares, so this path returns 404 for one.

**Accepted credentials:** an Admin API key with the `read:plugins` or `read:org_audit` scope, or a Compliance Access Key with the `read:compliance_org_data` scope. That scope is accepted only while the Compliance API is enabled.

**Rate limit:** 300 requests per minute for the organization the key was created in (the parent organization, if the key has no organization of its own), shared by all Plugins API `GET` and validation requests.

The `anthropic-beta: ce-plugins-2026-09-01` header is accepted but not required. A request without it must send `anthropic-version`. The Plugins API is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/plugins/shares/list.md)

## Beta › Organization › Plugin Marketplaces

### List Plugin Marketplaces

**GET** `/v1/organizations/plugin_marketplaces`

List the plugin marketplaces Plugins live in, newest first: the organization's own
and its members' personal ones.

Plugin marketplaces are created, connected to a repository and deleted in
claude.ai, not through this API. The organization's library marketplace, the
organization-owned `manual` marketplace that uploads go to when no marketplace is
named, is created the first time something is put in it and is listed from then on.

**Accepted credentials:** an Admin API key with the `read:plugins` or `read:org_audit` scope, or a Compliance Access Key with the `read:compliance_org_data` scope. That scope is accepted only while the Compliance API is enabled.

**Rate limit:** 300 requests per minute for the organization the key was created in (the parent organization, if the key has no organization of its own), shared by all Plugins API `GET` and validation requests.

The `anthropic-beta: ce-plugins-2026-09-01` header is accepted but not required. A request without it must send `anthropic-version`. The Plugins API is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/plugin-marketplaces/list.md)

### Get Plugin Marketplace

**GET** `/v1/organizations/plugin_marketplaces/{marketplace_id}`

Retrieve a plugin marketplace by ID.

**Accepted credentials:** an Admin API key with the `read:plugins` or `read:org_audit` scope, or a Compliance Access Key with the `read:compliance_org_data` scope. That scope is accepted only while the Compliance API is enabled.

**Rate limit:** 300 requests per minute for the organization the key was created in (the parent organization, if the key has no organization of its own), shared by all Plugins API `GET` and validation requests.

The `anthropic-beta: ce-plugins-2026-09-01` header is accepted but not required. A request without it must send `anthropic-version`. The Plugins API is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/plugin-marketplaces/retrieve.md)

### Update Plugin Marketplace

**POST** `/v1/organizations/plugin_marketplaces/{marketplace_id}`

Set the default installation setting of one of the organization's own plugin
marketplaces. Every Plugin in it without a setting of its own gets this default as
its organization-wide setting, including Plugins added later.

Pass it as `default_installation_preference`. A member's personal marketplace
cannot be updated here (403).

**Accepted credentials:** an Admin API key with the `write:plugins` scope.

**Rate limit:** 60 requests per minute per organization, shared by all Plugins API requests that create, change, or delete something.

The `anthropic-beta: ce-plugins-2026-09-01` header is accepted but not required. A request without it must send `anthropic-version`. The Plugins API is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/plugin-marketplaces/update.md)

### Validate Plugin Marketplace Repository

**POST** `/v1/organizations/plugin_marketplaces/validate_repository`

Check whether a plugin marketplace held in a public GitHub repository would
synchronize into claude.ai, without connecting or storing it.

To check a `.zip` of the marketplace directory instead, use Validate Plugin Marketplace Archive.

The report says whether `marketplace.json` is well-formed, which plugins a
synchronization would skip and why, and which plugins have warnings. A repository that is missing, private, or has no such branch or commit is reported, not refused: the response is a report with `valid: false`.
Plugin sources outside the marketplace
are fetched anonymously from GitHub, so a private one is reported as not found or as
needing a GitHub sign-in; a source on any other host is not fetched here, and the
report notes that it will be checked when the marketplace actually synchronizes.

Nothing is recorded on the Compliance API activity feed.

For a worked example, see [Validate marketplace content](../api-guides/manage-claude/plugins-api.md#validate-marketplace-content)
in the Plugins API guide.

**Accepted credentials:** an Admin API key with the `read:plugins` or `write:plugins` scope; `read:org_audit` and `read:compliance_org_data` do not grant it.

**Rate limit:** 10 requests per minute per organization, shared by both validation endpoints. Each request also counts toward the 300 per minute that Plugins API `GET` requests share.

The `anthropic-beta: ce-plugins-2026-09-01` header is accepted but not required. A request without it must send `anthropic-version`. The Plugins API is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/plugin-marketplaces/validate-repository.md)

### Validate Plugin Marketplace Archive

**POST** `/v1/organizations/plugin_marketplaces/validate_archive`

Check whether a plugin marketplace, uploaded as a `.zip` of the marketplace
directory, would synchronize into claude.ai, without connecting or storing it.

To check a public GitHub repository instead, use Validate Plugin Marketplace Repository.

The report says whether `marketplace.json` is well-formed, which plugins a
synchronization would skip and why, and which plugins have warnings. An archive that cannot be read as a marketplace is reported, not refused: the response is a report with `valid: false`.
Plugin sources outside the marketplace
are fetched anonymously from GitHub, so a private one is reported as not found or as
needing a GitHub sign-in; a source on any other host is not fetched here, and the
report notes that it will be checked when the marketplace actually synchronizes.

Nothing is recorded on the Compliance API activity feed.

For a worked example, see [Validate marketplace content](../api-guides/manage-claude/plugins-api.md#validate-marketplace-content)
in the Plugins API guide.

**Accepted credentials:** an Admin API key with the `read:plugins` or `write:plugins` scope; `read:org_audit` and `read:compliance_org_data` do not grant it.

**Rate limit:** 10 requests per minute per organization, shared by both validation endpoints. Each request also counts toward the 300 per minute that Plugins API `GET` requests share.

The `anthropic-beta: ce-plugins-2026-09-01` header is accepted but not required. A request without it must send `anthropic-version`. The Plugins API is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/plugin-marketplaces/validate-archive.md)

## Beta › Organization › Academy › Enrollments

### List Academy Enrollments

**GET** `/v1/organizations/academy/enrollments`

List the Academy Enrollments of the organization's members. Each one shows a member's progress in one Claude Academy course.

The list includes only current members' enrollments that count toward the organization. An enrollment usually counts toward the organization that the member was signed in to when they enrolled. An enrollment can leave the list without notice, such as when a member leaves the organization or deletes their Claude Academy data.

**Accepted credentials:** an Admin API key with the `read:academy` scope.

This endpoint is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/academy/enrollments/list.md)

## Beta › Organization › Connectors

### List Connectors

**GET** `/v1/organizations/connectors`

List the organization's Connectors, the most recently added first.

A Connector is a remote MCP server the organization has added for its members: from
the connector directory in claude.ai, as a custom connector by URL, by approving a
Connector Request, or added by Anthropic (see `created_by`). A removed connector is not
listed. `enabled` is the owner's on/off switch, and `tool_policies` are the most the
owner lets members allow for each tool, with `*` as the connector-wide default. What
each RBAC Role grants for a connector is on the List Connector RBAC Roles endpoint.

**Accepted credentials:** an Admin API key with the `read:connectors` or `read:org_audit` scope, or a Compliance Access Key with the `read:compliance_org_data` scope. That scope is accepted only while the Compliance API is enabled.

Every request must include the beta header `anthropic-beta: ce-connectors-2026-09-16`. A request without it returns `404`, exactly as if the endpoint did not exist. The Connectors API is in beta and is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/connectors/list.md)

### Get Connector

**GET** `/v1/organizations/connectors/{connector_id}`

Retrieve one of the organization's Connectors by ID.

A connector the organization has removed returns `404`.

**Accepted credentials:** an Admin API key with the `read:connectors` or `read:org_audit` scope, or a Compliance Access Key with the `read:compliance_org_data` scope. That scope is accepted only while the Compliance API is enabled.

Every request must include the beta header `anthropic-beta: ce-connectors-2026-09-16`. A request without it returns `404`, exactly as if the endpoint did not exist. The Connectors API is in beta and is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/connectors/retrieve.md)

## Beta › Organization › Connectors › RBAC Roles

### List Connector RBAC Roles

**GET** `/v1/organizations/connectors/{connector_id}/rbac_roles`

List what each of the organization's RBAC Roles grants for one Connector.

There is one entry per RBAC Role the organization has, whether or not the role grants
the connector, in the order the List RBAC Roles endpoint returns the roles. RBAC Roles
limit only members whose organization role is `managed`. Such a member may use the
connector when any RBAC Role they hold grants it, and the Connector's `enabled` switch
and `tool_policies` still apply. An organization with no RBAC Roles gets an empty
list. Read a role's `display_name` with the Get RBAC Role endpoint, which needs its
own scopes.

An entry's `permission` is `unknown` when this endpoint did not determine that role's
access, because the role holds more permissions than this endpoint reads or was no
longer found when its permissions were read. Do not read `unknown` as `blocked`. Read
the page again, and if the value persists, list that role's permissions with the List
RBAC Role Permissions endpoint, which needs one of its own scopes, such as
`read:org_audit`.

**Accepted credentials:** an Admin API key with the `read:connectors` or `read:org_audit` scope, or a Compliance Access Key with the `read:compliance_org_data` scope. That scope is accepted only while the Compliance API is enabled.

Every request must include the beta header `anthropic-beta: ce-connectors-2026-09-16`. A request without it returns `404`, exactly as if the endpoint did not exist. The Connectors API is in beta and is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/connectors/rbac-roles/list.md)

## Beta › Organization › Connector Requests

### List Connector Requests

**GET** `/v1/organizations/connector_requests`

List the organization's Connector Requests, the most recently requested first.

A Connector Request gathers the requests that the organization's members make, in
claude.ai's connector directory, for one connector. There is one per directory connector
that a current member has asked for, identified by `directory_connector.id`, with no ID
of its own. Its `status` is `pending` while any member is waiting for a decision, and
otherwise reports the most recent decision, made through this API or by an owner in
claude.ai. When a member asks again after a decision, the same Connector Request
returns to `pending`. Only current members' requests count: when a member leaves,
their requests stop counting, and a Connector Request with no requester left is no
longer returned.

Filters combine, and apply again on every page, so a Connector Request decided while
you page through `status[]=pending` drops out of later pages, and one asked for again
while you page can appear twice or be skipped. A recent decision or block change,
made through this API or in claude.ai, may not show in reads right away.

**Accepted credentials:** an Admin API key with the `read:connectors` or `read:org_audit` scope, or a Compliance Access Key with the `read:compliance_org_data` scope. That scope is accepted only while the Compliance API is enabled.

Every request must include the beta header `anthropic-beta: ce-connectors-2026-09-16`. A request without it returns `404`, exactly as if the endpoint did not exist. The Connectors API is in beta and is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/connector-requests/list.md)

### Get Connector Request

**GET** `/v1/organizations/connector_requests/{directory_connector_id}`

Retrieve the organization's Connector Request for one directory connector.

Returns `404` when no current member of the organization has asked for the connector.

**Accepted credentials:** an Admin API key with the `read:connectors` or `read:org_audit` scope, or a Compliance Access Key with the `read:compliance_org_data` scope. That scope is accepted only while the Compliance API is enabled.

Every request must include the beta header `anthropic-beta: ce-connectors-2026-09-16`. A request without it returns `404`, exactly as if the endpoint did not exist. The Connectors API is in beta and is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/connector-requests/retrieve.md)

### Approve Connector Request

**POST** `/v1/organizations/connector_requests/{directory_connector_id}/approve`

Approve the organization's Connector Request for one directory connector: enable the
connector for the organization and approve every member waiting on it.

The connector is enabled exactly as when an owner enables it in claude.ai with no
options: under the listing's name and URL, without managed sign-in, and with no RBAC
Role assignment, so members whose role grants all connectors can use it at once. Every
waiting member is approved, with this key as `resolved_by` and one new `resolution_id`,
any Connector Request Block on the connector is removed, and the returned Connector
Request's `connector_id` is the enabled Connector's ID. If the organization already has
a Connector for the listing, nothing is created and the members are approved against it.

The call is accepted while the Connector Request is `pending` or `approved`. While it is
`approved` and the organization still has the Connector, the call enables nothing and
only removes any block. While it is `denied`, the call returns a `400` with error code
`connector_request_denied`, because enabling a connector with nobody waiting would
leave the status `denied`. Enable the connector in claude.ai's settings instead, or
remove any Connector Request Block and approve after a member asks again.

Some connectors cannot be enabled through this API while the organization has no
Connector for the listing, and return a `400`: one that needs input at enable time that
only claude.ai's settings can take (`connector_requires_setup`, whose `details.setup`
says which input), one the organization enabled earlier and has since removed
(`connector_previously_removed`), any connector while the organization must accept
legal terms each time it enables one (`legal_attestation_required`), and one that
cannot be enabled in claude.ai either (`connector_unavailable`). In the first three
cases an owner can enable the connector in claude.ai, which approves this request; in
the last, deny the request so that the members waiting on it are answered. Approvals
that enable a connector are also rate limited for each organization, beyond the Admin
API's request limits, and a `429` means nothing changed.

Approving is done in steps that each take effect on their own. A `503` means the call
may have stopped part of the way: a Connector it enabled stays enabled, members it
approved stay approved, and repeating the call finishes it. A `503` with error code
`block_not_removed` means that everything but removing the block was done. Repeat the
call, or delete the Connector Request Block, to finish.

**Accepted credentials:** an Admin API key with the `write:connector_requests` scope.

Every request must include the beta header `anthropic-beta: ce-connectors-2026-09-16`. A request without it returns `404`, exactly as if the endpoint did not exist. The Connectors API is in beta and is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/connector-requests/approve.md)

### Deny Connector Request

**POST** `/v1/organizations/connector_requests/{directory_connector_id}/deny`

Deny the organization's Connector Request for one directory connector: every member
waiting on it is denied, and with `block` the connector is also blocked, so that
members can no longer ask for it.

The denial uses this key as `resolved_by` and one new `resolution_id`. Members are not
emailed, and claude.ai shows them the outcome. The call is also accepted as a retry
while the Connector Request is `denied`, and then sets the block if `block` is true
and no block is set yet. While the Connector Request is `approved`, the call returns a `400`
with error code `connector_request_approved`. Set a Connector Request Block instead if
members should not be able to ask for the connector again.

Denying is done in steps that each take effect on their own. A `503` means the call may
have stopped part of the way: members it denied stay denied, and repeating the call
finishes it. A `503` with error code `block_not_recorded` means that the members were
denied but the block was not recorded. Repeat the call to finish.

**Accepted credentials:** an Admin API key with the `write:connector_requests` scope.

Every request must include the beta header `anthropic-beta: ce-connectors-2026-09-16`. A request without it returns `404`, exactly as if the endpoint did not exist. The Connectors API is in beta and is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/connector-requests/deny.md)

## Beta › Organization › Connector Requests › Requesters

### List Connector Request Requesters

**GET** `/v1/organizations/connector_requests/{directory_connector_id}/requesters`

List the members who asked for one directory connector, one entry per request, newest
first.

A member who asked again after a decision has one entry per request, and only current
members' requests are listed. The entries that one decision answered share its
`resolution_id`, so filter by `resolution_ids[]` to list the members one decision
answered. Returns `404` when no current member of the organization has asked for the
connector.

**Accepted credentials:** an Admin API key with the `read:connectors` or `read:org_audit` scope, or a Compliance Access Key with the `read:compliance_org_data` scope. That scope is accepted only while the Compliance API is enabled.

Every request must include the beta header `anthropic-beta: ce-connectors-2026-09-16`. A request without it returns `404`, exactly as if the endpoint did not exist. The Connectors API is in beta and is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/connector-requests/requesters/list.md)

## Beta › Organization › Connector Request Blocks

### List Connector Request Blocks

**GET** `/v1/organizations/connector_request_blocks`

List the organization's Connector Request Blocks, the most recently set first.

A Connector Request Block stops the organization's members from asking for one directory
connector in claude.ai. It is identified by `directory_connector.id` and has no ID of
its own. A block is set with the Set Connector Request Block endpoint, by denying a
Connector Request with `block`, or by an owner who declines the connector with a block
in claude.ai, and it does not expire. It is removed with the Delete Connector Request
Block endpoint, by approving the connector's Connector Request, or when an owner enables
the connector in claude.ai. A block can exist for a connector that nobody asked for,
and is independent of a Connector Request's `status`.

**Accepted credentials:** an Admin API key with the `read:connectors` or `read:org_audit` scope, or a Compliance Access Key with the `read:compliance_org_data` scope. That scope is accepted only while the Compliance API is enabled.

Every request must include the beta header `anthropic-beta: ce-connectors-2026-09-16`. A request without it returns `404`, exactly as if the endpoint did not exist. The Connectors API is in beta and is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/connector-request-blocks/list.md)

### Get Connector Request Block

**GET** `/v1/organizations/connector_request_blocks/{directory_connector_id}`

Retrieve the organization's Connector Request Block for one directory connector.

Returns `404` when the connector is not blocked.

**Accepted credentials:** an Admin API key with the `read:connectors` or `read:org_audit` scope, or a Compliance Access Key with the `read:compliance_org_data` scope. That scope is accepted only while the Compliance API is enabled.

Every request must include the beta header `anthropic-beta: ce-connectors-2026-09-16`. A request without it returns `404`, exactly as if the endpoint did not exist. The Connectors API is in beta and is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/connector-request-blocks/retrieve.md)

### Set Connector Request Block

**POST** `/v1/organizations/connector_request_blocks/{directory_connector_id}`

Block one directory connector for the organization, whether or not any member asked
for it.

Members can no longer ask for the connector, and every member waiting on it is denied,
as the Deny Connector Request endpoint does. The block is set whatever the Connector
Request's `status`. A block that is already present is left as it is and returned. Only
a connector that the connector directory lists and shows to the organization can be
blocked with this endpoint, and any other returns `404`. To block one that it no longer
shows, deny its Connector Request with `block`. A block on a connector that the
organization has enabled takes effect once the connector is removed.

Setting a block is done in steps that each take effect on their own. A `503` means the
call may have stopped part of the way: members it denied stay denied, no block was
recorded, and repeating the call finishes it. A `503` with error code
`block_not_recorded` means that every waiting member was denied but the block was not
recorded. Repeat the call to finish. If the directory has stopped showing the
connector meanwhile, the repeat returns `404`, and denying its Connector Request with
`block` sets the block instead.

**Accepted credentials:** an Admin API key with the `write:connector_requests` scope.

Every request must include the beta header `anthropic-beta: ce-connectors-2026-09-16`. A request without it returns `404`, exactly as if the endpoint did not exist. The Connectors API is in beta and is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/connector-request-blocks/set.md)

### Delete Connector Request Block

**DELETE** `/v1/organizations/connector_request_blocks/{directory_connector_id}`

Remove the organization's Connector Request Block for one directory connector, so that
members can ask for the connector again.

Nothing else changes: members waiting on the connector keep waiting, and the connector
is not enabled. Returns `404` when the connector is not blocked, including when its
block was already removed.

**Accepted credentials:** an Admin API key with the `write:connector_requests` scope.

Every request must include the beta header `anthropic-beta: ce-connectors-2026-09-16`. A request without it returns `404`, exactly as if the endpoint did not exist. The Connectors API is in beta and is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/connector-request-blocks/delete.md)

## Beta › Organization › Telemetry Destinations

### Create a Telemetry Destination

**POST** `/v1/organizations/telemetry_destinations`

Register an OpenTelemetry destination for the organization.

The destination starts in state `enabled`. An organization can have at most 10 destinations, including disabled ones.

See the [OpenTelemetry export guide](../api-guides/manage-claude/opentelemetry/api.md#1-add-a-destination) to learn more about adding a destination.

[Parameters, response and examples](beta/organization/telemetry-destinations/create.md)

### List Telemetry Destinations

**GET** `/v1/organizations/telemetry_destinations`

List the organization's destinations, newest first, optionally only those that cover given workspaces.

See the [OpenTelemetry export guide](../api-guides/manage-claude/opentelemetry/api.md) to learn more about destinations.

[Parameters, response and examples](beta/organization/telemetry-destinations/list.md)

### Retrieve a Telemetry Destination

**GET** `/v1/organizations/telemetry_destinations/{destination_id}`

Read a destination's configuration, state, and most recent delivery results.

See the [OpenTelemetry export guide](../api-guides/manage-claude/opentelemetry/api.md#delivery-and-health) to learn how the API delivers spans and when it disables a destination.

[Parameters, response and examples](beta/organization/telemetry-destinations/retrieve.md)

### Update a Telemetry Destination

**POST** `/v1/organizations/telemetry_destinations/{destination_id}`

Change a telemetry destination's settings, its state, or which workspaces it covers.

Send at least one field. Omitted fields keep their stored values, except the registered headers, which a change of the endpoint's hostname or port removes. Only `display_name`, `traces`, `traces.endpoint_url`, `traces.content_mode`, `traces.max_content_bytes`, and individual `headers` values accept `null`.

If another request changes the destination while the update runs, the API returns a 409 `conflict_error`. Read the destination again, then retry the update.

See the [OpenTelemetry export guide](../api-guides/manage-claude/opentelemetry/api.md#delivery-and-health) to learn more about changing a destination.

[Parameters, response and examples](beta/organization/telemetry-destinations/update.md)

### Delete a Telemetry Destination

**DELETE** `/v1/organizations/telemetry_destinations/{destination_id}`

Delete a destination and its workspace list.

The API stops sending spans to the destination. The spans of the workspaces it covered still go to the other destinations that cover them. A deleted destination can't be read, listed, or restored.

See the [OpenTelemetry export guide](../api-guides/manage-claude/opentelemetry/api.md#delivery-and-health) to learn more about managing a destination.

[Parameters, response and examples](beta/organization/telemetry-destinations/delete.md)

### Test a Telemetry Destination

**POST** `/v1/organizations/telemetry_destinations/{destination_id}/test`

Send one test span, named `anthropic.test`, to the destination with its registered headers, once and without retries, and report the destination's answer. The response is 200 whether or not the destination answered with a 2xx status: its `result` has the type `success`, or the type `failure` and the reason in `error`. The destination's configuration, `state` and `delivery_health` do not change. A disabled destination can be tested too. Wait 10 seconds between tests of one destination; a request that comes sooner may be answered with status 429.

[Parameters, response and examples](beta/organization/telemetry-destinations/test.md)

## Beta › Organization › Telemetry Destinations › Workspaces

### List Telemetry Destination Workspaces

**GET** `/v1/organizations/telemetry_destinations/{destination_id}/workspaces`

List the workspaces on a destination's workspace list, newest entry first.

A destination whose `workspaces.type` is `all` doesn't have a list, so its page is empty. The list includes archived workspaces.

See the [OpenTelemetry export guide](../api-guides/manage-claude/opentelemetry/api.md#2-choose-workspaces-for-a-destination) to learn more about choosing the workspaces of a destination.

[Parameters, response and examples](beta/organization/telemetry-destinations/workspaces/list.md)

### Add a Telemetry Destination Workspace

**POST** `/v1/organizations/telemetry_destinations/{destination_id}/workspaces/{workspace_id}`

Add one workspace to a destination's workspace list.

Under `include` the workspace's spans start going to the destination. Under `exclude` they stop. A list holds at most 1,000 workspaces.

Adding a workspace that is already on the list changes nothing and returns the existing entry. An archived workspace that isn't on the list yet can't be added. A destination whose `workspaces.type` is `all` doesn't have a list, so the API returns 400. To change which workspaces such a destination covers, update its `workspaces`.

See the [OpenTelemetry export guide](../api-guides/manage-claude/opentelemetry/api.md#2-choose-workspaces-for-a-destination) to learn more about choosing the workspaces of a destination.

[Parameters, response and examples](beta/organization/telemetry-destinations/workspaces/add.md)

### Remove a Telemetry Destination Workspace

**DELETE** `/v1/organizations/telemetry_destinations/{destination_id}/workspaces/{workspace_id}`

Remove one workspace from a destination's workspace list.

Under `include` the workspace's spans stop going to the destination. Under `exclude` they start. An archived workspace can be removed too.

The API returns 404 when the workspace isn't on the list. A destination whose `workspaces.type` is `all` doesn't have a list, so the API returns 400.

See the [OpenTelemetry export guide](../api-guides/manage-claude/opentelemetry/api.md#2-choose-workspaces-for-a-destination) to learn more about choosing the workspaces of a destination.

[Parameters, response and examples](beta/organization/telemetry-destinations/workspaces/remove.md)

## Beta › Organization › Webhooks

### Create Organization Webhook Endpoint

**POST** `/v1/organizations/webhooks`

Create an organization webhook endpoint.

An organization webhook endpoint belongs to the organization rather than to one of its workspaces. An organization can have at most 32 organization
webhook endpoints, enabled or disabled.

The response includes the endpoint's signing secret. No read returns it, so store
it when you receive it.

Every request must include the beta header `anthropic-beta: webhooks-2026-10-07`. A request without it returns `404`, exactly as if this API did not exist. Anthropic turns organization webhook endpoints on for each organization; until yours is on, requests also return `404`. Organization webhook endpoints are in beta and are not available to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/webhooks/create.md)

### List Organization Webhook Endpoints

**GET** `/v1/organizations/webhooks`

List the organization's webhook endpoints.

An organization webhook endpoint belongs to the organization rather than to one of its workspaces. The list does not include webhook endpoints that
belong to a workspace.

Every request must include the beta header `anthropic-beta: webhooks-2026-10-07`. A request without it returns `404`, exactly as if this API did not exist. Anthropic turns organization webhook endpoints on for each organization; until yours is on, requests also return `404`. Organization webhook endpoints are in beta and are not available to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/webhooks/list.md)

### Get Organization Webhook Endpoint

**GET** `/v1/organizations/webhooks/{webhook_endpoint_id}`

Retrieve an organization webhook endpoint by ID.

Every request must include the beta header `anthropic-beta: webhooks-2026-10-07`. A request without it returns `404`, exactly as if this API did not exist. Anthropic turns organization webhook endpoints on for each organization; until yours is on, requests also return `404`. Organization webhook endpoints are in beta and are not available to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/webhooks/retrieve.md)

### Update Organization Webhook Endpoint

**POST** `/v1/organizations/webhooks/{webhook_endpoint_id}`

Update an organization webhook endpoint. Only the fields you send are changed.

Every request must include the beta header `anthropic-beta: webhooks-2026-10-07`. A request without it returns `404`, exactly as if this API did not exist. Anthropic turns organization webhook endpoints on for each organization; until yours is on, requests also return `404`. Organization webhook endpoints are in beta and are not available to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/webhooks/update.md)

### Delete Organization Webhook Endpoint

**DELETE** `/v1/organizations/webhooks/{webhook_endpoint_id}`

Delete an organization webhook endpoint.

Every request must include the beta header `anthropic-beta: webhooks-2026-10-07`. A request without it returns `404`, exactly as if this API did not exist. Anthropic turns organization webhook endpoints on for each organization; until yours is on, requests also return `404`. Organization webhook endpoints are in beta and are not available to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/webhooks/delete.md)

### Regenerate Organization Webhook Endpoint Signing Secret

**POST** `/v1/organizations/webhooks/{webhook_endpoint_id}/regenerate_signing_secret`

Replace an organization webhook endpoint's signing secret. The old secret stops
working immediately. The new secret is returned only in this response.

Every request must include the beta header `anthropic-beta: webhooks-2026-10-07`. A request without it returns `404`, exactly as if this API did not exist. Anthropic turns organization webhook endpoints on for each organization; until yours is on, requests also return `404`. Organization webhook endpoints are in beta and are not available to organizations with HIPAA readiness enabled.

[Parameters, response and examples](beta/organization/webhooks/regenerate-signing-secret.md)

## Beta › Organization › Apps › Project Tag Keys

### List Project Tag Keys

**GET** `/v1/organizations/apps/project_tag_keys`

List the organization's tag keys, newest first.

**Accepted credentials:** an organization-level Admin API key with the `read:project_tags` scope.

Every request must include the beta header `anthropic-beta: ce-project-tags-2026-10-09`. The SDKs and the `ant` CLI send it for you. A request without it, or from an organization that doesn't have access to project tags, returns `404`. The Admin API for project tags is in beta for eligible Claude Enterprise organizations. See [Before you begin](../api-guides/manage-claude/project-tags.md#before-you-begin).

[Parameters, response and examples](beta/organization/apps/project-tag-keys/list.md)

### Get Project Tag Key

**GET** `/v1/organizations/apps/project_tag_keys/{project_tag_key_id}`

Retrieve a tag key, archived or not.

**Accepted credentials:** an organization-level Admin API key with the `read:project_tags` scope.

Every request must include the beta header `anthropic-beta: ce-project-tags-2026-10-09`. The SDKs and the `ant` CLI send it for you. A request without it, or from an organization that doesn't have access to project tags, returns `404`. The Admin API for project tags is in beta for eligible Claude Enterprise organizations. See [Before you begin](../api-guides/manage-claude/project-tags.md#before-you-begin).

[Parameters, response and examples](beta/organization/apps/project-tag-keys/retrieve.md)

## Beta › Organization › Apps › Project Tag Keys › Values

### List Project Tag Values

**GET** `/v1/organizations/apps/project_tag_keys/{project_tag_key_id}/values`

List the values on a tag key's list, ordered by their lower-case form.

If the key's `allow_any_value` is `true`, the request returns a `400` with error code `tag_key_not_list`, even if the key still has a list from before it was switched to allow any value.

**Accepted credentials:** an organization-level Admin API key with the `read:project_tags` scope.

Every request must include the beta header `anthropic-beta: ce-project-tags-2026-10-09`. The SDKs and the `ant` CLI send it for you. A request without it, or from an organization that doesn't have access to project tags, returns `404`. The Admin API for project tags is in beta for eligible Claude Enterprise organizations. See [Before you begin](../api-guides/manage-claude/project-tags.md#before-you-begin).

[Parameters, response and examples](beta/organization/apps/project-tag-keys/values/list.md)

### Add Project Tag Value

**POST** `/v1/organizations/apps/project_tag_keys/{project_tag_key_id}/values`

Add a value to a tag key's list. A value that's already on the list is returned unchanged. If it's archived, it stays archived, so check `archived_at` in the response.

If the key's `allow_any_value` is `true`, the request returns a `400` with error code `tag_key_not_list`. If the key is archived, it returns a `400` with error code `tag_key_archived`.

**Accepted credentials:** an organization-level Admin API key with the `write:project_tags` scope.

Every request must include the beta header `anthropic-beta: ce-project-tags-2026-10-09`. The SDKs and the `ant` CLI send it for you. A request without it, or from an organization that doesn't have access to project tags, returns `404`. The Admin API for project tags is in beta for eligible Claude Enterprise organizations. See [Before you begin](../api-guides/manage-claude/project-tags.md#before-you-begin).

A write that returns `503` may have applied. Retrying it is safe.

[Parameters, response and examples](beta/organization/apps/project-tag-keys/values/create.md)

## Beta › Organization › Apps › Projects › Tags

### Get Project Tags

**GET** `/v1/organizations/apps/projects/{claude_project_id}/tags`

Retrieve a project's tags.

Not every project can have tags. See [Which projects can have tags](../api-guides/manage-claude/project-tags.md#which-projects-can-have-tags).

**Accepted credentials:** an organization-level Admin API key with the `read:project_tags` scope.

Every request must include the beta header `anthropic-beta: ce-project-tags-2026-10-09`. The SDKs and the `ant` CLI send it for you. A request without it, or from an organization that doesn't have access to project tags, returns `404`. The Admin API for project tags is in beta for eligible Claude Enterprise organizations. See [Before you begin](../api-guides/manage-claude/project-tags.md#before-you-begin).

[Parameters, response and examples](beta/organization/apps/projects/tags/retrieve.md)

### Update Project Tags

**POST** `/v1/organizations/apps/projects/{claude_project_id}/tags`

Set or remove a project's tags, merging the changes into the tags it has. Values for keys you don't name are kept.

Not every project can have tags. See [Which projects can have tags](../api-guides/manage-claude/project-tags.md#which-projects-can-have-tags).

A tag set with an upgraded project's classic ID stays on the classic project and doesn't reach the upgraded project.

On the project that the request names, all of the changes apply, or none do. A project can have values for at most 16 tag keys, archived keys included. The limit applies to the result, so one request can remove a tag and add another.

**Accepted credentials:** an organization-level Admin API key with the `write:project_tags` scope.

Every request must include the beta header `anthropic-beta: ce-project-tags-2026-10-09`. The SDKs and the `ant` CLI send it for you. A request without it, or from an organization that doesn't have access to project tags, returns `404`. The Admin API for project tags is in beta for eligible Claude Enterprise organizations. See [Before you begin](../api-guides/manage-claude/project-tags.md#before-you-begin).

A write that returns `503` may have applied. Retrying it is safe.

[Parameters, response and examples](beta/organization/apps/projects/tags/update.md)

## Beta › Organization › Claude Code › Managed Settings › Configuration

### Get Claude Code Managed Settings Configuration

**GET** `/v1/organizations/claude_code/managed_settings/configuration`

Retrieve the organization's Claude Code managed settings mode and RBAC Group order.

**Accepted credentials:** an organization-level Admin API key with the `read:claude_code_managed_settings` scope.

Every request must include the beta header `anthropic-beta: ce-claude-code-managed-settings-2026-10-06`. A request without it, or from an organization not enabled for this beta, returns `404`. The Claude Code Managed Settings API is in beta and is available to Claude Enterprise organizations only.

[Parameters, response and examples](beta/organization/claude-code/managed-settings/configuration/retrieve.md)

### Update Claude Code Managed Settings Configuration

**POST** `/v1/organizations/claude_code/managed_settings/configuration`

Change the organization's Claude Code managed settings mode, the RBAC Group order, or both, in one atomic write.

To change the order, send `rbac_group_order` with the `rbac_group_order_version` from the read the change is based on. If the order has changed since that read, the request returns `409`: read it again and retry. To switch modes only if the order has not changed, send the current `rbac_group_order` and `rbac_group_order_version` with the new `mode`.

A switch to `rbac_groups` mode with no RBAC Group settings and no default settings copies the organization settings into a new default, in the same write, so members keep the settings they had. The copy does not follow later changes to the organization settings. If the organization settings cannot be copied, the request returns `400` and changes nothing. If they cannot be read, are over 1 MiB or are not valid, setting the default settings first avoids the copy.

After a switch to `rbac_groups` mode, a member in no listed RBAC Group receives the default settings, or no settings if no default is set, not the organization settings.

**Accepted credentials:** an organization-level Admin API key with the `write:claude_code_managed_settings` scope.

Every request must include the beta header `anthropic-beta: ce-claude-code-managed-settings-2026-10-06`. A request without it, or from an organization not enabled for this beta, returns `404`. The Claude Code Managed Settings API is in beta and is available to Claude Enterprise organizations only.

A write that returns `503` may have applied. Retrying it is safe.

[Parameters, response and examples](beta/organization/claude-code/managed-settings/configuration/update.md)

## Beta › Organization › Claude Code › Managed Settings › RBAC Groups

### List RBAC Group Claude Code Managed Settings

**GET** `/v1/organizations/claude_code/managed_settings/rbac_groups`

List the RBAC Groups that have Claude Code managed settings, highest precedence first.

Each entry gives the group's status and timestamps, not its settings. The list includes deleted groups that still have settings, and leaves out the default settings. If the order changes between pages, the request returns `409`: list again from the first page.

**Accepted credentials:** an organization-level Admin API key with the `read:claude_code_managed_settings` scope.

Every request must include the beta header `anthropic-beta: ce-claude-code-managed-settings-2026-10-06`. A request without it, or from an organization not enabled for this beta, returns `404`. The Claude Code Managed Settings API is in beta and is available to Claude Enterprise organizations only.

[Parameters, response and examples](beta/organization/claude-code/managed-settings/rbac-groups/list.md)

### Get RBAC Group Claude Code Managed Settings

**GET** `/v1/organizations/claude_code/managed_settings/rbac_groups/{rbac_group_id}`

Retrieve an RBAC Group's Claude Code managed settings.

**Accepted credentials:** an organization-level Admin API key with the `read:claude_code_managed_settings` scope.

Every request must include the beta header `anthropic-beta: ce-claude-code-managed-settings-2026-10-06`. A request without it, or from an organization not enabled for this beta, returns `404`. The Claude Code Managed Settings API is in beta and is available to Claude Enterprise organizations only.

[Parameters, response and examples](beta/organization/claude-code/managed-settings/rbac-groups/retrieve.md)

### Set RBAC Group Claude Code Managed Settings

**POST** `/v1/organizations/claude_code/managed_settings/rbac_groups/{rbac_group_id}`

Create or replace an RBAC Group's Claude Code managed settings.

New settings join the end of `rbac_group_order`, and existing settings keep their place. Until the group is moved up, its members who also belong to an earlier group keep that group's settings. In `organization` mode a write changes no member's settings until the organization switches to `rbac_groups` mode. Once a group has settings, that switch no longer copies the organization settings into default settings, so members in no RBAC Group in `rbac_group_order` receive no settings unless you set the default settings before the switch.

Get the group's ID from the RBAC Groups API. One key can hold `read:rbac_groups` and `write:claude_code_managed_settings`.

**Accepted credentials:** an organization-level Admin API key with the `write:claude_code_managed_settings` scope.

Every request must include the beta header `anthropic-beta: ce-claude-code-managed-settings-2026-10-06`. A request without it, or from an organization not enabled for this beta, returns `404`. The Claude Code Managed Settings API is in beta and is available to Claude Enterprise organizations only.

A write that returns `503` may have applied. Retrying it is safe.

[Parameters, response and examples](beta/organization/claude-code/managed-settings/rbac-groups/set.md)

### Delete RBAC Group Claude Code Managed Settings

**DELETE** `/v1/organizations/claude_code/managed_settings/rbac_groups/{rbac_group_id}`

Delete an RBAC Group's Claude Code managed settings and remove the group from `rbac_group_order`.

A group with no settings returns `404` with the error code `rbac_group_managed_settings_not_found`. That code on a retry of a delete that returned `503` means the settings are gone.

**Accepted credentials:** an organization-level Admin API key with the `write:claude_code_managed_settings` scope.

Every request must include the beta header `anthropic-beta: ce-claude-code-managed-settings-2026-10-06`. A request without it, or from an organization not enabled for this beta, returns `404`. The Claude Code Managed Settings API is in beta and is available to Claude Enterprise organizations only.

A write that returns `503` may have applied. Retrying it is safe.

[Parameters, response and examples](beta/organization/claude-code/managed-settings/rbac-groups/delete.md)

## Beta › Organization › Claude Code › Managed Settings › RBAC Group Default

### Get RBAC Group Default Claude Code Managed Settings

**GET** `/v1/organizations/claude_code/managed_settings/rbac_group_default`

Retrieve the default Claude Code managed settings, which members who belong to no RBAC Group in `rbac_group_order` receive in `rbac_groups` mode.

**Accepted credentials:** an organization-level Admin API key with the `read:claude_code_managed_settings` scope.

Every request must include the beta header `anthropic-beta: ce-claude-code-managed-settings-2026-10-06`. A request without it, or from an organization not enabled for this beta, returns `404`. The Claude Code Managed Settings API is in beta and is available to Claude Enterprise organizations only.

[Parameters, response and examples](beta/organization/claude-code/managed-settings/rbac-group-default/retrieve.md)

### Update RBAC Group Default Claude Code Managed Settings

**POST** `/v1/organizations/claude_code/managed_settings/rbac_group_default`

Set or replace the default Claude Code managed settings, or clear them with `null`.

**Accepted credentials:** an organization-level Admin API key with the `write:claude_code_managed_settings` scope.

Every request must include the beta header `anthropic-beta: ce-claude-code-managed-settings-2026-10-06`. A request without it, or from an organization not enabled for this beta, returns `404`. The Claude Code Managed Settings API is in beta and is available to Claude Enterprise organizations only.

A write that returns `503` may have applied. Retrying it is safe.

[Parameters, response and examples](beta/organization/claude-code/managed-settings/rbac-group-default/update.md)

## Beta › Organization › Claude Tag › Slack Channels

### Set Up Slack Channel

**POST** `/v1/organizations/claude_tag/slack_channels`

Set a Slack channel up for Claude Tag and return it with its identifier. If the channel is already set up, whether in claude.ai, by Claude's first use in it or by an earlier request, the existing channel is returned, so the request can be repeated. `settings`, when sent, is applied as an update applies it. Before a channel is set up, Claude's Slack app confirms with Slack that the channel is in the workspace, is not archived and is visible to the app; a channel that fails the confirmation returns 404. Setting the channel up and applying `settings` are two steps: when the second is refused, the response is the refusal, the channel stays set up with every setting unset, and the error's `details.slack_channel_id` holds the channel's identifier.

[Parameters, response and examples](beta/organization/claude-tag/slack-channels/create.md)

### List Slack Channels

**GET** `/v1/organizations/claude_tag/slack_channels`

List the set-up Slack channels of one Slack workspace, newest first by `created_at`. A channel that is not set up is not listed: Slack holds the full list of a workspace's channels. Pass `slack_channel_id` as well to look one channel up by its Slack identifiers: `data` then holds that channel, or is empty when it is not set up, and `limit` and `page` are ignored. A workspace that the organization owns only through a Slack Enterprise Grid returns 404 until it is set up. With `include_inherited=true` each channel's `settings` holds what applies in it, and the request fails with 503 rather than resolve against a settings level that could not be read. A `page` cursor resumes only a request with the same `include_inherited`.

[Parameters, response and examples](beta/organization/claude-tag/slack-channels/list.md)

### Get Slack Channel

**GET** `/v1/organizations/claude_tag/slack_channels/{id}`

Get one Slack channel and its settings. By default `settings` holds what the channel itself stores: a setting that is null there is not set on the channel and is inherited. With `include_inherited=true`, `settings` holds what applies in the channel once the settings levels above it are taken into account, and the request fails with 503 rather than resolve against a settings level that could not be read. Either way `sources` names the settings level each value comes from, so a caller tells the channel's own value from an inherited one by its source, not by whether it is null.

[Parameters, response and examples](beta/organization/claude-tag/slack-channels/retrieve.md)

### Update Slack Channel

**POST** `/v1/organizations/claude_tag/slack_channels/{id}`

Change the settings a Slack channel stores. The update is partial: a setting left out is unchanged, and a setting sent as null is cleared, so the channel inherits it. If any value is refused, no setting in the request is stored. A group direct message takes no settings and returns 400.

[Parameters, response and examples](beta/organization/claude-tag/slack-channels/update.md)

### Remove Slack Channel

**DELETE** `/v1/organizations/claude_tag/slack_channels/{id}`

Remove a Slack channel from Claude Tag. This deletes the channel's stored settings and its Bundle Targets at once, and then, in the background, the channel's sessions and their transcripts, its memory, its routines and the artifacts published from it. None of it can be restored. The channel in Slack and its messages are unchanged. The request is refused with 400 and `error.details.error_code` `slack_channel_enabled` while `enabled` resolves to `true` for the channel, as a read with `include_inherited=true` returns it: set `enabled` to `false` on the channel first. This guards against removing a channel in use by mistake; it is not a way to keep Claude out, because the removal deletes the channel's own `enabled: false` with its other settings, after which the channel inherits again and Claude's next use of it can set it up anew with a new identifier. The identifier returns 404 as soon as the request returns, so a repeated removal returns 404. A group direct message returns 400, and so does a channel that holds configuration this API does not manage.

[Parameters, response and examples](beta/organization/claude-tag/slack-channels/delete.md)

## Beta › Organization › Claude Tag › Slack Workspaces

### List Slack Workspaces

**GET** `/v1/organizations/claude_tag/slack_workspaces`

List the set-up Slack workspaces the organization owns, newest first by `created_at`. Pass `slack_workspace_id` to look one workspace up by its Slack identifier: `data` then holds that workspace, or is empty when it is not set up. A workspace of a Slack Enterprise Grid the organization has connected returns 404 until it is set up. With `include_inherited=true` each workspace's `settings` holds what applies in it, and the request fails with 503 rather than resolve against a settings level that could not be read. A `page` cursor resumes only a request with the same `include_inherited`.

[Parameters, response and examples](beta/organization/claude-tag/slack-workspaces/list.md)

### Get Slack Workspace

**GET** `/v1/organizations/claude_tag/slack_workspaces/{id}`

Get one Slack workspace and its settings. By default `settings` holds what the workspace itself stores: a setting that is null there is not set on the workspace and is inherited. With `include_inherited=true`, `settings` holds what applies in the workspace once the organization's Slack defaults are taken into account, and the request fails with 503 rather than resolve against a settings level that could not be read. Either way `sources` names the settings level each value comes from.

[Parameters, response and examples](beta/organization/claude-tag/slack-workspaces/retrieve.md)

### Update Slack Workspace

**POST** `/v1/organizations/claude_tag/slack_workspaces/{id}`

Change the settings a Slack workspace stores. The update is partial: a setting left out is unchanged, and a setting sent as null is cleared, so the workspace inherits it. If any value is refused, no setting in the request is stored.

[Parameters, response and examples](beta/organization/claude-tag/slack-workspaces/update.md)

## Beta › Organization › Claude Tag › Bundles

### List Bundles

**GET** `/v1/organizations/claude_tag/bundles`

List the organization's Bundles, newest first by `created_at`. A Bundle that Claude Tag manages for itself is not listed.

[Parameters, response and examples](beta/organization/claude-tag/bundles/list.md)

### Create Bundle

**POST** `/v1/organizations/claude_tag/bundles`

Create a Bundle. The new Bundle grants nothing and is not attached to anything. Two Bundles can have the same `display_name`, so sending the request again creates a second Bundle. After a timeout or a 5xx error, wait briefly, then list the Bundles before you send the request again. The request returns 400 if the organization already has 400 or more Bundles.

[Parameters, response and examples](beta/organization/claude-tag/bundles/create.md)

### Get Bundle

**GET** `/v1/organizations/claude_tag/bundles/{bundle_id}`

Get one Bundle. What the Bundle grants is not returned. Get Bundle Plugins, Get Bundle Repositories, List Bundle Credentials, and List Bundle Domains return its Plugins, repositories, credentials (without any secret), and domains.

[Parameters, response and examples](beta/organization/claude-tag/bundles/retrieve.md)

### Update Bundle

**POST** `/v1/organizations/claude_tag/bundles/{bundle_id}`

Change a Bundle's name, description, or instructions. The update is partial: a field left out is unchanged. To clear `description` or `instructions`, send null or an empty string. The later of two updates wins. Sessions that start after the change use the new instructions; sessions already running keep the ones they started with. Some Bundles are managed in claude.ai, and an update of one returns 400.

[Parameters, response and examples](beta/organization/claude-tag/bundles/update.md)

## Beta › Organization › Claude Tag › Bundles › Plugins

### Get Bundle Plugins

**GET** `/v1/organizations/claude_tag/bundles/{bundle_id}/plugins`

Get the identifiers of the Plugins a Bundle holds.

[Parameters, response and examples](beta/organization/claude-tag/bundles/plugins/retrieve.md)

### Update Bundle Plugins

**POST** `/v1/organizations/claude_tag/bundles/{bundle_id}/plugins`

Replace the Plugins a Bundle holds. `plugin_ids` replaces the whole list, null or an empty list clears it, and leaving it out changes nothing. Each Plugin the update adds must be available to the organization; one the Bundle already holds can always be kept. The later of two updates wins. Some Bundles are managed in claude.ai, and an update of one returns 400.

[Parameters, response and examples](beta/organization/claude-tag/bundles/plugins/update.md)

## Beta › Organization › Claude Tag › Bundles › Repositories

### Get Bundle Repositories

**GET** `/v1/organizations/claude_tag/bundles/{bundle_id}/repositories`

Get the GitHub repositories a Bundle grants Claude write access or read-only access to, by their current names. Access to a personal account's repositories and access that Claude's GitHub App cannot use now are not returned.

[Parameters, response and examples](beta/organization/claude-tag/bundles/repositories/retrieve.md)

### Update Bundle Repositories

**POST** `/v1/organizations/claude_tag/bundles/{bundle_id}/repositories`

Replace the GitHub repositories a Bundle grants Claude write access or read-only access to. A list left out is unchanged, and null or an empty list clears it. To move a repository from one list to the other, send both lists. An entry the list does not hold must be available to the organization. Access that a read does not return is left as it is, except that adding `owner/*` removes access to a repository that Claude's GitHub App no longer reaches in that GitHub organization. The later of two updates wins. Some Bundles are managed in claude.ai, and an update of one returns 400.

[Parameters, response and examples](beta/organization/claude-tag/bundles/repositories/update.md)

## Beta › Organization › Claude Tag › Bundles › Credentials

### List Bundle Credentials

**GET** `/v1/organizations/claude_tag/bundles/{bundle_id}/credentials`

List the credentials a Bundle holds, newest first by `created_at`. No secret is returned.

[Parameters, response and examples](beta/organization/claude-tag/bundles/credentials/list.md)

### Create Bundle Credential

**POST** `/v1/organizations/claude_tag/bundles/{bundle_id}/credentials`

Add a credential to a Bundle. Sessions that use the Bundle can then reach the credential's hosts and paths with any HTTP method. Claude Tag adds the credential to those requests. In an Anthropic-hosted environment, this does not apply to Claude's fetch tool or to API requests and Git operations on GitHub. The secret is not tried against the service, and no response returns it. The request can be sent again after a timeout or a 5xx: it returns 409 if the credential was stored.

[Parameters, response and examples](beta/organization/claude-tag/bundles/credentials/create.md)

### Get Bundle Credential

**GET** `/v1/organizations/claude_tag/bundles/{bundle_id}/credentials/{credential_id}`

Get one credential of a Bundle. No secret is returned.

[Parameters, response and examples](beta/organization/claude-tag/bundles/credentials/retrieve.md)

### Update Bundle Credential

**POST** `/v1/organizations/claude_tag/bundles/{bundle_id}/credentials/{credential_id}`

Change a credential of a Bundle. It keeps its identifier. If any field is refused, no field is stored. A field left out is unchanged. You must include the secret if the update lets the credential match requests that it did not match before or changes a setting in `auth`. A credential whose `read_only` is true is changed in claude.ai.

[Parameters, response and examples](beta/organization/claude-tag/bundles/credentials/update.md)

### Delete Bundle Credential

**DELETE** `/v1/organizations/claude_tag/bundles/{bundle_id}/credentials/{credential_id}`

Delete a credential and the access to hosts that it gave. Claude Tag stops sending it within about a minute. This does not revoke the secret at the service. You cannot undo a deletion.

[Parameters, response and examples](beta/organization/claude-tag/bundles/credentials/delete.md)

## Beta › Organization › Claude Tag › Bundles › Domains

### List Bundle Domains

**GET** `/v1/organizations/claude_tag/bundles/{bundle_id}/domains`

List the hosts that a Bundle allows or blocks, newest first by `created_at`.

[Parameters, response and examples](beta/organization/claude-tag/bundles/domains/list.md)

### Create Bundle Domain

**POST** `/v1/organizations/claude_tag/bundles/{bundle_id}/domains`

Allow or block requests in the sessions that can use a Bundle. In an Anthropic-hosted environment, this does not apply to Claude's fetch tool or to API requests and Git operations on GitHub. A Bundle attached closer to the channel can override a block. Allowing a named host covers only `GET`, `HEAD`, and `OPTIONS` by default and stops other methods that only the environment allowed. The request can be sent again after a timeout or a 5xx: it returns 409 if the Bundle Domain was stored.

[Parameters, response and examples](beta/organization/claude-tag/bundles/domains/create.md)

### Get Bundle Domain

**GET** `/v1/organizations/claude_tag/bundles/{bundle_id}/domains/{domain_id}`

Get one Bundle Domain.

[Parameters, response and examples](beta/organization/claude-tag/bundles/domains/retrieve.md)

### Update Bundle Domain

**POST** `/v1/organizations/claude_tag/bundles/{bundle_id}/domains/{domain_id}`

Change a Bundle Domain. It keeps its identifier. A field left out is unchanged, also inside `match`. A change of `action` must also send `ports`, `methods`, and `path_patterns`.

[Parameters, response and examples](beta/organization/claude-tag/bundles/domains/update.md)

### Delete Bundle Domain

**DELETE** `/v1/organizations/claude_tag/bundles/{bundle_id}/domains/{domain_id}`

Delete a Bundle Domain. Requests that it allowed or blocked are then decided by what else covers them.

[Parameters, response and examples](beta/organization/claude-tag/bundles/domains/delete.md)

## Beta › Organization › Claude Tag › Bundles › Targets

### List Bundle Targets

**GET** `/v1/organizations/claude_tag/bundles/{bundle_id}/targets`

List the Slack channels and Slack workspaces a Bundle is attached to, newest first by `created_at`. Only channels and workspaces the organization owns are listed; a Bundle that is attached to anything else has no Bundle Target for it.

[Parameters, response and examples](beta/organization/claude-tag/bundles/targets/list.md)

### Attach Bundle

**POST** `/v1/organizations/claude_tag/bundles/{bundle_id}/targets`

Attach a Bundle to a Slack channel or a Slack workspace. A Bundle attached to a workspace can be used in the workspace and in every channel in it. Attaching a Bundle to a channel or workspace it is already attached to returns the existing Bundle Target. The channel or workspace must be set up: attaching never sets a channel up. A group direct message takes no Bundle and returns 400.

[Parameters, response and examples](beta/organization/claude-tag/bundles/targets/create.md)

### Get Bundle Target

**GET** `/v1/organizations/claude_tag/bundles/{bundle_id}/targets/{target_id}`

Get one Bundle Target. Returns 404 when `target_id` is the identifier of another Bundle's Bundle Target, or the Bundle Target was detached.

[Parameters, response and examples](beta/organization/claude-tag/bundles/targets/retrieve.md)

### Detach Bundle

**DELETE** `/v1/organizations/claude_tag/bundles/{bundle_id}/targets/{target_id}`

Detach a Bundle from a Slack channel or a Slack workspace. A repeated detach returns 404.

[Parameters, response and examples](beta/organization/claude-tag/bundles/targets/delete.md)

## Beta › Bedrock › Agents

To set up the client, see [Claude Managed Agents for Amazon Bedrock](../api-guides/managed-agents/amazon-bedrock.md).

### Create Agent

**POST** `/anthropic/v1/agents`

Create Agent

[Parameters, response and examples](beta/bedrock/agents/create.md)

### List Agents

**GET** `/anthropic/v1/agents`

List Agents

[Parameters, response and examples](beta/bedrock/agents/list.md)

### Get Agent

**GET** `/anthropic/v1/agents/{agent_id}`

Get Agent

[Parameters, response and examples](beta/bedrock/agents/retrieve.md)

### Update Agent

**POST** `/anthropic/v1/agents/{agent_id}`

Update Agent

[Parameters, response and examples](beta/bedrock/agents/update.md)

### Archive Agent

**POST** `/anthropic/v1/agents/{agent_id}/archive`

Archive Agent

[Parameters, response and examples](beta/bedrock/agents/archive.md)

## Beta › Bedrock › Agents › Versions

### List Agent Versions

**GET** `/anthropic/v1/agents/{agent_id}/versions`

List Agent Versions

[Parameters, response and examples](beta/bedrock/agents/versions/list.md)

## Beta › Bedrock › Sessions

To set up the client, see [Claude Managed Agents for Amazon Bedrock](../api-guides/managed-agents/amazon-bedrock.md).

### Create Session

**POST** `/anthropic/v1/sessions`

Creates a session. In a session that has an `s3_mount` or `s3_object` resource, a request with `initial_events` tries to start the sandbox and does not wait for it: if the sandbox does not start, the session is still created. In such a session, `session.error` events report a failed mount or copy, or a `working_directory` that cannot be created, and can report other causes. Messages the session accepted in `initial_events` are kept if the sandbox does not start, so do not send them again. In a session with no S3 resource and no S3 skills folder, a request with `initial_events` can wait for the sandbox and fail if it does not start.

[Parameters, response and examples](beta/bedrock/sessions/create.md)

### List Sessions

**GET** `/anthropic/v1/sessions`

List Sessions

[Parameters, response and examples](beta/bedrock/sessions/list.md)

### Get Session

**GET** `/anthropic/v1/sessions/{session_id}`

Get Session

[Parameters, response and examples](beta/bedrock/sessions/retrieve.md)

### Update Session

**POST** `/anthropic/v1/sessions/{session_id}`

Update Session

[Parameters, response and examples](beta/bedrock/sessions/update.md)

### Delete Session

**DELETE** `/anthropic/v1/sessions/{session_id}`

Delete Session

[Parameters, response and examples](beta/bedrock/sessions/delete.md)

### Archive Session

**POST** `/anthropic/v1/sessions/{session_id}/archive`

Archive Session

[Parameters, response and examples](beta/bedrock/sessions/archive.md)

## Beta › Bedrock › Sessions › Events

### List Events

**GET** `/anthropic/v1/sessions/{session_id}/events`

Lists the session's events. The result of a built-in tool call can be a `user.tool_result` event or an `agent.tool_result` event, so handle both.

[Parameters, response and examples](beta/bedrock/sessions/events/list.md)

### Send Events

**POST** `/anthropic/v1/sessions/{session_id}/events`

Sends events to the session. Unless it holds only `user.interrupt` events, the request tries to start the session's sandbox if none is running. In a session that has an `s3_mount` or `s3_object` resource, the request does not wait for the sandbox: if the sandbox does not start, the request still succeeds. In such a session, `session.error` events report a failed mount or copy, or a `working_directory` that cannot be created, and can report other causes. Messages the session accepted are kept if the sandbox does not start, so do not send them again. In a session with no S3 resource and no S3 skills folder, the request can wait for the sandbox and fail if it does not start.

[Parameters, response and examples](beta/bedrock/sessions/events/send.md)

### Stream Events

**GET** `/anthropic/v1/sessions/{session_id}/events/stream`

Streams the session's events. The result of a built-in tool call can be a `user.tool_result` event or an `agent.tool_result` event, so handle both.

[Parameters, response and examples](beta/bedrock/sessions/events/stream.md)

## Beta › Bedrock › Sessions › Threads

### List Session Threads

**GET** `/anthropic/v1/sessions/{session_id}/threads`

List Session Threads

[Parameters, response and examples](beta/bedrock/sessions/threads/list.md)

### Get Session Thread

**GET** `/anthropic/v1/sessions/{session_id}/threads/{thread_id}`

Get Session Thread

[Parameters, response and examples](beta/bedrock/sessions/threads/retrieve.md)

### Archive Session Thread

**POST** `/anthropic/v1/sessions/{session_id}/threads/{thread_id}/archive`

Archive Session Thread

[Parameters, response and examples](beta/bedrock/sessions/threads/archive.md)

## Beta › Bedrock › Sessions › Threads › Events

### List Session Thread Events

**GET** `/anthropic/v1/sessions/{session_id}/threads/{thread_id}/events`

Lists the thread's events. The result of a built-in tool call can be a `user.tool_result` event or an `agent.tool_result` event, so handle both.

[Parameters, response and examples](beta/bedrock/sessions/threads/events/list.md)

### Stream Session Thread Events

**GET** `/anthropic/v1/sessions/{session_id}/threads/{thread_id}/stream`

Streams the thread's events. The result of a built-in tool call can be a `user.tool_result` event or an `agent.tool_result` event, so handle both.

[Parameters, response and examples](beta/bedrock/sessions/threads/events/stream.md)

## Beta › Bedrock › Memory Stores

To set up the client, see [Claude Managed Agents for Amazon Bedrock](../api-guides/managed-agents/amazon-bedrock.md).

### Create a Memory Store

**POST** `/anthropic/v1/memory_stores`

Create a Memory Store

[Parameters, response and examples](beta/bedrock/memory-stores/create.md)

### List Memory Stores

**GET** `/anthropic/v1/memory_stores`

List Memory Stores

[Parameters, response and examples](beta/bedrock/memory-stores/list.md)

### Retrieve a Memory Store

**GET** `/anthropic/v1/memory_stores/{memory_store_id}`

Retrieve a Memory Store

[Parameters, response and examples](beta/bedrock/memory-stores/retrieve.md)

### Update a Memory Store

**POST** `/anthropic/v1/memory_stores/{memory_store_id}`

Update a Memory Store

[Parameters, response and examples](beta/bedrock/memory-stores/update.md)

### Delete a Memory Store

**DELETE** `/anthropic/v1/memory_stores/{memory_store_id}`

Delete a Memory Store

[Parameters, response and examples](beta/bedrock/memory-stores/delete.md)

### Archive a Memory Store

**POST** `/anthropic/v1/memory_stores/{memory_store_id}/archive`

Archive a Memory Store

[Parameters, response and examples](beta/bedrock/memory-stores/archive.md)

## Beta › Bedrock › Memory Stores › Memories

### Create a Memory

**POST** `/anthropic/v1/memory_stores/{memory_store_id}/memories`

Create a Memory

[Parameters, response and examples](beta/bedrock/memory-stores/memories/create.md)

### List Memories

**GET** `/anthropic/v1/memory_stores/{memory_store_id}/memories`

List Memories

[Parameters, response and examples](beta/bedrock/memory-stores/memories/list.md)

### Retrieve a Memory

**GET** `/anthropic/v1/memory_stores/{memory_store_id}/memories/{memory_id}`

Retrieve a Memory

[Parameters, response and examples](beta/bedrock/memory-stores/memories/retrieve.md)

### Update a Memory

**POST** `/anthropic/v1/memory_stores/{memory_store_id}/memories/{memory_id}`

Update a Memory

[Parameters, response and examples](beta/bedrock/memory-stores/memories/update.md)

### Delete a Memory

**DELETE** `/anthropic/v1/memory_stores/{memory_store_id}/memories/{memory_id}`

Delete a Memory

[Parameters, response and examples](beta/bedrock/memory-stores/memories/delete.md)

## Beta › Bedrock › Memory Stores › Memory Versions

### List Memory Versions

**GET** `/anthropic/v1/memory_stores/{memory_store_id}/memory_versions`

List Memory Versions

[Parameters, response and examples](beta/bedrock/memory-stores/memory-versions/list.md)

### Retrieve a Memory Version

**GET** `/anthropic/v1/memory_stores/{memory_store_id}/memory_versions/{memory_version_id}`

Retrieve a Memory Version

[Parameters, response and examples](beta/bedrock/memory-stores/memory-versions/retrieve.md)

### Redact a Memory Version

**POST** `/anthropic/v1/memory_stores/{memory_store_id}/memory_versions/{memory_version_id}/redact`

Redact a Memory Version

[Parameters, response and examples](beta/bedrock/memory-stores/memory-versions/redact.md)
