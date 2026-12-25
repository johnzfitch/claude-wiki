---
title: "Project Tag Keys (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/apps/project_tag_keys
description: "List Project Tag Keys, Get Project Tag Key, Values"
---

# Project Tag Keys (Beta)

## List Project Tag Keys

**GET** `/v1/organizations/apps/project_tag_keys`

List the organization's tag keys, newest first.

**Accepted credentials:** an organization-level Admin API key with the `read:project_tags` scope.

Every request must include the beta header `anthropic-beta: ce-project-tags-2026-10-09`. The SDKs and the `ant` CLI send it for you. A request without it, or from an organization that doesn't have access to project tags, returns `404`. The Admin API for project tags is in beta for eligible Claude Enterprise organizations. See [Before you begin](../../../../api-guides/manage-claude/project-tags.md#before-you-begin).

[Parameters, response and examples](project-tag-keys/list.md)

## Get Project Tag Key

**GET** `/v1/organizations/apps/project_tag_keys/{project_tag_key_id}`

Retrieve a tag key, archived or not.

**Accepted credentials:** an organization-level Admin API key with the `read:project_tags` scope.

Every request must include the beta header `anthropic-beta: ce-project-tags-2026-10-09`. The SDKs and the `ant` CLI send it for you. A request without it, or from an organization that doesn't have access to project tags, returns `404`. The Admin API for project tags is in beta for eligible Claude Enterprise organizations. See [Before you begin](../../../../api-guides/manage-claude/project-tags.md#before-you-begin).

[Parameters, response and examples](project-tag-keys/retrieve.md)

## Domain types

### Beta Project Tag Key

- `BetaProjectTagKey object`

  One tag key the organization defined in claude.ai.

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

### Beta Tag Key Archived Error Details

- `BetaTagKeyArchivedErrorDetails object`
  - `error_code: "tag_key_archived"`

### Beta Tag Key Not List Error Details

- `BetaTagKeyNotListErrorDetails object`
  - `error_code: "tag_key_not_list"`

### Beta Tag Value Archived Error Details

- `BetaTagValueArchivedErrorDetails object`
  - `error_code: "tag_value_archived"`

### Beta Tag Value Not On List Error Details

- `BetaTagValueNotOnListErrorDetails object`
  - `error_code: "tag_value_not_on_list"`

### Beta Too Many Listed Tag Values Error Details

- `BetaTooManyListedTagValuesErrorDetails object`
  - `error_code: "too_many_listed_tag_values"`

### Beta Too Many Unlisted Tag Values Error Details

- `BetaTooManyUnlistedTagValuesErrorDetails object`
  - `error_code: "too_many_unlisted_tag_values"`

### Beta Unknown Tag Key Error Details

- `BetaUnknownTagKeyErrorDetails object`
  - `error_code: "unknown_tag_key"`

## Errors

### tag_key_archived

HTTP status 400

- `error_code: "tag_key_archived"`

  The tag key is archived. Values cannot be added to it, and a project's value for it can only be removed or sent back unchanged.

  - `details: BetaTagKeyArchivedErrorDetails`
    - `error_code: "tag_key_archived"`

### tag_key_not_list

HTTP status 400

- `error_code: "tag_key_not_list"`

  The tag key accepts any value, so this API does not list its values or add values to it. An owner can switch it to a list in claude.ai's settings.

  - `details: BetaTagKeyNotListErrorDetails`
    - `error_code: "tag_key_not_list"`

### tag_value_archived

HTTP status 400

- `error_code: "tag_value_archived"`

  The tag key accepts any value except the archived values on its list, and this is one of them, so only a project that already has it can keep it. Use another value.

  - `details: BetaTagValueArchivedErrorDetails`
    - `error_code: "tag_value_archived"`

### tag_value_not_on_list

HTTP status 400

- `error_code: "tag_value_not_on_list"`

  The tag key accepts only its active listed values, or the value the project already has. Add the value to the list first; an archived value must be made active again in claude.ai's settings.

  - `details: BetaTagValueNotOnListErrorDetails`
    - `error_code: "tag_value_not_on_list"`

### too_many_listed_tag_values

HTTP status 400

- `error_code: "too_many_listed_tag_values"`

  The tag key already has the maximum number of active values on its list. Archive values in claude.ai's settings first.

  - `details: BetaTooManyListedTagValuesErrorDetails`
    - `error_code: "too_many_listed_tag_values"`

### too_many_unlisted_tag_values

HTTP status 400

- `error_code: "too_many_unlisted_tag_values"`

  The tag key accepts any value and has reached its limit of different values that are not on its list. Use a value it has had before, use another tag key, or have an owner switch it to a list in claude.ai's settings and add the value to the list.

  - `details: BetaTooManyUnlistedTagValuesErrorDetails`
    - `error_code: "too_many_unlisted_tag_values"`

### unknown_tag_key

HTTP status 400

- `error_code: "unknown_tag_key"`

  A key in `tags` does not exactly match the name of one of the organization's tag keys (case-sensitive).

  - `details: BetaUnknownTagKeyErrorDetails`
    - `error_code: "unknown_tag_key"`

## Project Tag Keys › Values

### List Project Tag Values

**GET** `/v1/organizations/apps/project_tag_keys/{project_tag_key_id}/values`

List the values on a tag key's list, ordered by their lower-case form.

If the key's `allow_any_value` is `true`, the request returns a `400` with error code `tag_key_not_list`, even if the key still has a list from before it was switched to allow any value.

**Accepted credentials:** an organization-level Admin API key with the `read:project_tags` scope.

Every request must include the beta header `anthropic-beta: ce-project-tags-2026-10-09`. The SDKs and the `ant` CLI send it for you. A request without it, or from an organization that doesn't have access to project tags, returns `404`. The Admin API for project tags is in beta for eligible Claude Enterprise organizations. See [Before you begin](../../../../api-guides/manage-claude/project-tags.md#before-you-begin).

[Parameters, response and examples](project-tag-keys/values/list.md)

### Add Project Tag Value

**POST** `/v1/organizations/apps/project_tag_keys/{project_tag_key_id}/values`

Add a value to a tag key's list. A value that's already on the list is returned unchanged. If it's archived, it stays archived, so check `archived_at` in the response.

If the key's `allow_any_value` is `true`, the request returns a `400` with error code `tag_key_not_list`. If the key is archived, it returns a `400` with error code `tag_key_archived`.

**Accepted credentials:** an organization-level Admin API key with the `write:project_tags` scope.

Every request must include the beta header `anthropic-beta: ce-project-tags-2026-10-09`. The SDKs and the `ant` CLI send it for you. A request without it, or from an organization that doesn't have access to project tags, returns `404`. The Admin API for project tags is in beta for eligible Claude Enterprise organizations. See [Before you begin](../../../../api-guides/manage-claude/project-tags.md#before-you-begin).

A write that returns `503` may have applied. Retrying it is safe.

[Parameters, response and examples](project-tag-keys/values/create.md)
