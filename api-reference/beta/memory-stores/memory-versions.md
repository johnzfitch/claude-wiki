---
title: "Memory Versions (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/memory_stores/memory_versions
description: "List Memory Versions, Redact a Memory Version, Retrieve a Memory Version"
---

# Memory Versions (Beta)

See the [Amazon Bedrock version](../bedrock/memory-stores/memory-versions.md) of this page.

## List Memory Versions

**GET** `/v1/memory_stores/{memory_store_id}/memory_versions`

List Memory Versions

[Parameters, response and examples](memory-versions/list.md)

## Retrieve a Memory Version

**GET** `/v1/memory_stores/{memory_store_id}/memory_versions/{memory_version_id}`

Retrieve a Memory Version

[Parameters, response and examples](memory-versions/retrieve.md)

## Redact a Memory Version

**POST** `/v1/memory_stores/{memory_store_id}/memory_versions/{memory_version_id}/redact`

Redact a Memory Version

[Parameters, response and examples](memory-versions/redact.md)

## Domain types

### Beta Managed Agents Actor

- `BetaManagedAgentsActor = BetaManagedAgentsSessionActor or BetaManagedAgentsAPIActor or BetaManagedAgentsUserActor or BetaManagedAgentsServiceAccountActor`

  Identifies who performed an operation. Recorded when the operation happens and not updated afterwards, so the ID may refer to a user, service account, API key, or session that has since been deleted.

  - `BetaManagedAgentsSessionActor object`

    An agent acting during a session, for example through the session's mounted filesystem. It names the session itself, not the user or API key that started the session.

    - `type: "session_actor"`
    - `session_id: string`

      ID of the session (a `sesn_...` value). Look up the session via [Retrieve a session](../sessions/retrieve.md) for further provenance.

      minLength: 1

  - `BetaManagedAgentsAPIActor object`

    A direct caller of the public API, identified by the API key that authenticated the request.

    - `type: "api_actor"`
    - `api_key_id: string`

      ID of the API key (an `apikey_...` value). This identifies the key, not the secret.

      minLength: 1

  - `BetaManagedAgentsUserActor object`

    A human user, for example acting through the Anthropic Console.

    - `type: "user_actor"`
    - `user_id: string`

      ID of the user (a `user_...` value).

      minLength: 1

  - `BetaManagedAgentsServiceAccountActor object`

    A workload authenticated as a service account, for example via Workload Identity Federation.

    - `type: "service_account_actor"`
    - `service_account_id: string`

      ID of the service account (a `svac_...` value).

      minLength: 1

### Beta Managed Agents API Actor

- `BetaManagedAgentsAPIActor object`, described above

### Beta Managed Agents Memory Version

- `BetaManagedAgentsMemoryVersion object`

  One entry in a memory's history, recording a single change and who made it.

  Every change to a memory adds one version. Only redaction can change a version after that. Versions belong to the memory store and stay after the memory is deleted. Each version is retained for at least the version retention period after it was written, unless the store itself is deleted.

  Retrieving a redacted version succeeds, with `content`, `path`, `content_size_bytes`, and `content_sha256` set to `null`. Check `redacted_at` to find out whether a version was redacted.

  See the [memory guide](../../../api-guides/managed-agents/memory.md#audit-memory-changes) to learn more about memory versions.

  - `type: "memory_version"`
  - `id: string`

    Unique identifier for this version (a `memver_...` value).

  - `created_at: string`

    When this version was written, in RFC 3339 format.

    format: date-time

  - `memory_id: string`

    The ID of the memory that this version belongs to (`mem_...`).

    The ID stays valid after the memory is deleted. Pass it as `memory_id` to [List Memory Versions](memory-versions/list.md) to get the memory's retained versions, including its `deleted` version while the lineage is retained.

  - `memory_store_id: string`

    ID of the memory store this version belongs to (a `memstore_...` value).

  - `operation: BetaManagedAgentsMemoryVersionOperation`

    The kind of mutation this version records: `created`, `modified`, or `deleted`.

    - `"created"`

      The memory was created. The first version in any memory's lineage.

    - `"modified"`

      The memory's `content`, `path`, or both were changed via update. Writes the agent makes through the filesystem mount also appear as `modified`.

    - `"deleted"`

      The memory was deleted. The `content`, `content_size_bytes`, and `content_sha256` fields are `null` on this version. The preceding version, while it is retained, records the deleted content's size and hash.

  - `content: optional string or null`

    The memory's UTF-8 text content as of this version. `null` when `view=basic`, when `operation` is `deleted`, or when `redacted_at` is set.

  - `content_sha256: optional string or null`

    Lowercase hex SHA-256 digest of `content` as of this version (64 characters). `null` when `redacted_at` is set or `operation` is `deleted`. Populated regardless of `view` otherwise.

  - `content_size_bytes: optional number or null`

    Size of `content` in bytes as of this version. `null` when `redacted_at` is set or `operation` is `deleted`. Populated regardless of `view` otherwise.

    format: int32

  - `created_by: optional BetaManagedAgentsActor`

    Who made this change to the memory, or `null` if the author wasn't recorded.

    Redacting the version doesn't change this field. A `session_actor` here is an agent that wrote through the store's mounted filesystem at `/mnt/memory/`. The version doesn't record the API key that created that session. So the author in `created_by` is who made the change, not who is ultimately responsible for it.

    You can [retrieve the session](../sessions/retrieve.md) to learn more about where the change came from.

    - `BetaManagedAgentsSessionActor object`, described above
    - `BetaManagedAgentsAPIActor object`, described above
    - `BetaManagedAgentsUserActor object`, described above
    - `BetaManagedAgentsServiceAccountActor object`, described above
  - `path: optional string or null`

    The memory's path at the time of this write. `null` if and only if `redacted_at` is set.

  - `redacted_at: optional string or null`

    When the version was redacted, in RFC 3339, or `null` if it hasn't been.

    When set, `content`, `path`, `content_size_bytes`, and `content_sha256` are `null`.

    See the [memory guide](../../../api-guides/managed-agents/memory.md#redact-a-version) to learn more about redaction.

    format: date-time

  - `redacted_by: optional BetaManagedAgentsActor`

    Who redacted this version, or `null` if it has not been redacted. In practice always an `api_actor`, `user_actor`, or `service_account_actor` (agents do not have a redact capability).

### Beta Managed Agents Memory Version Operation

- `BetaManagedAgentsMemoryVersionOperation = "created" or "modified" or "deleted"`

  The kind of change that a memory version records.

  Every change to a memory adds one version. If you update a memory and nothing changes, the memory doesn't get a new version.

  - `"created"`

    The memory was created. The first version in any memory's lineage.

  - `"modified"`

    The memory's `content`, `path`, or both were changed via update. Writes the agent makes through the filesystem mount also appear as `modified`.

  - `"deleted"`

    The memory was deleted. The `content`, `content_size_bytes`, and `content_sha256` fields are `null` on this version. The preceding version, while it is retained, records the deleted content's size and hash.

### Beta Managed Agents Service Account Actor

- `BetaManagedAgentsServiceAccountActor object`, described above

### Beta Managed Agents Session Actor

- `BetaManagedAgentsSessionActor object`, described above

### Beta Managed Agents User Actor

- `BetaManagedAgentsUserActor object`, described above
