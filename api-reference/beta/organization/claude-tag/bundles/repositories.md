---
title: "Repositories (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/claude_tag/bundles/repositories
description: "Get Bundle Repositories, Update Bundle Repositories"
---

# Repositories (Beta)

## Get Bundle Repositories

**GET** `/v1/organizations/claude_tag/bundles/{bundle_id}/repositories`

Get the GitHub repositories a Bundle grants Claude write access or read-only access to, by their current names. Access to a personal account's repositories and access that Claude's GitHub App cannot use now are not returned.

[Parameters, response and examples](repositories/retrieve.md)

## Update Bundle Repositories

**POST** `/v1/organizations/claude_tag/bundles/{bundle_id}/repositories`

Replace the GitHub repositories a Bundle grants Claude write access or read-only access to. A list left out is unchanged, and null or an empty list clears it. To move a repository from one list to the other, send both lists. An entry the list does not hold must be available to the organization. Access that a read does not return is left as it is, except that adding `owner/*` removes access to a repository that Claude's GitHub App no longer reaches in that GitHub organization. The later of two updates wins. Some Bundles are managed in claude.ai, and an update of one returns 400.

[Parameters, response and examples](repositories/update.md)

## Domain types

### Beta Claude Tag Bundle Repositories

- `BetaClaudeTagBundleRepositories object`

  The GitHub repositories a Bundle grants Claude write access or read-only access to.

  - `type: "bundle_repositories"`
  - `bundle_id: string`

    The Bundle's identifier, starting with `capp_`.

  - `read_only_repositories: array of string`

    The repositories with read-only access, spelled and sorted like `repositories`. A repository with write access is only in `repositories`.

  - `repositories: array of string`

    The repositories with write access. Entries of the form `owner/repo`, or `owner/*` for every repository Claude's GitHub App reaches in that GitHub organization, with `host/` in front on a GitHub Enterprise host. Each is spelled as GitHub spells it now, and the list is sorted by code point after lowercasing.
