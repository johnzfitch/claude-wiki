---
title: "Turn off thinking"
source_url: https://platform.claude.com/docs/en/build-with-claude/thinking/turn-off
description: "Get an answer with no up-front thinking, on the models that allow it."
updated: 2026-12-21
---

# Turn off thinking

**API support**: Usage differs by product.

* **Messages API**: Set `thinking.type` to the value that the model accepts.
* **Managed Agents**: Not available. Thinking is always on. Use [Effort](../effort.md) instead.

Turning off thinking makes Claude answer a request with no reasoning first. It saves time and tokens on short, routine tasks, and it lowers quality on tasks with several steps. Many models don’t allow it, and lower effort is the better first step.

## When to turn off thinking

Turn off thinking when you:

* Have measured that a short task is still too slow at `low` effort
* Run code that was built and tested with no thinking, until you can test it again

Lower [effort](../effort.md) when you want faster or cheaper responses, because Claude can still think about the rare hard request. When you only want to hide thinking text from users, set `display` to `"omitted"`, one of the [display values](reference/configuration.md#display-values) in Thinking configuration. Claude Sonnet 5.6 always thinks. To move to it from thinking off, [start at `low` effort](../../models/sonnet-5-6/migration-guide.md#thinking-cant-be-disabled).

Turning off thinking is available only on the Messages API. With Managed Agents, lower [effort](../effort.md) on the agent’s model.

## What turning off thinking does

With thinking off, Claude starts its answer or its first tool call right away, and the response has no reasoning blocks. Effort still applies to the text and tool calls.

Available on models including Claude Sonnet 5.5 and Claude Haiku 5.5. See [Availability](#availability) for all supported models.

## Turn off thinking for a request

Set `thinking.type` to the value that your model accepts. A model accepts one of these values or neither, and `thinking` then takes no other field.

| Value | Use when | Trade-off |
| --- | --- | --- |
| `"disabled"` | The model accepts it, as Claude Haiku 5.5 does | Claude doesn’t think at any point in the turn. |
| `"between_tools"` | The model is Claude Sonnet 5.5 | Claude doesn’t think up front. [Progress updates](progress-updates.md) still arrive as thinking blocks. |

**disabled**

With `"disabled"`, the response has only text and tool calls.

**cURL**

```bash
# The token comes from ant auth login. A workload or key holder sends its own credential.
curl https://api.anthropic.com/v1/messages \
  -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-haiku-5-5",
    "max_tokens": 1024,
    "thinking": {"type": "disabled"},
    "messages": [{
      "role": "user",
      "content": "Classify this support ticket as billing, bug, or feature request. Reply with the label only: I was charged twice for my March invoice."
    }]
  }'
```

**CLI**

```bash
ant messages create <<'YAML'
model: claude-haiku-5-5
max_tokens: 1024
thinking:
  type: disabled
messages:
  - role: user
    content: >-
      Classify this support ticket as billing, bug, or feature
      request. Reply with the label only: I was charged twice
      for my March invoice.
YAML
```

**Python**

```python
client = anthropic.Anthropic()

prompt = (
    "Classify this support ticket as billing, bug, or feature "
    "request. Reply with the label only: I was charged twice "
    "for my March invoice."
)

response = client.messages.create(
    model="claude-haiku-5-5",
    max_tokens=1024,
    thinking={"type": "disabled"},
    messages=[{"role": "user", "content": prompt}],
)

for block in response.content:
    if block.type == "text":
        print(block.text)
```

**TypeScript**

```typescript
const client = new Anthropic();

const prompt =
  "Classify this support ticket as billing, bug, or feature " +
  "request. Reply with the label only: I was charged twice " +
  "for my March invoice.";

const response = await client.messages.create({
  model: "claude-haiku-5-5",
  max_tokens: 1024,
  thinking: { type: "disabled" },
  messages: [{ role: "user", content: prompt }]
});

for (const block of response.content) {
  if (block.type === "text") {
    console.log(block.text);
  }
}
```

**C#**

```csharp
AnthropicClient client = new();

var prompt =
    "Classify this support ticket as billing, bug, or feature "
    + "request. Reply with the label only: I was charged twice "
    + "for my March invoice.";

var response = await client.Messages.Create(new MessageCreateParams
{
    Model = Model.ClaudeHaiku5_5,
    MaxTokens = 1024,
    Thinking = new ThinkingConfigDisabled(),
    Messages = [new UserMessageParam { Content = prompt }],
});

foreach (var block in response.Content)
{
    if (block.TryPickText(out var text))
    {
        Console.WriteLine(text.Text);
    }
}
```

**Go**

```go
client := anthropic.NewClient()

prompt := "Classify this support ticket as billing, bug, or feature " +
	"request. Reply with the label only: I was charged twice " +
	"for my March invoice."

thinkingOff := anthropic.NewThinkingConfigDisabledParam()
params := anthropic.MessageNewParams{
	Model:     anthropic.ModelClaudeHaiku5_5,
	MaxTokens: 1024,
	Thinking: anthropic.ThinkingConfigParamUnion{
		OfDisabled: &thinkingOff,
	},
	Messages: []anthropic.MessageParam{
		anthropic.NewUserMessage(anthropic.NewTextBlock(prompt)),
	},
}
response, err := client.Messages.New(context.Background(), params)
if err != nil {
	log.Fatal(err)
}

for _, block := range response.Content {
	if text, ok := block.AsAny().(anthropic.TextBlock); ok {
		fmt.Println(text.Text)
	}
}
```

**Java**

```java
AnthropicClient client = AnthropicOkHttpClient.fromEnv();

String prompt = "Classify this support ticket as billing, bug, or feature "
    + "request. Reply with the label only: I was charged twice "
    + "for my March invoice.";

MessageCreateParams params = MessageCreateParams.builder()
    .model(Model.CLAUDE_HAIKU_5_5)
    .maxTokens(1024L)
    .thinking(ThinkingConfigDisabled.builder().build())
    .addUserMessage(prompt)
    .build();

Message response = client.messages().create(params);

for (var block : response.content()) {
    block.text().ifPresent(text -> IO.println(text.text()));
}
```

**PHP**

```php
$client = new Client();

$prompt = 'Classify this support ticket as billing, bug, or feature '
    . 'request. Reply with the label only: I was charged twice '
    . 'for my March invoice.';

$response = $client->messages->create(
    model: Model::CLAUDE_HAIKU_5_5,
    maxTokens: 1024,
    thinking: ['type' => 'disabled'],
    messages: [['role' => 'user', 'content' => $prompt]],
);

foreach ($response->content as $block) {
    if ($block instanceof \Anthropic\Messages\TextBlock) {
        echo $block->text, PHP_EOL;
    }
}
```

**Ruby**

```ruby
client = Anthropic::Client.new

prompt = "Classify this support ticket as billing, bug, or feature " \
  "request. Reply with the label only: I was charged twice " \
  "for my March invoice."

response = client.messages.create(
  model: Anthropic::Model::CLAUDE_HAIKU_5_5,
  max_tokens: 1024,
  thinking: {type: :disabled},
  messages: [{role: "user", content: prompt}]
)

response.content.each do |block|
  puts block.text if block.is_a?(Anthropic::Models::TextBlock)
end
```

**Rust**

```rust
let client = Client::from_env()?;

let prompt = "Classify this support ticket as billing, bug, or feature \
    request. Reply with the label only: I was charged twice \
    for my March invoice.";

let params = MessageCreateParams::builder()
    .model(Model::ClaudeHaiku5_5)
    .max_tokens(1024)
    .messages([MessageParam::user(prompt)])
    .thinking(ThinkingConfigDisabled::new())
    .build();
let response = client.messages().create(params).await?;

// text() joins the text blocks and skips the other block types
println!("{}", response.text());
```

**Output**

```text
Billing
```

**between_tools**

With `"between_tools"`, a request with no tools returns only text.

**cURL**

```bash
curl https://api.anthropic.com/v1/messages \
  -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-sonnet-5-5",
    "max_tokens": 1024,
    "thinking": {"type": "between_tools"},
    "messages": [{
      "role": "user",
      "content": "Classify this support ticket as billing, bug, or feature request. Reply with the label only: I was charged twice for my March invoice."
    }]
  }'
```

**CLI**

```bash
ant messages create <<'YAML'
model: claude-sonnet-5-5
max_tokens: 1024
thinking:
  type: between_tools
messages:
  - role: user
    content: >-
      Classify this support ticket as billing, bug, or feature
      request. Reply with the label only: I was charged twice
      for my March invoice.
YAML
```

**Python**

```python
client = anthropic.Anthropic()

prompt = (
    "Classify this support ticket as billing, bug, or feature "
    "request. Reply with the label only: I was charged twice "
    "for my March invoice."
)

response = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=1024,
    thinking={"type": "between_tools"},
    messages=[{"role": "user", "content": prompt}],
)

for block in response.content:
    if block.type == "text":
        print(block.text)
```

**TypeScript**

```typescript
const client = new Anthropic();

const prompt =
  "Classify this support ticket as billing, bug, or feature " +
  "request. Reply with the label only: I was charged twice " +
  "for my March invoice.";

const response = await client.messages.create({
  model: "claude-sonnet-5-5",
  max_tokens: 1024,
  thinking: { type: "between_tools" },
  messages: [{ role: "user", content: prompt }]
});

for (const block of response.content) {
  if (block.type === "text") {
    console.log(block.text);
  }
}
```

**C#**

```csharp
AnthropicClient client = new();

var prompt =
    "Classify this support ticket as billing, bug, or feature "
    + "request. Reply with the label only: I was charged twice "
    + "for my March invoice.";

var response = await client.Messages.Create(new MessageCreateParams
{
    Model = Model.ClaudeSonnet5_5,
    MaxTokens = 1024,
    Thinking = new ThinkingConfigBetweenTools(),
    Messages = [new UserMessageParam { Content = prompt }],
});

foreach (var block in response.Content)
{
    if (block.TryPickText(out var text))
    {
        Console.WriteLine(text.Text);
    }
}
```

**Go**

```go
client := anthropic.NewClient()

prompt := "Classify this support ticket as billing, bug, or feature " +
	"request. Reply with the label only: I was charged twice " +
	"for my March invoice."

thinkingOff := anthropic.NewThinkingConfigBetweenToolsParam()
params := anthropic.MessageNewParams{
	Model:     anthropic.ModelClaudeSonnet5_5,
	MaxTokens: 1024,
	Thinking: anthropic.ThinkingConfigParamUnion{
		OfBetweenTools: &thinkingOff,
	},
	Messages: []anthropic.MessageParam{
		anthropic.NewUserMessage(anthropic.NewTextBlock(prompt)),
	},
}
response, err := client.Messages.New(context.Background(), params)
if err != nil {
	log.Fatal(err)
}

for _, block := range response.Content {
	if text, ok := block.AsAny().(anthropic.TextBlock); ok {
		fmt.Println(text.Text)
	}
}
```

**Java**

```java
AnthropicClient client = AnthropicOkHttpClient.fromEnv();

String prompt = "Classify this support ticket as billing, bug, or feature "
    + "request. Reply with the label only: I was charged twice "
    + "for my March invoice.";

MessageCreateParams params = MessageCreateParams.builder()
    .model(Model.CLAUDE_SONNET_5_5)
    .maxTokens(1024L)
    .thinking(ThinkingConfigBetweenTools.builder().build())
    .addUserMessage(prompt)
    .build();

Message response = client.messages().create(params);

for (var block : response.content()) {
    block.text().ifPresent(text -> IO.println(text.text()));
}
```

**PHP**

```php
$client = new Client();

$prompt = 'Classify this support ticket as billing, bug, or feature '
    . 'request. Reply with the label only: I was charged twice '
    . 'for my March invoice.';

$response = $client->messages->create(
    model: Model::CLAUDE_SONNET_5_5,
    maxTokens: 1024,
    thinking: ['type' => 'between_tools'],
    messages: [['role' => 'user', 'content' => $prompt]],
);

foreach ($response->content as $block) {
    if ($block instanceof \Anthropic\Messages\TextBlock) {
        echo $block->text, PHP_EOL;
    }
}
```

**Ruby**

```ruby
client = Anthropic::Client.new

prompt = "Classify this support ticket as billing, bug, or feature " \
  "request. Reply with the label only: I was charged twice " \
  "for my March invoice."

response = client.messages.create(
  model: Anthropic::Model::CLAUDE_SONNET_5_5,
  max_tokens: 1024,
  thinking: {type: :between_tools},
  messages: [{role: "user", content: prompt}]
)

response.content.each do |block|
  puts block.text if block.is_a?(Anthropic::Models::TextBlock)
end
```

**Rust**

```rust
let client = Client::from_env()?;

let prompt = "Classify this support ticket as billing, bug, or feature \
    request. Reply with the label only: I was charged twice \
    for my March invoice.";

let params = MessageCreateParams::builder()
    .model(Model::ClaudeSonnet5_5)
    .max_tokens(1024)
    .messages([MessageParam::user(prompt)])
    .thinking(ThinkingConfigBetweenTools::new())
    .build();
let response = client.messages().create(params).await?;

// text() joins the text blocks and skips the other block types
println!("{}", response.text());
```

**Output**

```text
billing
```

## Check which value a model accepts

Read `capabilities.thinking.types` from the [Models API](../../models/overview.md#using-the-models-api) before you send a request. A value whose `supported` is `false` returns a 400 error.

**cURL**

```bash
curl https://api.anthropic.com/v1/models/claude-haiku-5-5 \
  -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
  -H "anthropic-version: 2026-10-21"
```

**CLI**

```bash
ant models retrieve --model-id claude-haiku-5-5
```

**Python**

```python
client = anthropic.Anthropic()

model = client.models.retrieve("claude-haiku-5-5")

if model.capabilities:
    types = model.capabilities.thinking.types
    print("disabled:", types.disabled.supported)
    print("between_tools:", types.between_tools.supported)
```

**TypeScript**

```typescript
const client = new Anthropic();

const model = await client.models.retrieve("claude-haiku-5-5");

if (model.capabilities) {
  const types = model.capabilities.thinking.types;
  console.log("disabled:", types.disabled.supported);
  console.log("between_tools:", types.between_tools.supported);
}
```

**C#**

```csharp
AnthropicClient client = new();

var model = await client.Models.Retrieve("claude-haiku-5-5");

if (model.Capabilities is { } capabilities)
{
    var types = capabilities.Thinking.Types;
    Console.WriteLine($"disabled: {types.Disabled.Supported}");
    Console.WriteLine($"between_tools: {types.BetweenTools.Supported}");
}
```

**Go**

```go
client := anthropic.NewClient()

ctx := context.Background()
model, err := client.Models.Get(
	ctx, string(anthropic.ModelClaudeHaiku5_5), anthropic.ModelGetParams{},
)
if err != nil {
	log.Fatal(err)
}

types := model.Capabilities.Thinking.Types
fmt.Println("disabled:", types.Disabled.Supported)
fmt.Println("between_tools:", types.BetweenTools.Supported)
```

**Java**

```java
AnthropicClient client = AnthropicOkHttpClient.fromEnv();

ModelInfo model = client.models().retrieve("claude-haiku-5-5");

model.capabilities().ifPresent(capabilities -> {
    var types = capabilities.thinking().types();
    IO.println("disabled: " + types.disabled().supported());
    IO.println("between_tools: " + types.betweenTools().supported());
});
```

**PHP**

```php
$client = new Client();

$model = $client->models->retrieve('claude-haiku-5-5');

if ($model->capabilities !== null) {
    $types = $model->capabilities->thinking->types;
    echo 'disabled: ', json_encode($types->disabled->supported), PHP_EOL;
    echo 'between_tools: ',
        json_encode($types->betweenTools->supported), PHP_EOL;
}
```

**Ruby**

```ruby
client = Anthropic::Client.new

model = client.models.retrieve("claude-haiku-5-5")

if (capabilities = model.capabilities)
  types = capabilities.thinking.types
  puts "disabled: #{types.disabled.supported}"
  puts "between_tools: #{types.between_tools.supported}"
end
```

**Rust**

```rust
let client = Client::from_env()?;

let model = client.models().retrieve("claude-haiku-5-5").await?;

if let Some(capabilities) = model.capabilities {
    let types = capabilities.thinking.types;
    let disabled = types.disabled.is_some_and(|support| support.supported);
    let between_tools = types.between_tools.is_some_and(|support| support.supported);
    println!("disabled: {disabled}");
    println!("between_tools: {between_tools}");
}
```

## Considerations

* **Quality:** With no thinking, Claude can skip a tool call that it needs or write a tool call as plain text. [Turn off thinking troubleshooting](turn-off/troubleshooting.md) has the fixes.
* **Effort limit:** Several models turn off thinking only at `high` effort or lower, and effort can’t change partway through a conversation on them. [Thinking types by model](reference/configuration.md#thinking-types-by-model), in Thinking configuration, names them.
* **Timing:** Change `thinking.type` between turns, not during a tool loop. A change also makes cached messages miss, and [blocks kept from earlier turns](reference/context-and-caching.md#blocks-kept-by-model) are still billed as input.
* **Conflicts:** [Thinking block clearing](../context-editing.md#thinking-block-clearing) and the `block_binding` field of [preserved thinking](../preserved-thinking/prefix-checks.md#set-prefix_mismatch_behavior) return a 400 error with thinking off.
* **Portability:** Code that turns off thinking fails on a model that always thinks. Low effort works on both.

## More on turning off thinking

- [Troubleshooting](turn-off/troubleshooting.md): Fix errors about `"disabled"` and `"between_tools"`, and output problems when thinking is off.

## Availability

Turning off thinking is available on select models and eligible for zero data retention and HIPAA readiness.

### API support

* **[Messages API](../working-with-messages.md)**: Set `thinking.type` to the value that the model accepts.
* **[Managed Agents](../../managed-agents/overview.md)**: Not available. Thinking is always on. Use [Effort](../effort.md) instead.

#### Claude API, [Amazon Bedrock (bedrock-runtime)](../claude-on-amazon-bedrock-legacy.md), [Claude Platform on AWS](../claude-platform-on-aws.md), [Claude Models on Google Cloud (Anthropic managed)](../google-cloud/anthropic-managed.md), [Claude Models on Google Cloud (Google managed)](../google-cloud/google-managed.md), [Microsoft Foundry (hosted on Anthropic)](../claude-in-microsoft-foundry.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../working-with-messages.md) | Available<sup>1</sup> | [Claude Opus 5](../../models/opus-5/overview.md), [Claude Haiku 5.5](../../models/haiku-5-5/overview.md) |
| [Messages API](../working-with-messages.md) | Available | [Claude Opus 4.8](../../models/opus-4-8/overview.md), [Claude Opus 4.7](../../models/opus-4-7/overview.md), [Claude Opus 4.6](../../models/opus-4-6/overview.md), [Claude Opus 4.5](../../models/opus-4-5/overview.md), [Claude Sonnet 5](../../models/sonnet-5/overview.md), [Claude Sonnet 4.6](../../models/sonnet-4-6/overview.md), [Claude Haiku 4.5](../../models/haiku-4-5/overview.md) |
| [Messages API](../working-with-messages.md) | Available<sup>2</sup> | [Claude Sonnet 5.5](../../models/sonnet-5-5/overview.md) |

1. Claude Haiku 5.5 and Claude Opus 5 take `disabled`, at `high` effort or lower.
2. Claude Sonnet 5.5 takes `between_tools`, at `high` effort or lower.

#### [Amazon Bedrock](../claude-in-amazon-bedrock.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../working-with-messages.md) | Available<sup>1</sup> | Claude Opus 5, Claude Haiku 5.5 |
| [Messages API](../working-with-messages.md) | Available | Claude Opus 4.8, Claude Opus 4.7, Claude Sonnet 5, Claude Haiku 4.5 |
| [Messages API](../working-with-messages.md) | Available<sup>2</sup> | Claude Sonnet 5.5 |

1. Claude Haiku 5.5 and Claude Opus 5 take `disabled`, at `high` effort or lower.
2. Claude Sonnet 5.5 takes `between_tools`, at `high` effort or lower.

#### [Microsoft Foundry (hosted on Azure)](../claude-in-microsoft-foundry.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../working-with-messages.md) | Available<sup>1</sup> | Claude Opus 5, Claude Haiku 5.5 |
| [Messages API](../working-with-messages.md) | Available | Claude Opus 4.8, Claude Sonnet 5, Claude Haiku 4.5 |
| [Messages API](../working-with-messages.md) | Available<sup>2</sup> | Claude Sonnet 5.5 |

1. Claude Haiku 5.5 and Claude Opus 5 take `disabled`, at `high` effort or lower.
2. Claude Sonnet 5.5 takes `between_tools`, at `high` effort or lower.

### Data handling

[Data handling overview](../../manage-claude/api-and-data-retention.md#feature-eligibility)

| Item | Zero data retention | HIPAA |
| --- | --- | --- |
| Status | Eligible (restrictions apply to [Covered Models](../../manage-claude/api-and-data-retention.md#model-specific-data-retention-requirements)) | Eligible |
| Details | — | Thinking titles aren’t HIPAA eligible. A request from a HIPAA-enabled organization that sends the `thinking-display-titles-2026-12-01` beta header returns a 400 error. |

Applicable endpoints:

* `/v1/messages` with `thinking`
