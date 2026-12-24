---
title: "Manage a Claude Tag Bundle's repositories - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/claude-tag-bundle-repositories"
category: "04-API-Reference/Other"
fetched_at: "2026-12-24T06:23:57Z"
tags: ["api"]
---

**Beta**The Claude Tag API is available to Claude Enterprise organizations only.

1.  [Admin](manage-claude-administering-claude.md)
2.  [Claude Tag API](manage-claude-claude-tag-api.md)

# Manage a Claude Tag Bundle’s repositories

Read and replace the GitHub repositories a Bundle lets Claude write to or only read.

A [Claude Tag Bundle](manage-claude-claude-tag-api-bundles.md) can give Claude access to GitHub repositories wherever you attach the Bundle in Slack. Manage a Bundle’s repositories from your own systems so that Claude can work with each team’s code from Slack.

## When to use Bundle repositories

Use Bundle repositories when you:

- Keep a version-controlled list of the repositories that Claude can use from Slack
- Grant or remove a team’s repositories from a pipeline
- Want Claude to read a repository but not write to it

For a one-time change, [edit the Bundle in claude.ai](https://claude.com/docs/claude-tag/admins/configure-github#grant-repositories-through-a-bundle).

## How Bundle repositories work

A Bundle might let Claude write to your app’s repository but only read your documentation’s. Each Bundle has a write access list and a read-only list. Write access includes reading.

Claude reaches repositories through its GitHub App, installed in a [connected GitHub organization](manage-claude-claude-tag-api-bundle-rules-and-limits.md#connected-organizations). The installation determines which repositories the GitHub App reaches.

## Before you begin

In addition to the [Claude Tag API prerequisites](manage-claude-claude-tag-api.md#prerequisites), you need the following:

- **An Enterprise Admin API key:** Put it in `ANTHROPIC_API_KEY`. It needs these scopes:
  - `read:claude_tag`, to read the lists
  - `write:claude_tag`, to change them
- **A Bundle ID:** [Find a Bundle](manage-claude-claude-tag-api-bundles.md#list-bundles) to get its `capp_` ID.
- **GitHub:** Each repository that you add must be in a connected GitHub organization, where the GitHub App reaches it.

## Read a Bundle’s repositories

Send the Bundle’s ID. One request returns both lists:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

LanguagePython

Python



```python
client = anthropic.Anthropic()

result = client.beta.organization.claude_tag.bundles.repositories.retrieve(
    "capp_011CZkZjLP1cWxj5EtMmdgbq"
)

for repository in result.repositories:
    print(repository)
```

The JSON response has the write access list in `repositories` and the read-only list in `read_only_repositories`:

Response



```python
{
  "type": "bundle_repositories",
  "bundle_id": "capp_011CZkZjLP1cWxj5EtMmdgbq",
  "repositories": ["acme-labs/*", "acme/api"],
  "read_only_repositories": ["acme/docs"]
}
```

Each entry has one of the [repository entry forms](manage-claude-claude-tag-api-bundle-rules-and-limits.md#entry-forms). An `owner/*` entry, such as `acme-labs/*`, covers every repository that the GitHub App reaches in that GitHub organization, including ones that it reaches later.

## Add or remove a repository

An update replaces each list that you send and keeps the other.

If you store a list, update its names from a fresh read first. A [renamed repository’s former name](manage-claude-claude-tag-api-bundle-rules-and-limits.md#renamed-repositories) can grant access to another repository that took the name.



Updating a Bundle’s repositories removes every repository that you leave out of a list you send. That includes one added in claude.ai after you read the list.

To add a repository, send every current entry and the new one. This request adds `acme/web` to the write access list from the previous response:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

LanguagePython

Python



```python
client = anthropic.Anthropic()

result = client.beta.organization.claude_tag.bundles.repositories.update(
    "capp_011CZkZjLP1cWxj5EtMmdgbq",
    repositories=["acme-labs/*", "acme/api", "acme/web"],
)

for repository in result.repositories:
    print(repository)
```

The response holds both lists with the new entry:

Response



```python
{
  "type": "bundle_repositories",
  "bundle_id": "capp_011CZkZjLP1cWxj5EtMmdgbq",
  "repositories": ["acme-labs/*", "acme/api", "acme/web"],
  "read_only_repositories": ["acme/docs"]
}
```

Before you remove a repository, check for [access that a removal leaves](manage-claude-claude-tag-api-bundle-rules-and-limits.md#access-that-a-removal-leaves), such as access through another Bundle. Then, send its list without it. To remove every entry, [send an empty list](manage-claude-claude-tag-api-bundle-rules-and-limits.md#what-you-can-send).

If an `owner/*` entry covers the repository, replace that entry with the repositories to keep. That counts as adding them, which [organizations with restricted changes](manage-claude-claude-tag-api-bundle-rules-and-limits.md#restricted-organizations) can’t do. The list then doesn’t cover repositories that the GitHub App reaches later.

## Change between write and read-only access

To move a repository from one list to the other, send both lists in one request. The lists can’t overlap, so to make a repository read-only, also [replace any `owner/*` entry](#replace) that covers it.

This request makes `acme/api` read-only:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

LanguagePython

Python



```python
client = anthropic.Anthropic()

result = client.beta.organization.claude_tag.bundles.repositories.update(
    "capp_011CZkZjLP1cWxj5EtMmdgbq",
    repositories=["acme-labs/*", "acme/web"],
    read_only_repositories=["acme/api", "acme/docs"],
)

for repository in result.read_only_repositories:
    print(repository)
```

The response shows `acme/api` in the read-only list:

Response



```python
{
  "type": "bundle_repositories",
  "bundle_id": "capp_011CZkZjLP1cWxj5EtMmdgbq",
  "repositories": ["acme-labs/*", "acme/web"],
  "read_only_repositories": ["acme/api", "acme/docs"]
}
```

Claude can still write to a read-only repository in any channel where another Bundle grants write access.

If a request fails, find the fix in [Claude Tag API troubleshooting](manage-claude-claude-tag-api-troubleshooting.md).

## Considerations

Plan for the following:

- **The lists aren’t a full audit:** Even with two empty lists, a Bundle can hold [access the lists leave out](manage-claude-claude-tag-api-bundle-rules-and-limits.md#unlisted-access), such as to a personal account’s repositories.
- **You can’t lock the lists:** People can edit them in claude.ai even when you [limit manual changes](manage-claude-claude-tag-api-read-only-mode.md). The later change wins.
- **Some organizations can’t add repositories:** [Organizations with restricted changes](manage-claude-claude-tag-api-bundle-rules-and-limits.md#restricted-organizations) include ones that store data outside the US.
- **Some Bundles change only in claude.ai:** Edit [Bundles that the API can’t change](manage-claude-claude-tag-api-bundle-rules-and-limits.md#claude-ai-only) there.

## Reference



[Bundle repositories endpoints](https://platform.claude.com/docs/en/api/beta/organization/claude_tag/bundles/repositories)

Get and update a Bundle’s repositories



[Claude Tag Bundle rules and limits](manage-claude-claude-tag-api-bundle-rules-and-limits.md)

Look up entry rules, limits, and what a rename does



[Claude Tag Activity Feed events](manage-claude-claude-tag-api-activity-feed-events.md)

Look up the event that a repository change records

[PreviousBundles](manage-claude-claude-tag-api-bundles.md)[NextPlugins](manage-claude-claude-tag-bundle-plugins.md)
