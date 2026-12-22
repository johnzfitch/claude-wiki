---
title: "Claude Tag API troubleshooting - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/claude-tag-api/troubleshooting"
category: "04-API-Reference/Other"
fetched_at: "2026-12-22T06:27:14Z"
tags: ["api"]
---

**Beta**The Claude Tag API is available to Claude Enterprise organizations only.

1.  [Admin](manage-claude-administering-claude.md)
2.  [Claude Tag API](manage-claude-claude-tag-api.md)

# Claude Tag API troubleshooting

Fix a failed Claude Tag API request by its HTTP status or error code.

If you call the [Claude Tag API](manage-claude-claude-tag-api.md) with the SDK or the `ant` CLI, first install the latest version from [Client SDKs](cli-sdks-libraries-overview.md#client-sdks) or [CLI installation](cli-sdks-libraries-cli-quickstart.md#installation).

Errors follow the standard shape in [Claude API errors](../Endpoints/errors.md). Where one status has several causes, the response can hold `error.details.error_code`. Look that code up in this page’s [list of error codes](#errors). With no code, go by the status.

## A request returns `404` with no error code

If the request sets up a channel, first check the [conditions for channel setup](#setup-404).

[List your workspaces](manage-claude-claude-tag-api.md#basic-usage) with the same key and headers and no filter. That request names no resource, so its status shows the cause:

- **`200`:** Correct the IDs in the failed request. An ID in its path, body, or query names something that wasn’t found or isn’t your organization’s. An ID for an [Enterprise Grid workspace that isn’t set up yet](manage-claude-claude-tag-api-channel-rules.md#grid-workspaces-not-set-up) also returns `404`.
- **`404`:** Every endpoint returns `404` for one of these reasons:
  - The beta is missing. Send `anthropic-beta: experimental-claude-tag-2026-10-21`.
  - The API isn’t enabled for your organization. Check that yours is a [Claude Enterprise organization](manage-claude-claude-tag-api.md#availability).
- **Any other status:** Fix that error first.

### A stored channel or workspace ID returns `404`

Look up the current ID: find the workspace in your list of workspaces, or [find the channel by Slack’s own IDs](manage-claude-claude-tag-api-settings.md#change-a-channel). The channel or workspace was removed or got another ID, as [When an ID changes](manage-claude-claude-tag-api-channel-rules.md#id-changes) explains.

If listing your workspaces also fails, the ID might still be valid. Keep it and fix that error first.

### Setting up a channel returns `404`

Check these conditions in Slack. A setup request ([Set Up Slack Channel](../Admin/beta-organization-claude-tag-slack-channels-create.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return.) confirms them first:

- The channel is in the workspace.
- The channel isn’t archived.
- The channel is visible to Claude’s Slack app.
- The workspace has the app installed. If your organization owns the workspace through an [Enterprise Grid](manage-claude-claude-tag-api-channel-rules.md#enterprise-grid), the app must be installed on the Grid.

## A request returns `401`

Send an [Enterprise Admin API key](manage-claude-admin-api-keys.md#create-a-key-for-a-claude-enterprise-organization) in the `x-api-key` header. The header is missing, or the API doesn’t recognize the key.

## A request returns `403`

Find the response’s code in [Access errors](#access-errors). The cause is the kind of key, its scopes, or a change that your organization can’t make.

If the response has no code, check these causes:

- **The request came from a Claude sandbox with restricted network access:** Send it from outside the sandbox.
- **Your organization uses a [customer-managed encryption key](manage-claude-cmek.md) (CMEK):** Any request for the repositories or plugins of a [Claude Tag Bundle](manage-claude-claude-tag-api-bundles.md) can return `403`, even a read. Ask your Anthropic account team which [restrictions on Bundle changes](manage-claude-claude-tag-api-bundle-rules-and-limits.md#restricted-organizations) apply.

## A request returns `400` with no error code

Correct what the message names. The input is invalid, or the operation doesn’t apply to this channel, workspace, Bundle, or organization.

For example, these are invalid in a Bundle request:

- A repository entry in none of the [repository entry forms](manage-claude-claude-tag-api-bundle-rules-and-limits.md#entry-forms)
- An unknown field in a plugins request
- An added plugin entry that isn’t a plugin ID

## A change returns `409`

If the response has an error code, look it up in the [list of error codes](#errors).

Otherwise, read the resource again, and resend the change if you still need it. Something else changed or removed the resource while your request ran.

A change that finishes between your read and your write doesn’t cause a `409`, as [Repeated and overlapping changes](manage-claude-claude-tag-api-rules-and-limits.md#repeats) explains.

After a `409`, the API has made none of the changes that you asked for, with two exceptions:

- A setup request might have set the channel up, in which case it returns [`slack_channel_set_up_settings_conflict`](#slack-channel-set-up-settings-conflict).
- On a channel shared across workspaces of an Enterprise Grid, a change to the [reply mode](manage-claude-claude-tag-api-setting-values.md#reply-mode-rules) might have taken effect. Read the channel to check.

## A request returns `429`

Wait the number of seconds in the `retry-after` header, and then resend the request. Your organization is over one of the [Claude Tag API rate limits](manage-claude-claude-tag-api-rules-and-limits.md#rate-limits), or Slack limited a setup request’s channel lookup.

## A request returns `500`

Follow [A request returns `503`](#503). A `500` is an internal error.

## A request returns `503`

Resend the unchanged request with exponential backoff unless it [creates a Bundle](manage-claude-claude-tag-api-rules-and-limits.md#repeats) or is for [a Bundle’s repositories or plugins](#503-bundle-lists). A `503` is usually temporary.

The response doesn’t say whether a change was stored:

- **On a setup request:** It has no error code, and the channel might already be set up.
- **On a `DELETE` request:** If the resend returns `404`, the resource is already gone.

Limit your retries. If they all fail, see [A `503` doesn’t clear](#503-persists).

### A `503` on repositories or plugins

Read the list again to see what was stored. If you still need the change, retry with exponential backoff. Limit your retries, because some causes last.

If the failed request added many plugins, split it into several requests. Each one replaces the list, so send the current list plus a few more plugins.

The cause depends on the list:

| List | Cause | What the API might have stored |
|----|----|----|
| Repositories | GitHub failed or refused Claude’s requests, or Anthropic couldn’t complete a check. | Part or all of the change |
| Plugins | Anthropic couldn’t read the list or complete a check. | The change |

### A `503` doesn’t clear

Stop retrying and check these causes:

- **The request adds or updates something in a Bundle:** Ask your Anthropic account team whether your organization stores data outside the US. Such an organization gets a `503` whenever it adds a repository or plugin.
- **The request is for repositories:** Check that no GitHub organization in the Bundle blocks Claude’s GitHub App, for example with an IP allowlist.

If neither applies, contact support.

## Errors

Handle an unlisted code by its HTTP status.

In a message, braces mark a part that varies, and “place” means a channel or workspace.

### Access errors

Access errors have status `403`.

#### `organization_level_scoped_api_key_required`

```
this API takes a scoped API key that is bound at the organization level
```



What you sent isn’t an Enterprise Admin API key that belongs to the organization as a whole. Ask your primary owner for one.

#### `api_key_scope_missing`

```
the API key lacks the scope this request needs: `read:claude_tag` for a read, `write:claude_tag` for a change
```



The key lacks the scope that the endpoint requires. Use a key with the right [Claude Tag scopes](manage-claude-claude-tag-api-rules-and-limits.md#scopes).

#### `claude_tag_writes_not_enabled`

```
changes through the Claude Tag API are not enabled for this organization
```



Your organization can only read through this API. Ask your Anthropic account team what your organization can change.

#### `compliance_configuration_restricted`

```
this organization's compliance configuration does not let Claude Tag store anything new
```



This code has two causes:

- **A restricted compliance configuration, such as zero data retention:** The API refuses every `POST` request, even one that only clears a value.
- **A customer-managed encryption key:** The API can refuse some requests, as listed for [organizations with restricted changes](manage-claude-claude-tag-api-bundle-rules-and-limits.md#restricted-organizations).

In either case, ask your Anthropic account team what your organization can change.

Under a restricted compliance configuration, the API still accepts `DELETE` requests. Unlike other organizations, yours can [remove a channel](manage-claude-claude-tag-api-remove-a-channel.md#remove) while Claude is on in it.

#### `remote_sessions_not_enabled`

```
adding {repositories or Plugins} through the Claude Tag API is not enabled for this organization
```



Your organization isn’t enabled to run Claude’s sessions in the cloud, so it can’t add repositories or plugins. Ask your Anthropic account team what your organization can change.

### Settings and channel errors

Settings and channel errors have status `400`, except for `environment_not_found`, which has status `404`.

#### `environment_not_found`

```
settings.environment_id: names no environment the organization can use
```



The environment setting names no [environment or runner pool](manage-claude-claude-tag-api-setting-values.md#accepted-values) that your organization can use here. Correct that setting, not the ID in the path.

#### `environment_archived`

```
settings.environment_id: the environment is archived
```



The environment setting names an archived environment. Name an active one.

#### `runner_pool_restricted`

The message is one of these:

```
settings.environment_id: names a restricted runner pool, which an organization owner chooses in claude.ai
```



```
settings.environment_id: this place runs on a restricted runner pool, which an organization owner changes in claude.ai
```



The request would put a channel or workspace on a [restricted runner pool](manage-claude-claude-tag-api-setting-values.md#restricted-pools) or take it off one. Ask an organization owner to make the change in claude.ai.

#### `slack_channel_enabled`

```
id: Claude is on in this channel; set `enabled` to false on the channel and then remove it
```



You tried to remove a channel whose own or inherited setting turns Claude on. Turn Claude off in the channel, and then remove it.

### Channel setup errors

A setup request sets the channel up and then applies its settings. A channel setup error means that only the first step succeeded. The response holds the new channel’s ID in `error.details.slack_channel_id`:

```python
{
  "type": "error",
  "error": {
    "type": "invalid_request_error",
    "message": "settings.model: must be a model the organization is offered",
    "details": {
      "error_code": "slack_channel_set_up_settings_refused",
      "slack_channel_id": "slch_011CZkZmRt4vNq8sHbYw2KdX"
    }
  },
  "request_id": "req_018EeWyXxfu5pfWkrYcMdjWG"
}
```



On a channel that’s already set up, a setup request works like an update and returns an update’s errors. After a refusal, the channel keeps what it stored, apart from the [reply mode exception](#409) after a `409`.

#### `slack_channel_set_up_settings_refused`

```
settings.{setting}: {reason}
```



The API refused a setting with status `400`, and the channel stays set up with nothing stored. Correct the setting, and then [change the channel’s settings](manage-claude-claude-tag-api-settings.md#change-a-channel) or send the setup request again.

#### `slack_channel_set_up_environment_not_found`

```
settings.environment_id: names no environment the organization can use
```



The API didn’t find the environment and returned status `404`. The channel stays set up with nothing stored. Correct the environment setting, and then change the channel’s settings or send the setup request again.

#### `slack_channel_set_up_settings_conflict`

The message is one of these:

```
the settings changed while this request ran; read them again and retry
```



```
the place was removed while this request ran; read it again and retry
```



```
the channel changed while this request ran
```



Another change overlapped your request, which returned status `409` and stored no setting, apart from the [reply mode exception](#409). That change might have removed or replaced the channel, so don’t rely on the returned ID. Send the setup request again if you still need it.

### Bundle errors

Bundle errors have status `400`. They come from a request to change a Bundle’s instructions, repositories, or plugins. [Organizations with restricted changes](manage-claude-claude-tag-api-bundle-rules-and-limits.md#restricted-organizations) shows which organizations get each CMEK code.

#### `bundle_on_call`

```python
bundle_id: the on-call bundle is edited in claude.ai
```



The Bundle belongs to your organization’s [on-call setup](https://claude.com/docs/claude-tag/admins/setup-oncall), so the API refuses even a request that would change nothing. Change the Bundle in claude.ai.

#### `bundle_attachment_not_supported`

The message is one of these:

```python
bundle_id: the bundle has an attachment this API doesn't support editing, such as the organization, an environment, a member's account, a project, a member's one-to-one chat with Claude or an Enterprise Grid as a whole; it is edited in claude.ai
```



```
bundle_id: the bundle has an attachment this API doesn't support editing; its plugins are edited in claude.ai
```



The Bundle has an [unsupported attachment](manage-claude-claude-tag-api-bundle-rules-and-limits.md#unsupported-attachments), so the API refuses even a request that would change nothing. Make the change in claude.ai.

#### `cmek_operation_unsupported`

```python
{field}: entries cannot be added through this API for an organization that uses customer-managed encryption keys
```



Your organization uses CMEK, so it can’t add repositories or plugins. Ask your Anthropic account team what your organization can change.

#### `cmek_not_ruled_out`

```python
{field}: entries cannot be added through this API for an organization that may use customer-managed encryption keys
```



Your organization uses CMEK, is approved for it, or has a setup in which Anthropic can’t rule it out. The API refuses the same changes as for [`cmek_operation_unsupported`](#cmek-operation-unsupported). Ask your Anthropic account team what your organization can change.

### Repository errors

Repository errors have status `400`. They come from a request with an [added repository entry](manage-claude-claude-tag-api-bundle-rules-and-limits.md#what-you-can-send). An entry counts as added if it isn’t in the same list in a current read.

#### `repository_not_available`

```
an entry names nothing that Claude's GitHub App reaches in a GitHub organization connected in claude.ai; `details.repositories` lists each one
```



An added entry names nothing that the GitHub App reaches in a [connected GitHub organization](manage-claude-claude-tag-api-bundle-rules-and-limits.md#connected-organizations). Check each entry in `error.details.repositories` against the connection in claude.ai and the App’s installation.

#### `repository_read_only`

```python
repositories: an entry would raise read-only access that the bundle grants; send `read_only_repositories` too; `details.repositories` lists each one
```



You sent only `repositories`, the write access list. An added entry covers a repository that’s read-only in the Bundle. Do one of the following:

- [Send both lists](manage-claude-claude-tag-bundle-repositories.md#change-access) to give write access.
- Drop the entries in `error.details.repositories` to keep read-only access.

#### `repository_writable`

```
read_only_repositories: the bundle grants write access to what an entry names; send `repositories` too; `details.repositories` lists each one
```



You sent only `read_only_repositories`. An added entry names a repository that the Bundle grants write access to. Do one of the following:

- [Send both lists](manage-claude-claude-tag-bundle-repositories.md#change-access) to make it read-only.
- Drop the entries in `error.details.repositories` to keep write access.

#### `repository_renamed`

```
an entry is a repository's former name; `details.current_names` gives the entry to send
```



An added entry is the former name of a [renamed repository](manage-claude-claude-tag-api-bundle-rules-and-limits.md#renamed-repositories). Replace it with its name in `error.details.current_names`, and send the list again.

#### `repository_limit_exceeded`

The message is one of these:

```
a list to which the update adds an entry holds at most 1000 entries; `owner/*` in `repositories` grants a whole GitHub organization
```



```
the bundle would hold access in more GitHub accounts, or to more repositories in one, than a bundle can
```



The request is over one of the [repository limits](manage-claude-claude-tag-api-bundle-rules-and-limits.md#repository-limits). Send a list that’s within them.

### Plugin errors

Plugin errors have status `400`. They come from a request that adds a plugin to a Bundle.

#### `plugin_not_available`

```
plugin_ids: names a Plugin that is not available to the organization
```



An added ID names no plugin that you can add. Check each ID in `error.details.plugin_ids` against [Conditions for adding plugins](manage-claude-claude-tag-api-bundle-rules-and-limits.md#plugins-you-can-add).

If you get this error right after you upload the plugin, retry after its [content scan](manage-claude-plugins-api.md#content-scanning) finishes.

#### `plugin_limit_exceeded`

```
plugin_ids: must hold at most 200 distinct entries when it adds one
```



The request adds a plugin and holds more than 200 distinct IDs. Send 200 or fewer.

## Debugging tips

- **Check what applies:** [Read what applies in a channel](manage-claude-claude-tag-api-audit.md#read-what-applies) to see each setting and where it comes from.
- **Check what changed:** The [Claude Tag Activity Feed events](manage-claude-claude-tag-api-activity-feed-events.md) show which settings a change touched.
- **Quote the request ID:** When you contact support, include the `request_id` from the response body.

## Reference



[Claude Tag API rules and limits](manage-claude-claude-tag-api-rules-and-limits.md)

Look up scopes, IDs, pagination, and rate limits



[Claude Tag Bundle rules and limits](manage-claude-claude-tag-api-bundle-rules-and-limits.md)

Look up why a Bundle change is accepted or refused

[PreviousTerraform](manage-claude-claude-tag-api-terraform.md)[NextSetting values](manage-claude-claude-tag-api-setting-values.md)
