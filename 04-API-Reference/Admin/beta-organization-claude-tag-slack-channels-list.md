---
title: "List Slack Channels - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/beta/organization/claude_tag/slack_channels/list"
category: "04-API-Reference/Admin"
fetched_at: "2026-12-02T06:25:19Z"
tags: ["api", "slack"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

1.  [API reference](../Endpoints/http.md)
2.  [Beta](../Endpoints/platform-claude-com-http-beta.md)
3.  [Organization](platform-claude-com-http-beta-organization.md)
4.  [Claude Tag](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag)
5.  [Slack Channels](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/slack_channels)

# List Slack Channels

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

GET/v1/organizations/claude_tag/slack_channels

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

List the set-up Slack channels of one Slack workspace, newest first by `created_at`. A channel that is not set up is not listed: Slack holds the full list of a workspace's channels. Pass `slack_channel_id` as well to look one channel up by its Slack identifiers: `data` then holds that channel, or is empty when it is not set up, and `limit` and `page` are ignored. A workspace that the organization owns only through a Slack Enterprise Grid returns 404 until it is set up. With `include_inherited=true` each channel's `settings` holds what applies in it, and the request fails with 503 rather than resolve against a settings level that could not be read. A `page` cursor resumes only a request with the same `include_inherited`.

##### Query parameters

slack_workspace_id: string



The Slack workspace whose channels to list: Slack's identifier for it, as in the channel object's `slack.workspace_id`, not the workspace object's `id`.

include_inherited: optional boolean



When `true`, `settings` holds what applies in each channel once the settings levels above it are taken into account, and every member of `sources` names the level a value comes from. When `false` or left out, `settings` holds what each channel itself stores.



limit: optional number



Number of items to return per page, between 1 and 100. Defaults to 20.

formatint32

page: optional string



Opaque cursor from a previous response's `next_page`.

slack_channel_id: optional string



Slack's identifier for one channel of that workspace, as in the channel object's `slack.channel_id`. It is not the channel object's `id`. With it `data` holds that channel alone, or nothing when the channel is not set up.

##### Headers



"anthropic-version": optional string



The version of the Claude API you want to use.

Read more about versioning and our version history [here](../Endpoints/versioning.md).



"anthropic-beta": optional array of [AnthropicBeta](../Endpoints/platform-claude-com-http-beta.md#anthropic_beta)



This endpoint is in beta: requests must send `experimental-claude-tag-2026-10-21` in this header.

One of the following:

string



"computer-use-2024-10-22"



"computer-use-2025-01-24"



"output-128k-2025-02-19"



"mcp-client-2025-04-04"



"mcp-client-2025-11-20"



"dev-full-thinking-2025-05-14"



"interleaved-thinking-2025-05-14"



"code-execution-2025-05-22"



"context-1m-2025-08-07"



"context-management-2025-06-27"



"model-context-window-exceeded-2025-08-26"



"fast-mode-2026-02-01"



"output-300k-2026-03-24"



"user-profiles-2026-03-24"



"user-profiles-2026-08-18"



"user-profiles-2026-09-04"



"advisor-tool-2026-03-01"



"managed-agents-2026-04-01"



"dreaming-2026-04-21"



"thinking-token-count-2026-05-13"



"server-side-fallback-2026-06-01"



"server-side-fallback-2026-07-01"



"fallback-credit-2026-06-01"



"fallback-credit-2026-07-01"



"agent-memory-2026-07-22"



"mid-conversation-tool-changes-2026-07-01"



"compact-2026-01-12"



"computer-use-2025-11-24"



"mcp-tunnels-2026-06-22"



"structured-outputs-2025-11-13"



"task-budgets-2026-03-13"



"thinking-display-updates-2026-08-18"



"mid-conversation-output-config-2026-07-01"



"thinking-binding-controls-2026-08-01"



"mid-conversation-system-clear-at-2026-08-21"



"compact-2026-09-04"



"inline-tools-2026-09-15"



"mcp-client-2026-09-15"



"ce-plugins-2026-09-01"



"spend-limit-reads-2026-09-26"



"telemetry-destinations-2026-08-11"



"webhooks-2026-10-07"



"admin-user-sign-out-2026-10-08"



"message-threads-2026-08-12"



"analytics-usage-cost-2026-08-24"



"experimental-claude-tag-2026-10-21"



"ce-claude-code-managed-settings-2026-10-06"



"efs-2026-10-01"



"google-managed-data-controls-2026-09-01"



"user-profiles-billing-2026-10-01"





"message-batches-2024-09-24"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"prompt-caching-2024-07-31"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"pdfs-2024-09-25"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"token-counting-2024-11-01"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"token-efficient-tools-2025-02-19"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"files-api-2025-04-14"⁠Deprecated



Sending this value selects the beta response shapes. Removing it moves you to the current shapes, so follow the migration steps: https://platform.claude.com/docs/en/build-with-claude/files#migrate-from-files-api-2025-04-14



"extended-cache-ttl-2025-04-11"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"skills-2025-10-02"⁠Deprecated



Sending this value selects the beta response shapes. Removing it moves you to the current shapes, so follow the migration steps: https://platform.claude.com/docs/en/build-with-claude/skills-guide#migrate-from-skills-2025-10-02



"cache-diagnosis-2026-04-07"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"ce-user-management-2026-07-13"⁠Deprecated



This value is no longer needed. Remove it from your requests.

##### Returns



data: array of [BetaClaudeTagSlackChannel](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/slack_channels#beta_claude_tag_slack_channel) { type: "slack_channel", id, created_at, 4 more }



Channels on this page, newest first.

type: "slack_channel"



id: string



The channel's identifier. Starts with `slch_`. It does not change for as long as the channel is set up, with one exception: a channel that is not configured can get a new one. A channel that is removed and set up again also has a new one. The old one keeps returning 404; look the channel up by its Slack identifiers for the new one.



created_at: string



Time the channel was set up, by whichever route. It does not change for as long as `id` does not.

formatdate-time



settings: [BetaClaudeTagSettings](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag#beta_claude_tag_settings) { enabled, environment_id, guest_policy, 3 more }



What the channel itself stores or, with `include_inherited`, what applies in it. `sources` says which.



slack: [BetaClaudeTagSlackChannelIdentifiers](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag#beta_claude_tag_slack_channel_identifiers) { channel_id, workspace_id }



Slack's own identifiers for the channel.



channel_id: string



Slack's identifier for the channel, starting with `C` or `G`, such as `C0456EFGH`.

minLength2

maxLength32



workspace_id: string



Slack's identifier for the workspace the channel is in, starting with `T`, such as `T0123ABCD`.

minLength2

maxLength32



sources: [BetaClaudeTagSettingSources](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag#beta_claude_tag_setting_sources) { enabled, environment_id, guest_policy, 3 more }



For each setting, the settings level its value in `settings` comes from.



updated_at: string



Time Claude Tag's record of the channel last changed. It moves on every change to a setting, and can also move when something no response holds changes, so a later value says to read the channel again, not that a setting changed. Attaching or detaching a Bundle does not by itself move it.

formatdate-time

next_page: string or null



Cursor for the next page. Null on the last page.

##### Errors

Any method can also return the general [HTTP errors](../Endpoints/errors.md).

Each code below is the value of `error.details.error_code` in the response body.

error code [api_key_scope_missing](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag#beta_api_key_scope_missing)HTTP status 403

The API key lacks the scope the request needs: `read:claude_tag` for a read, `write:claude_tag` for a change.

error code [claude_tag_writes_not_enabled](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag#beta_claude_tag_writes_not_enabled)HTTP status 403

Changes through the Claude Tag API are not enabled for the organization.

error code [compliance_configuration_restricted](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag#beta_compliance_configuration_restricted)HTTP status 403

The organization's compliance configuration does not let Claude Tag store anything new.

error code [organization_level_scoped_api_key_required](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag#beta_organization_level_scoped_api_key_required)HTTP status 403

The credential is not a scoped API key that is bound at the organization level.

List Slack Channels

cURL



```python
curl https://api.anthropic.com/v1/organizations/claude_tag/slack_channels \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: experimental-claude-tag-2026-10-21' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

Response 200







```python
{
  "data": [
    {
      "id": "id",
      "created_at": "2019-12-27T18:11:19.117Z",
      "settings": {
        "enabled": true,
        "environment_id": "environment_id",
        "guest_policy": {
          "type": "allow"
        },
        "instructions": "instructions",
        "model": "model",
        "reply_mode": {
          "type": "automatic"
        }
      },
      "slack": {
        "channel_id": "C0456EFGH",
        "workspace_id": "T0123ABCD"
      },
      "sources": {
        "enabled": {
          "slack_channel_id": "slack_channel_id",
          "type": "slack_channel"
        },
        "environment_id": {
          "slack_channel_id": "slack_channel_id",
          "type": "slack_channel"
        },
        "guest_policy": {
          "slack_channel_id": "slack_channel_id",
          "type": "slack_channel"
        },
        "instructions": [
          {
            "slack_channel_id": "slack_channel_id",
            "type": "slack_channel"
          }
        ],
        "model": {
          "slack_channel_id": "slack_channel_id",
          "type": "slack_channel"
        },
        "reply_mode": {
          "slack_channel_id": "slack_channel_id",
          "type": "slack_channel"
        }
      },
      "type": "slack_channel",
      "updated_at": "2019-12-27T18:11:19.117Z"
    }
  ],
  "next_page": "next_page"
}
```

##### Returns Examples

Response 200







```python
{
  "data": [
    {
      "id": "id",
      "created_at": "2019-12-27T18:11:19.117Z",
      "settings": {
        "enabled": true,
        "environment_id": "environment_id",
        "guest_policy": {
          "type": "allow"
        },
        "instructions": "instructions",
        "model": "model",
        "reply_mode": {
          "type": "automatic"
        }
      },
      "slack": {
        "channel_id": "C0456EFGH",
        "workspace_id": "T0123ABCD"
      },
      "sources": {
        "enabled": {
          "slack_channel_id": "slack_channel_id",
          "type": "slack_channel"
        },
        "environment_id": {
          "slack_channel_id": "slack_channel_id",
          "type": "slack_channel"
        },
        "guest_policy": {
          "slack_channel_id": "slack_channel_id",
          "type": "slack_channel"
        },
        "instructions": [
          {
            "slack_channel_id": "slack_channel_id",
            "type": "slack_channel"
          }
        ],
        "model": {
          "slack_channel_id": "slack_channel_id",
          "type": "slack_channel"
        },
        "reply_mode": {
          "slack_channel_id": "slack_channel_id",
          "type": "slack_channel"
        }
      },
      "type": "slack_channel",
      "updated_at": "2019-12-27T18:11:19.117Z"
