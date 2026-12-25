---
title: "User Preferences"
source_url: https://platform.claude.com/docs/en/api/compliance/organizations/user_preferences
description: "List organization members' personal preferences"
---

# User Preferences

## List organization members' personal preferences

**GET** `/v1/compliance/organizations/{org_uuid}/user_preferences`

This endpoint is in beta.

List the personal preferences of an organization's current members.

Returns each member's "Instructions for Claude" and Cowork "Global
instructions" text. Both are account-level settings: the same text is
returned under every Enterprise organization the member belongs to.
Any other organization, such as a Console organization or one on the
Team plan, returns a 404. Members are
listed in the order they joined the organization, oldest first; use
`limit` and `page` to paginate. A page may hold fewer than `limit`
rows, or none at all, without being the last page: the server bounds
the work it does per request. Follow `next_page` until it is `null`.

[Parameters, response and examples](user-preferences/list.md)

## Domain types

### User Preference List Response

- `UserPreferenceListResponse object`

  The personal preferences a member of the organization has written in their settings.

  Fields: see [List organization members' personal preferences](user-preferences/list.md).
