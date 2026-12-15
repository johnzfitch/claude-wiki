---
title: "Installation Settings - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/organization/plugins/installation_settings"
category: "04-API-Reference/Endpoints"
fetched_at: "2026-12-15T06:24:46Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL



A beta version of this API exists and may have additional functionality. [View the beta version](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/installation_settings).

1.  [API reference](http.md)
2.  [Organization](https://platform.claude.com/docs/en/api/http/organization)
3.  [Plugins](https://platform.claude.com/docs/en/api/http/organization/plugins)

# Installation Settings

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

##### [List Plugin Installation Settings](https://platform.claude.com/docs/en/api/http/organization/plugins/installation_settings/list)

GET/v1/organizations/plugins/{plugin_id}/installation_settings

List an organization-owned Plugin's installation settings, which say which members it is for, most recently created first.

##### [Set Plugin Installation Setting](https://platform.claude.com/docs/en/api/http/organization/plugins/installation_settings/update)

POST/v1/organizations/plugins/{plugin_id}/installation_settings/{target}

Set or change an organization-owned Plugin's installation setting for the whole organization or for one RBAC Group.

##### [Remove Plugin Installation Setting](https://platform.claude.com/docs/en/api/http/organization/plugins/installation_settings/remove)

DELETE/v1/organizations/plugins/{plugin_id}/installation_settings/{target}

Remove an organization-owned Plugin's own installation setting for the whole organization or for one RBAC Group.

##### Models



DeletedPluginInstallationSetting object{ type: "plugin_installation_setting_deleted", plugin_id, target }



Confirmation that one target's installation setting was removed, naming the Plugin and the target in place of an ID.



type: "plugin_installation_setting_deleted"



Always `plugin_installation_setting_deleted`.

defaultplugin_installation_setting_deleted

plugin_id: string



The Plugin's ID.



target: [PluginInstallationTarget](https://platform.claude.com/docs/en/api/http/organization/plugins#plugin_installation_target)



Whose setting was removed.

One of the following:



PluginTargetOrganization object{ type: "organization" }





type: "organization"



Every member of the organization.

defaultorganization



PluginTargetRBACGroup object{ type: "rbac_group", rbac_group_id }





type: "rbac_group"



An RBAC Group.

defaultrbac_group

rbac_group_id: string



The RBAC Group's ID.



PluginInstallationSetting object{ type: "plugin_installation_setting", created_at, installation_preference, 3 more }



The installation setting an organization-owned Plugin holds for one target. It has no ID of its own: it is addressed by the Plugin's ID and the target.
