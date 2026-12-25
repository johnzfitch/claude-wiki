---
title: "Delete a Memory (Amazon Bedrock) (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/bedrock/memory_stores/memories/delete
description: "DELETE /anthropic/v1/memory_stores/{memory_store_id}/memories/{memory_id}"
---

# Delete a Memory (Amazon Bedrock) (Beta)

**DELETE** `/anthropic/v1/memory_stores/{memory_store_id}/memories/{memory_id}`

Delete a Memory

## Path parameters

- `memory_store_id: string`

  The ID of the memory store that holds the memory (`memstore_...`).

- `memory_id: string`

  The ID of the memory to delete (`mem_...`).

## Query parameters

- `expected_content_sha256: optional string`

  Delete the memory only if its current `content_sha256` equals this value, given as 64 lowercase hexadecimal characters. Omit it to delete unconditionally. If the hashes differ, the request fails with HTTP status 409 and nothing is deleted.

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../../../versioning.md).

- `"anthropic-beta": optional array of AnthropicBeta`

  This endpoint is in beta: requests must send `managed-agents-2026-04-01` in this header.

  All values: [Anthropic Beta](../../../../beta.md#anthropic-beta)

## Returns

- `BetaManagedAgentsDeletedMemory object`

  The confirmation that [Delete a Memory](../../../memory-stores/memories/delete.md) returns.

  Deleting a memory doesn't delete its versions. [List Memory Versions](../../../memory-stores/memory-versions/list.md) returns them while they are retained: each version is kept for at least the version retention period after it was written, unless the store itself is deleted.

  See the [memory guide](../../../../../api-guides/managed-agents/memory.md#audit-memory-changes) to learn more about how long versions are kept.

  - `type: "memory_deleted"`
  - `id: string`

    ID of the deleted memory (a `mem_...` value).

## Example

```bash
curl https://bedrock.$AWS_REGION.amazonaws.com/anthropic/v1/memory_stores/$MEMORY_STORE_ID/memories/$MEMORY_ID \
    -X DELETE \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: managed-agents-2026-04-01' \
    --aws-sigv4 "aws:amz:$AWS_REGION:bedrock" \
    --user "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
    -H "x-amz-security-token: $AWS_SESSION_TOKEN"
```

### Response (200)

```json
{
  "id": "id",
  "type": "memory_deleted"
}
```
