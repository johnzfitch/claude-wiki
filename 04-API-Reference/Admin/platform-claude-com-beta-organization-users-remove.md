---
title: "Remove User - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/beta/organization/users/remove"
category: "04-API-Reference/Admin"
fetched_at: "2026-11-30T06:30:43Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

1.  [API reference](../Endpoints/http.md)
2.  [Beta](../Endpoints/platform-claude-com-http-beta.md)
3.  [Organization](platform-claude-com-http-beta-organization.md)
4.  [Users](https://platform.claude.com/docs/en/api/http/beta/organization/users)

# Remove User

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

DELETE/v1/organizations/users/{user_id}

Remove a member from the organization.

##### Path parameters

user_id: string



ID of the User.

##### Headers



"anthropic-version": optional string



The version of the Claude API you want to use.

Read more about versioning and our version history [here](../Endpoints/versioning.md).

##### Returns



type: "user_deleted"



Deleted object type.

For Users, this is always `"user_deleted"`.

defaultuser_deleted

id: string



ID of the User.

##### Errors

Any method can also return the general [HTTP errors](../Endpoints/errors.md).

Each code below is the value of `error.details.error_code` in the response body.

error code [cannot_remove_last_member](https://platform.claude.com/docs/en/api/http/organization/users#cannot_remove_last_member)HTTP status 400

The user is the organization's only member. Add another member before removing this one.

error code [sandbox_egress_restricted](https://platform.claude.com/docs/en/api/http/$shared#sandbox_egress_restricted)HTTP status 403

The request came from a Claude sandbox with restricted network access, which is not allowed to make this request. Send it from outside the sandbox, or from a sandbox with unrestricted network access.

error code [concurrent_membership_change](https://platform.claude.com/docs/en/api/http/organization#concurrent_membership_change)HTTP status 409

Another change to the organization's members is in progress. Retry the request once it completes.

Remove User

cURL



```python
curl https://api.anthropic.com/v1/organizations/users/$USER_ID \
    -X DELETE \
    -H 'anthropic-version: 2026-10-21' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

Response 200





```python
{
  "id": "user_01WxYzAbCdEfGhJkMnPqRsTu",
  "type": "user_deleted"
}
```

##### Returns Examples

Response 200





```python
{
  "id": "user_01WxYzAbCdEfGhJkMnPqRsTu",
