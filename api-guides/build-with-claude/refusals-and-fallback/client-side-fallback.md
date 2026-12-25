---
title: "Client-side fallback"
source_url: https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/client-side-fallback
description: "Have the SDK retry a refused request on the models that you list."
updated: 2026-12-21
---

# Client-side fallback

> **Client-side fallback is in beta:** The middleware handles calls to the SDK's beta Messages methods.

Let Claude Code add this to your project

```text
/claude-api add client-side fallback to this project, as https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/client-side-fallback describes
```

Client-side fallback retries a refused request on the next model in your list, from inside the SDK. It’s [SDK middleware](../../cli-sdks-libraries/middleware.md), code that runs around each request. You set it once on the client, and your users get an answer with no retry code in your app.

## When to use client-side fallback

Use client-side fallback when you:

* Call Claude through the SDK, and the API can’t retry for your model or platform
* Want one setting to cover every request that a client sends
* Want to choose the fallback models and keep each conversation on the one that answered

Use [server-side fallback](server-side-fallback.md) when it’s available to you, because it needs one request instead of two. Write the retry yourself, with [fallback credit](../fallback-credit.md), when you call the API over HTTP or need custom logic.

Client-side fallback is available only on the Messages API. With Managed Agents, handle the refused turn as [Refusals and fallback](../refusals-and-fallback.md#managed-agents) describes.

## What client-side fallback does

After a refusal, the middleware sends your original request to the next model, until one answers or the list ends. It redeems fallback credit for you, so a cached conversation isn’t billed as a second cache write. When every model declines, you get the last refusal, not an error.

As with server-side fallback, the response names the model that answered, and `fallback` blocks mark the handovers. [Non-streaming](client-side-fallback/reference.md#non-streaming) in Client-side fallback reference lists what differs.

## Basic usage

Add the middleware to the client with your fallback models, then call the beta Messages method. The Python, TypeScript, C#, Go, Java, PHP, and Ruby SDKs have it.

**Python**

```python
from anthropic import Anthropic, BetaRefusalFallbackMiddleware

client = Anthropic(
    middleware=[
        BetaRefusalFallbackMiddleware([{"model": "claude-opus-4-8"}]),
    ],
)

response = client.beta.messages.create(
    model="claude-opus-5-5",
    max_tokens=1024,
    messages=[{"role": "user", "content": "How do I prevent buffer overflows in C?"}],
)
print("Served by", response.model)
```

**TypeScript**

```typescript
import { betaRefusalFallbackMiddleware } from "@anthropic-ai/sdk";

const client = new Anthropic({
  middleware: [betaRefusalFallbackMiddleware([{ model: "claude-opus-4-8" }])]
});

const response = await client.beta.messages.create({
  model: "claude-opus-5-5",
  max_tokens: 1024,
  messages: [{ role: "user", content: "How do I prevent buffer overflows in C?" }]
});
console.log("Served by", response.model);
```

**C#**

```csharp
using Anthropic.Helpers;
// ...

AnthropicClient client = new()
{
    Handlers =
    [
        new BetaRefusalFallbackHandler
        {
            Fallbacks = [new(Model.ClaudeOpus4_8)],
        },
    ],
};

MessageCreateParams parameters = new()
{
    Model = Model.ClaudeOpus5_5,
    MaxTokens = 1024,
    Messages =
    [
        new BetaUserMessageParam
        {
            Content = "How do I prevent buffer overflows in C?",
        },
    ],
};

var response = await client.Beta.Messages.Create(parameters);
Console.WriteLine($"Served by {response.Model.Raw()}");
```

**Go**

```go
import (
	// ...
	"github.com/anthropics/anthropic-sdk-go/v2/lib/betafallback"
	// ...
)
// ...
	client := anthropic.NewClient(
		option.WithMiddleware(betafallback.BetaRefusalFallbackMiddleware(
			[]anthropic.BetaFallbackParam{{Model: anthropic.ModelClaudeOpus4_8}},
		)),
	)

	params := anthropic.BetaMessageNewParams{
		Model:     anthropic.ModelClaudeOpus5_5,
		MaxTokens: 1024,
		Messages: []anthropic.BetaMessageParam{
			anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock(
				"How do I prevent buffer overflows in C?",
			)),
		},
	}

	response, err := client.Beta.Messages.New(context.Background(), params)
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println("Served by", response.Model)
```

**Java**

```java
import com.anthropic.helpers.BetaRefusalFallbackInterceptor;
// ...
    AnthropicClient client = AnthropicOkHttpClient.builder()
        .fromEnv()
        .addInterceptor(BetaRefusalFallbackInterceptor.builder()
            .addFallback(Model.CLAUDE_OPUS_4_8)
            .build())
        .build();

    MessageCreateParams params = MessageCreateParams.builder()
        .model(Model.CLAUDE_OPUS_5_5)
        .maxTokens(1024)
        .addUserMessage("How do I prevent buffer overflows in C?")
        .build();

    BetaMessage response = client.beta().messages().create(params);
    IO.println("Served by " + response.model().asString());
```

**PHP**

```php
use Anthropic\Lib\Middleware\RefusalFallbackMiddleware;
// ...

$fallback = ['model' => Model::CLAUDE_OPUS_4_8];
$client = new Client(
    requestOptions: [
        'middleware' => [new RefusalFallbackMiddleware([$fallback])],
    ],
);

$response = $client->beta->messages->create(
    model: Model::CLAUDE_OPUS_5_5,
    maxTokens: 1024,
    messages: [
        [
            'role' => 'user',
            'content' => 'How do I prevent buffer overflows in C?',
        ],
    ],
);
echo "Served by {$response->model}\n";
```

**Ruby**

```ruby
fallback = {model: Anthropic::Model::CLAUDE_OPUS_4_8}
client = Anthropic::Client.new(
  middleware: [Anthropic::BetaRefusalFallbackMiddleware.new([fallback])]
)

response = client.beta.messages.create(
  model: Anthropic::Model::CLAUDE_OPUS_5_5,
  max_tokens: 1024,
  messages: [
    {role: "user", content: "How do I prevent buffer overflows in C?"}
  ]
)
puts "Served by #{response.model}"
```

## Keep a conversation on the fallback model

Create one state object for each conversation and pass it with every request. It records the model that took over, so later turns skip the model that declined.

**Python**

```python
from anthropic import Anthropic, BetaFallbackState, BetaRefusalFallbackMiddleware

client = Anthropic(
    middleware=[BetaRefusalFallbackMiddleware([{"model": "claude-opus-4-8"}])],
)
state = BetaFallbackState()

with state:
    response = client.beta.messages.create(
        model="claude-opus-5-5",
        max_tokens=1024,
        messages=[
            {
                "role": "user",
                "content": "How do I prevent buffer overflows in C?",
            }
        ],
    )
print("Served by", response.model)
```

**TypeScript**

```typescript
import { BetaFallbackState, betaRefusalFallbackMiddleware } from "@anthropic-ai/sdk";

const client = new Anthropic({
  middleware: [betaRefusalFallbackMiddleware([{ model: "claude-opus-4-8" }])]
});
const fallbackState = new BetaFallbackState();

const response = await client.beta.messages.create(
  {
    model: "claude-opus-5-5",
    max_tokens: 1024,
    messages: [{ role: "user", content: "How do I prevent buffer overflows in C?" }]
  },
  { fallbackState }
);
console.log("Served by", response.model);
```

**C#**

```csharp
using Anthropic.Helpers;
// ...

AnthropicClient client = new()
{
    Handlers =
    [
        new BetaRefusalFallbackHandler
        {
            Fallbacks = [new(Model.ClaudeOpus4_8)],
        },
    ],
};
var fallbackState = BetaFallbackState.Create();

MessageCreateParams parameters = new()
{
    Model = Model.ClaudeOpus5_5,
    MaxTokens = 1024,
    Messages =
    [
        new BetaUserMessageParam
        {
            Content = "How do I prevent buffer overflows in C?",
        },
    ],
};

using (fallbackState.Use())
{
    var response = await client.Beta.Messages.Create(parameters);
    Console.WriteLine($"Served by {response.Model.Raw()}");
}
```

**Go**

```go
import (
	// ...
	"github.com/anthropics/anthropic-sdk-go/v2/lib/betafallback"
	// ...
)
// ...
	client := anthropic.NewClient(
		option.WithMiddleware(betafallback.BetaRefusalFallbackMiddleware(
			[]anthropic.BetaFallbackParam{{Model: anthropic.ModelClaudeOpus4_8}},
		)),
	)
	conversation := betafallback.WithBetaFallbackState(
		&betafallback.BetaFallbackState{},
	)

	params := anthropic.BetaMessageNewParams{
		Model:     anthropic.ModelClaudeOpus5_5,
		MaxTokens: 1024,
		Messages: []anthropic.BetaMessageParam{
			anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock(
				"How do I prevent buffer overflows in C?",
			)),
		},
	}

	response, err := client.Beta.Messages.New(
		context.Background(), params, conversation)
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println("Served by", response.Model)
```

**Java**

```java
import com.anthropic.helpers.BetaFallbackState;
import com.anthropic.helpers.BetaRefusalFallbackInterceptor;
// ...
    AnthropicClient client = AnthropicOkHttpClient.builder()
        .fromEnv()
        .addInterceptor(BetaRefusalFallbackInterceptor.builder()
            .addFallback(Model.CLAUDE_OPUS_4_8)
            .build())
        .build();
    RequestOptions conversation = RequestOptions.builder()
        .fallbackState(BetaFallbackState.create())
        .build();

    MessageCreateParams params = MessageCreateParams.builder()
        .model(Model.CLAUDE_OPUS_5_5)
        .maxTokens(1024)
        .addUserMessage("How do I prevent buffer overflows in C?")
        .build();

    BetaMessage response = client.beta().messages().create(params, conversation);
    IO.println("Served by " + response.model().asString());
```

**PHP**

```php
use Anthropic\Lib\Middleware\BetaFallbackState;
use Anthropic\Lib\Middleware\RefusalFallbackMiddleware;
// ...

$fallback = ['model' => Model::CLAUDE_OPUS_4_8];
$client = new Client(
    requestOptions: [
        'middleware' => [new RefusalFallbackMiddleware([$fallback])],
    ],
);
$state = new BetaFallbackState();

$response = $client->beta->messages->create(
    model: Model::CLAUDE_OPUS_5_5,
    maxTokens: 1024,
    messages: [
        [
            'role' => 'user',
            'content' => 'How do I prevent buffer overflows in C?',
        ],
    ],
    requestOptions: ['fallbackState' => $state],
);
echo "Served by {$response->model}\n";
```

**Ruby**

```ruby
fallback = {model: Anthropic::Model::CLAUDE_OPUS_4_8}
client = Anthropic::Client.new(
  middleware: [Anthropic::BetaRefusalFallbackMiddleware.new([fallback])]
)
state = Anthropic::BetaFallbackState.new

response = client.beta.messages.create(
  model: Anthropic::Model::CLAUDE_OPUS_5_5,
  max_tokens: 1024,
  messages: [
    {role: "user", content: "How do I prevent buffer overflows in C?"}
  ],
  request_options: {fallback_state: state}
)
puts "Served by #{response.model}"
```

## Stream through a fallback

Stream as usual and read the model from the final message. The middleware adds the fallback model’s events to the open stream. Some refusals aren’t retried in a stream, so still check the stop reason.<sup>[1](#footnotes)</sup> [Client-side fallback reference](client-side-fallback/reference.md#streaming) lists them.

**Python**

```python
from anthropic import Anthropic, BetaFallbackState, BetaRefusalFallbackMiddleware

client = Anthropic(
    middleware=[BetaRefusalFallbackMiddleware([{"model": "claude-opus-4-8"}])],
)
state = BetaFallbackState()

with (
    state,
    client.beta.messages.stream(
        model="claude-opus-5-5",
        max_tokens=1024,
        messages=[
            {
                "role": "user",
                "content": "How do I prevent buffer overflows in C?",
            }
        ],
    ) as stream,
):
    for text in stream.text_stream:
        print(text, end="", flush=True)
    response = stream.get_final_message()
print("\nServed by", response.model)
```

**TypeScript**

```typescript
import { BetaFallbackState, betaRefusalFallbackMiddleware } from "@anthropic-ai/sdk";

const client = new Anthropic({
  middleware: [betaRefusalFallbackMiddleware([{ model: "claude-opus-4-8" }])]
});
const fallbackState = new BetaFallbackState();

const stream = client.beta.messages
  .stream(
    {
      model: "claude-opus-5-5",
      max_tokens: 1024,
      messages: [{ role: "user", content: "How do I prevent buffer overflows in C?" }]
    },
    { fallbackState }
  )
  .on("text", (text) => process.stdout.write(text));
const response = await stream.finalMessage();
console.log("\nServed by", response.model);
```

**C#**

```csharp
using Anthropic.Helpers;
// ...

AnthropicClient client = new()
{
    Handlers =
    [
        new BetaRefusalFallbackHandler
        {
            Fallbacks = [new(Model.ClaudeOpus4_8)],
        },
    ],
};
var fallbackState = BetaFallbackState.Create();

MessageCreateParams parameters = new()
{
    Model = Model.ClaudeOpus5_5,
    MaxTokens = 1024,
    Messages =
    [
        new BetaUserMessageParam
        {
            Content = "How do I prevent buffer overflows in C?",
        },
    ],
};

BetaMessageContentAggregator aggregator = new();
using (fallbackState.Use())
{
    var events = client.Beta.Messages.CreateStreaming(parameters);
    await foreach (var streamEvent in events.CollectAsync(aggregator))
    {
        if (
            streamEvent.TryPickContentBlockDelta(out var delta)
            && delta.Delta.TryPickText(out var text)
        )
            Console.Write(text.Text);
    }
}
var response = aggregator.Message();
Console.WriteLine($"\nServed by {response.Model.Raw()}");
```

**Go**

```go
import (
	// ...
	"github.com/anthropics/anthropic-sdk-go/v2/lib/betafallback"
	// ...
)
// ...
	client := anthropic.NewClient(
		option.WithMiddleware(betafallback.BetaRefusalFallbackMiddleware(
			[]anthropic.BetaFallbackParam{{Model: anthropic.ModelClaudeOpus4_8}},
		)),
	)
	conversation := betafallback.WithBetaFallbackState(
		&betafallback.BetaFallbackState{},
	)

	params := anthropic.BetaMessageNewParams{
		Model:     anthropic.ModelClaudeOpus5_5,
		MaxTokens: 1024,
		Messages: []anthropic.BetaMessageParam{
			anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock(
				"How do I prevent buffer overflows in C?",
			)),
		},
	}

	stream := client.Beta.Messages.NewStreaming(
		context.Background(), params, conversation)
	defer stream.Close()
	var response anthropic.BetaMessage
	for stream.Next() {
		event := stream.Current()
		if err := response.Accumulate(event); err != nil {
			log.Fatal(err)
		}
		delta, ok := event.AsAny().(anthropic.BetaRawContentBlockDeltaEvent)
		if ok {
			fmt.Print(delta.Delta.Text)
		}
	}
	if err := stream.Err(); err != nil {
		log.Fatal(err)
	}
	fmt.Println("\nServed by", response.Model)
```

**Java**

```java
import com.anthropic.helpers.BetaFallbackState;
// ...
import com.anthropic.helpers.BetaRefusalFallbackInterceptor;
// ...
    AnthropicClient client = AnthropicOkHttpClient.builder()
        .fromEnv()
        .addInterceptor(BetaRefusalFallbackInterceptor.builder()
            .addFallback(Model.CLAUDE_OPUS_4_8)
            .build())
        .build();
    RequestOptions conversation = RequestOptions.builder()
        .fallbackState(BetaFallbackState.create())
        .build();

    MessageCreateParams params = MessageCreateParams.builder()
        .model(Model.CLAUDE_OPUS_5_5)
        .maxTokens(1024)
        .addUserMessage("How do I prevent buffer overflows in C?")
        .build();

    BetaMessageAccumulator accumulator = BetaMessageAccumulator.create();
    try (StreamResponse<BetaRawMessageStreamEvent> stream =
            client.beta().messages().createStreaming(params, conversation)) {
        stream.stream()
            .peek(accumulator::accumulate)
            .forEach(event -> event.contentBlockDelta()
                .flatMap(delta -> delta.delta().text())
                .ifPresent(text -> IO.print(text.text())));
    }
    BetaMessage response = accumulator.message();
    IO.println("\nServed by " + response.model().asString());
```

**PHP**

```php
use Anthropic\Lib\Middleware\BetaFallbackState;
use Anthropic\Lib\Middleware\RefusalFallbackMiddleware;
// ...

$fallback = ['model' => Model::CLAUDE_OPUS_4_8];
$client = new Client(
    requestOptions: [
        'middleware' => [new RefusalFallbackMiddleware([$fallback])],
    ],
);
$state = new BetaFallbackState();

$stream = $client->beta->messages->createStream(
    model: Model::CLAUDE_OPUS_5_5,
    maxTokens: 1024,
    messages: [
        [
            'role' => 'user',
            'content' => 'How do I prevent buffer overflows in C?',
        ],
    ],
    requestOptions: ['fallbackState' => $state],
);
$accumulator = MessageAccumulator::forBetaMessages();
foreach ($stream as $event) {
    $accumulator->accumulate($event);
    if ($event instanceof \Anthropic\Beta\Messages\BetaRawContentBlockDeltaEvent
        && $event->delta instanceof \Anthropic\Beta\Messages\BetaTextDelta) {
        echo $event->delta->text;
    }
}
$response = $accumulator->message();
echo "\nServed by {$response->model}\n";
```

**Ruby**

```ruby
fallback = {model: Anthropic::Model::CLAUDE_OPUS_4_8}
client = Anthropic::Client.new(
  middleware: [Anthropic::BetaRefusalFallbackMiddleware.new([fallback])]
)
state = Anthropic::BetaFallbackState.new

stream = client.beta.messages.stream(
  model: Anthropic::Model::CLAUDE_OPUS_5_5,
  max_tokens: 1024,
  messages: [
    {role: "user", content: "How do I prevent buffer overflows in C?"}
  ],
  request_options: {fallback_state: state}
)
stream.text.each { |text| print text }
response = stream.accumulated_message
puts "\nServed by #{response.model}"
```

## Considerations

* **Cost:** Each retry is a separate request at the fallback model’s prices. [Refusals and fallback pricing](pricing.md) says when the refusal is billed too.
* **Every category is retried:** The middleware doesn’t check the category, so it also retries `reasoning_extraction` refusals. Change those prompts, as [Reasoning extraction](reference/categories.md#reasoning-extraction) describes.
* **Fast mode:** A retry keeps `speed: "fast"` and can fail on a model that lacks it. [Fallback with fast mode](reference/fast-mode.md#client-side-fallback) shows how to remove it.
* **Conflicts:** A request that sets `fallbacks` raises an error, so send it from a client with no middleware.
* **Message threads:** A retry fails on a request that continues a thread, which the [tool runner](../../agents-and-tools/tool-use/tool-runner.md) uses by default. [Message threads](client-side-fallback/reference.md#message-threads) in Client-side fallback reference has the fix.
* **Resumable Messages:** The middleware can’t be combined with `resumption` turned on or with the automatic resume that [SDK helpers](../resumption-special-cases.md#sdk-helpers) describes.

## More on client-side fallback

- [Client-side fallback troubleshooting](client-side-fallback/troubleshooting.md): Fixes for refusals that the middleware didn’t retry and for errors on the retry.

## Reference

- [Client-side fallback reference](client-side-fallback/reference.md): The middleware’s names and options in each SDK, its retry rules, and how it differs by language.

## Learn more

- [Classifier fallback and billing for Claude Fable 5](../../../cookbook/fable-5-fallback-billing.md): Detect a refused request and fall back to another model, on the server or in the SDK.

## Related topics

- [SDK middleware](../../cli-sdks-libraries/middleware.md): Run your own code before the SDK sends each request and after the response arrives.

## Footnotes

1. On Claude Haiku 5.5, refusals have no credit token, so the TypeScript, C#, Java, and Ruby SDKs never retry them in a stream. The others retry only before any output, as [Client-side fallback reference](client-side-fallback/reference.md#streaming) shows. [↩](#user-content-fnref-haiku)

## Availability

Client-side fallback is in beta on select models.

### API support

* **[Managed Agents](../../managed-agents/overview.md)**: Not available.

#### Claude API, [Claude Models on Google Cloud (Anthropic managed)](../google-cloud/anthropic-managed.md), [Claude Models on Google Cloud (Google managed)](../google-cloud/google-managed.md), [Microsoft Foundry (hosted on Anthropic)](../claude-in-microsoft-foundry.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../working-with-messages.md) | Beta | [Claude Fable 5.2](../../models/fable-5-2/overview.md), [Claude Mythos 5.2](../../models/mythos-5-2/overview.md), [Claude Fable 5.1](../../models/fable-5-1/overview.md), [Claude Mythos 5.1](../../models/mythos-5-1/overview.md), [Claude Fable 5](../../models/fable-5/overview.md), [Claude Mythos 5](../../models/mythos-5/overview.md), [Claude Opus 5.6](../../models/opus-5-6/overview.md), [Claude Opus 5.5](../../models/opus-5-5/overview.md), [Claude Opus 5](../../models/opus-5/overview.md), [Claude Sonnet 5.6](../../models/sonnet-5-6/overview.md), [Claude Sonnet 5.5](../../models/sonnet-5-5/overview.md), [Claude Haiku 5.5](../../models/haiku-5-5/overview.md) |

#### [Amazon Bedrock](../claude-in-amazon-bedrock.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../working-with-messages.md) | Beta | Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Haiku 5.5 |

#### [Amazon Bedrock (bedrock-runtime)](../claude-on-amazon-bedrock-legacy.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../working-with-messages.md) | Beta | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Haiku 5.5 |

#### [Claude Platform on AWS](../claude-platform-on-aws.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../working-with-messages.md) | Beta | Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Haiku 5.5 |

#### [Microsoft Foundry (hosted on Azure)](../claude-in-microsoft-foundry.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../working-with-messages.md) | Beta | Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Haiku 5.5 |
