---
title: "Action URLs"
source_url: https://platform.claude.com/docs/en/api/user_profiles/action_urls
description: "Create Action URL"
---

# Action URLs

## Create Action URL

**POST** `/v1/user_profiles/{user_profile_id}/action_urls`

Create a link that sends the profile's end customer to the Verification Portal.

See [Send an end customer a link to the Verification Portal](../../api-guides/manage-claude/user-profiles-verification-portal.md) for when to create the link and what the end customer sees.

[Parameters, response and examples](action-urls/create.md)

## Domain types

### User Profile Action

- `UserProfileAction = UserProfileEnrollEndUserAction`

  The action that the person who opens the URL takes, discriminated by `type`.

  - `UserProfileEnrollEndUserAction object`

    The end-user that the profile represents enrolls in a program.

    - `type: "enroll_end_user"`

### User Profile Action URL

- `UserProfileActionURL object`

  A URL to give to the person who takes the requested action.

  - `type: "user_profile_action_url"`

    Object type. Always `user_profile_action_url`.

  - `expires_at: string`

    When the URL stops working, in RFC 3339 format.

    format: date-time

  - `url: string`

    The URL to give to the person who takes the action. Anyone who holds it can open it until `expires_at`.

### User Profile Enroll End User Action

- `UserProfileEnrollEndUserAction object`

  The end-user that the profile represents enrolls in a program.

  - `type: "enroll_end_user"`
