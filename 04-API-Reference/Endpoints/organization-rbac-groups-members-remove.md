---
title: "Remove RBAC Group Member - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/organization/rbac_groups/members/remove"
category: "04-API-Reference/Endpoints"
fetched_at: "2026-11-28T06:35:19Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL



A beta version of this method exists and may have additional functionality. [View the beta version](https://platform.claude.com/docs/en/api/http/beta/organization/rbac_groups/members/remove).

1.  [API reference](http.md)
2.  [Organization](https://platform.claude.com/docs/en/api/http/organization)
3.  [RBAC Groups](https://platform.claude.com/docs/en/api/http/organization/rbac_groups)
4.  [Members](https://platform.claude.com/docs/en/api/http/organization/rbac_groups/members)

# Remove RBAC Group Member

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

DELETE/v1/organizations/rbac_groups/{rbac_group_id}/members/{user_id}

Remove a User from an RBAC Group. Membership of groups provisioned by an identity provider (source type `"scim"`) cannot be modified via the API while an organization in the tenant uses SCIM provisioning.

The RBAC Groups API is available to Claude Enterprise organizations only.

##### Path parameters

rbac_group_id: string



ID of the RBAC Group.

user_id: string



ID of the User.

##### Headers



"anthropic-version": optional string



The version of the Claude API you want to use.

Read more about versioning and our version history [here](versioning.md).

##### Returns



DeletedRBACGroupMember object{ type: "rbac_group_member_deleted", rbac_group_id, user_id }





type: "rbac_group_member_deleted"



Deleted object type. For RBAC Group Members, this is always `"rbac_group_member_deleted"`.

defaultrbac_group_member_deleted

rbac_group_id: string



ID of the RBAC Group.

user_id: string



ID of the User.

##### Errors

Any method can also return the general [HTTP errors](errors.md).

Each code below is the value of `error.details.error_code` in the response body.

error code [rbac_group_grants_owner_access](https://platform.claude.com/docs/en/api/http/organization/rbac_groups#rbac_group_grants_owner_access)HTTP status 400

A role attached to an RBAC Group in the request grants owner access, so this API does not add members to that group (directly or through an invite), remove its members, or delete it. Make the change in the organization's admin settings in Claude.

error code [rbac_group_owner_access_unconfirmed](https://platform.claude.com/docs/en/api/http/organization/rbac_groups#rbac_group_owner_access_unconfirmed)HTTP status 400

The API could not finish checking whether an RBAC Group in the request grants owner access, so it made no change. Retrying the same request will not help. Make the change in the organization's admin settings in Claude.

error code [sandbox_egress_restricted](https://platform.claude.com/docs/en/api/http/$shared#sandbox_egress_restricted)HTTP status 403

The request came from a Claude sandbox with restricted network access, which is not allowed to make this request. Send it from outside the sandbox, or from a sandbox with unrestricted network access.

Remove RBAC Group Member

cURL



```python
curl https://api.anthropic.com/v1/organizations/rbac_groups/$RBAC_GROUP_ID/members/$USER_ID \
    -X DELETE \
    -H 'anthropic-version: 2026-10-21' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

Response 200





```python
{
  "rbac_group_id": "rbac_group_012rppKaSVsmTo6NqRDXQXNF",
  "type": "rbac_group_member_deleted",
  "user_id": "user_01WxYzAbCdEfGhJkMnPqRsTu"
}
```

##### Returns Examples

Response 200





```python
{
  "rbac_group_id": "rbac_group_012rppKaSVsmTo6NqRDXQXNF",
  "type": "rbac_group_member_deleted",
  "user_id": "user_01WxYzAbCdEfGhJkMnPqRsTu"
