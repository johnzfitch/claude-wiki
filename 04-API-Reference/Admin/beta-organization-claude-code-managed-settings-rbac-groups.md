---
title: "RBAC Groups - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/beta/organization/claude_code/managed_settings/rbac_groups"
category: "04-API-Reference/Admin"
fetched_at: "2026-11-28T06:36:08Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

1.  [API reference](../Endpoints/http.md)
2.  [Beta](../Endpoints/platform-claude-com-http-beta.md)
3.  [Organization](platform-claude-com-http-beta-organization.md)
4.  [Claude Code](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code)
5.  [Managed Settings](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings)

# RBAC Groups

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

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

##### Models



BetaClaudeCodeRBACGroupManagedSettings object{ type: "claude_code_rbac_group_managed_settings", created_at, rbac_group_id, 3 more }





BetaClaudeCodeRBACGroupManagedSettingsSummary object{ type: "claude_code_rbac_group_managed_settings_summary", created_at, rbac_group_id, 2 more }





BetaClaudeCodeRBACGroupStatus = [BetaClaudeCodeRBACGroupStatusActive](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/rbac_groups#beta_claude_code_rbac_group_status_active) or [BetaClaudeCodeRBACGroupStatusDeleted](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/rbac_groups#beta_claude_code_rbac_group_status_deleted) or [BetaClaudeCodeRBACGroupStatusUnknown](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/rbac_groups#beta_claude_code_rbac_group_status_unknown)



One of the following:



BetaClaudeCodeRBACGroupStatusActive object{ type: "active" }





type: "active"



Always `active`.

defaultactive



BetaClaudeCodeRBACGroupStatusDeleted object{ type: "deleted" }





type: "deleted"



Always `deleted`.

defaultdeleted



BetaClaudeCodeRBACGroupStatusUnknown object{ type: "unknown" }





type: "unknown"



Always `unknown`.

defaultunknown



BetaClaudeCodeRBACGroupStatusActive object{ type: "active" }





type: "active"



Always `active`.

defaultactive



BetaClaudeCodeRBACGroupStatusDeleted object{ type: "deleted" }





type: "deleted"



Always `deleted`.

defaultdeleted



BetaClaudeCodeRBACGroupStatusUnknown object{ type: "unknown" }





type: "unknown"



Always `unknown`.

defaultunknown



BetaDeletedClaudeCodeRBACGroupManagedSettings object{ type: "claude_code_rbac_group_managed_settings_deleted", rbac_group_id }





type: "claude_code_rbac_group_managed_settings_deleted"



Always `claude_code_rbac_group_managed_settings_deleted`.

defaultclaude_code_rbac_group_managed_settings_deleted

rbac_group_id: string



The RBAC Group's ID, prefixed `rbac_group_`.
