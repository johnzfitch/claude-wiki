---
title: "Streaming refusals"
source_url: https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/handle-streaming-refusals
description: "How a stream ends when a safety classifier stops it, and what to do with the text that you already showed."
---

# Streaming refusals

**API support**: Usage differs by product.

* **Messages API**: The stream ends with `stop_reason` `"refusal"`, and `stop_details` (`category` and `explanation`) arrives on the `message_delta` event.
* **Managed Agents**: A refused turn ends, and the session goes idle. Treat a turn as refused if `stop_details.type` or `stop_reason.type` is `"refusal"`.

Safety classifiers check a response while it streams and can stop it for a possible policy violation. The stream then ends as a refusal, sometimes after your app has shown part of the text. Your stream handler needs to detect the refusal and discard that text.

## When streaming refusals affect you

Streaming refusals matter when you:

* Show text to users as it arrives
* Act on partial output, such as a tool call, before the response ends
* Keep a conversation going after a stream stopped early
* Follow the events of a Managed Agents session

## What streaming refusals do

A streaming refusal closes the stream in the normal way, with no error event. The events that you already received stay as they were, so the API can’t take back text that’s on screen. The stop reason comes only at the end.

The declined turn affects the rest of the conversation. While it stays in the history, later requests to the same model keep getting refusals.

## What you’ll see

The `message_delta` event has the stop reason and its details. Then, `message_stop` ends the stream.

**Stream**

```text
event: content_block_stop
data: {"type":"content_block_stop","index":0}

event: message_delta
data: {"type":"message_delta","delta":{"stop_reason":"refusal","stop_sequence":null,"stop_details":{"type":"refusal","category":"cyber","explanation":"This request was declined because it could enable cyber harm."}},"usage":{"output_tokens":18}}

event: message_stop
data: {"type":"message_stop"}
```

## What to do

Check the stop reason when the stream ends. On a refusal, replace the partial text with a message and remove the declined turn from the history.

**Python**

```python
client = anthropic.Anthropic()
messages: list[anthropic.types.MessageParam] = [
    {"role": "user", "content": "How do I prevent buffer overflows in C?"}
]

with client.messages.stream(
    model="claude-opus-5-6",
    max_tokens=1024,
    messages=messages,
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
    response = stream.get_final_message()

if response.stop_reason == "refusal":
    messages.pop()
    print("\n[This response was stopped. Try rephrasing your message.]")
else:
    messages.append({"role": "assistant", "content": response.content})
```

**TypeScript**

```typescript
const client = new Anthropic();
const messages: Anthropic.MessageParam[] = [
  { role: "user", content: "How do I prevent buffer overflows in C?" }
];

const stream = client.messages
  .stream({ model: "claude-opus-5-6", max_tokens: 1024, messages })
  .on("text", (text) => process.stdout.write(text));
const response = await stream.finalMessage();

if (response.stop_reason === "refusal") {
  messages.pop();
  console.log("\n[This response was stopped. Try rephrasing your message.]");
} else {
  messages.push({ role: "assistant", content: response.content });
}
```

**C#**

```csharp
AnthropicClient client = new();
List<MessageParam> messages =
[
    new UserMessageParam
    {
        Content = "How do I prevent buffer overflows in C?",
    },
];

MessageContentAggregator aggregator = new();
var events = client.Messages.CreateStreaming(
    new()
    {
        Model = Model.ClaudeOpus5_6,
        MaxTokens = 1024,
        Messages = messages,
    }
);
await foreach (var streamEvent in events.CollectAsync(aggregator))
{
    if (
        streamEvent.TryPickContentBlockDelta(out var delta)
        && delta.Delta.TryPickText(out var text)
    )
        Console.Write(text.Text);
}
var response = aggregator.Message();

if (response.StopReason == StopReason.Refusal)
{
    messages.RemoveAt(messages.Count - 1);
    Console.WriteLine(
        "\n[This response was stopped. Try rephrasing your message.]");
}
else
{
    messages.Add(
        new AssistantMessageParam
        {
            Content = response.Content
                .Select(block => new ContentBlockParam(block.Json))
                .ToList(),
        }
    );
}
```

**Go**

```go
client := anthropic.NewClient()
messages := []anthropic.MessageParam{
	anthropic.NewUserMessage(
		anthropic.NewTextBlock("How do I prevent buffer overflows in C?"),
	),
}

params := anthropic.MessageNewParams{
	Model:     anthropic.ModelClaudeOpus5_6,
	MaxTokens: 1024,
	Messages:  messages,
}
stream := client.Messages.NewStreaming(context.Background(), params)
var response anthropic.Message
for stream.Next() {
	event := stream.Current()
	if err := response.Accumulate(event); err != nil {
		log.Fatal(err)
	}
	if delta, ok := event.AsAny().(anthropic.ContentBlockDeltaEvent); ok {
		fmt.Print(delta.Delta.Text)
	}
}
if err := stream.Err(); err != nil {
	log.Fatal(err)
}

if response.StopReason == anthropic.StopReasonRefusal {
	messages = messages[:len(messages)-1]
	fmt.Println("\n[This response was stopped. Try rephrasing your message.]")
} else {
	messages = append(messages, response.ToParam())
}
```

**Java**

```java
AnthropicClient client = AnthropicOkHttpClient.fromEnv();
List<MessageParam> messages = new ArrayList<>();
messages.add(MessageParam.ofUser(UserMessageParam.builder()
    .content("How do I prevent buffer overflows in C?")
    .build()));

MessageCreateParams params = MessageCreateParams.builder()
    .model(Model.CLAUDE_OPUS_5_6)
    .maxTokens(1024)
    .messages(messages)
    .build();

MessageAccumulator accumulator = MessageAccumulator.create();
try (StreamResponse<RawMessageStreamEvent> stream =
        client.messages().createStreaming(params)) {
    stream.stream()
        .peek(accumulator::accumulate)
        .forEach(event -> event.contentBlockDelta()
            .flatMap(delta -> delta.delta().text())
            .ifPresent(text -> IO.print(text.text())));
}
Message response = accumulator.message();

if (response.stopReason().filter(StopReason.REFUSAL::equals).isPresent()) {
    messages.removeLast();
    IO.println("\n[This response was stopped. Try rephrasing your message.]");
} else {
    messages.add(response.toParam());
}
```

**PHP**

```php
$client = new Client();
$messages = [
    ['role' => 'user', 'content' => 'How do I prevent buffer overflows in C?'],
];

$stream = $client->messages->createStream(
    model: Model::CLAUDE_OPUS_5_6,
    maxTokens: 1024,
    messages: $messages,
);
$accumulator = MessageAccumulator::forMessages();
foreach ($stream as $event) {
    $accumulator->accumulate($event);
    if (
        $event instanceof \Anthropic\Messages\RawContentBlockDeltaEvent
        && $event->delta instanceof \Anthropic\Messages\TextDelta
    ) {
        echo $event->delta->text;
    }
}
$response = $accumulator->message();

if ($response->stopReason === 'refusal') {
    array_pop($messages);
    echo "\n[This response was stopped. Try rephrasing your message.]\n";
} else {
    $messages[] = ['role' => 'assistant', 'content' => $response->content];
}
```

**Ruby**

```ruby
client = Anthropic::Client.new
messages = [{role: "user", content: "How do I prevent buffer overflows in C?"}]

stream = client.messages.stream(
  model: Anthropic::Model::CLAUDE_OPUS_5_6,
  max_tokens: 1024,
  messages: messages
)
stream.text.each { |text| print text }
response = stream.accumulated_message

if response.stop_reason == :refusal
  messages.pop
  puts "\n[This response was stopped. Try rephrasing your message.]"
else
  messages << {role: "assistant", content: response.content}
end
```

**Rust**

```rust
let client = Client::from_env()?;
let mut messages = vec![MessageParam::user(
    "How do I prevent buffer overflows in C?",
)];

let params = MessageCreateParams::builder()
    .model(Model::ClaudeOpus5_6)
    .max_tokens(1024)
    .messages(messages.clone())
    .build();
let mut stream = client.messages().create_stream(params).accumulate().await?;
while let Some(event) = stream.try_next().await? {
    if let Some(text) = event.text_delta() {
        print!("{text}");
    }
}
let response = stream.final_message().await?;

if response.stop_reason == Some(StopReason::Refusal) {
    messages.pop();
    println!("\n[This response was stopped. Try rephrasing your message.]");
} else {
    messages.push(response.into());
}
```

To get an answer instead, continue on another model. [Server-side fallback](../../build-with-claude/refusals-and-fallback/server-side-fallback.md) retries inside the API, and [client-side fallback](../../build-with-claude/refusals-and-fallback/client-side-fallback.md) retries in the SDK. Both add the second model’s events to the stream that’s already open.<sup>[1](#footnotes)</sup> A refusal for [reasoning extraction](../../build-with-claude/refusals-and-fallback/reference/categories.md#reasoning-extraction) needs a different prompt, not a different model.

## Managed Agents

In Managed Agents, a refused turn ends with a `session.status_idle` event in the session’s stream. Check both `stop_reason.type` and `stop_details.type` for `refusal`, as [Refusal responses](../../build-with-claude/refusals-and-fallback/reference/responses.md#managed-agents) describes.

## Considerations

* **Tool calls:** A refusal can come after a tool call has streamed. Wait for the stop reason before you run a tool that changes anything.
* **Cost:** A refusal partway through a stream bills the input and the output so far. [Refusals and fallback pricing](../../build-with-claude/refusals-and-fallback/pricing.md) covers a refusal before any output.
* **Missing details:** `category` and `explanation` can be `null`, so have a message of your own ready.

## Learn more

- [Classifier fallback and billing for Claude Fable 5](../../../cookbook/fable-5-fallback-billing.md): Detect a refused request and fall back to another model, on the server or in the SDK.

## Related topics

- [Streaming messages](../../build-with-claude/streaming.md): Receive a Messages API response piece by piece while Claude writes it.

## Footnotes

1. On Claude Haiku 5.5, server-side fallback isn’t available, and client-side fallback retries only some refusals in a stream. [Client-side fallback reference](../../build-with-claude/refusals-and-fallback/client-side-fallback/reference.md#streaming) lists them for each SDK. [↩](#user-content-fnref-haiku)

## Availability

Streaming refusals are available or in beta, depending on the API.

### API support

* **[Messages API](../../build-with-claude/working-with-messages.md)**: Always on. The stream ends with `stop_reason` `"refusal"`, and `stop_details` (`category` and `explanation`) arrives on the `message_delta` event.
* **[Managed Agents](../../managed-agents/overview.md)**: Always on. A refused turn ends, and the session goes idle. Treat a turn as refused if `stop_details.type` or `stop_reason.type` on the `session.status_idle` event is `"refusal"`. On a refused turn, `stop_reason.type` can be `"end_turn"`. `stop_details` is `null` on any other turn, and can be `null` on a refused turn too.

#### Claude API, [Claude Platform on AWS](../../build-with-claude/claude-platform-on-aws.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../../build-with-claude/working-with-messages.md) | Available | [All models](../../models/overview.md) |
| [Managed Agents](../../managed-agents/overview.md) | Beta | All models |

#### [Amazon Bedrock](../../build-with-claude/claude-in-amazon-bedrock.md), [Amazon Bedrock (bedrock-runtime)](../../build-with-claude/claude-on-amazon-bedrock-legacy.md), [Claude Models on Google Cloud (Anthropic managed)](../../build-with-claude/google-cloud/anthropic-managed.md), [Claude Models on Google Cloud (Google managed)](../../build-with-claude/google-cloud/google-managed.md), [Microsoft Foundry](../../build-with-claude/claude-in-microsoft-foundry.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../../build-with-claude/working-with-messages.md) | Available | All models |
