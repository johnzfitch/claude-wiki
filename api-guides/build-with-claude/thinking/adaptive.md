---
title: "Adaptive thinking"
source_url: https://platform.claude.com/docs/en/build-with-claude/thinking/adaptive
description: "Claude determines for each request whether to think and how much. Steer it with effort and with your prompt."
---

# Adaptive thinking

Let Claude help you with this page

Add to my project:

```text
/claude-api use adaptive thinking in this project, as https://platform.claude.com/docs/en/build-with-claude/thinking/adaptive describes
```

Explain it:

```text
Read https://platform.claude.com/docs/en/build-with-claude/thinking/adaptive and explain how to steer adaptive thinking for my app
```

Adaptive thinking is how Claude thinks: for each request, it determines whether to think and for how long. You set no token budget, so hard requests get the reasoning that they need and routine ones stay fast. It suits traffic that mixes both, and agent work where the need changes from step to step.

## When to adjust adaptive thinking

Adjust adaptive thinking when you:

* See long reasoning on requests that don’t need it
* Get a fast, shallow answer to a request that needed care
* Have a conversation where only some turns are hard
* Call a model that answers without thinking unless you ask

By default, Claude thinks as much as the request and the model’s default effort call for. Keep that until your own tests show too much or too little thinking. Use [per-message effort](../effort-per-message.md) when the right depth changes partway through a cached conversation.

## What adaptive thinking does

With adaptive thinking, Claude weighs how complex the input is and whether reasoning would improve the answer. A factual question can get no thinking block at all, and a multistep problem gets a long one. In one test at the default effort, a question about a capital city took 0–6 thinking tokens. A pricing problem with two options took 90–163.

Adaptive thinking starts over for every request. In a tool loop, Claude can think before the first call, after any result, or not at all. Your code has to handle responses with and without thinking blocks.

## Use adaptive thinking

Set `thinking` to `{"type": "adaptive"}`. The same request then works on models that think by default and on models that think only when asked.

**cURL**

```bash
# The token comes from ant auth login. A workload or key holder sends its own credential.
curl https://api.anthropic.com/v1/messages \
  -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 16000,
    "thinking": {"type": "adaptive"},
    "messages": [{
      "role": "user",
      "content": "Our nightly job fails on the last day of some months, but not all. It adds one month to the current date. What is the likely bug?"
    }]
  }'
```

**CLI**

```bash
ant messages create <<'YAML'
model: claude-opus-5-6
max_tokens: 16000
thinking:
  type: adaptive
messages:
  - role: user
    content: >-
      Our nightly job fails on the last day of some months, but
      not all. It adds one month to the current date. What is the
      likely bug?
YAML
```

**Python**

```python
client = anthropic.Anthropic()

prompt = (
    "Our nightly job fails on the last day of some months, but "
    "not all. It adds one month to the current date. What is the "
    "likely bug?"
)

response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=16000,
    thinking={"type": "adaptive"},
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
  "Our nightly job fails on the last day of some months, but " +
  "not all. It adds one month to the current date. What is the " +
  "likely bug?";

const response = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 16000,
  thinking: { type: "adaptive" },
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
    "Our nightly job fails on the last day of some months, but "
    + "not all. It adds one month to the current date. What is the "
    + "likely bug?";

var response = await client.Messages.Create(new MessageCreateParams
{
    Model = Model.ClaudeOpus5_6,
    MaxTokens = 16000,
    Thinking = new ThinkingConfigAdaptive(),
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

prompt := "Our nightly job fails on the last day of some months, but " +
	"not all. It adds one month to the current date. What is the " +
	"likely bug?"

ctx := context.Background()
response, err := client.Messages.New(ctx, anthropic.MessageNewParams{
	Model:     anthropic.ModelClaudeOpus5_6,
	MaxTokens: 16000,
	Thinking: anthropic.ThinkingConfigParamUnion{
		OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{},
	},
	Messages: []anthropic.MessageParam{
		anthropic.NewUserMessage(anthropic.NewTextBlock(prompt)),
	},
})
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

String prompt = "Our nightly job fails on the last day of some months, "
    + "but not all. It adds one month to the current date. What is the "
    + "likely bug?";

MessageCreateParams params = MessageCreateParams.builder()
    .model(Model.CLAUDE_OPUS_5_6)
    .maxTokens(16000L)
    .thinking(ThinkingConfigAdaptive.builder().build())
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

$prompt = 'Our nightly job fails on the last day of some months, but '
    . 'not all. It adds one month to the current date. What is the '
    . 'likely bug?';

$response = $client->messages->create(
    model: Model::CLAUDE_OPUS_5_6,
    maxTokens: 16000,
    thinking: ['type' => 'adaptive'],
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

prompt = "Our nightly job fails on the last day of some months, but " \
  "not all. It adds one month to the current date. What is the " \
  "likely bug?"

response = client.messages.create(
  model: Anthropic::Model::CLAUDE_OPUS_5_6,
  max_tokens: 16_000,
  thinking: {type: :adaptive},
  messages: [{role: "user", content: prompt}]
)

response.content.each do |block|
  puts block.text if block.is_a?(Anthropic::Models::TextBlock)
end
```

**Rust**

```rust
let client = Client::from_env()?;

let prompt = "Our nightly job fails on the last day of some months, but \
    not all. It adds one month to the current date. What is the \
    likely bug?";

let params = MessageCreateParams::builder()
    .model(Model::ClaudeOpus5_6)
    .max_tokens(16_000)
    .messages([MessageParam::user(prompt)])
    .thinking(ThinkingConfigAdaptive::new())
    .build();
let response = client.messages().create(params).await?;

// text() joins the text blocks and skips the other block types
println!("{}", response.text());
```

## Set how readily Claude thinks

Set [effort](../effort.md) first, because it’s the main control. Each level changes how often Claude thinks and how deeply. No level guarantees a thinking block.

| Effort | How Claude thinks |
| --- | --- |
| `low` | As little as possible. It skips thinking where speed matters most. |
| `medium` | A moderate amount. It can skip thinking on routine questions. |
| `high` | On most requests that gain from it, and deeply on complex ones. |
| `xhigh` | More readily and more deeply than at `high`, for long exploration. |
| `max` | The most readily and the most deeply, with no limit on length apart from `max_tokens`. |

## Steer thinking from the prompt

Add guidance when Claude still thinks too little or too much at the level that you chose. A line in the system prompt applies to every turn. This one asks for more thinking.

**System**

```text
This task involves multistep reasoning. Think carefully before responding.
```

This one asks for less.<sup>[1](#footnotes)</sup>

**System**

```text
Thinking adds latency and should only be used when it will meaningfully improve answer quality, typically for problems that require multistep reasoning. When in doubt, respond directly.
```

To steer one turn, end the user message with `Please think hard before responding.` or `Answer directly without deliberating.` The cached prompt stays as it is.

When you ask for only a number at `low` or `medium` effort, Claude Opus 5.6 occasionally skips steps and miscalculates. To prevent that, [have the model work out calculations](../prompt-engineering/prompting-claude-opus-5-6.md#have-the-model-work-out-calculations).

On Claude Sonnet 5.6, asking for a direct answer can cause mistakes in multistep calculations. To reduce that model’s thinking, start the conversation with the [system prompt text from its prompting guide](../prompt-engineering/prompting-claude-sonnet-5-6.md#migrate-from-thinking-off).

## Check how much Claude thought

Read `thinking_tokens` in the response’s usage. Track it across a sample of real traffic to see what a change did.

**Response**

```json
{
  "usage": {
    "output_tokens": 505,
    "output_tokens_details": {
      "thinking_tokens": 163
    }
  }
}
```

## Best practices

* **Measure before you ship:** Run the same requests with and without a change. Compare how often Claude thinks, output tokens, latency, and answer quality.
* **Prefer effort to wording:** Effort levels are calibrated, and prompts are sensitive to exact words. If one phrasing has no effect, use a more direct one. Asking for less thinking can lower quality on tasks that need it.
* **Leave room in the output limit:** At `high` effort and higher, Claude is more likely to use all of `max_tokens`.
* **Expect less thinking in long conversations:** Thinking for each request tends to drop as a conversation grows, so steer a late, hard turn from the prompt.

## Considerations

* **Fixed budgets:** Adaptive thinking takes no `budget_tokens`. To move code that sets one, follow [Extended thinking migration](../extended-thinking/migration.md).
* **Forced tool calls:** When `tool_choice` forces a call, the response starts with the call and has no thinking. Some models reject [forced tool use](../../agents-and-tools/tool-use/define-tools.md#forcing-tool-use).

## Learn more

- [Work with thinking blocks](../../../cookbook/extended-thinking.md): Use adaptive thinking, read and stream Claude’s reasoning, and count the tokens that it takes.
- [Use thinking with tools](../../../cookbook/extended-thinking/with-tool-use.md): Combine adaptive thinking with one or several tool calls, and pass thinking blocks back correctly.

## Availability

Adaptive thinking is available on select models and eligible for zero data retention and HIPAA readiness.

### API support

* **[Messages API](../working-with-messages.md)**: On by default. `thinking: {"type": "disabled"}` turns it off on models that accept that value. Where it is off by default, set `thinking` to `adaptive`.
* **[Managed Agents](../../managed-agents/overview.md)**: Always on.

#### Claude API

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../working-with-messages.md) | Available | [Claude Fable 5.2](../../models/fable-5-2/overview.md), [Claude Mythos 5.2](../../models/mythos-5-2/overview.md), [Claude Fable 5.1](../../models/fable-5-1/overview.md), [Claude Mythos 5.1](../../models/mythos-5-1/overview.md), [Claude Fable 5](../../models/fable-5/overview.md), [Claude Mythos 5](../../models/mythos-5/overview.md), Claude Mythos Preview, [Claude Opus 5.6](../../models/opus-5-6/overview.md), [Claude Opus 5.5](../../models/opus-5-5/overview.md), [Claude Opus 5](../../models/opus-5/overview.md), [Claude Opus 4.8](../../models/opus-4-8/overview.md), [Claude Opus 4.7](../../models/opus-4-7/overview.md), [Claude Opus 4.6](../../models/opus-4-6/overview.md), [Claude Sonnet 5.6](../../models/sonnet-5-6/overview.md), [Claude Sonnet 5.5](../../models/sonnet-5-5/overview.md), [Claude Sonnet 5](../../models/sonnet-5/overview.md), [Claude Sonnet 4.6](../../models/sonnet-4-6/overview.md), [Claude Haiku 5.5](../../models/haiku-5-5/overview.md) |
| [Managed Agents](../../managed-agents/overview.md) | Available | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Mythos Preview, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |

#### [Amazon Bedrock](../claude-in-amazon-bedrock.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../working-with-messages.md) | Available | Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Sonnet 5.5, Claude Sonnet 5, Claude Haiku 5.5 |

#### [Amazon Bedrock (bedrock-runtime)](../claude-on-amazon-bedrock-legacy.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../working-with-messages.md) | Available | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |

#### [Claude Platform on AWS](../claude-platform-on-aws.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../working-with-messages.md) | Available | Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |
| [Managed Agents](../../managed-agents/overview.md) | Available | Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |

#### [Claude Models on Google Cloud (Anthropic managed)](../google-cloud/anthropic-managed.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../working-with-messages.md) | Available | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |
| [Managed Agents](../../managed-agents/overview.md) | Available | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |

#### [Claude Models on Google Cloud (Google managed)](../google-cloud/google-managed.md), [Microsoft Foundry (hosted on Anthropic)](../claude-in-microsoft-foundry.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../working-with-messages.md) | Available | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |

#### [Microsoft Foundry (hosted on Azure)](../claude-in-microsoft-foundry.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../working-with-messages.md) | Available | Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Haiku 5.5 |

### Data handling

[Data handling overview](../../manage-claude/api-and-data-retention.md#feature-eligibility)

| Item | Zero data retention | HIPAA |
| --- | --- | --- |
| Status | Eligible (restrictions apply to [Covered Models](../../manage-claude/api-and-data-retention.md#model-specific-data-retention-requirements)) | Eligible |

Applicable endpoints:

* `/v1/messages`

For each model’s default, see [Thinking configuration](reference/configuration.md).

## Footnotes

1. On Claude Fable 5.2, Claude Sonnet 5.5, and Claude Haiku 5.5, a prompt doesn’t reliably reduce thinking. Lower [effort](../effort.md) instead. [↩](#user-content-fnref-less)
