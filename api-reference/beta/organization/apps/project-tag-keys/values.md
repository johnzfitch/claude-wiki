---
title: "Values (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/apps/project_tag_keys/values
description: "Add Project Tag Value, List Project Tag Values"
---

# Values (Beta)

## List Project Tag Values

**GET** `/v1/organizations/apps/project_tag_keys/{project_tag_key_id}/values`

List the values on a tag key's list, ordered by their lower-case form.

If the key's `allow_any_value` is `true`, the request returns a `400` with error code `tag_key_not_list`, even if the key still has a list from before it was switched to allow any value.

**Accepted credentials:** an organization-level Admin API key with the `read:project_tags` scope.

Every request must include the beta header `anthropic-beta: ce-project-tags-2026-10-09`. The SDKs and the `ant` CLI send it for you. A request without it, or from an organization that doesn't have access to project tags, returns `404`. The Admin API for project tags is in beta for eligible Claude Enterprise organizations. See [Before you begin](../../../../../api-guides/manage-claude/project-tags.md#before-you-begin).

[Parameters, response and examples](values/list.md)

## Add Project Tag Value

**POST** `/v1/organizations/apps/project_tag_keys/{project_tag_key_id}/values`

Add a value to a tag key's list. A value that's already on the list is returned unchanged. If it's archived, it stays archived, so check `archived_at` in the response.

If the key's `allow_any_value` is `true`, the request returns a `400` with error code `tag_key_not_list`. If the key is archived, it returns a `400` with error code `tag_key_archived`.

**Accepted credentials:** an organization-level Admin API key with the `write:project_tags` scope.

Every request must include the beta header `anthropic-beta: ce-project-tags-2026-10-09`. The SDKs and the `ant` CLI send it for you. A request without it, or from an organization that doesn't have access to project tags, returns `404`. The Admin API for project tags is in beta for eligible Claude Enterprise organizations. See [Before you begin](../../../../../api-guides/manage-claude/project-tags.md#before-you-begin).

A write that returns `503` may have applied. Retrying it is safe.

[Parameters, response and examples](values/create.md)

## Domain types

### Beta Project Tag Value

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
