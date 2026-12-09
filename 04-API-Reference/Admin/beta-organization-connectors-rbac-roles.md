---
title: "RBAC Roles - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/beta/organization/connectors/rbac_roles"
category: "04-API-Reference/Admin"
fetched_at: "2026-12-09T06:22:57Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

1.  [API reference](../Endpoints/http.md)
2.  [Beta](../Endpoints/platform-claude-com-http-beta.md)
3.  [Organization](platform-claude-com-http-beta-organization.md)
4.  [Connectors](https://platform.claude.com/docs/en/api/http/beta/organization/connectors)

# RBAC Roles

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

##### [List Connector RBAC Roles](https://platform.claude.com/docs/en/api/http/beta/organization/connectors/rbac_roles/list)

GET/v1/organizations/connectors/{connector_id}/rbac_roles

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

List what each of the organization's RBAC Roles grants for one Connector.

##### Models



BetaConnectorRBACRole object{ type: "connector_rbac_role", connector_id, granted_via, 2 more }



One of the organization's RBAC Roles paired with what it grants for the connector. RBAC Roles limit only members whose organization role is `managed`, who can use the connector when any RBAC Role they hold grants it, and the connector's `enabled` switch and `tool_policies` still apply.
