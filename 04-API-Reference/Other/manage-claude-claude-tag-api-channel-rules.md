---
title: "Claude Tag channel and workspace rules - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/claude-tag-api/channel-rules"
category: "04-API-Reference/Other"
fetched_at: "2026-12-22T06:27:50Z"
tags: ["api", "enterprise", "slack"]
---

**Beta**The Claude Tag API is available to Claude Enterprise organizations only.

1.  [Admin](manage-claude-administering-claude.md)
2.  [Claude Tag API](manage-claude-claude-tag-api.md)

# Claude Tag channel and workspace rules

Rules for Slack channels and workspaces in the Claude Tag API: setup, lookups, objects, ID changes, channel removal, Enterprise Grid, and group direct messages.

## Setup and ownership

A channel or workspace is set up when Claude Tag holds a settings record for it. Only then does it have an ID in the [Claude Tag API](manage-claude-claude-tag-api.md) and appear in the API’s lists. Slack, not this API, holds the full list of a workspace’s channels.

An organization owner connects a Slack workspace to your organization in claude.ai. While that connection is active, your organization owns the workspace and its channels. A channel or workspace that you don’t own returns the same `404` as one that doesn’t exist.

### Workspace setup

A workspace is set up when an owner connects it. When an owner connects an [Enterprise Grid](#enterprise-grid), up to 200 of its workspaces are set up shortly afterward.

Either of these sets up a workspace that you own but that isn’t set up:

- Claude’s first use in it
- Your first [Set Up Slack Channel](../Admin/beta-organization-claude-tag-slack-channels-create.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. request for a channel in it

No other endpoint sets up a workspace, and no endpoint removes one.

### Channel setup

A channel is set up in one of these ways:

- A person sets it up in claude.ai.
- Claude is first used in it, which usually happens when a person adds Claude to the channel in Slack.
- You call Set Up Slack Channel, which requires Slack’s own workspace and channel IDs.

For a channel that’s already set up, that request returns the channel and applies any settings that you send, leaving the others unchanged. It returns `200`, as a new setup does.

## Lookups by Slack ID

To find a channel’s or workspace’s ID in this API, filter a list by Slack’s own IDs:

| Request | Query parameters |
|----|----|
| [List Slack Workspaces](../Admin/beta-organization-claude-tag-slack-workspaces-list.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. | `slack_workspace_id` |
| [List Slack Channels](../Admin/beta-organization-claude-tag-slack-channels-list.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. | `slack_workspace_id` (required) and `slack_channel_id` |

With every listed parameter, either request gives one of these results:

- **One item:** The channel or workspace is set up.
- **An empty list:** It isn’t set up under those IDs. A channel shared with a whole Grid might be [stored under the Grid’s ID](#grid-channels).
- **A `404` error:** The workspace isn’t yours or is one of the [Grid workspaces that aren’t set up](#grid-workspaces-not-set-up).

## Channel object

A channel object holds its IDs, its [settings and their sources](manage-claude-claude-tag-api-setting-values.md#stored-and-inherited), and when it was set up and last changed. In its JSON, `type` is `slack_channel`, and `slack` holds Slack’s own `workspace_id` and `channel_id`.



BetaClaudeTagSlackChannel object{ type: "slack_channel", id, created_at, 4 more }

A Slack channel set up for Claude Tag, with the settings it stores or, with `include_inherited`, the settings that apply in it.

type: "slack_channel"

id: string

The channel's identifier. Starts with `slch_`. It does not change for as long as the channel is set up, with one exception: a channel that is not configured can get a new one. A channel that is removed and set up again also has a new one. The old one keeps returning 404; look the channel up by its Slack identifiers for the new one.



created_at: string

Time the channel was set up, by whichever route. It does not change for as long as `id` does not.

formatdate-time



settings: [BetaClaudeTagSettings](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag#beta_claude_tag_settings) { enabled, environment_id, guest_policy, 3 more }

What the channel itself stores or, with `include_inherited`, what applies in it. `sources` says which.



slack: [BetaClaudeTagSlackChannelIdentifiers](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag#beta_claude_tag_slack_channel_identifiers) { channel_id, workspace_id }

Slack's own identifiers for the channel.



channel_id: string

Slack's identifier for the channel, starting with `C` or `G`, such as `C0456EFGH`.

minLength2

maxLength32



workspace_id: string

Slack's identifier for the workspace the channel is in, starting with `T`, such as `T0123ABCD`.

minLength2

maxLength32



sources: [BetaClaudeTagSettingSources](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag#beta_claude_tag_setting_sources) { enabled, environment_id, guest_policy, 3 more }

For each setting, the settings level its value in `settings` comes from.



updated_at: string

Time Claude Tag's record of the channel last changed. It moves on every change to a setting, and can also move when something no response holds changes, so a later value says to read the channel again, not that a setting changed. Attaching or detaching a Bundle does not by itself move it.

formatdate-time

[Get Slack Channel](../Admin/beta-organization-claude-tag-slack-channels-retrieve.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. takes the `slch_` ID from a lookup. Without `include_inherited`, it returns stored values, so an inherited setting is `null` in the JSON. To learn whether Claude is on, [read what applies in a channel](manage-claude-claude-tag-api-audit.md#read-what-applies).

This request reads a channel’s stored values with the [Enterprise Admin API key](manage-claude-claude-tag-api.md#prerequisites) in `ANTHROPIC_API_KEY`:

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
    "slch_011CZkZmRt4vNq8sHbYw2KdX"
)

print(channel.settings.enabled)
```

### When `updated_at` moves

A channel’s `updated_at` moves when a setting changes through this API, in claude.ai, or in Slack. It can also move for a change that no response shows. Treat a later value as a reason to read the channel again, not as proof that a setting changed.

Two changes can leave it unchanged:

- **Bundle attachment:** Attaching or detaching a [Claude Tag Bundle](manage-claude-claude-tag-api-bundles.md) doesn’t move it by itself. To track attachments, [see where a Bundle is attached](manage-claude-claude-tag-api-audit.md#bundle-attachments).
- **Reply mode:** It might not move when a person changes the [reply mode](manage-claude-claude-tag-api-setting-values.md#reply-mode) of a channel shared across workspaces of an Enterprise Grid.

## Workspace object

A workspace object has the same fields as a channel object. In its JSON, `type` is `slack_workspace`, and `slack` holds only `workspace_id`.



BetaClaudeTagSlackWorkspace object{ type: "slack_workspace", id, created_at, 4 more }

A Slack workspace the organization has connected, itself or through its Slack Enterprise Grid, with the settings it stores or, with `include_inherited`, the settings that apply in it.

type: "slack_workspace"

id: string

The workspace's identifier. Starts with `slws_`. It does not change for as long as the workspace is set up. A workspace that is removed and set up again has a new one, and the old one keeps returning 404; look the workspace up by its Slack identifier for the new one.



created_at: string

Time the workspace was set up, by whichever route. It does not change for as long as `id` does not.

formatdate-time



settings: [BetaClaudeTagSettings](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag#beta_claude_tag_settings) { enabled, environment_id, guest_policy, 3 more }

What the workspace itself stores or, with `include_inherited`, what applies in it. `sources` says which.



slack: [BetaClaudeTagSlackWorkspaceIdentifiers](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag#beta_claude_tag_slack_workspace_identifiers) { workspace_id }

Slack's own identifier for the workspace.

workspace_id: string

Slack's identifier for the workspace, starting with `T`, such as `T0123ABCD`.



sources: [BetaClaudeTagSettingSources](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag#beta_claude_tag_setting_sources) { enabled, environment_id, guest_policy, 3 more }

For each setting, the settings level its value in `settings` comes from.



updated_at: string

Time Claude Tag's record of the workspace last changed. It moves on every change to a setting, and can also move when something no response holds changes, so a later value says to read the workspace again, not that a setting changed. Attaching or detaching a Bundle does not by itself move it.

formatdate-time

[Get Slack Workspace](../Admin/beta-organization-claude-tag-slack-workspaces-retrieve.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. takes the `slws_` ID from a lookup:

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

workspace = client.beta.organization.claude_tag.slack_workspaces.retrieve(
    "slws_011CZkZnWa7xPc3uJfZe5LgT"
)

print(workspace.settings.instructions)
```

## When an ID changes

Only two events change a `slch_` or `slws_` ID, and the old one then returns `404`:

- **Removal:** The channel or workspace is removed and set up again.
- **Replacement:** Someone sets a channel up again in claude.ai while [read-only mode](manage-claude-claude-tag-api-read-only-mode.md) is off, which can replace its record.

Only a channel that meets both of these conditions can be replaced:

- **Set up with no settings:** For example, it was set up by Claude’s first use, by adding Claude in Slack, or by a request with no settings.
- **Nothing stored since:** Nobody has since stored a setting on it or attached a Bundle to it. The model that a [code channel](manage-claude-claude-tag-api-setting-values.md#code-channels) starts with doesn’t count as stored. Neither does a reply mode that a person chose in Slack, even when a read returns it.

Key your records by Slack’s own IDs so that you can look a channel up again. To check an old ID, see [A stored channel or workspace ID returns `404`](manage-claude-claude-tag-api-troubleshooting.md#stored-id-404) in Claude Tag API troubleshooting.

## Channel removal rules

A request to [remove a channel from Claude Tag](manage-claude-claude-tag-api-remove-a-channel.md) usually needs Claude off. An organization with a [restricted compliance configuration](manage-claude-claude-tag-api-troubleshooting.md#compliance-configuration-restricted), such as zero data retention, can’t turn Claude off through the API. Its request removes the channel even while Claude is on.

A request removes nothing in these cases:

| Case | Result | What to do |
|----|----|----|
| The channel is a [group direct message](#group-direct-messages). | `400` with no `error_code` | Skip it. |
| The channel has certain settings that an organization owner manages in claude.ai, such as a [restricted runner pool](manage-claude-claude-tag-api-setting-values.md#restricted-pools). | `400` with no `error_code` | Ask an organization owner to remove the channel in claude.ai. |
| Claude is on by the channel’s own setting or an inherited one. | `400` with `slack_channel_enabled` | Turn Claude off on the channel itself, not its workspace. |
| The API can’t read the settings that it needs to check whether Claude is on. | `503` | Send the request again. |

Both `400` cases with no `error_code` apply to every organization, whether Claude is on or off.

A channel’s plugins, skills, and channel managers don’t stop a removal. See [what a removal deletes](manage-claude-claude-tag-api-remove-a-channel.md#after-removal).

### Channel reset

To reset a channel but keep its sessions and memory, [clear each setting](manage-claude-claude-tag-api-settings.md#clear-a-setting) except a [reply mode](manage-claude-claude-tag-api-setting-values.md#reply-mode), which you can’t clear. If the request returns `runner_pool_restricted`, resend it without the environment setting. After a reset, the channel inherits whether Claude is on. To also remove its own Bundle attachments, [detach each Bundle](manage-claude-claude-tag-api-bundles.md#detach).

## Enterprise Grid

A Slack Enterprise Grid groups several workspaces under one company. The Grid itself isn’t a resource of this API and has no ID in it.

While your organization has an active connection to a Grid, it also owns every workspace in the Grid that no other organization has connected. Once such a workspace is set up, the API treats it like any other.

### Workspaces that aren’t set up

Until it’s set up, a workspace that you own only through a Grid returns `404` when you:

- Filter List Slack Workspaces by [Slack’s own ID](manage-claude-claude-tag-api-rules-and-limits.md#ids) for it
- List its channels
- Look up a channel in it that isn’t set up

You can still set up a channel in that workspace. Doing so also sets the workspace up with no settings.

### Channels stored under the Grid’s ID

A channel shared with a whole Grid can be stored under the Grid’s own Slack ID instead of a workspace’s ID. A Grid’s ID is its [Slack org ID](https://slack.com/help/articles/221769328-Locate-your-Slack-URL-or-ID), which starts with `E`. It’s the `slack.workspace_id` of such a channel. To get those channels, call [List Slack Channels](../Admin/beta-organization-claude-tag-slack-channels-list.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. with the Grid’s ID as `slack_workspace_id`.

### Settings stored on a Grid

A channel stored under the Grid’s ID inherits any settings that an owner stored on the Grid itself. A [setting’s source](manage-claude-claude-tag-api-setting-values.md#sources) names them as a `slack_workspace`, but Get Slack Workspace returns `404` for that source’s ID. Look in claude.ai for those settings.

## Group direct messages

A group direct message’s Slack ID has the same form as a channel’s. Claude’s use in one sets it up like a channel: it has an ID, is listed, and can be read. No field marks it as a group direct message, but a rejected change’s error message does.

| Request | Result |
|----|----|
| Send a setup request for one that isn’t set up | `400` |
| Send a setup request with no settings object for one that’s already set up | `200`, as for a read |
| Send settings in a setup request or an update | `400` |
| Attach a Bundle | `400` |
| Detach a Bundle that a person attached | Allowed |
| Remove it | `400` |

[PreviousClaude Tag API rules and limits](manage-claude-claude-tag-api-rules-and-limits.md)[NextBundle rules and limits](manage-claude-claude-tag-api-bundle-rules-and-limits.md)
