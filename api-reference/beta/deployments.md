---
title: "Deployments (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/deployments
description: "Archive Deployment, Create Deployment, List Deployments, Pause Deployment, Get Deployment, Run Deployment Now, Unpause Deployment, Update Deployment"
---

# Deployments (Beta)

## Create Deployment

**POST** `/v1/deployments`

Create Deployment

[Parameters, response and examples](deployments/create.md)

## List Deployments

**GET** `/v1/deployments`

List Deployments

[Parameters, response and examples](deployments/list.md)

## Get Deployment

**GET** `/v1/deployments/{deployment_id}`

Get Deployment

[Parameters, response and examples](deployments/retrieve.md)

## Update Deployment

**POST** `/v1/deployments/{deployment_id}`

Update Deployment

[Parameters, response and examples](deployments/update.md)

## Archive Deployment

**POST** `/v1/deployments/{deployment_id}/archive`

Archive Deployment

[Parameters, response and examples](deployments/archive.md)

## Run Deployment Now

**POST** `/v1/deployments/{deployment_id}/run`

Run Deployment Now

[Parameters, response and examples](deployments/run.md)

## Pause Deployment

**POST** `/v1/deployments/{deployment_id}/pause`

Pause Deployment

[Parameters, response and examples](deployments/pause.md)

## Unpause Deployment

**POST** `/v1/deployments/{deployment_id}/unpause`

Unpause Deployment

[Parameters, response and examples](deployments/unpause.md)

## Domain types

### Beta Managed Agents Agent Archived Deployment Paused Reason Error Object

- `BetaManagedAgentsAgentArchivedDeploymentPausedReasonErrorObject object`

  The deployment's agent was archived.

  - `type: "agent_archived_error"`

### Beta Managed Agents Cron Schedule

- `BetaManagedAgentsCronSchedule object`

  5-field POSIX cron schedule with computed runtime timestamps.

  - `type: "cron"`
  - `expression: string`

    5-field POSIX cron expression: minute hour day-of-month month day-of-week (e.g., "0 9 * * 1-5" for weekdays at 9am). Day-of-week is 0-7 where 0 and 7 both mean Sunday. Extended cron syntax - seconds or year fields, and the special characters L, W, #, and ? - is not supported, nor are predefined shortcuts (@daily).

    minLength: 1, maxLength: 256

  - `timezone: string`

    IANA timezone identifier (e.g., "America/Los_Angeles", "UTC").

    minLength: 1

  - `last_run_at: optional string or null`

    Time the most recent scheduled run actually started. Null until one completes; preserved after the deployment is archived. Manual runs do not update this.

    format: date-time

  - `upcoming_runs_at: optional array of string`

    Up to 5 timestamps of upcoming cron occurrences. Non-empty for active and paused deployments (reflects what the schedule would do if unpaused); empty once the deployment is archived (`archived_at` set). Each fire is offset by a small per-schedule jitter, so a run will actually start at or shortly after its listed time.

### Beta Managed Agents Cron Schedule Params

- `BetaManagedAgentsCronScheduleParams object`

  5-field POSIX cron schedule. Literal wall-clock matching in the configured timezone.

  - `type: "cron"`
  - `expression: string`

    5-field POSIX cron expression: minute hour day-of-month month day-of-week (e.g., "0 9 * * 1-5" for weekdays at 9am). Day-of-week is 0-7 where 0 and 7 both mean Sunday. Extended cron syntax - seconds or year fields, and the special characters L, W, #, and ? - is not supported, nor are predefined shortcuts (@daily).

    minLength: 1, maxLength: 256

  - `timezone: string`

    Required. IANA timezone identifier (e.g., "America/Los_Angeles", "UTC"). Validated against the IANA timezone database.

    minLength: 1

### Beta Managed Agents Deployment

- `BetaManagedAgentsDeployment object`

  A deployment is a configured instance of an agent — it binds the agent to everything needed to run it autonomously: an environment, credentials, initial events, and an optional schedule.

  - `type: "deployment"`
  - `id: string`

    Unique identifier for this deployment.

  - `agent: BetaManagedAgentsAgentReference`

    Reference to the agent this deployment runs, resolved to a concrete version.

    - `type: "agent"`
    - `id: string`
    - `version: number`

      format: int32

  - `archived_at: string or null`

    Time the deployment was archived. Null if not archived.

    format: date-time

  - `async_tools: BetaManagedAgentsSessionAsyncTools`

    Whether the agent can keep working and respond to messages while its tool calls run. Applies to each session created from this deployment.

    - `BetaManagedAgentsSessionAsyncToolsEnabled object`

      The agent can keep working while its tool calls run.

      - `type: "enabled"`
    - `BetaManagedAgentsSessionAsyncToolsDisabled object`

      The agent waits for the results of its tool calls before resuming work.

      - `type: "disabled"`
  - `created_at: string`

    Time the deployment was created.

    format: date-time

  - `description: string or null`

    Description of what the deployment does.

  - `environment_id: string`

    ID of the `environment` where sessions run.

  - `initial_events: array of BetaManagedAgentsDeploymentInitialEvent`

    Events sent to each session immediately after creation.

    - `BetaManagedAgentsDeploymentUserMessageEvent object`

      A user message sent to the session.

      - `type: "user.message"`
      - `content: array of BetaManagedAgentsTextBlock or BetaManagedAgentsImageBlock or BetaManagedAgentsDocumentBlock or BetaManagedAgentsRedactedBlock`

        Array of content blocks for the user message.

        - `BetaManagedAgentsTextBlock object`

          Regular text content.

          - `type: "text"`
          - `text: string`

            The text content.

            minLength: 1

        - `BetaManagedAgentsImageBlock object`

          Image content specified directly as base64 data or as a reference via a URL.

          - `type: "image"`
          - `source: BetaManagedAgentsBase64ImageSource or BetaManagedAgentsURLImageSource or BetaManagedAgentsFileImageSource`

            The source of the image data.

            - `BetaManagedAgentsBase64ImageSource object`

              Base64-encoded image data.

              - `type: "base64"`
              - `data: string`

                Base64-encoded image data.

                minLength: 1

              - `media_type: string`

                MIME type of the image (e.g., "image/png", "image/jpeg", "image/gif", "image/webp").

                minLength: 1

            - `BetaManagedAgentsURLImageSource object`

              Image referenced by URL.

              - `type: "url"`
              - `url: string`

                URL of the image to fetch.

                minLength: 1

            - `BetaManagedAgentsFileImageSource object`

              Image referenced by file ID.

              - `type: "file"`
              - `file_id: string`

                ID of a previously uploaded file.

                minLength: 1

        - `BetaManagedAgentsDocumentBlock object`

          Document content, either specified directly as base64 data, as text, or as a reference via a URL.

          - `type: "document"`
          - `source: BetaManagedAgentsBase64DocumentSource or BetaManagedAgentsPlainTextDocumentSource or BetaManagedAgentsURLDocumentSource or BetaManagedAgentsFileDocumentSource`

            The source of the document data.

            - `BetaManagedAgentsBase64DocumentSource object`

              Base64-encoded document data.

              - `type: "base64"`
              - `data: string`

                Base64-encoded document data.

                minLength: 1

              - `media_type: string`

                MIME type of the document (e.g., "application/pdf").

                minLength: 1

            - `BetaManagedAgentsPlainTextDocumentSource object`

              Plain text document content.

              - `type: "text"`
              - `data: string`

                The plain text content.

                minLength: 1

              - `media_type: "text/plain"`

                MIME type of the text content. Must be "text/plain".

            - `BetaManagedAgentsURLDocumentSource object`

              Document referenced by URL.

              - `type: "url"`
              - `url: string`

                URL of the document to fetch.

                minLength: 1

            - `BetaManagedAgentsFileDocumentSource object`

              Document referenced by file ID.

              - `type: "file"`
              - `file_id: string`

                ID of a previously uploaded file.

                minLength: 1

          - `context: optional string or null`

            Additional context about the document for the model.

          - `title: optional string or null`

            The title of the document.

        - `BetaManagedAgentsRedactedBlock object`

          Placeholder for content withheld by Anthropic model policy.

          - `type: "redacted"`
    - `BetaManagedAgentsDeploymentUserDefineOutcomeEvent object`

      An outcome the agent should work toward. The agent begins work on receipt.

      - `type: "user.define_outcome"`
      - `description: string`

        What the agent should produce. This is the task specification.

      - `rubric: BetaManagedAgentsFileRubric or BetaManagedAgentsTextRubric`

        How to grade the outcome. Text or file reference.

        - `BetaManagedAgentsFileRubric object`

          Rubric referenced by a file uploaded via the Files API.

          - `type: "file"`
          - `file_id: string`

            ID of the rubric file.

        - `BetaManagedAgentsTextRubric object`

          Rubric content provided inline as text.

          - `type: "text"`
          - `content: string`

            Rubric content. Plain text or markdown — the grader treats it as freeform text.

      - `max_iterations: optional number or null`

        Eval→revision cycles before giving up. Default 3, max 20.

        format: int32

    - `BetaManagedAgentsDeploymentSystemMessageEvent object`

      Privileged context for the accompanying turn and all subsequent turns, appended to the session's system context as a `role: "system"` turn rather than replacing the top-level system prompt.

      - `type: "system.message"`
      - `content: array of BetaManagedAgentsSystemContentBlock`

        System content blocks to append. Text-only.

        - `type: "text"`
        - `text: string`

          The text content.

          minLength: 1

  - `metadata: map[string]`

    Arbitrary key-value metadata. Maximum 16 pairs.

  - `name: string`

    Human-readable name.

  - `paused_reason: BetaManagedAgentsDeploymentPausedReason or null`

    Why the deployment is `paused`. Non-null exactly when `status` is `paused`; null otherwise.

    - `BetaManagedAgentsManualDeploymentPausedReason object`

      The caller invoked the pause endpoint on the deployment.

      - `type: "manual"`
    - `BetaManagedAgentsErrorDeploymentPausedReason object`

      A scheduled fire recorded a failed run whose error auto-pauses the deployment.

      - `type: "error"`
      - `error: BetaManagedAgentsDeploymentPausedReasonErrorObject`

        The failed run's error.

        - `BetaManagedAgentsEnvironmentArchivedDeploymentPausedReasonErrorObject object`

          The deployment's environment was archived.

          - `type: "environment_archived_error"`
        - `BetaManagedAgentsAgentArchivedDeploymentPausedReasonErrorObject object`

          The deployment's agent was archived.

          - `type: "agent_archived_error"`
        - `BetaManagedAgentsEnvironmentNotFoundDeploymentPausedReasonErrorObject object`

          The deployment's environment no longer exists.

          - `type: "environment_not_found_error"`
        - `BetaManagedAgentsVaultNotFoundDeploymentPausedReasonErrorObject object`

          A vault referenced by the deployment no longer exists.

          - `type: "vault_not_found_error"`
        - `BetaManagedAgentsFileNotFoundDeploymentPausedReasonErrorObject object`

          A file resource referenced by the deployment no longer exists.

          - `type: "file_not_found_error"`
        - `BetaManagedAgentsSessionResourceNotFoundDeploymentPausedReasonErrorObject object`

          A referenced resource no longer exists and its kind was not reported.

          - `type: "session_resource_not_found_error"`
        - `BetaManagedAgentsWorkspaceArchivedDeploymentPausedReasonErrorObject object`

          The deployment's workspace was archived.

          - `type: "workspace_archived_error"`
        - `BetaManagedAgentsOrganizationDisabledDeploymentPausedReasonErrorObject object`

          The deployment's organization is disabled.

          - `type: "organization_disabled_error"`
        - `BetaManagedAgentsMemoryStoreArchivedDeploymentPausedReasonErrorObject object`

          A memory store referenced by the deployment is archived.

          - `type: "memory_store_archived_error"`
        - `BetaManagedAgentsSkillNotFoundDeploymentPausedReasonErrorObject object`

          A skill referenced by the deployment's agent no longer exists.

          - `type: "skill_not_found_error"`
        - `BetaManagedAgentsVaultArchivedDeploymentPausedReasonErrorObject object`

          A vault referenced by the deployment is archived.

          - `type: "vault_archived_error"`
        - `BetaManagedAgentsUnknownDeploymentPausedReasonErrorObject object`

          An unrecognized error auto-paused the deployment. A fallback variant; matches a run whose `error.type` is `unknown_error`.

          - `type: "unknown_error"`
        - `BetaManagedAgentsSelfHostedResourcesUnsupportedDeploymentPausedReasonErrorObject object`

          The deployment configures resources, but its environment is self-hosted and cannot mount them.

          - `type: "self_hosted_resources_unsupported_error"`
        - `BetaManagedAgentsMCPEgressBlockedDeploymentPausedReasonErrorObject object`

          An MCP server host used by the deployment's agent is blocked by the environment's network policy.

          - `type: "mcp_egress_blocked_error"`
  - `resources: array of BetaManagedAgentsSessionResourceConfig`

    Resources attached to sessions created from this deployment. Echoes the input minus write-only credentials.

    - `BetaManagedAgentsGitHubRepositoryResourceConfig object`

      A GitHub repository mounted into each session's container. The authorization token is write-only and never returned.

      - `type: "github_repository"`
      - `url: string`

        Github URL of the repository

      - `checkout: optional BetaManagedAgentsBranchCheckout or BetaManagedAgentsCommitCheckout or null`

        Branch or commit to check out. Defaults to the repository's default branch.

        - `BetaManagedAgentsBranchCheckout object`
          - `type: "branch"`
          - `name: string`

            Branch name to check out.

            minLength: 1, maxLength: 255

        - `BetaManagedAgentsCommitCheckout object`
          - `type: "commit"`
          - `sha: string`

            Full commit SHA to check out.

            minLength: 7, maxLength: 64, pattern: `^[0-9a-fA-F]+$`

      - `mount_path: optional string or null`

        Mount path in the container. Defaults to `/workspace/<repo-name>`.

    - `BetaManagedAgentsFileResourceConfig object`

      A file mounted into each session's container.

      - `type: "file"`
      - `file_id: string`

        ID of a previously uploaded file.

      - `mount_path: optional string or null`

        Mount path in the container. Defaults to `/mnt/session/uploads/<file_id>`.

    - `BetaManagedAgentsMemoryStoreResourceConfig object`

      A memory store attached to each session created from this deployment.

      - `type: "memory_store"`
      - `memory_store_id: string`

        The memory store ID (memstore_...). Must belong to the caller's organization and workspace.

      - `access: optional "read_write" or "read_only" or null`

        Access mode for the mounted store. Defaults to `read_write`. `read_only` mounts the store as a read-only filesystem.

        - `"read_write"`
        - `"read_only"`
      - `instructions: optional string or null`

        Per-attachment guidance for the agent on how to use this store. Rendered into the memory section of the system prompt. Max 4096 chars.

  - `schedule: BetaManagedAgentsSchedule or null`

    Recurring cron schedule. Presence enables scheduled execution; null means manual-only. Includes computed timestamps (next fire times, last run) on the cron variant.

    - `type: "cron"`
    - `expression: string`

      5-field POSIX cron expression: minute hour day-of-month month day-of-week (e.g., "0 9 * * 1-5" for weekdays at 9am). Day-of-week is 0-7 where 0 and 7 both mean Sunday. Extended cron syntax - seconds or year fields, and the special characters L, W, #, and ? - is not supported, nor are predefined shortcuts (@daily).

      minLength: 1, maxLength: 256

    - `timezone: string`

      IANA timezone identifier (e.g., "America/Los_Angeles", "UTC").

      minLength: 1

    - `last_run_at: optional string or null`

      Time the most recent scheduled run actually started. Null until one completes; preserved after the deployment is archived. Manual runs do not update this.

      format: date-time

    - `upcoming_runs_at: optional array of string`

      Up to 5 timestamps of upcoming cron occurrences. Non-empty for active and paused deployments (reflects what the schedule would do if unpaused); empty once the deployment is archived (`archived_at` set). Each fire is offset by a small per-schedule jitter, so a run will actually start at or shortly after its listed time.

  - `status: BetaManagedAgentsDeploymentStatus`

    Computed status of the deployment: `active` or `paused`. Archived deployments report `active` with `archived_at` set.

    - `"active"`

      The deployment is active and can run sessions. Archived deployments also report this status; check `archived_at` to distinguish them.

    - `"paused"`

      The deployment is paused. Autonomous triggers are suppressed; manual runs are still permitted.

  - `updated_at: string`

    Time the deployment was last updated.

    format: date-time

  - `vault_ids: array of string`

    Vault IDs supplying stored credentials for sessions created from this deployment.

  - `budget: optional BetaManagedAgentsBudgetLimit or null`

    Spend ceiling stamped onto each session created from this deployment. Absent when no budget is set.

    - `type: "limit"`
    - `max_list_cost: BetaMonetaryAmount`

      Maximum list cost the session may accrue. List price is used regardless of any negotiated discount, so the cap fires at or before the actual charge.

      - `amount: string`

        Amount in minor units of the currency, as an integer decimal string with no leading zeros: "2500" is $25.00 and "50" is fifty cents. A string rather than a number so no float rounding is ever applied.

        maxLength: 19, pattern: `^(0|[1-9]\d*)$`

      - `currency: BetaCurrency`

        Uppercase ISO-4217 currency code. `USD` is the only currency currently supported; the accepted set is closed and grows only when a new currency is priced.

### Beta Managed Agents Deployment Initial Event

- `BetaManagedAgentsDeploymentInitialEvent = BetaManagedAgentsDeploymentUserMessageEvent or BetaManagedAgentsDeploymentUserDefineOutcomeEvent or BetaManagedAgentsDeploymentSystemMessageEvent`

  An event sent to a session immediately after it is created. Supports `user.message`, `user.define_outcome`, and `system.message`.

  - `BetaManagedAgentsDeploymentUserMessageEvent object`, described above
  - `BetaManagedAgentsDeploymentUserDefineOutcomeEvent object`, described above
  - `BetaManagedAgentsDeploymentSystemMessageEvent object`, described above

### Beta Managed Agents Deployment Initial Event Params

- `BetaManagedAgentsDeploymentInitialEventParams = BetaManagedAgentsUserMessageEventParams or BetaManagedAgentsUserDefineOutcomeEventParams or BetaManagedAgentsSystemMessageEventParams`

  An event sent to a session immediately after it is created. Supports `user.message`, `user.define_outcome`, and `system.message`.

  - `BetaManagedAgentsUserMessageEventParams object`

    Parameters for sending a user message to the session.

    - `type: "user.message"`
    - `content: array of BetaManagedAgentsTextBlock or BetaManagedAgentsImageBlock or BetaManagedAgentsDocumentBlock or BetaManagedAgentsRedactedBlock`

      Array of content blocks for the user message.

      - `BetaManagedAgentsTextBlock object`, described above
      - `BetaManagedAgentsImageBlock object`, described above
      - `BetaManagedAgentsDocumentBlock object`, described above
      - `BetaManagedAgentsRedactedBlock object`

        Placeholder for content withheld by Anthropic model policy.

        - `type: "redacted"`
  - `BetaManagedAgentsUserDefineOutcomeEventParams object`

    Parameters for defining an outcome the agent should work toward. The agent begins work on receipt.

    - `type: "user.define_outcome"`
    - `description: string`

      What the agent should produce. This is the task specification.

    - `rubric: BetaManagedAgentsFileRubricParams or BetaManagedAgentsTextRubricParams`

      How to grade the outcome. Text or file reference.

      - `BetaManagedAgentsFileRubricParams object`

        Rubric referenced by a file uploaded via the Files API.

        - `type: "file"`
        - `file_id: string`

          ID of the rubric file.

      - `BetaManagedAgentsTextRubricParams object`

        Rubric content provided inline as text.

        - `type: "text"`
        - `content: string`

          Rubric content. Plain text or markdown — the grader treats it as freeform text. Maximum 262144 characters.

          maxLength: 262144

    - `max_iterations: optional number or null`

      Eval→revision cycles before giving up. Default 3, max 20.

      format: int32

  - `BetaManagedAgentsSystemMessageEventParams object`

    Privileged context for the accompanying turn and all subsequent turns, appended to the session's system context as a `role: "system"` turn rather than replacing the top-level system prompt. At most one per request: it must be the final event and immediately follow the `user.message`, `user.tool_result`, or `user.custom_tool_result` it accompanies. Only supported on models that accept mid-conversation system messages.

    - `type: "system.message"`
    - `content: array of BetaManagedAgentsSystemContentBlock`

      System content blocks to append. Text-only.

      - `type: "text"`
      - `text: string`

        The text content.

        minLength: 1

### Beta Managed Agents Deployment Paused Reason

- `BetaManagedAgentsDeploymentPausedReason = BetaManagedAgentsManualDeploymentPausedReason or BetaManagedAgentsErrorDeploymentPausedReason`

  Why a deployment is paused. Non-null exactly when `status` is `paused`.

  - `BetaManagedAgentsManualDeploymentPausedReason object`

    The caller invoked the pause endpoint on the deployment.

    - `type: "manual"`
  - `BetaManagedAgentsErrorDeploymentPausedReason object`, described above

### Beta Managed Agents Deployment Paused Reason Error Object

- `BetaManagedAgentsDeploymentPausedReasonErrorObject = BetaManagedAgentsEnvironmentArchivedDeploymentPausedReasonErrorObject or BetaManagedAgentsAgentArchivedDeploymentPausedReasonErrorObject or BetaManagedAgentsEnvironmentNotFoundDeploymentPausedReasonErrorObject or 11 more`

  The error that triggered an auto-pause. Matches the failed run's `error.type`.

  - `BetaManagedAgentsEnvironmentArchivedDeploymentPausedReasonErrorObject object`

    The deployment's environment was archived.

    - `type: "environment_archived_error"`
  - `BetaManagedAgentsAgentArchivedDeploymentPausedReasonErrorObject object`

    The deployment's agent was archived.

    - `type: "agent_archived_error"`
  - `BetaManagedAgentsEnvironmentNotFoundDeploymentPausedReasonErrorObject object`

    The deployment's environment no longer exists.

    - `type: "environment_not_found_error"`
  - `BetaManagedAgentsVaultNotFoundDeploymentPausedReasonErrorObject object`

    A vault referenced by the deployment no longer exists.

    - `type: "vault_not_found_error"`
  - `BetaManagedAgentsFileNotFoundDeploymentPausedReasonErrorObject object`

    A file resource referenced by the deployment no longer exists.

    - `type: "file_not_found_error"`
  - `BetaManagedAgentsSessionResourceNotFoundDeploymentPausedReasonErrorObject object`

    A referenced resource no longer exists and its kind was not reported.

    - `type: "session_resource_not_found_error"`
  - `BetaManagedAgentsWorkspaceArchivedDeploymentPausedReasonErrorObject object`

    The deployment's workspace was archived.

    - `type: "workspace_archived_error"`
  - `BetaManagedAgentsOrganizationDisabledDeploymentPausedReasonErrorObject object`

    The deployment's organization is disabled.

    - `type: "organization_disabled_error"`
  - `BetaManagedAgentsMemoryStoreArchivedDeploymentPausedReasonErrorObject object`

    A memory store referenced by the deployment is archived.

    - `type: "memory_store_archived_error"`
  - `BetaManagedAgentsSkillNotFoundDeploymentPausedReasonErrorObject object`

    A skill referenced by the deployment's agent no longer exists.

    - `type: "skill_not_found_error"`
  - `BetaManagedAgentsVaultArchivedDeploymentPausedReasonErrorObject object`

    A vault referenced by the deployment is archived.

    - `type: "vault_archived_error"`
  - `BetaManagedAgentsUnknownDeploymentPausedReasonErrorObject object`

    An unrecognized error auto-paused the deployment. A fallback variant; matches a run whose `error.type` is `unknown_error`.

    - `type: "unknown_error"`
  - `BetaManagedAgentsSelfHostedResourcesUnsupportedDeploymentPausedReasonErrorObject object`

    The deployment configures resources, but its environment is self-hosted and cannot mount them.

    - `type: "self_hosted_resources_unsupported_error"`
  - `BetaManagedAgentsMCPEgressBlockedDeploymentPausedReasonErrorObject object`

    An MCP server host used by the deployment's agent is blocked by the environment's network policy.

    - `type: "mcp_egress_blocked_error"`

### Beta Managed Agents Deployment Status

- `BetaManagedAgentsDeploymentStatus = "active" or "paused"`

  Lifecycle status of a deployment.

  - `"active"`

    The deployment is active and can run sessions. Archived deployments also report this status; check `archived_at` to distinguish them.

  - `"paused"`

    The deployment is paused. Autonomous triggers are suppressed; manual runs are still permitted.

### Beta Managed Agents Deployment System Message Event

- `BetaManagedAgentsDeploymentSystemMessageEvent object`, described above

### Beta Managed Agents Deployment User Define Outcome Event

- `BetaManagedAgentsDeploymentUserDefineOutcomeEvent object`, described above

### Beta Managed Agents Deployment User Message Event

- `BetaManagedAgentsDeploymentUserMessageEvent object`, described above

### Beta Managed Agents Environment Archived Deployment Paused Reason Error Object

- `BetaManagedAgentsEnvironmentArchivedDeploymentPausedReasonErrorObject object`

  The deployment's environment was archived.

  - `type: "environment_archived_error"`

### Beta Managed Agents Environment Not Found Deployment Paused Reason Error Object

- `BetaManagedAgentsEnvironmentNotFoundDeploymentPausedReasonErrorObject object`

  The deployment's environment no longer exists.

  - `type: "environment_not_found_error"`

### Beta Managed Agents Error Deployment Paused Reason

- `BetaManagedAgentsErrorDeploymentPausedReason object`, described above

### Beta Managed Agents File Not Found Deployment Paused Reason Error Object

- `BetaManagedAgentsFileNotFoundDeploymentPausedReasonErrorObject object`

  A file resource referenced by the deployment no longer exists.

  - `type: "file_not_found_error"`

### Beta Managed Agents File Resource Config

- `BetaManagedAgentsFileResourceConfig object`, described above

### Beta Managed Agents GitHub Repository Resource Config

- `BetaManagedAgentsGitHubRepositoryResourceConfig object`, described above

### Beta Managed Agents Manual Deployment Paused Reason

- `BetaManagedAgentsManualDeploymentPausedReason object`

  The caller invoked the pause endpoint on the deployment.

  - `type: "manual"`

### Beta Managed Agents MCP Egress Blocked Deployment Paused Reason Error Object

- `BetaManagedAgentsMCPEgressBlockedDeploymentPausedReasonErrorObject object`

  An MCP server host used by the deployment's agent is blocked by the environment's network policy.

  - `type: "mcp_egress_blocked_error"`

### Beta Managed Agents Memory Store Archived Deployment Paused Reason Error Object

- `BetaManagedAgentsMemoryStoreArchivedDeploymentPausedReasonErrorObject object`

  A memory store referenced by the deployment is archived.

  - `type: "memory_store_archived_error"`

### Beta Managed Agents Memory Store Resource Config

- `BetaManagedAgentsMemoryStoreResourceConfig object`, described above

### Beta Managed Agents Organization Disabled Deployment Paused Reason Error Object

- `BetaManagedAgentsOrganizationDisabledDeploymentPausedReasonErrorObject object`

  The deployment's organization is disabled.

  - `type: "organization_disabled_error"`

### Beta Managed Agents Schedule

- `BetaManagedAgentsSchedule object`

  A recurring schedule with computed runtime timestamps. Discriminated union — only cron is supported currently.

  - `type: "cron"`
  - `expression: string`

    5-field POSIX cron expression: minute hour day-of-month month day-of-week (e.g., "0 9 * * 1-5" for weekdays at 9am). Day-of-week is 0-7 where 0 and 7 both mean Sunday. Extended cron syntax - seconds or year fields, and the special characters L, W, #, and ? - is not supported, nor are predefined shortcuts (@daily).

    minLength: 1, maxLength: 256

  - `timezone: string`

    IANA timezone identifier (e.g., "America/Los_Angeles", "UTC").

    minLength: 1

  - `last_run_at: optional string or null`

    Time the most recent scheduled run actually started. Null until one completes; preserved after the deployment is archived. Manual runs do not update this.

    format: date-time

  - `upcoming_runs_at: optional array of string`

    Up to 5 timestamps of upcoming cron occurrences. Non-empty for active and paused deployments (reflects what the schedule would do if unpaused); empty once the deployment is archived (`archived_at` set). Each fire is offset by a small per-schedule jitter, so a run will actually start at or shortly after its listed time.

### Beta Managed Agents Schedule Params

- `BetaManagedAgentsScheduleParams object`

  A recurring schedule. Discriminated union — only cron is supported currently.

  - `type: "cron"`
  - `expression: string`

    5-field POSIX cron expression: minute hour day-of-month month day-of-week (e.g., "0 9 * * 1-5" for weekdays at 9am). Day-of-week is 0-7 where 0 and 7 both mean Sunday. Extended cron syntax - seconds or year fields, and the special characters L, W, #, and ? - is not supported, nor are predefined shortcuts (@daily).

    minLength: 1, maxLength: 256

  - `timezone: string`

    Required. IANA timezone identifier (e.g., "America/Los_Angeles", "UTC"). Validated against the IANA timezone database.

    minLength: 1

### Beta Managed Agents Self Hosted Resources Unsupported Deployment Paused Reason Error Object

- `BetaManagedAgentsSelfHostedResourcesUnsupportedDeploymentPausedReasonErrorObject object`

  The deployment configures resources, but its environment is self-hosted and cannot mount them.

  - `type: "self_hosted_resources_unsupported_error"`

### Beta Managed Agents Session Resource Config

- `BetaManagedAgentsSessionResourceConfig = BetaManagedAgentsGitHubRepositoryResourceConfig or BetaManagedAgentsFileResourceConfig or BetaManagedAgentsMemoryStoreResourceConfig`

  A configured session resource. Echoes the input minus write-only credentials.

  - `BetaManagedAgentsGitHubRepositoryResourceConfig object`, described above
  - `BetaManagedAgentsFileResourceConfig object`, described above
  - `BetaManagedAgentsMemoryStoreResourceConfig object`, described above

### Beta Managed Agents Session Resource Not Found Deployment Paused Reason Error Object

- `BetaManagedAgentsSessionResourceNotFoundDeploymentPausedReasonErrorObject object`

  A referenced resource no longer exists and its kind was not reported.

  - `type: "session_resource_not_found_error"`

### Beta Managed Agents Skill Not Found Deployment Paused Reason Error Object

- `BetaManagedAgentsSkillNotFoundDeploymentPausedReasonErrorObject object`

  A skill referenced by the deployment's agent no longer exists.

  - `type: "skill_not_found_error"`

### Beta Managed Agents Unknown Deployment Paused Reason Error Object

- `BetaManagedAgentsUnknownDeploymentPausedReasonErrorObject object`

  An unrecognized error auto-paused the deployment. A fallback variant; matches a run whose `error.type` is `unknown_error`.

  - `type: "unknown_error"`

### Beta Managed Agents Vault Archived Deployment Paused Reason Error Object

- `BetaManagedAgentsVaultArchivedDeploymentPausedReasonErrorObject object`

  A vault referenced by the deployment is archived.

  - `type: "vault_archived_error"`

### Beta Managed Agents Vault Not Found Deployment Paused Reason Error Object

- `BetaManagedAgentsVaultNotFoundDeploymentPausedReasonErrorObject object`

  A vault referenced by the deployment no longer exists.

  - `type: "vault_not_found_error"`

### Beta Managed Agents Workspace Archived Deployment Paused Reason Error Object

- `BetaManagedAgentsWorkspaceArchivedDeploymentPausedReasonErrorObject object`

  The deployment's workspace was archived.

  - `type: "workspace_archived_error"`
