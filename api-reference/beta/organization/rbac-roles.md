---
title: "RBAC Roles (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/rbac_roles
description: "List RBAC Roles, Permissions, Get RBAC Role"
---

# RBAC Roles (Beta)

## List RBAC Roles

**GET** `/v1/organizations/rbac_roles`

List RBAC Roles in the organization.

The RBAC Roles API is available to Claude Enterprise organizations only.

[Parameters, response and examples](rbac-roles/list.md)

## Get RBAC Role

**GET** `/v1/organizations/rbac_roles/{rbac_role_id}`

Retrieve an RBAC Role by ID.

The RBAC Roles API is available to Claude Enterprise organizations only.

[Parameters, response and examples](rbac-roles/retrieve.md)

## Domain types

### Beta RBAC Role

- `BetaRBACRole object`
  - `type: "rbac_role"`

    Object type.

    For RBAC Roles, this is always `"rbac_role"`.

    default: rbac_role

  - `id: string`

    ID of the RBAC Role.

  - `created_at: string`

    RFC 3339 datetime string indicating when the RBAC Role was created.

    format: date-time

  - `display_name: string`

    Name of the RBAC Role. For a built-in role, this is Anthropic's name for the access that the role grants. Anthropic may change this name, so to keep a lasting reference to a role, store its `id`.

  - `source: BetaRBACRoleSource`

    Whether the RBAC Role is built-in or custom. More values of `type` may be added, so do not treat every role that is not `built_in` as `custom`.

    - `BetaRBACRoleSourceBuiltIn object`
      - `type: "built_in"`

        Anthropic provisions the RBAC Role, and the organization's administrators cannot change or delete it.

        default: built_in

    - `BetaRBACRoleSourceCustom object`
      - `type: "custom"`

        The organization's administrators can change and delete the RBAC Role.

        default: custom

  - `updated_at: string`

    RFC 3339 datetime string indicating when the RBAC Role was last updated.

    format: date-time

### Beta RBAC Role Source

- `BetaRBACRoleSource = BetaRBACRoleSourceBuiltIn or BetaRBACRoleSourceCustom`
  - `BetaRBACRoleSourceBuiltIn object`
    - `type: "built_in"`

      Anthropic provisions the RBAC Role, and the organization's administrators cannot change or delete it.

      default: built_in

  - `BetaRBACRoleSourceCustom object`
    - `type: "custom"`

      The organization's administrators can change and delete the RBAC Role.

      default: custom

### Beta RBAC Role Source Built In

- `BetaRBACRoleSourceBuiltIn object`
  - `type: "built_in"`

    Anthropic provisions the RBAC Role, and the organization's administrators cannot change or delete it.

    default: built_in

### Beta RBAC Role Source Custom

- `BetaRBACRoleSourceCustom object`
  - `type: "custom"`

    The organization's administrators can change and delete the RBAC Role.

    default: custom

## RBAC Roles › Permissions

### List RBAC Role Permissions

**GET** `/v1/organizations/rbac_roles/{rbac_role_id}/permissions`

List the permissions an RBAC Role grants.

The RBAC Roles API is available to Claude Enterprise organizations only.

[Parameters, response and examples](rbac-roles/permissions/list.md)
