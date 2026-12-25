---
title: "List Memory Versions (Amazon Bedrock) (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/bedrock/memory_stores/memory_versions/list
description: "GET /anthropic/v1/memory_stores/{memory_store_id}/memory_versions"
---

# List Memory Versions (Amazon Bedrock) (Beta)

**GET** `/anthropic/v1/memory_stores/{memory_store_id}/memory_versions`

List Memory Versions

## Path parameters

- `memory_store_id: string`

  The ID of the memory store whose version history to list (`memstore_...`).

## Query parameters

- `"created_at[gte]": optional string`

  Return versions created at or after this time (inclusive).

  format: date-time

- `"created_at[lte]": optional string`

  Return versions created at or before this time (inclusive).

  format: date-time

- `created_by_me: optional boolean`

  When true, returns only versions that the caller wrote through the API. Default: false.

- `limit: optional number`

  The maximum number of versions to return per page, from 1 to 100. Defaults to 20. With `view=full`, a page holds at most 20 versions.

  format: int32

- `memory_id: optional string`

  Return only versions of the memory with this ID (`mem_...`). The filter follows renames and still works after the memory is deleted.

- `operation: optional BetaManagedAgentsMemoryVersionOperation`

  Return only versions that record this kind of change.

  - `"created"`

    The memory was created. The first version in any memory's lineage.

  - `"modified"`

    The memory's `content`, `path`, or both were changed via update. Writes the agent makes through the filesystem mount also appear as `modified`.

  - `"deleted"`

    The memory was deleted. The `content`, `content_size_bytes`, and `content_sha256` fields are `null` on this version. The preceding version, while it is retained, records the deleted content's size and hash.

- `page: optional string`

  Opaque pagination cursor from a previous response.

- `session_id: optional string`

  Return only versions that an agent of the session with this ID wrote.

- `session_thread_id: optional string`

  Return only versions that the agent of the thread with this ID wrote.

- `tool_use_id: optional string`

  Return only the version that the tool call with this `agent.tool_use` event ID appended, if it appended one.

- `view: optional BetaManagedAgentsMemoryView`

  Whether a `memory` or `memory_version` in the response includes its `content`. Defaults to `full` on retrieve operations and to `basic` on list, create, and update operations.

  With `full`, list operations return at most 20 items per page.

  - `"basic"`

    Return the object with `content` set to `null`. The `content_size_bytes` and `content_sha256` fields remain populated, so sync clients can diff without fetching content.

  - `"full"`

    Return the object with `content` populated. On list endpoints, `view=full` caps `limit` at 20.

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../../../versioning.md).

- `"anthropic-beta": optional array of AnthropicBeta`

  This endpoint is in beta: requests must send `managed-agents-2026-04-01` in this header.

  All values: [Anthropic Beta](../../../../beta.md#anthropic-beta)

## Returns

- `data: array of BetaManagedAgentsBedrockMemoryVersion`

  Memory versions on this page, newest first.

  - `type: "memory_version"`
  - `id: string`

    Unique identifier for this version (a `memver_...` value).

    pattern: `^memver_(local_)?[0-9A-Za-z]{24}$`

  - `content: string or null`

    The memory's UTF-8 text content as of this version. `null` when `view=basic`, when `operation` is `deleted`, or when redacted.

  - `content_sha256: string or null`

    Lowercase hex SHA-256 digest of `content` as of this version (64 characters). `null` when `operation` is `deleted` or when redacted.

  - `content_size_bytes: number or null`

    Size of `content` in bytes as of this version. `null` when `operation` is `deleted` or when redacted.

    format: int32

  - `created_at: string`

    When this version was written.

    format: date-time

  - `created_by: BetaManagedAgentsBedrockMemoryActor`

    Who made this change to the memory. Redacting the version doesn't change this field.

    - `BetaManagedAgentsBedrockSessionActor object`

      A write that an agent made through a memory tool.

      - `type: "session_actor"`
      - `session_id: string`

        ID of the session (`sesn_...`).

      - `session_thread_id: string`

        ID of the thread whose agent made the call (`sthr_...`).

        pattern: `^sthr_(local_)?01[1-9A-HJ-NP-Za-km-z]{22}$`

      - `tool_use_id: string`

        The `id` of the call's `agent.tool_use` event (`sevt_...`).

        pattern: `^sevt_(local_)?01[1-9A-HJ-NP-Za-km-z]{22}$`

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

  - `memory_id: string`

    The ID of the memory that this version belongs to (`mem_...`). It stays valid as a filter after the memory is deleted.

    pattern: `^mem_(local_)?[0-9A-Za-z]{24}$`

  - `memory_store_id: string`

    ID of the memory store this version belongs to (a `memstore_...` value).

    pattern: `^memstore_(local_)?[0-9A-Za-z]{24}$`

  - `operation: BetaManagedAgentsMemoryVersionOperation`

    The kind of change this version records: `created`, `modified`, or `deleted`.

    - `"created"`

      The memory was created. The first version in any memory's lineage.

    - `"modified"`

      The memory's `content`, `path`, or both were changed via update. Writes the agent makes through the filesystem mount also appear as `modified`.

    - `"deleted"`

      The memory was deleted. The `content`, `content_size_bytes`, and `content_sha256` fields are `null` on this version. The preceding version, while it is retained, records the deleted content's size and hash.

  - `path: string or null`

    The memory's path at the time of this write. `null` when redacted.

  - `redacted_at: string or null`

    When the version was redacted, or `null` if it hasn't been.

    format: date-time

  - `redacted_by: BetaManagedAgentsCallerIdentity or null`

    The caller that redacted this version, or `null` if it has not been redacted. Never a session: no memory tool redacts.

    - `BetaManagedAgentsPersonActor object`

      A person who signed in through an identity provider.

    - `BetaManagedAgentsRoleActor object`

      An IAM role.

    - `BetaManagedAgentsIAMUserActor object`

      An IAM user.

    - `BetaManagedAgentsRootUserActor object`

      The root user of an AWS account.

- `next_page: string or null`

  Opaque cursor for the next page, or `null` if there are no more results.

  pattern: `^page_[A-Za-z0-9_-]+$`

## Example

```bash
curl https://bedrock.$AWS_REGION.amazonaws.com/anthropic/v1/memory_stores/$MEMORY_STORE_ID/memory_versions \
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
      "id": "memver_011CZkZBJq5dWxk9fVLNcPht",
      "content": null,
      "content_sha256": "ba7936d94c84d948a2232088f78228f175df6a8353b2d5bc9228eee5794a0024",
      "content_size_bytes": 28,
      "created_at": "2026-03-15T10:00:00Z",
      "created_by": {
        "session_id": "sesn_011CZkZAtmR3yMPDzynEDxu7",
        "session_thread_id": "sthr_011CZkZVWa6oJjw1rgXZpnBt",
        "tool_use_id": "sevt_011CZkZHLu7fYzm1hXNPeRjv",
        "type": "session_actor"
      },
      "memory_id": "mem_011CZkZ9X2dpNyB6YbtxvB6e",
      "memory_store_id": "memstore_01Wf3kQ8tZxB2mVr7HcJ4aNd",
      "operation": "created",
      "path": "/preferences/formatting.md",
      "redacted_at": null,
      "redacted_by": null,
      "type": "memory_version"
    }
  ],
  "next_page": "page_N"
}
```
