---
title: "Create Bundle (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/claude_tag/bundles/create
description: "POST /v1/organizations/claude_tag/bundles"
---

# Create Bundle (Beta)

**POST** `/v1/organizations/claude_tag/bundles`

Create a Bundle. The new Bundle grants nothing and is not attached to anything. Two Bundles can have the same `display_name`, so sending the request again creates a second Bundle. After a timeout or a 5xx error, wait briefly, then list the Bundles before you send the request again. The request returns 400 if the organization already has 400 or more Bundles.

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../../../versioning.md).

- `"anthropic-beta": optional array of AnthropicBeta`

  This endpoint is in beta: requests must send `experimental-claude-tag-2026-10-21` in this header.

  All values: [Anthropic Beta](../../../../beta.md#anthropic-beta)

## Body parameters

- `display_name: string`

  The Bundle's name: a single line of up to 200 bytes (UTF-8) that is not blank. Another Bundle can have the same name.

- `description: optional string or null`

  What the Bundle is for, up to 2,000 bytes (UTF-8). Leading and trailing white space is removed. If null or blank, the Bundle has no description.

- `instructions: optional string or null`

  Instructions for Claude, up to 10,000 bytes (UTF-8), added to the instructions of every session that can use the Bundle. If null or empty, the Bundle has no instructions.

## Returns

- `BetaClaudeTagBundle object`

  A named set of access that Claude can use in a Slack channel or a Slack workspace: connectors, Plugins, repositories, credentials, and domains. You can create and edit a Bundle in claude.ai or through this API. You can change its connectors or delete the Bundle only in claude.ai.

  - `type: "bundle"`
  - `id: string`

    The Bundle's identifier. Starts with `capp_`.

  - `created_at: string`

    Time the Bundle was created.

    format: date-time

  - `description: string or null`

    What the Bundle is for. Null when it has none.

  - `display_name: string`

    The Bundle's name. Always set.

  - `instructions: string or null`

    Instructions for Claude, added to the instructions of every session that can use the Bundle. Null when it has none.

  - `updated_at: string`

    Time of the last change to the Bundle.

    format: date-time

## Errors

Any method can also return the general [HTTP errors](../../../../errors.md).

Each code below is the value of `error.details.error_code` in the response body.

- `bundle_limit_exceeded` (HTTP status 400)

  The organization has reached the limit on Bundles.

- `cmek_not_ruled_out` (HTTP status 400)

  The request is not supported for an organization that may use customer-managed encryption keys.

- `cmek_operation_unsupported` (HTTP status 400)

  The request is not supported for an organization that uses customer-managed encryption keys.

- `api_key_scope_missing` (HTTP status 403)

  The API key lacks the scope the request needs: `read:claude_tag` for a read, `write:claude_tag` for a change.

- `claude_tag_writes_not_enabled` (HTTP status 403)

  Changes through the Claude Tag API are not enabled for the organization.

- `compliance_configuration_restricted` (HTTP status 403)

  The organization's compliance configuration does not let Claude Tag store anything new.

- `organization_level_scoped_api_key_required` (HTTP status 403)

  The credential is not a scoped API key that is bound at the organization level.

- `remote_sessions_not_enabled` (HTTP status 403)

  Remote sessions are not enabled for the organization.

## Example

```bash
curl https://api.anthropic.com/v1/organizations/claude_tag/bundles \
    -H 'Content-Type: application/json' \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: experimental-claude-tag-2026-10-21' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY" \
    -d '{
          "display_name": "display_name"
        }'
```

### Response (200)

```json
{
  "id": "id",
  "created_at": "2019-12-27T18:11:19.117Z",
  "description": "description",
  "display_name": "display_name",
  "instructions": "instructions",
  "type": "bundle",
  "updated_at": "2019-12-27T18:11:19.117Z"
}
```
