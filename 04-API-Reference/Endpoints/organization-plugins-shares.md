---
title: "Shares - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/organization/plugins/shares"
category: "04-API-Reference/Endpoints"
fetched_at: "2026-12-15T06:24:36Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL



A beta version of this API exists and may have additional functionality. [View the beta version](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/shares).

1.  [API reference](http.md)
2.  [Organization](https://platform.claude.com/docs/en/api/http/organization)
3.  [Plugins](https://platform.claude.com/docs/en/api/http/organization/plugins)

# Shares

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

##### [List Plugin Shares](https://platform.claude.com/docs/en/api/http/organization/plugins/shares/list)

GET/v1/organizations/plugins/{plugin_id}/shares

List the shares the owner of a member-owned Plugin has given — to every member of the organization, to an RBAC Group, or to one member — most recently granted first.

##### Models



PluginShare object{ type: "plugin_share", granted_at, plugin_id, target }



One share the owner of a member-owned Plugin has given. Shares are read-only in this API and have no ID of their own. The Plugin's `owner` is the member who gave the share.
