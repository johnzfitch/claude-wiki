---
title: "Delete Plugin - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/organization/plugins/delete"
category: "04-API-Reference/Endpoints"
fetched_at: "2026-12-15T06:24:48Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL



A beta version of this method exists and may have additional functionality. [View the beta version](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/delete).

1.  [API reference](http.md)
2.  [Organization](https://platform.claude.com/docs/en/api/http/organization)
3.  [Plugins](https://platform.claude.com/docs/en/api/http/organization/plugins)

# Delete Plugin

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

DELETE/v1/organizations/plugins/{plugin_id}

Permanently delete a Plugin and every version it holds, exactly as when an administrator deletes it in claude.ai. The Plugin may belong to the organization or to a member, including a member who has since left the organization. Do not delete a Plugin only because your pipeline did not create it: a member or an administrator might have added it in claude.ai.

An organization-owned Plugin's installation settings go with it; a member-owned Plugin's shares are withdrawn and its owner no longer has it.

To take an organization-owned Plugin out of use reversibly, set its organization-wide installation setting to `not_available` instead (and remove or change any group settings, which override it for their members). Only a Plugin in a `manual` marketplace can be deleted here; one synchronized from a repository is removed by removing it from the repository (400).

**Accepted credentials:** an Admin API key with the `write:plugins` scope.

The `anthropic-beta: ce-plugins-2026-09-01` header is accepted but not required. A request without it must send `anthropic-version`. The Plugins API is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

##### Path parameters

plugin_id: string



ID of the Plugin (prefixed `plugin_`).

##### Headers



"anthropic-version": optional string



The version of the Claude API you want to use.

Read more about versioning and our version history [here](versioning.md).

##### Returns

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

##### Errors

Any method can also return the general [HTTP errors](errors.md).

Each code below is the value of `error.details.error_code` in the response body.



HTTP status 400error_code: "cmek_key_disabled"



The workspace's customer-managed encryption key is disabled or revoked. Re-enable the key, then retry.



HTTP status 403error_code: "sandbox_egress_restricted"



The request came from a Claude sandbox with restricted network access, which is not allowed to make this request. Send it from outside the sandbox, or from a sandbox with unrestricted network access.

Delete Plugin

cURL



```python
curl https://api.anthropic.com/v1/organizations/plugins/$PLUGIN_ID \
    -X DELETE \
    -H 'anthropic-version: 2026-10-21' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

Response 200





```python
{
  "id": "plugin_01JyHfbRkZvD1gW7oTqXc3Ne",
  "plugin_id": "plugin_01JyHfbRkZvD1gW7oTqXc3Ne",
  "type": "plugin_deleted"
}
```

##### Response examples

Response 200





```python
{
  "id": "plugin_01JyHfbRkZvD1gW7oTqXc3Ne",
  "plugin_id": "plugin_01JyHfbRkZvD1gW7oTqXc3Ne",
