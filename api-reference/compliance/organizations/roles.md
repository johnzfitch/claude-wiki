---
title: "Roles"
source_url: https://platform.claude.com/docs/en/api/compliance/organizations/roles
description: "List Compliance Roles, Permissions, Get Compliance Role"
---

# Roles

## List Compliance Roles

**GET** `/v1/compliance/organizations/{org_uuid}/roles`

List Compliance Roles

[Parameters, response and examples](roles/list.md)

## Get Compliance Role

**GET** `/v1/compliance/organizations/{org_uuid}/roles/{role_id}`

Get Compliance Role

[Parameters, response and examples](roles/retrieve.md)

## Domain types

### Role Retrieve Response

- `RoleRetrieveResponse object`

  Role information for compliance responses.

  Fields: see [Get Compliance Role](roles/retrieve.md).

### Role List Response

- `RoleListResponse object`

  Role information for compliance responses.

  Fields: see [List Compliance Roles](roles/list.md).

## Roles › Permissions

### List Compliance Role Permissions

**GET** `/v1/compliance/organizations/{org_uuid}/roles/{role_id}/permissions`

List Compliance Role Permissions

[Parameters, response and examples](roles/permissions/list.md)
