---
title: "Manage a Claude Tag Bundle's repositories"
source_url: https://platform.claude.com/docs/en/manage-claude/claude-tag-bundle-repositories
description: "Read and replace the GitHub repositories a Bundle lets Claude write to or only read."
updated: 2026-12-24
---

# Manage a Claude Tag Bundle's repositories

> **Beta:** The Claude Tag API is available to Claude Enterprise organizations only.

A [Claude Tag Bundle](claude-tag-api/bundles.md) can give Claude access to GitHub repositories wherever you attach the Bundle in Slack. Manage a Bundle’s repositories from your own systems so that Claude can work with each team’s code from Slack.

## When to use Bundle repositories

Use Bundle repositories when you:

* Keep a version-controlled list of the repositories that Claude can use from Slack
* Grant or remove a team’s repositories from a pipeline
* Want Claude to read a repository but not write to it

For a one-time change, [edit the Bundle in claude.ai](../../claude-apps/claude-tag/admins/configure-github.md#grant-repositories-through-a-bundle).

## How Bundle repositories work

A Bundle might let Claude write to your app’s repository but only read your documentation’s. Each Bundle has a write access list and a read-only list. Write access includes reading.

Claude reaches repositories through its GitHub App, installed in a [connected GitHub organization](claude-tag-api/bundle-rules-and-limits.md#connected-github-organizations). The installation determines which repositories the GitHub App reaches.

## Before you begin

In addition to the [Claude Tag API prerequisites](claude-tag-api.md#before-you-begin), you need the following:

* **An Enterprise Admin API key:** Put it in `ANTHROPIC_API_KEY`. It needs these scopes:

  * `read:claude_tag`, to read the lists
  * `write:claude_tag`, to change them

* **A Bundle ID:** [Find a Bundle](claude-tag-api/bundles.md#find-a-bundle) to get its `capp_` ID.

* **GitHub:** Each repository that you add must be in a connected GitHub organization, where the GitHub App reaches it.

## Read a Bundle’s repositories

Send the Bundle’s ID. One request returns both lists:

**cURL**

```bash
curl "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/repositories" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: experimental-claude-tag-2026-10-21"
```

**CLI**

```bash
ant beta:organization:claude-tag:bundles:repositories retrieve \
  --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq
```

**Python**

```python
client = anthropic.Anthropic()

result = client.beta.organization.claude_tag.bundles.repositories.retrieve(
    "capp_011CZkZjLP1cWxj5EtMmdgbq"
)

for repository in result.repositories:
    print(repository)
```

**TypeScript**

```typescript
const client = new Anthropic();

const result = await client.beta.organization.claudeTag.bundles.repositories.retrieve(
  "capp_011CZkZjLP1cWxj5EtMmdgbq"
);

for (const repository of result.repositories) {
  console.log(repository);
}
```

**C#**

```csharp
AnthropicClient client = new();

var result = await client.Beta.Organization.ClaudeTag.Bundles.Repositories.Retrieve(
    "capp_011CZkZjLP1cWxj5EtMmdgbq"
);

foreach (var repository in result.Repositories)
{
    Console.WriteLine(repository);
}
```

**Go**

```go
client := anthropic.NewClient()

result, err := client.Beta.Organization.ClaudeTag.Bundles.Repositories.Get(
	context.Background(),
	"capp_011CZkZjLP1cWxj5EtMmdgbq",
	anthropic.BetaOrganizationClaudeTagBundleRepositoryGetParams{},
)
if err != nil {
	log.Fatal(err)
}

for _, repository := range result.Repositories {
	fmt.Println(repository)
}
```

**Java**

```java
AnthropicClient client = AnthropicOkHttpClient.fromEnv();

var result = client.beta().organization().claudeTag().bundles().repositories()
    .retrieve("capp_011CZkZjLP1cWxj5EtMmdgbq");

result.repositories().forEach(IO::println);
```

**PHP**

```php
$client = new Client();

$result = $client->beta->organization->claudeTag->bundles->repositories->retrieve(
    bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
);

foreach ($result->repositories as $repository) {
    echo "{$repository}\n";
}
```

**Ruby**

```ruby
client = Anthropic::Client.new

bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
result = client.beta.organization.claude_tag.bundles.repositories.retrieve(bundle_id)

puts result.repositories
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
    .repositories()
    .retrieve("capp_011CZkZjLP1cWxj5EtMmdgbq")
    .await?;

for repository in result.repositories {
    println!("{repository}");
}
```

The JSON response has the write access list in `repositories` and the read-only list in `read_only_repositories`:

**Response**

```json
{
  "type": "bundle_repositories",
  "bundle_id": "capp_011CZkZjLP1cWxj5EtMmdgbq",
  "repositories": ["acme-labs/*", "acme/api"],
  "read_only_repositories": ["acme/docs"]
}
```

Each entry has one of the [repository entry forms](claude-tag-api/bundle-rules-and-limits.md#repository-entry-forms). An `owner/*` entry, such as `acme-labs/*`, covers every repository that the GitHub App reaches in that GitHub organization, including ones that it reaches later.

## Add or remove a repository

An update replaces each list that you send and keeps the other.

If you store a list, update its names from a fresh read first. A [renamed repository’s former name](claude-tag-api/bundle-rules-and-limits.md#renamed-repositories) can grant access to another repository that took the name.

> [!WARNING]
> Updating a Bundle’s repositories removes every repository that you leave out of a list you send. That includes one added in claude.ai after you read the list.

To add a repository, send every current entry and the new one. This request adds `acme/web` to the write access list from the previous response:

**cURL**

```bash
curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/repositories" \
  -H "content-type: application/json" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
  -d '{
    "repositories": ["acme-labs/*", "acme/api", "acme/web"]
  }'
```

**CLI**

```bash
ant beta:organization:claude-tag:bundles:repositories update \
  --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq \
  --repository 'acme-labs/*' \
  --repository 'acme/api' \
  --repository 'acme/web'
```

**Python**

```python
client = anthropic.Anthropic()

result = client.beta.organization.claude_tag.bundles.repositories.update(
    "capp_011CZkZjLP1cWxj5EtMmdgbq",
    repositories=["acme-labs/*", "acme/api", "acme/web"],
)

for repository in result.repositories:
    print(repository)
```

**TypeScript**

```typescript
const client = new Anthropic();

const result = await client.beta.organization.claudeTag.bundles.repositories.update(
  "capp_011CZkZjLP1cWxj5EtMmdgbq",
  { repositories: ["acme-labs/*", "acme/api", "acme/web"] }
);

for (const repository of result.repositories) {
  console.log(repository);
}
```

**C#**

```csharp
AnthropicClient client = new();

var result = await client.Beta.Organization.ClaudeTag.Bundles.Repositories.Update(
    "capp_011CZkZjLP1cWxj5EtMmdgbq",
    new() { Repositories = ["acme-labs/*", "acme/api", "acme/web"] }
);

foreach (var repository in result.Repositories)
{
    Console.WriteLine(repository);
}
```

**Go**

```go
client := anthropic.NewClient()

result, err := client.Beta.Organization.ClaudeTag.Bundles.Repositories.Update(
	context.Background(),
	"capp_011CZkZjLP1cWxj5EtMmdgbq",
	anthropic.BetaOrganizationClaudeTagBundleRepositoryUpdateParams{
		// To clear the list, use []string{}. A nil slice is left out, which changes nothing.
		Repositories: []string{"acme-labs/*", "acme/api", "acme/web"},
	},
)
if err != nil {
	log.Fatal(err)
}

for _, repository := range result.Repositories {
	fmt.Println(repository)
}
```

**Java**

```java
import com.anthropic.models.beta.organization.claudetag.bundles.repositories.RepositoryUpdateParams;

void main() {
    AnthropicClient client = AnthropicOkHttpClient.fromEnv();

    var params = RepositoryUpdateParams.builder()
        .repositories(List.of("acme-labs/*", "acme/api", "acme/web"))
        .build();
    var result = client.beta().organization().claudeTag().bundles().repositories()
        .update("capp_011CZkZjLP1cWxj5EtMmdgbq", params);

    result.repositories().forEach(IO::println);
}
```

**PHP**

```php
$client = new Client();

$result = $client->beta->organization->claudeTag->bundles->repositories->update(
    bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
    repositories: ['acme-labs/*', 'acme/api', 'acme/web'],
);

foreach ($result->repositories as $repository) {
    echo "{$repository}\n";
}
```

**Ruby**

```ruby
client = Anthropic::Client.new

bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
result = client.beta.organization.claude_tag.bundles.repositories.update(
  bundle_id,
  repositories: ["acme-labs/*", "acme/api", "acme/web"]
)

puts result.repositories
```

**Rust**

```rust
let client = Client::from_env()?;

let params = RepositoryUpdateParams::new("capp_011CZkZjLP1cWxj5EtMmdgbq").repositories([
    "acme-labs/*",
    "acme/api",
    "acme/web",
]);
let result = client
    .beta()
    .organization()
    .claude_tag()
    .bundles()
    .repositories()
    .update(params)
    .await?;

for repository in result.repositories {
    println!("{repository}");
}
```

The response holds both lists with the new entry:

**Response**

```json
{
  "type": "bundle_repositories",
  "bundle_id": "capp_011CZkZjLP1cWxj5EtMmdgbq",
  "repositories": ["acme-labs/*", "acme/api", "acme/web"],
  "read_only_repositories": ["acme/docs"]
}
```

Before you remove a repository, check for [access that a removal leaves](claude-tag-api/bundle-rules-and-limits.md#access-that-a-removal-leaves), such as access through another Bundle. Then, send its list without it. To remove every entry, [send an empty list](claude-tag-api/bundle-rules-and-limits.md#repository-updates).

If an `owner/*` entry covers the repository, replace that entry with the repositories to keep. That counts as adding them, which [organizations with restricted changes](claude-tag-api/bundle-rules-and-limits.md#organizations-with-restricted-changes) can’t do. The list then doesn’t cover repositories that the GitHub App reaches later.

## Change between write and read-only access

To move a repository from one list to the other, send both lists in one request. The lists can’t overlap, so to make a repository read-only, also [replace any `owner/*` entry](#add-or-remove-a-repository) that covers it.

This request makes `acme/api` read-only:

**cURL**

```bash
curl -X POST "https://api.anthropic.com/v1/organizations/claude_tag/bundles/capp_011CZkZjLP1cWxj5EtMmdgbq/repositories" \
  -H "content-type: application/json" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: experimental-claude-tag-2026-10-21" \
  -d '{
    "repositories": ["acme-labs/*", "acme/web"],
    "read_only_repositories": ["acme/api", "acme/docs"]
  }'
```

**CLI**

```bash
ant beta:organization:claude-tag:bundles:repositories update \
  --bundle-id capp_011CZkZjLP1cWxj5EtMmdgbq \
  --repository 'acme-labs/*' \
  --repository 'acme/web' \
  --read-only-repository 'acme/api' \
  --read-only-repository 'acme/docs'
```

**Python**

```python
client = anthropic.Anthropic()

result = client.beta.organization.claude_tag.bundles.repositories.update(
    "capp_011CZkZjLP1cWxj5EtMmdgbq",
    repositories=["acme-labs/*", "acme/web"],
    read_only_repositories=["acme/api", "acme/docs"],
)

for repository in result.read_only_repositories:
    print(repository)
```

**TypeScript**

```typescript
const client = new Anthropic();

const result = await client.beta.organization.claudeTag.bundles.repositories.update(
  "capp_011CZkZjLP1cWxj5EtMmdgbq",
  {
    repositories: ["acme-labs/*", "acme/web"],
    read_only_repositories: ["acme/api", "acme/docs"]
  }
);

for (const repository of result.read_only_repositories) {
  console.log(repository);
}
```

**C#**

```csharp
AnthropicClient client = new();

var result = await client.Beta.Organization.ClaudeTag.Bundles.Repositories.Update(
    "capp_011CZkZjLP1cWxj5EtMmdgbq",
    new()
    {
        Repositories = ["acme-labs/*", "acme/web"],
        ReadOnlyRepositories = ["acme/api", "acme/docs"],
    }
);

foreach (var repository in result.ReadOnlyRepositories)
{
    Console.WriteLine(repository);
}
```

**Go**

```go
client := anthropic.NewClient()

result, err := client.Beta.Organization.ClaudeTag.Bundles.Repositories.Update(
	context.Background(),
	"capp_011CZkZjLP1cWxj5EtMmdgbq",
	anthropic.BetaOrganizationClaudeTagBundleRepositoryUpdateParams{
		Repositories:         []string{"acme-labs/*", "acme/web"},
		ReadOnlyRepositories: []string{"acme/api", "acme/docs"},
	},
)
if err != nil {
	log.Fatal(err)
}

for _, repository := range result.ReadOnlyRepositories {
	fmt.Println(repository)
}
```

**Java**

```java
import com.anthropic.models.beta.organization.claudetag.bundles.repositories.RepositoryUpdateParams;

void main() {
    AnthropicClient client = AnthropicOkHttpClient.fromEnv();

    var params = RepositoryUpdateParams.builder()
        .repositories(List.of("acme-labs/*", "acme/web"))
        .readOnlyRepositories(List.of("acme/api", "acme/docs"))
        .build();
    var result = client.beta().organization().claudeTag().bundles().repositories()
        .update("capp_011CZkZjLP1cWxj5EtMmdgbq", params);

    result.readOnlyRepositories().forEach(IO::println);
}
```

**PHP**

```php
$client = new Client();

$result = $client->beta->organization->claudeTag->bundles->repositories->update(
    bundleID: 'capp_011CZkZjLP1cWxj5EtMmdgbq',
    repositories: ['acme-labs/*', 'acme/web'],
    readOnlyRepositories: ['acme/api', 'acme/docs'],
);

foreach ($result->readOnlyRepositories as $repository) {
    echo "{$repository}\n";
}
```

**Ruby**

```ruby
client = Anthropic::Client.new

bundle_id = "capp_011CZkZjLP1cWxj5EtMmdgbq"
result = client.beta.organization.claude_tag.bundles.repositories.update(
  bundle_id,
  repositories: ["acme-labs/*", "acme/web"],
  read_only_repositories: ["acme/api", "acme/docs"]
)

puts result.read_only_repositories
```

**Rust**

```rust
let client = Client::from_env()?;

let params = RepositoryUpdateParams::new("capp_011CZkZjLP1cWxj5EtMmdgbq")
    .repositories(["acme-labs/*", "acme/web"])
    .read_only_repositories(["acme/api", "acme/docs"]);
let result = client
    .beta()
    .organization()
    .claude_tag()
    .bundles()
    .repositories()
    .update(params)
    .await?;

for repository in result.read_only_repositories {
    println!("{repository}");
}
```

The response shows `acme/api` in the read-only list:

**Response**

```json
{
  "type": "bundle_repositories",
  "bundle_id": "capp_011CZkZjLP1cWxj5EtMmdgbq",
  "repositories": ["acme-labs/*", "acme/web"],
  "read_only_repositories": ["acme/api", "acme/docs"]
}
```

Claude can still write to a read-only repository in any channel where another Bundle grants write access.

If a request fails, find the fix in [Claude Tag API troubleshooting](claude-tag-api/troubleshooting.md).

## Considerations

Plan for the following:

* **The lists aren’t a full audit:** Even with two empty lists, a Bundle can hold [access the lists leave out](claude-tag-api/bundle-rules-and-limits.md#access-the-lists-leave-out), such as to a personal account’s repositories.
* **You can’t lock the lists:** People can edit them in claude.ai even when you [limit manual changes](claude-tag-api/read-only-mode.md). The later change wins.
* **Some organizations can’t add repositories:** [Organizations with restricted changes](claude-tag-api/bundle-rules-and-limits.md#organizations-with-restricted-changes) include ones that store data outside the US.
* **Some Bundles change only in claude.ai:** Edit [Bundles that the API can’t change](claude-tag-api/bundle-rules-and-limits.md#bundles-that-the-api-cant-change) there.

## Reference

- [Bundle repositories endpoints](../../api-reference/beta/organization/claude-tag/bundles/repositories.md): Get and update a Bundle’s repositories
- [Claude Tag Bundle rules and limits](claude-tag-api/bundle-rules-and-limits.md): Look up entry rules, limits, and what a rename does
- [Claude Tag Activity Feed events](claude-tag-api/activity-feed-events.md): Look up the event that a repository change records

## Availability

- **Status:** beta (beta header `experimental-claude-tag-2026-10-21`)
