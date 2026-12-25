---
title: "Delete a Memory Store (Amazon Bedrock) (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/bedrock/memory_stores/delete
description: "DELETE /anthropic/v1/memory_stores/{memory_store_id}"
---

# Delete a Memory Store (Amazon Bedrock) (Beta)

**DELETE** `/anthropic/v1/memory_stores/{memory_store_id}`

Delete a Memory Store

## Path parameters

- `memory_store_id: string`

  The ID of the memory store to delete (`memstore_...`). Deleting a store can't be undone, and no other store can take its ID.

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../../versioning.md).

- `"anthropic-beta": optional array of AnthropicBeta`

  This endpoint is in beta: requests must send `managed-agents-2026-04-01` in this header.

  All values: [Anthropic Beta](../../../beta.md#anthropic-beta)

## Returns

- `BetaManagedAgentsDeletedMemoryStore object`

  Confirmation that a `memory_store` was deleted.

  - `type: "memory_store_deleted"`
  - `id: string`

    ID of the deleted memory store (a `memstore_...` identifier). The store and all its memories and versions are no longer retrievable.

## Example

```bash
curl https://bedrock.$AWS_REGION.amazonaws.com/anthropic/v1/memory_stores/$MEMORY_STORE_ID \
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
  "type": "memory_store_deleted"
}
```
