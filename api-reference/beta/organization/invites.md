---
title: "Invites (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/invites
description: "Create Invite, Delete Invite, List Invites, Get Invite"
---

# Invites (Beta)

## Create Invite

**POST** `/v1/organizations/invites`

Invite a user to join the organization by email.

On plans that draw members from a finite pool of purchased seats, the invite automatically consumes a seat from the lowest tier with availability; there is no seat-tier parameter. When no seat is free the request fails with a 400 error rather than purchasing a seat.

[Parameters, response and examples](invites/create.md)

## List Invites

**GET** `/v1/organizations/invites`

List the organization's invites.

[Parameters, response and examples](invites/list.md)

## Get Invite

**GET** `/v1/organizations/invites/{invite_id}`

Retrieve an invite by ID.

[Parameters, response and examples](invites/retrieve.md)

## Delete Invite

**DELETE** `/v1/organizations/invites/{invite_id}`

Delete a pending invite.

[Parameters, response and examples](invites/delete.md)

## Domain types

### Beta Organization Invite

- `BetaOrganizationInvite object`
  - `type: "invite"`

    Object type.

    For Invites, this is always `"invite"`.

    default: invite

  - `id: string`

    ID of the Invite.

  - `accepted_at: string or null`

    RFC 3339 datetime string indicating when the Invite was accepted, or null.

    format: date-time

  - `email: string`

    Email of the User being invited.

  - `expires_at: string`

    RFC 3339 datetime string indicating when the Invite expires.

    format: date-time

  - `invited_at: string`

    RFC 3339 datetime string indicating when the Invite was created.

    format: date-time

  - `rbac_group_ids: array of string`

    RBAC group IDs recorded on the Invite (Claude Enterprise organizations), to be assigned to the User when the Invite is accepted. `[]` when none.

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
  - `status: "accepted" or "deleted" or "expired" or "pending"`

    Status of the Invite.

    - `"accepted"`
    - `"deleted"`
    - `"expired"`
    - `"pending"`

### Invite Delete Response

- `InviteDeleteResponse object`

  Fields: see [Delete Invite (Beta)](invites/delete.md).
