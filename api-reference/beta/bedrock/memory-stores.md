---
title: "Memory Stores (Amazon Bedrock) (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/bedrock/memory_stores
description: "To set up the client, see Claude Managed Agents for Amazon Bedrock."
---

# Memory Stores (Amazon Bedrock) (Beta)

To set up the client, see [Claude Managed Agents for Amazon Bedrock](../../../api-guides/managed-agents/amazon-bedrock.md).

## Create a Memory Store

**POST** `/anthropic/v1/memory_stores`

Create a Memory Store

[Parameters, response and examples](memory-stores/create.md)

## List Memory Stores

**GET** `/anthropic/v1/memory_stores`

List Memory Stores

[Parameters, response and examples](memory-stores/list.md)

## Retrieve a Memory Store

**GET** `/anthropic/v1/memory_stores/{memory_store_id}`

Retrieve a Memory Store

[Parameters, response and examples](memory-stores/retrieve.md)

## Update a Memory Store

**POST** `/anthropic/v1/memory_stores/{memory_store_id}`

Update a Memory Store

[Parameters, response and examples](memory-stores/update.md)

## Delete a Memory Store

**DELETE** `/anthropic/v1/memory_stores/{memory_store_id}`

Delete a Memory Store

[Parameters, response and examples](memory-stores/delete.md)

## Archive a Memory Store

**POST** `/anthropic/v1/memory_stores/{memory_store_id}/archive`

Archive a Memory Store

[Parameters, response and examples](memory-stores/archive.md)

## Domain types

### Beta Managed Agents Bedrock Memory Store

- `BetaManagedAgentsBedrockMemoryStore object`

  A `memory_store` on Amazon Bedrock: a named container for agent memories. Attach a store to a session via `resources[]`.

  - `type: "memory_store"`
  - `id: string`

    The unique ID of the memory store (`memstore_...`). Use it to attach the store to a session.

    pattern: `^memstore_(local_)?[0-9A-Za-z]{24}$`

  - `archived_at: string or null`

    When the memory store was archived. Null if it hasn't been.

    format: date-time

  - `backend: BetaManagedAgentsMemoryStoreBackend`

    Where the store's memories are kept. It never changes.

    - `BetaManagedAgentsManagedMemoryStoreBackend object`

      The service manages the memories. You supply no S3 bucket, and nothing is mounted in the sandbox.

      - `type: "managed"`
  - `created_at: string`

    When the memory store was created.

    format: date-time

  - `created_by: BetaManagedAgentsCallerIdentity or null`

    The caller that created the memory store. Null when no creator was recorded.

    - `BetaManagedAgentsPersonActor object`

      A person who signed in through an identity provider.

      - `type: "person_actor"`
      - `issuer: string`

        The person's identity provider.

        maxLength: 512

      - `subject: string`

        The person's subject at that identity provider.

        maxLength: 1024

    - `BetaManagedAgentsRoleActor object`

      An IAM role.

      - `type: "role_actor"`
      - `arn: string`

        The IAM role's ARN.

        maxLength: 768

      - `role_id: string`

        The IAM role's unique ID.

        maxLength: 128

    - `BetaManagedAgentsIAMUserActor object`

      An IAM user.

      - `type: "iam_user_actor"`
      - `arn: string`

        The IAM user's ARN at the time of the request. Renaming the user changes its ARN and not its ID.

        maxLength: 768

      - `iam_user_id: string`

        The IAM user's unique ID.

        maxLength: 128

    - `BetaManagedAgentsRootUserActor object`

      The root user of an AWS account.

      - `type: "root_user_actor"`
      - `arn: string`

        The root user's ARN.

        maxLength: 768

  - `description: string`

    Free-text description of what the store contains. Empty string when unset.

  - `metadata: map[string]`

    Key-value pairs for your own use.

  - `name: string`

    Human-readable name for the store.

  - `resource_arn: string or null`

    ARN of the memory store itself, not of an IAM role. It never changes. Null for a store that was created without one.

    maxLength: 512

  - `updated_at: string`

    When the memory store was last changed. Archiving the store sets it too, the first time only.

    format: date-time

### Beta Managed Agents Bedrock Memory Store List Item

- `BetaManagedAgentsBedrockMemoryStoreListItem object`

  A `memory_store` on Amazon Bedrock, as the list of memory stores returns it. This item has only these fields. To read the other fields, such as `description`, `metadata` and `backend`, retrieve the store by its `id`.

  - `type: "memory_store"`
  - `id: string`

    The unique ID of the memory store (`memstore_...`). Use it to attach the store to a session.

    pattern: `^memstore_(local_)?[0-9A-Za-z]{24}$`

  - `archived_at: string or null`

    When the memory store was archived. Null if it hasn't been.

    format: date-time

  - `created_at: string`

    When the memory store was created.

    format: date-time

  - `created_by_me: boolean`

    True when the caller that made this list request created the memory store. Otherwise false.

  - `name: string`

    Human-readable name for the store.

  - `resource_arn: string or null`

    ARN of the memory store itself, not of an IAM role. It never changes. Null for a store that was created without one.

    maxLength: 512

  - `updated_at: string`

    When the memory store was last changed. Archiving the store sets it too, the first time only.

    format: date-time

### Beta Managed Agents Managed Memory Store Backend

- `BetaManagedAgentsManagedMemoryStoreBackend object`

  The service manages the memories. You supply no S3 bucket, and nothing is mounted in the sandbox.

  - `type: "managed"`

### Beta Managed Agents Memory Store Backend

- `BetaManagedAgentsMemoryStoreBackend = BetaManagedAgentsManagedMemoryStoreBackend`

  Where a memory store's memories are kept. Set on create and never changed.

  - `BetaManagedAgentsManagedMemoryStoreBackend object`

    The service manages the memories. You supply no S3 bucket, and nothing is mounted in the sandbox.

    - `type: "managed"`

## Memory Stores › Memories

### Create a Memory

**POST** `/anthropic/v1/memory_stores/{memory_store_id}/memories`

Create a Memory

[Parameters, response and examples](memory-stores/memories/create.md)

### List Memories

**GET** `/anthropic/v1/memory_stores/{memory_store_id}/memories`

List Memories

[Parameters, response and examples](memory-stores/memories/list.md)

### Retrieve a Memory

**GET** `/anthropic/v1/memory_stores/{memory_store_id}/memories/{memory_id}`

Retrieve a Memory

[Parameters, response and examples](memory-stores/memories/retrieve.md)

### Update a Memory

**POST** `/anthropic/v1/memory_stores/{memory_store_id}/memories/{memory_id}`

Update a Memory

[Parameters, response and examples](memory-stores/memories/update.md)

### Delete a Memory

**DELETE** `/anthropic/v1/memory_stores/{memory_store_id}/memories/{memory_id}`

Delete a Memory

[Parameters, response and examples](memory-stores/memories/delete.md)

## Memory Stores › Memory Versions

### List Memory Versions

**GET** `/anthropic/v1/memory_stores/{memory_store_id}/memory_versions`

List Memory Versions

[Parameters, response and examples](memory-stores/memory-versions/list.md)

### Retrieve a Memory Version

**GET** `/anthropic/v1/memory_stores/{memory_store_id}/memory_versions/{memory_version_id}`

Retrieve a Memory Version

[Parameters, response and examples](memory-stores/memory-versions/retrieve.md)

### Redact a Memory Version

**POST** `/anthropic/v1/memory_stores/{memory_store_id}/memory_versions/{memory_version_id}/redact`

Redact a Memory Version

[Parameters, response and examples](memory-stores/memory-versions/redact.md)
