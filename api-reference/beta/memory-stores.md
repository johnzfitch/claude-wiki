---
title: "Memory Stores (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/memory_stores
description: "Archive a Memory Store, Create a Memory Store, Delete a Memory Store, List Memory Stores, Memories, Memory Versions, Retrieve a Memory Store, Update a Memory Store"
---

# Memory Stores (Beta)

See the [Amazon Bedrock version](bedrock/memory-stores.md) of this page.

## Create a Memory Store

**POST** `/v1/memory_stores`

Create a Memory Store

[Parameters, response and examples](memory-stores/create.md)

## List Memory Stores

**GET** `/v1/memory_stores`

List Memory Stores

[Parameters, response and examples](memory-stores/list.md)

## Retrieve a Memory Store

**GET** `/v1/memory_stores/{memory_store_id}`

Retrieve a Memory Store

[Parameters, response and examples](memory-stores/retrieve.md)

## Update a Memory Store

**POST** `/v1/memory_stores/{memory_store_id}`

Update a Memory Store

[Parameters, response and examples](memory-stores/update.md)

## Delete a Memory Store

**DELETE** `/v1/memory_stores/{memory_store_id}`

Delete a Memory Store

[Parameters, response and examples](memory-stores/delete.md)

## Archive a Memory Store

**POST** `/v1/memory_stores/{memory_store_id}/archive`

Archive a Memory Store

[Parameters, response and examples](memory-stores/archive.md)

## Domain types

### Beta Managed Agents Deleted Memory Store

- `BetaManagedAgentsDeletedMemoryStore object`

  Confirmation that a `memory_store` was deleted.

  - `type: "memory_store_deleted"`
  - `id: string`

    ID of the deleted memory store (a `memstore_...` identifier). The store and all its memories and versions are no longer retrievable.

### Beta Managed Agents Memory Store

- `BetaManagedAgentsMemoryStore object`

  A `memory_store`: a named container for agent memories, scoped to a workspace. Attach a store to a session via `resources[]` to mount it as a directory the agent can read and write.

  - `type: "memory_store"`
  - `id: string`

    The unique ID of the memory store (`memstore_...`). Use it to attach the store to a session.

  - `archived_at: string or null`

    When the memory store was archived, in RFC 3339, or `null` if it hasn't been.

    Archiving can't be undone. An archived store can't be attached to new sessions. You can't create or update its memories or update the store. You can still read and delete its memories, redact their versions, and delete the store.

    See the [memory guide](../../api-guides/managed-agents/memory.md#archive-a-store) to learn more about archiving.

    format: date-time

  - `created_at: string`

    When the memory store was created, in RFC 3339.

    format: date-time

  - `description: string`

    Free-text description of what the store contains, up to 1,024 characters. Included in the agent's system prompt when the store is attached, so word it to be useful to the agent. Empty string when unset.

  - `metadata: map[string]`

    Key-value pairs for your own use, such as the end user that the store belongs to.

    A store has at most 16 pairs. Keys are 1 to 64 characters long and values at most 512 characters. You can't filter lists by metadata.

  - `name: string`

    Human-readable name for the store. 1–255 characters. The store's mount-path slug under `/mnt/memory/` is derived from this name.

  - `updated_at: string`

    When the memory store was last changed, in RFC 3339.

    Changing its `name`, `description`, or `metadata` updates it. Archiving the store does too. Changes to the store's memories don't.

    format: date-time

## Memory Stores › Memories

### Create a Memory

**POST** `/v1/memory_stores/{memory_store_id}/memories`

Create a Memory

[Parameters, response and examples](memory-stores/memories/create.md)

### List Memories

**GET** `/v1/memory_stores/{memory_store_id}/memories`

List Memories

[Parameters, response and examples](memory-stores/memories/list.md)

### Retrieve a Memory

**GET** `/v1/memory_stores/{memory_store_id}/memories/{memory_id}`

Retrieve a Memory

[Parameters, response and examples](memory-stores/memories/retrieve.md)

### Update a Memory

**POST** `/v1/memory_stores/{memory_store_id}/memories/{memory_id}`

Update a Memory

[Parameters, response and examples](memory-stores/memories/update.md)

### Delete a Memory

**DELETE** `/v1/memory_stores/{memory_store_id}/memories/{memory_id}`

Delete a Memory

[Parameters, response and examples](memory-stores/memories/delete.md)

## Memory Stores › Memory Versions

### List Memory Versions

**GET** `/v1/memory_stores/{memory_store_id}/memory_versions`

List Memory Versions

[Parameters, response and examples](memory-stores/memory-versions/list.md)

### Retrieve a Memory Version

**GET** `/v1/memory_stores/{memory_store_id}/memory_versions/{memory_version_id}`

Retrieve a Memory Version

[Parameters, response and examples](memory-stores/memory-versions/retrieve.md)

### Redact a Memory Version

**POST** `/v1/memory_stores/{memory_store_id}/memory_versions/{memory_version_id}/redact`

Redact a Memory Version

[Parameters, response and examples](memory-stores/memory-versions/redact.md)
