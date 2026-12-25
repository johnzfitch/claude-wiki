---
title: "Invites"
source_url: https://platform.claude.com/docs/en/api/organization/invites
description: "Create Invite, Delete Invite, List Invites, Get Invite"
updated: 2026-12-11
---

# Invites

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

### Already Member Error Details

- `AlreadyMemberErrorDetails object`
  - `error_code: "already_member"`

### Cannot Invite Emails With Unverified Domains Error Details

- `CannotInviteEmailsWithUnverifiedDomainsErrorDetails object`
  - `error_code: "cannot_invite_emails_with_unverified_domains"`

### Email Domain Not Allowed Error Details

- `EmailDomainNotAllowedErrorDetails object`
  - `error_code: "email_domain_not_allowed"`

### Invite Already Exists Error Details

- `InviteAlreadyExistsErrorDetails object`
  - `error_code: "invite_already_exists"`

### Organization Invite

- `OrganizationInvite object`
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
  - `status: "accepted" or "deleted" or "expired" or "pending"`

    Status of the Invite.

    - `"accepted"`
    - `"deleted"`
    - `"expired"`
    - `"pending"`

### Invite Delete Response

- `InviteDeleteResponse object`

  Fields: see [Delete Invite](invites/delete.md).

## Errors

### already_member

HTTP status 400

- `error_code: "already_member"`

  The email address already belongs to a user in the organization. The message names the user.

  - `details: AlreadyMemberErrorDetails`
    - `error_code: "already_member"`

### cannot_invite_emails_with_unverified_domains

HTTP status 400

- `error_code: "cannot_invite_emails_with_unverified_domains"`

  The email address's domain is not one of the verified domains of the organization's parent organization.

  - `details: CannotInviteEmailsWithUnverifiedDomainsErrorDetails`
    - `error_code: "cannot_invite_emails_with_unverified_domains"`

### email_domain_not_allowed

HTTP status 400

- `error_code: "email_domain_not_allowed"`

  The organization restricts invites to an allowed list of email domains, and the list is empty or does not include the email address's domain.

  - `details: EmailDomainNotAllowedErrorDetails`
    - `error_code: "email_domain_not_allowed"`

### invite_already_exists

HTTP status 400

- `error_code: "invite_already_exists"`

  A pending invite already exists for the email address. The message names the invite.

  - `details: InviteAlreadyExistsErrorDetails`
    - `error_code: "invite_already_exists"`
