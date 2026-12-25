---
title: "Get Claude Code Managed Settings Configuration (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/claude_code/managed_settings/configuration/retrieve
description: "GET /v1/organizations/claude_code/managed_settings/configuration"
---

# Get Claude Code Managed Settings Configuration (Beta)

**GET** `/v1/organizations/claude_code/managed_settings/configuration`

Retrieve the organization's Claude Code managed settings mode and RBAC Group order.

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

- `BetaClaudeCodeManagedSettingsConfiguration object`
  - `type: "claude_code_managed_settings_configuration"`

    Always `claude_code_managed_settings_configuration`.

    default: claude_code_managed_settings_configuration

  - `mode: BetaClaudeCodeManagedSettingsMode`

    How the organization serves managed settings. In `organization` mode every member receives the organization settings, which are set in claude.ai. In `rbac_groups` mode each member receives the settings of the first RBAC Group in `rbac_group_order` that they belong to. A member in none of them receives the default settings, or no settings if no default is set.

    - `BetaClaudeCodeManagedSettingsOrganizationMode object`
      - `type: "organization"`

        Always `organization`.

        default: organization

    - `BetaClaudeCodeManagedSettingsRBACGroupsMode object`
      - `type: "rbac_groups"`

        Always `rbac_groups`.

        default: rbac_groups

  - `mode_updated_at: string or null`

    When the mode last changed, in RFC 3339 format, or `null` if it never has.

    format: date-time

  - `rbac_group_order: array of string`

    The ID of every RBAC Group with settings, deleted groups included, highest precedence first.

  - `rbac_group_order_version: string`

    An opaque version of `rbac_group_order`, which changes whenever the order does. Send it back with a new order.

## Example

```bash
curl https://api.anthropic.com/v1/organizations/claude_code/managed_settings/configuration \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: ce-claude-code-managed-settings-2026-10-06' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

### Response (200)

```json
{
  "mode": {
    "type": "organization"
  },
  "mode_updated_at": "2019-12-27T18:11:19.117Z",
  "rbac_group_order": [
    "rbac_group_012rppKaSVsmTo6NqRDXQXNF"
  ],
  "rbac_group_order_version": "rbac_group_order_version",
  "type": "claude_code_managed_settings_configuration"
}
```
