---
title: "Get Bundle Repositories (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/claude_tag/bundles/repositories/retrieve
description: "GET /v1/organizations/claude_tag/bundles/{bundle_id}/repositories"
---

# Get Bundle Repositories (Beta)

**GET** `/v1/organizations/claude_tag/bundles/{bundle_id}/repositories`

Get the GitHub repositories a Bundle grants Claude write access or read-only access to, by their current names. Access to a personal account's repositories and access that Claude's GitHub App cannot use now are not returned.

## Path parameters

- `bundle_id: string`

  The Bundle's identifier, starting with `capp_`.

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../../../../versioning.md).

- `"anthropic-beta": optional array of AnthropicBeta`

  This endpoint is in beta: requests must send `experimental-claude-tag-2026-10-21` in this header.

  All values: [Anthropic Beta](../../../../../beta.md#anthropic-beta)

## Returns

- `BetaClaudeTagBundleRepositories object`

  The GitHub repositories a Bundle grants Claude write access or read-only access to.

  - `type: "bundle_repositories"`
  - `bundle_id: string`

    The Bundle's identifier, starting with `capp_`.

  - `read_only_repositories: array of string`

    The repositories with read-only access, spelled and sorted like `repositories`. A repository with write access is only in `repositories`.

  - `repositories: array of string`

    The repositories with write access. Entries of the form `owner/repo`, or `owner/*` for every repository Claude's GitHub App reaches in that GitHub organization, with `host/` in front on a GitHub Enterprise host. Each is spelled as GitHub spells it now, and the list is sorted by code point after lowercasing.

## Errors

Any method can also return the general [HTTP errors](../../../../../errors.md).

Each code below is the value of `error.details.error_code` in the response body.

- `api_key_scope_missing` (HTTP status 403)

  The API key lacks the scope the request needs: `read:claude_tag` for a read, `write:claude_tag` for a change.

- `claude_tag_writes_not_enabled` (HTTP status 403)

  Changes through the Claude Tag API are not enabled for the organization.

- `compliance_configuration_restricted` (HTTP status 403)

  The organization's compliance configuration does not let Claude Tag store anything new.

- `organization_level_scoped_api_key_required` (HTTP status 403)

  The credential is not a scoped API key that is bound at the organization level.

## Example

```bash
curl https://api.anthropic.com/v1/organizations/claude_tag/bundles/$BUNDLE_ID/repositories \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: experimental-claude-tag-2026-10-21' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

### Response (200)

```json
{
  "bundle_id": "capp_011CZkZjLP1cWxj5EtMmdgbq",
  "read_only_repositories": [
    "acme/docs"
  ],
  "repositories": [
    "acme/api",
    "acme-labs/*"
  ],
  "type": "bundle_repositories"
}
```
