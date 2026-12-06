---
title: "Managed Settings - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/beta/organization/claude_code/managed_settings"
category: "04-API-Reference/Admin"
fetched_at: "2026-12-06T06:30:40Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

1.  [API reference](../Endpoints/http.md)
2.  [Beta](../Endpoints/platform-claude-com-http-beta.md)
3.  [Organization](platform-claude-com-http-beta-organization.md)
4.  [Claude Code](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code)

# Managed Settings

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

##### Models



BetaCMEKFeatureUnsupportedErrorDetails object{ error_code }



error_code: "cmek_feature_unsupported"





BetaRBACGroupManagedSettingsNotFoundErrorDetails object{ error_code }



error_code: "rbac_group_managed_settings_not_found"





BetaRBACGroupOrderLimitExceededErrorDetails object{ error_code }



error_code: "rbac_group_order_limit_exceeded"





BetaSettingsDocumentLimitExceededErrorDetails object{ error_code }



error_code: "settings_document_limit_exceeded"





BetaSettingsHistoryLimitExceededErrorDetails object{ error_code }



error_code: "settings_history_limit_exceeded"



##### Errors



HTTP status 400error_code: "cmek_feature_unsupported"



This stored settings document currently cannot be read or replaced. Contact support, or, if you no longer need these settings, delete the group's settings or clear the default.



details: [BetaCMEKFeatureUnsupportedErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings#beta_cmek_feature_unsupported_error_details) { error_code }



error_code: "cmek_feature_unsupported"





HTTP status 400error_code: "rbac_group_order_limit_exceeded"



The RBAC Group order already has the most groups allowed. Delete another group's settings first.



details: [BetaRBACGroupOrderLimitExceededErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings#beta_rbac_group_order_limit_exceeded_error_details) { error_code }



error_code: "rbac_group_order_limit_exceeded"





HTTP status 400error_code: "settings_document_limit_exceeded"



The organization has reached its limit of settings documents, counting unused ones. An owner can remove unused documents in claude.ai. Deleting a group's settings or clearing the default settings also frees a document, if nothing else uses it. None of these works once the organization has also reached its settings history limit.



details: [BetaSettingsDocumentLimitExceededErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings#beta_settings_document_limit_exceeded_error_details) { error_code }



error_code: "settings_document_limit_exceeded"





HTTP status 400error_code: "settings_history_limit_exceeded"



The organization has reached its settings history limit, a cap on stored versions of its settings documents. Nothing in the API or claude.ai lowers the count, so contact support. Creating or deleting group settings, creating or clearing the default settings, and reordering are refused. Changing the mode still works, unless it would copy the organization settings into a new default.



details: [BetaSettingsHistoryLimitExceededErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings#beta_settings_history_limit_exceeded_error_details) { error_code }



error_code: "settings_history_limit_exceeded"





HTTP status 404error_code: "rbac_group_managed_settings_not_found"



This RBAC Group has no Claude Code managed settings.



details: [BetaRBACGroupManagedSettingsNotFoundErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings#beta_rbac_group_managed_settings_not_found_error_details) { error_code }



error_code: "rbac_group_managed_settings_not_found"



#### Managed Settings[Configuration](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/configuration)

##### [Get Claude Code Managed Settings Configuration](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/configuration/retrieve)

GET/v1/organizations/claude_code/managed_settings/configuration

Requires `anthropic-beta: ``ce-claude-code-managed-settings-2026-10-06`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Retrieve the organization's Claude Code managed settings mode and RBAC Group order.

##### [Update Claude Code Managed Settings Configuration](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/configuration/update)

POST/v1/organizations/claude_code/managed_settings/configuration

Requires `anthropic-beta: ``ce-claude-code-managed-settings-2026-10-06`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Change the organization's Claude Code managed settings mode, the RBAC Group order, or both, in one atomic write.

#### Managed Settings[RBAC Groups](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/rbac_groups)

##### [List RBAC Group Claude Code Managed Settings](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/rbac_groups/list)

GET/v1/organizations/claude_code/managed_settings/rbac_groups

Requires `anthropic-beta: ``ce-claude-code-managed-settings-2026-10-06`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

List the RBAC Groups that have Claude Code managed settings, highest precedence first.

##### [Get RBAC Group Claude Code Managed Settings](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/rbac_groups/retrieve)

GET/v1/organizations/claude_code/managed_settings/rbac_groups/{rbac_group_id}

Requires `anthropic-beta: ``ce-claude-code-managed-settings-2026-10-06`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Retrieve an RBAC Group's Claude Code managed settings.

##### [Set RBAC Group Claude Code Managed Settings](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/rbac_groups/set)

POST/v1/organizations/claude_code/managed_settings/rbac_groups/{rbac_group_id}

Requires `anthropic-beta: ``ce-claude-code-managed-settings-2026-10-06`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Create or replace an RBAC Group's Claude Code managed settings.

##### [Delete RBAC Group Claude Code Managed Settings](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/rbac_groups/delete)

DELETE/v1/organizations/claude_code/managed_settings/rbac_groups/{rbac_group_id}

Requires `anthropic-beta: ``ce-claude-code-managed-settings-2026-10-06`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Delete an RBAC Group's Claude Code managed settings and remove the group from `rbac_group_order`.

#### Managed Settings[RBAC Group Default](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/rbac_group_default)

##### [Get RBAC Group Default Claude Code Managed Settings](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/rbac_group_default/retrieve)

GET/v1/organizations/claude_code/managed_settings/rbac_group_default

Requires `anthropic-beta: ``ce-claude-code-managed-settings-2026-10-06`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Retrieve the default Claude Code managed settings, which members who belong to no RBAC Group in `rbac_group_order` receive in `rbac_groups` mode.

##### [Update RBAC Group Default Claude Code Managed Settings](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/rbac_group_default/update)

POST/v1/organizations/claude_code/managed_settings/rbac_group_default

Requires `anthropic-beta: ``ce-claude-code-managed-settings-2026-10-06`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Set or replace the default Claude Code managed settings, or clear them with `null`.
