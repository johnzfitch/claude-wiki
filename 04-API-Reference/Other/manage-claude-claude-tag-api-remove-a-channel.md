---
title: "Remove a channel from Claude Tag - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/claude-tag-api/remove-a-channel"
category: "04-API-Reference/Other"
fetched_at: "2026-12-22T06:28:11Z"
tags: ["api"]
---

**Beta**The Claude Tag API is available to Claude Enterprise organizations only.

1.  [Admin](manage-claude-administering-claude.md)
2.  [Claude Tag API](manage-claude-claude-tag-api.md)

# Remove a channel from Claude Tag

Delete a Slack channel’s settings, sessions, and memory from Claude Tag.

Removing a channel deletes data from Claude Tag, including the channel’s settings, sessions, and memory. The [Claude Tag API](manage-claude-claude-tag-api.md) makes the same removal that an organization owner makes in claude.ai. Removal doesn’t delete, archive, or change the Slack channel or any of its messages.

## When to remove a channel

Remove a channel when you:

- Retire a channel that used Claude
- Don’t need a channel’s sessions or memory anymore

To keep Claude out of a channel, [change the channel’s settings](manage-claude-claude-tag-api-settings.md#change-a-channel) to turn Claude off instead. To clear its settings but keep its sessions and memory, do a [channel reset](manage-claude-claude-tag-api-channel-rules.md#reset).

## How channel removal works

Removal deletes the following from Claude Tag:

- The channel’s stored settings and [Bundle attachments](manage-claude-claude-tag-api-bundles.md#attach), but not the Bundles or their contents
- Its configuration that the API doesn’t show, such as its own lists of plugins, skills, and [channel managers](https://claude.com/docs/claude-tag/concepts/glossary#channel-manager)
- Its [Claude Tag sessions](https://claude.com/docs/claude-tag/concepts/glossary#session) and their transcripts, including running sessions
- Its memory, which is what Claude keeps about the channel between sessions
- Its routines (scheduled tasks) and the artifacts published from the channel

Some data can remain, including the following:

- Some sessions that were restarted or expired, and their transcripts
- Artifacts that a person now owns or that were published before the channel got its [current ID](manage-claude-claude-tag-api-channel-rules.md#id-changes)
- [Workspace notes](https://claude.com/docs/claude-tag/users/memory#channel-and-workspace-memory) that Claude saved from the channel
- Files on your self-hosted runners
- The memory and other data of a channel shared across an [Enterprise Grid](manage-claude-claude-tag-api-channel-rules.md#enterprise-grid)

For other ways to delete data, see [Delete data or request deletion](https://claude.com/docs/claude-tag/concepts/data-lifecycle#delete-data-or-request-deletion) in the Claude Tag documentation.

A removed channel has no settings of its own, so it [inherits whether Claude is on](manage-claude-claude-tag-api-setting-values.md#inheritance), such as from its Slack workspace. Removal doesn’t change the inherited value:

- **Off:** Claude stays off in the channel.
- **On:** Claude answers on its next mention. That mention sets the channel up again with a new ID, no settings of its own, and none of the deleted memory.

## Basic usage

Turn Claude off in the channel, check what it inherits, and then remove it. The sample needs the Enterprise Admin API key from the [Claude Tag API prerequisites](manage-claude-claude-tag-api.md#prerequisites) in `ANTHROPIC_API_KEY`.

To protect channels in use, the API usually refuses a removal while Claude is on.

1.  1

    ### Turn Claude off in the channel

    Follow [Change a channel’s settings](manage-claude-claude-tag-api-settings.md#change-a-channel) to find its `slch_` ID and set `enabled` to `false`.

    With a [restricted compliance configuration](manage-claude-claude-tag-api-troubleshooting.md#compliance-configuration-restricted), such as zero data retention, only find the ID. You can’t change the setting, and removal works even while Claude is on.

2.  2

    ### Check what the channel inherits

    If Claude must stay off, call [List Slack Workspaces](../Admin/beta-organization-claude-tag-slack-workspaces-list.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. with `include_inherited` set to `true` and find the channel’s workspace. If its `enabled` setting is `true`, removal would turn Claude back on, so keep the channel.

    This check isn’t enough for a [channel shared across an Enterprise Grid](manage-claude-claude-tag-api-setting-values.md#grid-inheritance). Keep such a channel and [limit Claude in it](https://claude.com/docs/claude-tag/admins/restrict-access#limit-claude-in-a-channel-shared-across-workspaces) if Claude must stay off.

3.  3

    ### Send the removal request

    
    You can’t undo a removal, which [deletes the channel’s configuration, sessions, memory, routines, and artifacts](#after-removal).

    Check the channel in claude.ai first, because removal also deletes configuration that the API doesn’t show, such as the channel’s list of plugins.

    Next, [export any transcripts](manage-claude-compliance-sessions.md#retrieve-remote-sessions) that you must keep. They name the channel by its [agent ID](manage-claude-claude-tag-api-activity-feed-events.md#ids).

    Then, send a delete request with the `slch_` ID:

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

    deleted = client.beta.organization.claude_tag.slack_channels.delete(
        "slch_011CZkZmRt4vNq8sHbYw2KdX"
    )

    print(deleted.slack_channel_id)
    ```

    The response confirms the removal:

    Response

    

    ``` shiki
    {
      "type": "slack_channel_deleted",
      "slack_channel_id": "slch_011CZkZmRt4vNq8sHbYw2KdX",
      "id": "slch_011CZkZmRt4vNq8sHbYw2KdX"
    }
    ```

From then on, requests with the channel’s ID return `404`. Its settings and Bundle attachments are gone at once, and the rest is deleted in the background.

If the removal returns `400`, check the [channel removal rules](manage-claude-claude-tag-api-channel-rules.md#cannot-remove). For other failures, see [Claude Tag API troubleshooting](manage-claude-claude-tag-api-troubleshooting.md).

## Reference



[Remove Slack Channel](../Admin/beta-organization-claude-tag-slack-channels-delete.md)

Look up the endpoint’s parameters and responses



[Claude Tag channel and workspace rules](manage-claude-claude-tag-api-channel-rules.md)

Look up setup, removal, and Enterprise Grid rules

[PreviousAudit settings](manage-claude-claude-tag-api-audit.md)[NextBundles](manage-claude-claude-tag-api-bundles.md)
