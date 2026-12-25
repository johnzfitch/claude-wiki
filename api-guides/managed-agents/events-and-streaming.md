---
title: "Session event stream"
source_url: https://platform.claude.com/docs/en/managed-agents/events-and-streaming
description: "Send events, stream responses, and interrupt or redirect your session while it runs."
updated: 2026-12-14
---

# Session event stream

Communication with Claude Managed Agents is event-based. You open a stream to follow a session, send events to direct it, and answer it when it pauses for input.

## Event types

Events flow in two directions: you send events to the agent, and the session sends events back to you.

* **Events you send:** `user.*` events start a session and steer it as it progresses. [`system.message`](#send-system-messages) events append system-level context.
* **Events you receive:** Session events, span events, and agent events report the session’s state and the agent’s progress.

These event type strings follow a `{domain}.{action}` naming convention. See [Event types](reference.md#event-types) in the reference for the full catalog.

[Webhook event types](webhooks.md#supported-event-types) are separate, and some of their names differ from the stream’s. For example, webhooks use `session.status_idled` rather than `session.status_idle`.

## Stream events

Stream events from the session to receive real-time updates as the agent works. A stream delivers only the events emitted after it opens, so open the stream before you send events to avoid a race condition.

**cURL**

```bash
# Open the stream before you send the first event: only later events are delivered.
curl --fail-with-body -sS -N \
  "https://api.anthropic.com/v1/sessions/$SESSION_ID/events/stream?beta=true" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01" \
  -H "accept: text/event-stream"
```

**CLI**

```bash
# Open the stream before you send the first event: only later events are delivered.
ant beta:sessions:events stream --session-id "$SESSION_ID"
```

**Python**

```python
# Open the stream first, then send the user message
with client.beta.sessions.events.stream(session.id) as stream:
    client.beta.sessions.events.send(
        session.id,
        events=[
            {
                "type": "user.message",
                "content": [{"type": "text", "text": "Summarize the repo README"}],
            },
        ],
    )

    for event in stream:
        match event.type:
            case "agent.message":
                for block in event.content:
                    if block.type == "text":
                        print(block.text, end="")
            case "session.status_idle":
                break
            case "session.error":
                error_message = event.error.message if event.error else "unknown"
                print(f"\n[Error: {error_message}]")
                break
```

**TypeScript**

```typescript
// Open the stream first, then send the user message
const stream = await client.beta.sessions.events.stream(session.id);
await client.beta.sessions.events.send(session.id, {
  events: [
    {
      type: "user.message",
      content: [{ type: "text", text: "Summarize the repo README" }]
    }
  ]
});

events: for await (const event of stream) {
  switch (event.type) {
    case "agent.message":
      for (const block of event.content) {
        if (block.type === "text") {
          process.stdout.write(block.text);
        }
      }
      break;
    case "session.status_idle":
      break events;
    case "session.error":
      console.log(`\n[Error: ${event.error?.message ?? "unknown"}]`);
      break events;
  }
}
```

**C#**

```csharp
// Open the stream first, then send the user message
using var stream = await client.Beta.Sessions.Events.WithRawResponse.StreamStreaming(session.ID);
await client.Beta.Sessions.Events.Send(session.ID, new()
{
    Events =
    [
        new BetaManagedAgentsUserMessageEventParams
        {
            Content = [new BetaManagedAgentsTextBlock { Text = "Summarize the repo README" }],
        },
    ],
});

await foreach (var streamEvent in stream.Enumerate())
{
    if (streamEvent.Value is BetaManagedAgentsAgentMessageEvent message)
    {
        foreach (var block in message.Content)
        {
            if (block.Value is BetaManagedAgentsTextBlock textBlock)
            {
                Console.Write(textBlock.Text);
            }
        }
    }
    else if (streamEvent.Value is BetaManagedAgentsSessionStatusIdleEvent)
    {
        break;
    }
    else if (streamEvent.Value is BetaManagedAgentsSessionErrorEvent error)
    {
        Console.WriteLine($"\n[Error: {error.Error?.Message ?? "unknown"}]");
        break;
    }
}
```

**Go**

```go
	// Open the stream first, then send the user message
	stream := client.Beta.Sessions.Events.StreamEvents(ctx, session.ID, anthropic.BetaSessionEventStreamParams{})
	defer stream.Close()

	if _, err := client.Beta.Sessions.Events.Send(ctx, session.ID, anthropic.BetaSessionEventSendParams{
		Events: []anthropic.BetaManagedAgentsEventParamsUnion{{
			OfUserMessage: &anthropic.BetaManagedAgentsUserMessageEventParams{
				Content: []anthropic.BetaManagedAgentsUserMessageEventParamsContentUnion{{
					OfText: &anthropic.BetaManagedAgentsTextBlockParam{
						Text: "Summarize the repo README",
					},
				}},
			},
		}},
	}); err != nil {
		panic(err)
	}

events:
	for stream.Next() {
		switch event := stream.Current().AsAny().(type) {
		case anthropic.BetaManagedAgentsAgentMessageEvent:
			// concrete-typed list: BetaManagedAgentsTextBlock
			for _, block := range event.Content {
				fmt.Print(block.Text)
			}
		case anthropic.BetaManagedAgentsSessionStatusIdleEvent:
			break events
		case anthropic.BetaManagedAgentsSessionErrorEvent:
			fmt.Printf("\n[Error: %s]\n", cmp.Or(event.Error.Message, "unknown"))
			break events
		}
	}
	if err := stream.Err(); err != nil {
		panic(err)
	}
```

**Java**

```java
// Open the stream first, then send the user message
try (var stream = client.beta().sessions().events().streamStreaming(session.id())) {
    client.beta().sessions().events().send(
        session.id(),
        EventSendParams.builder()
            .addEvent(BetaManagedAgentsUserMessageEventParams.builder()
                .addTextContent("Summarize the repo README")
                .build())
            .build()
    );

    events:
    for (var event : stream) {
        switch (event.type().value()) {
            case AGENT_MESSAGE -> event.asAgentMessage().content().forEach(block -> block.text().ifPresent(textBlock -> IO.print(textBlock.text())));
            case SESSION_STATUS_IDLE -> {
                break events;
            }
            case SESSION_ERROR -> {
                IO.println("\n[Error: " + event.asSessionError().error().message() + "]");
                break events;
            }
        }
    }
}
```

**PHP**

```php
use Anthropic\Beta\Sessions\Events\ManagedAgentsAgentMessageEvent;
use Anthropic\Beta\Sessions\Events\ManagedAgentsSessionErrorEvent;
use Anthropic\Beta\Sessions\Events\ManagedAgentsTextBlock;

// Open the stream first, then send the user message
$stream = $client->beta->sessions->events->streamStream($session->id);
$client->beta->sessions->events->send(
    $session->id,
    events: [
        [
            'type' => 'user.message',
            'content' => [['type' => 'text', 'text' => 'Summarize the repo README']],
        ],
    ],
);

foreach ($stream as $event) {
    match (true) {
        $event instanceof ManagedAgentsAgentMessageEvent => array_walk(
            $event->content,
            static fn ($block) => $block instanceof ManagedAgentsTextBlock ? print($block->text) : null,
        ),
        $event instanceof ManagedAgentsSessionErrorEvent => printf("\n[Error: %s]", $event->error?->message ?? 'unknown'),
        default => null,
    };
    if ($event->type === 'session.status_idle' || $event->type === 'session.error') {
        break;
    }
}
$stream->close();
```

**Ruby**

```ruby
# Open the stream first, then send the user message
stream = client.beta.sessions.events.stream_events(session.id)

client.beta.sessions.events.send_(
  session.id,
  events: [{
    type: "user.message",
    content: [{type: "text", text: "Summarize the repo README"}]
  }]
)

stream.each do |event|
  case event
  when Anthropic::Beta::Sessions::BetaManagedAgentsAgentMessageEvent
    event.content.each { print it.text }
  when Anthropic::Beta::Sessions::BetaManagedAgentsSessionStatusIdleEvent
    break
  when Anthropic::Beta::Sessions::BetaManagedAgentsSessionErrorEvent
    puts "\n[Error: #{event.error&.message || "unknown"}]"
    break
  else
    # ignore other event types
  end
end
```

**Rust**

```rust
use anthropic::types::beta::sessions::events::{
    BetaManagedAgentsAgentMessageContentBlock as Block,
    BetaManagedAgentsStreamSessionEvents as Event,
};

// Open the stream first, then send the user message
let events = client.beta().sessions().events();
let mut stream = events.stream(&session.id).await?;

let message = BetaManagedAgentsEventParams::user_message("Summarize the repo README");
let params = EventSendParams::builder()
    .session_id(&session.id)
    .events([message])
    .build();
events.send(params).await?;

while let Some(event) = stream.try_next().await? {
    match event {
        Event::AgentMessage(event) => {
            for block in event.content {
                if let Block::Text(block) = block {
                    print!("{}", block.text);
                }
            }
        }
        Event::SessionStatusIdle(_) => break,
        Event::SessionError(event) => {
            println!("\n[Error: {}]", event.error.message().unwrap_or("unknown"));
            break;
        }
        _ => {}
    }
}
```

The session reports errors through the `session.error` event. See [Event types](reference.md#event-types) for its fields.

The agent’s response text arrives as buffered `agent.message` events, each emitted only after the model request that produced it completes. To render the text while the model is still generating it, see [Preview responses with event deltas](event-deltas.md).

### Reconnect without missing events

To reconnect to an existing session without missing events, combine a new stream with the event history:

1. Open a new stream.
2. [List the full event history](#list-past-events) to seed a set of seen event IDs.
3. Tail the live stream, skipping any events already returned by the history list.

In a session with [async tools](async-tools.md), also answer the calls in the history that still wait for your answer. See [how to reconnect with async tools](async-tools-manage.md#reconnect-to-a-session).

**cURL**

This workflow needs more logic than a single shell command. Use the [Anthropic SDK](../cli-sdks-libraries/overview.md) to run it.

**CLI**

This workflow needs more logic than a single shell command. Use the [Anthropic SDK](../cli-sdks-libraries/overview.md) to run it.

**Python**

```python
with client.beta.sessions.events.stream(session.id) as stream:
    # Stream is open and buffering. List history before tailing live.
    history = client.beta.sessions.events.list(session.id)
    seen_event_ids = {past_event.id for past_event in history}

    # Tail live events, skipping anything already seen
    for event in stream:
        if event.type == "event_start" or event.type == "event_delta":
            # Delta previews aren't enabled on this connection.
            continue
        if event.id in seen_event_ids:
            continue
        seen_event_ids.add(event.id)
        match event.type:
            case "agent.message":
                for block in event.content:
                    if block.type == "text":
                        print(block.text, end="")
            case "session.status_idle":
                break
```

**TypeScript**

```typescript
const seenEventIds = new Set<string>();
const stream = await client.beta.sessions.events.stream(session.id);

// Stream is open and buffering. List history before tailing live.
for await (const event of client.beta.sessions.events.list(session.id)) {
  seenEventIds.add(event.id);
}

// Tail live events, skipping anything already seen
tail: for await (const event of stream) {
  // Preview events (event_start/event_delta) carry no top-level `id`
  if (event.type === "event_start" || event.type === "event_delta") {
    continue;
  }
  if (seenEventIds.has(event.id)) {
    continue;
  }
  seenEventIds.add(event.id);
  switch (event.type) {
    case "agent.message":
      for (const block of event.content) {
        if (block.type === "text") {
          process.stdout.write(block.text);
        }
      }
      break;
    case "session.status_idle":
      break tail;
  }
}
```

**C#**

```csharp
using var stream = await client.Beta.Sessions.Events.WithRawResponse.StreamStreaming(session.ID);

// Stream is open and buffering. List history before tailing live.
HashSet<string> seenEventIds = [];
var history = await client.Beta.Sessions.Events.List(session.ID);
await foreach (var pastEvent in history.Paginate())
{
    seenEventIds.Add(pastEvent.ID);
}

// Tail live events, skipping anything already seen
await foreach (var streamEvent in stream.Enumerate())
{
    if (!seenEventIds.Add(streamEvent.ID))
    {
        continue;
    }
    if (streamEvent.Value is BetaManagedAgentsAgentMessageEvent message)
    {
        foreach (var block in message.Content)
        {
            if (block.Value is BetaManagedAgentsTextBlock textBlock)
            {
                Console.Write(textBlock.Text);
            }
        }
    }
    else if (streamEvent.Value is BetaManagedAgentsSessionStatusIdleEvent)
    {
        break;
    }
}
```

**Go**

```go
	stream := client.Beta.Sessions.Events.StreamEvents(ctx, session.ID, anthropic.BetaSessionEventStreamParams{})
	defer stream.Close()

	// Stream is open and buffering. List history before tailing live.
	seenEventIDs := map[string]struct{}{}
	history := client.Beta.Sessions.Events.ListAutoPaging(ctx, session.ID, anthropic.BetaSessionEventListParams{})
	for history.Next() {
		seenEventIDs[history.Current().ID] = struct{}{}
	}
	if err := history.Err(); err != nil {
		panic(err)
	}

	// Tail live events, skipping anything already seen
tail:
	for stream.Next() {
		event := stream.Current()
		if _, seen := seenEventIDs[event.ID]; seen {
			continue
		}
		seenEventIDs[event.ID] = struct{}{}
		switch event := event.AsAny().(type) {
		case anthropic.BetaManagedAgentsAgentMessageEvent:
			// concrete-typed list: BetaManagedAgentsTextBlock
			for _, block := range event.Content {
				fmt.Print(block.Text)
			}
		case anthropic.BetaManagedAgentsSessionStatusIdleEvent:
			break tail
		}
	}
	if err := stream.Err(); err != nil {
		panic(err)
	}
```

**Java**

```java
try (var stream = client.beta().sessions().events().streamStreaming(session.id())) {
    // Stream is open and buffering. List history before tailing live.
    var seenEventIds = new HashSet<String>();
    for (var pastEvent : client.beta().sessions().events().list(session.id()).autoPager()) {
        seenEventIds.add(pastEvent.id());
    }

    // Tail live events; Set.add returns false for already-seen IDs, skipping the replay.
    stream.stream()
        .filter(event -> event.id().map(seenEventIds::add).orElse(true))
        .takeWhile(event -> !event.isSessionStatusIdle())
        .filter(BetaManagedAgentsStreamSessionEvents::isAgentMessage)
        .forEach(event -> event.asAgentMessage().content()
            .forEach(block -> block.text().ifPresent(textBlock -> IO.print(textBlock.text()))));
}
```

**PHP**

```php
use Anthropic\Beta\Sessions\Events\ManagedAgentsAgentMessageEvent;
use Anthropic\Beta\Sessions\Events\ManagedAgentsTextBlock;

$stream = $client->beta->sessions->events->streamStream($session->id);

// Stream is open and buffering. List history before tailing live.
$seenEventIds = [];
foreach ($client->beta->sessions->events->list($session->id)->pagingEachItem() as $event) {
    $seenEventIds[$event->id] = true;
}

// Tail live events, skipping anything already seen
foreach ($stream as $event) {
    if (isset($seenEventIds[$event->id])) {
        continue;
    }
    $seenEventIds[$event->id] = true;
    match (true) {
        $event instanceof ManagedAgentsAgentMessageEvent => array_walk(
            $event->content,
            static fn ($block) => $block instanceof ManagedAgentsTextBlock ? print($block->text) : null,
        ),
        default => null,
    };
    if ($event->type === 'session.status_idle') {
        break;
    }
}
$stream->close();
```

**Ruby**

```ruby
stream = client.beta.sessions.events.stream_events(session.id)

# Stream is open and buffering. List history before tailing live.
seen_event_ids = Set.new
client.beta.sessions.events.list(session.id).auto_paging_each { seen_event_ids << it.id }

# Tail live events, skipping anything already seen (Set#add? returns nil for duplicates)
stream.each do |event|
  next unless seen_event_ids.add?(event.id)
  case event
  when Anthropic::Beta::Sessions::BetaManagedAgentsAgentMessageEvent
    event.content.each { print it.text }
  when Anthropic::Beta::Sessions::BetaManagedAgentsSessionStatusIdleEvent
    break
  else
    # ignore other event types
  end
end
```

**Rust**

```rust
use anthropic::types::beta::sessions::events::{
    BetaManagedAgentsAgentMessageContentBlock as Block,
    BetaManagedAgentsStreamSessionEvents as Event,
};

let events = client.beta().sessions().events();
let mut stream = events.stream(&session.id).await?;

// Stream is open and buffering. List history before tailing live.
let mut seen_event_ids = HashSet::new();
let mut history = events.list(&session.id).auto_pager();
while let Some(past_event) = history.try_next().await? {
    seen_event_ids.extend(past_event.id().map(str::to_owned));
}

// Tail live events, skipping anything already seen
while let Some(event) = stream.try_next().await? {
    if let Some(id) = event.id()
        && !seen_event_ids.insert(id.to_owned())
    {
        continue;
    }
    match event {
        Event::AgentMessage(event) => {
            for block in event.content {
                if let Block::Text(block) = block {
                    print!("{}", block.text);
                }
            }
        }
        Event::SessionStatusIdle(_) => break,
        _ => {}
    }
}
```

## Send events

Send a `user.message` event to start or continue the agent’s work:

**cURL**

```bash
curl --fail-with-body -sS "https://api.anthropic.com/v1/sessions/$SESSION_ID/events?beta=true" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01" \
  -H "content-type: application/json" \
  -d '{
    "events": [
      {
        "type": "user.message",
        "content": [
          {"type": "text", "text": "Analyze the performance of the sort function in utils.py"}
        ]
      }
    ]
  }'
```

**CLI**

```bash
ant beta:sessions:events send --session-id "$SESSION_ID" <<'YAML'
events:
  - type: user.message
    content:
      - type: text
        text: Analyze the performance of the sort function in utils.py
YAML
```

**Python**

```python
client.beta.sessions.events.send(
    session.id,
    events=[
        {
            "type": "user.message",
            "content": [
                {
                    "type": "text",
                    "text": "Analyze the performance of the sort function in utils.py",
                },
            ],
        },
    ],
)
```

**TypeScript**

```typescript
await client.beta.sessions.events.send(session.id, {
  events: [
    {
      type: "user.message",
      content: [
        {
          type: "text",
          text: "Analyze the performance of the sort function in utils.py"
        }
      ]
    }
  ]
});
```

**C#**

```csharp
await client.Beta.Sessions.Events.Send(session.ID, new()
{
    Events =
    [
        new BetaManagedAgentsUserMessageEventParams
        {
            Content =
            [
                new BetaManagedAgentsTextBlock
                {
                    Text = "Analyze the performance of the sort function in utils.py",
                },
            ],
        },
    ],
});
```

**Go**

```go
if _, err := client.Beta.Sessions.Events.Send(ctx, session.ID, anthropic.BetaSessionEventSendParams{
	Events: []anthropic.BetaManagedAgentsEventParamsUnion{{
		OfUserMessage: &anthropic.BetaManagedAgentsUserMessageEventParams{
			Content: []anthropic.BetaManagedAgentsUserMessageEventParamsContentUnion{{
				OfText: &anthropic.BetaManagedAgentsTextBlockParam{
					Text: "Analyze the performance of the sort function in utils.py",
				},
			}},
		},
	}},
}); err != nil {
	panic(err)
}
```

**Java**

```java
client.beta().sessions().events().send(
    session.id(),
    EventSendParams.builder()
        .addEvent(BetaManagedAgentsUserMessageEventParams.builder()
            .addTextContent("Analyze the performance of the sort function in utils.py")
            .build())
        .build());
```

**PHP**

```php
$client->beta->sessions->events->send(
    $session->id,
    events: [
        [
            'type' => 'user.message',
            'content' => [
                [
                    'type' => 'text',
                    'text' => 'Analyze the performance of the sort function in utils.py',
                ],
            ],
        ],
    ],
);
```

**Ruby**

```ruby
client.beta.sessions.events.send_(
  session.id,
  events: [
    {
      type: "user.message",
      content: [
        {
          type: "text",
          text: "Analyze the performance of the sort function in utils.py"
        }
      ]
    }
  ]
)
```

**Rust**

```rust
let message = BetaManagedAgentsEventParams::user_message(
    "Analyze the performance of the sort function in utils.py",
);
let params = EventSendParams::builder()
    .session_id(&session.id)
    .events([message])
    .build();
client.beta().sessions().events().send(params).await?;
```

Every event in the session’s history includes a `processed_at` (java, php: `processedAt`; csharp, go: `ProcessedAt`) timestamp, set when the event finishes processing. On events you send, `processed_at` (java, php: `processedAt`; csharp, go: `ProcessedAt`) is `null` (python, rust: `None`; ruby: `nil`; java: `Optional.empty()`; go: `time.Time{}`) while the event is still queued behind earlier events. The exceptions are `user.define_outcome`, `user.custom_tool_result`, and `user.tool_result`, which are processed on receipt and echoed back with `processed_at` (java, php: `processedAt`; csharp, go: `ProcessedAt`) already populated.

## Respond when the session goes idle

A `session.status_idle` event means the agent has stopped and is waiting for input. Its `stop_reason.type` says why:

| `stop_reason.type` | Why the session stopped | What to do |
| --- | --- | --- |
| `end_turn` | The agent finished its turn, or [you interrupted it](#interrupt-the-agent). | [Send a `user.message`](#resume-an-idle-session) when you have more work for the agent. |
| `requires_action` | One or more tool calls need an answer from you, such as a custom tool call or a confirmation request. | [Answer each blocking tool call](#answer-tool-calls-that-pause-the-session). |
| `budget_reached` | The session’s tracked list cost reached its [budget](budgets.md). | [Change or remove the budget](budgets.md#resume-a-session-at-its-budget). |

No event you send resumes a session paused at its budget. The work that the budget paused resumes automatically when you change the budget to a value above the consumed list cost, or remove it. When the work resumes, the session emits a `workflow_run.status_running` event for each [workflow run that the budget paused](workflow-runs.md#cost-and-budgets). A run that an interrupt paused stays paused; see [Resume a session at its budget](budgets.md#resume-a-session-at-its-budget). See [When a session reaches its budget](budgets.md#when-a-session-reaches-its-budget) for the events that mark the pause and the events the session still accepts.

## Answer tool calls that pause the session

A session can pause when the agent calls a [custom tool](tools.md#custom-tools) or when a tool call needs your confirmation under a [permission policy](permission-policies.md). Both pauses follow the same sequence:

1. The session emits the tool call as an `agent.custom_tool_use`, `agent.tool_use`, or `agent.mcp_tool_use` event.
2. Check the call’s [`evaluated_permission` (java, php: `evaluatedPermission`; csharp, go: `EvaluatedPermission`) value](permission-policies.md#see-how-each-call-was-evaluated). If it’s `ask`, send a [`user.tool_confirmation` event](#confirm-a-tool-call). Once a custom tool call is allowed, run the tool and send a [`user.custom_tool_result` event](#return-a-custom-tool-result).
3. Once you resolve every blocking call, the session continues.

If a call is still waiting when the session has nothing else to do, the session emits a `session.status_idle` event whose `stop_reason.type` is `requires_action`. Its `stop_reason.event_ids` lists the calls still waiting on you.

In a session with [async tools](async-tools.md), the agent can continue while a call waits for your answer. The idle event can come much later or never. Answer each call when its event arrives, as step 2 says. Several idle events can list the same call, so run each call only once.

In a multiagent session, the server cross-posts a subagent’s blocking events to the primary thread. See [Tool permissions and custom tools](session-threads.md#tool-permissions-and-custom-tools).

### Return a custom tool result

The `agent.custom_tool_use` event contains the tool’s name, input, and [`evaluated_permission` (java, php: `evaluatedPermission`; csharp, go: `EvaluatedPermission`) outcome](permission-policies.md#act-on-the-outcome-of-each-call). If the call is allowed, run the tool in your system. Then, send a `user.custom_tool_result` event, passing the event ID in the `custom_tool_use_id` (java: `customToolUseId`; php: `customToolUseID`; csharp, go: `CustomToolUseID`) parameter along with the result content.

Without waiting for `session.status_idle`, you can send the result for an allowed call as soon as the `agent.custom_tool_use` event arrives. Without async tools, the session still emits `session.status_idle` with a `requires_action` stop reason for the call, and your client can ignore it. The server accepts a second result for the same call, but that result has no effect.

When you [reconnect to a paused session](#reconnect-without-missing-events), `stop_reason.event_ids` on the latest `session.status_idle` event lists the calls to answer. A call that you already approved still shows `ask`, so check the session’s events for your confirmation before you send another. Skip a call if its [session thread](session-threads.md#session-thread-events) has terminated or already shows an `agent.tool_result` or `user.custom_tool_result` for it that you didn’t send.

In a session with async tools, the idle event’s list can be incomplete. See [how to reconnect with async tools](async-tools-manage.md#reconnect-to-a-session).

The following example handles each custom tool call by its `evaluated_permission` (java, php: `evaluatedPermission`; csharp, go: `EvaluatedPermission`):

**cURL**

This workflow needs more logic than a single shell command. Use the [Anthropic SDK](../cli-sdks-libraries/overview.md) to run it.

**CLI**

This workflow needs more logic than a single shell command. Use the [Anthropic SDK](../cli-sdks-libraries/overview.md) to run it.

**Python**

```python
with client.beta.sessions.events.stream(session.id) as stream:
    for event in stream:
        match event.type:
            case "agent.custom_tool_use":
                match event.evaluated_permission:
                    case "allow":
                        client.beta.sessions.events.send(
                            session.id,
                            events=[
                                {
                                    "type": "user.custom_tool_result",
                                    "custom_tool_use_id": event.id,
                                    "content": [
                                        {
                                            "type": "text",
                                            "text": call_tool(event.name, event.input),
                                        }
                                    ],
                                },
                            ],
                        )
                    case "ask":
                        approved = approved_by_user(event.name, event.input)
                        client.beta.sessions.events.send(
                            session.id,
                            events=[
                                {
                                    "type": "user.tool_confirmation",
                                    "tool_use_id": event.id,
                                    "result": "allow" if approved else "deny",
                                },
                            ],
                        )
                        if approved:
                            client.beta.sessions.events.send(
                                session.id,
                                events=[
                                    {
                                        "type": "user.custom_tool_result",
                                        "custom_tool_use_id": event.id,
                                        "content": [
                                            {
                                                "type": "text",
                                                "text": call_tool(
                                                    event.name, event.input
                                                ),
                                            }
                                        ],
                                    },
                                ],
                            )
                # On deny, do nothing: the server answers the call itself.
            case "session.status_idle" if event.stop_reason.type != "requires_action":
                break
```

**TypeScript**

```typescript
const stream = await client.beta.sessions.events.stream(session.id);

loop: for await (const event of stream) {
  switch (event.type) {
    case "agent.custom_tool_use":
      switch (event.evaluated_permission) {
        case "allow": {
          await client.beta.sessions.events.send(session.id, {
            events: [
              {
                type: "user.custom_tool_result",
                custom_tool_use_id: event.id,
                content: [{ type: "text", text: await callTool(event.name, event.input) }]
              }
            ]
          });
          break;
        }
        case "ask": {
          const approved = await approvedByUser(event.name, event.input);
          await client.beta.sessions.events.send(session.id, {
            events: [
              {
                type: "user.tool_confirmation",
                tool_use_id: event.id,
                result: approved ? "allow" : "deny"
              }
            ]
          });
          if (approved) {
            await client.beta.sessions.events.send(session.id, {
              events: [
                {
                  type: "user.custom_tool_result",
                  custom_tool_use_id: event.id,
                  content: [{ type: "text", text: await callTool(event.name, event.input) }]
                }
              ]
            });
          }
          break;
        }
      }
      // On deny, do nothing: the server answers the call itself.
      break;
    case "session.status_idle":
      if (event.stop_reason.type !== "requires_action") {
        break loop;
      }
      break;
  }
}
```

**C#**

```csharp
await foreach (var streamEvent in client.Beta.Sessions.Events.StreamStreaming(session.ID))
{
    if (streamEvent.Value is BetaManagedAgentsAgentCustomToolUseEvent toolUse)
    {
        var permission = toolUse.EvaluatedPermission?.Value();
        if (permission == BetaManagedAgentsAgentEvaluatedPermission.Allow)
        {
            await client.Beta.Sessions.Events.Send(session.ID, new()
            {
                Events =
                [
                    new BetaManagedAgentsUserCustomToolResultEventParams
                    {
                        CustomToolUseID = toolUse.ID,
                        Content = [new BetaManagedAgentsTextBlock { Text = await CallTool(toolUse.Name, toolUse.Input) }],
                    },
                ],
            });
        }
        else if (permission == BetaManagedAgentsAgentEvaluatedPermission.Ask)
        {
            var approved = await ApprovedByUser(toolUse.Name, toolUse.Input);
            await client.Beta.Sessions.Events.Send(session.ID, new()
            {
                Events =
                [
                    new BetaManagedAgentsUserToolConfirmationEventParams
                    {
                        ToolUseID = toolUse.ID,
                        Result = approved
                            ? BetaManagedAgentsUserToolConfirmationEventParamsResult.Allow
                            : BetaManagedAgentsUserToolConfirmationEventParamsResult.Deny,
                    },
                ],
            });
            if (approved)
            {
                await client.Beta.Sessions.Events.Send(session.ID, new()
                {
                    Events =
                    [
                        new BetaManagedAgentsUserCustomToolResultEventParams
                        {
                            CustomToolUseID = toolUse.ID,
                            Content = [new BetaManagedAgentsTextBlock { Text = await CallTool(toolUse.Name, toolUse.Input) }],
                        },
                    ],
                });
            }
        }
        // On deny, do nothing: the server answers the call itself.
    }
    else if (streamEvent.Value is BetaManagedAgentsSessionStatusIdleEvent idle)
    {
        if (idle.StopReason.Value is not BetaManagedAgentsSessionRequiresAction)
        {
            break;
        }
    }
}
```

**Go**

```go
	stream := client.Beta.Sessions.Events.StreamEvents(ctx, session.ID, anthropic.BetaSessionEventStreamParams{})
	defer stream.Close()

loop:
	for stream.Next() {
		switch event := stream.Current().AsAny().(type) {
		case anthropic.BetaManagedAgentsAgentCustomToolUseEvent:
			switch event.EvaluatedPermission {
			case anthropic.BetaManagedAgentsAgentEvaluatedPermissionAllow:
				if _, err := client.Beta.Sessions.Events.Send(ctx, session.ID, anthropic.BetaSessionEventSendParams{
					Events: []anthropic.BetaManagedAgentsEventParamsUnion{{
						OfUserCustomToolResult: &anthropic.BetaManagedAgentsUserCustomToolResultEventParams{
							CustomToolUseID: event.ID,
							Content: []anthropic.BetaManagedAgentsUserCustomToolResultEventParamsContentUnion{{
								OfText: &anthropic.BetaManagedAgentsTextBlockParam{
									Text: callTool(event.Name, event.Input),
								},
							}},
						},
					}},
				}); err != nil {
					panic(err)
				}
			case anthropic.BetaManagedAgentsAgentEvaluatedPermissionAsk:
				approved := approvedByUser(event.Name, event.Input)
				result := anthropic.BetaManagedAgentsUserToolConfirmationEventParamsResultDeny
				if approved {
					result = anthropic.BetaManagedAgentsUserToolConfirmationEventParamsResultAllow
				}
				if _, err := client.Beta.Sessions.Events.Send(ctx, session.ID, anthropic.BetaSessionEventSendParams{
					Events: []anthropic.BetaManagedAgentsEventParamsUnion{{
						OfUserToolConfirmation: &anthropic.BetaManagedAgentsUserToolConfirmationEventParams{
							ToolUseID: event.ID,
							Result:    result,
						},
					}},
				}); err != nil {
					panic(err)
				}
				if approved {
					if _, err := client.Beta.Sessions.Events.Send(ctx, session.ID, anthropic.BetaSessionEventSendParams{
						Events: []anthropic.BetaManagedAgentsEventParamsUnion{{
							OfUserCustomToolResult: &anthropic.BetaManagedAgentsUserCustomToolResultEventParams{
								CustomToolUseID: event.ID,
								Content: []anthropic.BetaManagedAgentsUserCustomToolResultEventParamsContentUnion{{
									OfText: &anthropic.BetaManagedAgentsTextBlockParam{
										Text: callTool(event.Name, event.Input),
									},
								}},
							},
						}},
					}); err != nil {
						panic(err)
					}
				}
			case anthropic.BetaManagedAgentsAgentEvaluatedPermissionDeny:
				// Do nothing: the server answers the call itself.
			}
		case anthropic.BetaManagedAgentsSessionStatusIdleEvent:
			if event.StopReason.Type != "requires_action" {
				break loop
			}
		}
	}
	if err := stream.Err(); err != nil {
		panic(err)
	}
```

**Java**

```java
try (var stream = client.beta().sessions().events().streamStreaming(session.id())) {
    loop:
    for (var event : stream) {
        switch (event.type().value()) {
            case AGENT_CUSTOM_TOOL_USE -> {
                var toolUse = event.asAgentCustomToolUse();
                var permission = toolUse.evaluatedPermission().orElse(null);
                if (permission == null) {
                    continue loop;
                }
                switch (permission.value()) {
                    case ALLOW -> client.beta().sessions().events().send(
                        session.id(),
                        EventSendParams.builder()
                            .addEvent(BetaManagedAgentsUserCustomToolResultEventParams.builder()
                                .customToolUseId(toolUse.id())
                                .addTextContent(callTool(toolUse.name(), toolUse.input()))
                                .build())
                            .build());
                    case ASK -> {
                        var approved = approvedByUser(toolUse.name(), toolUse.input());
                        client.beta().sessions().events().send(
                            session.id(),
                            EventSendParams.builder()
                                .addEvent(BetaManagedAgentsUserToolConfirmationEventParams.builder()
                                    .toolUseId(toolUse.id())
                                    .result(approved
                                        ? BetaManagedAgentsUserToolConfirmationEventParams.Result.ALLOW
                                        : BetaManagedAgentsUserToolConfirmationEventParams.Result.DENY)
                                    .build())
                                .build());
                        if (approved) {
                            client.beta().sessions().events().send(
                                session.id(),
                                EventSendParams.builder()
                                    .addEvent(BetaManagedAgentsUserCustomToolResultEventParams.builder()
                                        .customToolUseId(toolUse.id())
                                        .addTextContent(callTool(toolUse.name(), toolUse.input()))
                                        .build())
                                    .build());
                        }
                    }
                    // On deny, do nothing: the server answers the call itself.
                    default -> {}
                }
            }
            case SESSION_STATUS_IDLE -> {
                if (!event.asSessionStatusIdle().stopReason().isRequiresAction()) {
                    break loop;
                }
            }
            default -> {}
        }
    }
}
```

**PHP**

```php
$stream = $client->beta->sessions->events->streamStream($session->id);

foreach ($stream as $event) {
    switch (true) {
        case $event instanceof \Anthropic\Beta\Sessions\Events\ManagedAgentsAgentCustomToolUseEvent:
            switch ($event->evaluatedPermission ?? null) {
                case 'allow':
                    $client->beta->sessions->events->send(
                        $session->id,
                        events: [
                            [
                                'type' => 'user.custom_tool_result',
                                'custom_tool_use_id' => $event->id,
                                'content' => [['type' => 'text', 'text' => callTool($event->name, $event->input)]],
                            ],
                        ],
                    );
                    break;
                case 'ask':
                    $approved = approvedByUser($event->name, $event->input);
                    $client->beta->sessions->events->send(
                        $session->id,
                        events: [
                            [
                                'type' => 'user.tool_confirmation',
                                'tool_use_id' => $event->id,
                                'result' => $approved ? 'allow' : 'deny',
                            ],
                        ],
                    );
                    if ($approved) {
                        $client->beta->sessions->events->send(
                            $session->id,
                            events: [
                                [
                                    'type' => 'user.custom_tool_result',
                                    'custom_tool_use_id' => $event->id,
                                    'content' => [['type' => 'text', 'text' => callTool($event->name, $event->input)]],
                                ],
                            ],
                        );
                    }
                    break;
            }
            // On deny, do nothing: the server answers the call itself.
            break;
        case $event instanceof \Anthropic\Beta\Sessions\Events\ManagedAgentsSessionStatusIdleEvent:
            if (!$event->stopReason instanceof \Anthropic\Beta\Sessions\Events\ManagedAgentsSessionRequiresAction) {
                break 2; // Break foreach loop
            }
            break;
    }
}
```

**Ruby**

```ruby
client.beta.sessions.events.stream_events(session.id).each do |event|
  case event
  when Anthropic::Beta::Sessions::BetaManagedAgentsAgentCustomToolUseEvent
    case event.evaluated_permission
    when :allow
      client.beta.sessions.events.send_(
        session.id,
        events: [
          {
            type: "user.custom_tool_result",
            custom_tool_use_id: event.id,
            content: [{ type: "text", text: call_tool.call(event.name, event.input) }]
          }
        ]
      )
    when :ask
      approved = approved_by_user.call(event.name, event.input)
      client.beta.sessions.events.send_(
        session.id,
        events: [
          { type: "user.tool_confirmation", tool_use_id: event.id, result: approved ? "allow" : "deny" }
        ]
      )
      if approved
        client.beta.sessions.events.send_(
          session.id,
          events: [
            {
              type: "user.custom_tool_result",
              custom_tool_use_id: event.id,
              content: [{ type: "text", text: call_tool.call(event.name, event.input) }]
            }
          ]
        )
      end
    when :deny
      # Do nothing: the server answers the call itself.
    end
  when Anthropic::Beta::Sessions::BetaManagedAgentsSessionStatusIdleEvent
    break unless event.stop_reason.is_a?(Anthropic::Beta::Sessions::BetaManagedAgentsSessionRequiresAction)
  end
end
```

**Rust**

```rust
use anthropic::types::beta::sessions::events::{
    BetaManagedAgentsAgentEvaluatedPermission as Permission,
    BetaManagedAgentsSessionStatusIdleEventStopReason as StopReason,
    BetaManagedAgentsStreamSessionEvents as Event,
    BetaManagedAgentsUserToolConfirmationResult as Confirmation,
};

let events = client.beta().sessions().events();
let mut stream = events.stream(&session.id).await?;
while let Some(event) = stream.try_next().await? {
    match event {
        Event::AgentCustomToolUse(call) => {
            let allowed = match call.evaluated_permission {
                Some(Permission::Allow) => true,
                Some(Permission::Ask) => {
                    let approved = approved_by_user(&call.name, &call.input);
                    let answer = if approved {
                        Confirmation::Allow
                    } else {
                        Confirmation::Deny
                    };
                    let confirmation =
                        BetaManagedAgentsEventParams::user_tool_confirmation(&call.id, answer);
                    let params = EventSendParams::builder()
                        .session_id(&session.id)
                        .events([confirmation])
                        .build();
                    events.send(params).await?;
                    approved
                }
                // On deny, do nothing: the server answers the call itself.
                _ => false,
            };
            if allowed {
                let output = call_tool(&call.name, &call.input);
                let result =
                    BetaManagedAgentsEventParams::user_custom_tool_result(call.id, output);
                let params = EventSendParams::builder()
                    .session_id(&session.id)
                    .events([result])
                    .build();
                events.send(params).await?;
            }
        }
        Event::SessionStatusIdle(idle) => match idle.stop_reason {
            StopReason::RequiresAction(_) => {}
            _ => break,
        },
        _ => {}
    }
}
```

This example doesn’t handle dropped streams or restarts. If a call closes while someone is approving it, such as after an interrupt or another client’s denial, the example still runs the tool. It also doesn’t answer confirmations for built-in or MCP tools. For production in Python, TypeScript, or Go, consider the SDK’s [tool runners](self-hosted-sandboxes-reference.md#session-tool-runner), which reconnect for you. To reconnect in your own code, see [Reconnect without missing events](#reconnect-without-missing-events).

### Confirm a tool call

Send a `user.tool_confirmation` event, passing the event ID in the `tool_use_id` (java: `toolUseId`; php: `toolUseID`; csharp, go: `ToolUseID`) parameter. Set `result` (csharp, go: `Result`) to `"allow"` or `"deny"`. See [Respond to confirmation requests](permission-policies.md#respond-to-confirmation-requests) for which calls wait for a confirmation and how to explain a denial.

A custom tool call whose `evaluated_permission` (java, php: `evaluatedPermission`; csharp, go: `EvaluatedPermission`) is `ask` takes the same `user.tool_confirmation`. Once you allow it, run the tool and [return a custom tool result](#return-a-custom-tool-result).

The following example approves every pending call. Use it only in a session that has no custom tools and doesn’t run in a self-hosted sandbox.

**cURL**

This workflow needs more logic than a single shell command. Use the [Anthropic SDK](../cli-sdks-libraries/overview.md) to run it.

**CLI**

This workflow needs more logic than a single shell command. Use the [Anthropic SDK](../cli-sdks-libraries/overview.md) to run it.

**Python**

```python
with client.beta.sessions.events.stream(session.id) as stream:
    for event in stream:
        if event.type == "session.status_idle" and (stop_reason := event.stop_reason):
            match stop_reason.type:
                case "requires_action":
                    for event_id in stop_reason.event_ids:
                        client.beta.sessions.events.send(
                            session.id,
                            events=[
                                {
                                    "type": "user.tool_confirmation",
                                    "tool_use_id": event_id,
                                    "result": "allow",
                                },
                            ],
                        )
                case "end_turn":
                    break
```

**TypeScript**

```typescript
const stream = await client.beta.sessions.events.stream(session.id);

for await (const event of stream) {
  if (event.type !== "session.status_idle") {
    continue;
  }
  if (event.stop_reason.type === "end_turn") {
    break;
  }
  if (event.stop_reason.type !== "requires_action") {
    continue;
  }

  for (const eventId of event.stop_reason.event_ids) {
    await client.beta.sessions.events.send(session.id, {
      events: [
        {
          type: "user.tool_confirmation",
          tool_use_id: eventId,
          result: "allow"
        }
      ]
    });
  }
}
```

**C#**

```csharp
await foreach (var streamEvent in client.Beta.Sessions.Events.StreamStreaming(session.ID))
{
    if (streamEvent.Value is not BetaManagedAgentsSessionStatusIdleEvent idle) continue;

    if (idle.StopReason?.Value is BetaManagedAgentsSessionRequiresAction requiresAction)
    {
        foreach (var eventId in requiresAction.EventIds)
        {
            await client.Beta.Sessions.Events.Send(session.ID, new()
            {
                Events =
                [
                    new BetaManagedAgentsUserToolConfirmationEventParams
                    {
                        ToolUseID = eventId,
                        Result = BetaManagedAgentsUserToolConfirmationEventParamsResult.Allow,
                    },
                ],
            });
        }
    }
    else if (idle.StopReason?.Value is BetaManagedAgentsSessionEndTurn)
    {
        break;
    }
}
```

**Go**

```go
	stream := client.Beta.Sessions.Events.StreamEvents(ctx, session.ID, anthropic.BetaSessionEventStreamParams{})
	defer stream.Close()

loop:
	for stream.Next() {
		event, ok := stream.Current().AsAny().(anthropic.BetaManagedAgentsSessionStatusIdleEvent)
		if !ok {
			continue
		}
		switch stopReason := event.StopReason.AsAny().(type) {
		case anthropic.BetaManagedAgentsSessionRequiresAction:
			for _, eventID := range stopReason.EventIDs {
				if _, err := client.Beta.Sessions.Events.Send(ctx, session.ID, anthropic.BetaSessionEventSendParams{
					Events: []anthropic.BetaManagedAgentsEventParamsUnion{{
						OfUserToolConfirmation: &anthropic.BetaManagedAgentsUserToolConfirmationEventParams{
							ToolUseID: eventID,
							Result:    anthropic.BetaManagedAgentsUserToolConfirmationEventParamsResultAllow,
						},
					}},
				}); err != nil {
					panic(err)
				}
			}
		case anthropic.BetaManagedAgentsSessionEndTurn:
			break loop
		}
	}
	if err := stream.Err(); err != nil {
		panic(err)
	}
```

**Java**

```java
try (var stream = client.beta().sessions().events().streamStreaming(session.id())) {
    stream.stream()
        .filter(BetaManagedAgentsStreamSessionEvents::isSessionStatusIdle)
        .map(idleEvent -> idleEvent.asSessionStatusIdle().stopReason())
        .takeWhile(stopReason -> !stopReason.isEndTurn())
        .filter(stopReason -> stopReason.isRequiresAction())
        .flatMap(stopReason -> stopReason.asRequiresAction().eventIds().stream())
        .forEach(toolUseId -> client.beta().sessions().events().send(
            session.id(),
            EventSendParams.builder()
                .addEvent(BetaManagedAgentsUserToolConfirmationEventParams.builder()
                    .toolUseId(toolUseId)
                    .result(BetaManagedAgentsUserToolConfirmationEventParams.Result.ALLOW)
                    .build())
                .build()));
}
```

**PHP**

```php
$stream = $client->beta->sessions->events->streamStream($session->id);

foreach ($stream as $event) {
    if ($event instanceof \Anthropic\Beta\Sessions\Events\ManagedAgentsSessionStatusIdleEvent && $event->stopReason) {
        switch (true) {
            case $event->stopReason instanceof \Anthropic\Beta\Sessions\Events\ManagedAgentsSessionRequiresAction:
                foreach ($event->stopReason->eventIDs as $eventId) {
                    $client->beta->sessions->events->send(
                        $session->id,
                        events: [
                            [
                                'type' => 'user.tool_confirmation',
                                'tool_use_id' => $eventId,
                                'result' => 'allow',
                            ],
                        ],
                    );
                }
                break;
            case $event->stopReason instanceof \Anthropic\Beta\Sessions\Events\ManagedAgentsSessionEndTurn:
                break 2;
        }
    }
}
```

**Ruby**

```ruby
client.beta.sessions.events.stream_events(session.id).each do |event|
  case event
  when Anthropic::Beta::Sessions::BetaManagedAgentsSessionStatusIdleEvent
    stop_reason = event.stop_reason
    case stop_reason
    when Anthropic::Beta::Sessions::BetaManagedAgentsSessionRequiresAction
      stop_reason.event_ids.each do |event_id|
        client.beta.sessions.events.send_(
          session.id,
          events: [
            {type: "user.tool_confirmation", tool_use_id: event_id, result: "allow"}
          ]
        )
      end
    when Anthropic::Beta::Sessions::BetaManagedAgentsSessionEndTurn
      break
    end
  end
end
```

**Rust**

```rust
use anthropic::types::beta::sessions::events::{
    BetaManagedAgentsSessionStatusIdleEventStopReason as StopReason,
    BetaManagedAgentsStreamSessionEvents as Event,
    BetaManagedAgentsUserToolConfirmationResult as Confirmation,
};

let events = client.beta().sessions().events();
let mut stream = events.stream(&session.id).await?;
while let Some(event) = stream.try_next().await? {
    let Event::SessionStatusIdle(idle) = event else {
        continue;
    };
    match idle.stop_reason {
        StopReason::RequiresAction(action) => {
            for event_id in action.event_ids {
                let confirmation = BetaManagedAgentsEventParams::user_tool_confirmation(
                    event_id,
                    Confirmation::Allow,
                );
                let params = EventSendParams::builder()
                    .session_id(&session.id)
                    .events([confirmation])
                    .build();
                events.send(params).await?;
            }
        }
        StopReason::EndTurn(_) => break,
        _ => {}
    }
}
```

The previous example approves each call after the session goes idle. If the agent has [workflow runs](workflow-runs.md) open or the session has async tools, a tool call can wait for your confirmation while the session stays `running`. Don’t wait for the idle event: when an `agent.tool_use`, `agent.mcp_tool_use`, or `agent.custom_tool_use` event arrives whose [`evaluated_permission` (java, php: `evaluatedPermission`; csharp, go: `EvaluatedPermission`) value](permission-policies.md#see-how-each-call-was-evaluated) is `ask`, answer it. For custom tool calls, see [Act on the outcome of each call](permission-policies.md#act-on-the-outcome-of-each-call).

## Resume an idle session

Sessions persist between interactions. To resume a session, send a `user.message` event to it as usual:

**cURL**

```bash
# In production, pass the stored ID of the session you want to resume.
curl --fail-with-body -sS "https://api.anthropic.com/v1/sessions/$SESSION_ID/events?beta=true" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01" \
  -H "content-type: application/json" \
  -d '{
    "events": [
      {
        "type": "user.message",
        "content": [
          {"type": "text", "text": "Now run the tests against the changes you made earlier."}
        ]
      }
    ]
  }'
```

**CLI**

```bash
# In production, pass the stored ID of the session you want to resume.
ant beta:sessions:events send --session-id "$SESSION_ID" <<'YAML'
events:
  - type: user.message
    content:
      - type: text
        text: Now run the tests against the changes you made earlier.
YAML
```

**Python**

```python
# Resume a previously created session by sending it a new user.message event.
# In production, pass the stored ID of the session you want to resume.
client.beta.sessions.events.send(
    session.id,
    events=[
        {
            "type": "user.message",
            "content": [
                {
                    "type": "text",
                    "text": "Now run the tests against the changes you made earlier.",
                },
            ],
        },
    ],
)
```

**TypeScript**

```typescript
// Resume a previously created session by sending it a new user event.
// In production, pass the stored ID of the session you want to resume.
await client.beta.sessions.events.send(session.id, {
  events: [
    {
      type: "user.message",
      content: [
        {
          type: "text",
          text: "Now run the tests against the changes you made earlier."
        }
      ]
    }
  ]
});
```

**C#**

```csharp
// Resume a previously created session by ID. In production, pass the
// session ID you stored when the session was created.
await client.Beta.Sessions.Events.Send(session.ID, new()
{
    Events =
    [
        new BetaManagedAgentsUserMessageEventParams
        {
            Content =
            [
                new BetaManagedAgentsTextBlock
                {
                    Text = "Now run the tests against the changes you made earlier.",
                },
            ],
        },
    ],
});
```

**Go**

```go
// Resume a previously created session by sending it a new user.message
// event. In production, pass the stored ID of the session to resume.
if _, err := client.Beta.Sessions.Events.Send(ctx, session.ID, anthropic.BetaSessionEventSendParams{
	Events: []anthropic.BetaManagedAgentsEventParamsUnion{{
		OfUserMessage: &anthropic.BetaManagedAgentsUserMessageEventParams{
			Content: []anthropic.BetaManagedAgentsUserMessageEventParamsContentUnion{{
				OfText: &anthropic.BetaManagedAgentsTextBlockParam{
					Text: "Now run the tests against the changes you made earlier.",
				},
			}},
		},
	}},
}); err != nil {
	panic(err)
}
```

**Java**

```java
// Resume a previously created session by ID. In production, pass the
// session ID you stored when the session was created.
client.beta().sessions().events().send(
    session.id(),
    EventSendParams.builder()
        .addEvent(BetaManagedAgentsUserMessageEventParams.builder()
            .addTextContent("Now run the tests against the changes you made earlier.")
            .build())
        .build());
```

**PHP**

```php
// Resume a previously created session by sending it a new user.message event.
// In production, pass the session ID you stored when the session was created.
$client->beta->sessions->events->send(
    $session->id,
    events: [
        [
            'type' => 'user.message',
            'content' => [
                [
                    'type' => 'text',
                    'text' => 'Now run the tests against the changes you made earlier.',
                ],
            ],
        ],
    ],
);
```

**Ruby**

```ruby
# To resume a session, send it the next event. In production,
# pass the session ID you stored when the session was created.
client.beta.sessions.events.send_(
  session.id,
  events: [
    {
      type: "user.message",
      content: [
        {type: "text", text: "Now run the tests against the changes you made earlier."}
      ]
    }
  ]
)
```

**Rust**

```rust
// Resume a previously created session by sending it a new user.message event.
// In production, pass the stored ID of the session you want to resume.
let message = BetaManagedAgentsEventParams::user_message(
    "Now run the tests against the changes you made earlier.",
);
let params = EventSendParams::builder()
    .session_id(&session.id)
    .events([message])
    .build();
client.beta().sessions().events().send(params).await?;
```

A session keeps its conversation history until you delete the session. When a session goes idle, Claude Managed Agents checkpoints its sandbox. The checkpoint preserves the full sandbox state, including the filesystem, installed packages, and any files the agent created.

> [!NOTE]
> Sandbox state is preserved for only 30 days after the sandbox is created, and activity does not extend this window. After 30 days the sandbox state (files, installed tools, and so on) is unrecoverable, and a resumed session starts from a fresh sandbox. If your workflow depends on sandbox contents, have the agent write important artifacts to [outputs](define-outcomes.md#retrieve-deliverables) before the window ends.

## Interrupt the agent

Send a `user.interrupt` event to stop the agent while it runs, then follow up with a `user.message` event to redirect it:

**cURL**

```bash
# Agent is currently analyzing a file...
# Interrupt with a new direction:
curl --fail-with-body -sS "https://api.anthropic.com/v1/sessions/$SESSION_ID/events?beta=true" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01" \
  -H "content-type: application/json" \
  -d '{
    "events": [
      {"type": "user.interrupt"},
      {
        "type": "user.message",
        "content": [
          {"type": "text", "text": "Instead, focus on fixing the bug in line 42."}
        ]
      }
    ]
  }'
```

**CLI**

```bash
# Agent is currently analyzing a file...
# Interrupt with a new direction:
ant beta:sessions:events send --session-id "$SESSION_ID" <<'YAML'
events:
  - type: user.interrupt
  - type: user.message
    content:
      - type: text
        text: Instead, focus on fixing the bug in line 42.
YAML
```

**Python**

```python
# Agent is currently analyzing a file...
# Interrupt with a new direction:
client.beta.sessions.events.send(
    session.id,
    events=[
        {"type": "user.interrupt"},
        {
            "type": "user.message",
            "content": [
                {
                    "type": "text",
                    "text": "Instead, focus on fixing the bug in line 42.",
                },
            ],
        },
    ],
)
```

**TypeScript**

```typescript
// Agent is currently analyzing a file...
// Interrupt with a new direction:
await client.beta.sessions.events.send(session.id, {
  events: [
    { type: "user.interrupt" },
    {
      type: "user.message",
      content: [
        {
          type: "text",
          text: "Instead, focus on fixing the bug in line 42."
        }
      ]
    }
  ]
});
```

**C#**

```csharp
// Agent is currently analyzing a file...
// Interrupt with a new direction:
await client.Beta.Sessions.Events.Send(session.ID, new()
{
    Events =
    [
        new BetaManagedAgentsUserInterruptEventParams(),
        new BetaManagedAgentsUserMessageEventParams
        {
            Content =
            [
                new BetaManagedAgentsTextBlock
                {
                    Text = "Instead, focus on fixing the bug in line 42.",
                },
            ],
        },
    ],
});
```

**Go**

```go
// Agent is currently analyzing a file...
// Interrupt with a new direction:
if _, err := client.Beta.Sessions.Events.Send(ctx, session.ID, anthropic.BetaSessionEventSendParams{
	Events: []anthropic.BetaManagedAgentsEventParamsUnion{
		{
			OfUserInterrupt: &anthropic.BetaManagedAgentsUserInterruptEventParams{},
		},
		{
			OfUserMessage: &anthropic.BetaManagedAgentsUserMessageEventParams{
				Content: []anthropic.BetaManagedAgentsUserMessageEventParamsContentUnion{{
					OfText: &anthropic.BetaManagedAgentsTextBlockParam{
						Text: "Instead, focus on fixing the bug in line 42.",
					},
				}},
			},
		},
	},
}); err != nil {
	panic(err)
}
```

**Java**

```java
// Agent is currently analyzing a file...
// Interrupt with a new direction:
client.beta().sessions().events().send(
    session.id(),
    EventSendParams.builder()
        .addEvent(BetaManagedAgentsUserInterruptEventParams.builder().build())
        .addEvent(BetaManagedAgentsUserMessageEventParams.builder()
            .addTextContent("Instead, focus on fixing the bug in line 42.")
            .build())
        .build());
```

**PHP**

```php
// Agent is currently analyzing a file...
// Interrupt with a new direction:
$client->beta->sessions->events->send(
    $session->id,
    events: [
        ['type' => 'user.interrupt'],
        [
            'type' => 'user.message',
            'content' => [
                [
                    'type' => 'text',
                    'text' => 'Instead, focus on fixing the bug in line 42.',
                ],
            ],
        ],
    ],
);
```

**Ruby**

```ruby
# Agent is currently analyzing a file...
# Interrupt with a new direction:
client.beta.sessions.events.send_(
  session.id,
  events: [
    {type: "user.interrupt"},
    {
      type: "user.message",
      content: [
        {type: "text", text: "Instead, focus on fixing the bug in line 42."}
      ]
    }
  ]
)
```

**Rust**

```rust
// Agent is currently analyzing a file...
// Interrupt with a new direction:
let message = BetaManagedAgentsEventParams::user_message(
    "Instead, focus on fixing the bug in line 42.",
);
let params = EventSendParams::builder()
    .session_id(&session.id)
    .events([BetaManagedAgentsEventParams::user_interrupt(), message])
    .build();
client.beta().sessions().events().send(params).await?;
```

The call returns as soon as the events are queued. The interrupt then takes effect in this order:

1. The agent applies the interrupt. Until then, the interrupt’s `processed_at` (java, php: `processedAt`; csharp, go: `ProcessedAt`) stays `null` (python, rust: `None`; ruby: `nil`; java: `Optional.empty()`; go: `time.Time{}`) and the session stays `running`. A model response in progress stops immediately, but the interrupt can take longer to apply while tool calls are running.
2. The `user.interrupt` event appears on the stream, and the interrupted turn ends with a `session.status_idle` event.
3. The agent starts its next turn with the `user.message` you sent after the interrupt.

The idle event’s `stop_reason.type` is `end_turn`, the same value as a turn that completes on its own. If workflow runs are open, the interrupt ends none of them. A run that’s running can keep the session `running`, so the `session.status_idle` event in step 2 might not arrive. See [Interrupt a session with runs open](workflow-runs.md#interrupt-a-session-with-runs-open).

In a session with async tools, the agent calls its tools from scripts that it writes. The interrupt also ends the unfinished scripts on the threads that it reaches and closes their calls. See [how an interrupt works with async tools](async-tools-manage.md#interrupt-the-agent).

## List past events

Retrieve the full event history for a session:

**cURL**

```bash
curl --fail-with-body -sS "https://api.anthropic.com/v1/sessions/$SESSION_ID/events?beta=true" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01" \
  -H "content-type: application/json"
```

**CLI**

```bash
ant beta:sessions:events list --session-id "$SESSION_ID" --format jsonl
```

**Python**

```python
events = client.beta.sessions.events.list(session.id)
for event in events.data:
    print(f"[{event.type}] {event.processed_at}")
```

**TypeScript**

```typescript
const events = await client.beta.sessions.events.list(session.id);
for (const event of events.data) {
  console.log(`[${event.type}] ${event.processed_at}`);
}
```

**C#**

```csharp
var events = await client.Beta.Sessions.Events.List(session.ID);
foreach (var sessionEvent in events.Items)
{
    Console.WriteLine($"[{sessionEvent.Type.Raw()}] {sessionEvent.ProcessedAt}");
}
```

**Go**

```go
events, err := client.Beta.Sessions.Events.List(ctx, session.ID, anthropic.BetaSessionEventListParams{})
if err != nil {
	panic(err)
}
for _, event := range events.Data {
	fmt.Printf("[%s] %s\n", event.Type, event.ProcessedAt)
}
```

**Java**

```java
var events = client.beta().sessions().events().list(session.id());
for (var event : events.data()) {
    IO.println("[" + event.type().asString() + "] " + event.processedAt().orElse(null));
}
```

**PHP**

```php
$events = $client->beta->sessions->events->list($session->id);
foreach ($events->data as $event) {
    $processedAt = ($event->processedAt ?? null)?->format(DATE_RFC3339) ?? 'null';
    echo "[{$event->type}] {$processedAt}\n";
}
```

**Ruby**

```ruby
events = client.beta.sessions.events.list(session.id)
events.data.each { puts "[#{it.type}] #{it.processed_at}" }
```

**Rust**

```rust
let page = client.beta().sessions().events().list(&session.id).await?;
for event in page.data {
    println!("[{}] {:?}", event.kind(), event.processed_at());
}
```

Pass a `types` (curl: `types[]`; cli: `--type`; csharp, go: `Types`) filter to return only specific event types:

**cURL**

```bash
curl --fail-with-body -sS "https://api.anthropic.com/v1/sessions/$SESSION_ID/events?beta=true&types[]=agent.tool_use&types[]=agent.tool_result" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01"
```

**CLI**

```bash
ant beta:sessions:events list --session-id "$SESSION_ID" \
  --type agent.tool_use --type agent.tool_result \
  --format jsonl
```

**Python**

```python
events = client.beta.sessions.events.list(
    session.id,
    types=["agent.tool_use", "agent.tool_result"],
)
for event in events.data:
    print(f"[{event.type}] {event.processed_at}")
```

**TypeScript**

```typescript
const events = await client.beta.sessions.events.list(session.id, {
  types: ["agent.tool_use", "agent.tool_result"]
});
for (const event of events.data) {
  console.log(`[${event.type}] ${event.processed_at}`);
}
```

**C#**

```csharp
var events = await client.Beta.Sessions.Events.List(session.ID, new()
{
    Types = ["agent.tool_use", "agent.tool_result"],
});
foreach (var sessionEvent in events.Items)
{
    Console.WriteLine($"[{sessionEvent.Type.Raw()}] {sessionEvent.ProcessedAt}");
}
```

**Go**

```go
events, err := client.Beta.Sessions.Events.List(ctx, session.ID, anthropic.BetaSessionEventListParams{
	Types: []anthropic.BetaManagedAgentsSessionEventType{
		anthropic.BetaManagedAgentsSessionEventTypeAgentToolUse,
		anthropic.BetaManagedAgentsSessionEventTypeAgentToolResult,
	},
})
if err != nil {
	panic(err)
}
for _, event := range events.Data {
	fmt.Printf("[%s] %s\n", event.Type, event.ProcessedAt)
}
```

**Java**

```java
var events = client.beta().sessions().events().list(
    session.id(),
    EventListParams.builder()
        .addType(BetaManagedAgentsSessionEventType.AGENT_TOOL_USE)
        .addType(BetaManagedAgentsSessionEventType.AGENT_TOOL_RESULT)
        .build());
for (var event : events.data()) {
    event.agentToolUse().ifPresent(toolUse ->
        IO.println("[" + toolUse._type() + "] " + toolUse.processedAt()));
    event.agentToolResult().ifPresent(toolResult ->
        IO.println("[" + toolResult._type() + "] " + toolResult.processedAt()));
}
```

**PHP**

```php
$events = $client->beta->sessions->events->list(
    $session->id,
    types: ['agent.tool_use', 'agent.tool_result'],
);
foreach ($events->data as $event) {
    $processedAt = ($event->processedAt ?? null)?->format(DATE_RFC3339) ?? 'null';
    echo "[{$event->type}] {$processedAt}\n";
}
```

**Ruby**

```ruby
events = client.beta.sessions.events.list(
  session.id,
  types: ["agent.tool_use", "agent.tool_result"]
)
events.data.each { puts "[#{it.type}] #{it.processed_at}" }
```

**Rust**

```rust
let params = EventListParams::new(&session.id).types([
    BetaManagedAgentsSessionEventType::AgentToolUse,
    BetaManagedAgentsSessionEventType::AgentToolResult,
]);
let page = client.beta().sessions().events().list(params).await?;
for event in page.data {
    println!("[{}] {:?}", event.kind(), event.processed_at());
}
```

## Send system messages

On a [supported model](#supported-models), send a `system.message` event to give the agent privileged system-level context. The context applies to the accompanying turn and all subsequent turns. Use it when the agent needs updated system-level guidance mid-session, for example a different persona, revised constraints, or context fetched at runtime.

The event’s `content` (csharp, go: `Content`) accepts 1–1,000 text items. The server appends the content to the session’s system context as a `role: "system"` turn. It doesn’t replace the top-level system prompt, which the `system` (csharp, go: `System`; ruby: `system_`) field on the agent definition sets.

**cURL**

```bash
curl --fail-with-body -sS "https://api.anthropic.com/v1/sessions/$SESSION_ID/events?beta=true" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01" \
  -H "content-type: application/json" \
  -d '{
    "events": [
      {
        "type": "system.message",
        "content": [
          {"type": "text", "text": "The current timezone of the user is America/New_York."}
        ]
      }
    ]
  }'
```

**CLI**

```bash
ant beta:sessions:events send --session-id "$SESSION_ID" <<'YAML'
events:
  - type: system.message
    content:
      - type: text
        text: "The user's current timezone is America/New_York."
YAML
```

**Python**

```python
client.beta.sessions.events.send(
    session.id,
    events=[
        {
            "type": "system.message",
            "content": [
                {
                    "type": "text",
                    "text": "The user's current timezone is America/New_York.",
                },
            ],
        },
    ],
)
```

**TypeScript**

```typescript
await client.beta.sessions.events.send(session.id, {
  events: [
    {
      type: "system.message",
      content: [
        {
          type: "text",
          text: "The user's current timezone is America/New_York."
        }
      ]
    }
  ]
});
```

**C#**

```csharp
await client.Beta.Sessions.Events.Send(session.ID, new()
{
    Events =
    [
        new BetaManagedAgentsSystemMessageEventParams
        {
            Content =
            [
                new BetaManagedAgentsSystemContentBlock
                {
                    Text = "The user's current timezone is America/New_York.",
                },
            ],
        },
    ],
});
```

**Go**

```go
if _, err := client.Beta.Sessions.Events.Send(ctx, session.ID, anthropic.BetaSessionEventSendParams{
	Events: []anthropic.BetaManagedAgentsEventParamsUnion{{
		OfSystemMessage: &anthropic.BetaManagedAgentsSystemMessageEventParams{
			Content: []anthropic.BetaManagedAgentsSystemContentBlockParam{{
				Text: "The user's current timezone is America/New_York.",
			}},
		},
	}},
}); err != nil {
	panic(err)
}
```

**Java**

```java
client.beta().sessions().events().send(
    session.id(),
    EventSendParams.builder()
        .addEvent(BetaManagedAgentsSystemMessageEventParams.builder()
            .addTextContent("The user's current timezone is America/New_York.")
            .build())
        .build());
```

**PHP**

```php
$client->beta->sessions->events->send(
    $session->id,
    events: [
        [
            'type' => 'system.message',
            'content' => [
                [
                    'type' => 'text',
                    'text' => "The user's current timezone is America/New_York.",
                ],
            ],
        ],
    ],
);
```

**Ruby**

```ruby
client.beta.sessions.events.send_(
  session.id,
  events: [
    {
      type: "system.message",
      content: [
        {type: "text", text: "The user's current timezone is America/New_York."}
      ]
    }
  ]
)
```

**Rust**

```rust
let message = BetaManagedAgentsEventParams::system_message(
    "The user's current timezone is America/New_York.",
);
let params = EventSendParams::builder()
    .session_id(&session.id)
    .events([message])
    .build();
client.beta().sessions().events().send(params).await?;
```

### Supported models

To check whether your model supports `system.message`, see the Managed Agents row in [Availability of mid-conversation system messages](../build-with-claude/mid-conversation-system-messages.md#availability).

If the agent’s primary model does not support mid-conversation system injection, the API rejects the event with a `model_does_not_support_mid_conversation_system` validation error. The API does not check subagent models, because `system.message` lands on the primary thread only.

### System messages while a tool call is pending

While the session is idle with a `requires_action` stop reason, a `system.message` must trail a tool result event in the same request. If you send it on its own or with a `user.message`, the API rejects it until you resolve the pending tool events. In this state, a session with async tools can accept a `user.message` with a `system.message` after it. See [Send a message while calls are open](async-tools-manage.md#send-a-message-while-calls-are-open).

## Next steps

- [Preview responses with event deltas](event-deltas.md): Render the agent’s response text while the model is still generating it.
- [Inspect sessions and track usage](session-observability.md): Inspect a session in the Claude Console and read its token usage and list cost.
- [Subscribe to webhooks](webhooks.md): Get notified when major events occur without polling.
- [Event types](reference.md#event-types): Look up every event type a session can send or receive.

## Availability

- **Status:** beta (beta header `managed-agents-2026-04-01`)
- **Zero data retention:** not eligible. Not eligible for ZDR, except for self-hosted Managed Agents under Legacy ZDR. Sessions are stateful resources; transcripts persist until you delete them.
- **Platforms:** Claude API (beta), Amazon Bedrock (beta), Claude Platform on AWS (beta), Claude Models on Google Cloud (Anthropic managed) (beta)
- **Models:** `claude-fable-5-2`, `claude-mythos-5-2`, `claude-fable-5-1`, `claude-mythos-5-1`, `claude-fable-5`, `claude-mythos-5`, `claude-mythos-preview`, `claude-opus-5-6`, `claude-opus-5-5`, `claude-opus-5`, `claude-sonnet-5-6`, `claude-sonnet-5-5`, `claude-sonnet-5`, `claude-haiku-5-5`, `claude-haiku-4-5-20251001`, `claude-opus-4-8`, `claude-opus-4-7`, `claude-opus-4-6`, `claude-sonnet-4-6`, `claude-opus-4-5-20251101`
