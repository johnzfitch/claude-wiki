---
title: "Remove a channel from Claude Tag"
source_url: https://platform.claude.com/docs/en/manage-claude/claude-tag-api/remove-a-channel
description: "Delete a Slack channel's settings, sessions, and memory from Claude Tag."
---

# Remove a channel from Claude Tag

> **Beta:** The Claude Tag API is available to Claude Enterprise organizations only.

Removing a channel deletes data from Claude Tag, including the channel’s settings, sessions, and memory. The [Claude Tag API](../claude-tag-api.md) makes the same removal that an organization owner makes in claude.ai. Removal doesn’t delete, archive, or change the Slack channel or any of its messages.

## When to remove a channel

Remove a channel when you:

* Retire a channel that used Claude
* Don’t need a channel’s sessions or memory anymore

To keep Claude out of a channel, [change the channel’s settings](settings.md#change-a-channels-settings) to turn Claude off instead. To clear its settings but keep its sessions and memory, do a [channel reset](channel-rules.md#channel-reset).

## How channel removal works

Removal deletes the following from Claude Tag:

* The channel’s stored settings and [Bundle attachments](bundles.md#attach-a-bundle), but not the Bundles or their contents
* Its configuration that the API doesn’t show, such as its own lists of plugins, skills, and [channel managers](../../../claude-apps/claude-tag/concepts/glossary.md#channel-manager)
* Its [Claude Tag sessions](../../../claude-apps/claude-tag/concepts/glossary.md#session) and their transcripts, including running sessions
* Its memory, which is what Claude keeps about the channel between sessions
* Its routines (scheduled tasks) and the artifacts published from the channel

Some data can remain, including the following:

* Some sessions that were restarted or expired, and their transcripts
* Artifacts that a person now owns or that were published before the channel got its [current ID](channel-rules.md#when-an-id-changes)
* [Workspace notes](../../../claude-apps/claude-tag/users/memory.md#channel-and-workspace-memory) that Claude saved from the channel
* Files on your self-hosted runners
* The memory and other data of a channel shared across an [Enterprise Grid](channel-rules.md#enterprise-grid)

For other ways to delete data, see [Delete data or request deletion](../../../claude-apps/claude-tag/concepts/data-lifecycle.md#delete-data-or-request-deletion) in the Claude Tag documentation.

A removed channel has no settings of its own, so it [inherits whether Claude is on](setting-values.md#how-each-setting-is-inherited), such as from its Slack workspace. Removal doesn’t change the inherited value:

* **Off:** Claude stays off in the channel.
* **On:** Claude answers on its next mention. That mention sets the channel up again with a new ID, no settings of its own, and none of the deleted memory.

## Basic usage

Turn Claude off in the channel, check what it inherits, and then remove it. The sample needs the Enterprise Admin API key from the [Claude Tag API prerequisites](../claude-tag-api.md#before-you-begin) in `ANTHROPIC_API_KEY`.

To protect channels in use, the API usually refuses a removal while Claude is on.

**1. Turn Claude off in the channel**

Follow [Change a channel’s settings](settings.md#change-a-channels-settings) to find its `slch_` ID and set `enabled` (csharp, go: `Enabled`) to `false`.

With a [restricted compliance configuration](troubleshooting.md#compliance_configuration_restricted), such as zero data retention, only find the ID. You can’t change the setting, and removal works even while Claude is on.

**2. Check what the channel inherits**

If Claude must stay off, call [List Slack Workspaces](../../../api-reference/beta/organization/claude-tag/slack-workspaces/list.md) with `include_inherited` (java, php: `includeInherited`; csharp, go: `IncludeInherited`) set to `true` and find the channel’s workspace. If its `enabled` (csharp, go: `Enabled`) setting is `true`, removal would turn Claude back on, so keep the channel.

This check isn’t enough for a [channel shared across an Enterprise Grid](setting-values.md#channels-shared-across-an-enterprise-grid). Keep such a channel and [limit Claude in it](../../../claude-apps/claude-tag/admins/restrict-access.md#limit-claude-in-a-channel-shared-across-workspaces) if Claude must stay off.

**3. Send the removal request**

> [!WARNING]
> You can’t undo a removal, which [deletes the channel’s configuration, sessions, memory, routines, and artifacts](#how-channel-removal-works).

Check the channel in claude.ai first, because removal also deletes configuration that the API doesn’t show, such as the channel’s list of plugins.

Next, [export any transcripts](../compliance-sessions.md#sessions-in-the-cloud-remote-sessions) that you must keep. They name the channel by its [agent ID](activity-feed-events.md#ids-in-events).

Then, send a delete request with the `slch_` ID:

**cURL**

```bash
curl -X DELETE "https://api.anthropic.com/v1/organizations/claude_tag/slack_channels/slch_011CZkZmRt4vNq8sHbYw2KdX" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: experimental-claude-tag-2026-10-21"
```

**CLI**

```bash
ant beta:organization:claude-tag:slack-channels delete \
  --id slch_011CZkZmRt4vNq8sHbYw2KdX
```

**Python**

```python
client = anthropic.Anthropic()

deleted = client.beta.organization.claude_tag.slack_channels.delete(
    "slch_011CZkZmRt4vNq8sHbYw2KdX"
)

print(deleted.slack_channel_id)
```

**TypeScript**

```typescript
const client = new Anthropic();

const deletedChannel = await client.beta.organization.claudeTag.slackChannels.delete(
  "slch_011CZkZmRt4vNq8sHbYw2KdX"
);

console.log(deletedChannel.slack_channel_id);
```

**C#**

```csharp
AnthropicClient client = new();

var deletedChannel = await client.Beta.Organization.ClaudeTag.SlackChannels.Delete(
    "slch_011CZkZmRt4vNq8sHbYw2KdX"
);

Console.WriteLine(deletedChannel.SlackChannelID);
```

**Go**

```go
client := anthropic.NewClient()

deletedChannel, err := client.Beta.Organization.ClaudeTag.SlackChannels.Delete(
	context.Background(),
	"slch_011CZkZmRt4vNq8sHbYw2KdX",
	anthropic.BetaOrganizationClaudeTagSlackChannelDeleteParams{},
)
if err != nil {
	log.Fatal(err)
}

fmt.Println(deletedChannel.SlackChannelID)
```

**Java**

```java
AnthropicClient client = AnthropicOkHttpClient.fromEnv();

var deletedChannel = client.beta().organization().claudeTag().slackChannels()
    .delete("slch_011CZkZmRt4vNq8sHbYw2KdX");

IO.println(deletedChannel.slackChannelId());
```

**PHP**

```php
$client = new Client();

$deletedChannel = $client->beta->organization->claudeTag->slackChannels->delete(
    id: 'slch_011CZkZmRt4vNq8sHbYw2KdX',
);

echo "{$deletedChannel->slackChannelID}\n";
```

**Ruby**

```ruby
client = Anthropic::Client.new

deleted_channel = client.beta.organization.claude_tag.slack_channels.delete(
  "slch_011CZkZmRt4vNq8sHbYw2KdX"
)

puts deleted_channel.slack_channel_id
```

**Rust**

```rust
// cargo add anthropic --features admin
let client = Client::from_env()?;

let deleted_channel = client
    .beta()
    .organization()
    .claude_tag()
    .slack_channels()
    .delete("slch_011CZkZmRt4vNq8sHbYw2KdX")
    .await?;

if let Some(id) = &deleted_channel.slack_channel_id {
    println!("{id}");
}
```

The response confirms the removal:

**Response**

```json
{
  "type": "slack_channel_deleted",
  "slack_channel_id": "slch_011CZkZmRt4vNq8sHbYw2KdX",
  "id": "slch_011CZkZmRt4vNq8sHbYw2KdX"
}
```

From then on, requests with the channel’s ID return `404`. Its settings and Bundle attachments are gone at once, and the rest is deleted in the background.

If the removal returns `400`, check the [channel removal rules](channel-rules.md#channel-removal-rules). For other failures, see [Claude Tag API troubleshooting](troubleshooting.md).

## Reference

- [Remove Slack Channel](../../../api-reference/beta/organization/claude-tag/slack-channels/delete.md): Look up the endpoint’s parameters and responses
- [Claude Tag channel and workspace rules](channel-rules.md): Look up setup, removal, and Enterprise Grid rules

## Availability

- **Status:** beta (beta header `experimental-claude-tag-2026-10-21`)
