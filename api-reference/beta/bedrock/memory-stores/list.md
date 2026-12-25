---
title: "List Memory Stores (Amazon Bedrock) (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/bedrock/memory_stores/list
description: "GET /anthropic/v1/memory_stores"
---

# List Memory Stores (Amazon Bedrock) (Beta)

**GET** `/anthropic/v1/memory_stores`

List Memory Stores

## Query parameters

- `"created_at[gte]": optional string`

  Return only memory stores created at or after this time (inclusive).

  format: date-time

- `"created_at[lte]": optional string`

  Return only memory stores created at or before this time.

  format: date-time

- `created_by_me: optional boolean`

  When true, returns only memory stores that the caller created. Default: false.

- `include_archived: optional boolean`

  Include archived stores in results. Defaults to false.

- `limit: optional number`

  Maximum number of stores to return per page. Default 20, maximum 100.

  format: int32

- `page: optional string`

  Opaque pagination cursor from a previous response. It doesn't carry filters: resend them with every request.

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../../versioning.md).

- `"anthropic-beta": optional array of AnthropicBeta`

  This endpoint is in beta: requests must send `managed-agents-2026-04-01` in this header.

  All values: [Anthropic Beta](../../../beta.md#anthropic-beta)

## Returns

- `data: array of BetaManagedAgentsBedrockMemoryStoreListItem`

  Memory stores on this page, newest first.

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

- `next_page: string or null`

  Opaque cursor for the next page, or `null` if there are no more results.

  pattern: `^page_[A-Za-z0-9_-]+$`

## Example

```bash
curl https://bedrock.$AWS_REGION.amazonaws.com/anthropic/v1/memory_stores \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: managed-agents-2026-04-01' \
    --aws-sigv4 "aws:amz:$AWS_REGION:bedrock" \
    --user "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
    -H "x-amz-security-token: $AWS_SESSION_TOKEN"
```

### Response (200)

```json
{
  "data": [
    {
      "id": "memstore_01Wf3kQ8tZxB2mVr7HcJ4aNd",
      "archived_at": null,
      "created_at": "2026-03-15T10:00:00Z",
      "created_by_me": true,
      "name": "User Preferences",
      "resource_arn": null,
      "type": "memory_store",
      "updated_at": "2026-03-15T10:00:00Z"
    }
  ],
  "next_page": "page_N"
}
```
