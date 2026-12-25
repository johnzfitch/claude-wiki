---
title: "Run Deployment Now (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/deployments/run
description: "POST /v1/deployments/{deployment_id}/run"
updated: 2026-12-14
---

# Run Deployment Now (Beta)

**POST** `/v1/deployments/{deployment_id}/run`

Run Deployment Now

## Path parameters

- `deployment_id: string`

  Unique identifier of the deployment to run.

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../versioning.md).

- `"anthropic-beta": optional array of AnthropicBeta`

  This endpoint is in beta: requests must send `managed-agents-2026-04-01` in this header.

  All values: [Anthropic Beta](../../beta.md#anthropic-beta)

- `"anthropic-workspace-id": optional string`

  Optional header to select the Workspace for this request. The value is a Workspace ID (for example, `wrkspc_011CZkZaBF1tNoB5wlCeusgy`).

  Only needed for credentials that can act on more than one Workspace. A credential that belongs to a specific Workspace may omit it; if sent, it must match that Workspace.

## Returns

- `BetaManagedAgentsDeploymentRun object`

  A persistent, append-only record of a single deployment execution. Records session creation success or failure — no session lifecycle tracking.

  - `type: "deployment_run"`
  - `id: string`

    Unique identifier for this run (`drun_...`).

  - `agent: BetaManagedAgentsAgentReference`

    Snapshot of the agent at fire time. Always fully resolved — deployments pin agent + version.

    - `type: "agent"`
    - `id: string`
    - `version: number`

      format: int32

  - `created_at: string`

    Time this run record was persisted.

    format: date-time

  - `deployment_id: string`

    ID of the deployment that produced this run.

  - `error: BetaManagedAgentsEnvironmentArchivedRunErrorObject or BetaManagedAgentsAgentArchivedRunErrorObject or BetaManagedAgentsEnvironmentNotFoundRunErrorObject or 13 more or null`

    Populated on creation failure. Null on success. Exactly one of `session_id` or `error` is non-null.

    - `BetaManagedAgentsEnvironmentArchivedRunErrorObject object`

      The deployment's environment was archived.

      - `type: "environment_archived_error"`
      - `message: string`

        Human-readable error description.

    - `BetaManagedAgentsAgentArchivedRunErrorObject object`

      The deployment's agent was archived.

      - `type: "agent_archived_error"`
      - `message: string`

        Human-readable error description.

    - `BetaManagedAgentsEnvironmentNotFoundRunErrorObject object`

      The deployment's environment no longer exists.

      - `type: "environment_not_found_error"`
      - `message: string`

        Human-readable error description.

    - `BetaManagedAgentsVaultNotFoundRunErrorObject object`

      A vault referenced by the deployment no longer exists.

      - `type: "vault_not_found_error"`
      - `message: string`

        Human-readable error description.

    - `BetaManagedAgentsVaultArchivedRunErrorObject object`

      A vault referenced by the deployment is archived.

      - `type: "vault_archived_error"`
      - `message: string`

        Human-readable error description.

    - `BetaManagedAgentsFileNotFoundRunErrorObject object`

      A file resource referenced by the deployment no longer exists.

      - `type: "file_not_found_error"`
      - `message: string`

        Human-readable error description.

    - `BetaManagedAgentsMemoryStoreArchivedRunErrorObject object`

      A memory store referenced by the deployment is archived.

      - `type: "memory_store_archived_error"`
      - `message: string`

        Human-readable error description.

    - `BetaManagedAgentsSkillNotFoundRunErrorObject object`

      A skill referenced by the deployment's agent no longer exists.

      - `type: "skill_not_found_error"`
      - `message: string`

        Human-readable error description.

    - `BetaManagedAgentsSessionResourceNotFoundRunErrorObject object`

      A referenced resource no longer exists and its kind was not reported.

      - `type: "session_resource_not_found_error"`
      - `message: string`

        Human-readable error description.

    - `BetaManagedAgentsWorkspaceArchivedRunErrorObject object`

      The deployment's workspace was archived.

      - `type: "workspace_archived_error"`
      - `message: string`

        Human-readable error description.

    - `BetaManagedAgentsOrganizationDisabledRunErrorObject object`

      The deployment's organization is disabled.

      - `type: "organization_disabled_error"`
      - `message: string`

        Human-readable error description.

    - `BetaManagedAgentsSessionRateLimitedRunErrorObject object`

      Session creation was rejected due to rate limiting. The schedule keeps firing; subsequent runs may succeed.

      - `type: "session_rate_limited_error"`
      - `message: string`

        Human-readable error description.

    - `BetaManagedAgentsSessionCreationRejectedRunErrorObject object`

      The session create request was rejected with a non-retryable validation error.

      - `type: "session_creation_rejected_error"`
      - `message: string`

        Human-readable error description.

    - `BetaManagedAgentsUnknownRunErrorObject object`

      An unknown or unexpected error caused the run to fail. A fallback variant; clients that do not recognize a new error type can match on message alone.

      - `type: "unknown_error"`
      - `message: string`

        Human-readable error description.

    - `BetaManagedAgentsSelfHostedResourcesUnsupportedRunErrorObject object`

      The deployment configures resources, but its environment is self-hosted and cannot mount them.

      - `type: "self_hosted_resources_unsupported_error"`
      - `message: string`

        Human-readable error description.

    - `BetaManagedAgentsMCPEgressBlockedRunErrorObject object`

      An MCP server host used by the deployment's agent is blocked by the environment's network policy.

      - `type: "mcp_egress_blocked_error"`
      - `message: string`

        Human-readable error description.

  - `session_id: string or null`

    Populated on success. Null on creation failure. Exactly one of `session_id` or `error` is non-null.

  - `trigger_context: BetaManagedAgentsTriggerContext`

    What triggered this run and trigger-specific metadata.

    - `BetaManagedAgentsScheduleTriggerContext object`

      The run was fired by the deployment's cron schedule.

      - `type: "schedule"`
      - `scheduled_at: string`

        The UTC instant at which the cron expression matched in the configured timezone, before jitter is applied. At most one run is recorded per (`deployment_id`, `scheduled_at`) pair.

        format: date-time

    - `BetaManagedAgentsManualTriggerContext object`

      The run was started manually by creating a session directly against the deployment.

      - `type: "manual"`

## Example

```bash
curl https://api.anthropic.com/v1/deployments/$DEPLOYMENT_ID/run \
    -X POST \
    -H 'Content-Length: 0' \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: managed-agents-2026-04-01' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

### Response (200)

```json
{
  "id": "id",
  "agent": {
    "id": "agent_011CZkYqphY8vELVzwCUpqiQ",
    "type": "agent",
    "version": 1
  },
  "created_at": "2019-12-27T18:11:19.117Z",
  "deployment_id": "deployment_id",
  "error": {
    "message": "message",
    "type": "environment_archived_error"
  },
  "session_id": "session_id",
  "trigger_context": {
    "scheduled_at": "2019-12-27T18:11:19.117Z",
    "type": "schedule"
  },
  "type": "deployment_run"
}
```

## Example (Claude Platform on AWS)

```bash
curl https://aws-external-anthropic.$AWS_REGION.api.aws/v1/deployments/$DEPLOYMENT_ID/run \
    -X POST \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: managed-agents-2026-04-01' \
    --aws-sigv4 "aws:amz:$AWS_REGION:aws-external-anthropic" \
    --user "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
    -H "x-amz-security-token: $AWS_SESSION_TOKEN" \
    -H "anthropic-workspace-id: $ANTHROPIC_AWS_WORKSPACE_ID"
```

## Example (Google Cloud, Anthropic managed)

```bash
curl https://claude.googleapis.com/v1/projects/$ANTHROPIC_GOOGLE_CLOUD_PROJECT/locations/global/workspaces/$ANTHROPIC_GOOGLE_CLOUD_WORKSPACE_ID/invoke/v1/deployments/$DEPLOYMENT_ID/run \
    -X POST \
    -H 'Content-Length: 0' \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: managed-agents-2026-04-01' \
    -H "Authorization: Bearer $(gcloud auth application-default print-access-token)"
```
