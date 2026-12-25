---
title: "RBAC Group Default (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/claude_code/managed_settings/rbac_group_default
description: "Get RBAC Group Default Claude Code Managed Settings, Update RBAC Group Default Claude Code Managed Settings"
updated: 2026-12-06
---

# RBAC Group Default (Beta)

## Get RBAC Group Default Claude Code Managed Settings

**GET** `/v1/organizations/claude_code/managed_settings/rbac_group_default`

Retrieve the default Claude Code managed settings, which members who belong to no RBAC Group in `rbac_group_order` receive in `rbac_groups` mode.

**Accepted credentials:** an organization-level Admin API key with the `read:claude_code_managed_settings` scope.

Every request must include the beta header `anthropic-beta: ce-claude-code-managed-settings-2026-10-06`. A request without it, or from an organization not enabled for this beta, returns `404`. The Claude Code Managed Settings API is in beta and is available to Claude Enterprise organizations only.

[Parameters, response and examples](rbac-group-default/retrieve.md)

## Update RBAC Group Default Claude Code Managed Settings

**POST** `/v1/organizations/claude_code/managed_settings/rbac_group_default`

Set or replace the default Claude Code managed settings, or clear them with `null`.

**Accepted credentials:** an organization-level Admin API key with the `write:claude_code_managed_settings` scope.

Every request must include the beta header `anthropic-beta: ce-claude-code-managed-settings-2026-10-06`. A request without it, or from an organization not enabled for this beta, returns `404`. The Claude Code Managed Settings API is in beta and is available to Claude Enterprise organizations only.

A write that returns `503` may have applied. Retrying it is safe.

[Parameters, response and examples](rbac-group-default/update.md)

## Domain types

### Beta Claude Code RBAC Group Default Managed Settings

- `BetaClaudeCodeRBACGroupDefaultManagedSettings object`
  - `type: "claude_code_rbac_group_default_managed_settings"`

    Always `claude_code_rbac_group_default_managed_settings`.

    default: claude_code_rbac_group_default_managed_settings

  - `settings: map[unknown] or null`

    The default settings document, or `null` if none are set or the document can no longer be read. To tell these apart, `updated_at` is `null` only when none are set. An unreadable document stays `null` until it is replaced.

  - `updated_at: string or null`

    When the default settings last changed, in RFC 3339 format, or `null` if none are set.

    format: date-time
