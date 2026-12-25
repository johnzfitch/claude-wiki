---
title: "RBAC Groups"
source_url: https://platform.claude.com/docs/en/api/organization/rbac_groups
description: "Create RBAC Group, Delete RBAC Group, List RBAC Groups, Members, Get RBAC Group, Update RBAC Group"
updated: 2026-12-06
---

# RBAC Groups

## Create RBAC Group

**POST** `/v1/organizations/rbac_groups`

Create an RBAC Group in the Claude Enterprise tenant. Groups created via the API have source type `"direct"`.

The RBAC Groups API is available to Claude Enterprise organizations only.

[Parameters, response and examples](rbac-groups/create.md)

## List RBAC Groups

**GET** `/v1/organizations/rbac_groups`

List RBAC Groups in the Claude Enterprise tenant.

The RBAC Groups API is available to Claude Enterprise organizations only.

[Parameters, response and examples](rbac-groups/list.md)

## Get RBAC Group

**GET** `/v1/organizations/rbac_groups/{rbac_group_id}`

Retrieve an RBAC Group by ID.

The RBAC Groups API is available to Claude Enterprise organizations only.

[Parameters, response and examples](rbac-groups/retrieve.md)

## Update RBAC Group

**POST** `/v1/organizations/rbac_groups/{rbac_group_id}`

Update an RBAC Group's name. Groups provisioned by an identity provider (source type `"scim"`) cannot be modified via the API.

The RBAC Groups API is available to Claude Enterprise organizations only.

[Parameters, response and examples](rbac-groups/update.md)

## Delete RBAC Group

**DELETE** `/v1/organizations/rbac_groups/{rbac_group_id}`

Delete an RBAC Group. Groups provisioned by an identity provider (source type `"scim"`) cannot be deleted via the API while a directory is connected.

The RBAC Groups API is available to Claude Enterprise organizations only.

[Parameters, response and examples](rbac-groups/delete.md)

## Domain types

### Deleted RBAC Group

- `DeletedRBACGroup object`
  - `type: "rbac_group_deleted"`

    Deleted object type.

    For RBAC Groups, this is always `"rbac_group_deleted"`.

    default: rbac_group_deleted

  - `rbac_group_id: string`

    ID of the RBAC Group.

  - `id: string`

    **Deprecated**: Use `rbac_group_id` instead; `id` always has the same value.

    ID of the RBAC Group.

### RBAC Group

- `RBACGroup object`
  - `type: "rbac_group"`

    Object type.

    For RBAC Groups, this is always `"rbac_group"`.

    default: rbac_group

  - `id: string`

    ID of the RBAC Group.

  - `created_at: string`

    RFC 3339 timestamp of when the RBAC Group was created.

    format: date-time

  - `name: string`

    Name of the RBAC Group. Not uniqueness-enforced.

  - `role_ids: array of string or null`

    RBAC Role IDs attached to this RBAC Group. Role attachment is managed in the admin settings and is read-only on this API. `null` means role data was temporarily unavailable — retry to distinguish from an empty list.

  - `source_type: "direct" or "scim"`

    How the RBAC Group was created: `"direct"` for groups created directly (for example, in the organization's admin settings), `"scim"` for groups provisioned by the identity provider.

    - `"direct"`
    - `"scim"`
  - `updated_at: string`

    RFC 3339 timestamp of when the RBAC Group was last updated.

    format: date-time

### RBAC Group Grants Owner Access Error Details

- `RBACGroupGrantsOwnerAccessErrorDetails object`
  - `error_code: "rbac_group_grants_owner_access"`

### RBAC Group Owner Access Unconfirmed Error Details

- `RBACGroupOwnerAccessUnconfirmedErrorDetails object`
  - `error_code: "rbac_group_owner_access_unconfirmed"`

## Errors

### rbac_group_grants_owner_access

HTTP status 400

- `error_code: "rbac_group_grants_owner_access"`

  A role attached to an RBAC Group in the request grants owner access, so this API does not add members to that group (directly or through an invite), remove its members, or delete it. Make the change in the organization's admin settings in Claude.

  - `details: RBACGroupGrantsOwnerAccessErrorDetails`
    - `error_code: "rbac_group_grants_owner_access"`

### rbac_group_owner_access_unconfirmed

HTTP status 400

- `error_code: "rbac_group_owner_access_unconfirmed"`

  The API could not finish checking whether an RBAC Group in the request grants owner access, so it made no change. Retrying the same request will not help. Make the change in the organization's admin settings in Claude.

  - `details: RBACGroupOwnerAccessUnconfirmedErrorDetails`
    - `error_code: "rbac_group_owner_access_unconfirmed"`

## RBAC Groups › Members

### List RBAC Group Members

**GET** `/v1/organizations/rbac_groups/{rbac_group_id}/members`

List members of an RBAC Group.

The RBAC Groups API is available to Claude Enterprise organizations only.

[Parameters, response and examples](rbac-groups/members/list.md)

### Add RBAC Group Member

**POST** `/v1/organizations/rbac_groups/{rbac_group_id}/members`

Add a User to an RBAC Group. Membership of groups provisioned by an identity provider (source type `"scim"`) cannot be modified via the API.

The RBAC Groups API is available to Claude Enterprise organizations only.

[Parameters, response and examples](rbac-groups/members/add.md)

### Remove RBAC Group Member

**DELETE** `/v1/organizations/rbac_groups/{rbac_group_id}/members/{user_id}`

Remove a User from an RBAC Group. Membership of groups provisioned by an identity provider (source type `"scim"`) cannot be modified via the API.

The RBAC Groups API is available to Claude Enterprise organizations only.

[Parameters, response and examples](rbac-groups/members/remove.md)
