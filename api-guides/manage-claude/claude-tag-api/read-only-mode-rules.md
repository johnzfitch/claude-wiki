---
title: "Claude Tag read-only mode rules"
source_url: https://platform.claude.com/docs/en/manage-claude/claude-tag-api/read-only-mode-rules
description: "The manual changes that claude.ai and Slack refuse while read-only mode is on, and the ones that they allow."
---

# Claude Tag read-only mode rules

> **Beta:** The Claude Tag API is available to Claude Enterprise organizations only.

These rules apply to changes that people make in claude.ai and Slack while [Claude Tag read-only mode](read-only-mode.md) is on. A refused change is refused even for an organization owner.

An allowed change can replace what you set through the API because the later change wins. While the mode is off, people can replace any setting or Bundle attachment.

## Setting changes

The rules for [Claude Tag settings](setting-values.md#settings) cover channels, group direct messages, workspaces, and the Slack defaults (Claude Tag’s **Slack** page in claude.ai).

| Setting | Result of a change |
| --- | --- |
| Whether Claude is on (`enabled`) | Refused |
| [Guest policy](setting-values.md#guest-policy) (`guest_policy`) | Refused |
| `instructions` or `model` | Refused, unless made in Slack on a [group direct message](channel-rules.md#group-direct-messages) |
| Environment (`environment_id`) | Refused, except to start or stop using a [self-hosted runner pool](setting-values.md#accepted-values) |
| [Reply mode](setting-values.md#reply-mode) (`reply_mode`) | Allowed |
| A Claude Tag setting that the API doesn’t manage | Allowed for an organization owner and for other people who can save it on a channel |

## Channel changes

| Change | Result |
| --- | --- |
| Setting a channel up in claude.ai’s administrative settings | Refused |
| Removing a channel from Claude Tag | Refused, unless the channel has a [setting that stops the API from removing it](channel-rules.md#channel-removal-rules) |
| Deleting a channel in Slack, which also removes it from Claude Tag | Allowed |

### Actions that still set up a channel

These allowed actions can [set up a channel](channel-rules.md#setup-and-ownership) as a side effect, so it appears in the API’s list of channels:

* Using Claude in the channel for the first time
* Saving an allowed setting on the channel
* Adding Claude to the channel in Slack, unless Claude is off there

Adding Claude can set up a Slack Connect channel (one shared with another organization) even where Claude is off. That happens if Claude can’t confirm that a full member of your organization added it. The channel then stores the guest policy `restrict`.

## Workspace changes

These rules cover Slack workspaces and [Enterprise Grids](channel-rules.md#enterprise-grid).

| Change | Result |
| --- | --- |
| Making a new connection to a workspace or Grid | Allowed for an organization owner |
| Adding a workspace of a connected Grid by hand | Refused |
| Using Claude in a Grid workspace for the first time, which sets it up automatically | Allowed |
| Disconnecting a workspace or Grid in claude.ai | Refused |
| Uninstalling Claude’s Slack app, which can disconnect a workspace and [delete the workspace’s data](../../../claude-apps/claude-tag/concepts/data-lifecycle.md#actions-in-slack) | Allowed |

## Bundle changes

Read-only mode doesn’t fully lock the access that [Claude Tag Bundles](bundles.md) give. Each allowed change in this section can affect what Claude can use in a channel.

### What a Bundle holds

In claude.ai, people change what a Bundle holds, including its instructions, repositories, plugins, credentials, and domains.

| Change | Result |
| --- | --- |
| Creating a Bundle or changing what it holds | Allowed for an organization owner or a [Claude Tag admin](../../../claude-apps/claude-tag/concepts/glossary.md#claude-tag-admin). [Some other people can make limited changes](bundle-rules-and-limits.md#who-can-change-a-bundle-in-claudeai). |
| Changing what a [channel’s own Bundle](bundle-rules-and-limits.md#bundles-that-claude-tag-manages) holds | Also allowed for people who can edit the channel |
| Turning a Bundle into the [on-call Bundle](bundle-rules-and-limits.md#the-on-call-bundle) or back into a normal one | Refused |

### Where a Bundle is attached

People can attach, detach, and delete the on-call Bundle and a channel’s own Bundle, wherever they’re attached. These rules apply to every other Bundle:

| Change | Result |
| --- | --- |
| Attaching or detaching it on a channel, group direct message, or workspace | Refused |
| Deleting it while it’s attached to a channel, group direct message, or workspace | Refused |
| Attaching or detaching it anywhere else, such as on the Slack defaults | Allowed |

Read-only mode doesn’t cover [channel rules](../../../claude-apps/claude-tag/admins/attach-to-scope.md#attach-a-bundle-to-channels-by-name), which apply a Bundle in many channels at once. By setting one, a person can still give Claude a Bundle’s access in a channel.

## Changes that the API can’t make either

Some refused changes aren’t available through the API, whether the mode is on or off. To make one, an organization owner must [turn read-only mode off](read-only-mode.md#turn-on-read-only-mode) first. Examples include:

* Making a refused setting change on the Slack defaults
* Disconnecting a workspace or Grid
* Attaching a Bundle to a group direct message

## Availability

- **Status:** beta (beta header `experimental-claude-tag-2026-10-21`)
