---
title: "Groups"
source_url: https://platform.claude.com/docs/en/api/compliance/groups
description: "List Compliance Groups, Members, Get Compliance Group"
---

# Groups

## List Compliance Groups

**GET** `/v1/compliance/groups`

List Compliance Groups

[Parameters, response and examples](groups/list.md)

## Get Compliance Group

**GET** `/v1/compliance/groups/{group_id}`

Get Compliance Group

[Parameters, response and examples](groups/retrieve.md)

## Domain types

### Group Retrieve Response

- `GroupRetrieveResponse object`

  Group information for compliance responses.

  Fields: see [Get Compliance Group](groups/retrieve.md).

### Group List Response

- `GroupListResponse object`

  Group information for compliance responses.

  Fields: see [List Compliance Groups](groups/list.md).

## Groups › Members

### List Compliance Group Members

**GET** `/v1/compliance/groups/{group_id}/members`

List Compliance Group Members

[Parameters, response and examples](groups/members/list.md)
