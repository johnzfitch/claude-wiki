---
title: "Claude Tag API"
source_url: https://platform.claude.com/docs/en/manage-claude/claude-tag-api
description: "Change and audit Claude Tag's settings for Slack channels and workspaces, and control what Claude can access in them."
updated: 2026-12-18
---

# Claude Tag API

> **Beta:** The Claude Tag API is available to Claude Enterprise organizations only.

[Claude Tag](../../claude-apps/claude-tag/overview.md) is Claude working as a teammate in Slack: someone mentions Claude in a channel, and Claude answers in the thread. What if every new project gets a channel, and Claude needs different instructions in each? With the Claude Tag API, your own systems configure and audit those channels, so nobody does it by hand.

## When to use the Claude Tag API

Use the Claude Tag API when you:

* Want to [turn Claude on only in approved channels](claude-tag-api/settings.md#turn-claude-on-only-in-approved-channels)
* Keep [configuration in version control](claude-tag-api/settings.md#sync-settings-from-version-control)
* Want to [manage Claude Tag with Terraform](claude-tag-api/terraform.md)
* Must [audit Claude Tag settings](claude-tag-api/audit.md)
* Want a script to [give a channel its tools](claude-tag-api/bundles.md#attach-a-bundle)

Some [tasks stay in claude.ai](claude-tag-api/rules-and-limits.md#what-stays-in-claudeai), such as connecting a Slack workspace.

## How the Claude Tag API works

Claude Tag settings exist at three levels: your organization’s Slack defaults in claude.ai, each workspace, and each channel. Each setting has its own [inheritance rule](claude-tag-api/setting-values.md#how-each-setting-is-inherited). For example, a channel can turn Claude on while its workspace keeps Claude off. A channel’s instructions add to its workspace’s.

A [Claude Tag Bundle](claude-tag-api/bundles.md) is a named set of access to your tools. The Claude Tag API attaches it to a channel or workspace. The API also changes the Bundle’s instructions, [GitHub repositories](claude-tag-bundle-repositories.md), [loaded plugins](claude-tag-bundle-plugins.md), [service credentials](claude-tag-api/credentials.md), and [allowed or blocked domains](claude-tag-api/domains.md).

```mermaid
flowchart LR
  accTitle: Claude Tag settings levels and Bundles
  accDescr: A Slack workspace inherits settings from the Slack defaults, and a Slack channel inherits settings from its workspace. A Bundle can be attached to a workspace or to a channel.
  defaults["Slack defaults"] -->|inherited by| workspace["Slack workspace"]
  workspace -->|inherited by| channel["Slack channel"]
  bundle["Bundle"] -.->|attached to| workspace
  bundle -.->|attached to| channel
```

## Before you begin

You need the following:

* **A connection to Slack:** [Set up Claude Tag](../../claude-apps/claude-tag/admins/setup-overview.md) with at least one Slack workspace or Enterprise Grid.
* **A key:** Ask your primary owner to [create an Enterprise Admin API key](admin-api-keys.md#create-a-key-for-a-claude-enterprise-organization) with the `read:claude_tag` scope, plus `write:claude_tag` to make changes. The samples read it from `ANTHROPIC_API_KEY`.
* **The `experimental-claude-tag-2026-10-21` beta:** Send it in the [beta header](../../api-reference/beta-headers.md) of every request. The SDK and the [`ant` CLI](../cli-sdks-libraries/cli/quickstart.md) send it for you.

## Basic usage

Set up a channel to give it an ID in this API and store its settings. Setup doesn’t add Claude to the channel in Slack.

**1. List your Slack workspaces**

To get Slack’s own ID for your workspace, list your connected workspaces:

**cURL**

```bash
curl "https://api.anthropic.com/v1/organizations/claude_tag/slack_workspaces" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: experimental-claude-tag-2026-10-21"
```

**CLI**

```bash
ant beta:organization:claude-tag:slack-workspaces list
```

**Python**

```python
client = anthropic.Anthropic()

workspaces = client.beta.organization.claude_tag.slack_workspaces.list()

# Automatically fetches more pages as needed.
for workspace in workspaces:
    print(f"{workspace.id}: {workspace.slack.workspace_id}")
```

**TypeScript**

```typescript
const client = new Anthropic();

const workspaces = await client.beta.organization.claudeTag.slackWorkspaces.list();

for await (const workspace of workspaces) {
  console.log(`${workspace.id}: ${workspace.slack.workspace_id}`);
}
```

**C#**

```csharp
AnthropicClient client = new();

var page = await client.Beta.Organization.ClaudeTag.SlackWorkspaces.List();

await foreach (var workspace in page.Paginate())
{
    Console.WriteLine($"{workspace.ID}: {workspace.Slack.WorkspaceID}");
}
```

**Go**

```go
client := anthropic.NewClient()

workspaces := client.Beta.Organization.ClaudeTag.SlackWorkspaces.ListAutoPaging(
	context.Background(),
	anthropic.BetaOrganizationClaudeTagSlackWorkspaceListParams{},
)

for workspaces.Next() {
	workspace := workspaces.Current()
	fmt.Printf("%s: %s\n", workspace.ID, workspace.Slack.WorkspaceID)
}
if err := workspaces.Err(); err != nil {
	log.Fatal(err)
}
```

**Java**

```java
AnthropicClient client = AnthropicOkHttpClient.fromEnv();

var workspaces = client.beta().organization().claudeTag().slackWorkspaces().list();

for (var workspace : workspaces.autoPager()) {
    IO.println(workspace.id() + ": " + workspace.slack().workspaceId());
}
```

**PHP**

```php
$client = new Client();

$workspaces = $client->beta->organization->claudeTag->slackWorkspaces->list();

// Automatically fetches more pages as needed.
foreach ($workspaces->pagingEachItem() as $workspace) {
    echo "{$workspace->id}: {$workspace->slack->workspaceID}\n";
}
```

**Ruby**

```ruby
client = Anthropic::Client.new

page = client.beta.organization.claude_tag.slack_workspaces.list

page.auto_paging_each do |workspace|
  puts "#{workspace.id}: #{workspace.slack.workspace_id}"
end
```

**Rust**

```rust
// cargo add anthropic --features admin
let client = Client::from_env()?;

let params = SlackWorkspaceListParams::new();
let mut workspaces = client
    .beta()
    .organization()
    .claude_tag()
    .slack_workspaces()
    .list(params)
    .auto_pager();

// Automatically fetches more pages as needed.
while let Some(workspace) = workspaces.try_next().await? {
    println!("{}: {}", workspace.id, workspace.slack.workspace_id);
}
```

Copy `slack.workspace_id` from the response:

**Response**

```json
{
  "data": [
    {
      "type": "slack_workspace",
      "id": "slws_011CZkZnWa7xPc3uJfZe5LgT",
      "slack": {
        "workspace_id": "T01ABCD2EFG"
      },
      "settings": {
        "enabled": null,
        "instructions": "Keep answers brief.",
        "model": null,
        "environment_id": null,
        "guest_policy": null,
        "reply_mode": null
      },
      "sources": {
        "enabled": null,
        "instructions": [
          {
            "type": "slack_workspace",
            "slack_workspace_id": "slws_011CZkZnWa7xPc3uJfZe5LgT"
          }
        ],
        "model": null,
        "environment_id": null,
        "guest_policy": null,
        "reply_mode": null
      },
      "created_at": "2026-09-02T17:04:11Z",
      "updated_at": "2026-10-06T09:41:53Z"
    }
  ],
  "next_page": null
}
```

**2. Set up a channel**

> [!WARNING]
> If the channel is already set up, this request replaces the settings that you send and keeps the others.

Send Slack’s workspace ID, the channel ID from the channel’s details in Slack, and any settings. This request stores instructions:

**cURL**

```bash
curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/slack_channels" \
  -H "content-type: application/json" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
  -d '{
    "slack": {"workspace_id": "T01ABCD2EFG", "channel_id": "C05HJKL6MNP"},
    "settings": {"instructions": "Answer in the language of the question."}
  }'
```

**CLI**

```bash
ant beta:organization:claude-tag:slack-channels create \
  --slack '{workspace_id: T01ABCD2EFG, channel_id: C05HJKL6MNP}' \
  --settings '{instructions: "Answer in the language of the question."}'
```

**Python**

```python
client = anthropic.Anthropic()

channel = client.beta.organization.claude_tag.slack_channels.create(
    slack={"workspace_id": "T01ABCD2EFG", "channel_id": "C05HJKL6MNP"},
    settings={"instructions": "Answer in the language of the question."},
)

print(channel.id)
```

**TypeScript**

```typescript
const client = new Anthropic();

const channel = await client.beta.organization.claudeTag.slackChannels.create({
  slack: { workspace_id: "T01ABCD2EFG", channel_id: "C05HJKL6MNP" },
  settings: { instructions: "Answer in the language of the question." }
});

console.log(channel.id);
```

**C#**

```csharp
AnthropicClient client = new();

var channel = await client.Beta.Organization.ClaudeTag.SlackChannels.Create(
    new()
    {
        Slack = new() { WorkspaceID = "T01ABCD2EFG", ChannelID = "C05HJKL6MNP" },
        Settings = new() { Instructions = "Answer in the language of the question." },
    }
);

Console.WriteLine(channel.ID);
```

**Go**

```go
client := anthropic.NewClient()

channel, err := client.Beta.Organization.ClaudeTag.SlackChannels.New(
	context.Background(),
	anthropic.BetaOrganizationClaudeTagSlackChannelNewParams{
		Slack: anthropic.BetaClaudeTagSlackChannelIdentifiersParam{
			WorkspaceID: "T01ABCD2EFG",
			ChannelID:   "C05HJKL6MNP",
		},
		Settings: anthropic.BetaClaudeTagSettingsCreateParam{
			Instructions: anthropic.String("Answer in the language of the question."),
		},
	},
)
if err != nil {
	log.Fatal(err)
}

fmt.Println(channel.ID)
```

**Java**

```java
import com.anthropic.models.beta.organization.claudetag.BetaClaudeTagSettingsCreate;
import com.anthropic.models.beta.organization.claudetag.BetaClaudeTagSlackChannelIdentifiers;
import com.anthropic.models.beta.organization.claudetag.slackchannels.SlackChannelCreateParams;

void main() {
    AnthropicClient client = AnthropicOkHttpClient.fromEnv();

    var params = SlackChannelCreateParams.builder()
        .slack(BetaClaudeTagSlackChannelIdentifiers.builder()
            .workspaceId("T01ABCD2EFG")
            .channelId("C05HJKL6MNP")
            .build())
        .settings(BetaClaudeTagSettingsCreate.builder()
            .instructions("Answer in the language of the question.")
            .build())
        .build();
    var channel = client.beta().organization().claudeTag().slackChannels().create(params);

    IO.println(channel.id());
}
```

**PHP**

```php
$client = new Client();

$channel = $client->beta->organization->claudeTag->slackChannels->create(
    slack: ['workspaceID' => 'T01ABCD2EFG', 'channelID' => 'C05HJKL6MNP'],
    settings: ['instructions' => 'Answer in the language of the question.'],
);

echo "{$channel->id}\n";
```

**Ruby**

```ruby
client = Anthropic::Client.new

channel = client.beta.organization.claude_tag.slack_channels.create(
  slack: { workspace_id: "T01ABCD2EFG", channel_id: "C05HJKL6MNP" },
  settings: { instructions: "Answer in the language of the question." }
)

puts channel.id
```

**Rust**

```rust
let client = Client::from_env()?;

let slack = BetaClaudeTagSlackChannelIdentifiers::builder()
    .workspace_id("T01ABCD2EFG")
    .channel_id("C05HJKL6MNP")
    .build();
let settings =
    BetaClaudeTagSettingsCreate::new().instructions("Answer in the language of the question.");
let params = SlackChannelCreateParams::new(slack).settings(settings);
let channel = client
    .beta()
    .organization()
    .claude_tag()
    .slack_channels()
    .create(params)
    .await?;

println!("{}", channel.id);
```

The response is the channel:

**Response**

```json
{
  "type": "slack_channel",
  "id": "slch_011CZkZmRt4vNq8sHbYw2KdX",
  "slack": {
    "workspace_id": "T01ABCD2EFG",
    "channel_id": "C05HJKL6MNP"
  },
  "settings": {
    "enabled": null,
    "instructions": "Answer in the language of the question.",
    "model": null,
    "environment_id": null,
    "guest_policy": null,
    "reply_mode": null
  },
  "sources": {
    "enabled": null,
    "instructions": [
      {
        "type": "slack_channel",
        "slack_channel_id": "slch_011CZkZmRt4vNq8sHbYw2KdX"
      }
    ],
    "model": null,
    "environment_id": null,
    "guest_policy": null,
    "reply_mode": null
  },
  "created_at": "2026-10-19T16:20:05Z",
  "updated_at": "2026-10-19T16:20:05Z"
}
```

The channel’s JSON includes these fields:

* **`id`:** Send this ID, not Slack’s, to [change Claude Tag settings](claude-tag-api/settings.md).
* **`settings`:** It holds only what the channel stores, not what it inherits.
* **`sources`:** It names the level that each stored value comes from.

Because `enabled` is `null`, this channel inherits whether Claude is on. To check, [read what applies in a channel](claude-tag-api/audit.md#read-what-applies-in-a-channel).

## Considerations

Plan for the following:

* **Keys outlast their creators:** An Enterprise Admin API key belongs to the organization and keeps working after its creator leaves. Don’t share it or check it into source control.
* **People change the same settings:** The later change wins, whether it comes from the API, claude.ai, or Slack. To stop most manual changes, use [Claude Tag read-only mode](claude-tag-api/read-only-mode.md).
* **You can’t undo a removal:** When you [remove a channel from Claude Tag](claude-tag-api/remove-a-channel.md), you delete the [channel’s sessions](../../claude-apps/claude-tag/concepts/glossary.md#session) and memory.

## Availability

The Claude Tag API is available only to Claude Enterprise organizations. An organization with a [restricted compliance configuration](claude-tag-api/troubleshooting.md#compliance_configuration_restricted), such as zero data retention, can send only `GET` and `DELETE` requests.

- **Status:** beta (beta header `experimental-claude-tag-2026-10-21`)

## More on the Claude Tag API

- [Change Claude Tag settings](claude-tag-api/settings.md): Change how Claude behaves in a channel or workspace
- [Audit Claude Tag settings](claude-tag-api/audit.md): See which settings apply and where each comes from
- [Claude Tag Bundles](claude-tag-api/bundles.md): Give Claude access to your tools
- [Claude Tag API troubleshooting](claude-tag-api/troubleshooting.md): Match a failed request to its fix

## Reference

- [Claude Tag endpoints](../../api-reference/beta/organization/claude-tag.md): Look up endpoint parameters and responses
- [Claude Tag setting values and inheritance](claude-tag-api/setting-values.md): Look up each setting’s values, limits, and inheritance rule
- [Claude Tag channel and workspace rules](claude-tag-api/channel-rules.md): Look up setup, removal, and Enterprise Grid rules
- [Claude Tag API rules and limits](claude-tag-api/rules-and-limits.md): Look up scopes, IDs, pagination, and rate limits
- [Claude Tag Bundle rules and limits](claude-tag-api/bundle-rules-and-limits.md): Look up why the API accepts or refuses a Bundle change
- [Claude Tag credential fields and rules](claude-tag-api/credential-rules.md): Look up credential endpoints, types, and limits
- [Claude Tag domain fields and rules](claude-tag-api/domain-rules.md): Look up domain endpoints, match fields, and limits
- [Claude Tag Activity Feed events](claude-tag-api/activity-feed-events.md): Look up the events that a change records
