---
title: "List Plugin Installation Settings - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/organization/plugins/installation_settings/list"
category: "04-API-Reference/Endpoints"
fetched_at: "2026-12-15T06:24:51Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL



A beta version of this method exists and may have additional functionality. [View the beta version](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/installation_settings/list).

1.  [API reference](http.md)
2.  [Organization](https://platform.claude.com/docs/en/api/http/organization)
3.  [Plugins](https://platform.claude.com/docs/en/api/http/organization/plugins)
4.  [Installation Settings](https://platform.claude.com/docs/en/api/http/organization/plugins/installation_settings)

# List Plugin Installation Settings

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

GET/v1/organizations/plugins/{plugin_id}/installation_settings

List an organization-owned Plugin's installation settings, which say which members it is for, most recently created first.

The list holds the Plugin's own organization-wide setting (absent while the Plugin inherits its marketplace's default) and each RBAC Group's own setting. A member-owned Plugin has shares instead, so this path returns 404 for one.

**Accepted credentials:** an Admin API key with the `read:plugins` or `read:org_audit` scope, or a Compliance Access Key with the `read:compliance_org_data` scope.

The `anthropic-beta: ce-plugins-2026-09-01` header is accepted but not required. A request without it must send `anthropic-version`. The Plugins API is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

##### Path parameters

plugin_id: string



ID of the Plugin (prefixed `plugin_`).

##### Query parameters



limit: optional number



Number of items to return per page.

Defaults to `20`. Ranges from `1` to `100`.

default20

minimum1

maximum100

organization_id: optional string



For a `read:org_audit` or `read:compliance_org_data` key created for all of a parent organization's linked organizations: a child organization of that parent to read instead of the organization the key was created in, given as the organization's UUID or its `org_`-prefixed ID. A value that is neither returns a 400; an organization that is not a child of the key's parent, or where the Plugins API is not available, returns a 404. Any other key may pass only its own organization's ID here; another organization returns a 404. A key with no organization of its own must always pass `organization_id`.



page: optional string



Optionally set to the `next_page` token from the previous response.

maxLength2048



target_type: optional "organization" or "rbac_group"



Only settings for this kind of target: `organization` (the organization-wide setting) or `rbac_group` (an RBAC Group's).

One of the following:

"organization"



"rbac_group"



##### Headers



"anthropic-version": optional string



The version of the Claude API you want to use.

Read more about versioning and our version history [here](versioning.md).

##### Returns



data: array of [PluginInstallationSetting](https://platform.claude.com/docs/en/api/http/organization/plugins/installation_settings#plugin_installation_setting) { type: "plugin_installation_setting", created_at, installation_preference, 3 more }





type: "plugin_installation_setting"



Always `plugin_installation_setting`.

defaultplugin_installation_setting



created_at: string



When the target was first given a setting for this Plugin.

formatdate-time



installation_preference: [PluginInstallationPreference](https://platform.claude.com/docs/en/api/http/organization/plugins#plugin_installation_preference)



The setting the target holds for this Plugin. One of `required`, `auto_install`, `available`, `not_available`; a value this API does not yet name is returned as stored.

One of the following:

"auto_install"



"available"



"not_available"



"required"



plugin_id: string



The Plugin's ID.



target: [PluginInstallationTarget](https://platform.claude.com/docs/en/api/http/organization/plugins#plugin_installation_target)



Whose setting this is: `organization` (the Plugin's own organization-wide setting) or `rbac_group` (one RBAC Group's own setting).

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

updated_at: string



When its setting last changed.

formatdate-time

next_page: string or null



Token to provide in as `page` in the subsequent request to retrieve the next page of data.

List Plugin Installation Settings

cURL



```python
curl https://api.anthropic.com/v1/organizations/plugins/$PLUGIN_ID/installation_settings \
    -H 'anthropic-version: 2026-10-21' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

Response 200







```python
{
  "data": [
    {
      "created_at": "2026-03-14T09:26:53.589793Z",
      "installation_preference": "auto_install",
      "plugin_id": "plugin_01JyHfbRkZvD1gW7oTqXc3Ne",
      "target": {
        "type": "organization"
      },
      "type": "plugin_installation_setting",
      "updated_at": "2026-03-14T09:26:53.589793Z"
    }
  ],
  "next_page": "page_MjAyNi0wOS0xNlQxNDowNTowOVo"
}
```

##### Response examples

Response 200







```python
{
  "data": [
    {
      "created_at": "2026-03-14T09:26:53.589793Z",
      "installation_preference": "auto_install",
      "plugin_id": "plugin_01JyHfbRkZvD1gW7oTqXc3Ne",
      "target": {
        "type": "organization"
      },
      "type": "plugin_installation_setting",
      "updated_at": "2026-03-14T09:26:53.589793Z"
    }
  ],
  "next_page": "page_MjAyNi0wOS0xNlQxNDowNTowOVo"
