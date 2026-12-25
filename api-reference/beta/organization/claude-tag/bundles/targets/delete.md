---
title: "Detach Bundle (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/claude_tag/bundles/targets/delete
description: "DELETE /v1/organizations/claude_tag/bundles/{bundle_id}/targets/{target_id}"
---

# Detach Bundle (Beta)

**DELETE** `/v1/organizations/claude_tag/bundles/{bundle_id}/targets/{target_id}`

Detach a Bundle from a Slack channel or a Slack workspace. A repeated detach returns 404.

## Path parameters

- `bundle_id: string`

  The Bundle's identifier, starting with `capp_`.

- `target_id: string`

  The Bundle Target's identifier, starting with `btgt_`. Attach Bundle and List Bundle Targets return it. It is never the identifier of the channel or workspace.

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../../../../versioning.md).

- `"anthropic-beta": optional array of AnthropicBeta`

  This endpoint is in beta: requests must send `experimental-claude-tag-2026-10-21` in this header.

  All values: [Anthropic Beta](../../../../../beta.md#anthropic-beta)

## Returns

- `BetaClaudeTagDeletedBundleTarget object`

  Confirms that a Bundle was detached.

  - `type: "bundle_target_deleted"`
  - `bundle_target_id: string`

    The identifier the Bundle Target had.

  - `id: string`

    **Deprecated**: Use `bundle_target_id` instead. It always has the same value as `id`.

    The identifier the Bundle Target had.

## Errors

Any method can also return the general [HTTP errors](../../../../../errors.md).

Each code below is the value of `error.details.error_code` in the response body.

- `api_key_scope_missing` (HTTP status 403)

  The API key lacks the scope the request needs: `read:claude_tag` for a read, `write:claude_tag` for a change.

- `claude_tag_writes_not_enabled` (HTTP status 403)

  Changes through the Claude Tag API are not enabled for the organization.

- `compliance_configuration_restricted` (HTTP status 403)

  The organization's compliance configuration does not let Claude Tag store anything new.

- `organization_level_scoped_api_key_required` (HTTP status 403)

  The credential is not a scoped API key that is bound at the organization level.

## Example

```bash
curl https://api.anthropic.com/v1/organizations/claude_tag/bundles/$BUNDLE_ID/targets/$TARGET_ID \
    -X DELETE \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: experimental-claude-tag-2026-10-21' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

### Response (200)

```json
{
  "id": "id",
  "bundle_target_id": "bundle_target_id",
  "type": "bundle_target_deleted"
}
```
