---
title: "Create Action URL (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/user_profiles/action_urls/create
description: "POST /v1/user_profiles/{user_profile_id}/action_urls"
updated: 2026-12-16
---

# Create Action URL (Beta)

**POST** `/v1/user_profiles/{user_profile_id}/action_urls`

Create a link that sends the profile's end customer to the Verification Portal.

See [Send an end customer a link to the Verification Portal](../../../../api-guides/manage-claude/user-profiles-verification-portal.md) for when to create the link and what the end customer sees.

## Path parameters

- `user_profile_id: string`

  The ID of the user profile the action is for (`uprof_...`).

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../../versioning.md).

- `"anthropic-beta": optional array of AnthropicBeta`

  Optional header to specify the beta version(s) you want to use.

  All values: [Anthropic Beta](../../../beta.md#anthropic-beta)

- `"anthropic-workspace-id": optional string`

  Optional header to select the Workspace for this request. The value is a Workspace ID (for example, `wrkspc_011CZkZaBF1tNoB5wlCeusgy`).

  Only needed for credentials that can act on more than one Workspace. A credential that belongs to a specific Workspace may omit it; if sent, it must match that Workspace.

## Body parameters

- `action: BetaUserProfileAction`

  The action that the person who opens the URL takes.

  - `BetaUserProfileEnrollEndUserAction object`

    The end-user that the profile represents enrolls in a program.

    - `type: "enroll_end_user"`

## Returns

- `BetaUserProfileActionURL object`

  A URL to give to the person who takes the requested action.

  - `type: "user_profile_action_url"`

    Object type. Always `user_profile_action_url`.

  - `expires_at: string`

    When the URL stops working, in RFC 3339 format.

    format: date-time

  - `url: string`

    The URL to give to the person who takes the action. Anyone who holds it can open it until `expires_at`.

## Example

```bash
curl https://api.anthropic.com/v1/user_profiles/$USER_PROFILE_ID/action_urls \
    -H 'Content-Type: application/json' \
    -H 'anthropic-version: 2026-10-21' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY" \
    -d '{
          "action": {
            "type": "enroll_end_user"
          }
        }'
```

### Response (200)

```json
{
  "expires_at": "2026-03-15T10:15:00Z",
  "type": "user_profile_action_url",
  "url": "https://platform.claude.com/user-profiles/enrollment/M3J0bGJxZ2ppMnptbnB1"
}
```

## Example (Google Cloud, Anthropic managed)

```bash
curl https://claude.googleapis.com/v1/projects/$ANTHROPIC_GOOGLE_CLOUD_PROJECT/locations/global/claudeOrganization/invoke/v1/user_profiles/$USER_PROFILE_ID/action_urls \
    -H 'Content-Type: application/json' \
    -H 'anthropic-version: 2026-10-21' \
    -H "Authorization: Bearer $(gcloud auth application-default print-access-token)" \
    -d '{
          "action": {
            "type": "enroll_end_user"
          }
        }'
```
