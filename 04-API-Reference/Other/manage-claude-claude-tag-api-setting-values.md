---
title: "Claude Tag setting values and inheritance - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/claude-tag-api/setting-values"
category: "04-API-Reference/Other"
fetched_at: "2026-12-22T06:27:13Z"
tags: ["api"]
---

**Beta**The Claude Tag API is available to Claude Enterprise organizations only.

1.  [Admin](manage-claude-administering-claude.md)
2.  [Claude Tag API](manage-claude-claude-tag-api.md)

# Claude Tag setting values and inheritance

Each Claude Tag setting’s values, name in claude.ai, rules for changes, inheritance, and sources.

## Settings

The [Claude Tag API](manage-claude-claude-tag-api.md) has six settings. Each is optional in a request, and a response always holds all six.



settings: [BetaClaudeTagSettingsUpdate](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag#beta_claude_tag_settings_update) { enabled, environment_id, guest_policy, 3 more }

The settings to change.

enabled: optional boolean or null

Whether Claude is on. `true` on a channel turns Claude on in it even when its workspace stores `false`. Null clears it.



environment_id: optional string or null

The environment Claude's sessions run in: the identifier of an active environment of the organization, starting with `env_`, or of a self-hosted runner pool of the organization that every member may use, starting with `ccpool_`. Null clears it.

minLength1

maxLength64



guest_policy: optional [BetaClaudeTagGuestPolicy](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag#beta_claude_tag_guest_policy) or null

What Claude does in a channel while a Slack guest is in it. Null clears it.

One of the following:



BetaClaudeTagGuestPolicyAllow object{ type: "allow" }

Claude answers in the channel.

type: "allow"



BetaClaudeTagGuestPolicyRestrict object{ type: "restrict" }

Claude does not answer in the channel.

type: "restrict"



BetaClaudeTagGuestPolicyChannelOnly object{ type: "channel_only" }

Claude answers with only the Bundles attached to the channel itself.

type: "channel_only"

instructions: optional string or null

Instructions for Claude, up to 8,192 characters after leading and trailing white space is trimmed. Null or blank text clears them.



model: optional string or null

The model Claude uses: the identifier of a model, or the name of a model line, that the organization is entitled to for Claude Tag. Null clears it.

minLength1

maxLength128



reply_mode: optional [BetaClaudeTagReplyMode](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag#beta_claude_tag_reply_mode) or null

How Claude takes part in the channel: `automatic`, `mention_only`, `always_awake` or `thread`. Only a channel takes one: an update of a workspace that sends a value is refused, and one that sends null changes nothing. Null never clears it: sent to a channel that stores none it changes nothing, and sent to a channel that stores one it is refused, because a stored reply mode can be changed but never cleared; a caller that wants Claude's default behavior sends `automatic`.

One of the following:

An organization owner changes the same settings in [Claude Tag settings](https://claude.ai/admin-settings/claude-tag), at **Organization settings \> Claude Tag** in claude.ai. A channel’s page there uses these names:

| Setting | Name in claude.ai | Controls |
|----|----|----|
| `enabled` | **Enable Claude Tag in this channel** | Whether Claude is on |
| `instructions` | **Channel instructions** | Standing guidance that Claude reads in every session |
| `model` | **Model** | The default model for new and running sessions |
| `environment_id` | **Environment** | Where sessions run |
| `guest_policy` | **How should Claude work in channels with guests** | What Claude does while a Slack guest is in the channel |
| `reply_mode` | **How Claude participates** | How Claude takes part in the channel |

A [Bundle’s instructions](manage-claude-claude-tag-api-bundles.md#instructions) (**Instructions** in claude.ai) are separate from these settings.

### Accepted values

| Setting | Accepts |
|----|----|
| `enabled` | A boolean |
| `instructions` | Text of at most 8,192 characters, after leading and trailing white space is trimmed |
| `model` | A [model ID](../../20-Models/about-claude-models-overview.md) or a model line (such as `opus`) that your organization can use with Claude Tag, of at most 128 characters |
| `environment_id` | The ID of an active environment (`env_`) or a self-hosted runner pool (`ccpool_`) |
| `guest_policy` | A [guest policy](#guest-policy) object |
| `reply_mode` | A [reply mode](#reply-mode) object |

An environment or pool that your organization doesn’t have returns `404`, and an archived environment returns `400`. Separate rules apply to a [restricted pool](#restricted-pools).

The API checks the model and the environment only when you write them. If either one changes later, responses keep returning the stored value.

### Rules for changes

[Update Slack Channel](../Admin/beta-organization-claude-tag-slack-channels-update.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. and [Update Slack Workspace](../Admin/beta-organization-claude-tag-slack-workspaces-update.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. require a `settings` object, and [Set Up Slack Channel](../Admin/beta-organization-claude-tag-slack-channels-create.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. accepts one. These rules apply to it:

- **Left out:** The setting is unchanged.
- **Sent as `null`:** The API clears the setting, so the channel or workspace inherits it again. The [reply mode](#reply-mode) and a [restricted pool](#restricted-pools) have their own rules.
- **Blank instructions:** The API clears them.
- **Any value refused:** The API stores no setting in that request. A channel that the request set up stays set up.
- **Another change made while your request runs:** The API can return a [`409` conflict error](manage-claude-claude-tag-api-troubleshooting.md#409), which usually means that it stored no setting.

For fixes, see [Settings and channel errors](manage-claude-claude-tag-api-troubleshooting.md#settings-errors) in Claude Tag API troubleshooting.

## How each setting is inherited

Settings exist at these three levels, from nearest to broadest:

- The channel
- Its workspace
- Your organization’s Slack defaults, which an organization owner changes in claude.ai (mostly on the [**Slack** page](https://claude.ai/admin-settings/claude-tag/channels/slack)), not through the API

A [code channel](#code-channels) or a [channel shared across an Enterprise Grid](#grid-inheritance) can have one more level. The Claude Tag documentation calls a level a [Claude Tag scope](https://claude.com/docs/claude-tag/admins/customize).

Each setting is inherited on its own. For example, a channel can turn Claude on in a workspace that turns it off and still inherit the workspace’s model.

| Setting | Value that applies | If no level sets it |
|----|----|----|
| `enabled` | The nearest level’s | `true` |
| `instructions` | Every level’s text, joined broadest first with a blank line between | `null` |
| `model` | The nearest level’s | `null` (the product’s default model) |
| `environment_id` | The nearest level’s | `null` |
| `guest_policy` | The nearest level’s | `{"type": "restrict"}` |
| `reply_mode` | Only the channel’s own | `null` (see [When a channel stores no reply mode](#no-reply-mode)) |

### Code channels

A code channel is one that was started from another channel, its parent. While the parent is a public channel in the same workspace, it’s a level between the code channel and the workspace. It contributes only the instructions and the environment.

### Channels shared across an Enterprise Grid

The same Slack channel can be set up under another workspace of its [Enterprise Grid](manage-claude-claude-tag-api-channel-rules.md#enterprise-grid). If neither the channel nor its own workspace sets `enabled`, a `true` stored for the channel under that other workspace overrides your Slack defaults. No other setting is inherited this way.

A read with inherited values returns that `true`. But in [channels shared across workspaces](https://claude.com/docs/claude-tag/admins/restrict-access#channels-shared-across-workspaces-in-your-enterprise-grid), Claude might follow your Slack defaults alone, which no response shows.

## Stored and inherited values

Every `GET` request that returns channels or workspaces takes the `include_inherited` query parameter. Its value determines what the JSON response holds in `settings`:

| Value | Response holds |
|----|----|
| `false` (default) | What the channel or workspace stores, with `null` for each setting that it doesn’t |
| `true` | The [values that apply after inheritance](manage-claude-claude-tag-api-audit.md#read-what-applies), so `enabled` and `guest_policy` are never `null` |

The response to a setup or an update always holds stored values. The parameter can cause these errors:

- **`400`:** Its value isn’t a boolean, or you sent it with a setup or an update.
- **`503`:** It’s `true` and the API can’t read a level. Send the request again.

## Sources

A channel or workspace object always holds `sources`, which names the level that each setting’s value comes from. [Audit Claude Tag settings](manage-claude-claude-tag-api-audit.md#read-what-applies) shows a full response.

For every setting except instructions, the source depends on the read:

| Read          | Source of a setting that’s set  | Source of one that isn’t |
|---------------|---------------------------------|--------------------------|
| Stored values | The channel or workspace itself | `null`                   |
| What applies  | The level that sets it          | `{"type": "default"}`    |

### Source types

A source is an object such as `{"type": "slack_workspace", "slack_workspace_id": "slws_011CZkZnWa7xPc3uJfZe5LgT"}`. Where a type has an ID field, that field is never `null`.

| `type` | Value comes from | ID field |
|----|----|----|
| `slack_channel` | The channel | `slack_channel_id` |
| `slack_workspace` | The workspace or [settings stored on its Grid](manage-claude-claude-tag-api-channel-rules.md#grid-settings) | `slack_workspace_id` |
| `slack_parent_channel` | The parent of a [code channel](#code-channels) | `slack_channel_id` |
| `slack_grid_channel` | The same channel [under another Grid workspace](#grid-inheritance) | `slack`, with Slack’s own `workspace_id` and `channel_id` |
| `slack_default` | Your Slack defaults | None |
| `default` | The built-in default | None |

### Instruction sources

The source for instructions is a list of every level that contributes text, broadest first. It’s empty when none does. In a read of stored values, it can name only the channel or workspace itself.

The list shows whose text comes first, not where one level’s text ends. To get one level’s own text, read its stored values. For the Slack defaults, look in claude.ai.

## Guest policy

The guest policy applies for everyone in the channel while a Slack guest is in it.

| Value | Name in claude.ai | What Claude does |
|----|----|----|
| `{"type": "allow"}` | **Full access** | Answers |
| `{"type": "restrict"}` | **Restrict** | Doesn’t answer |
| `{"type": "channel_only"}` | **Channel only** | Answers with only the Bundles attached to the channel itself |

These rules apply:

- **A change on a channel:** It can end the channel’s running sessions, even when Set Up Slack Channel makes the change. They end in the background, and the response doesn’t wait for them.
- **A change on a workspace:** It ends no session right away. In a channel that inherits the policy, a session can end when it next receives a message.
- **Availability:** If `channel_only` isn’t available to your organization, a request that sets it returns `400`.
- **Shared channels:** In channels shared through Slack Connect or across an Enterprise Grid, the policy’s [guest restrictions](https://claude.com/docs/claude-tag/admins/restrict-access#restrict-guest-channels) can apply even with no guest.

## Reply mode

The reply mode is an object such as `{"type": "mention_only"}`. [Control when Claude Tag responds](https://claude.com/docs/claude-tag/users/when-claude-responds) has the details of each mode.

| `type` | Name in claude.ai | What Claude does |
|----|----|----|
| `automatic` | **Respond automatically** | Reads the channel and replies when it can help, but can stop reading a quiet or busy channel on its own |
| `mention_only` | **Only when @-mentioned** | Replies when a person @-mentions it |
| `always_awake` | **Always awake** | Acts as under `automatic` but doesn’t stop reading the channel on its own |
| `thread` | **Start a thread session for every top-level message** | Starts a session in a thread under each new top-level message from a workspace member |

Two modes have exceptions:

- **`mention_only`:** Claude can reply with no mention in a thread that it’s already part of. In a [code channel](#code-channels), it also replies to a person’s messages with no mention.
- **`thread`:** Some messages don’t start a session.

### Reply mode availability

The `always_awake` mode might not be available in a channel.

The `thread` mode might not be available to your organization, and it’s never available in these channels:

- A channel in which Claude hasn’t been used, even one that your request sets up
- A code channel
- A channel shared with another organization or across workspaces

Some channels can’t store any reply mode, which can include a [channel stored under a Grid’s ID](manage-claude-claude-tag-api-channel-rules.md#grid-channels). They keep the mode that people choose in Slack.

### How reply mode differs from other settings

Reply mode differs in three ways:

- **Only a channel stores it:** It’s always `null` in a workspace’s JSON.
- **You can’t clear it:** To restore Claude’s default behavior, store `automatic`.
- **People also change it:** A mode that a person chooses in Slack or claude.ai replaces the stored one, even in [Claude Tag read-only mode](manage-claude-claude-tag-api-read-only-mode.md).

### When a channel stores no reply mode

A channel that stores no reply mode has `null` in its JSON, with the source `default` in a read of what applies. Claude’s behavior then depends on what people did:

- **A person chose a mode in Slack that isn’t stored, such as before the channel was set up:** That mode still applies, and a later read can return it in place of `null`.
- **A person attached the channel to an [on-call setup](https://claude.com/docs/claude-tag/admins/setup-oncall) before Claude’s first use:** It can start at `always_awake`, and that person can pick another mode.
- **Neither:** Claude uses `automatic`.

### What a reply mode request returns

| You send | To | Result |
|----|----|----|
| `null` | A workspace or a channel that stores no reply mode | No change |
| `null` | A channel that stores a reply mode | `400` |
| A value other than `null` | A workspace or a channel that can’t store a reply mode | `400` |
| A string, or an object with no `type` or an unknown `type` | A channel or workspace | `400` |
| `always_awake` or `thread` | A channel where that mode isn’t available | `400`, unless the channel already stores that mode |

If the refused request also set the channel up, its `error_code` is [`slack_channel_set_up_settings_refused`](manage-claude-claude-tag-api-troubleshooting.md#slack-channel-set-up-settings-refused). Otherwise, the `400` response has no `error_code`.

## Restricted runner pools

A restricted pool is a self-hosted runner pool that only some members may use. An organization owner moves a channel or workspace onto or off one in claude.ai.

| Request | Result |
|----|----|
| Read a level that’s on a restricted pool | The pool’s `ccpool_` ID, like any other |
| Resend that ID to the level that stores it | No change to the environment |
| Put a level on a pool that every member may use | Allowed |
| Put a level on a restricted pool | `400` with `runner_pool_restricted` |
| Change or clear the environment of a level on a restricted pool | `400` with `runner_pool_restricted` |

If a refused request also set the channel up, its `error_code` is `slack_channel_set_up_settings_refused` instead.

[PreviousClaude Tag API troubleshooting](manage-claude-claude-tag-api-troubleshooting.md)[NextClaude Tag API rules and limits](manage-claude-claude-tag-api-rules-and-limits.md)
