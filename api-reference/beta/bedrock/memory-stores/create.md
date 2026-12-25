---
title: "Create a Memory Store (Amazon Bedrock) (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/bedrock/memory_stores/create
description: "POST /anthropic/v1/memory_stores"
---

# Create a Memory Store (Amazon Bedrock) (Beta)

**POST** `/anthropic/v1/memory_stores`

Create a Memory Store

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../../versioning.md).

- `"anthropic-beta": optional array of AnthropicBeta`

  This endpoint is in beta: requests must send `managed-agents-2026-04-01` in this header.

  All values: [Anthropic Beta](../../../beta.md#anthropic-beta)

## Body parameters

- `name: string`

  The name of the memory store, 1 to 255 characters long, without control characters. Names don't have to be unique. Shown to the agent in sessions that attach the store.

  minLength: 1, maxLength: 255

- `backend: optional BetaManagedAgentsMemoryStoreBackend or null`

  Where the store's memories are kept. Omitted and null mean `{"type": "managed"}`. Can't be changed after create.

  - `BetaManagedAgentsManagedMemoryStoreBackend object`

    The service manages the memories. You supply no S3 bucket, and nothing is mounted in the sandbox.

    - `type: "managed"`
- `description: optional string`

  Free-text description of what the store contains, up to 1,024 characters. Shown to the agent in sessions that attach the store, so word it to be useful to the agent.

  maxLength: 1024

- `metadata: optional map[string]`

  Key-value pairs for your own use. At most 16 pairs, keys up to 64 characters, values up to 512 characters.

## Returns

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

## Example

```bash
curl https://bedrock.$AWS_REGION.amazonaws.com/anthropic/v1/memory_stores \
    -H 'Content-Type: application/json' \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: managed-agents-2026-04-01' \
    --aws-sigv4 "aws:amz:$AWS_REGION:bedrock" \
    --user "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
    -H "x-amz-security-token: $AWS_SESSION_TOKEN" \
    -d '{
          "name": "User Preferences",
          "description": "Per-user preferences and project context."
        }'
```

### Response (200)

```json
{
  "id": "memstore_01Wf3kQ8tZxB2mVr7HcJ4aNd",
  "archived_at": null,
  "backend": {
    "type": "managed"
  },
  "created_at": "2026-03-15T10:00:00Z",
  "created_by": {
    "arn": "arn:aws:iam::111122223333:role/ExampleRole",
    "role_id": "AROAEXAMPLEID",
    "type": "role_actor"
  },
  "description": "Per-user preferences and project context.",
  "metadata": {},
  "name": "User Preferences",
  "resource_arn": null,
  "type": "memory_store",
  "updated_at": "2026-03-15T10:00:00Z"
}
```
