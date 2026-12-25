---
title: "Memories (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/memory_stores/memories
description: "Create a Memory, Delete a Memory, List Memories, Retrieve a Memory, Update a Memory"
---

# Memories (Beta)

See the [Amazon Bedrock version](../bedrock/memory-stores/memories.md) of this page.

## Create a Memory

**POST** `/v1/memory_stores/{memory_store_id}/memories`

Create a Memory

[Parameters, response and examples](memories/create.md)

## List Memories

**GET** `/v1/memory_stores/{memory_store_id}/memories`

List Memories

[Parameters, response and examples](memories/list.md)

## Retrieve a Memory

**GET** `/v1/memory_stores/{memory_store_id}/memories/{memory_id}`

Retrieve a Memory

[Parameters, response and examples](memories/retrieve.md)

## Update a Memory

**POST** `/v1/memory_stores/{memory_store_id}/memories/{memory_id}`

Update a Memory

[Parameters, response and examples](memories/update.md)

## Delete a Memory

**DELETE** `/v1/memory_stores/{memory_store_id}/memories/{memory_id}`

Delete a Memory

[Parameters, response and examples](memories/delete.md)

## Domain types

### Beta Managed Agents Conflict Error Object

- `BetaManagedAgentsConflictErrorObject object`
  - `type: "conflict_error"`
  - `message: optional string`

### Beta Managed Agents Content SHA256 Precondition

- `BetaManagedAgentsContentSHA256Precondition object`

  A precondition that applies an update only if the memory's current content has the hash in `content_sha256`.

  If the hashes differ, the request fails with HTTP status 409. Retrieve the memory and retry. If the memory already has exactly the requested `content` and `path`, the request succeeds even though the hashes differ.

  - `type: "content_sha256"`
  - `content_sha256: optional string`

    Expected `content_sha256` of the stored memory (64 lowercase hexadecimal characters). Typically the `content_sha256` returned by a prior read or list call. Because the server applies no content normalization, clients can also compute this locally as the SHA-256 of the UTF-8 content bytes.

    pattern: `^[a-f0-9]{64}$`

### Beta Managed Agents Deleted Memory

- `BetaManagedAgentsDeletedMemory object`

  The confirmation that [Delete a Memory](memories/delete.md) returns.

  Deleting a memory doesn't delete its versions. [List Memory Versions](memory-versions/list.md) returns them while they are retained: each version is kept for at least the version retention period after it was written, unless the store itself is deleted.

  See the [memory guide](../../../api-guides/managed-agents/memory.md#audit-memory-changes) to learn more about how long versions are kept.

  - `type: "memory_deleted"`
  - `id: string`

    ID of the deleted memory (a `mem_...` value).

### Beta Managed Agents Error Object

- `BetaManagedAgentsErrorObject = BetaInvalidRequestErrorObject or BetaAuthenticationErrorObject or BetaBillingErrorObject or 9 more`
  - `BetaInvalidRequestErrorObject object`
    - `type: "invalid_request_error"`

      The broad category of the error.

      default: invalid_request_error

    - `message: string`

      A human-readable explanation of the error. Its wording can change, so don't match on it.

      default: Invalid request

  - `BetaAuthenticationErrorObject object`
    - `type: "authentication_error"`

      The broad category of the error.

      default: authentication_error

    - `message: string`

      A human-readable explanation of the error. Its wording can change, so don't match on it.

      default: Authentication error

  - `BetaBillingErrorObject object`
    - `type: "billing_error"`

      The broad category of the error.

      default: billing_error

    - `message: string`

      A human-readable explanation of the error. Its wording can change, so don't match on it.

      default: Billing error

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

  - `BetaAPIErrorObject object`
    - `type: "api_error"`

      The broad category of the error.

      default: api_error

    - `message: string`

      A human-readable explanation of the error. Its wording can change, so don't match on it.

      default: Internal server error

  - `BetaOverloadedErrorObject object`
    - `type: "overloaded_error"`

      The broad category of the error.

      default: overloaded_error

    - `message: string`

      A human-readable explanation of the error. Its wording can change, so don't match on it.

      default: Overloaded

  - `BetaManagedAgentsMemoryPreconditionFailedErrorObject object`

    The error returned with HTTP status 409 when a request's precondition doesn't hold for the memory's current state, such as `precondition` on an update or `expected_content_sha256` on a delete.

    The error doesn't include the memory's current state. Retrieve the memory to see its current content and `content_sha256` before you retry.

    See the [memory guide](../../../api-guides/managed-agents/memory.md#safe-content-edits-optimistic-concurrency) to learn more about safe content edits with content hash preconditions.

    - `type: "memory_precondition_failed_error"`
    - `message: optional string`
  - `BetaManagedAgentsMemoryPathConflictErrorObject object`

    The error returned with HTTP status 409 when you create or rename a memory and the path you give is already used by another memory or overlaps another memory's path.

    Two paths overlap when one is an ancestor of the other, such as `/notes` and `/notes/todo.md`. To free the path, rename or delete the memory that `conflicting_memory_id` references, then retry. To change that memory instead of creating a new one, update it.

    To handle the error in code, use `conflicting_path` and `conflicting_memory_id` instead of `message`.

    - `type: "memory_path_conflict_error"`
    - `conflicting_memory_id: optional string`

      The ID of the memory that blocked the write (`mem_...`), or an empty string if that memory can't be identified.

      Retry the request when it is empty.

    - `conflicting_path: optional string`

      The path that blocked the write: the requested path, or the path of a memory that is an ancestor or descendant of it.

    - `message: optional string`
  - `BetaManagedAgentsConflictErrorObject object`
    - `type: "conflict_error"`
    - `message: optional string`

### Beta Managed Agents Memory

- `BetaManagedAgentsMemory object`

  A text document at a path inside a memory store.

  `content` is `null` when the response uses `view=basic`. `content_size_bytes` and `content_sha256` are always set, so you can detect changes without fetching the content. To retrieve, update, or delete a memory, pass its ID, which stays the same when its path changes.

  See the [memory guide](../../../api-guides/managed-agents/memory.md#view-and-edit-memories) to learn more about working with memories.

  - `type: "memory"`
  - `id: string`

    The unique ID of the memory (`mem_...`). It stays the same when the memory's path changes.

    To retrieve, update, or delete the memory, pass this ID.

  - `content_sha256: string`

    Lowercase hex SHA-256 digest of the UTF-8 `content` bytes (64 characters). The server applies no normalization, so clients can compute the same hash locally for staleness checks and as the value for a `content_sha256` precondition on update. Always populated, regardless of `view`.

  - `content_size_bytes: number`

    The size of the memory's `content` in UTF-8 bytes. It is set regardless of `view`.

    format: int32

  - `created_at: string`

    When this memory was created, in RFC 3339 format.

    format: date-time

  - `memory_store_id: string`

    ID of the memory store this memory belongs to (a `memstore_...` value).

  - `memory_version_id: string`

    The ID of the memory version that holds the memory's current content (`memver_...`).

    Memory versions don't have a flag that marks the latest one. Compare their IDs with this field instead.

    See the [memory guide](../../../api-guides/managed-agents/memory.md#audit-memory-changes) to learn more about memory versions.

  - `path: string`

    Hierarchical path of the memory within the store, e.g. `/projects/foo/notes.md`. Always starts with `/`. Paths are case-sensitive and unique within a store. Maximum 1,024 bytes.

  - `updated_at: string`

    When the memory was last changed, in RFC 3339.

    To find out who made the change, look at `created_by` on the memory version that `memory_version_id` references.

    format: date-time

  - `content: optional string or null`

    The memory's UTF-8 text content, or `null` when the response uses `view=basic`.

    The maximum size is 100 kB (102,400 bytes).

### Beta Managed Agents Memory List Item

- `BetaManagedAgentsMemoryListItem = BetaManagedAgentsMemory or BetaManagedAgentsMemoryPrefix`

  One item in a [List Memories](memories/list.md) response: a `memory`, or a `memory_prefix` marker when `depth` is `1`.

  - `BetaManagedAgentsMemory object`, described above
  - `BetaManagedAgentsMemoryPrefix object`

    A directory marker that [List Memories](memories/list.md) returns instead of the memories below the requested `depth`.

    It stands for one or more memories whose paths start with `path`. It isn't a stored object and doesn't have an ID. Each marker counts toward the page `limit`.

    - `type: "memory_prefix"`
    - `path: string`

      The rolled-up path prefix, including a trailing `/` (e.g. `/projects/foo/`). Pass this value as `path_prefix` on a subsequent list call to drill into the directory.

### Beta Managed Agents Memory Path Conflict Error Object

- `BetaManagedAgentsMemoryPathConflictErrorObject object`, described above

### Beta Managed Agents Memory Precondition Failed Error Object

- `BetaManagedAgentsMemoryPreconditionFailedErrorObject object`, described above

### Beta Managed Agents Memory Prefix

- `BetaManagedAgentsMemoryPrefix object`, described above

### Beta Managed Agents Memory View

- `BetaManagedAgentsMemoryView = "basic" or "full"`

  Whether a `memory` or `memory_version` in the response includes its `content`. Defaults to `full` on retrieve operations and to `basic` on list, create, and update operations.

  With `full`, list operations return at most 20 items per page.

  - `"basic"`

    Return the object with `content` set to `null`. The `content_size_bytes` and `content_sha256` fields remain populated, so sync clients can diff without fetching content.

  - `"full"`

    Return the object with `content` populated. On list endpoints, `view=full` caps `limit` at 20.

### Beta Managed Agents Precondition

- `BetaManagedAgentsPrecondition object`

  Optional condition that must hold for an update to apply. When omitted, the update is unconditional. Asserts the current state of the memory being updated. When an update changes `path`, the precondition still refers to the memory's current content, not the destination path. Currently the only supported variant is `content_sha256`.

  - `type: "content_sha256"`
  - `content_sha256: optional string`

    Expected `content_sha256` of the stored memory (64 lowercase hexadecimal characters). Typically the `content_sha256` returned by a prior read or list call. Because the server applies no content normalization, clients can also compute this locally as the SHA-256 of the UTF-8 content bytes.

    pattern: `^[a-f0-9]{64}$`
