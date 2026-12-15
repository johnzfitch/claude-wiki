---
title: "List Plugins - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/organization/plugins/list"
category: "04-API-Reference/Endpoints"
fetched_at: "2026-12-15T06:24:47Z"
tags: ["api", "plugins"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL



A beta version of this method exists and may have additional functionality. [View the beta version](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/list).

1.  [API reference](http.md)
2.  [Organization](https://platform.claude.com/docs/en/api/http/organization)
3.  [Plugins](https://platform.claude.com/docs/en/api/http/organization/plugins)

# List Plugins

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

GET/v1/organizations/plugins

List the Plugins created under the organization, newest first: those in the organization's own plugin marketplaces and those in members' personal plugin marketplaces.

Plugins in members' personal marketplaces are listed with the same detail as the organization's own, and their files can be downloaded through the version archive endpoint. Those downloads can be recorded on the Compliance API activity feed; the version archive endpoint says when.

**Accepted credentials:** an Admin API key with the `read:plugins` or `read:org_audit` scope, or a Compliance Access Key with the `read:compliance_org_data` scope.

The `anthropic-beta: ce-plugins-2026-09-01` header is accepted but not required. A request without it must send `anthropic-version`. The Plugins API is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

##### Query parameters



"created_at\[gt\]": optional string



RFC 3339 timestamp bound; combine \[gte\], \[gt\], \[lte\], \[lt\].

formatdate-time



"created_at\[gte\]": optional string



RFC 3339 timestamp bound; combine \[gte\], \[gt\], \[lte\], \[lt\].

formatdate-time



"created_at\[lt\]": optional string



RFC 3339 timestamp bound; combine \[gte\], \[gt\], \[lte\], \[lt\].

formatdate-time



"created_at\[lte\]": optional string



RFC 3339 timestamp bound; combine \[gte\], \[gt\], \[lte\], \[lt\].

formatdate-time



limit: optional number



Number of items to return per page.

Defaults to `20`. Ranges from `1` to `100`.

default20

minimum1

maximum100

marketplace_id: optional string



Only Plugins in this plugin marketplace (prefixed `marketplace_`).

organization_id: optional string



For a `read:org_audit` or `read:compliance_org_data` key created for all of a parent organization's linked organizations: a child organization of that parent to read instead of the organization the key was created in, given as the organization's UUID or its `org_`-prefixed ID. A value that is neither returns a 400; an organization that is not a child of the key's parent, or where the Plugins API is not available, returns a 404. Any other key may pass only its own organization's ID here; another organization returns a 404. A key with no organization of its own must always pass `organization_id`.



owner_type: optional [PluginOwnerType](https://platform.claude.com/docs/en/api/http/organization/plugins#plugin_owner_type)



`organization` for Plugins in the organization's plugin marketplaces, `user` for Plugins in members' personal plugin marketplaces.

One of the following:

"organization"



"user"



owner_user_id: optional string



Only Plugins in this member's personal plugin marketplaces (prefixed `user_`); a removed member's ID is accepted.



page: optional string



Optionally set to the `next_page` token from the previous response.

maxLength2048

##### Headers



"anthropic-version": optional string



The version of the Claude API you want to use.

Read more about versioning and our version history [here](versioning.md).

##### Returns



data: array of [Plugin](https://platform.claude.com/docs/en/api/http/organization/plugins#plugin) { type: "plugin", id, components, 16 more }





type: "plugin"



Always `plugin`.

defaultplugin

id: string



The Plugin's ID.



components: array of [PluginComponent](https://platform.claude.com/docs/en/api/http/organization/plugins#plugin_component) { type, description, name } or null



What the served version contains; null when not enumerated.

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

content_scan: [PluginContentScan](https://platform.claude.com/docs/en/api/http/organization/plugins#plugin_content_scan) { assessment, reason, status } or null



The served version's content scan; null when it has not been scanned.



created_at: string



RFC 3339.

formatdate-time



created_by: [PluginActor](https://platform.claude.com/docs/en/api/http/organization/plugins#plugin_actor) or null



Who created the Plugin; null when no creator is recorded.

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

description: string or null



The served version's description.

display_name: string or null



The served version's display name.

latest_version_id: string



The newest version.

manifest_version: string or null



The served version's manifest `version`, normalized for display, or `null` (the Plugin Version's `manifest_version` says how and when).

marketplace_id: string



The ID of the plugin marketplace the Plugin lives in.

name: string



Lowercase identifier, unique within its plugin marketplace. Fixed for an organization-owned Plugin's lifetime; a member-owned Plugin's changes when its owner renames it in claude.ai, while its `id` stays the same.



organization_installation_preference: [PluginInstallationPreference](https://platform.claude.com/docs/en/api/http/organization/plugins#plugin_installation_preference) or null



Organization-owned Plugin: the organization-wide installation setting every member gets unless an RBAC Group they belong to holds its own — the Plugin's own setting, or its plugin marketplace's default. Null for a member-owned Plugin, which has shares instead. One of `required`, `auto_install`, `available`, `not_available`; a value this API does not yet name is returned as stored.

One of the following:

"auto_install"



"available"



"not_available"



"required"



organization_installation_preference_inherited: boolean or null



Organization-owned Plugin: true while it has no organization-wide setting of its own and `organization_installation_preference` is its plugin marketplace's default. Null for a member-owned Plugin.



owner: [PluginOwner](https://platform.claude.com/docs/en/api/http/organization/plugins#plugin_owner)



Who owns the Plugin: the organization, or the member whose personal plugin marketplace it lives in.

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

reach: [PluginReach](https://platform.claude.com/docs/en/api/http/organization/plugins#plugin_reach) or null



How far the served version reaches, or `null` if it is not classified.

`remote` means it declares an MCP server or a CLI, or something that counts as one. `privileged` means it is not `remote`, but declares a hook (of any type, even one that posts to a URL), monitor, language server, Claude Code workflow (any file in a `workflows/` folder at its root counts as one), or settings, or has a skill, command, or other Markdown file whose frontmatter pre-approves tools (`allowed-tools` with any value other than an empty one or one that names only `AskUserQuestion`, `TodoWrite`, and `ToolSearch`). It is also `privileged` if it is not `remote` and the text of any of its skills or commands contains a shell command marked with `!`, because Claude Code can run such a command when it loads that text. The same is true of text that could become such a command when an argument or a plugin option is filled in. Text in other Markdown files can count too, for example in any file named `SKILL.md`, or in every Markdown file if the server cannot tell which ones Claude Code would load. Otherwise it is `contained`.

If the frontmatter or text of a skill, command, or other Markdown file that could change the value could not be read, or was past a size limit, the version is `null` or `privileged` (or `remote`, if something else it declares makes it `remote`), not `contained`. The value is normally worked out when a version is stored, under the rules of that time, so an older version can be `null`, `contained` where the same files stored today would be `privileged`, `remote`, or `null`, or `privileged` where they would be `contained` or `remote`.

One of the following:

"contained"



"privileged"



"remote"



served_version_id: string



The version claude.ai serves to members.

served_version_pinned: boolean



True once the served version has been pinned, through Update Plugin or in claude.ai. While false, a new version normally becomes the served version when it is stored. While the newest version is not the served version, as when a version saved in claude.ai is waiting for its content scan, `served_version_id` differs from `latest_version_id`.



updated_at: string



RFC 3339. Moves on a served-version change (including pinning an unpinned Plugin to the version it already serves) and, normally, on a new version. A version saved in claude.ai that waits for its content scan moves it when it becomes the served version, and not necessarily when it is stored. A change to the Plugin's installation settings or shares does not move it.

formatdate-time

next_page: string or null



Token to provide in as `page` in the subsequent request to retrieve the next page of data. A page may hold fewer than `limit` Plugins, even none, while this is set; keep following it until it is null.

List Plugins

cURL



```python
curl https://api.anthropic.com/v1/organizations/plugins \
    -H 'anthropic-version: 2026-10-21' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

Response 200







```python
{
  "data": [
    {
      "id": "plugin_01JyHfbRkZvD1gW7oTqXc3Ne",
      "components": [
        {
          "description": "description",
          "name": "review-pr",
          "type": "skill"
        }
      ],
      "content_scan": {
        "assessment": "warn",
        "reason": "credential_exposure",
        "status": "completed"
      },
      "created_at": "2026-03-14T09:26:53.589793Z",
      "created_by": {
        "email_address": "user@example.com",
        "type": "user_actor",
        "user_id": "user_01WxYzAbCdEfGhJkMnPqRsTu"
      },
      "description": "Reviews pull requests against your team's conventions.",
      "display_name": "Code Review Helper",
      "latest_version_id": "pluginver_01KaZmQpRsTuVwXyZ2b4c6d8",
      "manifest_version": "1.2.0",
      "marketplace_id": "marketplace_01HxQ3v9KpZ2mTn8RwLc4Ys7",
      "name": "code-review-helper",
      "organization_installation_preference": "auto_install",
      "organization_installation_preference_inherited": true,
      "owner": {
        "type": "organization"
      },
      "reach": "contained",
      "served_version_id": "pluginver_01K9wPcHd4Rm2Tx8Vq6Ln3Sb",
      "served_version_pinned": true,
      "type": "plugin",
      "updated_at": "2026-03-14T09:26:53.589793Z"
    }
  ],
  "next_page": "page_MjAyNi0wOS0xNlQxNDowNTowOVo"
}
```

##### Response examples

Response 200







```python
{
  "data": [
    {
      "id": "plugin_01JyHfbRkZvD1gW7oTqXc3Ne",
      "components": [
        {
          "description": "description",
          "name": "review-pr",
          "type": "skill"
        }
      ],
      "content_scan": {
        "assessment": "warn",
        "reason": "credential_exposure",
        "status": "completed"
      },
      "created_at": "2026-03-14T09:26:53.589793Z",
      "created_by": {
        "email_address": "user@example.com",
        "type": "user_actor",
        "user_id": "user_01WxYzAbCdEfGhJkMnPqRsTu"
      },
      "description": "Reviews pull requests against your team's conventions.",
      "display_name": "Code Review Helper",
      "latest_version_id": "pluginver_01KaZmQpRsTuVwXyZ2b4c6d8",
      "manifest_version": "1.2.0",
      "marketplace_id": "marketplace_01HxQ3v9KpZ2mTn8RwLc4Ys7",
      "name": "code-review-helper",
      "organization_installation_preference": "auto_install",
      "organization_installation_preference_inherited": true,
      "owner": {
        "type": "organization"
      },
      "reach": "contained",
      "served_version_id": "pluginver_01K9wPcHd4Rm2Tx8Vq6Ln3Sb",
      "served_version_pinned": true,
      "type": "plugin",
      "updated_at": "2026-03-14T09:26:53.589793Z"
    }
  ],
  "next_page": "page_MjAyNi0wOS0xNlQxNDowNTowOVo"
