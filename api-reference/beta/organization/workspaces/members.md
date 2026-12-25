---
title: "Members (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/workspaces/members
description: "Create Workspace Member, List Workspace Members, Delete Workspace Member, Get Workspace Member, Update Workspace Member"
---

# Members (Beta)

## List Workspace Members

**GET** `/v1/organizations/workspaces/{workspace_id}/members`

List Workspace Members

[Parameters, response and examples](members/list.md)

## Create Workspace Member

**POST** `/v1/organizations/workspaces/{workspace_id}/members`

Create Workspace Member

[Parameters, response and examples](members/add.md)

## Get Workspace Member

**GET** `/v1/organizations/workspaces/{workspace_id}/members/{user_id}`

Get Workspace Member

[Parameters, response and examples](members/retrieve.md)

## Update Workspace Member

**POST** `/v1/organizations/workspaces/{workspace_id}/members/{user_id}`

Update Workspace Member

[Parameters, response and examples](members/update.md)

## Delete Workspace Member

**DELETE** `/v1/organizations/workspaces/{workspace_id}/members/{user_id}`

Delete Workspace Member

[Parameters, response and examples](members/remove.md)

## Domain types

### Member Remove Response

- `MemberRemoveResponse object`

  Fields: see [Delete Workspace Member (Beta)](members/remove.md).
