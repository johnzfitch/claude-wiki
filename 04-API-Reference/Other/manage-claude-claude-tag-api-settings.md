---
title: "Change Claude Tag settings - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/claude-tag-api/settings"
category: "04-API-Reference/Other"
fetched_at: "2026-12-22T06:28:42Z"
tags: ["api"]
---

**Beta**The Claude Tag API is available to Claude Enterprise organizations only.

1.  [Admin](manage-claude-administering-claude.md)
2.  [Claude Tag API](manage-claude-claude-tag-api.md)

# Change Claude Tag settings

Change or clear Claude Tag settings on Slack channels and workspaces, turn Claude on only in approved channels, and sync settings from version control.

Claude Tag settings control whether Claude is on in Slack and how it behaves, such as its instructions and model. Change them with the [Claude Tag API](manage-claude-claude-tag-api.md) to fit Claude to each team without editing each channel in claude.ai.

## When to adjust Claude Tag settings

Adjust Claude Tag settings when you:

- Need Claude on or off in one channel
- Want the same behavior across a workspace’s channels
- Must approve each channel before Claude answers there
- Keep your Slack configuration in a repository

By default, a channel [inherits its settings](manage-claude-claude-tag-api-setting-values.md#inheritance) from its workspace and your organization’s Slack defaults, which an organization owner sets in claude.ai. Leave a setting alone when the channel should follow them.

If you already use Terraform, [manage Claude Tag with Terraform](manage-claude-claude-tag-api-terraform.md) instead.

## Change a channel’s settings

Find the channel’s `slch_` ID and send only the settings to change. The samples need the Enterprise Admin API key from the [Claude Tag API prerequisites](manage-claude-claude-tag-api.md#prerequisites) in `ANTHROPIC_API_KEY`.

1.  1

    ### Find the channel

    List channels, filtered by Slack’s own IDs for the workspace and the channel:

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

    ``` shiki
    client = anthropic.Anthropic()

    page = client.beta.organization.claude_tag.slack_channels.list(
        slack_workspace_id="T01ABCD2EFG",
        slack_channel_id="C05HJKL6MNP",
    )

    for channel in page.data:
        print(channel.id)
    ```

    Store the returned channel’s ID, which starts with `slch_`.

    If the list is empty, [set up the channel](manage-claude-claude-tag-api.md#basic-usage) to give it an ID. In a Slack Enterprise Grid, first look for the channel [under the Grid’s ID](manage-claude-claude-tag-api-channel-rules.md#grid-channels). For a `404`, see [Lookups by Slack ID](manage-claude-claude-tag-api-channel-rules.md#lookups).

2.  2

    ### Update the channel

    
    Changing a channel’s [guest policy](manage-claude-claude-tag-api-setting-values.md#guest-policy), which sets what Claude does while a Slack guest is present, can end Claude’s [running sessions](https://claude.com/docs/claude-tag/concepts/glossary#session) there.

    Send the `slch_` ID and the settings to change. This request sets `enabled` to `false`, which turns Claude off, and leaves the other settings as they are:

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

    ``` shiki
    client = anthropic.Anthropic()

    channel = client.beta.organization.claude_tag.slack_channels.update(
        "slch_011CZkZmRt4vNq8sHbYw2KdX",
        settings={"enabled": False},
    )

    print(channel.settings.enabled)
    ```

    The response is the channel, with the settings that it stores but not the ones that it inherits.

If the API rejects one setting for a channel or workspace, it stores none of them. Find the fix in [Claude Tag API troubleshooting](manage-claude-claude-tag-api-troubleshooting.md).

## Change a workspace’s settings

Change a workspace’s setting to apply it in every channel that doesn’t set its own. Instructions are the exception: a channel adds its own to the workspace’s.



Changing a workspace’s [guest policy](manage-claude-claude-tag-api-setting-values.md#guest-policy) can end Claude’s running sessions in the channels that inherit it.

Send the workspace’s `slws_` ID, which [List Slack Workspaces](../Admin/beta-organization-claude-tag-slack-workspaces-list.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. returns. This request sets the guest policy to `restrict`, so Claude doesn’t answer while a guest is in a channel:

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

workspace = client.beta.organization.claude_tag.slack_workspaces.update(
    "slws_011CZkZnWa7xPc3uJfZe5LgT",
    settings={"guest_policy": {"type": "restrict"}},
)

print(workspace.settings.guest_policy)
```

## Clear a setting

To make a channel or workspace inherit a setting again, set it to `null`. A setting that you leave out keeps its value. Clearing a stored `false` can turn Claude on. Clearing a guest policy of `restrict` can let Claude answer while a Slack guest is in the channel.

This request clears a channel’s instructions:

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

channel = client.beta.organization.claude_tag.slack_channels.update(
    "slch_011CZkZmRt4vNq8sHbYw2KdX",
    settings={"instructions": None},
)

print(channel.settings.instructions)
```

The response has no instructions, and only the inherited ones apply.

A request that clears either of these stored values returns `400`:

- The [reply mode](manage-claude-claude-tag-api-setting-values.md#reply-mode), which sets how Claude takes part in a channel
- An environment that’s a [restricted runner pool](manage-claude-claude-tag-api-setting-values.md#restricted-pools), which only some members may use and an organization owner chooses in claude.ai

## Turn Claude on only in approved channels

Any member can invite Claude to a public channel. To limit Claude to approved channels, turn it on in each of them and off by default.

### Turn Claude on in a channel

To turn Claude on in an approved channel, follow these steps:

1.  [Set up the channel](manage-claude-claude-tag-api.md#basic-usage) with `enabled` set to `true`. If it’s already set up, it keeps its other settings.
2.  Right after that, [attach each Bundle](manage-claude-claude-tag-api-bundles.md#attach) (a named set of access) that the channel needs, so its first session has its tools.

### Turn Claude off by default



These steps turn Claude off in channels that are in use, so turn it on in your approved channels first.

These steps also turn Claude off in group direct messages. They might turn it off in an approved channel that’s shared across an Enterprise Grid.

To turn Claude off in all other channels, follow these steps once:

1.  If [Claude Tag read-only mode](manage-claude-claude-tag-api-read-only-mode.md) is on, ask an organization owner to turn it off.
2.  Ask the owner to turn off the default, **Enable Claude Tag in Slack**, on the [**Slack** page of Claude Tag settings](https://claude.ai/admin-settings/claude-tag/channels/slack) in claude.ai.
3.  To stop people from turning Claude on by hand, ask the owner to [turn on read-only mode](manage-claude-claude-tag-api-read-only-mode.md#turn-on), which doesn’t block API requests.
4.  [Audit every channel](manage-claude-claude-tag-api-audit.md#audit-every-channel) and workspace. [Clear the setting](#clear-a-setting) `enabled` on each workspace and unapproved channel that stores `true`.

A channel that Claude is invited to later inherits the default, so Claude stays off there.

These steps don’t cover one-to-one direct messages. To limit those or a Grid’s shared channels, see [Limit Claude Tag to specific channels](https://claude.com/docs/claude-tag/admins/restrict-access#limit-claude-tag-to-specific-channels) in the Claude Tag documentation.

## Sync settings from version control



A sync can end running sessions or let Claude answer where it didn’t before.

Before you sync, check for these changes:

- Changing a guest policy can end running sessions.
- Clearing a stored `false` can turn Claude on.
- Clearing a guest policy of `restrict` can let Claude answer while a Slack guest is in the channel.

To make your channels match your configuration, follow these steps:

1.  Key your configuration by Slack’s own IDs and [find each channel](#change-a-channel) by them. Set up any that’s missing.
2.  Compare each returned channel’s [stored values](manage-claude-claude-tag-api-setting-values.md#stored-and-inherited) with your configuration.
3.  Send the settings that differ, and clear the ones that your configuration doesn’t declare.

Step 3 has two exceptions:

- **Reply mode:** You can’t clear it, so leave it out unless your configuration declares one.
- **Restricted runner pool:** If the API refuses the environment with `runner_pool_restricted`, resend the other settings and report the difference to an organization owner.

To stop most manual changes between runs, ask an organization owner to [turn on read-only mode](manage-claude-claude-tag-api-read-only-mode.md#turn-on).

## Reference



[Slack channel endpoints](../Admin/beta-organization-claude-tag-slack-channels.md)

Look up the requests for a channel



[Slack workspace endpoints](../Admin/beta-organization-claude-tag-slack-workspaces.md)

Look up the requests for a workspace



[Claude Tag setting values and inheritance](manage-claude-claude-tag-api-setting-values.md)

Look up each setting’s values, limits, and inheritance rule



[Claude Tag channel and workspace rules](manage-claude-claude-tag-api-channel-rules.md)

Look up setup, removal, and Enterprise Grid rules

[PreviousClaude Tag API](manage-claude-claude-tag-api.md)[NextAudit settings](manage-claude-claude-tag-api-audit.md)
