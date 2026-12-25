---
title: "Targets (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/claude_tag/bundles/targets
description: "Attach Bundle, Detach Bundle, List Bundle Targets, Get Bundle Target"
---

# Targets (Beta)

## List Bundle Targets

**GET** `/v1/organizations/claude_tag/bundles/{bundle_id}/targets`

List the Slack channels and Slack workspaces a Bundle is attached to, newest first by `created_at`. Only channels and workspaces the organization owns are listed; a Bundle that is attached to anything else has no Bundle Target for it.

[Parameters, response and examples](targets/list.md)

## Attach Bundle

**POST** `/v1/organizations/claude_tag/bundles/{bundle_id}/targets`

Attach a Bundle to a Slack channel or a Slack workspace. A Bundle attached to a workspace can be used in the workspace and in every channel in it. Attaching a Bundle to a channel or workspace it is already attached to returns the existing Bundle Target. The channel or workspace must be set up: attaching never sets a channel up. A group direct message takes no Bundle and returns 400.

[Parameters, response and examples](targets/create.md)

## Get Bundle Target

**GET** `/v1/organizations/claude_tag/bundles/{bundle_id}/targets/{target_id}`

Get one Bundle Target. Returns 404 when `target_id` is the identifier of another Bundle's Bundle Target, or the Bundle Target was detached.

[Parameters, response and examples](targets/retrieve.md)

## Detach Bundle

**DELETE** `/v1/organizations/claude_tag/bundles/{bundle_id}/targets/{target_id}`

Detach a Bundle from a Slack channel or a Slack workspace. A repeated detach returns 404.

[Parameters, response and examples](targets/delete.md)

## Domain types

### Beta Claude Tag Bundle Target

- `BetaClaudeTagBundleTarget = BetaClaudeTagSlackChannelBundleTarget or BetaClaudeTagSlackWorkspaceBundleTarget`

  One Bundle attached to one Slack channel or one Slack workspace. More types of target can be added.

  - `BetaClaudeTagSlackChannelBundleTarget object`

    One Bundle attached to one Slack channel. The Bundle can be used in that channel only.

    - `type: "slack_channel"`
    - `id: string`

      The Bundle Target's identifier. Starts with `btgt_`. No two Bundle Targets have the same one, and the same Bundle and target always give the same one, also after a detach and a new attach. It is opaque.

    - `created_at: string`

      Time the Bundle was attached.

      format: date-time

    - `slack_channel_id: string`

      The identifier of the Slack channel the Bundle is attached to, starting with `slch_`. It is the channel object's `id`, not Slack's `channel_id`.

  - `BetaClaudeTagSlackWorkspaceBundleTarget object`

    One Bundle attached to one Slack workspace. The Bundle can be used in the workspace and in every channel in it.

    - `type: "slack_workspace"`
    - `id: string`

      The Bundle Target's identifier. Starts with `btgt_`. No two Bundle Targets have the same one, and the same Bundle and target always give the same one, also after a detach and a new attach. It is opaque.

    - `created_at: string`

      Time the Bundle was attached.

      format: date-time

    - `slack_workspace_id: string`

      The identifier of the Slack workspace the Bundle is attached to, starting with `slws_`.

### Beta Claude Tag Bundle Target Create

- `BetaClaudeTagBundleTargetCreate = BetaClaudeTagSlackChannelBundleTargetCreate or BetaClaudeTagSlackWorkspaceBundleTargetCreate`
  - `BetaClaudeTagSlackChannelBundleTargetCreate object`

    Attach the Bundle to a Slack channel.

    - `type: "slack_channel"`
    - `slack_channel_id: string`

      The identifier of the Slack channel to attach the Bundle to, starting with `slch_`. It is the channel object's `id`, not Slack's `channel_id`.

      minLength: 8, maxLength: 64

  - `BetaClaudeTagSlackWorkspaceBundleTargetCreate object`

    Attach the Bundle to a Slack workspace.

    - `type: "slack_workspace"`
    - `slack_workspace_id: string`

      The identifier of the Slack workspace to attach the Bundle to, starting with `slws_`.

      minLength: 8, maxLength: 64

### Beta Claude Tag Deleted Bundle Target

- `BetaClaudeTagDeletedBundleTarget object`

  Confirms that a Bundle was detached.

  - `type: "bundle_target_deleted"`
  - `bundle_target_id: string`

    The identifier the Bundle Target had.

  - `id: string`

    **Deprecated**: Use `bundle_target_id` instead. It always has the same value as `id`.

    The identifier the Bundle Target had.

### Beta Claude Tag Slack Channel Bundle Target

- `BetaClaudeTagSlackChannelBundleTarget object`, described above

### Beta Claude Tag Slack Channel Bundle Target Create

- `BetaClaudeTagSlackChannelBundleTargetCreate object`, described above

### Beta Claude Tag Slack Workspace Bundle Target

- `BetaClaudeTagSlackWorkspaceBundleTarget object`, described above

### Beta Claude Tag Slack Workspace Bundle Target Create

- `BetaClaudeTagSlackWorkspaceBundleTargetCreate object`, described above
