---
title: "Get Project Tags (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/apps/projects/tags/retrieve
description: "GET /v1/organizations/apps/projects/{claude_project_id}/tags"
---

# Get Project Tags (Beta)

**GET** `/v1/organizations/apps/projects/{claude_project_id}/tags`

Retrieve a project's tags.

Not every project can have tags. See [Which projects can have tags](../../../../../../api-guides/manage-claude/project-tags.md#which-projects-can-have-tags).

**Accepted credentials:** an organization-level Admin API key with the `read:project_tags` scope.

Every request must include the beta header `anthropic-beta: ce-project-tags-2026-10-09`. The SDKs and the `ant` CLI send it for you. A request without it, or from an organization that doesn't have access to project tags, returns `404`. The Admin API for project tags is in beta for eligible Claude Enterprise organizations. See [Before you begin](../../../../../../api-guides/manage-claude/project-tags.md#before-you-begin).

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

- `sandbox_egress_restricted` (HTTP status 403)

  The request came from a Claude sandbox with restricted network access, which is not allowed to make this request. Send it from outside the sandbox, or from a sandbox with unrestricted network access.

## Example

```bash
curl https://api.anthropic.com/v1/organizations/apps/projects/$CLAUDE_PROJECT_ID/tags \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: ce-project-tags-2026-10-09' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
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
