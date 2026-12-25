---
title: "Manage a Claude Tag Bundle's plugins"
source_url: https://platform.claude.com/docs/en/manage-claude/claude-tag-bundle-plugins
description: "Read, add, and remove the plugins that a Bundle loads, or stop a plugin from loading in Slack."
updated: 2026-12-24
---

# Manage a Claude Tag Bundle's plugins

> **Beta:** The Claude Tag API is available to Claude Enterprise organizations only.

A [Claude Tag Bundle](claude-tag-api/bundles.md) gives Claude tools in the Slack channels and workspaces that it’s attached to. It can load plugins into [Claude’s sessions](../../claude-apps/claude-tag/concepts/glossary.md#session), adding [plugin components](plugins-api.md#plugins-and-components) such as skills, hooks, and MCP servers. Manage a Bundle’s plugins from your own systems so that Claude has each team’s workflows in Slack.

## When to use Bundle plugins

Use Bundle plugins when you:

* Keep a version-controlled list of the plugins that Claude should load in Slack
* Give a team a plugin from a pipeline
* Need a plugin to stop loading in Slack

To upload a plugin or change its contents, use the [Plugins API](plugins-api.md).

## Before you begin

In addition to the [Claude Tag API prerequisites](claude-tag-api.md#before-you-begin), you need the following:

* **An Enterprise Admin API key:** Put it in `ANTHROPIC_API_KEY`. It needs these scopes:

  * `read:claude_tag`, to read a Bundle’s plugins
  * `write:claude_tag`, to change them
  * `read:plugins`, to find your organization’s plugin IDs

* **A Bundle ID:** [Find a Bundle](claude-tag-api/bundles.md#find-a-bundle) to get its `capp_` ID.

## Read a Bundle’s plugins

Send the Bundle’s ID to get its list of plugins:

**cURL**

```bash
curl "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/plugins" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: experimental-claude-tag-2026-10-21"
```

**CLI**

```bash
ant beta:organization:claude-tag:bundles:plugins retrieve \
  --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq
```

**Python**

```python
client = anthropic.Anthropic()

result = client.beta.organization.claude_tag.bundles.plugins.retrieve(
    "capp_011CZkZjLP1cWxj5EtMmdgbq"
)

for plugin_id in result.plugin_ids:
    print(plugin_id)
```

**TypeScript**

```typescript
const client = new Anthropic();

const result = await client.beta.organization.claudeTag.bundles.plugins.retrieve(
  "capp_011CZkZjLP1cWxj5EtMmdgbq"
);

for (const pluginId of result.plugin_ids) {
  console.log(pluginId);
}
```

**C#**

```csharp
AnthropicClient client = new();

var result = await client.Beta.Organization.ClaudeTag.Bundles.Plugins.Retrieve(
    "capp_011CZkZjLP1cWxj5EtMmdgbq"
);

foreach (var pluginId in result.PluginIds)
{
    Console.WriteLine(pluginId);
}
```

**Go**

```go
client := anthropic.NewClient()

result, err := client.Beta.Organization.ClaudeTag.Bundles.Plugins.Get(
	context.Background(),
	"capp_011CZkZjLP1cWxj5EtMmdgbq",
	anthropic.BetaOrganizationClaudeTagBundlePluginGetParams{},
)
if err != nil {
	log.Fatal(err)
}

for _, pluginID := range result.PluginIDs {
	fmt.Println(pluginID)
}
```

**Java**

```java
AnthropicClient client = AnthropicOkHttpClient.fromEnv();

var result = client.beta().organization().claudeTag().bundles().plugins()
    .retrieve("capp_011CZkZjLP1cWxj5EtMmdgbq");

result.pluginIds().forEach(IO::println);
```

**PHP**

```php
$client = new Client();

$result = $client->beta->organization->claudeTag->bundles->plugins->retrieve(
    bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
);

foreach ($result->pluginIDs as $pluginID) {
    echo "{$pluginID}\n";
}
```

**Ruby**

```ruby
client = Anthropic::Client.new

bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
result = client.beta.organization.claude_tag.bundles.plugins.retrieve(bundle_id)

puts result.plugin_ids
```

**Rust**

```rust
// cargo add anthropic --features admin
let client = Client::from_env()?;

let result = client
    .beta()
    .organization()
    .claude_tag()
    .bundles()
    .plugins()
    .retrieve("capp_011CZkZjLP1cWxj5EtMmdgbq")
    .await?;

for plugin_id in result.plugin_ids {
    println!("{plugin_id}");
}
```

The JSON response lists each plugin’s ID in `plugin_ids`:

**Response**

```json
{
  "type": "bundle_plugins",
  "bundle_id": "capp_011CZkZjLP1cWxj5EtMmdgbq",
  "plugin_ids": ["plugin_01Hq3vX8kZcN2mB7pR4tY9wL"]
}
```

The list can hold [plugins that don’t load](claude-tag-api/bundle-rules-and-limits.md#plugin-reads), such as deleted ones.

## Find plugin IDs

To add a plugin, you need its ID, which starts with `plugin_`. Where you find it depends on who published the plugin:

* **Your organization:** [List plugins](plugins-api.md#list-plugins) with the Plugins API, filtered by `owner_type=organization`, and take each plugin’s `id`.
* **Anthropic:** The Plugins API doesn’t list these plugins. [Read the plugins](#read-a-bundles-plugins) of a Bundle that should run the plugin, and then add it to that Bundle in claude.ai. Read them again to find the new ID, which also works with other Bundles.

The API refuses to add a plugin that doesn’t meet the [conditions for adding plugins](claude-tag-api/bundle-rules-and-limits.md#conditions-for-adding-plugins).

## Add or remove a plugin

An update replaces the Bundle’s whole list of plugins. It also has these effects:

* **Added plugins run code:** Their hooks and MCP servers run in the sessions that use the Bundle.
* **Work can be interrupted:** An update can end a running session in a channel that uses the Bundle and start a new one in its place.
* **A removal can be hard to undo:** The API can’t add some [removed plugins](claude-tag-api/bundle-rules-and-limits.md#removed-plugins) back, such as one that’s limited to a group of members. [Organizations with restricted changes](claude-tag-api/bundle-rules-and-limits.md#organizations-with-restricted-changes) might be unable to add any back.

> [!WARNING]
> An update removes every plugin that you leave out, including one added in claude.ai after you read the list.

Send the full list from a fresh read with an ID added or left out. You can send back entries that don’t load. This request adds a second plugin to the list from the previous response:

**cURL**

```bash
curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/plugins" \
  -H "content-type: application/json" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
  -d '{
    "plugin_ids": [
      "plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
      "plugin_01Mr2wP7sU3aJ8vX5cY6nS9t"
    ]
  }'
```

**CLI**

```bash
ant beta:organization:claude-tag:bundles:plugins update \
  --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq \
  --plugin-id plugin_01Hq3vX8kZcN2mB7pR4tY9wL \
  --plugin-id plugin_01Mr2wP7sU3aJ8vX5cY6nS9t
```

**Python**

```python
client = anthropic.Anthropic()

result = client.beta.organization.claude_tag.bundles.plugins.update(
    "capp_011CZkZjLP1cWxj5EtMmdgbq",
    plugin_ids=["plugin_01Hq3vX8kZcN2mB7pR4tY9wL", "plugin_01Mr2wP7sU3aJ8vX5cY6nS9t"],
)

for plugin_id in result.plugin_ids:
    print(plugin_id)
```

**TypeScript**

```typescript
const client = new Anthropic();

const result = await client.beta.organization.claudeTag.bundles.plugins.update(
  "capp_011CZkZjLP1cWxj5EtMmdgbq",
  { plugin_ids: ["plugin_01Hq3vX8kZcN2mB7pR4tY9wL", "plugin_01Mr2wP7sU3aJ8vX5cY6nS9t"] }
);

for (const pluginId of result.plugin_ids) {
  console.log(pluginId);
}
```

**C#**

```csharp
AnthropicClient client = new();

var result = await client.Beta.Organization.ClaudeTag.Bundles.Plugins.Update(
    "capp_011CZkZjLP1cWxj5EtMmdgbq",
    new() { PluginIds = ["plugin_01Hq3vX8kZcN2mB7pR4tY9wL", "plugin_01Mr2wP7sU3aJ8vX5cY6nS9t"] }
);

foreach (var pluginId in result.PluginIds)
{
    Console.WriteLine(pluginId);
}
```

**Go**

```go
client := anthropic.NewClient()

result, err := client.Beta.Organization.ClaudeTag.Bundles.Plugins.Update(
	context.Background(),
	"capp_011CZkZjLP1cWxj5EtMmdgbq",
	anthropic.BetaOrganizationClaudeTagBundlePluginUpdateParams{
		// To clear the list, use []string{}. A nil slice is left out, which changes nothing.
		PluginIDs: []string{"plugin_01Hq3vX8kZcN2mB7pR4tY9wL", "plugin_01Mr2wP7sU3aJ8vX5cY6nS9t"},
	},
)
if err != nil {
	log.Fatal(err)
}

for _, pluginID := range result.PluginIDs {
	fmt.Println(pluginID)
}
```

**Java**

```java
import com.anthropic.models.beta.organization.claudetag.bundles.plugins.PluginUpdateParams;

void main() {
    AnthropicClient client = AnthropicOkHttpClient.fromEnv();

    var params = PluginUpdateParams.builder()
        .pluginIds(List.of("plugin_01Hq3vX8kZcN2mB7pR4tY9wL", "plugin_01Mr2wP7sU3aJ8vX5cY6nS9t"))
        .build();
    var result = client.beta().organization().claudeTag().bundles().plugins()
        .update("capp_011CZkZjLP1cWxj5EtMmdgbq", params);

    result.pluginIds().forEach(IO::println);
}
```

**PHP**

```php
$client = new Client();

$result = $client->beta->organization->claudeTag->bundles->plugins->update(
    bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
    pluginIDs: ['plugin_01Hq3vX8kZcN2mB7pR4tY9wL', 'plugin_01Mr2wP7sU3aJ8vX5cY6nS9t'],
);

foreach ($result->pluginIDs as $pluginID) {
    echo "{$pluginID}\n";
}
```

**Ruby**

```ruby
client = Anthropic::Client.new

bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
result = client.beta.organization.claude_tag.bundles.plugins.update(
  bundle_id,
  plugin_ids: ["plugin_01Hq3vX8kZcN2mB7pR4tY9wL", "plugin_01Mr2wP7sU3aJ8vX5cY6nS9t"]
)

puts result.plugin_ids
```

**Rust**

```rust
let client = Client::from_env()?;

let params = PluginUpdateParams::new("capp_011CZkZjLP1cWxj5EtMmdgbq").plugin_ids([
    "plugin_01Hq3vX8kZcN2mB7pR4tY9wL",
    "plugin_01Mr2wP7sU3aJ8vX5cY6nS9t",
]);
let result = client
    .beta()
    .organization()
    .claude_tag()
    .bundles()
    .plugins()
    .update(params)
    .await?;

for plugin_id in result.plugin_ids {
    println!("{plugin_id}");
}
```

The response holds the new list:

**Response**

```json
{
  "type": "bundle_plugins",
  "bundle_id": "capp_011CZkZjLP1cWxj5EtMmdgbq",
  "plugin_ids": ["plugin_01Hq3vX8kZcN2mB7pR4tY9wL", "plugin_01Mr2wP7sU3aJ8vX5cY6nS9t"]
}
```

An empty list removes every plugin, and the [rules for plugin updates](claude-tag-api/bundle-rules-and-limits.md#plugin-updates) show how to send one.

If a request fails, find the fix in [Claude Tag API troubleshooting](claude-tag-api/troubleshooting.md).

## Stop a plugin from loading

A plugin in a Bundle can keep loading even if its [installation settings](plugins-api.md#installation-settings) make it `not_available` or limit it to a group of members.

These steps remove the plugin everywhere it was added, although a session that’s already running might keep it:

1. Remove the plugin from any list that your pipeline sends, so it isn’t added back.

2. [List your Bundles](claude-tag-api/bundles.md#find-a-bundle) and read each one’s plugins. Note which Bundles hold the plugin.

3. [Remove the plugin](#add-or-remove-a-plugin) from each of those Bundles.

4. If the API refuses one of the [Bundles that it can’t change](claude-tag-api/bundle-rules-and-limits.md#bundles-that-the-api-cant-change), remove the plugin from that Bundle in claude.ai.

5. In claude.ai, remove it from the other [places where plugins are attached](../../claude-apps/claude-tag/admins/add-connections.md#attach-plugins), which step 2 can miss. They include these:

   * All of Slack
   * A Slack workspace
   * A Slack channel where an admin or a member added it

## Considerations

Plan for the following:

* **A key can add code to sessions:** The `write:claude_tag` scope alone is enough to add a plugin, so limit who holds such a key.
* **Some organizations can’t add plugins:** [Organizations with restricted changes](claude-tag-api/bundle-rules-and-limits.md#organizations-with-restricted-changes) include ones that store data outside the US.

## Reference

- [Bundle plugins endpoints](../../api-reference/beta/organization/claude-tag/bundles/plugins.md): Get and update a Bundle’s plugins
- [Claude Tag Bundle rules and limits](claude-tag-api/bundle-rules-and-limits.md): Look up which plugins you can add, entry rules, and limits
- [Claude Tag Activity Feed events](claude-tag-api/activity-feed-events.md): Look up the event that a plugin change records

## Availability

- **Status:** beta (beta header `experimental-claude-tag-2026-10-21`)
