---
title: "Remove Slack Channel (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/claude_tag/slack_channels/delete
description: "DELETE /v1/organizations/claude_tag/slack_channels/{id}"
---

# Remove Slack Channel (Beta)

**DELETE** `/v1/organizations/claude_tag/slack_channels/{id}`

Remove a Slack channel from Claude Tag. This deletes the channel's stored settings and its Bundle Targets at once, and then, in the background, the channel's sessions and their transcripts, its memory, its routines and the artifacts published from it. None of it can be restored. The channel in Slack and its messages are unchanged. The request is refused with 400 and `error.details.error_code` `slack_channel_enabled` while `enabled` resolves to `true` for the channel, as a read with `include_inherited=true` returns it: set `enabled` to `false` on the channel first. This guards against removing a channel in use by mistake; it is not a way to keep Claude out, because the removal deletes the channel's own `enabled: false` with its other settings, after which the channel inherits again and Claude's next use of it can set it up anew with a new identifier. The identifier returns 404 as soon as the request returns, so a repeated removal returns 404. A group direct message returns 400, and so does a channel that holds configuration this API does not manage.

## Path parameters

- `id: string`

  The channel's identifier, starting with `slch_`.

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../../../versioning.md).

- `"anthropic-beta": optional array of AnthropicBeta`

  This endpoint is in beta: requests must send `experimental-claude-tag-2026-10-21` in this header.

  All values: [Anthropic Beta](../../../../beta.md#anthropic-beta)

## Returns

- `BetaClaudeTagDeletedSlackChannel object`

  Confirms that a Slack channel was removed from Claude Tag.

  - `type: "slack_channel_deleted"`
  - `slack_channel_id: string`

    The removed channel's identifier, starting with `slch_`.

  - `id: string`

    **Deprecated**: Use `slack_channel_id` instead. It always has the same value as `id`.

    The removed channel's identifier.

## Errors

Any method can also return the general [HTTP errors](../../../../errors.md).

Each code below is the value of `error.details.error_code` in the response body.

- `api_key_scope_missing` (HTTP status 403)

  The API key lacks the scope the request needs: `read:claude_tag` for a read, `write:claude_tag` for a change.

- `claude_tag_writes_not_enabled` (HTTP status 403)

  Changes through the Claude Tag API are not enabled for the organization.

- `compliance_configuration_restricted` (HTTP status 403)

  The organization's compliance configuration does not let Claude Tag store anything new.

- `organization_level_scoped_api_key_required` (HTTP status 403)

  The credential is not a scoped API key that is bound at the organization level.

- `slack_channel_set_up_settings_conflict` (HTTP status 409)

  The request set the channel up, and something else then changed the channel or removed it. Nothing of `settings` was stored.

## Example

```bash
curl https://api.anthropic.com/v1/organizations/claude_tag/slack_channels/$ID \
    -X DELETE \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: experimental-claude-tag-2026-10-21' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

### Response (200)

```json
{
  "id": "id",
  "slack_channel_id": "slack_channel_id",
  "type": "slack_channel_deleted"
}
```
