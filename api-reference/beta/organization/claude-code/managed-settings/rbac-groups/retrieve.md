---
title: "Get RBAC Group Claude Code Managed Settings (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/claude_code/managed_settings/rbac_groups/retrieve
description: "GET /v1/organizations/claude_code/managed_settings/rbac_groups/{rbac_group_id}"
updated: 2026-12-06
---

# Get RBAC Group Claude Code Managed Settings (Beta)

**GET** `/v1/organizations/claude_code/managed_settings/rbac_groups/{rbac_group_id}`

Retrieve an RBAC Group's Claude Code managed settings.

**Accepted credentials:** an organization-level Admin API key with the `read:claude_code_managed_settings` scope.

Every request must include the beta header `anthropic-beta: ce-claude-code-managed-settings-2026-10-06`. A request without it, or from an organization not enabled for this beta, returns `404`. The Claude Code Managed Settings API is in beta and is available to Claude Enterprise organizations only.

## Path parameters

- `rbac_group_id: string`

  The RBAC Group's ID, prefixed `rbac_group_`.

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../../../../versioning.md).

- `"anthropic-beta": array of AnthropicBeta`

  This endpoint is in beta: requests must send `ce-claude-code-managed-settings-2026-10-06` in this header.

  All values: [Anthropic Beta](../../../../../beta.md#anthropic-beta)

## Returns

- `BetaClaudeCodeRBACGroupManagedSettings object`
  - `type: "claude_code_rbac_group_managed_settings"`

    Always `claude_code_rbac_group_managed_settings`.

    default: claude_code_rbac_group_managed_settings

  - `created_at: string`

    When the settings document this group uses was first stored, in RFC 3339 format. This can be earlier than when the group got its settings, and it changes if the group gets a different document.

    format: date-time

  - `rbac_group_id: string`

    The RBAC Group's ID, prefixed `rbac_group_`.

  - `rbac_group_status: BetaClaudeCodeRBACGroupStatus`

    Whether the group is still one of the organization's RBAC Groups. Its `type` is `active` if it is, `deleted` if it is not, and `unknown` if that cannot be checked right now. A deleted group's settings stay in `rbac_group_order` but match no member.

    - `BetaClaudeCodeRBACGroupStatusActive object`
      - `type: "active"`

        Always `active`.

        default: active

    - `BetaClaudeCodeRBACGroupStatusDeleted object`
      - `type: "deleted"`

        Always `deleted`.

        default: deleted

    - `BetaClaudeCodeRBACGroupStatusUnknown object`
      - `type: "unknown"`

        Always `unknown`.

        default: unknown

  - `settings: map[unknown] or null`

    The group's settings document, or `null` if it can no longer be read. Replacing it fixes this.

  - `updated_at: string`

    When this group's settings or its position in the order last changed, in RFC 3339 format. Its position changes whenever the number of groups ahead of it changes.

    format: date-time

## Errors

Any method can also return the general [HTTP errors](../../../../../errors.md).

Each code below is the value of `error.details.error_code` in the response body.

- `cmek_feature_unsupported` (HTTP status 400)

  This stored settings document currently cannot be read or replaced. Contact support, or, if you no longer need these settings, delete the group's settings or clear the default.

- `cmek_key_disabled` (HTTP status 400)

  The workspace's customer-managed encryption key is disabled or revoked. Re-enable the key, then retry.

- `rbac_group_managed_settings_not_found` (HTTP status 404)

  This RBAC Group has no Claude Code managed settings.

## Example

```bash
curl https://api.anthropic.com/v1/organizations/claude_code/managed_settings/rbac_groups/$RBAC_GROUP_ID \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: ce-claude-code-managed-settings-2026-10-06' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

### Response (200)

```json
{
  "created_at": "2019-12-27T18:11:19.117Z",
  "rbac_group_id": "rbac_group_012rppKaSVsmTo6NqRDXQXNF",
  "rbac_group_status": {
    "type": "active"
  },
  "settings": {
    "foo": "bar"
  },
  "type": "claude_code_rbac_group_managed_settings",
  "updated_at": "2019-12-27T18:11:19.117Z"
}
```
