---
title: "Tags (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/apps/projects/tags
description: "Get Project Tags, Update Project Tags"
---

# Tags (Beta)

## Get Project Tags

**GET** `/v1/organizations/apps/projects/{claude_project_id}/tags`

Retrieve a project's tags.

Not every project can have tags. See [Which projects can have tags](../../../../../api-guides/manage-claude/project-tags.md#which-projects-can-have-tags).

**Accepted credentials:** an organization-level Admin API key with the `read:project_tags` scope.

Every request must include the beta header `anthropic-beta: ce-project-tags-2026-10-09`. The SDKs and the `ant` CLI send it for you. A request without it, or from an organization that doesn't have access to project tags, returns `404`. The Admin API for project tags is in beta for eligible Claude Enterprise organizations. See [Before you begin](../../../../../api-guides/manage-claude/project-tags.md#before-you-begin).

[Parameters, response and examples](tags/retrieve.md)

## Update Project Tags

**POST** `/v1/organizations/apps/projects/{claude_project_id}/tags`

Set or remove a project's tags, merging the changes into the tags it has. Values for keys you don't name are kept.

Not every project can have tags. See [Which projects can have tags](../../../../../api-guides/manage-claude/project-tags.md#which-projects-can-have-tags).

A tag set with an upgraded project's classic ID stays on the classic project and doesn't reach the upgraded project.

On the project that the request names, all of the changes apply, or none do. A project can have values for at most 16 tag keys, archived keys included. The limit applies to the result, so one request can remove a tag and add another.

**Accepted credentials:** an organization-level Admin API key with the `write:project_tags` scope.

Every request must include the beta header `anthropic-beta: ce-project-tags-2026-10-09`. The SDKs and the `ant` CLI send it for you. A request without it, or from an organization that doesn't have access to project tags, returns `404`. The Admin API for project tags is in beta for eligible Claude Enterprise organizations. See [Before you begin](../../../../../api-guides/manage-claude/project-tags.md#before-you-begin).

A write that returns `503` may have applied. Retrying it is safe.

[Parameters, response and examples](tags/update.md)

## Domain types

### Beta Project Tags

- `BetaProjectTags object`

  A project's tags.

  - `type: "project_tags"`

    Object type. Always `project_tags`.

    default: project_tags

  - `claude_project_id: string`

    The project's ID. Treat it as an opaque string.

  - `tags: map[string]`

    The project's tags. Each name is a tag key's `key`, and each value is the project's value for that key. Archived keys are included. A key with no value is absent, and the object is empty when the project has no tags.
