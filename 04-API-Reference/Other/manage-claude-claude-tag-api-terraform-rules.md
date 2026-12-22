---
title: "Claude Tag Terraform rules - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/claude-tag-api/terraform-rules"
category: "04-API-Reference/Other"
fetched_at: "2026-12-22T06:27:51Z"
tags: ["api"]
---

**Beta**The Claude Tag API is available to Claude Enterprise organizations only.

1.  [Admin](manage-claude-administering-claude.md)
2.  [Claude Tag API](manage-claude-claude-tag-api.md)

# Claude Tag Terraform rules

The Claude Tag resources and data sources in Terraform, and the rules for what an apply clears, keeps, and removes.

These rules apply when you [manage Claude Tag with Terraform](manage-claude-claude-tag-api-terraform.md). The provider sends the beta header for you. The Claude Tag API’s [setting values](manage-claude-claude-tag-api-setting-values.md), [rate limits](manage-claude-claude-tag-api-rules-and-limits.md#rate-limits), and [error codes](manage-claude-claude-tag-api-troubleshooting.md#errors) also apply.

## Provider configuration

The provider block takes your Claude Enterprise organization’s ID in `organization_id`. While that organization is active in claude.ai, the [Account settings](https://claude.ai/settings/account) page (**Settings \> Account**) shows it as **Organization ID**.

The provider needs an [Enterprise Admin API key](manage-claude-admin-api-keys.md#create-a-key-for-a-claude-enterprise-organization) for that organization. The [organization pin](cli-sdks-libraries-sdks-terraform-behavior.md#organization-pin) stops the provider if the key belongs to another one.

A Claude Console organization is separate from a Claude Enterprise organization. To manage both, use the provider’s [multiple identities](cli-sdks-libraries-sdks-terraform-authentication.md#multiple-identities), with a provider block for each.

## Resources

The [Terraform Registry](https://registry.terraform.io/providers/anthropics/anthropic/latest/docs) lists each resource’s arguments and attributes. Check it for settings that are objects in the API, such as `guest_policy`. They take a different form in Terraform.

The provider has these resources:

- **`anthropic_beta_claude_tag_slack_channel`:** A channel’s setup, settings, and removal
- **`anthropic_beta_claude_tag_slack_workspace`:** A Slack workspace’s settings
- **`anthropic_beta_claude_tag_bundle_target`:** A [Bundle target](manage-claude-claude-tag-api-bundles.md#how), which attaches a Bundle to a channel or workspace

The channel resource takes Slack’s own workspace and channel IDs in `slack`. The workspace resource takes the `slws_` [Claude Tag ID](manage-claude-claude-tag-api-rules-and-limits.md#ids) in `id`.

No resource creates a Bundle or connects a workspace. You can do both in claude.ai.

The `anthropic_workspace` resource is unrelated. It manages a Claude Platform workspace.

## Data sources

The provider has these data sources:

- **`anthropic_beta_claude_tag_slack_channel`:** One channel
- **`anthropic_beta_claude_tag_slack_channels`:** The channels that are set up in a workspace
- **`anthropic_beta_claude_tag_slack_workspace`:** One workspace
- **`anthropic_beta_claude_tag_slack_workspaces`:** Your workspaces that are set up
- **`anthropic_beta_claude_tag_bundle`:** One Bundle
- **`anthropic_beta_claude_tag_bundles`:** Your organization’s Bundles
- **`anthropic_beta_claude_tag_bundle_target`:** One Bundle target
- **`anthropic_beta_claude_tag_bundle_targets`:** A Bundle’s targets

Arguments of the data sources for one channel or workspace include:

- **`find_one_by`:** Finds the `slch_` or `slws_` ID from Slack’s own IDs, as in [Manage a workspace](manage-claude-claude-tag-api-terraform.md#manage-a-workspace).
- **`include_inherited = true`:** Reads the settings that apply after inheritance, instead of the stored ones.

## What Terraform clears

The channel and workspace resources require `settings`. A direct API request leaves an omitted setting unchanged, but Terraform clears each of these five settings that you leave out:

- `enabled`
- `instructions`
- `model`
- `environment_id`
- `guest_policy`

The channel or workspace then [inherits that setting](manage-claude-claude-tag-api-setting-values.md#inheritance). You can’t recover the value that was stored. Applying `settings = {}` clears all five.

Clearing a `guest_policy` of `restrict` can let Claude answer while a Slack guest is in the channel.

A channel’s [reply mode](manage-claude-claude-tag-api-setting-values.md#reply-mode) (`reply_mode`) keeps its value when you leave it out.

### The first apply

A workspace resource’s first apply always clears the settings that you leave out. A channel resource’s first apply does if the channel is [already set up](manage-claude-claude-tag-api-channel-rules.md#set-up-and-ownership).

The plan warns that the apply clears settings, but it doesn’t list the stored values. To see and keep them, [import the channel or workspace](manage-claude-claude-tag-api-terraform.md#import) first.

### If you leave out `enabled`

Claude is on when no [settings level](manage-claude-claude-tag-api-setting-values.md#inheritance) sets `enabled`. The effect of leaving it out depends on the stored value:

- **Stored `false`:** Clearing it turns Claude on unless the inherited value is `false`. To keep Claude off, set `enabled = false`.
- **Stored `true`:** Clearing it turns Claude off if the inherited value is `false`.

## Changes made outside Terraform

The next apply reverts changes made in claude.ai or Slack to the [five settings that Terraform clears](#what-terraform-clears). It restores a setting that you declare and clears one that you leave out. You can stop such changes or keep them:

- **Stop most changes:** Ask an organization owner to turn on [Claude Tag read-only mode](manage-claude-claude-tag-api-read-only-mode.md), which doesn’t block the provider.
- **Keep changes to a setting:** Add it to `ignore_changes` in the resource’s `lifecycle` block, as in `ignore_changes = [settings.instructions]`.

`ignore_changes` has no effect on the [first apply](#first-apply), which still clears a setting that you leave out.

## Restricted runner pools

If a channel or workspace stores a [restricted runner pool](manage-claude-claude-tag-api-setting-values.md#restricted-pools), set `environment_id` to that pool’s `ccpool_` ID. The channel or workspace data source returns it in `settings.environment_id`.

An apply that would change or clear the ID fails with [`runner_pool_restricted`](manage-claude-claude-tag-api-troubleshooting.md#runner-pool-restricted) and stores none of that resource’s changes. That includes the first apply and an apply of `settings = {}`.

After an organization owner moves a channel or workspace onto a restricted pool, each apply fails until `environment_id` names the pool.

## Restricted compliance configurations

A [restricted compliance configuration](manage-claude-claude-tag-api-troubleshooting.md#compliance-configuration-restricted), such as zero data retention, limits what an apply can do:

- **Setting up a channel, attaching a Bundle, or changing a setting:** The API refuses the request.
- **Removing a channel:** The API removes it even while Claude is on. Don’t change `enabled` first.

## What destroying a resource does

| Resource | Result |
|----|----|
| Channel | [Removes the channel from Claude Tag](manage-claude-claude-tag-api-remove-a-channel.md), including its sessions and memory, which you can’t undo |
| Workspace | Stops managing the workspace, which keeps its settings |
| Bundle target | Detaches the Bundle |

To clear a workspace’s settings, apply `settings = {}` before you destroy the resource. That apply [can turn Claude on or off](#cleared-enabled) across the workspace, and it fails on a [restricted pool](#restricted-pools).

To keep a channel or a Bundle target, use a `removed` block, as in [Stop managing a channel](manage-claude-claude-tag-api-terraform.md#stop-managing). You can instead run `terraform state rm` before you delete the resource block.

### Deletion protection

These actions destroy the channel resource:

- Running `terraform destroy`
- Deleting the resource block
- Changing the `slack` argument

While the channel resource’s `deletion_protection` argument is `true`, the plan for each of them fails. Protection follows these rules:

- One apply can’t both turn it off and remove the channel. The provider reads the argument from state, not from your configuration.
- It’s on by default, including for an imported channel.
- It doesn’t stop a `removed` block or `terraform state rm`.

The provider’s [deletion protection](cli-sdks-libraries-sdks-terraform-behavior.md#deletion-protection) rules say what else it covers.

### When the API refuses a removal

The fix depends on the cause:

- **Claude is on in the channel:** The error code is [`slack_channel_enabled`](manage-claude-claude-tag-api-troubleshooting.md#slack-channel-enabled). Apply `enabled = false` first. To check whether Claude is on, read `settings.enabled` from the channel’s data source with `include_inherited = true`.
- **The channel has a [setting that stops the API from removing it](manage-claude-claude-tag-api-channel-rules.md#cannot-remove):** The error is a `400` with no code, and turning Claude off doesn’t help. [Stop managing the channel](manage-claude-claude-tag-api-terraform.md#stop-managing) and ask an organization owner to remove it in claude.ai.

### Channel replacement

Changing the `slack` argument replaces the resource, which affects both channels:

- **Old channel:** The apply [removes the channel from Claude Tag](manage-claude-claude-tag-api-remove-a-channel.md), which you can’t undo. Before you apply, check the channel in claude.ai for configuration that Terraform doesn’t show, such as its list of plugins. The new channel doesn’t get that configuration or the old channel’s sessions or memory, so also [export any transcripts](manage-claude-compliance-sessions.md#retrieve-remote-sessions) that you must keep. They name the channel by its [agent ID](manage-claude-claude-tag-api-activity-feed-events.md#ids).
- **New channel:** If it’s already set up, the apply clears settings as any [first apply](#first-apply) does.

A replacement takes three applies. If the first sets `enabled = false`, Claude is off in the new channel between the second and third. Make these changes:

| Apply | Change to the resource block |
|----|----|
| First | `deletion_protection = false`, plus `enabled = false` if Claude is on in the old channel |
| Second | The new channel’s IDs in `slack` |
| Third | `deletion_protection = true` and the `enabled` value that the new channel needs |

[PreviousRead-only mode rules](manage-claude-claude-tag-api-read-only-mode-rules.md)[NextActivity Feed events](manage-claude-claude-tag-api-activity-feed-events.md)
