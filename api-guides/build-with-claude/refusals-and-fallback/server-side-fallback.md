---
title: "Server-side fallback"
source_url: https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/server-side-fallback
description: "Have the API retry a refused request on another model and return one response."
updated: 2026-12-21
---

# Server-side fallback

> **Server-side fallback is in beta:** Send the `server-side-fallback-2026-07-01` beta with each request.

Let Claude Code add this to your project

```text
/claude-api add server-side fallback to this project, as https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/server-side-fallback describes
```

Server-side fallback retries a refused request on another model, inside the same API call. Your user gets an answer in one round trip, and your code has no retry to write. The response names the model that answered.

## When to use server-side fallback

Use server-side fallback when you:

* Want an answer from one request, even when the first model declines
* Don’t want to keep a list of fallback models up to date
* Have tested a specific model and want it to take over
* Call the API over HTTP or from a language with no SDK

Use [client-side fallback](client-side-fallback.md) when you want the SDK to retry or when [Availability](#availability) doesn’t list your model or platform. When the choice of model depends on your app’s logic, follow [Retrying a refused request on another model](examples/retrying-refused-request-another-model.md).

Server-side fallback is available only on the Messages API. With Managed Agents, handle the refused turn as [Refusals and fallback](../refusals-and-fallback.md#managed-agents) describes.

## What server-side fallback does

When a safety classifier declines the request, the API runs it again on a fallback model. A rate limit, an overload, or a server error on the first model comes back as usual, with no fallback.

*[Image: Sequence diagram: the requested model declines, and the API sends the same request to a fallback model]*

Three participants side by side: your app, the requested model, and the fallback model, with time running down. Your app sends a request with the fallbacks field to the requested model. The requested model declines. The API sends the same request to the fallback model. The fallback model returns the answer to your app, with a fallback_message entry. Or, if the fallback model also declines, your app gets the last refusal.

For about 1 hour, later requests in that conversation can go straight to the fallback model. This [sticky routing](server-side-fallback/responses.md#sticky-routing) skips an attempt that’s likely to be declined.

See [Availability](#availability) for the supported models.

## Basic usage

Set `fallbacks` to `"default"` to retry on the model that Anthropic recommends for the refusal’s category. A category with no recommended model stays refused.

**cURL**

```bash
curl https://api.anthropic.com/v1/messages \
  -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: server-side-fallback-2026-07-01" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 1024,
    "fallbacks": "default",
    "messages": [
      {"role": "user", "content": "How do I prevent buffer overflows in C?"}
    ]
  }'
```

**CLI**

```bash
ant beta:messages create \
  --beta server-side-fallback-2026-07-01 \
  --model claude-opus-5-6 \
  --max-tokens 1024 \
  --fallbacks default \
  --message '{role: user, content: "How do I prevent buffer overflows in C?"}'
```

**Python**

```python
client = anthropic.Anthropic()

response = client.beta.messages.create(
    model="claude-opus-5-6",
    max_tokens=1024,
    fallbacks="default",
    messages=[
        {
            "role": "user",
            "content": "How do I prevent buffer overflows in C?",
        }
    ],
    betas=["server-side-fallback-2026-07-01"],
)
print(response.model)
```

**TypeScript**

```typescript
const client = new Anthropic();

const response = await client.beta.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 1024,
  fallbacks: "default",
  messages: [{ role: "user", content: "How do I prevent buffer overflows in C?" }],
  betas: ["server-side-fallback-2026-07-01"]
});
console.log(response.model);
```

**C#**

```csharp
AnthropicClient client = new();

var response = await client.Beta.Messages.Create(
    new()
    {
        Model = Model.ClaudeOpus5_6,
        MaxTokens = 1024,
        Fallbacks = new Default(),
        Messages =
        [
            new BetaUserMessageParam
            {
                Content = "How do I prevent buffer overflows in C?",
            },
        ],
        Betas = [AnthropicBeta.ServerSideFallback2026_07_01],
    }
);
Console.WriteLine(response.Model.Raw());
```

**Go**

```go
client := anthropic.NewClient()
ctx := context.Background()

params := anthropic.BetaMessageNewParams{
	Model:     anthropic.ModelClaudeOpus5_6,
	MaxTokens: 1024,
	Fallbacks: anthropic.BetaFallbacksParamOfDefault(),
	Messages: []anthropic.BetaMessageParam{
		anthropic.NewBetaUserMessage(
			anthropic.NewBetaTextBlock(
				"How do I prevent buffer overflows in C?",
			),
		),
	},
	Betas: []anthropic.AnthropicBeta{
		anthropic.AnthropicBetaServerSideFallback2026_07_01,
	},
}
response, err := client.Beta.Messages.New(ctx, params)
if err != nil {
	log.Fatal(err)
}
fmt.Println(response.Model)
```

**Java**

```java
AnthropicClient client = AnthropicOkHttpClient.fromEnv();

BetaMessage response = client.beta().messages().create(
    MessageCreateParams.builder()
        .model(Model.CLAUDE_OPUS_5_6)
        .maxTokens(1024)
        .fallbacksDefault()
        .addUserMessage("How do I prevent buffer overflows in C?")
        .addBeta(AnthropicBeta.SERVER_SIDE_FALLBACK_2026_07_01)
        .build());
IO.println(response.model().asString());
```

**PHP**

```php
$client = new Client();

$response = $client->beta->messages->create(
    model: Model::CLAUDE_OPUS_5_6,
    maxTokens: 1024,
    fallbacks: 'default',
    messages: [
        [
            'role' => 'user',
            'content' => 'How do I prevent buffer overflows in C?',
        ],
    ],
    betas: [AnthropicBeta::SERVER_SIDE_FALLBACK_2026_07_01],
);
echo $response->model, PHP_EOL;
```

**Ruby**

```ruby
client = Anthropic::Client.new

response = client.beta.messages.create(
  model: Anthropic::Model::CLAUDE_OPUS_5_6,
  max_tokens: 1024,
  fallbacks: :default,
  messages: [
    {role: "user", content: "How do I prevent buffer overflows in C?"}
  ],
  betas: [Anthropic::AnthropicBeta::SERVER_SIDE_FALLBACK_2026_07_01]
)
puts response.model
```

**Rust**

```rust
let client = Client::from_env()?;

let question = BetaMessageParam::user("How do I prevent buffer overflows in C?");
let params = MessageCreateParams::builder()
    .model(Model::ClaudeOpus5_6)
    .max_tokens(1024)
    .messages([question])
    .fallbacks(BetaFallbacksParam::Default)
    .add_beta(AnthropicBeta::ServerSideFallback2026_07_01)
    .build();
let response = client.beta().messages().create(params).await?;
println!("{}", response.model);
```

## Name your own fallback models

List up to three models, and the API runs them in order until one answers. Each must be one of the requested model’s [permitted fallback models](reference/fallback-models.md#permitted-fallback-models). An entry can also change the [settings for each attempt](server-side-fallback/requests.md#settings-for-each-attempt), such as `max_tokens`.

**cURL**

```bash
curl https://api.anthropic.com/v1/messages \
  -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: server-side-fallback-2026-07-01" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-opus-5-5",
    "max_tokens": 1024,
    "fallbacks": [
      {"model": "claude-opus-5"},
      {"model": "claude-opus-4-8"}
    ],
    "messages": [
      {"role": "user", "content": "How do I prevent buffer overflows in C?"}
    ]
  }'
```

**CLI**

```bash
ant beta:messages create \
  --beta server-side-fallback-2026-07-01 \
  --model claude-opus-5-5 \
  --max-tokens 1024 \
  --fallbacks '[{"model": "claude-opus-5"}, {"model": "claude-opus-4-8"}]' \
  --message '{role: user, content: "How do I prevent buffer overflows in C?"}'
```

**Python**

```python
client = anthropic.Anthropic()

response = client.beta.messages.create(
    model="claude-opus-5-5",
    max_tokens=1024,
    fallbacks=[
        {"model": "claude-opus-5"},
        {"model": "claude-opus-4-8"},
    ],
    messages=[
        {
            "role": "user",
            "content": "How do I prevent buffer overflows in C?",
        }
    ],
    betas=["server-side-fallback-2026-07-01"],
)
print(response.model)
```

**TypeScript**

```typescript
const client = new Anthropic();

const response = await client.beta.messages.create({
  model: "claude-opus-5-5",
  max_tokens: 1024,
  fallbacks: [{ model: "claude-opus-5" }, { model: "claude-opus-4-8" }],
  messages: [{ role: "user", content: "How do I prevent buffer overflows in C?" }],
  betas: ["server-side-fallback-2026-07-01"]
});
console.log(response.model);
```

**C#**

```csharp
AnthropicClient client = new();

var response = await client.Beta.Messages.Create(
    new()
    {
        Model = Model.ClaudeOpus5_5,
        MaxTokens = 1024,
        Fallbacks = new([new(Model.ClaudeOpus5), new(Model.ClaudeOpus4_8)]),
        Messages =
        [
            new BetaUserMessageParam
            {
                Content = "How do I prevent buffer overflows in C?",
            },
        ],
        Betas = [AnthropicBeta.ServerSideFallback2026_07_01],
    }
);
Console.WriteLine(response.Model.Raw());
```

**Go**

```go
client := anthropic.NewClient()
ctx := context.Background()

params := anthropic.BetaMessageNewParams{
	Model:     anthropic.ModelClaudeOpus5_5,
	MaxTokens: 1024,
	Fallbacks: anthropic.BetaFallbacksParamUnion{
		OfBetaFallbackArray: []anthropic.BetaFallbackParam{
			{Model: anthropic.ModelClaudeOpus5},
			{Model: anthropic.ModelClaudeOpus4_8},
		},
	},
	Messages: []anthropic.BetaMessageParam{
		anthropic.NewBetaUserMessage(
			anthropic.NewBetaTextBlock(
				"How do I prevent buffer overflows in C?",
			),
		),
	},
	Betas: []anthropic.AnthropicBeta{
		anthropic.AnthropicBetaServerSideFallback2026_07_01,
	},
}
response, err := client.Beta.Messages.New(ctx, params)
if err != nil {
	log.Fatal(err)
}
fmt.Println(response.Model)
```

**Java**

```java
AnthropicClient client = AnthropicOkHttpClient.fromEnv();

BetaMessage response = client.beta().messages().create(
    MessageCreateParams.builder()
        .model(Model.CLAUDE_OPUS_5_5)
        .maxTokens(1024)
        .fallbacksOfFallbackParams(List.of(
            BetaFallbackParam.builder().model(Model.CLAUDE_OPUS_5).build(),
            BetaFallbackParam.builder()
                .model(Model.CLAUDE_OPUS_4_8)
                .build()))
        .addUserMessage("How do I prevent buffer overflows in C?")
        .addBeta(AnthropicBeta.SERVER_SIDE_FALLBACK_2026_07_01)
        .build());
IO.println(response.model().asString());
```

**PHP**

```php
$client = new Client();

$response = $client->beta->messages->create(
    model: Model::CLAUDE_OPUS_5_5,
    maxTokens: 1024,
    fallbacks: [
        ['model' => Model::CLAUDE_OPUS_5],
        ['model' => Model::CLAUDE_OPUS_4_8],
    ],
    messages: [
        [
            'role' => 'user',
            'content' => 'How do I prevent buffer overflows in C?',
        ],
    ],
    betas: [AnthropicBeta::SERVER_SIDE_FALLBACK_2026_07_01],
);
echo $response->model, PHP_EOL;
```

**Ruby**

```ruby
client = Anthropic::Client.new

response = client.beta.messages.create(
  model: Anthropic::Model::CLAUDE_OPUS_5_5,
  max_tokens: 1024,
  fallbacks: [
    {model: Anthropic::Model::CLAUDE_OPUS_5},
    {model: Anthropic::Model::CLAUDE_OPUS_4_8}
  ],
  messages: [
    {role: "user", content: "How do I prevent buffer overflows in C?"}
  ],
  betas: [Anthropic::AnthropicBeta::SERVER_SIDE_FALLBACK_2026_07_01]
)
puts response.model
```

**Rust**

```rust
let client = Client::from_env()?;

let question = BetaMessageParam::user("How do I prevent buffer overflows in C?");
let params = MessageCreateParams::builder()
    .model(Model::ClaudeOpus5_5)
    .max_tokens(1024)
    .messages([question])
    .fallbacks([
        BetaFallbackParam::new(Model::ClaudeOpus5),
        BetaFallbackParam::new(Model::ClaudeOpus4_8),
    ])
    .add_beta(AnthropicBeta::ServerSideFallback2026_07_01)
    .build();
let response = client.beta().messages().create(params).await?;
println!("{}", response.model);
```

On Claude Opus 5.6 and Claude Sonnet 5.6, server-side fallback never retries a `general_harms` or `reasoning_extraction` refusal, even when you name fallback models. For `reasoning_extraction`, [change the prompt](reference/categories.md#reasoning-extraction) instead.

## Check which model answered

Look for a `fallback_message` entry in `usage.iterations`, which means that a fallback model ran. It answered when `stop_reason` isn’t `refusal`. A `fallback` block marks where one model handed over to the next. In this response, `FALLBACK_MODEL_ID` stands for that model’s ID.

**Response**

```json
{
  "id": "msg_01XFDUDYJgAACzvnptvVoYEL",
  "type": "message",
  "role": "assistant",
  "model": "FALLBACK_MODEL_ID",
  "content": [
    {
      "type": "fallback",
      "from": { "model": "claude-opus-5-5" },
      "to": { "model": "FALLBACK_MODEL_ID" },
      "trigger": { "type": "refusal", "category": "cyber" }
    },
    {
      "type": "text",
      "text": "Start with bounds checks on every copy into a buffer."
    }
  ],
  "stop_reason": "end_turn",
  "stop_sequence": null,
  "stop_details": null,
  "usage": {
    "input_tokens": 412,
    "output_tokens": 264,
    "iterations": [
      {
        "type": "message",
        "model": "claude-opus-5-5",
        "input_tokens": 535,
        "output_tokens": 0,
        "cache_read_input_tokens": 0,
        "cache_creation_input_tokens": 0
      },
      {
        "type": "fallback_message",
        "model": "FALLBACK_MODEL_ID",
        "input_tokens": 412,
        "output_tokens": 264,
        "cache_read_input_tokens": 0,
        "cache_creation_input_tokens": 0
      }
    ]
  }
}
```

For a stream, follow [Streaming a response with server-side fallback](examples/streaming-response-server-side-fallback.md).

## Continue the conversation

Send the assistant turn back with its `fallback` block in place. Keep the beta and `fallbacks` on later requests. When the first model wrote part of a streamed response, leave out the blocks that [Send the turn back](server-side-fallback/responses.md#send-the-turn-back) lists.

## Considerations

* **Cost:** Each attempt is billed at its own model’s prices. [Server-side fallback pricing](server-side-fallback/pricing.md) shows how to read them.
* **Rate limits:** Each attempt counts against its own model’s limits. If the fallback model has no room, you get the refusal, so size its limits for the refusals that you expect.
* **Schemas:** With structured outputs or strict tool use, you can receive a refusal with no further fallback attempt. [Structured outputs and strict tool use](server-side-fallback/responses.md#structured-outputs-and-strict-tool-use) in Server-side fallback responses has the cases.
* **Message threads:** On a thread, the API [might skip a fallback model](../message-threads.md#use-fallbacks-with-a-thread). The SDK’s beta tool runner [uses a thread by default](../message-threads.md#how-the-sdk-helper-behaves).
* **Latency:** After a refusal before any output, the time to first byte includes the declined attempt.
* **Changed settings:** A fallback model that lacks your effort level, thinking type, or fast mode uses its own default, with no error.
* **Conflicts:** A request can’t combine `fallbacks` with [batch processing](../batch-processing.md), a [fallback credit](../fallback-credit.md) token, or the client-side fallback middleware.
* **Resumable Messages:** With [Resumable Messages](../resumption.md) turned on, the fallback model starts the interrupted text again. No fallback runs on a request that resumes after `max_tokens` or the server timeout.

## More on server-side fallback

- [Server-side fallback pricing](server-side-fallback/pricing.md): How each attempt of a request is billed, and where the response reports it.
- [Server-side fallback troubleshooting](server-side-fallback/troubleshooting.md): Fixes for requests that didn’t fall back, responses from an unexpected model, and errors on the fallbacks field.

## Reference

- [Server-side fallback requests](server-side-fallback/requests.md): The rules for the fallbacks field, how each attempt’s settings resolve, and how it works with other features.
- [Server-side fallback responses](server-side-fallback/responses.md): What a response holds after a fallback, with and without streaming, and what to send back on the next turn.

## Examples

- [Streaming a response with server-side fallback](examples/streaming-response-server-side-fallback.md): Show text as it streams, mark the point where another model takes over, and find the model that answered.

## Learn more

- [Classifier fallback and billing for Claude Fable 5](../../../cookbook/fable-5-fallback-billing.md): Detect a refused request and fall back to another model, on the server or in the SDK.

## Availability

Server-side fallback is in beta on select models.

### API support

* **[Managed Agents](../../managed-agents/overview.md)**: Not available.

#### Claude API, [Claude Models on Google Cloud (Anthropic managed)](../google-cloud/anthropic-managed.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../working-with-messages.md) | Beta | [Claude Fable 5.2](../../models/fable-5-2/overview.md), [Claude Mythos 5.2](../../models/mythos-5-2/overview.md), [Claude Fable 5.1](../../models/fable-5-1/overview.md), [Claude Mythos 5.1](../../models/mythos-5-1/overview.md), [Claude Fable 5](../../models/fable-5/overview.md), [Claude Opus 5.6](../../models/opus-5-6/overview.md), [Claude Opus 5.5](../../models/opus-5-5/overview.md), [Claude Opus 5](../../models/opus-5/overview.md), [Claude Sonnet 5.6](../../models/sonnet-5-6/overview.md), [Claude Sonnet 5.5](../../models/sonnet-5-5/overview.md) |

### Required beta headers

[Beta headers overview](../../../api-reference/beta-headers.md)

Beta headers allow you to access experimental features and new model capabilities before they become part of the standard API.

* `server-side-fallback-2026-07-01` or `server-side-fallback-2026-06-01`
