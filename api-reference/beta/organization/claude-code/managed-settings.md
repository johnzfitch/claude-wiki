---
title: "Managed Settings (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/claude_code/managed_settings
description: "Configuration, RBAC Group Default, RBAC Groups"
updated: 2026-12-06
---

# Managed Settings (Beta)

## Domain types

### Beta CMEK Feature Unsupported Error Details

- `BetaCMEKFeatureUnsupportedErrorDetails object`
  - `error_code: "cmek_feature_unsupported"`

### Beta RBAC Group Managed Settings Not Found Error Details

- `BetaRBACGroupManagedSettingsNotFoundErrorDetails object`
  - `error_code: "rbac_group_managed_settings_not_found"`

### Beta RBAC Group Order Limit Exceeded Error Details

- `BetaRBACGroupOrderLimitExceededErrorDetails object`
  - `error_code: "rbac_group_order_limit_exceeded"`

### Beta Settings Document Limit Exceeded Error Details

- `BetaSettingsDocumentLimitExceededErrorDetails object`
  - `error_code: "settings_document_limit_exceeded"`

### Beta Settings History Limit Exceeded Error Details

- `BetaSettingsHistoryLimitExceededErrorDetails object`
  - `error_code: "settings_history_limit_exceeded"`

## Errors

### cmek_feature_unsupported

HTTP status 400

- `error_code: "cmek_feature_unsupported"`

  This stored settings document currently cannot be read or replaced. Contact support, or, if you no longer need these settings, delete the group's settings or clear the default.

  - `details: BetaCMEKFeatureUnsupportedErrorDetails`
    - `error_code: "cmek_feature_unsupported"`

### rbac_group_order_limit_exceeded

HTTP status 400

- `error_code: "rbac_group_order_limit_exceeded"`

  The RBAC Group order already has the most groups allowed. Delete another group's settings first.

  - `details: BetaRBACGroupOrderLimitExceededErrorDetails`
    - `error_code: "rbac_group_order_limit_exceeded"`

### settings_document_limit_exceeded

HTTP status 400

- `error_code: "settings_document_limit_exceeded"`

  The organization has reached its limit of settings documents, counting unused ones. An owner can remove unused documents in claude.ai. Deleting a group's settings or clearing the default settings also frees a document, if nothing else uses it. None of these works once the organization has also reached its settings history limit.

  - `details: BetaSettingsDocumentLimitExceededErrorDetails`
    - `error_code: "settings_document_limit_exceeded"`

### settings_history_limit_exceeded

HTTP status 400

- `error_code: "settings_history_limit_exceeded"`

  The organization has reached its settings history limit, a cap on stored versions of its settings documents. Nothing in the API or claude.ai lowers the count, so contact support. Creating or deleting group settings, creating or clearing the default settings, and reordering are refused. Changing the mode still works, unless it would copy the organization settings into a new default.

  - `details: BetaSettingsHistoryLimitExceededErrorDetails`
    - `error_code: "settings_history_limit_exceeded"`

### rbac_group_managed_settings_not_found

HTTP status 404

- `error_code: "rbac_group_managed_settings_not_found"`

  This RBAC Group has no Claude Code managed settings.

  - `details: BetaRBACGroupManagedSettingsNotFoundErrorDetails`
    - `error_code: "rbac_group_managed_settings_not_found"`

## Managed Settings › Configuration

### Get Claude Code Managed Settings Configuration

**GET** `/v1/organizations/claude_code/managed_settings/configuration`

Retrieve the organization's Claude Code managed settings mode and RBAC Group order.

**Accepted credentials:** an organization-level Admin API key with the `read:claude_code_managed_settings` scope.

Every request must include the beta header `anthropic-beta: ce-claude-code-managed-settings-2026-10-06`. A request without it, or from an organization not enabled for this beta, returns `404`. The Claude Code Managed Settings API is in beta and is available to Claude Enterprise organizations only.

[Parameters, response and examples](managed-settings/configuration/retrieve.md)

### Update Claude Code Managed Settings Configuration

**POST** `/v1/organizations/claude_code/managed_settings/configuration`

Change the organization's Claude Code managed settings mode, the RBAC Group order, or both, in one atomic write.

To change the order, send `rbac_group_order` with the `rbac_group_order_version` from the read the change is based on. If the order has changed since that read, the request returns `409`: read it again and retry. To switch modes only if the order has not changed, send the current `rbac_group_order` and `rbac_group_order_version` with the new `mode`.

A switch to `rbac_groups` mode with no RBAC Group settings and no default settings copies the organization settings into a new default, in the same write, so members keep the settings they had. The copy does not follow later changes to the organization settings. If the organization settings cannot be copied, the request returns `400` and changes nothing. If they cannot be read, are over 1 MiB or are not valid, setting the default settings first avoids the copy.

After a switch to `rbac_groups` mode, a member in no listed RBAC Group receives the default settings, or no settings if no default is set, not the organization settings.

**Accepted credentials:** an organization-level Admin API key with the `write:claude_code_managed_settings` scope.

Every request must include the beta header `anthropic-beta: ce-claude-code-managed-settings-2026-10-06`. A request without it, or from an organization not enabled for this beta, returns `404`. The Claude Code Managed Settings API is in beta and is available to Claude Enterprise organizations only.

A write that returns `503` may have applied. Retrying it is safe.

[Parameters, response and examples](managed-settings/configuration/update.md)

## Managed Settings › RBAC Groups

### List RBAC Group Claude Code Managed Settings

**GET** `/v1/organizations/claude_code/managed_settings/rbac_groups`

List the RBAC Groups that have Claude Code managed settings, highest precedence first.

Each entry gives the group's status and timestamps, not its settings. The list includes deleted groups that still have settings, and leaves out the default settings. If the order changes between pages, the request returns `409`: list again from the first page.

**Accepted credentials:** an organization-level Admin API key with the `read:claude_code_managed_settings` scope.

Every request must include the beta header `anthropic-beta: ce-claude-code-managed-settings-2026-10-06`. A request without it, or from an organization not enabled for this beta, returns `404`. The Claude Code Managed Settings API is in beta and is available to Claude Enterprise organizations only.

[Parameters, response and examples](managed-settings/rbac-groups/list.md)

### Get RBAC Group Claude Code Managed Settings

**GET** `/v1/organizations/claude_code/managed_settings/rbac_groups/{rbac_group_id}`

Retrieve an RBAC Group's Claude Code managed settings.

**Accepted credentials:** an organization-level Admin API key with the `read:claude_code_managed_settings` scope.

Every request must include the beta header `anthropic-beta: ce-claude-code-managed-settings-2026-10-06`. A request without it, or from an organization not enabled for this beta, returns `404`. The Claude Code Managed Settings API is in beta and is available to Claude Enterprise organizations only.

[Parameters, response and examples](managed-settings/rbac-groups/retrieve.md)

### Set RBAC Group Claude Code Managed Settings

**POST** `/v1/organizations/claude_code/managed_settings/rbac_groups/{rbac_group_id}`

Create or replace an RBAC Group's Claude Code managed settings.

New settings join the end of `rbac_group_order`, and existing settings keep their place. Until the group is moved up, its members who also belong to an earlier group keep that group's settings. In `organization` mode a write changes no member's settings until the organization switches to `rbac_groups` mode. Once a group has settings, that switch no longer copies the organization settings into default settings, so members in no RBAC Group in `rbac_group_order` receive no settings unless you set the default settings before the switch.

Get the group's ID from the RBAC Groups API. One key can hold `read:rbac_groups` and `write:claude_code_managed_settings`.

**Accepted credentials:** an organization-level Admin API key with the `write:claude_code_managed_settings` scope.

Every request must include the beta header `anthropic-beta: ce-claude-code-managed-settings-2026-10-06`. A request without it, or from an organization not enabled for this beta, returns `404`. The Claude Code Managed Settings API is in beta and is available to Claude Enterprise organizations only.

A write that returns `503` may have applied. Retrying it is safe.

[Parameters, response and examples](managed-settings/rbac-groups/set.md)

### Delete RBAC Group Claude Code Managed Settings

**DELETE** `/v1/organizations/claude_code/managed_settings/rbac_groups/{rbac_group_id}`

Delete an RBAC Group's Claude Code managed settings and remove the group from `rbac_group_order`.

A group with no settings returns `404` with the error code `rbac_group_managed_settings_not_found`. That code on a retry of a delete that returned `503` means the settings are gone.

**Accepted credentials:** an organization-level Admin API key with the `write:claude_code_managed_settings` scope.

Every request must include the beta header `anthropic-beta: ce-claude-code-managed-settings-2026-10-06`. A request without it, or from an organization not enabled for this beta, returns `404`. The Claude Code Managed Settings API is in beta and is available to Claude Enterprise organizations only.

A write that returns `503` may have applied. Retrying it is safe.

[Parameters, response and examples](managed-settings/rbac-groups/delete.md)

## Managed Settings › RBAC Group Default

### Get RBAC Group Default Claude Code Managed Settings

**GET** `/v1/organizations/claude_code/managed_settings/rbac_group_default`

Retrieve the default Claude Code managed settings, which members who belong to no RBAC Group in `rbac_group_order` receive in `rbac_groups` mode.

**Accepted credentials:** an organization-level Admin API key with the `read:claude_code_managed_settings` scope.

Every request must include the beta header `anthropic-beta: ce-claude-code-managed-settings-2026-10-06`. A request without it, or from an organization not enabled for this beta, returns `404`. The Claude Code Managed Settings API is in beta and is available to Claude Enterprise organizations only.

[Parameters, response and examples](managed-settings/rbac-group-default/retrieve.md)

### Update RBAC Group Default Claude Code Managed Settings

**POST** `/v1/organizations/claude_code/managed_settings/rbac_group_default`

Set or replace the default Claude Code managed settings, or clear them with `null`.

**Accepted credentials:** an organization-level Admin API key with the `write:claude_code_managed_settings` scope.

Every request must include the beta header `anthropic-beta: ce-claude-code-managed-settings-2026-10-06`. A request without it, or from an organization not enabled for this beta, returns `404`. The Claude Code Managed Settings API is in beta and is available to Claude Enterprise organizations only.

A write that returns `503` may have applied. Retrying it is safe.

[Parameters, response and examples](managed-settings/rbac-group-default/update.md)
