---
title: "Remove Plugin Installation Setting - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/organization/plugins/installation_settings/remove"
category: "04-API-Reference/Endpoints"
fetched_at: "2026-12-15T06:24:35Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL



A beta version of this method exists and may have additional functionality. [View the beta version](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/installation_settings/remove).

1.  [API reference](http.md)
2.  [Organization](https://platform.claude.com/docs/en/api/http/organization)
3.  [Plugins](https://platform.claude.com/docs/en/api/http/organization/plugins)
4.  [Installation Settings](https://platform.claude.com/docs/en/api/http/organization/plugins/installation_settings)

# Remove Plugin Installation Setting

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

DELETE/v1/organizations/plugins/{plugin_id}/installation_settings/{target}

Remove an organization-owned Plugin's own installation setting for the whole organization or for one RBAC Group.

Removing the `organization` target returns the Plugin to its marketplace's default installation setting and leaves the groups' settings in place. Removing a group's setting makes the group's members fall back to the Plugin's organization-wide setting or to the settings of their other groups.

A target that holds no setting of its own returns 404 (a Plugin that already inherits its marketplace's default holds no `organization` setting), and so does a member-owned Plugin.

A removal counts as one of the Plugin's installation-setting writes: send all of those writes one at a time. If several arrive for the same Plugin at the same time, the server handles them one after another and can answer some of them with `503` and `x-should-retry: true` instead of applying them; wait a second or two and send the removal again. A `404` on the repeat means the setting is already gone.

**Accepted credentials:** an Admin API key with the `write:plugins` scope.

The `anthropic-beta: ce-plugins-2026-09-01` header is accepted but not required. A request without it must send `anthropic-version`. The Plugins API is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

##### Path parameters

plugin_id: string



ID of the Plugin (prefixed `plugin_`).

target: string



The target whose own setting is removed: the literal `organization` for the Plugin's organization-wide setting, or an RBAC Group's ID (prefixed `rbac_group_`) for that group's own setting. Removing the `organization` setting returns the Plugin to its marketplace's default.

##### Headers



"anthropic-version": optional string



The version of the Claude API you want to use.

Read more about versioning and our version history [here](versioning.md).

##### Returns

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

##### Errors

Any method can also return the general [HTTP errors](errors.md).

Each code below is the value of `error.details.error_code` in the response body.



HTTP status 403error_code: "sandbox_egress_restricted"



The request came from a Claude sandbox with restricted network access, which is not allowed to make this request. Send it from outside the sandbox, or from a sandbox with unrestricted network access.

Remove Plugin Installation Setting

cURL



```python
curl https://api.anthropic.com/v1/organizations/plugins/$PLUGIN_ID/installation_settings/$TARGET \
    -X DELETE \
    -H 'anthropic-version: 2026-10-21' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

Response 200







```python
{
  "plugin_id": "plugin_01JyHfbRkZvD1gW7oTqXc3Ne",
  "target": {
    "type": "organization"
  },
  "type": "plugin_installation_setting_deleted"
}
```

##### Response examples

Response 200







```python
{
  "plugin_id": "plugin_01JyHfbRkZvD1gW7oTqXc3Ne",
  "target": {
    "type": "organization"
  },
  "type": "plugin_installation_setting_deleted"
