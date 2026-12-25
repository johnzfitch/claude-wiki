---
title: "Users (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/users
description: "List Users, Remove User, Get User, Sign Out User, Update User"
updated: 2026-12-08
---

# Users (Beta)

## List Users

**GET** `/v1/organizations/users`

List the organization's members.

[Parameters, response and examples](users/list.md)

## Get User

**GET** `/v1/organizations/users/{user_id}`

Retrieve a member of the organization by user ID.

[Parameters, response and examples](users/retrieve.md)

## Update User

**POST** `/v1/organizations/users/{user_id}`

Update a member's organization role.

[Parameters, response and examples](users/update.md)

## Remove User

**DELETE** `/v1/organizations/users/{user_id}`

Remove a member from the organization.

[Parameters, response and examples](users/remove.md)

## Sign Out User

**POST** `/v1/organizations/users/{user_id}/sign_out`

Sign a member out of Claude everywhere, without removing them from the organization. This ends their sign-in sessions and removes their trusted devices wherever they use Claude, including other organizations and individual plans. It also ends the OAuth tokens issued to them for this organization, so apps such as Claude Code must sign in again.

A token can take up to an hour to stop working, though it almost always stops at once. The member keeps their role and can sign in again right away. To keep them out, remove them from the organization or, if your organization uses single sign-on, block them in your identity provider. Signing out does not end API keys, OAuth tokens that were not issued for this organization, or the member's Claude Code cloud sessions and routines.

You cannot sign out the organization's primary owner or the person your API key or token acts for, and a request to sign out another owner, a member with owner permissions, or a membership admin may be refused. A refused request returns a `400` or `403` error that says why. If the request returns `503`, send it again to finish; anything already ended stays ended.

Every request must include the beta header `anthropic-beta: admin-user-sign-out-2026-10-08`. A request without it returns `400`. Sign-out is in beta for Claude Enterprise organizations. In an organization where it is not enabled, a request returns `400` with `error_code` `organization_not_enrolled_in_beta`. In a Claude Enterprise organization, an API key needs the `write:members` scope; a key without it gets `403`.

[Parameters, response and examples](users/sign-out.md)

## Domain types

### Beta Cannot Sign Out Managed Member Error Details

- `BetaCannotSignOutManagedMemberErrorDetails object`
  - `error_code: "cannot_sign_out_managed_member"`

### Beta Cannot Sign Out Membership Admin Error Details

- `BetaCannotSignOutMembershipAdminErrorDetails object`
  - `error_code: "cannot_sign_out_membership_admin"`

### Beta Cannot Sign Out Owner Error Details

- `BetaCannotSignOutOwnerErrorDetails object`
  - `error_code: "cannot_sign_out_owner"`

### Beta Cannot Sign Out Primary Owner Error Details

- `BetaCannotSignOutPrimaryOwnerErrorDetails object`
  - `error_code: "cannot_sign_out_primary_owner"`

### Beta Cannot Sign Out Privileged Member Error Details

- `BetaCannotSignOutPrivilegedMemberErrorDetails object`
  - `error_code: "cannot_sign_out_privileged_member"`

### Beta Cannot Sign Out Self Error Details

- `BetaCannotSignOutSelfErrorDetails object`
  - `error_code: "cannot_sign_out_self"`

### Beta Organization User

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

### User Remove Response

- `UserRemoveResponse object`

  Fields: see [Remove User (Beta)](users/remove.md).

## Errors

### cannot_sign_out_primary_owner

HTTP status 400

- `error_code: "cannot_sign_out_primary_owner"`

  The member is the organization's primary owner, whom no API key or token can sign out.

  - `details: BetaCannotSignOutPrimaryOwnerErrorDetails`
    - `error_code: "cannot_sign_out_primary_owner"`

### cannot_sign_out_self

HTTP status 400

- `error_code: "cannot_sign_out_self"`

  The member is the user the API key or token belongs to.

  - `details: BetaCannotSignOutSelfErrorDetails`
    - `error_code: "cannot_sign_out_self"`

### cannot_sign_out_managed_member

HTTP status 403

- `error_code: "cannot_sign_out_managed_member"`

  The member has the `managed` role, and this API key or token cannot sign them out. The error message says which keys and tokens can.

  - `details: BetaCannotSignOutManagedMemberErrorDetails`
    - `error_code: "cannot_sign_out_managed_member"`

### cannot_sign_out_membership_admin

HTTP status 403

- `error_code: "cannot_sign_out_membership_admin"`

  The member is a membership admin, and the person the API key or token belongs to is not allowed to sign out membership admins.

  - `details: BetaCannotSignOutMembershipAdminErrorDetails`
    - `error_code: "cannot_sign_out_membership_admin"`

### cannot_sign_out_owner

HTTP status 403

- `error_code: "cannot_sign_out_owner"`

  The member is an owner or has owner permissions, and this API key or token cannot sign them out. In a Claude Enterprise organization, an API key with the `write:members` scope can.

  - `details: BetaCannotSignOutOwnerErrorDetails`
    - `error_code: "cannot_sign_out_owner"`

### cannot_sign_out_privileged_member

HTTP status 403

- `error_code: "cannot_sign_out_privileged_member"`

  This OAuth token cannot sign out a membership admin or a member whose roles grant owner, user management, or identity and access management.

  - `details: BetaCannotSignOutPrivilegedMemberErrorDetails`
    - `error_code: "cannot_sign_out_privileged_member"`
