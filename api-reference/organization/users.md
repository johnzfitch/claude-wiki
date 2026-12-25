---
title: "Users"
source_url: https://platform.claude.com/docs/en/api/organization/users
description: "List Users, Remove User, Get User, Update User"
updated: 2026-12-11
---

# Users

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

## Domain types

### Cannot Remove Last Member Error Details

- `CannotRemoveLastMemberErrorDetails object`
  - `error_code: "cannot_remove_last_member"`

### Organization User

- `OrganizationUser object`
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

  - `role: OrganizationRole`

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

  Fields: see [Remove User](users/remove.md).

## Errors

### cannot_remove_last_member

HTTP status 400

- `error_code: "cannot_remove_last_member"`

  The user is the organization's only member. Add another member before removing this one.

  - `details: CannotRemoveLastMemberErrorDetails`
    - `error_code: "cannot_remove_last_member"`
