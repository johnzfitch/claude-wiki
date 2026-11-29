---
title: "Configuration - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/beta/organization/claude_code/managed_settings/configuration"
category: "04-API-Reference/Admin"
fetched_at: "2026-11-28T06:34:35Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

1.  [API reference](../Endpoints/http.md)
2.  [Beta](../Endpoints/platform-claude-com-http-beta.md)
3.  [Organization](platform-claude-com-http-beta-organization.md)
4.  [Claude Code](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code)
5.  [Managed Settings](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings)

# Configuration

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

##### [Get Claude Code Managed Settings Configuration](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/configuration/retrieve)

GET/v1/organizations/claude_code/managed_settings/configuration

Requires `anthropic-beta: ``ce-claude-code-managed-settings-2026-10-06`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Retrieve the organization's Claude Code managed settings mode and RBAC Group order.

##### [Update Claude Code Managed Settings Configuration](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/configuration/update)

POST/v1/organizations/claude_code/managed_settings/configuration

Requires `anthropic-beta: ``ce-claude-code-managed-settings-2026-10-06`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Change the organization's Claude Code managed settings mode, the RBAC Group order, or both, in one atomic write.

##### Models



BetaClaudeCodeManagedSettingsConfiguration object{ type: "claude_code_managed_settings_configuration", mode, mode_updated_at, 2 more }





BetaClaudeCodeManagedSettingsMode = [BetaClaudeCodeManagedSettingsOrganizationMode](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/configuration#beta_claude_code_managed_settings_organization_mode) or [BetaClaudeCodeManagedSettingsRBACGroupsMode](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/configuration#beta_claude_code_managed_settings_rbac_groups_mode)



One of the following:



BetaClaudeCodeManagedSettingsOrganizationMode object{ type: "organization" }





type: "organization"



Always `organization`.

defaultorganization



BetaClaudeCodeManagedSettingsRBACGroupsMode object{ type: "rbac_groups" }





type: "rbac_groups"



Always `rbac_groups`.

defaultrbac_groups



BetaClaudeCodeManagedSettingsModeParam = [BetaClaudeCodeManagedSettingsOrganizationModeParam](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/configuration#beta_claude_code_managed_settings_organization_mode_param) or [BetaClaudeCodeManagedSettingsRBACGroupsModeParam](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/configuration#beta_claude_code_managed_settings_rbac_groups_mode_param)



One of the following:



BetaClaudeCodeManagedSettingsOrganizationModeParam object{ type: "organization" }



type: "organization"





BetaClaudeCodeManagedSettingsRBACGroupsModeParam object{ type: "rbac_groups" }



type: "rbac_groups"





BetaClaudeCodeManagedSettingsOrganizationMode object{ type: "organization" }





type: "organization"



Always `organization`.

defaultorganization



BetaClaudeCodeManagedSettingsOrganizationModeParam object{ type: "organization" }



type: "organization"





BetaClaudeCodeManagedSettingsRBACGroupsMode object{ type: "rbac_groups" }





type: "rbac_groups"



Always `rbac_groups`.

defaultrbac_groups



BetaClaudeCodeManagedSettingsRBACGroupsModeParam object{ type: "rbac_groups" }
