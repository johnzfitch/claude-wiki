---
title: "Claude Sonnet 5.6 migration guide"
source_url: https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide
description: "Switch to Claude Sonnet 5.6 from earlier Sonnet models or a Haiku model with this migration guide. The guidance to enable Claude Sonnet 5.6 includes the new model ID, settings that return errors, thinking changes, and a checklist for each starting model."
---

# Claude Sonnet 5.6 migration guide

Let Claude help you migrate your code

Migrate an existing project:

```text
/claude-api migrate this project to claude-sonnet-5-6
```

Check what would break:

```text
/claude-api list what breaks moving to claude-sonnet-5-6. Don’t edit code.
```

Explain it:

```text
Read https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide and explain what changes moving to Claude Sonnet 5.6
```

> [!NOTE]
> This guide covers migrating [Messages API](../../build-with-claude/working-with-messages.md) code. If you use [Claude Managed Agents](../../managed-agents/overview.md), follow the [steps for moving an agent to a new model](../../managed-agents/migration.md#prepare-for-the-new-model).

> **Claude Sonnet 5.5:**
>
> The biggest changes from Claude Sonnet 5.5 are that [thinking can’t be disabled](#thinking-cant-be-disabled) and that [edits to earlier turns](#editing-earlier-turns-returns-an-error-by-default) return errors by default. The default effort also drops from `high` to `medium`. The [price per token](../../about-claude/pricing.md) is the same.
>
> Other starting models need more steps, so select yours under **Migrating from**. For a Sonnet model before Claude Sonnet 4, select Claude Sonnet 4.

**Claude Sonnet 5:** The biggest changes from Claude Sonnet 5 are that [thinking can’t be disabled](#thinking-cant-be-disabled) and that [forced tool use](#forced-tool-use-is-not-supported) and [edits to earlier turns](#editing-earlier-turns-returns-an-error-by-default) return errors. The default effort also drops from `high` to `medium`. [Input and output prices](../../about-claude/pricing.md) are the same.

**Claude Sonnet 4.6:** The biggest change from Claude Sonnet 4.6 is that [thinking is always on](#thinking-cant-be-disabled), even in requests that don’t ask for it. Thinking budgets, sampling parameters, and forced tool use return errors. The [price per token](../../about-claude/pricing.md) is lower, but the same text produces about 30 percent more tokens.

**Claude Sonnet 4.5:** The biggest change from Claude Sonnet 4.5 is that [thinking is always on](#thinking-cant-be-disabled), even in requests that don’t ask for it. Thinking budgets, sampling parameters, prefill, and forced tool use return errors. The [price per token](../../about-claude/pricing.md) is lower, but the same text produces about 30 percent more tokens.

**Claude Sonnet 4:** The biggest change from Claude Sonnet 4 is that [thinking is always on](#thinking-cant-be-disabled), even in requests that don’t ask for it. Thinking budgets, sampling parameters, prefill, and forced tool use return errors. The [price per token](../../about-claude/pricing.md) is lower, but the same text produces about 30 percent more tokens. These steps also cover earlier Sonnet models, such as Claude Sonnet 3.7.

**Claude Haiku 5.5:** The biggest changes from Claude Haiku 5.5 are that [thinking can’t be disabled](#thinking-cant-be-disabled) and that [forced tool use](#forced-tool-use-is-not-supported) and [edits to earlier turns](#editing-earlier-turns-returns-an-error-by-default) return errors. The [price per token](../../about-claude/pricing.md) is higher.

**Claude Haiku 4.5:** The biggest change from Claude Haiku 4.5 is that [thinking is always on](#thinking-cant-be-disabled), even in requests that don’t ask for it. Thinking budgets, sampling parameters, prefill, and forced tool use return errors. The [price per token](../../about-claude/pricing.md) is higher, and the same text produces about 30 percent more tokens.

Use the [migration checklist](#migration-checklist) to track your changes. To plan the move, read [What’s new in Claude Sonnet 5.6](whats-new-sonnet-5-6.md) and check [how long your model stays available](../../about-claude/model-deprecations.md).

## Update the model ID

Replace your current model ID, such as `claude-sonnet-5-5` (Claude Sonnet 5.5), `claude-sonnet-5` (Claude Sonnet 5), `claude-sonnet-4-6` (Claude Sonnet 4.6), `claude-sonnet-4-5` (Claude Sonnet 4.5), `claude-sonnet-4-20250514` (Claude Sonnet 4), `claude-haiku-5-5` (Claude Haiku 5.5), `claude-haiku-4-5` (Claude Haiku 4.5), with the ID for your platform:

| Platform | Claude Sonnet 5.6 |
| --- | --- |
| Claude API | `claude-sonnet-5-6` |
| Amazon Bedrock (`bedrock-runtime`) | `global.anthropic.claude-sonnet-5-6` |
| Claude Platform on AWS | `claude-sonnet-5-6` |
| Claude Models on Google Cloud (Anthropic managed) | `claude-sonnet-5-6` |
| Claude Models on Google Cloud (Google managed) | `claude-sonnet-5-6` |
| Microsoft Foundry | `claude-sonnet-5-6` |

The new ID is fixed, with no date suffix or separate alias. Check that the rest of your setup supports it:

* **SDK constants:** To get the model’s constant, update to the [latest version of your SDK](../../cli-sdks-libraries/overview.md#latest-versions).
* **Frameworks and gateways:** If yours adapts requests by model ID, use a release that recognizes the new one. Otherwise, it might send settings that the model rejects.
* **Amazon Bedrock endpoints:** The ID is for `bedrock-runtime` (the `InvokeModel` and `Converse` APIs). If you call `bedrock-mantle` and its [supported models](../../build-with-claude/claude-in-amazon-bedrock.md#supported-models) don’t include Claude Sonnet 5.6, call `bedrock-runtime` instead. Before you change endpoints, check [support for the features you use](../../build-with-claude/claude-on-amazon-bedrock-legacy.md#feature-support), such as token counting.
* **Amazon Bedrock regions:** The `global` prefix lets AWS route your requests worldwide. To keep them in one geography, you need that geography’s prefix. Before you switch, [check which prefixes Claude Sonnet 5.6 takes](../../build-with-claude/claude-on-amazon-bedrock-legacy.md#api-model-ids), because it might not take yours.
* **Microsoft Foundry:** Deploy the model with **Custom settings**, and choose its [hosting option](../../build-with-claude/claude-in-microsoft-foundry.md#hosting-options), which determines where your prompts are processed. The default, **Hosted on Azure**, [doesn’t support some features](../../build-with-claude/claude-in-microsoft-foundry.md#additional-features-not-supported-when-hosted-on-azure) and isn’t available to every Azure subscription.

## Request requirements

A request that breaks one of these rules can return a 400 error:

* **Thinking:** Omit `thinking` (csharp, go: `Thinking`), or set its type to [`"adaptive"`](../../build-with-claude/thinking.md). You can’t [turn thinking off](#thinking-cant-be-disabled) or set a thinking budget.
* **Earlier turns:** When you send thinking blocks back, [keep everything before them unchanged](#editing-earlier-turns-returns-an-error-by-default).
* **Tool choice:** Use `auto` or `none`. In place of `any` or `tool`, use an [alternative to forced tool use](../../agents-and-tools/tool-use/define-tools.md#alternatives-to-forced-tool-use).
* **Sampling parameters:** Omit [`temperature`, `top_p`, and `top_k`](../../build-with-claude/thinking/reference/configuration.md#sampling-parameters).
* **Prefill:** Don’t end `messages` (csharp, go: `Messages`) with a prefilled assistant turn.

This request follows the rules and sets [effort](../../build-with-claude/effort.md), the only request parameter that controls how much the model thinks:

This request sends the access token from your [CLI sign-in](../../manage-claude/authentication.md#sign-in-with-the-cli). A workload, such as a CI job, uses a token from [Workload Identity Federation](../../manage-claude/workload-identity-federation.md#authenticate-from-your-workload) instead. If you have a Developer API key, [send the key in place of the token](../../manage-claude/api-keys.md#run-the-docs-samples-with-a-key).

**cURL**

```bash
curl https://api.anthropic.com/v1/messages \
  -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-sonnet-5-6",
    "max_tokens": 4096,
    "messages": [{
      "role": "user",
      "content": "Analyze the trade-offs between microservices and monolithic architectures"
    }],
    "output_config": {
      "effort": "medium"
    }
  }'
```

**CLI**

```bash
ant messages create \
  --model claude-sonnet-5-6 \
  --max-tokens 4096 \
  --output-config '{effort: medium}' \
  --message '{role: user, content: "Analyze the trade-offs between microservices and monolithic architectures"}'
```

**Python**

```python
client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-sonnet-5-6",
    max_tokens=4096,
    messages=[
        {
            "role": "user",
            "content": "Analyze the trade-offs between microservices and monolithic architectures",
        }
    ],
    output_config={"effort": "medium"},
)

print(f"Stop reason: {response.stop_reason}")
for block in response.content:
    if block.type == "text":
        print(block.text)
```

**TypeScript**

```typescript
const client = new Anthropic();

const response = await client.messages.create({
  model: "claude-sonnet-5-6",
  max_tokens: 4096,
  messages: [
    {
      role: "user",
      content: "Analyze the trade-offs between microservices and monolithic architectures"
    }
  ],
  output_config: {
    effort: "medium"
  }
});

console.log(`Stop reason: ${response.stop_reason}`);
const textBlock = response.content.find((block) => block.type === "text");
console.log(textBlock?.text);
```

**C#**

```csharp
AnthropicClient client = new();

var parameters = new MessageCreateParams
{
    Model = Model.ClaudeSonnet5_6,
    MaxTokens = 4096,
    Messages = [
        new UserMessageParam
        {
            Content = "Analyze the trade-offs between microservices and monolithic architectures"
        }
    ],
    OutputConfig = new OutputConfig
    {
        Effort = Effort.Medium
    }
};

var message = await client.Messages.Create(parameters);
Console.WriteLine($"Stop reason: {message.StopReason?.Raw()}");
foreach (var block in message.Content)
{
    if (block.TryPickText(out var textBlock))
    {
        Console.WriteLine(textBlock.Text);
    }
}
```

**Go**

```go
client := anthropic.NewClient()

response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
	Model:     anthropic.ModelClaudeSonnet5_6,
	MaxTokens: 4096,
	Messages: []anthropic.MessageParam{
		anthropic.NewUserMessage(anthropic.NewTextBlock("Analyze the trade-offs between microservices and monolithic architectures")),
	},
	OutputConfig: anthropic.OutputConfigParam{
		Effort: anthropic.OutputConfigEffortMedium,
	},
})
if err != nil {
	log.Fatal(err)
}
fmt.Println("Stop reason:", response.StopReason)
for _, block := range response.Content {
	if textBlock, ok := block.AsAny().(anthropic.TextBlock); ok {
		fmt.Println(textBlock.Text)
	}
}
```

**Java**

```java
AnthropicClient client = AnthropicOkHttpClient.fromEnv();

MessageCreateParams params = MessageCreateParams.builder()
    .model(Model.CLAUDE_SONNET_5_6)
    .maxTokens(4096L)
    .addUserMessage("Analyze the trade-offs between microservices and monolithic architectures")
    .outputConfig(OutputConfig.builder()
        .effort(OutputConfig.Effort.MEDIUM)
        .build())
    .build();

Message response = client.messages().create(params);
response.stopReason().ifPresent(reason -> IO.println("Stop reason: " + reason));
response.content().stream()
    .flatMap(block -> block.text().stream())
    .forEach(textBlock -> IO.println(textBlock.text()));
```

**PHP**

```php
$client = new Client();

$message = $client->messages->create(
    maxTokens: 4096,
    messages: [
        ['role' => 'user', 'content' => 'Analyze the trade-offs between microservices and monolithic architectures']
    ],
    model: Model::CLAUDE_SONNET_5_6,
    outputConfig: ['effort' => 'medium'],
);

echo "Stop reason: {$message->stopReason}", PHP_EOL;
foreach ($message->content as $block) {
    if ($block instanceof \Anthropic\Messages\TextBlock) {
        echo $block->text, PHP_EOL;
    }
}
```

**Ruby**

```ruby
client = Anthropic::Client.new

message = client.messages.create(
  model: Anthropic::Model::CLAUDE_SONNET_5_6,
  max_tokens: 4096,
  messages: [
    { role: "user", content: "Analyze the trade-offs between microservices and monolithic architectures" }
  ],
  output_config: {
    effort: "medium"
  }
)

puts "Stop reason: #{message.stop_reason}"
message.content.each do |block|
  puts block.text if block.is_a?(Anthropic::Models::TextBlock)
end
```

**Rust**

```rust
let client = Client::from_env()?;

let question = MessageParam::user(
    "Analyze the trade-offs between microservices and monolithic architectures",
);
let params = MessageCreateParams::builder()
    .model(Model::ClaudeSonnet5_6)
    .max_tokens(4096)
    .messages([question])
    .output_config(OutputConfig::new().effort(EffortLevel::Medium))
    .build();
let response = client.messages().create(params).await?;

if let Some(stop_reason) = &response.stop_reason {
    println!("Stop reason: {stop_reason}");
}
println!("{}", response.text());
```

## Breaking changes

These changes can make a request fail or break the code that handles its response.

### Thinking can’t be disabled

Claude Sonnet 5.6 [accepts only adaptive thinking](whats-new-sonnet-5-6.md#thinking-cant-be-disabled), in which the model determines when and how much to think. A request that turns thinking off returns a 400 `invalid_request_error`:

> **Claude Sonnet 5.5:**
>
> ```text
> "thinking.type.between_tools" is not supported for this model. Use "thinking.type.adaptive" and to minimize thinking, set "output_config.effort" to "low".
> ```

> **Claude Sonnet 5, Claude Sonnet 4.6, Claude Sonnet 4.5, Claude Sonnet 4, Claude Haiku 5.5, Claude Haiku 4.5:**
>
> ```text
> "thinking.type.disabled" is not supported for this model. Use "thinking.type.adaptive" and to minimize thinking, set "output_config.effort" to "low".
> ```

**Claude Sonnet 4.6, Claude Sonnet 4.5, Claude Sonnet 4, Claude Haiku 4.5:** A request that omits `thinking` (csharp, go: `Thinking`) runs without thinking on your current model. On Claude Sonnet 5.6, it runs with thinking and returns no error.

If your code runs without thinking, follow these steps:

1. Send `thinking: {"type": "adaptive"}`, or omit the field.
2. Start at `low` effort. At that level, the model thinks less, can skip thinking on simpler requests, and checks its work less.
3. Raise `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) by [the amount for your use case](#thinking-cant-be-disabled).
4. [Handle thinking blocks](#responses-can-start-with-thinking-blocks) in responses.

> **Claude Sonnet 5.5:**
>
> Before, on Claude Sonnet 5.5:
>
> **cURL**
>
> ```bash
> curl https://api.anthropic.com/v1/messages \
>   -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
>   -H "anthropic-version: 2026-10-21" \
>   -H "content-type: application/json" \
>   -d '{
>     "model": "claude-sonnet-5-5",
>     "max_tokens": 4096,
>     "thinking": {"type": "between_tools"},
>     "output_config": {"effort": "high"},
>     "messages": [{"role": "user", "content": "..."}]
>   }'
> ```
>
> **CLI**
>
> ```bash
> ant messages create \
>   --model claude-sonnet-5-5 \
>   --max-tokens 4096 \
>   --thinking '{type: between_tools}' \
>   --output-config '{effort: high}' \
>   --message '{role: user, content: "..."}'
> ```
>
> **Python**
>
> ```python
> client.messages.create(
>     model="claude-sonnet-5-5",
>     max_tokens=4096,
>     thinking={"type": "between_tools"},
>     output_config={"effort": "high"},
>     messages=[{"role": "user", "content": "..."}],
> )
> ```
>
> **TypeScript**
>
> ```typescript
> await client.messages.create({
>   model: "claude-sonnet-5-5",
>   max_tokens: 4096,
>   thinking: { type: "between_tools" },
>   output_config: { effort: "high" },
>   messages: [{ role: "user", content: "..." }]
> });
> ```
>
> **C#**
>
> ```csharp
> await client.Messages.Create(new MessageCreateParams
> {
>     Model = Model.ClaudeSonnet5_5,
>     MaxTokens = 4096,
>     Thinking = new ThinkingConfigBetweenTools(),
>     OutputConfig = new() { Effort = Effort.High },
>     Messages = [new UserMessageParam { Content = "..." }],
> });
> ```
>
> **Go**
>
> ```go
> client.Messages.New(context.TODO(), anthropic.MessageNewParams{
> 	Model:     anthropic.ModelClaudeSonnet5_5,
> 	MaxTokens: 4096,
> 	Thinking: anthropic.ThinkingConfigParamUnion{
> 		OfBetweenTools: &anthropic.ThinkingConfigBetweenToolsParam{},
> 	},
> 	OutputConfig: anthropic.OutputConfigParam{
> 		Effort: anthropic.OutputConfigEffortHigh,
> 	},
> 	Messages: []anthropic.MessageParam{
> 		anthropic.NewUserMessage(anthropic.NewTextBlock("...")),
> 	},
> })
> ```
>
> **Java**
>
> ```java
> MessageCreateParams params = MessageCreateParams.builder()
>     .model(Model.CLAUDE_SONNET_5_5)
>     .maxTokens(4096L)
>     .thinking(ThinkingConfigBetweenTools.builder().build())
>     .outputConfig(OutputConfig.builder()
>         .effort(OutputConfig.Effort.HIGH)
>         .build())
>     .addUserMessage("...")
>     .build();
>
> client.messages().create(params);
> ```
>
> **PHP**
>
> ```php
> $client->messages->create(
>     model: Model::CLAUDE_SONNET_5_5,
>     maxTokens: 4096,
>     thinking: ThinkingConfigBetweenTools::with(),
>     outputConfig: OutputConfig::with(effort: Effort::HIGH),
>     messages: [['role' => 'user', 'content' => '...']],
> );
> ```
>
> **Ruby**
>
> ```ruby
> client.messages.create(
>   model: Anthropic::Model::CLAUDE_SONNET_5_5,
>   max_tokens: 4096,
>   thinking: Anthropic::ThinkingConfigBetweenTools.new,
>   output_config: { effort: Anthropic::OutputConfig::Effort::HIGH },
>   messages: [{ role: "user", content: "..." }]
> )
> ```
>
> **Rust**
>
> ```rust
> let params = MessageCreateParams::builder()
>     .model(Model::ClaudeSonnet5_5)
>     .max_tokens(4096)
>     .thinking(ThinkingConfigParam::between_tools())
>     .output_config(OutputConfig::new().effort(EffortLevel::High))
>     .messages([MessageParam::user("...")])
>     .build();
> client.messages().create(params).await?;
> ```

> **Claude Sonnet 5, Claude Sonnet 4.6, Claude Sonnet 4.5, Claude Sonnet 4, Claude Haiku 5.5, Claude Haiku 4.5:**
>
> Before, on a model such as Claude Sonnet 5:
>
> **cURL**
>
> ```bash
> curl https://api.anthropic.com/v1/messages \
>   -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
>   -H "anthropic-version: 2026-10-21" \
>   -H "content-type: application/json" \
>   -d '{
>     "model": "claude-sonnet-5",
>     "max_tokens": 4096,
>     "thinking": {"type": "disabled"},
>     "output_config": {"effort": "high"},
>     "messages": [{"role": "user", "content": "..."}]
>   }'
> ```
>
> **CLI**
>
> ```bash
> ant messages create \
>   --model claude-sonnet-5 \
>   --max-tokens 4096 \
>   --thinking '{type: disabled}' \
>   --output-config '{effort: high}' \
>   --message '{role: user, content: "..."}'
> ```
>
> **Python**
>
> ```python
> client.messages.create(
>     model="claude-sonnet-5",
>     max_tokens=4096,
>     thinking={"type": "disabled"},
>     output_config={"effort": "high"},
>     messages=[{"role": "user", "content": "..."}],
> )
> ```
>
> **TypeScript**
>
> ```typescript
> await client.messages.create({
>   model: "claude-sonnet-5",
>   max_tokens: 4096,
>   thinking: { type: "disabled" },
>   output_config: { effort: "high" },
>   messages: [{ role: "user", content: "..." }]
> });
> ```
>
> **C#**
>
> ```csharp
> await client.Messages.Create(new MessageCreateParams
> {
>     Model = Model.ClaudeSonnet5,
>     MaxTokens = 4096,
>     Thinking = new ThinkingConfigDisabled(),
>     OutputConfig = new() { Effort = Effort.High },
>     Messages = [new UserMessageParam { Content = "..." }],
> });
> ```
>
> **Go**
>
> ```go
> client.Messages.New(context.TODO(), anthropic.MessageNewParams{
> 	Model:     anthropic.ModelClaudeSonnet5,
> 	MaxTokens: 4096,
> 	Thinking: anthropic.ThinkingConfigParamUnion{
> 		OfDisabled: &anthropic.ThinkingConfigDisabledParam{},
> 	},
> 	OutputConfig: anthropic.OutputConfigParam{
> 		Effort: anthropic.OutputConfigEffortHigh,
> 	},
> 	Messages: []anthropic.MessageParam{
> 		anthropic.NewUserMessage(anthropic.NewTextBlock("...")),
> 	},
> })
> ```
>
> **Java**
>
> ```java
> MessageCreateParams params = MessageCreateParams.builder()
>     .model(Model.CLAUDE_SONNET_5)
>     .maxTokens(4096L)
>     .thinking(ThinkingConfigDisabled.builder().build())
>     .outputConfig(OutputConfig.builder()
>         .effort(OutputConfig.Effort.HIGH)
>         .build())
>     .addUserMessage("...")
>     .build();
>
> client.messages().create(params);
> ```
>
> **PHP**
>
> ```php
> $client->messages->create(
>     model: Model::CLAUDE_SONNET_5,
>     maxTokens: 4096,
>     thinking: ThinkingConfigDisabled::with(),
>     outputConfig: OutputConfig::with(effort: Effort::HIGH),
>     messages: [['role' => 'user', 'content' => '...']],
> );
> ```
>
> **Ruby**
>
> ```ruby
> client.messages.create(
>   model: Anthropic::Model::CLAUDE_SONNET_5,
>   max_tokens: 4096,
>   thinking: Anthropic::ThinkingConfigDisabled.new,
>   output_config: { effort: Anthropic::OutputConfig::Effort::HIGH },
>   messages: [{ role: "user", content: "..." }]
> )
> ```
>
> **Rust**
>
> ```rust
> let params = MessageCreateParams::builder()
>     .model(Model::ClaudeSonnet5)
>     .max_tokens(4096)
>     .thinking(ThinkingConfigParam::disabled())
>     .output_config(OutputConfig::new().effort(EffortLevel::High))
>     .messages([MessageParam::user("...")])
>     .build();
> client.messages().create(params).await?;
> ```

After, on Claude Sonnet 5.6:

**cURL**

```bash
curl https://api.anthropic.com/v1/messages \
  -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-sonnet-5-6",
    "max_tokens": 20000,
    "thinking": {"type": "adaptive"},
    "output_config": {"effort": "low"},
    "messages": [{"role": "user", "content": "..."}]
  }'
```

**CLI**

```bash
ant messages create \
  --model claude-sonnet-5-6 \
  --max-tokens 20000 \
  --thinking '{type: adaptive}' \
  --output-config '{effort: low}' \
  --message '{role: user, content: "..."}'
```

**Python**

```python
client.messages.create(
    model="claude-sonnet-5-6",
    max_tokens=20000,
    thinking={"type": "adaptive"},
    output_config={"effort": "low"},
    messages=[{"role": "user", "content": "..."}],
)
```

**TypeScript**

```typescript
await client.messages.create({
  model: "claude-sonnet-5-6",
  max_tokens: 20000,
  thinking: { type: "adaptive" },
  output_config: { effort: "low" },
  messages: [{ role: "user", content: "..." }]
});
```

**C#**

```csharp
await client.Messages.Create(new MessageCreateParams
{
    Model = Model.ClaudeSonnet5_6,
    MaxTokens = 20000,
    Thinking = new ThinkingConfigAdaptive(),
    OutputConfig = new() { Effort = Effort.Low },
    Messages = [new UserMessageParam { Content = "..." }],
});
```

**Go**

```go
client.Messages.New(context.TODO(), anthropic.MessageNewParams{
	Model:     anthropic.ModelClaudeSonnet5_6,
	MaxTokens: 20000,
	Thinking: anthropic.ThinkingConfigParamUnion{
		OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{},
	},
	OutputConfig: anthropic.OutputConfigParam{
		Effort: anthropic.OutputConfigEffortLow,
	},
	Messages: []anthropic.MessageParam{
		anthropic.NewUserMessage(anthropic.NewTextBlock("...")),
	},
})
```

**Java**

```java
MessageCreateParams params = MessageCreateParams.builder()
    .model(Model.CLAUDE_SONNET_5_6)
    .maxTokens(20000L)
    .thinking(ThinkingConfigAdaptive.builder().build())
    .outputConfig(OutputConfig.builder()
        .effort(OutputConfig.Effort.LOW)
        .build())
    .addUserMessage("...")
    .build();

client.messages().create(params);
```

**PHP**

```php
$client->messages->create(
    model: Model::CLAUDE_SONNET_5_6,
    maxTokens: 20000,
    thinking: ThinkingConfigAdaptive::with(),
    outputConfig: OutputConfig::with(effort: Effort::LOW),
    messages: [['role' => 'user', 'content' => '...']],
);
```

**Ruby**

```ruby
client.messages.create(
  model: Anthropic::Model::CLAUDE_SONNET_5_6,
  max_tokens: 20000,
  thinking: Anthropic::ThinkingConfigAdaptive.new,
  output_config: { effort: Anthropic::OutputConfig::Effort::LOW },
  messages: [{ role: "user", content: "..." }]
)
```

**Rust**

```rust
let params = MessageCreateParams::builder()
    .model(Model::ClaudeSonnet5_6)
    .max_tokens(20_000)
    .thinking(ThinkingConfigParam::adaptive())
    .output_config(OutputConfig::new().effort(EffortLevel::Low))
    .messages([MessageParam::user("...")])
    .build();
client.messages().create(params).await?;
```

Thinking takes time and uses output tokens. This table shows how much room to add at `low` effort for code that ran without thinking:

| Use case | Recommendation | Raise `max_tokens` by |
| --- | --- | --- |
| Coding, agents, and documents | Move to Claude Sonnet 5.6. | About 16,000 |
| Classifiers | Move to Claude Sonnet 5.6. | About 1,024 |
| Chat and support | Test first, because replies can start later. | About 1,024 |

If the new limit is greater than 21,333, the SDK requires you to [stream the response](../../build-with-claude/thinking/reference/configuration.md#long-requests).

If you need fast responses, try these options in order:

1. Use `low` effort.
2. If responses are still too slow, [prompt the model to think less](../../build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6.md#migrate-from-thinking-off). This can lower quality, especially on tasks that need reasoning.
3. Only if neither is fast enough, (**Claude Sonnet 5.5:** stay on Claude Sonnet 5.5 with thinking off.) (**Claude Sonnet 5, Claude Sonnet 4.6, Claude Sonnet 4.5, Claude Sonnet 4, Claude Haiku 5.5, Claude Haiku 4.5:** use Claude Sonnet 5.5, which [turns thinking off](../../build-with-claude/thinking/turn-off.md) with `"between_tools"` instead of `"disabled"`.)

### Thinking budgets return an error

*Applies to: Claude Sonnet 4.6, Claude Sonnet 4.5, Claude Sonnet 4, Claude Haiku 4.5*

Claude Sonnet 5.6 rejects `thinking: {"type": "enabled", "budget_tokens": N}` with a 400 error:

```text
"thinking.type.enabled" is not supported for this model. Use "thinking.type.adaptive" and "output_config.effort" to control thinking behavior.
```

Replace the budget with adaptive thinking and an effort level. There’s no fixed mapping from a budget to a level, so test two or three levels, starting at `medium`. To keep getting thinking text, also [ask for summaries](#show-thinking-text-or-progress-updates).

Before, on a model such as Claude Sonnet 4.6:

**cURL**

```bash
curl https://api.anthropic.com/v1/messages \
  -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-sonnet-4-6",
    "max_tokens": 16000,
    "thinking": {
      "type": "enabled",
      "budget_tokens": 10000
    },
    "messages": [
      {
        "role": "user",
        "content": "..."
      }
    ]
  }'
```

**CLI**

```bash
ant messages create \
  --model claude-sonnet-4-6 \
  --max-tokens 16000 \
  --thinking '{type: enabled, budget_tokens: 10000}' \
  --message '{role: user, content: "..."}'
```

**Python**

```python
client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=16000,
    thinking={"type": "enabled", "budget_tokens": 10000},
    messages=[{"role": "user", "content": "..."}],
)
```

**TypeScript**

```typescript
await client.messages.create({
  model: "claude-sonnet-4-6",
  max_tokens: 16000,
  thinking: { type: "enabled", budget_tokens: 10000 },
  messages: [{ role: "user", content: "..." }]
});
```

**C#**

```csharp
AnthropicClient client = new();

var parameters = new MessageCreateParams
{
    Model = Model.ClaudeSonnet4_6,
    MaxTokens = 16000,
    Thinking = new ThinkingConfigEnabled(budgetTokens: 10000),
    Messages = [new UserMessageParam { Content = "..." }]
};

var response = await client.Messages.Create(parameters);
Console.WriteLine(response);
```

**Go**

```go
client := anthropic.NewClient()

response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
	Model:     anthropic.ModelClaudeSonnet4_6,
	MaxTokens: 16000,
	Thinking:  anthropic.ThinkingConfigParamOfEnabled(10000),
	Messages: []anthropic.MessageParam{
		anthropic.NewUserMessage(anthropic.NewTextBlock("...")),
	},
})
if err != nil {
	log.Fatal(err)
}
fmt.Println(response)
```

**Java**

```java
AnthropicClient client = AnthropicOkHttpClient.fromEnv();

MessageCreateParams params = MessageCreateParams.builder()
    .model(Model.CLAUDE_SONNET_4_6)
    .maxTokens(16000L)
    .enabledThinking(10000L)
    .addUserMessage("...")
    .build();

Message response = client.messages().create(params);
IO.println(response);
```

**PHP**

```php
$client = new Client();

$message = $client->messages->create(
    maxTokens: 16000,
    messages: [['role' => 'user', 'content' => '...']],
    model: Model::CLAUDE_SONNET_4_6,
    thinking: ['type' => 'enabled', 'budgetTokens' => 10000],
);
```

**Ruby**

```ruby
client = Anthropic::Client.new

message = client.messages.create(
  model: Anthropic::Model::CLAUDE_SONNET_4_6,
  max_tokens: 16000,
  thinking: {
    type: "enabled",
    budget_tokens: 10000
  },
  messages: [
    { role: "user", content: "..." }
  ]
)
```

**Rust**

```rust
let params = MessageCreateParams::builder()
    .model(Model::ClaudeSonnet4_6)
    .max_tokens(16_000)
    .thinking(ThinkingConfigParam::enabled(10_000))
    .messages([MessageParam::user("...")])
    .build();
client.messages().create(params).await?;
```

After, on Claude Sonnet 5.6:

**cURL**

```bash
curl https://api.anthropic.com/v1/messages \
  -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-sonnet-5-6",
    "max_tokens": 16000,
    "thinking": {
      "type": "adaptive"
    },
    "output_config": {
      "effort": "medium"
    },
    "messages": [
      {
        "role": "user",
        "content": "..."
      }
    ]
  }'
```

**CLI**

```bash
ant messages create \
  --model claude-sonnet-5-6 \
  --max-tokens 16000 \
  --thinking '{type: adaptive}' \
  --output-config '{effort: medium}' \
  --message '{role: user, content: "..."}'
```

**Python**

```python
client.messages.create(
    model="claude-sonnet-5-6",
    max_tokens=16000,
    thinking={"type": "adaptive"},
    output_config={"effort": "medium"},  # or "max", "xhigh", "high", "low"
    messages=[{"role": "user", "content": "..."}],
)
```

**TypeScript**

```typescript
await client.messages.create({
  model: "claude-sonnet-5-6",
  max_tokens: 16000,
  thinking: { type: "adaptive" },
  output_config: { effort: "medium" }, // or "max", "xhigh", "high", "low"
  messages: [{ role: "user", content: "..." }]
});
```

**C#**

```csharp
AnthropicClient client = new();

var parameters = new MessageCreateParams
{
    Model = Model.ClaudeSonnet5_6,
    MaxTokens = 16000,
    Thinking = new ThinkingConfigAdaptive(),
    OutputConfig = new OutputConfig { Effort = Effort.Medium }, // or Max, Xhigh, High, Low
    Messages = [new UserMessageParam { Content = "..." }]
};

var response = await client.Messages.Create(parameters);
Console.WriteLine(response);
```

**Go**

```go
client := anthropic.NewClient()

response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
	Model:     anthropic.ModelClaudeSonnet5_6,
	MaxTokens: 16000,
	Thinking: anthropic.ThinkingConfigParamUnion{
		OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{},
	},
	OutputConfig: anthropic.OutputConfigParam{
		Effort: anthropic.OutputConfigEffortMedium, // or Max, Xhigh, High, Low
	},
	Messages: []anthropic.MessageParam{
		anthropic.NewUserMessage(anthropic.NewTextBlock("...")),
	},
})
if err != nil {
	log.Fatal(err)
}
fmt.Println(response)
```

**Java**

```java
AnthropicClient client = AnthropicOkHttpClient.fromEnv();

MessageCreateParams params = MessageCreateParams.builder()
    .model(Model.CLAUDE_SONNET_5_6)
    .maxTokens(16000L)
    .thinking(ThinkingConfigAdaptive.builder().build())
    .outputConfig(OutputConfig.builder()
        .effort(OutputConfig.Effort.MEDIUM) // or MAX, XHIGH, HIGH, LOW
        .build())
    .addUserMessage("...")
    .build();

Message response = client.messages().create(params);
IO.println(response);
```

**PHP**

```php
$client = new Client();

$message = $client->messages->create(
    maxTokens: 16000,
    messages: [['role' => 'user', 'content' => '...']],
    model: Model::CLAUDE_SONNET_5_6,
    thinking: ['type' => 'adaptive'],
    outputConfig: ['effort' => 'medium'], // or 'max', 'xhigh', 'high', 'low'
);
```

**Ruby**

```ruby
client = Anthropic::Client.new

message = client.messages.create(
  model: Anthropic::Model::CLAUDE_SONNET_5_6,
  max_tokens: 16000,
  thinking: {
    type: "adaptive"
  },
  output_config: {
    effort: "medium" # or "max", "xhigh", "high", "low"
  },
  messages: [
    { role: "user", content: "..." }
  ]
)
```

**Rust**

```rust
let params = MessageCreateParams::builder()
    .model(Model::ClaudeSonnet5_6)
    .max_tokens(16_000)
    .thinking(ThinkingConfigParam::adaptive())
    .output_config(OutputConfig::new().effort(EffortLevel::Medium)) // or Max, XHigh, High, Low
    .messages([MessageParam::user("...")])
    .build();
client.messages().create(params).await?;
```

### Responses can start with thinking blocks

Any response from Claude Sonnet 5.6 [can start with `thinking` blocks](whats-new-sonnet-5-6.md#responses-can-start-with-thinking-blocks). Check that your code handles them:

* **Read content blocks by `type`:** Code that reads `content[0].text` breaks when a `thinking` block comes first.
* **Send the blocks back:** In tool-use loops, [pass each `thinking` block back unchanged](../../build-with-claude/thinking/reference/blocks.md#send-thinking-blocks-back), including empty ones.
* **Check the stop reason:** Thinking is [billed as output](../../build-with-claude/thinking/pricing.md) and counts toward `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`). A response can stop with [`stop_reason: "max_tokens"`](../../build-with-claude/thinking-troubleshooting.md#the-response-stops-before-the-answer-is-done) before any text.

#### Show thinking text or progress updates

By default, a `thinking` block has a signature and no text. That hides the model’s reasoning and the [progress updates](../../build-with-claude/thinking/progress-updates.md) that it writes between tool calls. (**Claude Sonnet 5.5:** An interface that showed those updates with `between_tools` stops showing them.) (**Claude Sonnet 5, Claude Sonnet 4.6, Claude Sonnet 4.5, Claude Sonnet 4, Claude Haiku 5.5, Claude Haiku 4.5:** Your current model returns those updates in `text` blocks. On Claude Sonnet 5.6, an update longer than a sentence or two arrives in a `thinking` block, so your interface stops showing it.)

To get the text, set `display` (ruby: `display_`; csharp, go: `Display`) in your [thinking configuration](../../build-with-claude/thinking/reference/configuration.md#display-values) to one of these values:

* **`"updates"`:** Returns only a summary of each progress update. It requires the `thinking-display-updates-2026-08-18` beta header.
* **`"summarized"`:** Returns summaries of the reasoning along with the progress updates. (**Claude Sonnet 4.6, Claude Sonnet 4.5, Claude Sonnet 4, Claude Haiku 4.5:** This is your current model’s default.)

Then, render `text` blocks and non-empty `thinking` blocks in the order that they arrive. You can also [ask for progress updates](../../build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6.md#ask-for-progress-updates) in your prompt.

### Editing earlier turns returns an error by default

When you send a thinking block back, the API [checks that nothing before it has changed](whats-new-sonnet-5-6.md#editing-earlier-turns-returns-an-error-by-default): the system prompt, the tools, and every earlier message. By default, a request that fails this [prefix check](../../build-with-claude/preserved-thinking/prefix-checks.md#what-must-stay-the-same-and-why) returns a [“bound to a different conversation” 400 error](../../../api-reference/errors.md#thinking-block-bound-to-a-different-conversation).

Your current model [might accept the same request](../../build-with-claude/preserved-thinking/prefix-checks.md#models-with-a-possible-400-error) (Claude Sonnet 5.5, Claude Haiku 5.5), doesn’t run the check (Claude Sonnet 5, Claude Sonnet 4.6, Claude Sonnet 4.5, Claude Sonnet 4, Claude Haiku 4.5), so code that works there can still fail. Before you switch, make your conversations append-only:

1. [Check your code for edits](../../build-with-claude/preserved-thinking/prefix-checks.md#if-your-code-changes-the-system-prompt-tools-or-history). If a product such as the Claude Agent SDK manages your history, you [might have nothing to change](../../build-with-claude/preserved-thinking/prefix-checks.md#who-the-prefix-check-affects).
2. Replace each edit. For example, you can [change instructions or tools without an edit](../../build-with-claude/preserved-thinking/change-tools-or-instructions.md).
3. If an MCP server’s tool list can change, [pin the list](../../agents-and-tools/mcp-connector.md#pin-an-mcp-servers-tool-list-beta).
4. Test on Claude Sonnet 5.6, outside a batch. A [failing batch item](../../build-with-claude/preserved-thinking/fix-bound-to-a-different-conversation.md#batches-and-token-counting) returns no error by default, and the API can drop its failing blocks.

Some steps in this guide change your system prompt or tools. (**Claude Sonnet 5.5, Claude Haiku 5.5:** Make those changes in new conversations, because the check also covers your current model’s thinking blocks. If a running conversation needs an edit or already has one, finish it on your current model or [drop the failing blocks](#if-you-cant-avoid-an-edit).) (**Claude Sonnet 5, Claude Sonnet 4.6, Claude Sonnet 4.5, Claude Sonnet 4, Claude Haiku 4.5:** You can make those changes as you switch. If a conversation already holds blocks from a [model with preserved thinking](../../build-with-claude/preserved-thinking/prefix-checks.md#what-each-model-does-when-the-prefix-check-fails), also [drop the failing blocks](#if-you-cant-avoid-an-edit).)

#### If you can’t avoid an edit

Send the `thinking-binding-controls-2026-08-01` beta header, and set `prefix_mismatch_behavior` (java, php: `prefixMismatchBehavior`; csharp, go: `PrefixMismatchBehavior`) to `"drop_block"` until the conversation ends:

```json
{
  "model": "claude-sonnet-5-6",
  "max_tokens": 16000,
  "thinking": {
    "type": "adaptive",
    "block_binding": { "prefix_mismatch_behavior": "drop_block" }
  },
  "messages": [{ "role": "user", "content": "..." }]
}
```

The API drops the failing thinking blocks and lists them in the response’s top-level `input_transformations` (java, php: `inputTransformations`; csharp, go: `InputTransformations`) array. Treat `"drop_block"` as a stopgap, because [dropping blocks can raise output tokens](../../build-with-claude/preserved-thinking/fix-bound-to-a-different-conversation.md#what-dropping-thinking-costs).

### Forced tool use is not supported

*Applies to: Claude Sonnet 5, Claude Sonnet 4.6, Claude Sonnet 4.5, Claude Sonnet 4, Claude Haiku 5.5, Claude Haiku 4.5*

Claude Sonnet 5.6 rejects a `tool_choice` (java, php: `toolChoice`; csharp, go: `ToolChoice`) of type `any` or `tool` with a 400 error, including on the [token counting](../../build-with-claude/token-counting.md) endpoint:

```text
tool_choice: type "tool" and "any" are not supported for this model.
```

To replace forced tool use, follow these steps:

1. Send `tool_choice: {"type": "auto"}`. The model can then answer without calling the tool, so handle that case in your code.
2. Say in the prompt when to use the tool.
3. Mark the tool `strict: true`, and set `additionalProperties: false` on every object in its schema. [Strict tool use](../../agents-and-tools/tool-use/strict-tool-use.md) supports a [subset of JSON Schema](../../build-with-claude/structured-outputs/schema-rules.md#json-schema-limitations).
4. For the strict tool, update your [schema keywords](#most-nonstandard-schema-keywords-return-an-error) and [response handling](#structured-outputs-have-a-new-stop-reason-for-rare-schema-mismatches).

Before, on a model such as Claude Sonnet 5:

**cURL**

```bash
curl https://api.anthropic.com/v1/messages \
  -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-sonnet-5",
    "max_tokens": 1024,
    "tools": [{
      "name": "get_weather",
      "description": "Get the current weather in a given location",
      "input_schema": {
        "type": "object",
        "properties": {
          "location": {
            "type": "string",
            "description": "The city and state, e.g. San Francisco, CA"
          }
        },
        "required": ["location"],
        "additionalProperties": false
      }
    }],
    "tool_choice": {"type": "tool", "name": "get_weather"},
    "messages": [{"role": "user", "content": "What is the weather in Paris?"}]
  }'
```

**CLI**

```bash
ant messages create <<'YAML'
model: claude-sonnet-5
max_tokens: 1024
tools:
  - name: get_weather
    description: Get the current weather in a given location
    input_schema:
      type: object
      properties:
        location:
          type: string
          description: The city and state, e.g. San Francisco, CA
      required: [location]
      additionalProperties: false
tool_choice:
  type: tool
  name: get_weather
messages:
  - role: user
    content: What's the weather in Paris?
YAML
```

**Python**

```python
client.messages.create(
    model="claude-sonnet-5",
    max_tokens=1024,
    tools=tools,
    tool_choice={"type": "tool", "name": "get_weather"},
    messages=[{"role": "user", "content": "What's the weather in Paris?"}],
)
```

**TypeScript**

```typescript
await client.messages.create({
  model: "claude-sonnet-5",
  max_tokens: 1024,
  tools,
  tool_choice: { type: "tool", name: "get_weather" },
  messages: [{ role: "user", content: "What's the weather in Paris?" }]
});
```

**C#**

```csharp
await client.Messages.Create(new MessageCreateParams
{
    Model = Model.ClaudeSonnet5,
    MaxTokens = 1024,
    Tools = [.. tools],
    ToolChoice = new ToolChoiceTool { Name = "get_weather" },
    Messages = [new UserMessageParam { Content = "What's the weather in Paris?" }],
});
```

**Go**

```go
client.Messages.New(context.TODO(), anthropic.MessageNewParams{
	Model:      anthropic.ModelClaudeSonnet5,
	MaxTokens:  1024,
	Tools:      tools,
	ToolChoice: anthropic.ToolChoiceParamOfTool("get_weather"),
	Messages: []anthropic.MessageParam{
		anthropic.NewUserMessage(anthropic.NewTextBlock("What's the weather in Paris?")),
	},
})
```

**Java**

```java
MessageCreateParams params = MessageCreateParams.builder()
    .model(Model.CLAUDE_SONNET_5)
    .maxTokens(1024L)
    .tools(tools)
    .toolChoice(ToolChoiceTool.of("get_weather"))
    .addUserMessage("What's the weather in Paris?")
    .build();

client.messages().create(params);
```

**PHP**

```php
$client->messages->create(
    model: Model::CLAUDE_SONNET_5,
    maxTokens: 1024,
    tools: $tools,
    toolChoice: ToolChoiceTool::with(name: 'get_weather'),
    messages: [['role' => 'user', 'content' => "What's the weather in Paris?"]],
);
```

**Ruby**

```ruby
client.messages.create(
  model: Anthropic::Model::CLAUDE_SONNET_5,
  max_tokens: 1024,
  tools: tools,
  tool_choice: Anthropic::ToolChoiceTool.new(name: "get_weather"),
  messages: [{ role: "user", content: "What's the weather in Paris?" }]
)
```

**Rust**

```rust
let params = MessageCreateParams::builder()
    .model(Model::ClaudeSonnet5)
    .max_tokens(1024)
    .tools(tools)
    .tool_choice(ToolChoice::tool("get_weather"))
    .messages([MessageParam::user("What's the weather in Paris?")])
    .build();
client.messages().create(params).await?;
```

After, on Claude Sonnet 5.6:

**cURL**

```bash
# turn on strict tool use
curl https://api.anthropic.com/v1/messages \
  -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-sonnet-5-6",
    "max_tokens": 1024,
    "tools": [{
      "name": "get_weather",
      "description": "Get the current weather in a given location",
      "input_schema": {
        "type": "object",
        "properties": {
          "location": {
            "type": "string",
            "description": "The city and state, e.g. San Francisco, CA"
          }
        },
        "required": ["location"],
        "additionalProperties": false
      },
      "strict": true
    }],
    "tool_choice": {"type": "auto"},
    "messages": [{
      "role": "user",
      "content": "What is the weather in Paris? Use the get_weather tool."
    }]
  }'
```

**CLI**

```bash
ant messages create <<'YAML'
model: claude-sonnet-5-6
max_tokens: 1024
tools:
  - name: get_weather
    description: Get the current weather in a given location
    input_schema:
      type: object
      properties:
        location:
          type: string
          description: The city and state, e.g. San Francisco, CA
      required: [location]
      additionalProperties: false
    # turn on strict tool use
    strict: true
tool_choice:
  type: auto
messages:
  - role: user
    content: What's the weather in Paris? Use the get_weather tool.
YAML
```

**Python**

```python
client.messages.create(
    model="claude-sonnet-5-6",
    max_tokens=1024,
    # turn on strict tool use
    tools=[{**tool, "strict": True} for tool in tools],
    tool_choice={"type": "auto"},
    messages=[
        {
            "role": "user",
            "content": "What's the weather in Paris? Use the get_weather tool.",
        }
    ],
)
```

**TypeScript**

```typescript
await client.messages.create({
  model: "claude-sonnet-5-6",
  max_tokens: 1024,
  // turn on strict tool use
  tools: tools.map((tool) => ({ ...tool, strict: true })),
  tool_choice: { type: "auto" },
  messages: [
    {
      role: "user",
      content: "What's the weather in Paris? Use the get_weather tool."
    }
  ]
});
```

**C#**

```csharp
await client.Messages.Create(new MessageCreateParams
{
    Model = Model.ClaudeSonnet5_6,
    MaxTokens = 1024,
    // turn on strict tool use
    Tools = [.. tools.Select(tool => tool with { Strict = true })],
    ToolChoice = new ToolChoiceAuto(),
    Messages =
    [
        new UserMessageParam
        {
            Content = "What's the weather in Paris? Use the get_weather tool.",
        },
    ],
});
```

**Go**

```go
// turn on strict tool use
var strictTools []anthropic.ToolUnionParam
for _, tool := range tools {
	strictTool := *tool.OfTool
	strictTool.Strict = anthropic.Bool(true)
	strictTools = append(strictTools, anthropic.ToolUnionParam{OfTool: &strictTool})
}
client.Messages.New(context.TODO(), anthropic.MessageNewParams{
	Model:      anthropic.ModelClaudeSonnet5_6,
	MaxTokens:  1024,
	Tools:      strictTools,
	ToolChoice: anthropic.ToolChoiceUnionParam{OfAuto: &anthropic.ToolChoiceAutoParam{}},
	Messages: []anthropic.MessageParam{
		anthropic.NewUserMessage(
			anthropic.NewTextBlock("What's the weather in Paris? Use the get_weather tool."),
		),
	},
})
```

**Java**

```java
MessageCreateParams params = MessageCreateParams.builder()
    .model(Model.CLAUDE_SONNET_5_6)
    .maxTokens(1024L)
    // turn on strict tool use
    .tools(tools.stream()
        .map(tool -> tool.tool()
            .map(customTool -> customTool.toBuilder()
                .strict(true)
                .build())
            .map(ToolUnion::ofTool)
            .orElse(tool))
        .toList())
    .toolChoice(ToolChoiceAuto.builder().build())
    .addUserMessage("What's the weather in Paris? Use the get_weather tool.")
    .build();

client.messages().create(params);
```

**PHP**

```php
$client->messages->create(
    model: Model::CLAUDE_SONNET_5_6,
    maxTokens: 1024,
    // turn on strict tool use
    tools: array_map(fn (Tool $tool) => $tool->withStrict(true), $tools),
    toolChoice: ToolChoiceAuto::with(),
    messages: [
        [
            'role' => 'user',
            'content' => "What's the weather in Paris? Use the get_weather tool.",
        ],
    ],
);
```

**Ruby**

```ruby
client.messages.create(
  model: Anthropic::Model::CLAUDE_SONNET_5_6,
  max_tokens: 1024,
  # turn on strict tool use
  tools: tools.map { |tool| tool.merge(strict: true) },
  tool_choice: Anthropic::ToolChoiceAuto.new,
  messages: [
    { role: "user", content: "What's the weather in Paris? Use the get_weather tool." }
  ]
)
```

**Rust**

```rust
let question = MessageParam::user("What's the weather in Paris? Use the get_weather tool.");
let params = MessageCreateParams::builder()
    .model(Model::ClaudeSonnet5_6)
    .max_tokens(1024)
    // turn on strict tool use
    .tools(tools.map(|tool| tool.strict(true)))
    .tool_choice(ToolChoice::auto())
    .messages([question])
    .build();
client.messages().create(params).await?;
```

In your own request, set an effort level and [leave room for thinking](#thinking-cant-be-disabled), or the response can stop before the tool call. Set `strict: true` only on tools that need it. The MCP, computer use, and browser use toolsets don’t accept it.

### Sampling parameters return an error

*Applies to: Claude Sonnet 4.6, Claude Sonnet 4.5, Claude Sonnet 4, Claude Haiku 4.5*

Claude Sonnet 5.6 returns a 400 error if the request body has `temperature`, `top_p`, or `top_k`, even at their default values. Remove them, and guide the model with your prompt instead. API versions before `2026-10-21` return the error only for a non-default value, or for `temperature` and `top_p` together.

### Prefill returns an error

*Applies to: Claude Sonnet 4.5, Claude Sonnet 4, Claude Haiku 4.5*

Claude Sonnet 5.6 rejects a prefilled last assistant turn with a 400 error:

```text
This model does not support assistant message prefill. The conversation must end with a user message.
```

Replace each prefill according to what it was for:

* **Output format:** Use [structured outputs](../../build-with-claude/structured-outputs.md), and update your [schema keywords](#most-nonstandard-schema-keywords-return-an-error) and [response handling](#structured-outputs-have-a-new-stop-reason-for-rare-schema-mismatches). For classification, you can use tools with enum fields instead.
* **Preambles:** Ask in the system prompt for a direct answer.
* **Unwanted refusals:** Clear instructions in the user message are usually enough.
* **Continuations:** Move them to the user message, for example “Your previous response was interrupted and ended with `[previous_response]`. Continue from where you left off.”
* **Context reminders:** Put them in the user turn.

### Structured outputs have a new stop reason for rare schema mismatches

A response that doesn’t match your schema can have the stop reason `schema_enforcement_failed`, which your current model doesn’t return. Amazon Bedrock returns an error instead. This applies to [structured outputs](../../build-with-claude/structured-outputs.md) and [strict tool use](../../agents-and-tools/tool-use/strict-tool-use.md). To learn more, see [Troubleshooting structured outputs](../../build-with-claude/structured-outputs/troubleshooting.md#the-stop-reason-is-schema_enforcement_failed).

Update your requests:

* **Allow for missing values:** If the schema requires a value that your source text lacks, the model can make one up or fail to match the schema. Allow `null` for that value, such as with a `{"type": "null"}` branch in `anyOf`. Asking for `null` in your prompt isn’t enough.
* **Leave room in `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`):** A response can use more output tokens than it returns. Allow about twice the output that you expect, including thinking.

Then, move to the [latest version of your SDK](../../cli-sdks-libraries/overview.md#latest-versions), and update the code that reads responses:

* **Check the stop reason first:** Use a JSON output only at `end_turn`, and run tool calls only at `tool_use`.
* **Handle `schema_enforcement_failed`:** Discard the response, and retry a limited number of times.
* **Read JSON from the last `text` block:** An earlier block can hold unfinished JSON.
* **Read values by key:** Fields might not follow your schema’s order.
* **Catch parse errors:** In Python and TypeScript, `client.messages.parse()` can raise a JSON error.
* **Retry 429 and 529 errors:** The API can return them when it [compiles a JSON output schema](../../build-with-claude/structured-outputs/schema-rules.md#schema-compilation).

If you stream, make two more changes:

* **Raise short idle timeouts:** Output arrives in larger pieces, with up to 30 seconds between events.
* **Discard unfinished tool calls:** If a call has no `content_block_stop` event, don’t run it or send it back. That stream can end with an `error` event.

### Most nonstandard schema keywords return an error

With structured outputs or strict tools, most [keywords that aren’t part of JSON Schema](whats-new-sonnet-5-6.md#most-nonstandard-schema-keywords-return-an-error) return a 400 error. Remove them, and replace `nullable` with an `anyOf` that lists the original schema and `{"type": "null"}`. Changing a tool’s schema in a running conversation [counts as an edit](#editing-earlier-turns-returns-an-error-by-default).

The other [JSON Schema limitations](../../build-with-claude/structured-outputs/schema-rules.md#json-schema-limitations) still apply, but the [complexity limits](../../build-with-claude/structured-outputs/schema-rules.md#explicit-limits) are higher than on Claude 5.5 and earlier models. A request can have 256 strict tools instead of 20, and the limits on optional and union-type parameters don’t apply.

### The `output_format` parameter can return an error

*Applies to: Claude Sonnet 4.5, Claude Haiku 4.5*

The deprecated `output_format` parameter returns a 400 error without the `structured-outputs-2025-11-13` beta header. [Move its value](../../build-with-claude/structured-outputs.md#migrate-from-the-beta) to `output_config.format` (ruby: `output_config.format_`; java, php: `outputConfig.format`; csharp, go: `OutputConfig.Format`).

### Computer use requires the toolset

Claude Sonnet 5.6 supports [computer use](../../agents-and-tools/tool-use/computer-use-tool.md) through the `computer_toolset_20260801` toolset and returns a 400 error for every earlier tool version. (**Claude Sonnet 5.5, Claude Haiku 5.5:** This [affects code on Amazon Bedrock](whats-new-sonnet-5-6.md#computer-use-requires-the-toolset), where your current model accepts `computer_20251124`.)

To move from an earlier version, follow these steps:

1. Replace the tool with the toolset, and remove the tool’s beta header.
2. [Update your request and agent loop](../../agents-and-tools/tool-use/computer-use-tool.md#migrate-from-computer_20251124). With the toolset, Claude can send several actions in one turn.
3. Remove any `fine-grained-tool-streaming-2025-05-14` beta header, which returns a 400 error with the toolset. Instead, set `eager_input_streaming: true` on each user-defined tool that needs it.

### Earlier tool versions need an update

*Applies to: Claude Sonnet 4*

Claude Sonnet 5.6 accepts only the `text_editor_20250728` version of the [text editor tool](../../agents-and-tools/tool-use/text-editor-tool.md). Name the tool `str_replace_based_edit_tool`, and remove any code for the `undo_edit` command. If you use code execution, also [upgrade to `code_execution_20260521`](../../agents-and-tools/tool-use/code-execution-tool.md#upgrade-to-latest-tool-version).

### The advisor tool accepts fewer advisors

*Applies to: Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5, Claude Haiku 4.5*

With the [advisor tool](../../agents-and-tools/tool-use/advisor-tool.md), which is in beta, Claude Sonnet 5.6 [accepts only these advisors](whats-new-sonnet-5-6.md#the-advisor-tool-accepts-fewer-advisors):

* Claude Mythos 5.2, Claude Mythos 5.1, Claude Mythos 5
* Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5
* Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5
* Claude Sonnet 5.6 itself

Replace any other advisor, such as Claude Sonnet 5.5 or Claude Opus 4.8, or the request returns a 400 error. The advice comes back encrypted in an `advisor_redacted_result` block, so your code can’t read it.

### Some MCP server names return an error

With the [MCP connector](../../agents-and-tools/mcp-connector.md), Claude Sonnet 5.6 [rejects a server name](whats-new-sonnet-5-6.md#some-mcp-server-names-return-an-error) that’s empty, is too long, or contains an unsupported character, such as the colon in `localhost:8080`. The 400 error gives the limits. Short names made of ASCII letters, digits, hyphens, and underscores, such as `example-mcp`, need no change. To test other names, send Claude Sonnet 5.6 a request that lists those servers.

To fix a rejected name, rename the server in `mcp_servers` (java, php: `mcpServers`; csharp: `McpServers`; go: `MCPServers`) and `tools` (csharp, go: `Tools`). In a running conversation, also update the `server_name` (java, php: `serverName`; csharp, go: `ServerName`) of each `mcp_tool_use` block that you send back. Because that edits earlier turns, [use `"drop_block"`](#if-you-cant-avoid-an-edit) until the conversation ends.

### Extended batch output isn’t available

*Applies to: Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5*

The `output-300k-2026-03-24` beta header [doesn’t raise Claude Sonnet 5.6’s output limit](whats-new-sonnet-5-6.md#extended-batch-output-isnt-available). In [batch requests](../../build-with-claude/batch-processing.md#extended-output-beta), keep `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) at 128,000 or less, and split longer output across requests. Otherwise, the API creates the batch, but each request over the limit gets an `errored` result.

### Responses can stop at the context window limit

*Applies to: Claude Sonnet 4*

When a response fills the context window, Claude Sonnet 5.6 stops with `model_context_window_exceeded`. Add that value to the code that [handles stop reasons](../../build-with-claude/handling-stop-reasons.md).

### Google Cloud regional endpoints don’t serve the model

*Applies to: Claude Sonnet 4.6, Claude Sonnet 4.5, Claude Sonnet 4, Claude Haiku 4.5*

On Claude Models on Google Cloud (Google managed), regional endpoints don’t serve Claude Sonnet 5.6. Use a [global or multi-region endpoint](../../build-with-claude/google-cloud/google-managed.md#global-multi-region-and-regional-endpoints).

## Other changes

These changes can affect your application even when every request succeeds:

* **Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6:** **Default effort:** A request that sets no effort level runs at `medium`, down from `high`. Set `high` to stay at that level, or [test several levels](#recommended-changes).

* **Thinking summaries:** Each summary [arrives only after the reasoning ends](../../build-with-claude/thinking/reference/blocks.md#summaries-that-dont-stream). If you stream summaries, [show progress another way](../../build-with-claude/thinking/reference/blocks.md#show-progress-while-claude-thinks) or replace them with [thinking titles](../../build-with-claude/thinking/titles.md), which are in beta. If you use LiteLLM or a client that waits for text, [avoid timeouts while Claude thinks](../../build-with-claude/thinking/reference/blocks.md#avoid-timeouts-while-claude-thinks).

* **Model switches:** When a router, rollback, or fallback [moves a conversation to another model](../../build-with-claude/preserved-thinking.md#switch-models-and-back), keep sending the full history. The API drops the thinking blocks that the target model can’t read, and doesn’t bill for them.

  * **To Claude Sonnet 5.6:** Reasoning carries over only from Claude Sonnet 5.5 or earlier, Claude Opus 5.5 or earlier, and Claude Haiku 5.5 or earlier.
  * **From Claude Sonnet 5.6:** Reasoning carries over only to Claude Opus 5.6. If the conversation returns, Claude Sonnet 5.6 reads its own blocks again.

* **Claude Sonnet 5, Claude Sonnet 4.6, Claude Sonnet 4.5, Claude Sonnet 4, Claude Haiku 4.5:** **Accounts:** Claude Sonnet 5.6’s thinking blocks [work only in the account that produced them](../../build-with-claude/preserved-thinking.md#accounts-and-cloud-platforms) or in a linked account. In any other account, the API drops them, so replay each stored conversation through its original account.

* **Context editing:** Unlike Claude 5.5 and earlier models, Claude Sonnet 5.6 gets no warning before [`clear_tool_uses_20250919`](../../build-with-claude/context-editing.md) clears old tool results. The model might then fetch them again. Both Claude Sonnet 5.5 and Claude Sonnet 5.6 can make up cleared values. [Check that your agent keeps the results it needs](../../build-with-claude/context-editing.md#using-with-the-memory-tool).
* **Removed tools:** Dropping a tool from the request mid-conversation [counts as an edit](#editing-earlier-turns-returns-an-error-by-default). Even when that returns no error, Claude Sonnet 5.6 might keep calling the tool. Instead, [remove the tool with a `tool_removal` block](../../build-with-claude/preserved-thinking/change-tools-or-instructions.md#add-remove-or-turn-off-tools), which is in beta.
* **Token counts:** The API can add a different number of tokens for your system prompt and tools, so compare token usage on a few whole requests. (**Claude Sonnet 5.5, Claude Sonnet 5, Claude Haiku 5.5:** The tokenizer is the same as your current model’s.)

* **Claude Sonnet 5.5:** **Rate limits:** On the Claude API, Claude Sonnet 5.6 shares its [rate limits](../../../api-reference/rate-limits.md) with Claude Sonnet 5.5, including any custom limits. It has its own [ramp limit](../../../api-reference/rate-limits.md#ramp-limits), so move heavy traffic gradually.

### Changes from earlier releases

*Applies to: Claude Sonnet 5, Claude Sonnet 4.6, Claude Sonnet 4.5, Claude Sonnet 4, Claude Haiku 4.5*

Claude Sonnet 5.6 also includes these changes from models released after yours:

* **Claude Sonnet 4.6, Claude Sonnet 4.5, Claude Sonnet 4, Claude Haiku 4.5:** **Tokenizer:** The same text produces about 30 percent more tokens, depending on the content. Revisit `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) and your cost estimates.

* **Claude Sonnet 4.6, Claude Sonnet 4.5, Claude Sonnet 4, Claude Haiku 4.5:** **Images:** The [limits for each image](../../build-with-claude/vision.md#resolution-and-token-cost) rise from 1,568 to 2,576 pixels on the long edge, and from 1,568 to 4,784 visual tokens.

  * **Cost:** A 2,000×1,500 image uses about 2.5 times as many tokens.
  * **Coordinates:** If you [rescale point or bounding-box coordinates](../../build-with-claude/vision-coordinates.md#rescale-coordinates-when-you-cannot-pre-resize), use the higher limits. The lower ones can give wrong coordinates with no error.

* **Claude Sonnet 4.6, Claude Sonnet 4.5, Claude Sonnet 4, Claude Haiku 4.5:** **Priority Tier:** Claude Sonnet 5.6 doesn’t support [Priority Tier](../../../api-reference/service-tiers.md#supported-models). If you have a commitment, plan capacity without it.
* **Claude Sonnet 4.5, Claude Sonnet 4, Claude Haiku 4.5:** **Tool input:** Tool call arguments can be escaped differently, so read them with a standard JSON parser. (**Claude Sonnet 4:** String values also keep their trailing newlines, so check code that needs an exact match.)
* **Claude Sonnet 4.5, Claude Sonnet 4, Claude Haiku 4.5:** **Context and output:** The [context window and output limit](overview.md) are larger. Thinking from earlier turns [stays in context](../../build-with-claude/thinking/reference/context-and-caching.md#blocks-kept-by-model) and is billed as input, so long conversations can cost more.
* **Claude Sonnet 5, Claude Sonnet 4.6, Claude Sonnet 4.5, Claude Sonnet 4, Claude Haiku 4.5:** **Prompt caching:** The [minimum cacheable prompt](../../build-with-claude/prompt-caching.md#cache-limitations) drops from 1,024 (Claude Sonnet 5, Claude Sonnet 4.6, Claude Sonnet 4.5, Claude Sonnet 4), 4,096 (Claude Haiku 4.5) to 512 tokens, so you can cache shorter prompts.
* **Claude Sonnet 5, Claude Sonnet 4.6, Claude Sonnet 4.5, Claude Sonnet 4, Claude Haiku 4.5:** **Mid-conversation changes:** Partway through a conversation, you can [add system messages](../../build-with-claude/mid-conversation-system-messages.md) and, in beta, [change tools](../../build-with-claude/mid-conversation-system-messages.md#mid-conversation-tool-changes).

### Refusals and fallback

Claude Sonnet 5.6’s safety classifiers can refuse requests that your current model answers. Check for `stop_reason: "refusal"` before you read the content. The response’s `stop_details` (java, php: `stopDetails`; csharp, go: `StopDetails`) can name one of these [refusal categories](../../build-with-claude/refusals-and-fallback/reference/categories.md). If you opt in to default fallback, the category determines which model retries the request:

| Category | Meaning | Default fallback |
| --- | --- | --- |
| `"cyber"` | The request could enable cyber harm, such as malware or exploit development. | Claude Sonnet 5 |
| `"cryptanalysis"` | The request could help with research aimed at breaking widely used cryptography. [Benign research in math and related fields](../../build-with-claude/refusals-and-fallback/reference/categories.md#math-research-refusals) can also trigger this category. | Claude Sonnet 5.5 |
| `"bio"` | The request could enable biological harm, such as dangerous lab methods. | Claude Sonnet 5.5 |
| `"frontier_llm"` | The request might involve work that could speed up frontier AI development. | Claude Sonnet 5 |
| `"reasoning_extraction"` | The request asks the model to reproduce its internal reasoning in the response text. | None |
| `"general_harms"` | The request falls under another usage-policy area. Benign work can also trigger this category. | None |

For background on `"frontier_llm"` refusals, see Anthropic’s [post on AI research safeguards](../../../news/2026/expanding-safeguards-ai-research.md).

**Claude Sonnet 5.5:** Your current model has no `"cryptanalysis"` category and no default fallback for `"bio"`. If your code branches on the category, add `"cryptanalysis"`.

You can retry a refused request on another model in two ways:

* **On the server:** To use the default fallback, send `fallbacks: "default"` and the `server-side-fallback-2026-07-01` beta header. [Server-side fallback](../../build-with-claude/refusals-and-fallback/server-side-fallback.md) is in beta on [the platforms that support it](../../build-with-claude/refusals-and-fallback/server-side-fallback.md#availability). The fallback model must also accept the request. For example, Claude Sonnet 5 doesn’t accept mid-conversation tool changes.
* **In your client:** Use the [SDK middleware](../../build-with-claude/refusals-and-fallback/client-side-fallback.md) or [your own retry](../../build-with-claude/refusals-and-fallback/examples/retrying-refused-request-another-model.md).

If you name your own fallback models or redeem a [fallback credit](../../build-with-claude/fallback-credit.md) on your own retry, the permitted models are `claude-sonnet-5-5` and `claude-sonnet-5`. A `general_harms` or `reasoning_extraction` refusal stands even if you name fallback models. For `reasoning_extraction`, [change the prompt](../../build-with-claude/refusals-and-fallback/reference/categories.md#reasoning-extraction) instead. For costs, see [Refusals and fallback pricing](../../build-with-claude/refusals-and-fallback/pricing.md).

Some kinds of work need extra care:

* **Life sciences:** The model has a [broader biology safeguard](whats-new-sonnet-5-6.md#refusals-and-fallback) than Claude Sonnet 5.5. If your organization’s work gets `"bio"` refusals on the Claude API, apply to the [Life Sciences Verification Program](../../../news/2026/life-sciences-verification-program.md).
* **Security:** If legitimate security work gets `"cyber"` refusals, apply to the [Cyber Verification Program](../../../help/safeguards/cyber-verification-program.md). The program doesn’t lift cryptography refusals.
* **Cryptography and math research:** Claude Sonnet 5.6 can refuse [research in cryptography, math, and theoretical computer science](../../build-with-claude/refusals-and-fallback/reference/categories.md#math-research-refusals) that might indirectly help break deployed cryptography. This includes some benign research that seems unrelated to cryptography. These refusals have the `"cryptanalysis"` category, so default fallback retries them on Claude Sonnet 5.5.

## Recommended changes

These changes help you get the best results for your cost:

* **Test several effort levels:** Compare quality and cost on your own tasks, because a level might not produce the same amount of thinking as on other models.

  * Start with `output_config.effort` (java, php: `outputConfig.effort`; csharp, go: `OutputConfig.Effort`) at `medium` (the default), or at `low` if your code ran without thinking.
  * Of the [five effort levels](../../build-with-claude/effort.md#recommended-effort-levels), try `max` last. It can use many more tokens without a better result, or reach `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) and return no text.
  * To change the level mid-conversation, use per-message effort, which is in beta on [supported platforms](../../build-with-claude/effort-per-message.md#availability).

* **Review your prompts:** Instructions that you wrote for another model can work differently on this one.

  * Check them against [Prompting Claude Sonnet 5.6](../../build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6.md). (**Claude Sonnet 4:** Also apply [Prompting best practices](../../build-with-claude/prompt-engineering/claude-prompting-best-practices.md).)
  * Remove [instructions to write out reasoning](../../build-with-claude/refusals-and-fallback/reference/categories.md#reasoning-extraction), such as in `<thinking>` tags. They can cause a `"reasoning_extraction"` refusal.
  * Ask for a timeline if you need one, and say who will do the work. When you give the model a task, its [time estimates](whats-new-sonnet-5-6.md#the-api-adds-the-models-speed-to-the-system-prompt) usually assume that it does the work itself.

* **Claude Sonnet 4.5, Claude Sonnet 4, Claude Haiku 4.5:** **Remove beta headers:** Claude Sonnet 5.6 doesn’t need some headers that your code might send.

  * Remove `context-1m-2025-08-07`. (**Claude Sonnet 4:** Also remove `output-128k-2025-02-19` and `token-efficient-tools-2025-02-19`.)
  * Remove `interleaved-thinking-2025-05-14`. Adaptive thinking runs between tool calls automatically.
  * Replace `fine-grained-tool-streaming-2025-05-14` with [`eager_input_streaming: true`](../../agents-and-tools/tool-use/fine-grained-tool-streaming.md) on each user-defined tool that needs it. With a computer use or browser use toolset, the header returns a 400 error.

## Migration checklist

**Claude Sonnet 5.5:** Other starting models need more steps than Claude Sonnet 5.5, so select yours under **Migrating from**.

**Claude Sonnet 5.5, Claude Haiku 5.5:** If a step changes your system prompt or tools, apply it [in new conversations](#editing-earlier-turns-returns-an-error-by-default).

**Claude Sonnet 5.5:** To migrate to Claude Sonnet 5.6, make these changes:

**Claude Sonnet 5:** To migrate to Claude Sonnet 5.6, make these changes:

**Claude Sonnet 4.6:** To migrate to Claude Sonnet 5.6, make these changes:

**Claude Sonnet 4.5:** To migrate to Claude Sonnet 5.6, make these changes:

**Claude Sonnet 4:** To migrate to Claude Sonnet 5.6, make these changes:

**Claude Haiku 5.5:** To migrate to Claude Sonnet 5.6, make these changes:

**Claude Haiku 4.5:** To migrate to Claude Sonnet 5.6, make these changes:

* [Update the model ID](#update-the-model-id), and check that your platform, deployment, region, SDK, and any gateway support it.
* [Move code that runs without thinking](#thinking-cant-be-disabled) to adaptive thinking at `low` effort, and [raise its output limit](#thinking-cant-be-disabled).

* **Claude Sonnet 4.6, Claude Sonnet 4.5, Claude Sonnet 4, Claude Haiku 4.5:** [Replace thinking budgets](#thinking-budgets-return-an-error) with an effort level.

* [Handle thinking blocks](#responses-can-start-with-thinking-blocks) in responses.
* [Set the thinking display](#show-thinking-text-or-progress-updates) if you show thinking text or the text between tool calls.
* [Keep earlier turns, the system prompt, and tools unchanged](#editing-earlier-turns-returns-an-error-by-default) if you send thinking blocks back.

* **Claude Sonnet 5, Claude Sonnet 4.6, Claude Sonnet 4.5, Claude Sonnet 4, Claude Haiku 5.5, Claude Haiku 4.5:** [Replace forced tool use](#forced-tool-use-is-not-supported) with `auto` and strict tools.
* **Claude Sonnet 4.6, Claude Sonnet 4.5, Claude Sonnet 4, Claude Haiku 4.5:** [Remove sampling parameters](#sampling-parameters-return-an-error), such as `temperature`.
* **Claude Sonnet 4.5, Claude Sonnet 4, Claude Haiku 4.5:** [Replace assistant prefills](#prefill-returns-an-error).

* [Handle output that fails your schema](#structured-outputs-have-a-new-stop-reason-for-rare-schema-mismatches) if you use structured outputs or strict tools.
* [Remove nonstandard keywords](#most-nonstandard-schema-keywords-return-an-error) from those schemas.

* **Claude Sonnet 4.5, Claude Haiku 4.5:** [Replace the `output_format` parameter](#the-output_format-parameter-can-return-an-error).

* [Move to the computer use toolset](#computer-use-requires-the-toolset) if you use an earlier version of the tool.

* **Claude Sonnet 4:** [Update the text editor and code execution tools](#earlier-tool-versions-need-an-update).
* **Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5, Claude Haiku 4.5:** [Replace any advisor](#the-advisor-tool-accepts-fewer-advisors) that the model rejects, and expect encrypted advice.

* [Rename any MCP server](#some-mcp-server-names-return-an-error) that the API rejects.

* **Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5:** [Limit batch requests](#extended-batch-output-isnt-available) to 128,000 output tokens.
* **Claude Sonnet 4:** [Handle the context window stop reason](#responses-can-stop-at-the-context-window-limit).
* **Claude Sonnet 4.6, Claude Sonnet 4.5, Claude Sonnet 4, Claude Haiku 4.5:** [Replace regional endpoints](#google-cloud-regional-endpoints-dont-serve-the-model) if you call the model through Claude Models on Google Cloud (Google managed).

* [Show progress and avoid timeouts](#other-changes) if you stream thinking summaries, use LiteLLM, or have a client that waits for text.
* [Send the full history](#other-changes) when a conversation changes models.

* **Claude Sonnet 5, Claude Sonnet 4.6, Claude Sonnet 4.5, Claude Sonnet 4, Claude Haiku 4.5:** [Replay stored conversations](#other-changes) through the account that produced them.

* [Test agents that clear tool results](#other-changes).
* [Use `tool_removal` blocks](#other-changes) if you remove tools mid-conversation.
* [Compare token usage](#other-changes) on a few whole requests.

* **Claude Sonnet 5.5:** [Move heavy traffic gradually](#other-changes) on the Claude API.
* **Claude Sonnet 4.6, Claude Sonnet 4.5, Claude Sonnet 4, Claude Haiku 4.5:** [Budget for more text and image tokens](#changes-from-earlier-releases), and update any code that rescales image coordinates.
* **Claude Sonnet 4.6, Claude Sonnet 4.5, Claude Sonnet 4, Claude Haiku 4.5:** [Plan capacity without Priority Tier](#changes-from-earlier-releases) if you have a commitment.
* **Claude Sonnet 4.5, Claude Sonnet 4, Claude Haiku 4.5:** [Check how you parse tool input](#changes-from-earlier-releases).

* [Handle refusals](#refusals-and-fallback) in every category, and configure fallback.
* [Test several effort levels](#recommended-changes), set one, and measure your cost.
* [Review your prompts](#recommended-changes).

* **Claude Sonnet 4.5, Claude Sonnet 4, Claude Haiku 4.5:** [Remove beta headers](#recommended-changes) that the model doesn’t need.

* Test in a development environment before you switch production traffic.

## More on Claude Sonnet 5.6

- [Claude Sonnet 5.6](overview.md): Model IDs, limits, and prices.
- [What’s new in Claude Sonnet 5.6](whats-new-sonnet-5-6.md): Changes from Claude Sonnet 5.5.
- [Prompting Claude Sonnet 5.6](../../build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6.md): What to change in your prompts.
