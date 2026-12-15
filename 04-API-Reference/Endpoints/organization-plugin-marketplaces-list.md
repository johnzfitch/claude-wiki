---
title: "List Plugin Marketplaces - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/organization/plugin_marketplaces/list"
category: "04-API-Reference/Endpoints"
fetched_at: "2026-12-15T06:24:45Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL



A beta version of this method exists and may have additional functionality. [View the beta version](https://platform.claude.com/docs/en/api/http/beta/organization/plugin_marketplaces/list).

1.  [API reference](http.md)
2.  [Organization](https://platform.claude.com/docs/en/api/http/organization)
3.  [Plugin Marketplaces](https://platform.claude.com/docs/en/api/http/organization/plugin_marketplaces)

# List Plugin Marketplaces

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

GET/v1/organizations/plugin_marketplaces

List the plugin marketplaces Plugins live in, newest first: the organization's own and its members' personal ones.

Plugin marketplaces are created, connected to a repository and deleted in claude.ai, not through this API. The organization's library marketplace, the organization-owned `manual` marketplace that uploads go to when no marketplace is named, is created the first time something is put in it and is listed from then on.

**Accepted credentials:** an Admin API key with the `read:plugins` or `read:org_audit` scope, or a Compliance Access Key with the `read:compliance_org_data` scope.

The `anthropic-beta: ce-plugins-2026-09-01` header is accepted but not required. A request without it must send `anthropic-version`. The Plugins API is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

##### Query parameters



limit: optional number



Number of items to return per page.

Defaults to `20`. Ranges from `1` to `1000`.

default20

minimum1

maximum1000

organization_id: optional string



For a `read:org_audit` or `read:compliance_org_data` key created for all of a parent organization's linked organizations: a child organization of that parent to read instead of the organization the key was created in, given as the organization's UUID or its `org_`-prefixed ID. A value that is neither returns a 400; an organization that is not a child of the key's parent, or where the Plugins API is not available, returns a 404. Any other key may pass only its own organization's ID here; another organization returns a 404. A key with no organization of its own must always pass `organization_id`.



owner_type: optional [PluginOwnerType](https://platform.claude.com/docs/en/api/http/organization/plugins#plugin_owner_type)



`organization` for the organization's plugin marketplaces, `user` for members' personal plugin marketplaces.

One of the following:

"organization"



"user"





page: optional string



Optionally set to the `next_page` token from the previous response.

maxLength2048



source: optional [PluginMarketplaceSource](https://platform.claude.com/docs/en/api/http/organization/plugin_marketplaces#plugin_marketplace_source)



Only plugin marketplaces with this `source`: `manual` for those whose Plugins are uploaded; `github`, `gitlab` or `public_git` for those synchronized from a Git repository. `directory` (Anthropic's catalog) is never listed here.

One of the following:

"directory"



"github"



"gitlab"



"manual"



"public_git"



##### Headers



"anthropic-version": optional string



The version of the Claude API you want to use.

Read more about versioning and our version history [here](versioning.md).

##### Returns



data: array of [PluginMarketplace](https://platform.claude.com/docs/en/api/http/organization/plugin_marketplaces#plugin_marketplace) { type: "plugin_marketplace", id, created_at, 7 more }





type: "plugin_marketplace"



Always `plugin_marketplace`.

defaultplugin_marketplace

id: string



The plugin marketplace's ID, prefixed `marketplace_`.



created_at: string



RFC 3339.

formatdate-time



default_installation_preference: [PluginInstallationPreference](https://platform.claude.com/docs/en/api/http/organization/plugins#plugin_installation_preference) or null



Organization plugin marketplace: the organization-wide setting every Plugin in it with no setting of its own gets. Null for a member's personal plugin marketplace. One of `required`, `auto_install`, `available`, `not_available`; a value this API does not yet name is returned as stored.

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

last_sync_ended_at: string or null



RFC 3339. When the most recent synchronization attempt to finish did so, whatever its outcome; for a repository plugin marketplace no synchronization has run on yet, when it was created. Null for a plugin marketplace that is not synchronized from a repository.

formatdate-time

last_sync_read_sha: string or null



The commit the last synchronization attempt that reached the repository read, whether or not its content was then accepted (see `sync_status`); an attempt that ends `failed_auth` or `failed_transient` leaves it unchanged. Null until an attempt has first read the repository, and for a plugin marketplace that is not synchronized from a repository.

name: string



Fixed for the plugin marketplace's lifetime.



owner: [PluginOwner](https://platform.claude.com/docs/en/api/http/organization/plugins#plugin_owner)



The organization, or the member whose personal plugin marketplace it is.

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

source: [PluginMarketplaceSource](https://platform.claude.com/docs/en/api/http/organization/plugin_marketplaces#plugin_marketplace_source)



Where the plugin marketplace's Plugins come from: `manual` when they are uploaded; `github`, `gitlab` or `public_git` when they are synchronized from the Git repository the owner connected, into which nothing can be uploaded; `directory` is Anthropic's own catalog, which this API does not list. A value this API does not yet name is returned as stored.

One of the following:

"directory"



"github"



"gitlab"



"manual"



"public_git"





sync_status: "failed_auth" or "failed_content" or "failed_limits" or 3 more or null



Outcome of the plugin marketplace's most recent synchronization: one of `success`, `in_progress`, `failed_content`, `failed_transient`, `failed_auth`, `failed_limits`; a value this API does not yet name is returned as stored. Null until a synchronization is first attempted — so always for a `manual` plugin marketplace.

One of the following:

"failed_auth"



"failed_content"



"failed_limits"



"failed_transient"



"in_progress"



"success"



next_page: string or null



Token to provide in as `page` in the subsequent request to retrieve the next page of data.

List Plugin Marketplaces

cURL



```python
curl https://api.anthropic.com/v1/organizations/plugin_marketplaces \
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
      "id": "marketplace_01HxQ3v9KpZ2mTn8RwLc4Ys7",
      "created_at": "2026-03-14T09:26:53.589793Z",
      "default_installation_preference": "auto_install",
      "last_sync_ended_at": "2026-03-14T09:26:53.589793Z",
      "last_sync_read_sha": "9fceb02d0ae598e95dc970b74767f19372d61af8",
      "name": "engineering-tools",
      "owner": {
        "type": "organization"
      },
      "source": "directory",
      "sync_status": "success",
      "type": "plugin_marketplace"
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
      "id": "marketplace_01HxQ3v9KpZ2mTn8RwLc4Ys7",
      "created_at": "2026-03-14T09:26:53.589793Z",
      "default_installation_preference": "auto_install",
      "last_sync_ended_at": "2026-03-14T09:26:53.589793Z",
      "last_sync_read_sha": "9fceb02d0ae598e95dc970b74767f19372d61af8",
      "name": "engineering-tools",
      "owner": {
        "type": "organization"
      },
      "source": "directory",
      "sync_status": "success",
      "type": "plugin_marketplace"
    }
  ],
  "next_page": "page_MjAyNi0wOS0xNlQxNDowNTowOVo"
