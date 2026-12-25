---
title: "Configuration (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/claude_code/managed_settings/configuration
description: "Get Claude Code Managed Settings Configuration, Update Claude Code Managed Settings Configuration"
---

# Configuration (Beta)

## Get Claude Code Managed Settings Configuration

**GET** `/v1/organizations/claude_code/managed_settings/configuration`

Retrieve the organization's Claude Code managed settings mode and RBAC Group order.

**Accepted credentials:** an organization-level Admin API key with the `read:claude_code_managed_settings` scope.

Every request must include the beta header `anthropic-beta: ce-claude-code-managed-settings-2026-10-06`. A request without it, or from an organization not enabled for this beta, returns `404`. The Claude Code Managed Settings API is in beta and is available to Claude Enterprise organizations only.

[Parameters, response and examples](configuration/retrieve.md)

## Update Claude Code Managed Settings Configuration

**POST** `/v1/organizations/claude_code/managed_settings/configuration`

Change the organization's Claude Code managed settings mode, the RBAC Group order, or both, in one atomic write.

To change the order, send `rbac_group_order` with the `rbac_group_order_version` from the read the change is based on. If the order has changed since that read, the request returns `409`: read it again and retry. To switch modes only if the order has not changed, send the current `rbac_group_order` and `rbac_group_order_version` with the new `mode`.

A switch to `rbac_groups` mode with no RBAC Group settings and no default settings copies the organization settings into a new default, in the same write, so members keep the settings they had. The copy does not follow later changes to the organization settings. If the organization settings cannot be copied, the request returns `400` and changes nothing. If they cannot be read, are over 1 MiB or are not valid, setting the default settings first avoids the copy.

After a switch to `rbac_groups` mode, a member in no listed RBAC Group receives the default settings, or no settings if no default is set, not the organization settings.

**Accepted credentials:** an organization-level Admin API key with the `write:claude_code_managed_settings` scope.

Every request must include the beta header `anthropic-beta: ce-claude-code-managed-settings-2026-10-06`. A request without it, or from an organization not enabled for this beta, returns `404`. The Claude Code Managed Settings API is in beta and is available to Claude Enterprise organizations only.

A write that returns `503` may have applied. Retrying it is safe.

[Parameters, response and examples](configuration/update.md)

## Domain types

### Beta Claude Code Managed Settings Configuration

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

### Beta Claude Code Managed Settings Mode

- `BetaClaudeCodeManagedSettingsMode = BetaClaudeCodeManagedSettingsOrganizationMode or BetaClaudeCodeManagedSettingsRBACGroupsMode`
  - `BetaClaudeCodeManagedSettingsOrganizationMode object`
    - `type: "organization"`

      Always `organization`.

      default: organization

  - `BetaClaudeCodeManagedSettingsRBACGroupsMode object`
    - `type: "rbac_groups"`

      Always `rbac_groups`.

      default: rbac_groups

### Beta Claude Code Managed Settings Mode Param

- `BetaClaudeCodeManagedSettingsModeParam = BetaClaudeCodeManagedSettingsOrganizationModeParam or BetaClaudeCodeManagedSettingsRBACGroupsModeParam`
  - `BetaClaudeCodeManagedSettingsOrganizationModeParam object`
    - `type: "organization"`
  - `BetaClaudeCodeManagedSettingsRBACGroupsModeParam object`
    - `type: "rbac_groups"`

### Beta Claude Code Managed Settings Organization Mode

- `BetaClaudeCodeManagedSettingsOrganizationMode object`
  - `type: "organization"`

    Always `organization`.

    default: organization

### Beta Claude Code Managed Settings Organization Mode Param

- `BetaClaudeCodeManagedSettingsOrganizationModeParam object`
  - `type: "organization"`

### Beta Claude Code Managed Settings RBAC Groups Mode

- `BetaClaudeCodeManagedSettingsRBACGroupsMode object`
  - `type: "rbac_groups"`

    Always `rbac_groups`.

    default: rbac_groups

### Beta Claude Code Managed Settings RBAC Groups Mode Param

- `BetaClaudeCodeManagedSettingsRBACGroupsModeParam object`
  - `type: "rbac_groups"`
