---
title: "Claude Code - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/beta/organization/claude_code"
category: "04-API-Reference/Admin"
fetched_at: "2026-11-28T06:36:06Z"
tags: ["api", "claude-code"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

1.  [API reference](../Endpoints/http.md)
2.  [Beta](../Endpoints/platform-claude-com-http-beta.md)
3.  [Organization](platform-claude-com-http-beta-organization.md)

# Claude Code

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

#### Claude CodeManaged Settings[Configuration](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/configuration)

##### [Get Claude Code Managed Settings Configuration](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/configuration/retrieve)

GET/v1/organizations/claude_code/managed_settings/configuration

Requires `anthropic-beta: ``ce-claude-code-managed-settings-2026-10-06`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Retrieve the organization's Claude Code managed settings mode and RBAC Group order.

##### [Update Claude Code Managed Settings Configuration](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/configuration/update)

POST/v1/organizations/claude_code/managed_settings/configuration

Requires `anthropic-beta: ``ce-claude-code-managed-settings-2026-10-06`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Change the organization's Claude Code managed settings mode, the RBAC Group order, or both, in one atomic write.

#### Claude CodeManaged Settings[RBAC Groups](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/rbac_groups)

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

#### Claude CodeManaged Settings[RBAC Group Default](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/rbac_group_default)

##### [Get RBAC Group Default Claude Code Managed Settings](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/rbac_group_default/retrieve)

GET/v1/organizations/claude_code/managed_settings/rbac_group_default

Requires `anthropic-beta: ``ce-claude-code-managed-settings-2026-10-06`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Retrieve the default Claude Code managed settings, which members who belong to no RBAC Group in `rbac_group_order` receive in `rbac_groups` mode.

##### [Update RBAC Group Default Claude Code Managed Settings](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/rbac_group_default/update)

POST/v1/organizations/claude_code/managed_settings/rbac_group_default

Requires `anthropic-beta: ``ce-claude-code-managed-settings-2026-10-06`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Set or replace the default Claude Code managed settings, or clear them with `null`.
