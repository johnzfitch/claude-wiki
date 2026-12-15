---
title: "Versions - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/organization/plugins/versions"
category: "04-API-Reference/Endpoints"
fetched_at: "2026-12-15T06:24:53Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL



A beta version of this API exists and may have additional functionality. [View the beta version](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/versions).

1.  [API reference](http.md)
2.  [Organization](https://platform.claude.com/docs/en/api/http/organization)
3.  [Plugins](https://platform.claude.com/docs/en/api/http/organization/plugins)

# Versions

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

##### [Create Plugin Version](https://platform.claude.com/docs/en/api/http/organization/plugins/versions/create)

POST/v1/organizations/plugins/{plugin_id}/versions

Add a version to an organization-owned Plugin by uploading the new version's files; it becomes the version served to members unless the Plugin's served version has been pinned.

##### [List Plugin Versions](https://platform.claude.com/docs/en/api/http/organization/plugins/versions/list)

GET/v1/organizations/plugins/{plugin_id}/versions

List a Plugin's versions, newest first.

##### [Get Plugin Version](https://platform.claude.com/docs/en/api/http/organization/plugins/versions/retrieve)

GET/v1/organizations/plugins/{plugin_id}/versions/{version}

Retrieve one version of a Plugin by its ID, or the Plugin's newest version.

##### [Download Plugin Version Archive](https://platform.claude.com/docs/en/api/http/organization/plugins/versions/download)

GET/v1/organizations/plugins/{plugin_id}/versions/{version}/content

Download one version's `.zip` archive, exactly as stored. Downloads of Plugins from members' personal plugin marketplaces can be recorded on the Compliance API activity feed.

##### Models



PluginVersion object{ type: "plugin_version", id, components, 9 more }
