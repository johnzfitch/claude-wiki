---
title: "List Project Tag Values (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/apps/project_tag_keys/values/list
description: "GET /v1/organizations/apps/project_tag_keys/{project_tag_key_id}/values"
---

# List Project Tag Values (Beta)

**GET** `/v1/organizations/apps/project_tag_keys/{project_tag_key_id}/values`

List the values on a tag key's list, ordered by their lower-case form.

If the key's `allow_any_value` is `true`, the request returns a `400` with error code `tag_key_not_list`, even if the key still has a list from before it was switched to allow any value.

**Accepted credentials:** an organization-level Admin API key with the `read:project_tags` scope.

Every request must include the beta header `anthropic-beta: ce-project-tags-2026-10-09`. The SDKs and the `ant` CLI send it for you. A request without it, or from an organization that doesn't have access to project tags, returns `404`. The Admin API for project tags is in beta for eligible Claude Enterprise organizations. See [Before you begin](../../../../../../api-guides/manage-claude/project-tags.md#before-you-begin).

## Path parameters

- `project_tag_key_id: string`

  ID of the tag key (prefixed `tkey_`).

## Query parameters

- `include_archived: optional boolean`

  Whether to include archived values. Defaults to `false`.

  default: false

- `limit: optional number`

  Number of items to return per page.

  Defaults to `20`. Ranges from `1` to `100`.

  default: 20, minimum: 1, maximum: 100

- `page: optional string`

  Cursor from the previous response's `next_page`. Send it with the same `include_archived` and `prefix` as that request. Otherwise, the request returns `400`.

  maxLength: 48000

- `prefix: optional string`

  Only return values that begin with this text, ignoring letter case. Must be 1 to 256 characters.

  minLength: 1, maxLength: 256

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../../../../versioning.md).

- `"anthropic-beta": array of AnthropicBeta`

  This endpoint is in beta: requests must send `ce-project-tags-2026-10-09` in this header.

  All values: [Anthropic Beta](../../../../../beta.md#anthropic-beta)

## Returns

- `data: array of BetaProjectTagValue`

  Listed values on this page, ordered by their lower-case form.

  - `type: "project_tag_value"`

    Object type. Always `project_tag_value`.

    default: project_tag_value

  - `archived_at: string or null`

    RFC 3339 datetime at which the value was archived, or `null` while it is active.

    format: date-time

  - `created_at: string`

    RFC 3339 datetime at which the tag key first had this value, whether it was added to the list or set on a project.

    format: date-time

  - `project_tag_key_id: string`

    ID of the tag key the value belongs to (prefixed `tkey_`).

  - `value: string`

    The value's text. Unique within its tag key and matched exactly, including letter case.

- `next_page: string or null`

  Opaque cursor for the next page, or `null` if there are no more results. Pass it as `page`.

## Errors

Any method can also return the general [HTTP errors](../../../../../errors.md).

Each code below is the value of `error.details.error_code` in the response body.

- `tag_key_not_list` (HTTP status 400)

  The tag key accepts any value, so this API does not list its values or add values to it. An owner can switch it to a list in claude.ai's settings.

- `sandbox_egress_restricted` (HTTP status 403)

  The request came from a Claude sandbox with restricted network access, which is not allowed to make this request. Send it from outside the sandbox, or from a sandbox with unrestricted network access.

## Example

```bash
curl https://api.anthropic.com/v1/organizations/apps/project_tag_keys/$PROJECT_TAG_KEY_ID/values \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: ce-project-tags-2026-10-09' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

### Response (200)

```json
{
  "data": [
    {
      "archived_at": "2019-12-27T18:11:19.117Z",
      "created_at": "2019-12-27T18:11:19.117Z",
      "project_tag_key_id": "project_tag_key_id",
      "type": "project_tag_value",
      "value": "value"
    }
  ],
  "next_page": "next_page"
}
```
