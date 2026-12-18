---
title: "Classify Claude Enterprise usage and cost with project tags - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/project-tags"
category: "04-API-Reference/Other"
fetched_at: "2026-12-18T06:27:49Z"
tags: ["api", "enterprise"]
---

# Classify Claude Enterprise usage and cost with project tags

Track spend by cost center or any other category. Tag claude.ai projects through the Admin API, and reports group your Claude Enterprise usage and cost by project tag.

Suppose your finance team asks which cost center each project’s spend belongs to. A project tag is a label that your organization puts on a claude.ai project, such as `cost_code` set to `CC-4410`. Project tags let you classify Claude Enterprise usage and cost by the codes that your organization already uses. The Admin API lets your own systems set them.

## When to use project tags

Use project tags when you:

- Need to charge Claude spend back to a cost center, a client-matter number, or another code
- Want one total for a group of projects
- Keep your codes in another system and want claude.ai to match it
- Have too many projects to tag by hand in claude.ai

Use something else when you:

- Want to set a spend limit on each member: [Spend Limits API](manage-claude-spend-limits-api.md)
- Want to change Claude’s settings in Slack, which aren’t related to project tags: [Claude Tag API](manage-claude-claude-tag-api.md)

Project tags are for Claude Enterprise organizations. In a Claude Console organization, break down cost by workspace with the [Usage and Cost Analytics API](manage-claude-usage-cost-analytics-api.md).

## How project tags work

A project tag has two parts:

- **Tag key:** The category that you report on, such as `cost_code`. In claude.ai, a tag key is called a tag.
- **Value:** The code itself, such as `CC-4410`. A tag key takes either any valid value or only the values on a list that it keeps.

A project can have several project tags, with one value for each tag key.

Usage in a project counts toward the value that the project had when the usage occurred. For the tasks that the Admin API can’t do, see [What stays in claude.ai](manage-claude-project-tags-rules-and-limits.md#what-stays-in-claude-ai).

## Before you begin

You need the following:

- **Access to project tags:** See [Project tags availability](#availability).
- **A tag key:** An organization owner creates it on the [tags page](https://claude.ai/admin-settings/tags) under **Organization settings** in claude.ai.
- **An Enterprise Admin API key:** Your primary owner creates it in claude.ai in the organization that holds the projects. See [Create a key for a Claude Enterprise organization](manage-claude-admin-api-keys.md#create-a-key-for-a-claude-enterprise-organization). You can’t add a scope to an Admin API key later, so ask for every scope that you need:
  - `read:project_tags` for `GET` requests and `write:project_tags` for `POST` requests
  - `read:analytics` if you plan to get project IDs from the Analytics API (see [Sources of project IDs](manage-claude-project-tags-project-ids.md#sources-of-project-ids))
- **The `ce-project-tags-2026-10-09` beta:** Send it in the [beta header](../Endpoints/beta-headers.md) of every request to these endpoints. The SDK and the `ant` CLI send it for you.
- **The latest SDK or `ant` CLI, if you use one:** See [Client SDKs](cli-sdks-libraries-overview.md#client-sdks) or [CLI installation](cli-sdks-libraries-cli-quickstart.md#installation).

The samples read the Admin API key from the `ANTHROPIC_API_KEY` environment variable.

## Tag a project

Look up the tag key, add your value if the tag key needs it, find the project’s ID, and then set the tag. Reports then count the project’s usage under that value.

### List your tag keys

This request lists your organization’s active tag keys, newest first:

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

for tag_key in client.beta.organization.apps.project_tag_keys.list():
    print(f"{tag_key.key}: {tag_key.id}")
```

The response has one object for each tag key:

```python
{
  "data": [
    {
      "type": "project_tag_key",
      "id": "tkey_011CBw5RtN2mKq8sHbYx3LdZ",
      "key": "team",
      "allow_any_value": true,
      "created_at": "2026-11-12T16:40:09Z",
      "archived_at": null
    },
    {
      "type": "project_tag_key",
      "id": "tkey_011CApj74oBi3YEPAowfXi4W",
      "key": "cost_code",
      "allow_any_value": false,
      "created_at": "2026-11-06T18:02:00Z",
      "archived_at": null
    }
  ],
  "next_page": null
}
```



You use three of these fields in the other tasks:

- **`key`:** The name that you send when you set or remove a project’s tags.
- **`id`:** The ID that you send when you add a value to the tag key’s list.
- **`allow_any_value`:** The values that a project can take. `false` allows only those on the tag key’s list (**Predefined values only** in claude.ai). `true` allows any valid value except [archived values](manage-claude-project-tags-rules-and-limits.md#if-a-tag-key-or-a-value-is-archived) (**Any value** in claude.ai).

A response holds up to 20 tag keys unless you ask for more. See [List Project Tag Keys](https://platform.claude.com/docs/en/api/beta/organization/apps/project_tag_keys/list)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return..

### Add a value to a tag key’s list



Everyone in your organization can see tag key names and values, so keep sensitive information out of them.

Add a value when a tag key takes only the values on its list and yours isn’t there yet. Send it with the tag key’s ID:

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

tag_value = client.beta.organization.apps.project_tag_keys.values.create(
    "tkey_011CApj74oBi3YEPAowfXi4W",
    value="CC-4410",
)

print(tag_value.value)
```

The response is the value as it stands on the list:

```python
{
  "type": "project_tag_value",
  "project_tag_key_id": "tkey_011CApj74oBi3YEPAowfXi4W",
  "value": "CC-4410",
  "created_at": "2026-12-01T17:15:42Z",
  "archived_at": null
}
```



The request is safe to repeat. A value that’s already on the list comes back unchanged. If `archived_at` holds a timestamp, [the value is archived](manage-claude-project-tags-rules-and-limits.md#if-a-tag-key-or-a-value-is-archived).

Each request adds one value. To add many values at once, an owner can import a CSV file from the [tags page](https://claude.ai/admin-settings/tags) in claude.ai.

### Find a project’s ID

The project tag endpoints don’t list projects. Where you find an ID depends on which of two kinds of project you have:

- **A project in the [new projects experience](../../02-Claude-Code-CLI/claude-projects.md):** The project is one ongoing conversation in which Claude coordinates related work. Its ID starts with `chan_`. Anyone who can open the project can copy the ID from its claude.ai URL after `/project/` and before any question mark. Send it where the samples show a `claude_proj_` ID.
- **A classic project:** The project bundles chats. Its ID starts with `claude_proj_` and isn’t the ID in the project’s claude.ai URL. Get it from a CSV export in claude.ai, the Analytics API, or the Compliance API.

For what each source needs and lists, and for many IDs at once, see [Sources of project IDs](manage-claude-project-tags-project-ids.md#sources-of-project-ids).

### Set a project’s tags

A project tag counts in reports only from the time that you set it. Tag a project before work starts in it.

Send the tag key name and the value of each tag that you want to set or change:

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

project_tags = client.beta.organization.apps.projects.tags.update(
    "claude_proj_01KGp4eZNug9ri4kE35RSppq",
    tags={"cost_code": "CC-4410", "team": "research"},
)

for key, value in project_tags.tags.items():
    print(f"{key}: {value}")
```

The response has all of the project’s tags after the change:

```python
{
  "type": "project_tags",
  "claude_project_id": "claude_proj_01KGp4eZNug9ri4kE35RSppq",
  "tags": {
    "cost_code": "CC-4410",
    "team": "research"
  }
}
```



The request changes only the tags that it names. If the API refuses any one of the tags, it changes nothing.

## Read a project’s tags

To check a change or to see what a project has before you change it, read its tags:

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

project_tags = client.beta.organization.apps.projects.tags.retrieve(
    "claude_proj_01KGp4eZNug9ri4kE35RSppq"
)

for key, value in project_tags.tags.items():
    print(f"{key}: {value}")
```

The response has the same form as when you set tags. For a project with no tags, `tags` is `{}`.

## Remove a tag from a project



Usage that occurs while a project has no value for a tag key stays untagged in reports, even after you set the tag again.

If the tag key or the value is archived, [you can’t set the tag again](manage-claude-project-tags-rules-and-limits.md#if-a-tag-key-or-a-value-is-archived).

To remove a tag, set its tag key to `null`:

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

project_tags = client.beta.organization.apps.projects.tags.update(
    "claude_proj_01KGp4eZNug9ri4kE35RSppq",
    tags={"team": None},
)

for key, value in project_tags.tags.items():
    print(f"{key}: {value}")
```

The response holds the tags that are left.

## See usage and cost by project tag

To see the totals, open the [spend by project or tag](https://claude.ai/admin-settings/usage/projects) page under **Organization settings** in claude.ai and group by your tag key. To get usage and cost by project tag from your own systems, see [Report usage and cost by project and project tag](manage-claude-usage-cost-analytics-api-projects-and-project-tags.md).

The spend page’s totals include tags on chats and sessions. To include them in your own reports, see [Include chat and session tags in a report](https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api/projects-and-project-tags/chat-and-session-tags).

## Considerations

Before you build on project tags, plan for the following:

- **An Admin API key reaches further than a person:** It reads and sets project tags on private projects too. See [What an Admin API key can change](manage-claude-project-tags-rules-and-limits.md#what-an-admin-api-key-can-change).
- **Changes take time to appear:** A change can take some hours to reach reports. See [When reports show a project tag](manage-claude-project-tags-rules-and-limits.md#when-reports-show-a-tag).
- **Some usage has no project:** A project’s tags count only for usage inside that project, and only in [some Claude products](../../15-Claude-AI-Features/track-spend-by-cost-code-with-project-tags.md).
- **An upgrade moves new work:** After a classic project is upgraded to the new projects experience, new work runs in the upgraded project, which has its own ID. See [Upgraded projects](manage-claude-project-tags-project-ids.md#upgraded-projects).

## Availability

The Admin API for project tags is in beta for eligible Claude Enterprise organizations. Eligible organizations have access with nothing to turn on. To find out whether your organization is eligible, see [Track spend by cost code with project tags](../../15-Claude-AI-Features/track-spend-by-cost-code-with-project-tags.md) in the Claude Help Center.

### Which projects can have tags

The project tag endpoints work with [both kinds of project](#find-a-projects-id): classic projects and projects in the new projects experience. You can read and set an archived project’s tags like any other project’s.

Requests for these projects, among others, return a `404` error:

- [Projects protected with trusted devices](manage-claude-project-tags-project-ids.md#projects-protected-with-trusted-devices)
- Deleted projects and other organizations’ projects
- Projects that claude.ai creates for a feature of its own

For what to do about the error, see [A request for one project or tag key returns a `404` error](manage-claude-project-tags-troubleshooting.md#one-request-returns-404).

## More on project tags



[Project IDs for project tags](manage-claude-project-tags-project-ids.md)

Get project IDs in bulk, and handle protected and upgraded projects



[Project tags troubleshooting](manage-claude-project-tags-troubleshooting.md)

Match an error or an unexpected report to its fix



[Project tag rules and limits](manage-claude-project-tags-rules-and-limits.md)

Look up limits, value rules, archiving, and report timing



[Enterprise Admin API key scopes](manage-claude-enterprise-admin-api-key-scopes.md)

See what each scope allows and who can select it

[PreviousSpend Limits API](manage-claude-spend-limits-api.md)[NextProject IDs](manage-claude-project-tags-project-ids.md)
