---
title: "Permissions (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/rbac_roles/permissions
description: "List RBAC Role Permissions"
---

# Permissions (Beta)

## List RBAC Role Permissions

**GET** `/v1/organizations/rbac_roles/{rbac_role_id}/permissions`

List the permissions an RBAC Role grants.

The RBAC Roles API is available to Claude Enterprise organizations only.

[Parameters, response and examples](permissions/list.md)

## Domain types

### Beta RBAC All Connectors Permission Resource

- `BetaRBACAllConnectorsPermissionResource object`
  - `type: "all_connectors"`

    Kind of resource the permission applies to.

    default: all_connectors

### Beta RBAC Connector Permission Resource

- `BetaRBACConnectorPermissionResource object`
  - `type: "connector"`

    Kind of resource the permission applies to.

    default: connector

  - `connector_id: string`

    ID of the connector the permission applies to.

### Beta RBAC Connector Scope Permission Resource

- `BetaRBACConnectorScopePermissionResource object`
  - `type: "connector_scope"`

    Kind of resource the permission applies to.

    default: connector_scope

  - `connector_id: string`

    ID of the connector the permission applies to.

  - `scope: string`

    OAuth scope the permission names — the role may receive this scope when
    tokens are minted for the connector.

    Subject to the same encoding rule as `tool_name`: a scope containing
    characters outside `[a-zA-Z0-9_-]` (or colliding with a reserved form)
    appears server-encoded in a stable `{prefix}_{32-hex}` form. OAuth
    scopes routinely contain `:` and `/`, so most appear encoded.

### Beta RBAC Connector Tool Permission Resource

- `BetaRBACConnectorToolPermissionResource object`
  - `type: "connector_tool"`

    Kind of resource the permission applies to.

    default: connector_tool

  - `connector_id: string`

    ID of the connector the permission applies to.

  - `tool_name: string`

    Published name of the connector tool the permission applies to.

    When the published name contains characters outside `[a-zA-Z0-9_-]` (or
    collides with a reserved form), it is server-encoded into a stable
    `{prefix}_{32-hex}` form — a shortened readable prefix of the name plus
    a hash — from which the published name is not recoverable.

### Beta RBAC Organization Permission Resource

- `BetaRBACOrganizationPermissionResource object`
  - `type: "organization"`

    Kind of resource the permission applies to.

    default: organization

  - `organization_id: string`

    UUID of the organization the permission applies to.

### Beta RBAC Role Permission

- `BetaRBACRolePermission object`
  - `type: "rbac_role_permission"`

    Object type.

    For RBAC Role Permissions, this is always `"rbac_role_permission"`.

    default: rbac_role_permission

  - `action: string`

    Action the permission grants on the resource.

    The vocabulary follows the resource: an `organization` grant carries a
    product-feature entitlement (for example `chat`), an admin-panel
    permission entitlement (`permission_*`), or a blanket capability-access
    mode — `capability_access_all` grants every product-feature entitlement
    except `inference_hooks_inspection`, which a role holds only through its
    own row, and `capability_access_all_ga` grants the subset of those for
    stable features as it stands at permission-check time; neither mode grants
    model-access entitlements. A consumer enumerating a role's per-feature grants should
    treat a blanket row as granting every product-feature entitlement it
    covers, or it will under-report the role's effective access. A `connector_tool` grant carries
    a tool-access action (`use` or `always_allow`); a `connector_scope` grant
    carries the scope action `grant` (the role may receive the named OAuth
    scope when tokens are minted for the connector); `connector` and
    `all_connectors` grants carry a tool-access action, the scope action, or
    an authentication-method action (`interactive` or `managed`).

  - `resource: BetaRBACOrganizationPermissionResource or BetaRBACConnectorToolPermissionResource or BetaRBACConnectorScopePermissionResource or 2 more`

    What the permission applies to.

    A tagged union: `type` names the kind of resource and determines which
    identifier fields are present.

    - `BetaRBACOrganizationPermissionResource object`, described above
    - `BetaRBACConnectorToolPermissionResource object`, described above
    - `BetaRBACConnectorScopePermissionResource object`, described above
    - `BetaRBACConnectorPermissionResource object`, described above
    - `BetaRBACAllConnectorsPermissionResource object`
      - `type: "all_connectors"`

        Kind of resource the permission applies to.

        default: all_connectors
