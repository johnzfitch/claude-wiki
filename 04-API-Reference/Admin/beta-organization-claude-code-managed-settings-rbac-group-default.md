---
title: "RBAC Group Default - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/beta/organization/claude_code/managed_settings/rbac_group_default"
category: "04-API-Reference/Admin"
fetched_at: "2026-11-28T06:35:09Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

1.  [API reference](../Endpoints/http.md)
2.  [Beta](../Endpoints/platform-claude-com-http-beta.md)
3.  [Organization](platform-claude-com-http-beta-organization.md)
4.  [Claude Code](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code)
5.  [Managed Settings](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings)

# RBAC Group Default

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

##### [Get RBAC Group Default Claude Code Managed Settings](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/rbac_group_default/retrieve)

GET/v1/organizations/claude_code/managed_settings/rbac_group_default

Requires `anthropic-beta: ``ce-claude-code-managed-settings-2026-10-06`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Retrieve the default Claude Code managed settings, which members who belong to no RBAC Group in `rbac_group_order` receive in `rbac_groups` mode.

##### [Update RBAC Group Default Claude Code Managed Settings](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/rbac_group_default/update)

POST/v1/organizations/claude_code/managed_settings/rbac_group_default

Requires `anthropic-beta: ``ce-claude-code-managed-settings-2026-10-06`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Set or replace the default Claude Code managed settings, or clear them with `null`.

##### Models



BetaClaudeCodeRBACGroupDefaultManagedSettings object{ type: "claude_code_rbac_group_default_managed_settings", settings, updated_at }





type: "claude_code_rbac_group_default_managed_settings"



Always `claude_code_rbac_group_default_managed_settings`.

defaultclaude_code_rbac_group_default_managed_settings

settings: map\[unknown\] or null



The default settings document, or `null` if none are set or the stored document is damaged and can no longer be read. To tell these apart, `updated_at` is `null` only when none are set. Replacing a damaged document fixes this.



updated_at: string or null



When the default settings last changed, in RFC 3339 format, or `null` if none are set.
