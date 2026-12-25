---
title: "Get RBAC Group Default Claude Code Managed Settings (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/claude_code/managed_settings/rbac_group_default/retrieve
description: "GET /v1/organizations/claude_code/managed_settings/rbac_group_default"
updated: 2026-12-06
---

# Get RBAC Group Default Claude Code Managed Settings (Beta)

**GET** `/v1/organizations/claude_code/managed_settings/rbac_group_default`

Retrieve the default Claude Code managed settings, which members who belong to no RBAC Group in `rbac_group_order` receive in `rbac_groups` mode.

**Accepted credentials:** an organization-level Admin API key with the `read:claude_code_managed_settings` scope.

Every request must include the beta header `anthropic-beta: ce-claude-code-managed-settings-2026-10-06`. A request without it, or from an organization not enabled for this beta, returns `404`. The Claude Code Managed Settings API is in beta and is available to Claude Enterprise organizations only.

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../../../../versioning.md).

- `"anthropic-beta": array of AnthropicBeta`

  This endpoint is in beta: requests must send `ce-claude-code-managed-settings-2026-10-06` in this header.

  All values: [Anthropic Beta](../../../../../beta.md#anthropic-beta)

## Returns

- `BetaClaudeCodeRBACGroupDefaultManagedSettings object`
  - `type: "claude_code_rbac_group_default_managed_settings"`

    Always `claude_code_rbac_group_default_managed_settings`.

    default: claude_code_rbac_group_default_managed_settings

  - `settings: map[unknown] or null`

    The default settings document, or `null` if none are set or the document can no longer be read. To tell these apart, `updated_at` is `null` only when none are set. An unreadable document stays `null` until it is replaced.

  - `updated_at: string or null`

    When the default settings last changed, in RFC 3339 format, or `null` if none are set.

    format: date-time

## Errors

Any method can also return the general [HTTP errors](../../../../../errors.md).

Each code below is the value of `error.details.error_code` in the response body.

- `cmek_feature_unsupported` (HTTP status 400)

  This stored settings document currently cannot be read or replaced. Contact support, or, if you no longer need these settings, delete the group's settings or clear the default.

- `cmek_key_disabled` (HTTP status 400)

  The workspace's customer-managed encryption key is disabled or revoked. Re-enable the key, then retry.

## Example

```bash
curl https://api.anthropic.com/v1/organizations/claude_code/managed_settings/rbac_group_default \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: ce-claude-code-managed-settings-2026-10-06' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

### Response (200)

```json
{
  "settings": {
    "foo": "bar"
  },
  "type": "claude_code_rbac_group_default_managed_settings",
  "updated_at": "2019-12-27T18:11:19.117Z"
}
```
