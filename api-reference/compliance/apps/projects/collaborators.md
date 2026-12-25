---
title: "Collaborators"
source_url: https://platform.claude.com/docs/en/api/compliance/apps/projects/collaborators
description: "List project collaborators"
---

# Collaborators

## List project collaborators

**GET** `/v1/compliance/apps/projects/{project_id}/collaborators`

List the users, groups, and organization-wide grants on a project.

Each entry represents one active role assignment on the project. Principals
are returned as a discriminated union on `type` — an individual user, an
RBAC group, the whole organization, or all holders of an organization-level
role.

[Parameters, response and examples](collaborators/list.md)

## Domain types

### Collaborator List Response

- `CollaboratorListResponse = User or Group or Organization or OrganizationRole`

  Fields: see [List project collaborators](collaborators/list.md).
