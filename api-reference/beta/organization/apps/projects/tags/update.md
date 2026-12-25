---
title: "Update Project Tags (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/apps/projects/tags/update
description: "POST /v1/organizations/apps/projects/{claude_project_id}/tags"
---

# Update Project Tags (Beta)

**POST** `/v1/organizations/apps/projects/{claude_project_id}/tags`

Set or remove a project's tags, merging the changes into the tags it has. Values for keys you don't name are kept.

Not every project can have tags. See [Which projects can have tags](../../../../../../api-guides/manage-claude/project-tags.md#which-projects-can-have-tags).

A tag set with an upgraded project's classic ID stays on the classic project and doesn't reach the upgraded project.

On the project that the request names, all of the changes apply, or none do. A project can have values for at most 16 tag keys, archived keys included. The limit applies to the result, so one request can remove a tag and add another.

**Accepted credentials:** an organization-level Admin API key with the `write:project_tags` scope.

Every request must include the beta header `anthropic-beta: ce-project-tags-2026-10-09`. The SDKs and the `ant` CLI send it for you. A request without it, or from an organization that doesn't have access to project tags, returns `404`. The Admin API for project tags is in beta for eligible Claude Enterprise organizations. See [Before you begin](../../../../../../api-guides/manage-claude/project-tags.md#before-you-begin).

A write that returns `503` may have applied. Retrying it is safe.

## Path parameters

- `claude_project_id: string`

  ID of the project. Treat it as an opaque string. These endpoints don't list projects. To get the ID, see [Find a project's ID](../../../../../../api-guides/manage-claude/project-tags.md#find-a-projects-id).

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../../../../versioning.md).

- `"anthropic-beta": array of AnthropicBeta`

  This endpoint is in beta: requests must send `ce-project-tags-2026-10-09` in this header.

  All values: [Anthropic Beta](../../../../../beta.md#anthropic-beta)

## Body parameters

- `tags: map[string]`

  Changes to merge into the project's tags, at most 64 tag keys. Each name must match a tag key's `key` exactly, including letter case. A string of 1 to 256 characters sets or replaces the tag key's value, and `null` removes it. Tag keys that you don't name keep their values, and `{}` changes nothing.

## Returns

- `BetaProjectTags object`

  A project's tags.

  - `type: "project_tags"`

    Object type. Always `project_tags`.

    default: project_tags

  - `claude_project_id: string`

    The project's ID. Treat it as an opaque string.

  - `tags: map[string]`

    The project's tags. Each name is a tag key's `key`, and each value is the project's value for that key. Archived keys are included. A key with no value is absent, and the object is empty when the project has no tags.

## Errors

Any method can also return the general [HTTP errors](../../../../../errors.md).

Each code below is the value of `error.details.error_code` in the response body.

- `invalid_tag_value` (HTTP status 400)

  A tag value is not a string of 1 to 256 characters with no leading or trailing whitespace, no `anthropic:` prefix in any letter case, and no control, line-break, invisible or blank-looking characters. A project's tags also take `null`, which removes a key's value.

- `tag_key_archived` (HTTP status 400)

  The tag key is archived. Values cannot be added to it, and a project's value for it can only be removed or sent back unchanged.

- `tag_value_archived` (HTTP status 400)

  The tag key accepts any value except the archived values on its list, and this is one of them, so only a project that already has it can keep it. Use another value.

- `tag_value_not_on_list` (HTTP status 400)

  The tag key accepts only its active listed values, or the value the project already has. Add the value to the list first; an archived value must be made active again in claude.ai's settings.

- `too_many_unlisted_tag_values` (HTTP status 400)

  The tag key accepts any value and has reached its limit of different values that are not on its list. Use a value it has had before, use another tag key, or have an owner switch it to a list in claude.ai's settings and add the value to the list.

- `unknown_tag_key` (HTTP status 400)

  A key in `tags` does not exactly match the name of one of the organization's tag keys (case-sensitive).

- `sandbox_egress_restricted` (HTTP status 403)

  The request came from a Claude sandbox with restricted network access, which is not allowed to make this request. Send it from outside the sandbox, or from a sandbox with unrestricted network access.

## Example

```bash
curl https://api.anthropic.com/v1/organizations/apps/projects/$CLAUDE_PROJECT_ID/tags \
    -H 'Content-Type: application/json' \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: ce-project-tags-2026-10-09' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY" \
    -d '{
          "tags": {
            "foo": "x"
          }
        }'
```

### Response (200)

```json
{
  "claude_project_id": "claude_project_id",
  "tags": {
    "foo": "string"
  },
  "type": "project_tags"
}
```
