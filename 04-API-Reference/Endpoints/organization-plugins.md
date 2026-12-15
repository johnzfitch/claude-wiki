---
title: "Plugins - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/organization/plugins"
category: "04-API-Reference/Endpoints"
fetched_at: "2026-12-15T06:24:50Z"
tags: ["api", "plugins"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL



A beta version of this API exists and may have additional functionality. [View the beta version](https://platform.claude.com/docs/en/api/http/beta/organization/plugins).

1.  [API reference](http.md)
2.  [Organization](https://platform.claude.com/docs/en/api/http/organization)

# Plugins

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

##### [Create Plugin](https://platform.claude.com/docs/en/api/http/organization/plugins/create)

POST/v1/organizations/plugins

Create an organization-owned Plugin and its first version by uploading the version's files.

##### [Get Plugin](https://platform.claude.com/docs/en/api/http/organization/plugins/retrieve)

GET/v1/organizations/plugins/{plugin_id}

Retrieve a Plugin by ID.

##### [Update Plugin](https://platform.claude.com/docs/en/api/http/organization/plugins/update)

POST/v1/organizations/plugins/{plugin_id}

Change which stored version of an organization-owned Plugin is served to members, for example to roll back to an earlier one. This pins the served version: later uploads through this API are stored but no longer change what is served, and pinning cannot currently be undone, here or in claude.ai.

##### [List Plugins](https://platform.claude.com/docs/en/api/http/organization/plugins/list)

GET/v1/organizations/plugins

List the Plugins created under the organization, newest first: those in the organization's own plugin marketplaces and those in members' personal plugin marketplaces.

##### [Delete Plugin](https://platform.claude.com/docs/en/api/http/organization/plugins/delete)

DELETE/v1/organizations/plugins/{plugin_id}

Permanently delete a Plugin and every version it holds, exactly as when an administrator deletes it in claude.ai. The Plugin may belong to the organization or to a member, including a member who has since left the organization. Do not delete a Plugin only because your pipeline did not create it: a member or an administrator might have added it in claude.ai.

##### Models



DeletedPlugin object{ type: "plugin_deleted", id, plugin_id }





type: "plugin_deleted"



Always `plugin_deleted`.

defaultplugin_deleted

plugin_id: string



The deleted Plugin's ID.



id: string⁠Deprecated



The deleted Plugin's ID.

Use `plugin_id` instead; `id` always has the same value.



Plugin object{ type: "plugin", id, components, 16 more }





PluginActor = [PluginUserActor](https://platform.claude.com/docs/en/api/http/organization/plugins#plugin_user_actor) or [PluginAPIActor](https://platform.claude.com/docs/en/api/http/organization/plugins#plugin_api_actor)



One of the following:



PluginUserActor object{ type: "user_actor", email_address, user_id }





type: "user_actor"



A member of the organization.

defaultuser_actor

email_address: string or null



The member's email address; may be null, for example when they are no longer a member of the organization.

user_id: string



The member's User ID.



PluginAPIActor object{ type: "api_actor", api_key_id }





type: "api_actor"



An Admin API key, in the same form the Compliance API activity feed uses for it.

defaultapi_actor

api_key_id: string



The key's ID.



PluginAPIActor object{ type: "api_actor", api_key_id }





type: "api_actor"



An Admin API key, in the same form the Compliance API activity feed uses for it.

defaultapi_actor

api_key_id: string



The key's ID.



PluginComponent object{ type, description, name }





type: "agent" or "cli" or "command" or 3 more



The kind of component.

One of the following:

"agent"



"cli"



"command"



"hook"



"mcp_server"



"skill"



description: string or null



What the component declares about itself; always null for MCP servers, hooks, and CLIs.

name: string



The component's name: a skill's, command's or agent's name, an MCP server's key in the manifest, the event a hook runs on, or a CLI's executable.



PluginContentScan object{ assessment, reason, status }





PluginInstallationPreference = "auto_install" or "available" or "not_available" or "required"



One of the following:

"auto_install"



"available"



"not_available"



"required"





PluginInstallationTarget = [PluginTargetOrganization](https://platform.claude.com/docs/en/api/http/organization/plugins#plugin_target_organization) or [PluginTargetRBACGroup](https://platform.claude.com/docs/en/api/http/organization/plugins#plugin_target_rbac_group)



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

PluginNameTakenErrorDetails object{ error_code, plugin_id }



error_code: "plugin_name_taken"



plugin_id: optional string or null





PluginOwner = [PluginOwnerOrganization](https://platform.claude.com/docs/en/api/http/organization/plugins#plugin_owner_organization) or [PluginOwnerUser](https://platform.claude.com/docs/en/api/http/organization/plugins#plugin_owner_user)



One of the following:



PluginOwnerOrganization object{ type: "organization" }





type: "organization"



The Plugin lives in a plugin marketplace the organization owns.

defaultorganization



PluginOwnerUser object{ type: "user", user_id }





type: "user"



The Plugin lives in one member's personal plugin marketplace.

defaultuser

user_id: string



The member's User ID.



PluginOwnerOrganization object{ type: "organization" }





type: "organization"



The Plugin lives in a plugin marketplace the organization owns.

defaultorganization



PluginOwnerType = "organization" or "user"



One of the following:

"organization"



"user"





PluginOwnerUser object{ type: "user", user_id }





type: "user"



The Plugin lives in one member's personal plugin marketplace.

defaultuser

user_id: string



The member's User ID.



PluginReach = "contained" or "privileged" or "remote"



One of the following:

"contained"



"privileged"



"remote"





PluginShareTarget = [PluginTargetOrganization](https://platform.claude.com/docs/en/api/http/organization/plugins#plugin_target_organization) or [PluginTargetRBACGroup](https://platform.claude.com/docs/en/api/http/organization/plugins#plugin_target_rbac_group) or [PluginTargetOrganizationMember](https://platform.claude.com/docs/en/api/http/organization/plugins#plugin_target_organization_member)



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

PluginTargetOrganizationMember object{ type: "organization_member", user_id }





type: "organization_member"



One member of the organization.

defaultorganization_member

user_id: string



The member's User ID.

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

PluginUserActor object{ type: "user_actor", email_address, user_id }





type: "user_actor"



A member of the organization.

defaultuser_actor

email_address: string or null



The member's email address; may be null, for example when they are no longer a member of the organization.

user_id: string



The member's User ID.



RegistrationPendingErrorDetails object{ error_code, plugin_id, plugin_version_id }



error_code: "registration_pending"



plugin_id: string



plugin_version_id: string





ScanFailedErrorDetails object{ error_code, plugin_version_id }



error_code: "scan_failed"



plugin_version_id: string





ScanPendingErrorDetails object{ error_code, plugin_version_id }



error_code: "scan_pending"



plugin_version_id: string



##### Errors



HTTP status 400error_code: "scan_failed"



The version in `plugin_version_id` did not pass its content scan, so it cannot be served.



details: [ScanFailedErrorDetails](https://platform.claude.com/docs/en/api/http/organization/plugins#scan_failed_error_details) { error_code, plugin_version_id }



error_code: "scan_failed"



plugin_version_id: string





HTTP status 409error_code: "plugin_name_taken"



The marketplace already holds this name. `plugin_id` is the Plugin that holds it, and can be absent.



details: [PluginNameTakenErrorDetails](https://platform.claude.com/docs/en/api/http/organization/plugins#plugin_name_taken_error_details) { error_code, plugin_id }



error_code: "plugin_name_taken"



plugin_id: optional string or null





HTTP status 409error_code: "scan_pending"



The content scan of the version in `plugin_version_id` is still running. Retry once the scan finishes.



details: [ScanPendingErrorDetails](https://platform.claude.com/docs/en/api/http/organization/plugins#scan_pending_error_details) { error_code, plugin_version_id }



error_code: "scan_pending"



plugin_version_id: string





HTTP status 503error_code: "registration_pending"



The Plugin version was stored but is not yet usable in claude.ai. `plugin_id` and `plugin_version_id` identify what was stored.



details: [RegistrationPendingErrorDetails](https://platform.claude.com/docs/en/api/http/organization/plugins#registration_pending_error_details) { error_code, plugin_id, plugin_version_id }



error_code: "registration_pending"



plugin_id: string



plugin_version_id: string



#### Plugins[Versions](https://platform.claude.com/docs/en/api/http/organization/plugins/versions)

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

#### Plugins[Installation Settings](https://platform.claude.com/docs/en/api/http/organization/plugins/installation_settings)

##### [List Plugin Installation Settings](https://platform.claude.com/docs/en/api/http/organization/plugins/installation_settings/list)

GET/v1/organizations/plugins/{plugin_id}/installation_settings

List an organization-owned Plugin's installation settings, which say which members it is for, most recently created first.

##### [Set Plugin Installation Setting](https://platform.claude.com/docs/en/api/http/organization/plugins/installation_settings/update)

POST/v1/organizations/plugins/{plugin_id}/installation_settings/{target}

Set or change an organization-owned Plugin's installation setting for the whole organization or for one RBAC Group.

##### [Remove Plugin Installation Setting](https://platform.claude.com/docs/en/api/http/organization/plugins/installation_settings/remove)

DELETE/v1/organizations/plugins/{plugin_id}/installation_settings/{target}

Remove an organization-owned Plugin's own installation setting for the whole organization or for one RBAC Group.

#### Plugins[Shares](https://platform.claude.com/docs/en/api/http/organization/plugins/shares)

##### [List Plugin Shares](https://platform.claude.com/docs/en/api/http/organization/plugins/shares/list)

GET/v1/organizations/plugins/{plugin_id}/shares

List the shares the owner of a member-owned Plugin has given — to every member of the organization, to an RBAC Group, or to one member — most recently granted first.
