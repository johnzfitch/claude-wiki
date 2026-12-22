---
title: "Audit Claude Tag settings - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/claude-tag-api/audit"
category: "04-API-Reference/Other"
fetched_at: "2026-12-22T06:27:12Z"
tags: ["api"]
---

**Beta**The Claude Tag API is available to Claude Enterprise organizations only.

1.  [Admin](manage-claude-administering-claude.md)
2.  [Claude Tag API](manage-claude-claude-tag-api.md)

# Audit Claude Tag settings

See which settings apply in each channel, where each comes from, and where Bundles are attached.

A channel’s settings can come from the channel, its workspace, or your Slack defaults (the organization-wide values set in claude.ai). The [Claude Tag API](manage-claude-claude-tag-api.md) combines those levels and names where each value comes from, so you can check that Claude follows your policy. It also shows where each [Claude Tag Bundle](manage-claude-claude-tag-api-bundles.md), a named set of access such as connectors and repositories, is attached.

## When to audit Claude Tag settings

Audit Claude Tag settings when you:

- Can’t tell why Claude behaves as it does in one channel
- Need to know where access to a sensitive system is attached
- Must report how Claude is configured in every channel

To check channels against configuration that you keep, [sync settings from version control](manage-claude-claude-tag-api-settings.md#sync). To find out who changed a setting, use [Claude Tag Activity Feed events](manage-claude-claude-tag-api-activity-feed-events.md).

## Read what applies in a channel

Read a channel with `include_inherited` set to `true` to get the settings that apply in it.

The samples need the Enterprise Admin API key from the [Claude Tag API prerequisites](manage-claude-claude-tag-api.md#prerequisites) in `ANTHROPIC_API_KEY`. An audit needs only the `read:claude_tag` scope.

Get the channel’s `slch_` ID from a [lookup by Slack ID](manage-claude-claude-tag-api-channel-rules.md#lookups). In an Enterprise Grid, also try the Grid’s ID. If nothing is found, [read the workspace](manage-claude-claude-tag-api-channel-rules.md#workspace-object) with inherited values instead. This request reads a channel:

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

channel = client.beta.organization.claude_tag.slack_channels.retrieve(
    "slch_011CZkZmRt4vNq8sHbYw2KdX",
    include_inherited=True,
)

print(channel.settings.instructions)
```

In this response, the Slack defaults set instructions, the workspace turns Claude off, and the channel sets a model:

Response



```python
{
  "type": "slack_channel",
  "id": "slch_011CZkZmRt4vNq8sHbYw2KdX",
  "slack": {
    "workspace_id": "T01ABCD2EFG",
    "channel_id": "C05HJKL6MNP"
  },
  "settings": {
    "enabled": false,
    "instructions": "Be brief.",
    "model": "claude-opus-5-6",
    "environment_id": null,
    "guest_policy": { "type": "restrict" },
    "reply_mode": null
  },
  "sources": {
    "enabled": {
      "type": "slack_workspace",
      "slack_workspace_id": "slws_011CZkZnWa7xPc3uJfZe5LgT"
    },
    "instructions": [{ "type": "slack_default" }],
    "model": {
      "type": "slack_channel",
      "slack_channel_id": "slch_011CZkZmRt4vNq8sHbYw2KdX"
    },
    "environment_id": { "type": "default" },
    "guest_policy": { "type": "default" },
    "reply_mode": { "type": "default" }
  },
  "created_at": "2026-10-19T16:20:05Z",
  "updated_at": "2026-10-19T16:24:38Z"
}
```

To tell a channel’s own value from an inherited one, check its [source type](manage-claude-claude-tag-api-setting-values.md#source-types) in `sources`. The type `slack_default` means your Slack defaults, and `default` means the built-in value, because no level sets one. Instructions join every level’s text, so their source is a list.

No endpoint lists the Bundles of one channel or workspace, so also [see where a Bundle is attached](#bundle-attachments).

## See where a Bundle is attached

A Bundle’s targets are its attachments to channels and workspaces. To list them, send the ID that you get when you [find a Bundle](manage-claude-claude-tag-api-bundles.md#list-bundles):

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

targets = client.beta.organization.claude_tag.bundles.targets.list(
    "capp_011CZkZjLP1cWxj5EtMmdgbq"
)

# Automatically fetches more pages as needed.
for target in targets:
    print(f"{target.id}: {target.type}")
```

In the response, a workspace target also covers the workspace’s channels:

Response



```python
{
  "data": [
    {
      "type": "slack_channel",
      "id": "btgt_011CZkZpBv9yQd6wKhAr8MnU1CZkZwPd5fSj8tMxUr3ZcH",
      "slack_channel_id": "slch_011CZkZmRt4vNq8sHbYw2KdX",
      "created_at": "2026-10-19T16:21:44Z"
    },
    {
      "type": "slack_workspace",
      "id": "btgt_011CZkZuMc3dVk7xQpGw9StZ1CZkZxRe6gTk9uNyVs4adJ",
      "slack_workspace_id": "slws_011CZkZnWa7xPc3uJfZe5LgT",
      "created_at": "2026-09-12T08:17:02Z"
    }
  ],
  "next_page": null
}
```

The [list is paginated](manage-claude-claude-tag-api-rules-and-limits.md#pagination). Targets don’t show [all of Claude’s access](#considerations).

## Audit every channel

To check your organization against your policy, follow these steps and read [every page of each list](manage-claude-claude-tag-api-rules-and-limits.md#pagination):

1.  Call [List Slack Workspaces](../Admin/beta-organization-claude-tag-slack-workspaces-list.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. with `include_inherited` set to `true`.
2.  For each workspace, call [List Slack Channels](../Admin/beta-organization-claude-tag-slack-channels-list.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. the same way. Send Slack’s own ID for the workspace from its `slack.workspace_id`, not its `slws_` ID.
3.  If your organization connected a Slack Enterprise Grid, also list the [channels stored under the Grid’s ID](manage-claude-claude-tag-api-channel-rules.md#grid-channels).
4.  Call [List Bundles](../Admin/beta-organization-claude-tag-bundles-list.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. and list each Bundle’s targets.
5.  Match each target’s `slch_` ID to a channel, or its `slws_` ID to a workspace and that workspace’s channels.
6.  Check claude.ai for [access and channels that the lists leave out](#considerations).
7.  Flag the settings and access that your policy forbids. For example, flag an unapproved channel where Claude is on or a [guest policy](manage-claude-claude-tag-api-setting-values.md#guest-policy) of `allow`.

If any request fails, find the fix in [Claude Tag API troubleshooting](manage-claude-claude-tag-api-troubleshooting.md).

## Considerations

An audit through the Claude Tag API has these gaps:

- **Targets show only channels and workspaces:** Check claude.ai for Bundles attached to anything else, such as your Slack defaults or a [rule that covers many channels](https://claude.com/docs/claude-tag/admins/attach-to-scope#attach-a-bundle-to-channels-by-name).
- **Some Bundles aren’t listed:** The API leaves out [Bundles that Claude Tag manages](manage-claude-claude-tag-api-bundle-rules-and-limits.md#claude-tag-managed), such as one that it creates for a channel.
- **Some channels aren’t listed:** Lists hold only [channels that are set up](manage-claude-claude-tag-api-channel-rules.md#set-up-and-ownership). Any other channel stores no settings, so it follows its workspace.
- **Some Grid workspaces aren’t listed:** Check claude.ai for any that [aren’t set up](manage-claude-claude-tag-api-channel-rules.md#grid-workspaces-not-set-up).
- **Shared channels can differ:** In a [channel shared across Grid workspaces](https://claude.com/docs/claude-tag/admins/restrict-access#channels-shared-across-workspaces-in-your-enterprise-grid), Claude might use only your Slack defaults, whatever the API returns. Claude can also be on because it’s turned on for [the same channel under another workspace](manage-claude-claude-tag-api-setting-values.md#grid-inheritance). Sharing a channel with another workspace also [changes which Bundles apply there](https://claude.com/docs/claude-tag/admins/attach-to-scope#attach-to-a-channel).

## Reference



[Claude Tag endpoints](../Admin/beta-organization-claude-tag.md)

Look up each endpoint’s parameters and responses



[Claude Tag setting values and inheritance](manage-claude-claude-tag-api-setting-values.md)

Look up each setting’s values, limits, and inheritance rule



[Claude Tag channel and workspace rules](manage-claude-claude-tag-api-channel-rules.md)

Look up setup, removal, and Enterprise Grid rules



[Claude Tag API rules and limits](manage-claude-claude-tag-api-rules-and-limits.md)

Look up scopes, IDs, pagination, and rate limits

[PreviousChange settings](manage-claude-claude-tag-api-settings.md)[NextRemove a channel](manage-claude-claude-tag-api-remove-a-channel.md)
