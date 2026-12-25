---
title: "Update Bundle (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/claude_tag/bundles/update
description: "POST /v1/organizations/claude_tag/bundles/{bundle_id}"
---

# Update Bundle (Beta)

**POST** `/v1/organizations/claude_tag/bundles/{bundle_id}`

Change a Bundle's name, description, or instructions. The update is partial: a field left out is unchanged. To clear `description` or `instructions`, send null or an empty string. The later of two updates wins. Sessions that start after the change use the new instructions; sessions already running keep the ones they started with. Some Bundles are managed in claude.ai, and an update of one returns 400.

## Path parameters

- `bundle_id: string`

  The Bundle's identifier, starting with `capp_`.

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../../../versioning.md).

- `"anthropic-beta": optional array of AnthropicBeta`

  This endpoint is in beta: requests must send `experimental-claude-tag-2026-10-21` in this header.

  All values: [Anthropic Beta](../../../../beta.md#anthropic-beta)

## Body parameters

- `description: optional string or null`

  What the Bundle is for, up to 2,000 bytes (UTF-8). Leading and trailing white space is removed. Null or blank clears it.

- `display_name: optional string`

  The Bundle's name: a single line of up to 200 bytes (UTF-8) that is not blank. Another Bundle can have the same name.

- `instructions: optional string or null`

  Instructions for Claude, up to 10,000 bytes (UTF-8), added to the instructions of every session that can use the Bundle. Null or an empty string clears them.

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

- `bundle_attachment_not_supported` (HTTP status 400)

  The Bundle has an attachment this API does not support editing, so the Bundle can be changed only in claude.ai.

- `bundle_on_call` (HTTP status 400)

  This Bundle is managed in claude.ai and can't be changed through the API.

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

- `slack_channel_set_up_settings_conflict` (HTTP status 409)

  The request set the channel up, and something else then changed the channel or removed it. Nothing of `settings` was stored.

## Example

```bash
curl https://api.anthropic.com/v1/organizations/claude_tag/bundles/$BUNDLE_ID \
    -H 'Content-Type: application/json' \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: experimental-claude-tag-2026-10-21' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY" \
    -d '{}'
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
