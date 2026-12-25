---
title: "Thinking titles"
source_url: https://platform.claude.com/docs/en/build-with-claude/thinking/titles
description: "Stream short status lines that say what Claude is working on while it thinks."
---

# Thinking titles

> **Thinking titles are in beta:** Send the `thinking-display-titles-2026-12-01` beta with each request.

**API support**: Usage differs by product.

* **Messages API**: Stream the request, and set `thinking.display` to `"titles"`.
* **Managed Agents**: Not available. An agent has no `thinking` field, so it has no display setting.

A thinking title is a short status line that says what Claude is working on. Titles stream while Claude thinks, so your interface can show progress during long reasoning.

## When to use thinking titles

Use thinking titles when you:

* Stream responses, and users wait with no text while Claude thinks
* Want a status line during the reasoning, not the reasoning itself

[Show a summary of the thinking](../thinking.md#show-a-summary-of-the-thinking) when you want to show the reasoning. Use [progress updates](progress-updates.md) when you want only the notes between tool calls.

Thinking titles are available only on the Messages API. With Managed Agents, follow an agent’s progress with [session events](../../managed-agents/events-and-streaming.md).

## What thinking titles do

Titles take the place of the summary in each thinking block, so a request gets titles or summaries, not both. They work on Claude 4 and later models, with [adaptive thinking](adaptive.md) or [extended thinking](../extended-thinking.md). If a request can’t get titles, such as when it doesn’t stream, the API treats `"titles"` as `"omitted"`.

## Show thinking titles

Stream the request, set `display` to `"titles"`, and send the beta.

**cURL**

```bash
# The token comes from ant auth login. A workload or key holder sends its own credential.
curl https://api.anthropic.com/v1/messages \
  -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: thinking-display-titles-2026-12-01" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 16000,
    "stream": true,
    "thinking": {
      "type": "adaptive",
      "display": "titles"
    },
    "messages": [
      {
        "role": "user",
        "content": "In five steps, plan a no-downtime move of a 2 TB orders table."
      }
    ]
  }'
```

**CLI**

```bash
ant beta:messages create \
  --beta thinking-display-titles-2026-12-01 \
  --model claude-opus-5-6 \
  --max-tokens 16000 \
  --thinking '{type: adaptive, display: titles}' \
  --message '{role: user, content: "In five steps, plan a no-downtime move of a 2 TB orders table."}' \
  --stream
```

**Python**

```python
client = anthropic.Anthropic()

with client.beta.messages.stream(
    model="claude-opus-5-6",
    max_tokens=16000,
    betas=["thinking-display-titles-2026-12-01"],
    thinking={"type": "adaptive", "display": "titles"},
    messages=[
        {
            "role": "user",
            "content": "In five steps, plan a no-downtime move of a 2 TB orders table.",
        }
    ],
) as stream:
    for event in stream:
        match event.type:
            case "thinking":
                print(event.thinking, end="", flush=True)
            case "text":
                print(event.text, end="", flush=True)
```

**TypeScript**

```typescript
const client = new Anthropic();

const stream = client.beta.messages.stream({
  model: "claude-opus-5-6",
  max_tokens: 16000,
  betas: ["thinking-display-titles-2026-12-01"],
  thinking: { type: "adaptive", display: "titles" },
  messages: [
    { role: "user", content: "In five steps, plan a no-downtime move of a 2 TB orders table." }
  ]
});

stream.on("thinking", (title) => process.stdout.write(title));
stream.on("text", (text) => process.stdout.write(text));
await stream.done();
```

**C#**

```csharp
using Anthropic.Models.Beta.Messages;
using Model = Anthropic.Models.Messages.Model;

AnthropicClient client = new();

var parameters = new MessageCreateParams
{
    Model = Model.ClaudeOpus5_6,
    MaxTokens = 16000,
    Betas = ["thinking-display-titles-2026-12-01"],
    Thinking = new BetaThinkingConfigAdaptive { Display = Display.Titles },
    Messages = [new BetaUserMessageParam { Content = "In five steps, plan a no-downtime move of a 2 TB orders table." }]
};

await foreach (var rawEvent in client.Beta.Messages.CreateStreaming(parameters))
{
    if (rawEvent.TryPickContentBlockDelta(out var delta))
    {
        if (delta.Delta.TryPickThinking(out var thinkingDelta))
        {
            Console.Write(thinkingDelta.Thinking);
        }
        else if (delta.Delta.TryPickText(out var textDelta))
        {
            Console.Write(textDelta.Text);
        }
    }
}
```

**Go**

```go
client := anthropic.NewClient()

stream := client.Beta.Messages.NewStreaming(context.TODO(), anthropic.BetaMessageNewParams{
	Model:     anthropic.ModelClaudeOpus5_6,
	MaxTokens: 16000,
	Betas:     []anthropic.AnthropicBeta{"thinking-display-titles-2026-12-01"},
	Thinking: anthropic.BetaThinkingConfigParamUnion{
		OfAdaptive: &anthropic.BetaThinkingConfigAdaptiveParam{
			Display: anthropic.BetaThinkingConfigAdaptiveDisplayTitles,
		},
	},
	Messages: []anthropic.BetaMessageParam{
		anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("In five steps, plan a no-downtime move of a 2 TB orders table.")),
	},
})

for stream.Next() {
	if event, ok := stream.Current().AsAny().(anthropic.BetaRawContentBlockDeltaEvent); ok {
		switch delta := event.Delta.AsAny().(type) {
		case anthropic.BetaThinkingDelta:
			fmt.Print(delta.Thinking)
		case anthropic.BetaTextDelta:
			fmt.Print(delta.Text)
		}
	}
}
if err := stream.Err(); err != nil {
	log.Fatal(err)
}
```

**Java**

```java
import com.anthropic.models.beta.messages.BetaThinkingConfigAdaptive;
import com.anthropic.models.beta.messages.MessageCreateParams;

void main() {
    AnthropicClient client = AnthropicOkHttpClient.fromEnv();

    MessageCreateParams params = MessageCreateParams.builder()
        .model(Model.CLAUDE_OPUS_5_6)
        .maxTokens(16000L)
        .addBeta("thinking-display-titles-2026-12-01")
        .thinking(BetaThinkingConfigAdaptive.builder()
            .display(BetaThinkingConfigAdaptive.Display.TITLES)
            .build())
        .addUserMessage("In five steps, plan a no-downtime move of a 2 TB orders table.")
        .build();

    try (var streamResponse = client.beta().messages().createStreaming(params)) {
        streamResponse.stream()
            .flatMap(event -> event.contentBlockDelta().stream())
            .forEach(event -> {
                event.delta().thinking().ifPresent(delta -> IO.print(delta.thinking()));
                event.delta().text().ifPresent(delta -> IO.print(delta.text()));
            });
    }
}
```

**PHP**

```php
use Anthropic\Beta\Messages\BetaRawContentBlockDeltaEvent;
use Anthropic\Beta\Messages\BetaTextDelta;
use Anthropic\Beta\Messages\BetaThinkingDelta;
use Anthropic\Messages\Model;

$client = new Client();

$stream = $client->beta->messages->createStream(
    model: Model::CLAUDE_OPUS_5_6,
    maxTokens: 16000,
    betas: ['thinking-display-titles-2026-12-01'],
    thinking: ['type' => 'adaptive', 'display' => 'titles'],
    messages: [
        ['role' => 'user', 'content' => 'In five steps, plan a no-downtime move of a 2 TB orders table.']
    ],
);

foreach ($stream as $event) {
    if ($event instanceof BetaRawContentBlockDeltaEvent) {
        echo match (true) {
            $event->delta instanceof BetaThinkingDelta => $event->delta->thinking,
            $event->delta instanceof BetaTextDelta => $event->delta->text,
            default => '',
        };
    }
}
```

**Ruby**

```ruby
client = Anthropic::Client.new

stream = client.beta.messages.stream(
  model: Anthropic::Model::CLAUDE_OPUS_5_6,
  max_tokens: 16000,
  betas: ["thinking-display-titles-2026-12-01"],
  thinking: { type: "adaptive", display: "titles" },
  messages: [
    { role: "user", content: "In five steps, plan a no-downtime move of a 2 TB orders table." }
  ]
)

stream.each do |event|
  case event
  when Anthropic::Streaming::ThinkingEvent
    print event.thinking
  when Anthropic::Streaming::TextEvent
    print event.text
  end
end
```

**Rust**

```rust
use std::io::{Write, stdout};

use anthropic::{
    Client,
    types::{
        beta::{
            AnthropicBeta,
            messages::{
                BetaContentBlockDelta, BetaMessageParam, BetaMessageStreamEvent,
                BetaThinkingConfigAdaptive, BetaThinkingDisplayMode, MessageCreateParams,
            },
        },
        messages::Model,
    },
};

#[tokio::main]
async fn main() -> anthropic::Result<()> {
    let client = Client::from_env()?;

    let question =
        BetaMessageParam::user("In five steps, plan a no-downtime move of a 2 TB orders table.");
    let params = MessageCreateParams::builder()
        .model(Model::ClaudeOpus5_6)
        .max_tokens(16_000)
        .messages([question])
        .add_beta(AnthropicBeta::ThinkingDisplayTitles2026_12_01)
        .thinking(BetaThinkingConfigAdaptive::new().display(BetaThinkingDisplayMode::Titles))
        .build();

    let mut stream = client.beta().messages().create_stream(params).await?;
    while let Some(event) = stream.try_next().await? {
        if let BetaMessageStreamEvent::ContentBlockDelta(event) = event {
            match event.delta {
                BetaContentBlockDelta::Thinking(delta) => print!("{}", delta.thinking),
                BetaContentBlockDelta::Text(delta) => print!("{}", delta.text),
                _ => {}
            }
            stdout().flush()?;
        }
    }
    Ok(())
}
```

Each title arrives as its own `thinking_delta` event and ends in a newline. Show the latest title, and skip events whose `thinking` string is empty.

**Output**

```sse
event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"thinking_delta","thinking":"Outlining the provisioning and replication setup step.\n"}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"thinking_delta","thinking":""}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"thinking_delta","thinking":"Outlining the bulk copy and change capture step.\n"}}
```

## Best practices

* **Show your own indicator until a title arrives:** A block can have several titles or none.
* **Don’t treat a pause as a stall:** Titles can stop before the reasoning ends. To keep showing progress, add an [estimated token count](reference/blocks.md#show-progress-while-claude-thinks) to the same stream.
* **Don’t parse titles:** Their wording, number, and language can change.
* **Send the blocks back unchanged:** They work like any other `thinking` block, under the rules in [Send thinking blocks back](reference/blocks.md#send-thinking-blocks-back).

## Considerations

* **Cost:** You pay for the full thinking tokens. [Thinking pricing](pricing.md) shows how to measure them.
* **Missing beta:** Without the beta header, `"titles"` returns a 400 error. To send the header on a cloud platform, see [Beta features on other platforms](../../../api-reference/beta-headers.md#beta-features-on-other-platforms).
* **Amazon Bedrock:** On the `bedrock-runtime` endpoint, Claude 4.6 and earlier models might reject the header with a 400 error. If so, omit it and use another display value.
* **HIPAA:** Titles aren’t eligible for [HIPAA readiness](../../manage-claude/api-and-data-retention.md#hipaa-readiness). If your organization is HIPAA-enabled, any request that sends the titles beta header returns a 400 error. Omit the header, and use a display value other than `"titles"`.

## Reference

- [Thinking configuration](reference/configuration.md): The `thinking` field, what each model does with each value, display defaults, and the limits that apply with thinking.
- [Thinking blocks](reference/blocks.md): The thinking and redacted thinking blocks in a response, their summaries and signatures, how they stream, and how to send them back.

## Availability

Thinking titles are in beta on select models and eligible for zero data retention.

### API support

* **[Messages API](../working-with-messages.md)**: Stream the request, and set `thinking.display` to `"titles"`.
* **[Managed Agents](../../managed-agents/overview.md)**: Not available. An agent has no `thinking` field, so it has no display setting.

#### Claude API, [Amazon Bedrock](../claude-in-amazon-bedrock.md), [Claude Platform on AWS](../claude-platform-on-aws.md), [Claude Models on Google Cloud (Anthropic managed)](../google-cloud/anthropic-managed.md), [Claude Models on Google Cloud (Google managed)](../google-cloud/google-managed.md), [Microsoft Foundry](../claude-in-microsoft-foundry.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../working-with-messages.md) | Beta | [All models](../../models/overview.md) |

#### [Amazon Bedrock (bedrock-runtime)](../claude-on-amazon-bedrock-legacy.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../working-with-messages.md) | Beta | [Claude Fable 5.2](../../models/fable-5-2/overview.md), [Claude Mythos 5.2](../../models/mythos-5-2/overview.md), [Claude Fable 5.1](../../models/fable-5-1/overview.md), [Claude Mythos 5.1](../../models/mythos-5-1/overview.md), [Claude Fable 5](../../models/fable-5/overview.md), [Claude Opus 5.6](../../models/opus-5-6/overview.md), [Claude Opus 5.5](../../models/opus-5-5/overview.md), [Claude Opus 5](../../models/opus-5/overview.md), [Claude Opus 4.8](../../models/opus-4-8/overview.md), [Claude Opus 4.7](../../models/opus-4-7/overview.md), [Claude Sonnet 5.6](../../models/sonnet-5-6/overview.md), [Claude Sonnet 5.5](../../models/sonnet-5-5/overview.md), [Claude Sonnet 5](../../models/sonnet-5/overview.md), [Claude Haiku 5.5](../../models/haiku-5-5/overview.md) |
| [Messages API](../working-with-messages.md) | Beta<sup>1</sup> | [Claude Opus 4.6](../../models/opus-4-6/overview.md), [Claude Opus 4.5](../../models/opus-4-5/overview.md), [Claude Sonnet 4.6](../../models/sonnet-4-6/overview.md), [Claude Haiku 4.5](../../models/haiku-4-5/overview.md) |

1. Claude 4.6 and earlier models might reject the beta header with a 400 error.

### Required beta headers

[Beta headers overview](../../../api-reference/beta-headers.md)

Beta headers allow you to access experimental features and new model capabilities before they become part of the standard API.

* `thinking-display-titles-2026-12-01`

### Data handling

[Data handling overview](../../manage-claude/api-and-data-retention.md#feature-eligibility)

| Item | Zero data retention | HIPAA |
| --- | --- | --- |
| Status | Eligible (restrictions apply to [Covered Models](../../manage-claude/api-and-data-retention.md#model-specific-data-retention-requirements)) | Not eligible |
| Details | — | A request from a HIPAA-enabled organization that sends the beta header returns a 400 error. |

Applicable endpoints:

* `/v1/messages` with `display: "titles"`
