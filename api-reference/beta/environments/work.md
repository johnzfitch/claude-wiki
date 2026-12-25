---
title: "Work (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/environments/work
description: "Acknowledge Work, Record Heartbeat, List Work Items, Poll for Work, Get Work Item, Get Queue Statistics, Stop Work, Update Work Item"
updated: 2026-12-06
---

# Work (Beta)

## Get Work Item

**GET** `/v1/environments/{environment_id}/work/{work_id}`

Retrieve detailed information about a specific work item.

This endpoint accepts a Claude API key. It rejects the environment key and the work item's `secret`. On [Claude Platform on AWS](../../../api-guides/build-with-claude/claude-platform-on-aws.md) or [Claude Models on Google Cloud (Anthropic managed)](../../../api-guides/build-with-claude/google-cloud/anthropic-managed.md), use that platform's credentials instead.

[Parameters, response and examples](work/retrieve.md)

## Poll for Work

**GET** `/v1/environments/{environment_id}/work/poll`

Note: these endpoints are called automatically by the pre-built environment worker provided in the SDKs and CLI, for orchestrating sessions with self-hosted sandbox environments. They are included here as a reference; you do not need to invoke them directly.

Long poll for work items in the queue.

[Parameters, response and examples](work/poll.md)

## Acknowledge Work

**POST** `/v1/environments/{environment_id}/work/{work_id}/ack`

Note: these endpoints are called automatically by the pre-built environment worker provided in the SDKs and CLI, for orchestrating sessions with self-hosted sandbox environments. They are included here as a reference; you do not need to invoke them directly.

Acknowledge receipt of a work item, transitioning it from 'queued' to 'starting' and removing it from the queue.

[Parameters, response and examples](work/ack.md)

## Record Heartbeat

**POST** `/v1/environments/{environment_id}/work/{work_id}/heartbeat`

Note: these endpoints are called automatically by the pre-built environment worker provided in the SDKs and CLI, for orchestrating sessions with self-hosted sandbox environments. They are included here as a reference; you do not need to invoke them directly.

Record a heartbeat for a work item to maintain the lease.

[Parameters, response and examples](work/heartbeat.md)

## Stop Work

**POST** `/v1/environments/{environment_id}/work/{work_id}/stop`

Stop a work item, initiating graceful or forced shutdown.

[Parameters, response and examples](work/stop.md)

## List Work Items

**GET** `/v1/environments/{environment_id}/work`

List work items in an environment.

This endpoint accepts the environment key as a bearer token. It rejects a Claude API key. On [Claude Platform on AWS](../../../api-guides/build-with-claude/claude-platform-on-aws.md) or [Claude Models on Google Cloud (Anthropic managed)](../../../api-guides/build-with-claude/google-cloud/anthropic-managed.md), use that platform's credentials instead.

[Parameters, response and examples](work/list.md)

## Update Work Item

**POST** `/v1/environments/{environment_id}/work/{work_id}`

Update work item metadata with merge semantics.

This endpoint accepts a Claude API key. It rejects the environment key and the work item's `secret`. On [Claude Platform on AWS](../../../api-guides/build-with-claude/claude-platform-on-aws.md) or [Claude Models on Google Cloud (Anthropic managed)](../../../api-guides/build-with-claude/google-cloud/anthropic-managed.md), use that platform's credentials instead.

[Parameters, response and examples](work/update.md)

## Get Queue Statistics

**GET** `/v1/environments/{environment_id}/work/stats`

Get statistics about the work queue for an environment.

[Parameters, response and examples](work/stats.md)

## Domain types

### Beta Heartbeat Precondition Failed Error Details

- `BetaHeartbeatPreconditionFailedErrorDetails object`
  - `current_state: BetaWorkLeaseState`

    The lease as the server holds it.

    - `last_heartbeat: string or null`

      RFC 3339 timestamp of the stored heartbeat, or null if there has been none

    - `lease_extended: boolean`

      Always false: a refused heartbeat does not extend the lease

    - `state: "queued" or "starting" or "active" or 2 more`

      Current state of the work item

      - `"queued"`
      - `"starting"`
      - `"active"`
      - `"stopping"`
      - `"stopped"`
    - `ttl_seconds: number`

      TTL of the lease

  - `error_code: "heartbeat_precondition_failed"`

### Beta Self Hosted Work

- `BetaSelfHostedWork object`

  Work resource representing a unit of work in a self-hosted environment.

  Work items are queued when sessions are created or when long-dormant sessions
  receive new messages. The environment worker polls for work to execute in a
  self-hosted sandbox.

  - `type: "work"`

    The type of object (always 'work')

    default: work

  - `id: string`

    Work identifier (e.g., 'work_...')

  - `acknowledged_at: string or null`

    RFC 3339 timestamp when the work item was acknowledged and assigned to a self-hosted sandbox

  - `created_at: string`

    RFC 3339 timestamp when work was created

  - `data: BetaSessionWorkData`

    The actual work to be performed

    - `type: "session"`

      Type of work data

    - `id: string`

      Session identifier (e.g., 'session_...')

  - `environment_id: string`

    Environment identifier this work belongs to (e.g., `env_...`)

  - `latest_heartbeat_at: string or null`

    RFC 3339 timestamp of the most recent heartbeat

  - `metadata: map[string]`

    User-provided metadata key-value pairs associated with this work item

  - `secret: string or null`

    Credential payload used by the environment worker to execute this work item. May be populated when polling for work; null on all other retrieval paths.

  - `started_at: string or null`

    RFC 3339 timestamp when work execution started

  - `state: "queued" or "starting" or "active" or 2 more`

    Current state of the work item

    - `"queued"`
    - `"starting"`
    - `"active"`
    - `"stopping"`
    - `"stopped"`
  - `stop_requested_at: string or null`

    RFC 3339 timestamp when stop was requested

  - `stopped_at: string or null`

    RFC 3339 timestamp when work execution stopped

### Beta Self Hosted Work Heartbeat Response

- `BetaSelfHostedWorkHeartbeatResponse object`

  Response after recording a heartbeat for a work item.

  Fields: see [Record Heartbeat (Beta)](work/heartbeat.md).

### Beta Self Hosted Work List Response

- `BetaSelfHostedWorkListResponse object`

  Response when listing work items with cursor-based pagination.

  Fields: see [List Work Items (Beta)](work/list.md).

### Beta Self Hosted Work Queue Stats

- `BetaSelfHostedWorkQueueStats object`

  Statistics about the work queue for an environment.

  - `type: "work_queue_stats"`

    The type of object

    default: work_queue_stats

  - `depth: number`

    Number of work items waiting to be picked up

  - `oldest_queued_at: string or null`

    RFC 3339 timestamp of oldest item in the work stream (includes both queued and pending items), null if stream empty

  - `pending: number`

    Number of work items being processed (polled but not acknowledged)

    default: 0

  - `workers_polling: number or null`

    Number of workers that have polled for work in the last 30 seconds. Requires worker_id to be sent with poll requests.

### Beta Self Hosted Work Stop Request

- `BetaSelfHostedWorkStopRequest object`

  Request to stop a work item.

  - `force: optional boolean`

    If true, immediately stop work without graceful shutdown

    default: false

### Beta Self Hosted Work Update Request

- `BetaSelfHostedWorkUpdateRequest object`

  Request to update work item metadata.

  - `metadata: map[string]`

    Metadata patch. Set a key to a string to upsert it, or to null to delete it. Omit the field to preserve existing metadata.

### Beta Session Work Data

- `BetaSessionWorkData object`

  Work data for session work items.

  This resource type is used when work represents a session that needs to be executed
  in a self-hosted environment.

  - `type: "session"`

    Type of work data

  - `id: string`

    Session identifier (e.g., 'session_...')

### Beta Work Lease State

- `BetaWorkLeaseState object`

  A work item's lease as the server holds it.

  - `last_heartbeat: string or null`

    RFC 3339 timestamp of the stored heartbeat, or null if there has been none

  - `lease_extended: boolean`

    Always false: a refused heartbeat does not extend the lease

  - `state: "queued" or "starting" or "active" or 2 more`

    Current state of the work item

    - `"queued"`
    - `"starting"`
    - `"active"`
    - `"stopping"`
    - `"stopped"`
  - `ttl_seconds: number`

    TTL of the lease

## Errors

### heartbeat_precondition_failed

HTTP status 412

- `error_code: "heartbeat_precondition_failed"`

  `expected_last_heartbeat` does not match the stored heartbeat, so another worker may hold the lease.

  - `details: BetaHeartbeatPreconditionFailedErrorDetails`
    - `current_state: BetaWorkLeaseState`

      The lease as the server holds it.

      - `last_heartbeat: string or null`

        RFC 3339 timestamp of the stored heartbeat, or null if there has been none

      - `lease_extended: boolean`

        Always false: a refused heartbeat does not extend the lease

      - `state: "queued" or "starting" or "active" or 2 more`

        Current state of the work item

        - `"queued"`
        - `"starting"`
        - `"active"`
        - `"stopping"`
        - `"stopped"`
      - `ttl_seconds: number`

        TTL of the lease

    - `error_code: "heartbeat_precondition_failed"`
