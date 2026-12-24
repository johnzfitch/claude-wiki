---
title: "Manage a Claude Tag Bundle's plugins - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/claude-tag-bundle-plugins"
category: "04-API-Reference/Other"
fetched_at: "2026-12-24T06:24:00Z"
tags: ["api", "plugins"]
---

**Beta**The Claude Tag API is available to Claude Enterprise organizations only.

1.  [Admin](manage-claude-administering-claude.md)
2.  [Claude Tag API](manage-claude-claude-tag-api.md)

# Manage a Claude Tag Bundle’s plugins

Read, add, and remove the plugins that a Bundle loads, or stop a plugin from loading in Slack.

A [Claude Tag Bundle](manage-claude-claude-tag-api-bundles.md) gives Claude tools in the Slack channels and workspaces that it’s attached to. It can load plugins into [Claude’s sessions](https://claude.com/docs/claude-tag/concepts/glossary#session), adding [plugin components](manage-claude-plugins-api.md#plugins-and-components) such as skills, hooks, and MCP servers. Manage a Bundle’s plugins from your own systems so that Claude has each team’s workflows in Slack.

## When to use Bundle plugins

Use Bundle plugins when you:

- Keep a version-controlled list of the plugins that Claude should load in Slack
- Give a team a plugin from a pipeline
- Need a plugin to stop loading in Slack

To upload a plugin or change its contents, use the [Plugins API](manage-claude-plugins-api.md).

## Before you begin

In addition to the [Claude Tag API prerequisites](manage-claude-claude-tag-api.md#prerequisites), you need the following:

- **An Enterprise Admin API key:** Put it in `ANTHROPIC_API_KEY`. It needs these scopes:
  - `read:claude_tag`, to read a Bundle’s plugins
  - `write:claude_tag`, to change them
  - `read:plugins`, to find your organization’s plugin IDs
- **A Bundle ID:** [Find a Bundle](manage-claude-claude-tag-api-bundles.md#list-bundles) to get its `capp_` ID.

## Read a Bundle’s plugins

Send the Bundle’s ID to get its list of plugins:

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

result = client.beta.organization.claude_tag.bundles.plugins.retrieve(
    "capp_011CZkZjLP1cWxj5EtMmdgbq"
)

for plugin_id in result.plugin_ids:
    print(plugin_id)
```

The JSON response lists each plugin’s ID in `plugin_ids`:

Response



```python
{
  "type": "bundle_plugins",
  "bundle_id": "capp_011CZkZjLP1cWxj5EtMmdgbq",
  "plugin_ids": ["plugin_01Hq3vX8kZcN2mB7pR4tY9wL"]
}
```

The list can hold [plugins that don’t load](manage-claude-claude-tag-api-bundle-rules-and-limits.md#plugin-reads), such as deleted ones.

## Find plugin IDs

To add a plugin, you need its ID, which starts with `plugin_`. Where you find it depends on who published the plugin:

- **Your organization:** [List plugins](manage-claude-plugins-api.md#list-plugins) with the Plugins API, filtered by `owner_type=organization`, and take each plugin’s `id`.
- **Anthropic:** The Plugins API doesn’t list these plugins. [Read the plugins](#read) of a Bundle that should run the plugin, and then add it to that Bundle in claude.ai. Read them again to find the new ID, which also works with other Bundles.

The API refuses to add a plugin that doesn’t meet the [conditions for adding plugins](manage-claude-claude-tag-api-bundle-rules-and-limits.md#plugins-you-can-add).

## Add or remove a plugin

An update replaces the Bundle’s whole list of plugins. It also has these effects:

- **Added plugins run code:** Their hooks and MCP servers run in the sessions that use the Bundle.
- **Work can be interrupted:** An update can end a running session in a channel that uses the Bundle and start a new one in its place.
- **A removal can be hard to undo:** The API can’t add some [removed plugins](manage-claude-claude-tag-api-bundle-rules-and-limits.md#removed-plugins) back, such as one that’s limited to a group of members. [Organizations with restricted changes](manage-claude-claude-tag-api-bundle-rules-and-limits.md#restricted-organizations) might be unable to add any back.



An update removes every plugin that you leave out, including one added in claude.ai after you read the list.

Send the full list from a fresh read with an ID added or left out. You can send back entries that don’t load. This request adds a second plugin to the list from the previous response:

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

result = client.beta.organization.claude_tag.bundles.plugins.update(
    "capp_011CZkZjLP1cWxj5EtMmdgbq",
    plugin_ids=["plugin_01Hq3vX8kZcN2mB7pR4tY9wL", "plugin_01Mr2wP7sU3aJ8vX5cY6nS9t"],
)

for plugin_id in result.plugin_ids:
    print(plugin_id)
```

The response holds the new list:

Response



```python
{
  "type": "bundle_plugins",
  "bundle_id": "capp_011CZkZjLP1cWxj5EtMmdgbq",
  "plugin_ids": ["plugin_01Hq3vX8kZcN2mB7pR4tY9wL", "plugin_01Mr2wP7sU3aJ8vX5cY6nS9t"]
}
```

An empty list removes every plugin, and the [rules for plugin updates](manage-claude-claude-tag-api-bundle-rules-and-limits.md#plugin-updates) show how to send one.

If a request fails, find the fix in [Claude Tag API troubleshooting](manage-claude-claude-tag-api-troubleshooting.md).

## Stop a plugin from loading

A plugin in a Bundle can keep loading even if its [installation settings](manage-claude-plugins-api.md#installation-settings) make it `not_available` or limit it to a group of members.

These steps remove the plugin everywhere it was added, although a session that’s already running might keep it:

1.  Remove the plugin from any list that your pipeline sends, so it isn’t added back.
2.  [List your Bundles](manage-claude-claude-tag-api-bundles.md#list-bundles) and read each one’s plugins. Note which Bundles hold the plugin.
3.  [Remove the plugin](#replace) from each of those Bundles.
4.  If the API refuses one of the [Bundles that it can’t change](manage-claude-claude-tag-api-bundle-rules-and-limits.md#claude-ai-only), remove the plugin from that Bundle in claude.ai.
5.  In claude.ai, remove it from the other [places where plugins are attached](https://claude.com/docs/claude-tag/admins/add-connections#attach-plugins), which step 2 can miss. They include these:
    - All of Slack
    - A Slack workspace
    - A Slack channel where an admin or a member added it

## Considerations

Plan for the following:

- **A key can add code to sessions:** The `write:claude_tag` scope alone is enough to add a plugin, so limit who holds such a key.
- **Some organizations can’t add plugins:** [Organizations with restricted changes](manage-claude-claude-tag-api-bundle-rules-and-limits.md#restricted-organizations) include ones that store data outside the US.

## Reference



[Bundle plugins endpoints](https://platform.claude.com/docs/en/api/beta/organization/claude_tag/bundles/plugins)

Get and update a Bundle’s plugins



[Claude Tag Bundle rules and limits](manage-claude-claude-tag-api-bundle-rules-and-limits.md)

Look up which plugins you can add, entry rules, and limits



[Claude Tag Activity Feed events](manage-claude-claude-tag-api-activity-feed-events.md)

Look up the event that a plugin change records

[PreviousRepositories](manage-claude-claude-tag-bundle-repositories.md)[NextCredentials](manage-claude-claude-tag-api-credentials.md)
