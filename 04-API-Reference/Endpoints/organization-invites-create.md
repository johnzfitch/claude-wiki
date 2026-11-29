---
title: "Create Invite - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/organization/invites/create"
category: "04-API-Reference/Endpoints"
fetched_at: "2026-11-26T06:25:15Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL



A beta version of this method exists and may have additional functionality. [View the beta version](https://platform.claude.com/docs/en/api/http/beta/organization/invites/create).

1.  [API reference](http.md)
2.  [Organization](https://platform.claude.com/docs/en/api/http/organization)
3.  [Invites](https://platform.claude.com/docs/en/api/http/organization/invites)

# Create Invite

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

POST/v1/organizations/invites

Invite a user to join the organization by email.

On plans that draw members from a finite pool of purchased seats, the invite automatically consumes a seat from the lowest tier with availability; there is no seat-tier parameter. When no seat is free the request fails with a 400 error rather than purchasing a seat.

##### Headers



"anthropic-version": optional string



The version of the Claude API you want to use.

Read more about versioning and our version history [here](versioning.md).

##### Body



email: string



Email of the User.

formatemail



role: "billing" or "claude_code_user" or "developer" or 2 more



Role for the invited User.

The accepted values depend on the organization type. Console and API organizations accept `user`, `developer`, `billing`, and `claude_code_user`; `admin` cannot be assigned through the API. Claude Enterprise organizations accept `user` and `managed`; inviting with the `managed` role requires the `write:rbac_groups` scope in addition to `write:members`.

One of the following:

"billing"



"claude_code_user"



"developer"



"managed"



"user"





rbac_group_ids: optional array of string



RBAC group IDs to assign to the User when the Invite is accepted. A non-empty array is accepted only for a Claude Enterprise organization with RBAC groups, and requires the key to carry the `write:rbac_groups` scope.

maxItems100

##### Returns



OrganizationInvite object{ type: "invite", id, accepted_at, 6 more }



##### Errors

Any method can also return the general [HTTP errors](errors.md).

Each code below is the value of `error.details.error_code` in the response body.

error code [already_member](https://platform.claude.com/docs/en/api/http/organization/invites#already_member)HTTP status 400

The email address already belongs to a user in the organization. The message names the user.

error code [cannot_invite_emails_with_unverified_domains](https://platform.claude.com/docs/en/api/http/organization/invites#cannot_invite_emails_with_unverified_domains)HTTP status 400

The email address's domain is not one of the verified domains of the organization's parent organization.

error code [email_domain_not_allowed](https://platform.claude.com/docs/en/api/http/organization/invites#email_domain_not_allowed)HTTP status 400

The organization restricts invites to an allowed list of email domains, and the list is empty or does not include the email address's domain.

error code [invite_already_exists](https://platform.claude.com/docs/en/api/http/organization/invites#invite_already_exists)HTTP status 400

A pending invite already exists for the email address. The message names the invite.

error code [org_member_limit_exceeded](https://platform.claude.com/docs/en/api/http/organization#org_member_limit_exceeded)HTTP status 400

The organization has reached the member limit that Anthropic set for it. Pending invites count toward the limit.

error code [rbac_group_grants_owner_access](https://platform.claude.com/docs/en/api/http/organization/rbac_groups#rbac_group_grants_owner_access)HTTP status 400

A role attached to an RBAC Group in the request grants owner access, so this API does not add members to that group (directly or through an invite), remove its members, or delete it. Make the change in the organization's admin settings in Claude.

error code [rbac_group_owner_access_unconfirmed](https://platform.claude.com/docs/en/api/http/organization/rbac_groups#rbac_group_owner_access_unconfirmed)HTTP status 400

The API could not finish checking whether an RBAC Group in the request grants owner access, so it made no change. Retrying the same request will not help. Make the change in the organization's admin settings in Claude.

error code [sandbox_egress_restricted](https://platform.claude.com/docs/en/api/http/$shared#sandbox_egress_restricted)HTTP status 403

The request came from a Claude sandbox with restricted network access, which is not allowed to make this request. Send it from outside the sandbox, or from a sandbox with unrestricted network access.

Create Invite

cURL



```python
curl https://api.anthropic.com/v1/organizations/invites \
    -H 'Content-Type: application/json' \
    -H 'anthropic-version: 2026-10-21' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY" \
    -d '{
          "email": "user@emaildomain.com",
          "role": "user"
        }'
```

Response 200







```python
{
  "id": "invite_015gWxCN9Hfg2QhZwTK7Mdeu",
  "accepted_at": "2019-12-27T18:11:19.117Z",
  "email": "user@emaildomain.com",
  "expires_at": "2024-11-20T23:58:27.427722Z",
  "invited_at": "2024-10-30T23:58:27.427722Z",
  "rbac_group_ids": [
    "string"
  ],
  "role": "admin",
  "status": "pending",
  "type": "invite"
}
```

##### Returns Examples

Response 200







```python
{
  "id": "invite_015gWxCN9Hfg2QhZwTK7Mdeu",
  "accepted_at": "2019-12-27T18:11:19.117Z",
  "email": "user@emaildomain.com",
  "expires_at": "2024-11-20T23:58:27.427722Z",
  "invited_at": "2024-10-30T23:58:27.427722Z",
