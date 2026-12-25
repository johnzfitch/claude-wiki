---
title: "Delete RBAC Group Claude Code Managed Settings (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/claude_code/managed_settings/rbac_groups/delete
description: "DELETE /v1/organizations/claude_code/managed_settings/rbac_groups/{rbac_group_id}"
updated: 2026-12-06
---

# Delete RBAC Group Claude Code Managed Settings (Beta)

**DELETE** `/v1/organizations/claude_code/managed_settings/rbac_groups/{rbac_group_id}`

Delete an RBAC Group's Claude Code managed settings and remove the group from `rbac_group_order`.

A group with no settings returns `404` with the error code `rbac_group_managed_settings_not_found`. That code on a retry of a delete that returned `503` means the settings are gone.

**Accepted credentials:** an organization-level Admin API key with the `write:claude_code_managed_settings` scope.

Every request must include the beta header `anthropic-beta: ce-claude-code-managed-settings-2026-10-06`. A request without it, or from an organization not enabled for this beta, returns `404`. The Claude Code Managed Settings API is in beta and is available to Claude Enterprise organizations only.

A write that returns `503` may have applied. Retrying it is safe.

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

- `BetaDeletedClaudeCodeRBACGroupManagedSettings object`
  - `type: "claude_code_rbac_group_managed_settings_deleted"`

    Always `claude_code_rbac_group_managed_settings_deleted`.

    default: claude_code_rbac_group_managed_settings_deleted

  - `rbac_group_id: string`

    The RBAC Group's ID, prefixed `rbac_group_`.

## Errors

Any method can also return the general [HTTP errors](../../../../../errors.md).

Each code below is the value of `error.details.error_code` in the response body.

- `cmek_key_disabled` (HTTP status 400)

  The workspace's customer-managed encryption key is disabled or revoked. Re-enable the key, then retry.

- `settings_history_limit_exceeded` (HTTP status 400)

  The organization has reached its settings history limit, a cap on stored versions of its settings documents. Nothing in the API or claude.ai lowers the count, so contact support. Creating or deleting group settings, creating or clearing the default settings, and reordering are refused. Changing the mode still works, unless it would copy the organization settings into a new default.

- `sandbox_egress_restricted` (HTTP status 403)

  The request came from a Claude sandbox with restricted network access, which is not allowed to make this request. Send it from outside the sandbox, or from a sandbox with unrestricted network access.

- `rbac_group_managed_settings_not_found` (HTTP status 404)

  This RBAC Group has no Claude Code managed settings.

## Example

```bash
curl https://api.anthropic.com/v1/organizations/claude_code/managed_settings/rbac_groups/$RBAC_GROUP_ID \
    -X DELETE \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: ce-claude-code-managed-settings-2026-10-06' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

### Response (200)

```json
{
  "rbac_group_id": "rbac_group_012rppKaSVsmTo6NqRDXQXNF",
  "type": "claude_code_rbac_group_managed_settings_deleted"
}
```
