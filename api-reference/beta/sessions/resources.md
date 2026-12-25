---
title: "Resources (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/sessions/resources
description: "Add Session Resource, Delete Session Resource, List Session Resources, Get Session Resource, Update Session Resource"
---

# Resources (Beta)

## Add Session Resource

**POST** `/v1/sessions/{session_id}/resources`

Add Session Resource

[Parameters, response and examples](resources/add.md)

## List Session Resources

**GET** `/v1/sessions/{session_id}/resources`

List Session Resources

[Parameters, response and examples](resources/list.md)

## Get Session Resource

**GET** `/v1/sessions/{session_id}/resources/{resource_id}`

Get Session Resource

[Parameters, response and examples](resources/retrieve.md)

## Update Session Resource

**POST** `/v1/sessions/{session_id}/resources/{resource_id}`

Update Session Resource

[Parameters, response and examples](resources/update.md)

## Delete Session Resource

**DELETE** `/v1/sessions/{session_id}/resources/{resource_id}`

Delete Session Resource

[Parameters, response and examples](resources/delete.md)

## Domain types

### Beta Managed Agents Delete Session Resource

- `BetaManagedAgentsDeleteSessionResource object`

  Confirmation of resource deletion.

  - `type: "session_resource_deleted"`
  - `session_resource_id: string`

    ID of the deleted session resource.

  - `id: string`

    **Deprecated**: Use `session_resource_id` instead; `id` always has the same value.

### Beta Managed Agents File Resource

- `BetaManagedAgentsFileResource object`
  - `type: "file"`
  - `id: string`
  - `created_at: string`

    A timestamp in RFC 3339 format

    format: date-time

  - `file_id: string`
  - `mount_path: string`
  - `updated_at: string`

    A timestamp in RFC 3339 format

    format: date-time

### Beta Managed Agents GitHub Repository Resource

- `BetaManagedAgentsGitHubRepositoryResource object`
  - `type: "github_repository"`
  - `id: string`
  - `created_at: string`

    A timestamp in RFC 3339 format

    format: date-time

  - `mount_path: string`
  - `updated_at: string`

    A timestamp in RFC 3339 format

    format: date-time

  - `url: string`
  - `checkout: optional BetaManagedAgentsBranchCheckout or BetaManagedAgentsCommitCheckout or null`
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

### Beta Managed Agents Memory Store Resource

- `BetaManagedAgentsMemoryStoreResource object`

  A memory store attached to an agent session.

  - `type: "memory_store"`
  - `memory_store_id: string`

    The memory store ID (memstore_...). Must belong to the caller's organization and workspace.

    pattern: `^memstore_[a-zA-Z0-9_]+$`

  - `access: optional "read_write" or "read_only" or null`

    Access mode for the mounted store. Defaults to `read_write`. `read_only` mounts the store as a read-only filesystem.

    - `"read_write"`
    - `"read_only"`
  - `description: optional string`

    Description of the memory store, snapshotted at attach time. Rendered into the agent's system prompt. Empty string when the store has no description.

  - `instructions: optional string or null`

    Per-attachment guidance for the agent on how to use this store. Rendered into the memory section of the system prompt. Max 4096 chars.

    maxLength: 4096

  - `mount_path: optional string or null`

    Filesystem path where the store is mounted in the session container, e.g. /mnt/memory/user-preferences. Derived from the store's name. Output-only.

  - `name: optional string or null`

    Display name of the memory store, snapshotted at attach time. Later edits to the store's name do not propagate to this resource.

### Beta Managed Agents Session Resource

- `BetaManagedAgentsSessionResource = BetaManagedAgentsGitHubRepositoryResource or BetaManagedAgentsFileResource or BetaManagedAgentsMemoryStoreResource`
  - `BetaManagedAgentsGitHubRepositoryResource object`, described above
  - `BetaManagedAgentsFileResource object`, described above
  - `BetaManagedAgentsMemoryStoreResource object`, described above

### Resource Retrieve Response

- `ResourceRetrieveResponse = BetaManagedAgentsGitHubRepositoryResource or BetaManagedAgentsFileResource or BetaManagedAgentsMemoryStoreResource`

  The requested session resource.

  Fields: see [Get Session Resource (Beta)](resources/retrieve.md).

### Resource Update Response

- `ResourceUpdateResponse = BetaManagedAgentsGitHubRepositoryResource or BetaManagedAgentsFileResource or BetaManagedAgentsMemoryStoreResource`

  The updated session resource.

  Fields: see [Update Session Resource (Beta)](resources/update.md).
