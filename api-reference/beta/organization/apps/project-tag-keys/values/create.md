---
title: "Add Project Tag Value (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/apps/project_tag_keys/values/create
description: "POST /v1/organizations/apps/project_tag_keys/{project_tag_key_id}/values"
---

# Add Project Tag Value (Beta)

**POST** `/v1/organizations/apps/project_tag_keys/{project_tag_key_id}/values`

Add a value to a tag key's list. A value that's already on the list is returned unchanged. If it's archived, it stays archived, so check `archived_at` in the response.

If the key's `allow_any_value` is `true`, the request returns a `400` with error code `tag_key_not_list`. If the key is archived, it returns a `400` with error code `tag_key_archived`.

**Accepted credentials:** an organization-level Admin API key with the `write:project_tags` scope.

Every request must include the beta header `anthropic-beta: ce-project-tags-2026-10-09`. The SDKs and the `ant` CLI send it for you. A request without it, or from an organization that doesn't have access to project tags, returns `404`. The Admin API for project tags is in beta for eligible Claude Enterprise organizations. See [Before you begin](../../../../../../api-guides/manage-claude/project-tags.md#before-you-begin).

A write that returns `503` may have applied. Retrying it is safe.

## Path parameters

- `project_tag_key_id: string`

  ID of the tag key (prefixed `tkey_`).

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../../../../versioning.md).

- `"anthropic-beta": array of AnthropicBeta`

  This endpoint is in beta: requests must send `ce-project-tags-2026-10-09` in this header.

  All values: [Anthropic Beta](../../../../../beta.md#anthropic-beta)

## Body parameters

- `value: string`

  The value to add, 1 to 256 characters. A value that's already on the list, compared exactly and case-sensitively, is returned unchanged. If it's archived, it stays archived, so check `archived_at` in the response.

  minLength: 1, maxLength: 256

## Returns

- `BetaProjectTagValue object`

  One of a tag key's listed values.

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

## Errors

Any method can also return the general [HTTP errors](../../../../../errors.md).

Each code below is the value of `error.details.error_code` in the response body.

- `invalid_tag_value` (HTTP status 400)

  A tag value is not a string of 1 to 256 characters with no leading or trailing whitespace, no `anthropic:` prefix in any letter case, and no control, line-break, invisible or blank-looking characters. A project's tags also take `null`, which removes a key's value.

- `tag_key_archived` (HTTP status 400)

  The tag key is archived. Values cannot be added to it, and a project's value for it can only be removed or sent back unchanged.

- `tag_key_not_list` (HTTP status 400)

  The tag key accepts any value, so this API does not list its values or add values to it. An owner can switch it to a list in claude.ai's settings.

- `too_many_listed_tag_values` (HTTP status 400)

  The tag key already has the maximum number of active values on its list. Archive values in claude.ai's settings first.

- `sandbox_egress_restricted` (HTTP status 403)

  The request came from a Claude sandbox with restricted network access, which is not allowed to make this request. Send it from outside the sandbox, or from a sandbox with unrestricted network access.

## Example

```bash
curl https://api.anthropic.com/v1/organizations/apps/project_tag_keys/$PROJECT_TAG_KEY_ID/values \
    -H 'Content-Type: application/json' \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: ce-project-tags-2026-10-09' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY" \
    -d '{
          "value": "x"
        }'
```

### Response (200)

```json
{
  "archived_at": "2019-12-27T18:11:19.117Z",
  "created_at": "2019-12-27T18:11:19.117Z",
  "project_tag_key_id": "project_tag_key_id",
  "type": "project_tag_value",
  "value": "value"
}
```
