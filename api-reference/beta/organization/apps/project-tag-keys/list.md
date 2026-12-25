---
title: "List Project Tag Keys (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/apps/project_tag_keys/list
description: "GET /v1/organizations/apps/project_tag_keys"
---

# List Project Tag Keys (Beta)

**GET** `/v1/organizations/apps/project_tag_keys`

List the organization's tag keys, newest first.

**Accepted credentials:** an organization-level Admin API key with the `read:project_tags` scope.

Every request must include the beta header `anthropic-beta: ce-project-tags-2026-10-09`. The SDKs and the `ant` CLI send it for you. A request without it, or from an organization that doesn't have access to project tags, returns `404`. The Admin API for project tags is in beta for eligible Claude Enterprise organizations. See [Before you begin](../../../../../api-guides/manage-claude/project-tags.md#before-you-begin).

## Query parameters

- `include_archived: optional boolean`

  Whether to include archived tag keys. Defaults to `false`.

  default: false

- `limit: optional number`

  Number of items to return per page.

  Defaults to `20`. Ranges from `1` to `1000`.

  default: 20, minimum: 1, maximum: 1000

- `page: optional string`

  Cursor from the previous response's `next_page`. Send it with the same `include_archived` as that request. Otherwise, the request returns `400`.

  maxLength: 1024

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../../../versioning.md).

- `"anthropic-beta": array of AnthropicBeta`

  This endpoint is in beta: requests must send `ce-project-tags-2026-10-09` in this header.

  All values: [Anthropic Beta](../../../../beta.md#anthropic-beta)

## Returns

- `data: array of BetaProjectTagKey`

  Tag keys on this page, newest first.

  - `type: "project_tag_key"`

    Object type. Always `project_tag_key`.

    default: project_tag_key

  - `id: string`

    ID of the tag key (prefixed `tkey_`).

  - `allow_any_value: boolean`

    Whether a project can be given a value that is not on the key's list. If `true`, it can be given any valid value except the key's archived listed values. If `false`, it can be given only the key's active listed values.

  - `allow_on_chats_and_sessions: boolean`

    Whether the tag key is also allowed on chats and sessions. Always `false` while the key is archived.

  - `archived_at: string or null`

    RFC 3339 datetime at which the tag key was archived, or `null` while it is active.

    format: date-time

  - `created_at: string`

    RFC 3339 datetime at which the tag key was created.

    format: date-time

  - `key: string`

    The key's name, as it appears in a project's `tags`.

- `next_page: string or null`

  Opaque cursor for the next page, or `null` if there are no more results. Pass it as `page`.

## Errors

Any method can also return the general [HTTP errors](../../../../errors.md).

Each code below is the value of `error.details.error_code` in the response body.

- `sandbox_egress_restricted` (HTTP status 403)

  The request came from a Claude sandbox with restricted network access, which is not allowed to make this request. Send it from outside the sandbox, or from a sandbox with unrestricted network access.

## Example

```bash
curl https://api.anthropic.com/v1/organizations/apps/project_tag_keys \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: ce-project-tags-2026-10-09' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

### Response (200)

```json
{
  "data": [
    {
      "id": "id",
      "allow_any_value": true,
      "allow_on_chats_and_sessions": true,
      "archived_at": "2019-12-27T18:11:19.117Z",
      "created_at": "2019-12-27T18:11:19.117Z",
      "key": "key",
      "type": "project_tag_key"
    }
  ],
  "next_page": "next_page"
}
```
