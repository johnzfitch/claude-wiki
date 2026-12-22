---
title: "Manage Claude Tag with Terraform - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/claude-tag-api/terraform"
category: "04-API-Reference/Other"
fetched_at: "2026-12-22T06:28:11Z"
tags: ["api"]
---

**Beta**The Claude Tag API is available to Claude Enterprise organizations only.

1.  [Admin](manage-claude-administering-claude.md)
2.  [Claude Tag API](manage-claude-claude-tag-api.md)

# Manage Claude Tag with Terraform

Declare and import Slack channel and workspace settings, and stop managing or remove a channel.

Terraform is a tool that manages systems from configuration files. The `anthropic_beta_claude_tag_*` resources in Anthropic’s Terraform provider call the [Claude Tag API](manage-claude-claude-tag-api.md) for you. Changes to Claude’s behavior in Slack then go through the same review as your infrastructure.

## When to use Terraform for Claude Tag

Use Terraform for Claude Tag when you:

- Keep your other configuration in Terraform
- Want to review a plan before Claude’s settings change in Slack

If you run your own pipeline, [sync settings from version control](manage-claude-claude-tag-api-settings.md#sync) with the API instead.

## How Terraform for Claude Tag works

A resource declares the complete settings of one Slack channel or workspace. Terraform [clears a setting that you leave out](manage-claude-claude-tag-api-terraform-rules.md#what-terraform-clears), except a channel’s [reply mode](manage-claude-claude-tag-api-setting-values.md#reply-mode). An [inherited value](manage-claude-claude-tag-api-setting-values.md#inheritance) then applies, such as the workspace’s value in a channel.

## Before you begin

You need the [Claude Tag API prerequisites](manage-claude-claude-tag-api.md#prerequisites) and the following:

- **An Enterprise Admin API key:** The provider reads the key from the `ANTHROPIC_API_KEY` environment variable. The key needs the `read:claude_tag` scope, plus `write:claude_tag` to apply changes.
- **A configured provider:** Install the [Terraform provider](cli-sdks-libraries-sdks-terraform.md). In the provider block, set `organization_id` to your Claude Enterprise organization’s ID. [Provider configuration](manage-claude-claude-tag-api-terraform-rules.md#provider-configuration) says where to find the ID.

## Manage a channel

Add a channel resource to [set a channel up in Claude Tag](manage-claude-claude-tag-api-channel-rules.md#set-up-and-ownership) and manage its settings. First, [look up the channel](manage-claude-claude-tag-api-settings.md#change-a-channel) with the API:

- **The lookup doesn’t return it:** Add the resource.
- **The lookup returns it:** The channel is already set up. [Import the channel](#import), or write each setting that you want to keep.



If the channel is already set up, the first apply clears stored settings that `settings` leaves out, and you can’t restore them. Clearing them can turn Claude on or off.

Put Slack’s own IDs in `slack` and run `terraform apply`. This block turns Claude on in the channel and stores instructions:

```python
resource "anthropic_beta_claude_tag_slack_channel" "incidents" {
  slack = {
    workspace_id = "T01ABCD2EFG"
    channel_id   = "C0123456789"
  }

  settings = {
    enabled = true

    instructions = <<-EOT
      Answer in the thread of the alert or report you're asked about.
      Lead with what's broken and who's affected, then the next step.
    EOT
  }
}
```



Don’t change `slack` to another channel later. With deletion protection off, that [channel replacement](manage-claude-claude-tag-api-terraform-rules.md#replace-the-channel) removes the first channel and deletes its sessions and memory. You can’t undo it.

## Manage a workspace

Add a workspace resource to manage the settings of a Slack workspace that’s already set up, such as one that an organization owner connected. Write each setting that you want to keep, or [import the workspace](#import) instead.

Before you turn Claude on in a newly connected workspace, check the [Claude Tag spend limit](https://claude.com/docs/claude-tag/admins/set-spend-limit). Claude Tag has no monthly limit of its own until someone saves one in claude.ai.



The workspace’s first apply clears stored settings that `settings` leaves out, and you can’t restore them. Clearing them can turn Claude on or off.

This example turns Claude on in every channel that doesn’t set its own value. The data source finds the workspace’s [`slws_` ID](manage-claude-claude-tag-api-rules-and-limits.md#ids) from Slack’s own ID:

```python
data "anthropic_beta_claude_tag_slack_workspace" "main" {
  find_one_by = {
    slack_workspace_id = "T01ABCD2EFG"
  }
}

resource "anthropic_beta_claude_tag_slack_workspace" "main" {
  id = data.anthropic_beta_claude_tag_slack_workspace.main.id

  settings = {
    enabled = true
  }
}
```



Destroying the workspace resource keeps the workspace and its settings.

## Import a channel or workspace

To manage a channel that’s already set up and keep its stored settings, import it:

1.  [Find the channel’s `slch_` ID](manage-claude-claude-tag-api-settings.md#change-a-channel), which isn’t Slack’s own ID.

2.  Instead of writing a resource block, add an `import` block with the `slch_` ID:

    ``` shiki
    import {
      to = anthropic_beta_claude_tag_slack_channel.incidents
      id = "slch_011CZkZmRt4vNq8sHbYw2KdX"
    }
    ```

    

3.  Run `terraform plan -generate-config-out=channel.tf`. Terraform writes a resource block with the stored settings to `channel.tf`.

4.  Review the generated settings.

5.  Run `terraform apply`. You can then delete the `import` block.

Import a workspace the same way, with an `anthropic_beta_claude_tag_slack_workspace` address and the `slws_` ID that [List Slack Workspaces](../Admin/beta-organization-claude-tag-slack-workspaces-list.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. returns.

## Stop managing a channel

Use `removed` blocks to stop managing a channel and keep it in Claude Tag.

1.  1

    ### Keep the channel

    Replace the channel’s resource block with a `removed` block that sets `destroy = false`:

    ``` shiki
    removed {
      from = anthropic_beta_claude_tag_slack_channel.incidents

      lifecycle {
        destroy = false
      }
    }
    ```

    

2.  2

    ### Keep any Bundle attachments

    An `anthropic_beta_claude_tag_bundle_target` resource attaches a [Claude Tag Bundle](manage-claude-claude-tag-api-bundles.md), and destroying one detaches it. If the channel has such resources, replace each with a `removed` block that sets `destroy = false`.

3.  3

    ### Apply the change

    Run `terraform apply`.

## Remove a channel

Destroy the channel resource to [remove a channel from Claude Tag](manage-claude-claude-tag-api-remove-a-channel.md).

A removed channel inherits whether Claude is on, so Claude can come back. If you only want Claude off, keep the resource and set `enabled = false`.



Removing a channel can’t be undone. It deletes the channel’s settings, sessions, memory, and [other Claude Tag data](manage-claude-claude-tag-api-remove-a-channel.md#after-removal), even if Terraform didn’t set the channel up.

The resource has [deletion protection](manage-claude-claude-tag-api-terraform-rules.md#deletion-protection), so a removal takes two applies:

1.  1

    ### Turn off protection and Claude

    Set `deletion_protection = false` on the resource, outside `settings`. The API usually refuses a removal while Claude is on, even by inheritance, so also set `enabled = false` in `settings`.

    With a [restricted compliance configuration](manage-claude-claude-tag-api-terraform-rules.md#restricted-compliance), removal works while Claude is on, so don’t change `enabled`.

    Run `terraform apply`.

2.  2

    ### Destroy the resource

    Check the channel in claude.ai first, because removal also deletes configuration that Terraform doesn’t show, such as the channel’s list of plugins.

    Next, [export any transcripts](manage-claude-compliance-sessions.md#retrieve-remote-sessions) that you must keep. They name the channel by its [agent ID](manage-claude-claude-tag-api-activity-feed-events.md#ids). Then, delete the resource block and run `terraform apply` again.

If an apply fails, check [when the API refuses a removal](manage-claude-claude-tag-api-terraform-rules.md#removal-conditions) or look up the error in [Claude Tag API troubleshooting](manage-claude-claude-tag-api-troubleshooting.md).

## Considerations

Terraform reverts manual edits. The next apply undoes most [changes made outside Terraform](manage-claude-claude-tag-api-terraform-rules.md#outside-changes). To stop most manual edits before they happen, use [Claude Tag read-only mode](manage-claude-claude-tag-api-read-only-mode.md).

## Reference



[Claude Tag Terraform rules](manage-claude-claude-tag-api-terraform-rules.md)

Look up resources, data sources, and what an apply clears or removes



[Claude Tag setting values and inheritance](manage-claude-claude-tag-api-setting-values.md)

Look up each setting’s values, limits, and inheritance rule

[PreviousRead-only mode](manage-claude-claude-tag-api-read-only-mode.md)[NextClaude Tag API troubleshooting](manage-claude-claude-tag-api-troubleshooting.md)
