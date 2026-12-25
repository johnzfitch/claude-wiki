---
title: "RBAC Groups (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/claude_code/managed_settings/rbac_groups
description: "Delete RBAC Group Claude Code Managed Settings, List RBAC Group Claude Code Managed Settings, Get RBAC Group Claude Code Managed Settings, Set RBAC Group Claude Code Managed Settings"
---

# RBAC Groups (Beta)

## List RBAC Group Claude Code Managed Settings

**GET** `/v1/organizations/claude_code/managed_settings/rbac_groups`

List the RBAC Groups that have Claude Code managed settings, highest precedence first.

Each entry gives the group's status and timestamps, not its settings. The list includes deleted groups that still have settings, and leaves out the default settings. If the order changes between pages, the request returns `409`: list again from the first page.

**Accepted credentials:** an organization-level Admin API key with the `read:claude_code_managed_settings` scope.

Every request must include the beta header `anthropic-beta: ce-claude-code-managed-settings-2026-10-06`. A request without it, or from an organization not enabled for this beta, returns `404`. The Claude Code Managed Settings API is in beta and is available to Claude Enterprise organizations only.

[Parameters, response and examples](rbac-groups/list.md)

## Get RBAC Group Claude Code Managed Settings

**GET** `/v1/organizations/claude_code/managed_settings/rbac_groups/{rbac_group_id}`

Retrieve an RBAC Group's Claude Code managed settings.

**Accepted credentials:** an organization-level Admin API key with the `read:claude_code_managed_settings` scope.

Every request must include the beta header `anthropic-beta: ce-claude-code-managed-settings-2026-10-06`. A request without it, or from an organization not enabled for this beta, returns `404`. The Claude Code Managed Settings API is in beta and is available to Claude Enterprise organizations only.

[Parameters, response and examples](rbac-groups/retrieve.md)

## Set RBAC Group Claude Code Managed Settings

**POST** `/v1/organizations/claude_code/managed_settings/rbac_groups/{rbac_group_id}`

Create or replace an RBAC Group's Claude Code managed settings.

New settings join the end of `rbac_group_order`, and existing settings keep their place. Until the group is moved up, its members who also belong to an earlier group keep that group's settings. In `organization` mode a write changes no member's settings until the organization switches to `rbac_groups` mode. Once a group has settings, that switch no longer copies the organization settings into default settings, so members in no RBAC Group in `rbac_group_order` receive no settings unless you set the default settings before the switch.

Get the group's ID from the RBAC Groups API. One key can hold `read:rbac_groups` and `write:claude_code_managed_settings`.

**Accepted credentials:** an organization-level Admin API key with the `write:claude_code_managed_settings` scope.

Every request must include the beta header `anthropic-beta: ce-claude-code-managed-settings-2026-10-06`. A request without it, or from an organization not enabled for this beta, returns `404`. The Claude Code Managed Settings API is in beta and is available to Claude Enterprise organizations only.

A write that returns `503` may have applied. Retrying it is safe.

[Parameters, response and examples](rbac-groups/set.md)

## Delete RBAC Group Claude Code Managed Settings

**DELETE** `/v1/organizations/claude_code/managed_settings/rbac_groups/{rbac_group_id}`

Delete an RBAC Group's Claude Code managed settings and remove the group from `rbac_group_order`.

A group with no settings returns `404` with the error code `rbac_group_managed_settings_not_found`. That code on a retry of a delete that returned `503` means the settings are gone.

**Accepted credentials:** an organization-level Admin API key with the `write:claude_code_managed_settings` scope.

Every request must include the beta header `anthropic-beta: ce-claude-code-managed-settings-2026-10-06`. A request without it, or from an organization not enabled for this beta, returns `404`. The Claude Code Managed Settings API is in beta and is available to Claude Enterprise organizations only.

A write that returns `503` may have applied. Retrying it is safe.

[Parameters, response and examples](rbac-groups/delete.md)

## Domain types

### Beta Claude Code RBAC Group Managed Settings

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

### Beta Claude Code RBAC Group Managed Settings Summary

- `BetaClaudeCodeRBACGroupManagedSettingsSummary object`
  - `type: "claude_code_rbac_group_managed_settings_summary"`

    Always `claude_code_rbac_group_managed_settings_summary`.

    default: claude_code_rbac_group_managed_settings_summary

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

  - `updated_at: string`

    When this group's settings or its position in the order last changed, in RFC 3339 format. Its position changes whenever the number of groups ahead of it changes.

    format: date-time

### Beta Claude Code RBAC Group Status

- `BetaClaudeCodeRBACGroupStatus = BetaClaudeCodeRBACGroupStatusActive or BetaClaudeCodeRBACGroupStatusDeleted or BetaClaudeCodeRBACGroupStatusUnknown`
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

### Beta Claude Code RBAC Group Status Active

- `BetaClaudeCodeRBACGroupStatusActive object`
  - `type: "active"`

    Always `active`.

    default: active

### Beta Claude Code RBAC Group Status Deleted

- `BetaClaudeCodeRBACGroupStatusDeleted object`
  - `type: "deleted"`

    Always `deleted`.

    default: deleted

### Beta Claude Code RBAC Group Status Unknown

- `BetaClaudeCodeRBACGroupStatusUnknown object`
  - `type: "unknown"`

    Always `unknown`.

    default: unknown

### Beta Deleted Claude Code RBAC Group Managed Settings

- `BetaDeletedClaudeCodeRBACGroupManagedSettings object`
  - `type: "claude_code_rbac_group_managed_settings_deleted"`

    Always `claude_code_rbac_group_managed_settings_deleted`.

    default: claude_code_rbac_group_managed_settings_deleted

  - `rbac_group_id: string`

    The RBAC Group's ID, prefixed `rbac_group_`.
