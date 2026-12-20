---
title: "Include chat and session tags in a report - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api/projects-and-project-tags/chat-and-session-tags"
category: "04-API-Reference/Other"
fetched_at: "2026-12-20T06:23:16Z"
tags: ["api"]
---

2.  [Usage and Cost Analytics API](manage-claude-usage-cost-analytics-api.md)
3.  [Report by project and project tag](manage-claude-usage-cost-analytics-api-projects-and-project-tags.md)

# Include chat and session tags in a report

Report Claude Enterprise usage and cost by tag, such as a cost code, across projects, chats, and sessions.

Chat and session tags label work outside claude.ai projects, in chats and in Claude Code and Cowork sessions. A [Usage and Cost Analytics API](manage-claude-usage-cost-analytics-api.md) report can count that work along with your projects. These reports are in beta for eligible Claude Enterprise organizations.

## When to use chat and session tags

Use chat and session tags when you:

- Charge costs back to departments or clients, and some of their work isn’t in a project
- Want to find out who has usage that isn’t assigned to a department

To count only project tags, use a [report by project tag](manage-claude-usage-cost-analytics-api-projects-and-project-tags.md).

## How chat and session tags work

A project has the tag `cost_code` set to `CC-4410` and costs \$200 USD. A chat outside it has the same tag and costs \$50 USD. With chat and session tags, the total for `CC-4410` is \$250 USD. A report by project tag shows \$200 USD and lists the rest with no value.

Usage in a project counts toward the project’s value. Usage outside a project counts toward the value on its chat or session.

## Before you begin

You need the following:

- **Access, a tag key, and an Analytics API key:** Complete the [prerequisites for a report by project tag](manage-claude-usage-cost-analytics-api-projects-and-project-tags.md#before-you-begin). Tagged projects are optional.
- **A tag that members can add to chats and sessions:** On the [tags page](https://claude.ai/admin-settings/tags) in claude.ai, an owner sets the tag’s **Chats and sessions** setting to **Optional** or **Required**.

Members can then [tag a chat or session](../../15-Claude-AI-Features/track-spend-by-cost-code-with-project-tags.md) that isn’t in a project.

## Get a month’s cost by tag

Group by `tags.claude_apps[cost_code]` to get December’s cost for each `cost_code` value across projects, chats, and sessions. Put your own tag key in place of `cost_code` wherever it appears. Keep `claude_apps` as written. Set `ANTHROPIC_API_KEY` to your Analytics API key.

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

rows = client.beta.organization.analytics.cost.list(
    starting_at="2026-12-01T00:00:00Z",
    ending_at="2027-01-01T00:00:00Z",
    group_by=["tags.claude_apps[cost_code]"],
    limit=1000,
)

for row in rows:
    tags = row.group.tags or {}
    cost_code = tags.get("claude_apps", {}).get("cost_code")
    print(f"{cost_code}: {row.cost.amount} cents")
```

The response has one row for each tag value that has usage or cost, plus one for usage with no value. A row’s `group` holds its value:

```python
{ "tags": { "claude_apps": { "cost_code": "CC-4410" } } }
```



Amounts are in cents. The guide to reports by project tag says [what amounts include and how to get every page](manage-claude-usage-cost-analytics-api-projects-and-project-tags.md#request-the-report).

## Change what the report covers

Start from the same request, and change it as follows:

| To get | Change |
|----|----|
| The part of each value’s cost that comes from projects | Also group by `claude_project_id`. For each value, add up the rows that have a project ID. |
| Who has usage with no tag value | Group by `actor` in place of the tag, and add a [`claude_apps` filter](manage-claude-usage-cost-analytics-api-projects-and-project-tags-rules-and-limits.md#chat-and-session-tags) with an empty value. In a URL, that’s `tags[claude_apps][cost_code][]=`. |

Before you change the range or add another dimension, check the [limits on grouping by `tags.claude_apps`](manage-claude-usage-cost-analytics-api-projects-and-project-tags-rules-and-limits.md#limits-on-grouping-by-claude-apps).

## Considerations

The [considerations for a report by project tag](manage-claude-usage-cost-analytics-api-projects-and-project-tags.md#considerations) apply here too. Also plan for the following:

- **Earlier usage:** Usage keeps its value if someone later changes the tag or moves the chat or session into or out of a project. [Some older usage](manage-claude-usage-cost-analytics-api-projects-and-project-tags-rules-and-limits.md#which-usage-can-change-projects) is an exception after a move.
- **Cost with no value:** Some cost [has no tag value](manage-claude-usage-cost-analytics-api-projects-and-project-tags-troubleshooting.md#claude-apps-value-is-null), even for a member who tags all their work.
- **Unknown values:** A value that [starts with `anthropic:unknown`](manage-claude-usage-cost-analytics-api-projects-and-project-tags-troubleshooting.md#a-tag-value-starts-with-anthropic-unknown) isn’t one of the tag’s values.

[PreviousReport by project and project tag](manage-claude-usage-cost-analytics-api-projects-and-project-tags.md)[NextRules and limits for reports by project and project tag](manage-claude-usage-cost-analytics-api-projects-and-project-tags-rules-and-limits.md)
