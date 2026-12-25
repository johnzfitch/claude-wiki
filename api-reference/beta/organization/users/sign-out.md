---
title: "Sign Out User (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/users/sign_out
description: "POST /v1/organizations/users/{user_id}/sign_out"
updated: 2026-12-11
---

# Sign Out User (Beta)

**POST** `/v1/organizations/users/{user_id}/sign_out`

Sign a member out of Claude everywhere, without removing them from the organization. This ends their sign-in sessions and removes their trusted devices wherever they use Claude, including other organizations and individual plans. It also ends the OAuth tokens issued to them for this organization, so apps such as Claude Code must sign in again.

A token can take up to an hour to stop working, though it almost always stops at once. The member keeps their role and can sign in again right away. To keep them out, remove them from the organization or, if your organization uses single sign-on, block them in your identity provider. Signing out does not end API keys, OAuth tokens that were not issued for this organization, or the member's Claude Code cloud sessions and routines.

You cannot sign out the organization's primary owner or the person your API key or token acts for, and a request to sign out another owner, a member with owner permissions, or a membership admin may be refused. A refused request returns a `400` or `403` error that says why. If the request returns `503`, send it again to finish; anything already ended stays ended.

Every request must include the beta header `anthropic-beta: admin-user-sign-out-2026-10-08`. A request without it returns `400`. Sign-out is in beta for Claude Enterprise organizations. In an organization where it is not enabled, a request returns `400` with `error_code` `organization_not_enrolled_in_beta`. In a Claude Enterprise organization, an API key needs the `write:members` scope; a key without it gets `403`.

## Path parameters

- `user_id: string`

  ID of the User.

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../../versioning.md).

- `"anthropic-beta": array of AnthropicBeta`

  This endpoint is in beta: requests must send `admin-user-sign-out-2026-10-08` in this header.

  All values: [Anthropic Beta](../../../beta.md#anthropic-beta)

## Returns

- `BetaOrganizationUser object`
  - `type: "user"`

    Object type.

    For Users, this is always `"user"`.

    default: user

  - `id: string`

    ID of the User.

  - `added_at: string`

    RFC 3339 datetime string indicating when the User joined the Organization.

    format: date-time

  - `email: string`

    Email of the User.

  - `name: string`

    Name of the User.

  - `role: BetaOrganizationRole`

    Organization role of the User.

    - `"admin"`
    - `"billing"`
    - `"claude_code_user"`
    - `"developer"`
    - `"managed"`
    - `"membership_admin"`
    - `"owner"`
    - `"primary_owner"`
    - `"user"`

## Errors

Any method can also return the general [HTTP errors](../../../errors.md).

Each code below is the value of `error.details.error_code` in the response body.

- `cannot_sign_out_primary_owner` (HTTP status 400)

  The member is the organization's primary owner, whom no API key or token can sign out.

- `cannot_sign_out_self` (HTTP status 400)

  The member is the user the API key or token belongs to.

- `organization_not_enrolled_in_beta` (HTTP status 400)

  The beta that the endpoint requires is not enabled for the organization. The message names the beta value.

- `cannot_sign_out_managed_member` (HTTP status 403)

  The member has the `managed` role, and this API key or token cannot sign them out. The error message says which keys and tokens can.

- `cannot_sign_out_membership_admin` (HTTP status 403)

  The member is a membership admin, and the person the API key or token belongs to is not allowed to sign out membership admins.

- `cannot_sign_out_owner` (HTTP status 403)

  The member is an owner or has owner permissions, and this API key or token cannot sign them out. In a Claude Enterprise organization, an API key with the `write:members` scope can.

- `cannot_sign_out_privileged_member` (HTTP status 403)

  This OAuth token cannot sign out a membership admin or a member whose roles grant owner, user management, or identity and access management.

- `sandbox_egress_restricted` (HTTP status 403)

  The request came from a Claude sandbox with restricted network access, which is not allowed to make this request. Send it from outside the sandbox, or from a sandbox with unrestricted network access.

## Example

```bash
curl https://api.anthropic.com/v1/organizations/users/$USER_ID/sign_out \
    -X POST \
    -H 'Content-Length: 0' \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: admin-user-sign-out-2026-10-08' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

### Response (200)

```json
{
  "id": "user_01WxYzAbCdEfGhJkMnPqRsTu",
  "added_at": "2024-10-30T23:58:27.427722Z",
  "email": "user@example.com",
  "name": "Jane Doe",
  "role": "admin",
  "type": "user"
}
```
