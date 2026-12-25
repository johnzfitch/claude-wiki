---
title: "Cache diagnostics"
source_url: https://platform.claude.com/docs/en/build-with-claude/cache-diagnostics
description: "Diagnose unexpected prompt cache misses by comparing consecutive requests and identifying exactly where the prompt prefix diverged."
---

# Cache diagnostics

[Prompt caching](prompt-caching.md) cuts latency and cost significantly, but only when the beginning of your prompt is byte-for-byte identical to a recent request. A reordered tool, a timestamp interpolated into your system prompt, or an edit to an earlier message can silently invalidate the cache. Without cache diagnostics, the only signal is `usage.cache_read_input_tokens` dropping to zero, with no indication of what changed.

Cache diagnostics closes that gap. Pass the `id` of your previous response, and the API compares the two requests. It tells you where they diverged (the model, the system prompt, the tools, or the message history), so you can fix the root cause instead of guessing.

## How cache diagnostics works

For each request that includes the `diagnostics` object, the API stores a lightweight fingerprint keyed by the response `id`. It stores nothing for requests that omit the object. On your next request, include the previous response’s `id` as `diagnostics.previous_message_id`. The API rebuilds the fingerprint for the new request, compares it against the stored one, and attaches a `diagnostics` object to the response describing the first point of divergence.

The comparison is about request structure, independent of whether the cache actually hit. See [Reading diagnostics alongside usage](#reading-diagnostics-alongside-usage) for how to combine the `diagnostics` result with `usage.cache_read_input_tokens`.

Fingerprints contain only hashes and token-count estimates (never raw prompt content), are retained for a limited time, are scoped to your organization and workspace, and are not used for any other purpose.

## Basic usage

Include the `diagnostics` object on every turn. The object is the opt-in: the API stores a fingerprint only for requests that include it. On the first turn, pass `"previous_message_id": null` to opt in without a prior message to compare against. On subsequent turns, pass the `id` from the previous response.

**cURL**

```bash
# Turn 1: establish the cache and opt in to diagnostics
curl -sS --fail-with-body https://api.anthropic.com/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 1024,
    "cache_control": {"type": "ephemeral"},
    "system": "You are an AI assistant analyzing a large document. <document>...</document>",
    "messages": [{"role": "user", "content": "Summarize section 1."}],
    "diagnostics": {"previous_message_id": null}
  }'

# Turn 2: pass the id from the turn 1 response as previous_message_id, so the API can compare prefixes.
# In the response, diagnostics: null means no divergence was found.
curl -sS --fail-with-body https://api.anthropic.com/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 1024,
    "cache_control": {"type": "ephemeral"},
    "system": "You are an AI assistant analyzing a large document. <document>...</document>",
    "messages": [
      {"role": "user", "content": "Summarize section 1."},
      {"role": "assistant", "content": "Section 1 covers..."},
      {"role": "user", "content": "Now summarize section 2."}
    ],
    "diagnostics": {"previous_message_id": "'"$message_id"'"}
  }'
```

**CLI**

```bash
# Turn 1: establish the cache and opt in to diagnostics
ant beta:messages create <<'YAML'
model: claude-opus-5-6
max_tokens: 1024
cache_control:
  type: ephemeral
system: "You are an AI assistant analyzing a large document. <document>...</document>"
messages:
  - role: user
    content: Summarize section 1.
diagnostics:
  previous_message_id: null
YAML

# Turn 2: pass the id from the turn 1 response as previous_message_id
ant beta:messages create <<YAML
model: claude-opus-5-6
max_tokens: 1024
cache_control:
  type: ephemeral
system: "You are an AI assistant analyzing a large document. <document>...</document>"
messages:
  - role: user
    content: Summarize section 1.
  - role: assistant
    content: Section 1 covers...
  - role: user
    content: Now summarize section 2.
diagnostics:
  previous_message_id: $message_id
YAML
```

**Python**

```python
client = anthropic.Anthropic()

SYSTEM = "You are an AI assistant analyzing a large document. <document>...</document>"

# Turn 1: opt in with previous_message_id=None
r1 = client.beta.messages.create(
    model="claude-opus-5-6",
    max_tokens=1024,
    cache_control={"type": "ephemeral"},
    system=SYSTEM,
    messages=[{"role": "user", "content": "Summarize section 1."}],
    diagnostics={"previous_message_id": None},
)

# Turn 2: reference the previous response id
r2 = client.beta.messages.create(
    model="claude-opus-5-6",
    max_tokens=1024,
    cache_control={"type": "ephemeral"},
    system=SYSTEM,
    messages=[
        {"role": "user", "content": "Summarize section 1."},
        {"role": "assistant", "content": r1.content},
        {"role": "user", "content": "Now summarize section 2."},
    ],
    diagnostics={"previous_message_id": r1.id},
)

diagnostics = r2.diagnostics
if diagnostics is None:
    print("No divergence detected.")
elif diagnostics.cache_miss_reason is None:
    print("Comparison still pending.")
else:
    print(f"cache_miss_reason: {diagnostics.cache_miss_reason.type}")
```

**TypeScript**

```typescript
const client = new Anthropic();

const SYSTEM = "You are an AI assistant analyzing a large document. <document>...</document>";

// Turn 1: opt in with previous_message_id: null
const r1 = await client.beta.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 1024,
  cache_control: { type: "ephemeral" },
  system: SYSTEM,
  messages: [{ role: "user", content: "Summarize section 1." }],
  diagnostics: { previous_message_id: null }
});

// Turn 2: reference the previous response id
const r2 = await client.beta.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 1024,
  cache_control: { type: "ephemeral" },
  system: SYSTEM,
  messages: [
    { role: "user", content: "Summarize section 1." },
    { role: "assistant", content: r1.content },
    { role: "user", content: "Now summarize section 2." }
  ],
  diagnostics: { previous_message_id: r1.id }
});

if (r2.diagnostics === null) {
  console.log("No divergence detected.");
} else if (r2.diagnostics.cache_miss_reason === null) {
  console.log("Comparison still pending.");
} else {
  console.log(`cache_miss_reason: ${r2.diagnostics.cache_miss_reason.type}`);
}
```

**C#**

```csharp
using Anthropic.Models.Beta;
using Anthropic.Models.Beta.Messages;
using Messages = Anthropic.Models.Messages;

AnthropicClient client = new();

var system = "You are an AI assistant analyzing a large document. <document>...</document>";

var r1 = await client.Beta.Messages.Create(
    new()
    {
        Model = Messages::Model.ClaudeOpus5_6,
        MaxTokens = 1024,
        CacheControl = new(),
        System = system,
        Messages = [new BetaUserMessageParam { Content = "Summarize section 1." }],
        Diagnostics = new() { PreviousMessageID = null },
    }
);

var r2 = await client.Beta.Messages.Create(
    new()
    {
        Model = Messages::Model.ClaudeOpus5_6,
        MaxTokens = 1024,
        CacheControl = new(),
        System = system,
        Messages =
        [
            new BetaUserMessageParam { Content = "Summarize section 1." },
            new BetaAssistantMessageParam
            {
                Content = r1.Content.Select(block => new BetaContentBlockParam(block.Json)).ToList(),
            },
            new BetaUserMessageParam { Content = "Now summarize section 2." },
        ],
        Diagnostics = new() { PreviousMessageID = r1.ID },
    }
);

Console.WriteLine(r2.Diagnostics switch
{
    null => "No divergence detected.",
    { CacheMissReason: null } => "Comparison still pending.",
    { CacheMissReason.Type: var type } => $"cache_miss_reason: {type.Raw()}",
});
```

**Go**

```go
client := anthropic.NewClient()
ctx := context.Background()

system := []anthropic.BetaTextBlockParam{
	{Text: "You are an AI assistant analyzing a large document. <document>...</document>"},
}

r1, err := client.Beta.Messages.New(ctx, anthropic.BetaMessageNewParams{
	Model:        anthropic.ModelClaudeOpus5_6,
	MaxTokens:    1024,
	CacheControl: anthropic.BetaCacheControlEphemeralParam{},
	System:       system,
	Messages: []anthropic.BetaMessageParam{
		anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("Summarize section 1.")),
	},
	Diagnostics: anthropic.BetaDiagnosticsParam{
		PreviousMessageID: param.Null[string](),
	},
})
if err != nil {
	panic(err)
}

r2, err := client.Beta.Messages.New(ctx, anthropic.BetaMessageNewParams{
	Model:        anthropic.ModelClaudeOpus5_6,
	MaxTokens:    1024,
	CacheControl: anthropic.BetaCacheControlEphemeralParam{},
	System:       system,
	Messages: []anthropic.BetaMessageParam{
		anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("Summarize section 1.")),
		r1.ToParam(),
		anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("Now summarize section 2.")),
	},
	Diagnostics: anthropic.BetaDiagnosticsParam{
		PreviousMessageID: anthropic.String(r1.ID),
	},
})
if err != nil {
	panic(err)
}

switch {
case !r2.JSON.Diagnostics.Valid():
	fmt.Println("No divergence detected.")
case !r2.Diagnostics.JSON.CacheMissReason.Valid():
	fmt.Println("Comparison still pending.")
default:
	fmt.Printf("cache_miss_reason: %s\n", r2.Diagnostics.CacheMissReason.Type)
}
```

**Java**

```java
import com.anthropic.models.beta.messages.BetaCacheControlEphemeral;
import com.anthropic.models.beta.messages.BetaDiagnosticsParam;
import com.anthropic.models.beta.messages.MessageCreateParams;
import com.anthropic.models.messages.Model;

void main() {
    var client = AnthropicOkHttpClient.fromEnv();

    var system = "You are an AI assistant analyzing a large document. <document>...</document>";

    var r1 = client.beta().messages().create(
        MessageCreateParams.builder()
            .model(Model.CLAUDE_OPUS_5_6)
            .maxTokens(1024)
            .cacheControl(BetaCacheControlEphemeral.builder().build())
            .system(system)
            .addUserMessage("Summarize section 1.")
            // Pass null on the first turn to opt in without a prior message to compare.
            .diagnostics(BetaDiagnosticsParam.builder().previousMessageId((String) null).build())
            .build()
    );

    var r2 = client.beta().messages().create(
        MessageCreateParams.builder()
            .model(Model.CLAUDE_OPUS_5_6)
            .maxTokens(1024)
            .cacheControl(BetaCacheControlEphemeral.builder().build())
            .system(system)
            .addUserMessage("Summarize section 1.")
            .addMessage(r1)
            .addUserMessage("Now summarize section 2.")
            .diagnostics(BetaDiagnosticsParam.builder().previousMessageId(r1.id()).build())
            .build()
    );

    if (r2.diagnostics().isEmpty()) {
        IO.println("No divergence detected.");
    } else if (r2.diagnostics().get().cacheMissReason().isEmpty()) {
        IO.println("Comparison still pending.");
    } else {
        var reason = r2.diagnostics().get().cacheMissReason().get();
        IO.println("cache_miss_reason: " + reason.type().asString());
    }
}
```

**PHP**

```php
use Anthropic\Beta\Messages\BetaCacheControlEphemeral;
use Anthropic\Beta\Messages\BetaDiagnosticsParam;
use Anthropic\Messages\Model;

$client = new Client();

$system = 'You are an AI assistant analyzing a large document. <document>...</document>';

$r1 = $client->beta->messages->create(
    model: Model::CLAUDE_OPUS_5_6,
    maxTokens: 1024,
    cacheControl: new BetaCacheControlEphemeral,
    system: $system,
    messages: [
        ['role' => 'user', 'content' => 'Summarize section 1.'],
    ],
    diagnostics: (new BetaDiagnosticsParam)->withPreviousMessageID(null),
);

$r2 = $client->beta->messages->create(
    model: Model::CLAUDE_OPUS_5_6,
    maxTokens: 1024,
    cacheControl: new BetaCacheControlEphemeral,
    system: $system,
    messages: [
        ['role' => 'user', 'content' => 'Summarize section 1.'],
        ['role' => 'assistant', 'content' => $r1->content],
        ['role' => 'user', 'content' => 'Now summarize section 2.'],
    ],
    diagnostics: (new BetaDiagnosticsParam)->withPreviousMessageID($r1->id),
);

echo match (true) {
    $r2->diagnostics === null => "No divergence detected.\n",
    $r2->diagnostics->cacheMissReason === null => "Comparison still pending.\n",
    default => "cache_miss_reason: {$r2->diagnostics->cacheMissReason->type}\n",
};
```

**Ruby**

```ruby
client = Anthropic::Client.new

SYSTEM = "You are an AI assistant analyzing a large document. <document>...</document>"

r1 = client.beta.messages.create(
  model: Anthropic::Model::CLAUDE_OPUS_5_6,
  max_tokens: 1024,
  cache_control: {type: "ephemeral"},
  system_: SYSTEM,
  messages: [
    {role: "user", content: "Summarize section 1."}
  ],
  diagnostics: {previous_message_id: nil}
)

r2 = client.beta.messages.create(
  model: Anthropic::Model::CLAUDE_OPUS_5_6,
  max_tokens: 1024,
  cache_control: {type: "ephemeral"},
  system_: SYSTEM,
  messages: [
    {role: "user", content: "Summarize section 1."},
    {role: "assistant", content: r1.content},
    {role: "user", content: "Now summarize section 2."}
  ],
  diagnostics: {previous_message_id: r1.id}
)

case r2.diagnostics
in nil
  puts "No divergence detected."
in {cache_miss_reason: nil}
  puts "Comparison still pending."
in {cache_miss_reason: {type:}}
  puts "cache_miss_reason: #{type}"
end
```

**Rust**

```rust
use anthropic::{
    Client, Nullable,
    types::{
        beta::messages::{
            BetaCacheControl, BetaDiagnosticsParam, BetaMessageParam, MessageCreateParams,
        },
        messages::Model,
    },
};

#[tokio::main]
async fn main() -> anthropic::Result<()> {
    let client = Client::from_env()?;

    let system = "You are an AI assistant analyzing a large document. <document>...</document>";

    // Turn 1: opt in with a previous_message_id of null
    let question = BetaMessageParam::user("Summarize section 1.");
    let params = MessageCreateParams::builder()
        .model(Model::ClaudeOpus5_6)
        .max_tokens(1024)
        .messages([question])
        .cache_control(BetaCacheControl::ephemeral())
        .system(system)
        .diagnostics(BetaDiagnosticsParam::new().previous_message_id(Nullable::Null))
        .build();
    let first = client.beta().messages().create(&params).await?;

    // Turn 2: reference the previous response id
    let params = params
        .diagnostics(BetaDiagnosticsParam::new().previous_message_id(&first.id))
        .add_message(first)
        .add_message(BetaMessageParam::user("Now summarize section 2."));
    let second = client.beta().messages().create(params).await?;

    match second.diagnostics {
        None => println!("No divergence detected."),
        Some(diagnostics) => match diagnostics.cache_miss_reason {
            None => println!("Comparison still pending."),
            Some(reason) => println!("cache_miss_reason: {}", reason.kind()),
        },
    }
    Ok(())
}
```

## Streaming

In streaming responses, `diagnostics` appears on the `message_start` event.

**cURL**

```bash
# Turn 2: stream the response. diagnostics arrives on the message_start event;
# a null value means no divergence was found.
curl -sS --fail-with-body https://api.anthropic.com/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 1024,
    "stream": true,
    "cache_control": {"type": "ephemeral"},
    "system": "You are an AI assistant analyzing a large document. <document>...</document>",
    "messages": [
      {"role": "user", "content": "Summarize section 1."},
      {"role": "assistant", "content": "Section 1 covers..."},
      {"role": "user", "content": "Now summarize section 2."}
    ],
    "diagnostics": {"previous_message_id": "'"$message_id"'"}
  }'
```

**CLI**

```bash
# Turn 2: stream. With --stream the CLI emits each SSE event as one JSON object.
# diagnostics arrives on the message_start event.
ant beta:messages create --stream <<YAML
model: claude-opus-5-6
max_tokens: 1024
cache_control:
  type: ephemeral
system: "You are an AI assistant analyzing a large document. <document>...</document>"
messages:
  - role: user
    content: Summarize section 1.
  - role: assistant
    content: Section 1 covers...
  - role: user
    content: Now summarize section 2.
diagnostics:
  previous_message_id: $message_id
YAML
```

**Python**

```python
# Turn 2: stream, referencing the previous response id
with client.beta.messages.stream(
    model="claude-opus-5-6",
    max_tokens=1024,
    cache_control={"type": "ephemeral"},
    system=SYSTEM,
    messages=[
        {"role": "user", "content": "Summarize section 1."},
        {"role": "assistant", "content": r1.content},
        {"role": "user", "content": "Now summarize section 2."},
    ],
    diagnostics={"previous_message_id": r1.id},
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
    print()
    r2 = stream.get_final_message()

diagnostics = r2.diagnostics
if diagnostics is None:
    print("No divergence detected.")
elif diagnostics.cache_miss_reason is None:
    print("Comparison still pending.")
else:
    print(f"cache_miss_reason: {diagnostics.cache_miss_reason.type}")
```

**TypeScript**

```typescript
const stream = client.beta.messages.stream({
  model: "claude-opus-5-6",
  max_tokens: 1024,
  cache_control: { type: "ephemeral" },
  system: SYSTEM,
  messages: [
    { role: "user", content: "Summarize section 1." },
    { role: "assistant", content: r1.content },
    { role: "user", content: "Now summarize section 2." }
  ],
  diagnostics: { previous_message_id: r1.id }
});

for await (const event of stream) {
  if (event.type === "content_block_delta" && event.delta.type === "text_delta") {
    process.stdout.write(event.delta.text);
  }
}
process.stdout.write("\n");

// diagnostics arrives on message_start and is carried through to the final message
const r2 = await stream.finalMessage();

if (r2.diagnostics === null) {
  console.log("No divergence detected.");
} else if (r2.diagnostics.cache_miss_reason === null) {
  console.log("Comparison still pending.");
} else {
  console.log(`cache_miss_reason: ${r2.diagnostics.cache_miss_reason.type}`);
}
```

**C#**

```csharp
// Turn 2: stream, referencing the previous response id
BetaDiagnostics? diagnostics = null;

var stream = client.Beta.Messages.CreateStreaming(
    new()
    {
        Model = Messages::Model.ClaudeOpus5_6,
        MaxTokens = 1024,
        CacheControl = new(),
        System = system,
        Messages =
        [
            new BetaUserMessageParam { Content = "Summarize section 1." },
            new BetaAssistantMessageParam
            {
                Content = r1.Content.Select(block => new BetaContentBlockParam(block.Json)).ToList(),
            },
            new BetaUserMessageParam { Content = "Now summarize section 2." },
        ],
        Diagnostics = new() { PreviousMessageID = r1.ID },
    }
);

await foreach (var streamEvent in stream)
{
    if (streamEvent.TryPickStart(out var start))
    {
        // diagnostics arrives on the message_start event
        diagnostics = start.Message.Diagnostics;
    }
    else if (streamEvent.TryPickContentBlockDelta(out var delta) && delta.Delta.TryPickText(out var textDelta))
    {
        Console.Write(textDelta.Text);
    }
}
Console.WriteLine();

Console.WriteLine(diagnostics switch
{
    null => "No divergence detected.",
    { CacheMissReason: null } => "Comparison still pending.",
    { CacheMissReason.Type: var type } => $"cache_miss_reason: {type.Raw()}",
});
```

**Go**

```go
// Turn 2: stream, referencing the previous response id
stream := client.Beta.Messages.NewStreaming(ctx, anthropic.BetaMessageNewParams{
	Model:        anthropic.ModelClaudeOpus5_6,
	MaxTokens:    1024,
	CacheControl: anthropic.BetaCacheControlEphemeralParam{},
	System:       system,
	Messages: []anthropic.BetaMessageParam{
		anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("Summarize section 1.")),
		r1.ToParam(),
		anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("Now summarize section 2.")),
	},
	Diagnostics: anthropic.BetaDiagnosticsParam{
		PreviousMessageID: anthropic.String(r1.ID),
	},
})
defer stream.Close()

// diagnostics arrives on message_start; Accumulate carries it into r2
var r2 anthropic.BetaMessage
for stream.Next() {
	if err := r2.Accumulate(stream.Current()); err != nil {
		panic(err)
	}
}
if err := stream.Err(); err != nil {
	panic(err)
}

switch {
case !r2.JSON.Diagnostics.Valid():
	fmt.Println("No divergence detected.")
case !r2.Diagnostics.JSON.CacheMissReason.Valid():
	fmt.Println("Comparison still pending.")
default:
	fmt.Printf("cache_miss_reason: %s\n", r2.Diagnostics.CacheMissReason.Type)
}
```

**Java**

```java
// Turn 2: stream, referencing the previous response id
var params = MessageCreateParams.builder()
    .model(Model.CLAUDE_OPUS_5_6)
    .maxTokens(1024)
    .cacheControl(BetaCacheControlEphemeral.builder().build())
    .system(system)
    .addUserMessage("Summarize section 1.")
    .addMessage(r1)
    .addUserMessage("Now summarize section 2.")
    .diagnostics(BetaDiagnosticsParam.builder().previousMessageId(r1.id()).build())
    .build();

var accumulator = BetaMessageAccumulator.create();
try (var streamResponse = client.beta().messages().createStreaming(params)) {
    streamResponse.stream()
        .peek(accumulator::accumulate)
        .flatMap(event -> event.contentBlockDelta().stream())
        .flatMap(deltaEvent -> deltaEvent.delta().text().stream())
        .forEach(textDelta -> IO.print(textDelta.text()));
    IO.println("");
}

// diagnostics arrives on message_start and is carried through to the accumulated message
var diagnostics = accumulator.message().diagnostics();
if (diagnostics.isEmpty()) {
    IO.println("No divergence detected.");
} else if (diagnostics.get().cacheMissReason().isEmpty()) {
    IO.println("Comparison still pending.");
} else {
    var reason = diagnostics.get().cacheMissReason().get();
    IO.println("cache_miss_reason: " + reason.type().asString());
}
```

**PHP**

```php
// Turn 2: stream, referencing the previous response id
$stream = $client->beta->messages->createStream(
    model: Model::CLAUDE_OPUS_5_6,
    maxTokens: 1024,
    cacheControl: new BetaCacheControlEphemeral,
    system: $system,
    messages: [
        ['role' => 'user', 'content' => 'Summarize section 1.'],
        ['role' => 'assistant', 'content' => $r1->content],
        ['role' => 'user', 'content' => 'Now summarize section 2.'],
    ],
    diagnostics: (new BetaDiagnosticsParam)->withPreviousMessageID($r1->id),
);

$diagnostics = null;
foreach ($stream as $event) {
    switch (true) {
        case $event instanceof \Anthropic\Beta\Messages\BetaRawMessageStartEvent:
            // diagnostics arrives on the message_start event's embedded BetaMessage
            $diagnostics = $event->message->diagnostics;
            break;
        case $event instanceof \Anthropic\Beta\Messages\BetaRawContentBlockDeltaEvent:
            if ($event->delta instanceof \Anthropic\Beta\Messages\BetaTextDelta) {
                echo $event->delta->text;
            }
            break;
    }
}
echo PHP_EOL;

echo match (true) {
    $diagnostics === null => "No divergence detected.\n",
    $diagnostics->cacheMissReason === null => "Comparison still pending.\n",
    default => "cache_miss_reason: {$diagnostics->cacheMissReason->type}\n",
};
```

**Ruby**

```ruby
# Turn 2: stream, referencing the previous response id
stream = client.beta.messages.stream(
  model: Anthropic::Model::CLAUDE_OPUS_5_6,
  max_tokens: 1024,
  cache_control: {type: "ephemeral"},
  system_: SYSTEM,
  messages: [
    {role: "user", content: "Summarize section 1."},
    {role: "assistant", content: r1.content},
    {role: "user", content: "Now summarize section 2."}
  ],
  diagnostics: {previous_message_id: r1.id}
)

stream.each do |event|
  print(event.text) if event.is_a?(Anthropic::Streaming::TextEvent)
end
puts

# diagnostics arrives on message_start and is retained on the accumulated message
r2 = stream.accumulated_message

case r2.diagnostics
in nil
  puts "No divergence detected."
in {cache_miss_reason: nil}
  puts "Comparison still pending."
in {cache_miss_reason: {type:}}
  puts "cache_miss_reason: #{type}"
end
```

**Rust**

```rust
// Turn 2: stream, referencing the previous response id
let params = params
    .diagnostics(BetaDiagnosticsParam::new().previous_message_id(&first.id))
    .add_message(first)
    .add_message(BetaMessageParam::user("Now summarize section 2."));
let call = client.beta().messages().create_stream(params);
let mut stream = call.accumulate().await?;
while let Some(event) = stream.try_next().await? {
    if let Some(text) = event.text_delta() {
        print!("{text}");
        stdout().flush()?;
    }
}
println!();
let second = stream.final_message().await?;

match second.diagnostics {
    None => println!("No divergence detected."),
    Some(diagnostics) => match diagnostics.cache_miss_reason {
        None => println!("Comparison still pending."),
        Some(reason) => println!("cache_miss_reason: {}", reason.kind()),
    },
}
```

The `message_start` event carries the full `diagnostics` field; see [Response format](#response-format) for the possible values.

## Threading diagnostics through a conversation loop

In a multi-turn conversation, carry the latest response `id` forward as `previous_message_id` on every turn. The first iteration passes `null` to opt in; each subsequent iteration passes the `id` from the previous response.

**cURL**

This workflow needs more logic than a single shell command. Use the Anthropic SDK to run the loop. Each turn sends the same HTTP request as in [Basic usage](#basic-usage).

**CLI**

This workflow needs more logic than a single shell command. Use the Anthropic SDK to run the loop. Each turn sends the same request as in [Basic usage](#basic-usage).

**Python**

```python
client = anthropic.Anthropic()

SYSTEM = "You are an AI assistant analyzing a large document. <document>...</document>"

messages = []
prev_id = None

for turn, user_message in enumerate(
    ["Summarize section 1.", "Now section 2.", "Now section 3."]
):
    messages.append({"role": "user", "content": user_message})

    response = client.beta.messages.create(
        model="claude-opus-5-6",
        max_tokens=1024,
        cache_control={"type": "ephemeral"},
        system=SYSTEM,
        messages=messages,
        diagnostics={"previous_message_id": prev_id},
    )

    if (
        response.diagnostics is not None
        and response.diagnostics.cache_miss_reason is not None
    ):
        print(
            f"Turn {turn + 1} cache_miss_reason: {response.diagnostics.cache_miss_reason.type}"
        )

    messages.append({"role": "assistant", "content": response.content})
    prev_id = response.id
```

**TypeScript**

```typescript
import type { BetaMessage, BetaMessageParam } from "@anthropic-ai/sdk/resources/beta";

const client = new Anthropic();

const SYSTEM = "You are an AI assistant analyzing a large document. <document>...</document>";

const prompts = ["Summarize section 1.", "Now section 2.", "Now section 3."];

const messages: BetaMessageParam[] = [];
let prevId: string | null = null;

for (const [turn, prompt] of prompts.entries()) {
  messages.push({ role: "user", content: prompt });

  const response: BetaMessage = await client.beta.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 1024,
    cache_control: { type: "ephemeral" },
    system: SYSTEM,
    messages,
    diagnostics: { previous_message_id: prevId }
  });

  if (response.diagnostics?.cache_miss_reason) {
    console.log(
      `Turn ${turn + 1} cache_miss_reason: ${response.diagnostics.cache_miss_reason.type}`
    );
  }

  messages.push({ role: "assistant", content: response.content });
  prevId = response.id;
}
```

**C#**

```csharp
using Anthropic.Models.Beta;
using Anthropic.Models.Beta.Messages;
using Messages = Anthropic.Models.Messages;

AnthropicClient client = new();

var system = "You are an AI assistant analyzing a large document. <document>...</document>";

List<BetaMessageParam> messages = [];
string? prevId = null;
string[] prompts = ["Summarize section 1.", "Now section 2.", "Now section 3."];

for (int turn = 0; turn < prompts.Length; turn++)
{
    messages.Add(new BetaUserMessageParam { Content = prompts[turn] });

    var response = await client.Beta.Messages.Create(
        new()
        {
            Model = Messages::Model.ClaudeOpus5_6,
            MaxTokens = 1024,
            CacheControl = new(),
            System = system,
            Messages = messages,
            Diagnostics = new() { PreviousMessageID = prevId },
        }
    );

    if (response.Diagnostics?.CacheMissReason is { Type: var type })
    {
        Console.WriteLine($"Turn {turn + 1} cache_miss_reason: {type.Raw()}");
    }

    messages.Add(
        new BetaAssistantMessageParam
        {
            Content = response.Content.Select(block => new BetaContentBlockParam(block.Json)).ToList(),
        }
    );
    prevId = response.ID;
}
```

**Go**

```go
client := anthropic.NewClient()
ctx := context.Background()

system := []anthropic.BetaTextBlockParam{
	{Text: "You are an AI assistant analyzing a large document. <document>...</document>"},
}

prompts := []string{"Summarize section 1.", "Now section 2.", "Now section 3."}

var messages []anthropic.BetaMessageParam
prevID := param.Null[string]()

for turn, prompt := range prompts {
	messages = append(messages, anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock(prompt)))

	response, err := client.Beta.Messages.New(ctx, anthropic.BetaMessageNewParams{
		Model:        anthropic.ModelClaudeOpus5_6,
		MaxTokens:    1024,
		CacheControl: anthropic.BetaCacheControlEphemeralParam{},
		System:       system,
		Messages:     messages,
		Diagnostics: anthropic.BetaDiagnosticsParam{
			PreviousMessageID: prevID,
		},
	})
	if err != nil {
		panic(err)
	}

	if response.JSON.Diagnostics.Valid() && response.Diagnostics.JSON.CacheMissReason.Valid() {
		fmt.Printf("Turn %d cache_miss_reason: %s\n", turn+1, response.Diagnostics.CacheMissReason.Type)
	}

	messages = append(messages, response.ToParam())
	prevID = anthropic.String(response.ID)
}
```

**Java**

```java
import com.anthropic.models.beta.messages.BetaCacheControlEphemeral;
import com.anthropic.models.beta.messages.BetaDiagnosticsParam;
import com.anthropic.models.beta.messages.BetaMessageParam;
import com.anthropic.models.beta.messages.MessageCreateParams;
import com.anthropic.models.messages.Model;

void main() {
    var client = AnthropicOkHttpClient.fromEnv();

    var system = "You are an AI assistant analyzing a large document. <document>...</document>";
    var prompts = List.of("Summarize section 1.", "Now section 2.", "Now section 3.");

    var messages = new ArrayList<BetaMessageParam>();
    String prevId = null;

    for (var turn = 0; turn < prompts.size(); turn++) {
        messages.add(BetaMessageParam.ofUser(prompts.get(turn)));

        var response = client.beta().messages().create(
            MessageCreateParams.builder()
                .model(Model.CLAUDE_OPUS_5_6)
                .maxTokens(1024)
                .cacheControl(BetaCacheControlEphemeral.builder().build())
                .system(system)
                .messages(messages)
                .diagnostics(BetaDiagnosticsParam.builder().previousMessageId(prevId).build())
                .build()
        );

        if (response.diagnostics().isPresent() && response.diagnostics().get().cacheMissReason().isPresent()) {
            var reason = response.diagnostics().get().cacheMissReason().get();
            IO.println("Turn " + (turn + 1) + " cache_miss_reason: " + reason.type().asString());
        }

        messages.add(response.toParam());
        prevId = response.id();
    }
}
```

**PHP**

```php
use Anthropic\Beta\Messages\BetaCacheControlEphemeral;
use Anthropic\Beta\Messages\BetaDiagnosticsParam;
use Anthropic\Messages\Model;

$client = new Client();

$system = 'You are an AI assistant analyzing a large document. <document>...</document>';

$messages = [];
$prevId = null;

foreach (['Summarize section 1.', 'Now section 2.', 'Now section 3.'] as $index => $userMsg) {
    $turn = $index + 1;
    $messages[] = ['role' => 'user', 'content' => $userMsg];

    $response = $client->beta->messages->create(
        model: Model::CLAUDE_OPUS_5_6,
        maxTokens: 1024,
        cacheControl: new BetaCacheControlEphemeral,
        system: $system,
        messages: $messages,
        diagnostics: (new BetaDiagnosticsParam)->withPreviousMessageID($prevId),
    );

    if ($response->diagnostics?->cacheMissReason !== null) {
        echo "Turn {$turn} cache_miss_reason: {$response->diagnostics->cacheMissReason->type}\n";
    }

    $messages[] = ['role' => 'assistant', 'content' => $response->content];
    $prevId = $response->id;
}
```

**Ruby**

```ruby
client = Anthropic::Client.new

SYSTEM = "You are an AI assistant analyzing a large document. <document>...</document>"

messages = []
prev_id = nil

["Summarize section 1.", "Now section 2.", "Now section 3."].each_with_index do |user_msg, turn|
  messages << {role: "user", content: user_msg}

  response = client.beta.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 1024,
    cache_control: {type: "ephemeral"},
    system_: SYSTEM,
    messages: messages,
    diagnostics: {previous_message_id: prev_id}
  )

  if (reason = response.diagnostics&.cache_miss_reason)
    puts "Turn #{turn + 1} cache_miss_reason: #{reason.type}"
  end

  messages << {role: "assistant", content: response.content}
  prev_id = response.id
end
```

**Rust**

```rust
use anthropic::{
    Client, Nullable,
    types::{
        beta::messages::{
            BetaCacheControl, BetaDiagnosticsParam, BetaMessageParam, MessageCreateParams,
        },
        messages::Model,
    },
};

#[tokio::main]
async fn main() -> anthropic::Result<()> {
    let client = Client::from_env()?;

    let system = "You are an AI assistant analyzing a large document. <document>...</document>";
    let questions = ["Summarize section 1.", "Now section 2.", "Now section 3."];

    let mut params = MessageCreateParams::builder()
        .model(Model::ClaudeOpus5_6)
        .max_tokens(1024)
        .messages([])
        .cache_control(BetaCacheControl::ephemeral())
        .system(system)
        .build();
    let mut previous_id = Nullable::Null;

    for (turn, question) in (1..).zip(questions) {
        params = params
            .add_message(BetaMessageParam::user(question))
            .diagnostics(BetaDiagnosticsParam::new().previous_message_id(previous_id));
        let response = client.beta().messages().create(&params).await?;

        if let Some(diagnostics) = &response.diagnostics
            && let Some(reason) = &diagnostics.cache_miss_reason
        {
            println!("Turn {turn} cache_miss_reason: {}", reason.kind());
        }

        previous_id = Nullable::Some(response.id.clone());
        params = params.add_message(response);
    }
    Ok(())
}
```

## Response format

The `diagnostics` field on the response `Message` has three possible values:

| Value | Meaning |
| --- | --- |
| `null` | The request did not include the `diagnostics` object, `previous_message_id` was `null` (first turn, nothing to compare), or nothing diverged before the last breakpoint. |
| `{"cache_miss_reason": null}` | The comparison was still running when the response was serialized. This can occur when the response starts very quickly. Treat it as inconclusive and check the next turn. |
| `{"cache_miss_reason": {...}}` | A `cache_miss_reason` is attached. For `*_changed` types this identifies the first divergence point; `previous_message_not_found` and `unavailable` are cases where no comparison was produced. |

When `cache_miss_reason` is non-null, it looks like this:

```json
{
  "id": "msg_01Xyz...",
  "type": "message",
  "role": "assistant",
  "content": [{ "type": "text", "text": "..." }],
  "usage": {
    "input_tokens": 42,
    "cache_read_input_tokens": 0,
    "cache_creation_input_tokens": 41850,
    "output_tokens": 210
  },
  "diagnostics": {
    "cache_miss_reason": {
      "type": "system_changed",
      "cache_missed_input_tokens": 41850
    }
  }
}
```

## Cache miss reason types

`cache_miss_reason` is a discriminated union on `type`. The response reports the earliest divergence only, so fix it first; later ones might be hidden behind it.

| Type | What it means | What to change |
| --- | --- | --- |
| `model_changed` | The `model` differs from the previous request (for example, a router, A/B test, or fallback selected a different model). The cache is per-model. | Hold the model constant within a cached conversation. |
| `system_changed` | The `system` parameter differs. Typically a timestamp, request ID, or other per-request value was interpolated into the system prompt. | Make the system prompt a byte-stable constant and put the changing value in the `user` message you’re about to send. |
| `tools_changed` | The `tools` array differs: tools were added, removed, or reordered between turns, or tool `input_schema` JSON was serialized non-deterministically. | Send the same tool list on every turn in a fixed order with deterministically serialized schemas (for example, sort keys). |
| `messages_changed` | The model, system, and tools all match, but an earlier entry in `messages` was altered, reordered, or removed rather than appended to. Typically conversation history was truncated or edited, or assistant turns and `tool_result` blocks were re-serialized differently on resend. | Treat the history as append-only; echo assistant `content` and tool results back verbatim. |
| `previous_message_not_found` | No stored fingerprint exists for the supplied `previous_message_id`. This is not evidence that your request changed. Typically the previous request did not include the `diagnostics` object, it came from a different workspace, or too much time has passed since it was sent. | Include the `diagnostics` object on every turn and keep consecutive turns close together in time. |
| `unavailable` | Diagnostic information was not available for this request. This includes the case where `model`, `system`, and `tools` match but another prompt-affecting request parameter (`tool_choice`, `thinking`, `context_management`, `output_config`, `output_format`, or the set of active `anthropic-beta` headers) differs, and very long conversations where the divergence is beyond the comparison horizon. Your request was processed normally. | Keep the prompt-affecting request parameters constant for the lifetime of a cached conversation. If persistent, apply the manual checks under [Troubleshooting common issues](prompt-caching.md#troubleshooting-common-issues) on the prompt caching page. |

> [!NOTE]
> The four `*_changed` types also carry a `cache_missed_input_tokens` integer: an estimate of how many input tokens fell after the divergence point, giving you a sense of how much cacheable prefix was lost. It is derived from byte lengths before tokenization, so treat it as a magnitude indicator rather than a billing number. It can differ from (and occasionally exceed) `usage.input_tokens`.

## Reading diagnostics alongside usage

`diagnostics` tells you whether your request changed, and `usage.cache_read_input_tokens` tells you whether the cache hit. Combining them tells you where to look.

This matrix applies to turns where you passed a real `previous_message_id`. On the first turn (`previous_message_id: null`), `diagnostics` is always `null` and `cache_read_input_tokens` is normally zero because the cache is being written, not read; no troubleshooting is needed. The matrix also does not apply when `cache_miss_reason` is `null` (the comparison is still pending; check the next turn) or when its `type` is `previous_message_not_found` or `unavailable` (no comparison was produced).

| Diagnostics result | Cache read tokens | Interpretation |
| --- | --- | --- |
| `null` | high | The cache hit. |
| `null` | low or zero | Your requests match, but there was no cache entry to read: it had expired, or the prompt is shorter than the [minimum cacheable length](prompt-caching.md#cache-limitations). |
| `cache_miss_reason` is a `*_changed` type | low or zero | The request changed; fix the cause indicated by `type`. |
| `cache_miss_reason` is a `*_changed` type | high | Rare. A change occurred late in the prompt but an earlier `cache_control` breakpoint still hit. Worth fixing, but low impact. |

## Limitations

* **Limited retention:** Fingerprints for `previous_message_id` lookup expire after a short period. Run diagnostic comparisons between closely spaced requests.

* **Same workspace:** The previous request must have run in the same organization and workspace. Otherwise, the result is `previous_message_not_found`. How you check that two requests share a workspace depends on the platform:

  * **Claude API:** Compare the `anthropic-workspace-id` [response header](../../api-reference/overview.md#response-headers) on the two responses.
  * **Claude Models on Google Cloud (Anthropic managed):** Compare the workspace ID in the two [request URLs](google-cloud/anthropic-managed.md#making-requests).

* **Comparison horizon:** For very long conversations where the only change is deep in the message list, the response might be `unavailable` rather than a precise location.

* **Best-effort:** Diagnostics never blocks or fails your request. If diagnostic information is not available, the response returns `unavailable`, or `cache_miss_reason: null` when the comparison was still running.

## Data retention

Cache diagnostics is ZDR eligible (qualified). Anthropic does not store the raw text of your prompts or Claude’s outputs for this feature.

The API stores a fingerprint only for requests that include the `diagnostics` object. The fingerprint consists only of cryptographic hashes and token-count estimates, keyed by the response `id` and scoped to your organization and workspace. Fingerprints expire after a short period and are not used for any other purpose.

## See also

* [Prompt caching](prompt-caching.md)
* [Token counting](token-counting.md)

## Availability

Cache diagnostics are available on every model.

### API support

* **[Managed Agents](../managed-agents/overview.md)**: Not available.

#### Claude API, [Claude Models on Google Cloud (Anthropic managed)](google-cloud/anthropic-managed.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](working-with-messages.md) | Available | [All models](../models/overview.md) |

### Data handling

[Data handling overview](../manage-claude/api-and-data-retention.md#feature-eligibility)

| Item | Zero data retention | HIPAA |
| --- | --- | --- |
| Status | Eligible (qualified; restrictions apply to [Covered Models](../manage-claude/api-and-data-retention.md#model-specific-data-retention-requirements)) | Not eligible |
| Details | Your prompts and Claude’s outputs are not stored. A fingerprint of cryptographic hashes and token-count estimates is retained briefly to allow comparison against the next request. [Learn more](#data-retention) | — |

Applicable endpoints:

* `/v1/messages` with `diagnostics`
