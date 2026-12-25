---
title: "Delete Session (Amazon Bedrock) (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/bedrock/sessions/delete
description: "DELETE /anthropic/v1/sessions/{session_id}"
---

# Delete Session (Amazon Bedrock) (Beta)

**DELETE** `/anthropic/v1/sessions/{session_id}`

Delete Session

## Path parameters

- `session_id: string`

  Unique identifier of the session to delete.

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../../versioning.md).

- `"anthropic-beta": optional array of AnthropicBeta`

  This endpoint is in beta: requests must send `managed-agents-2026-04-01` in this header.

  All values: [Anthropic Beta](../../../beta.md#anthropic-beta)

## Returns

- `BetaManagedAgentsDeletedSession object`

  Confirmation that a `session` has been permanently deleted.

  - `type: "session_deleted"`
  - `id: string`

## Example

```bash
curl https://bedrock.$AWS_REGION.amazonaws.com/anthropic/v1/sessions/$SESSION_ID \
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
  "id": "sesn_011CZkZAtmR3yMPDzynEDxu7",
  "type": "session_deleted"
}
```
