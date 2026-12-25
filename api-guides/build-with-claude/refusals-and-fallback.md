---
title: "Refusals and fallback"
source_url: https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback
description: "What a declined request looks like, and how to get an answer from another model."
updated: 2026-12-14
---

# Refusals and fallback

Let Claude help you with this page

Add to my project:

```text
/claude-api add refusal handling and fallback to this project, as https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback describes
```

Explain it:

```text
Read https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback and explain how refusals and fallback would affect my app
```

Safety classifiers are checks that run on requests and responses. When one declines a request, the response is a refusal: a normal response with no answer or only part of one. Your app needs to detect the refusal and can usually get an answer by falling back to another model.

## When refusals and fallback affect you

Refusals and fallback matter when you:

* Get a successful response with no answer or an answer that stops partway
* Send work in security, life sciences, machine learning, or math, where benign requests can be declined
* Ask Claude to write out its reasoning in the response
* Want users to get an answer when the first model declines

## What refusals and fallback do

A refusal ends the response before any output or partway through it. The HTTP status is still 200, so error handlers and automatic retries don’t catch it. When the request falls under a named policy area, such as cyber harm, the response says which.

Fallback sends the same request to another model. Each model has its own safeguards, so another one can usually answer. The answer then comes from that model, which might be less capable.

## What you’ll see

A refusal has `stop_reason` set to `refusal`, and `stop_details` explains it. The `category` and `explanation` fields can be `null`.

**Response**

```json
{
  "id": "msg_01XFDUDYJgAACzvnptvVoYEL",
  "type": "message",
  "role": "assistant",
  "model": "claude-opus-5-5",
  "content": [],
  "stop_reason": "refusal",
  "stop_sequence": null,
  "stop_details": {
    "type": "refusal",
    "category": "cyber",
    "explanation": "This request was declined because it could enable cyber harm."
  },
  "usage": { "input_tokens": 412, "output_tokens": 0 }
}
```

## What to do

Check `stop_reason` before you read the content. On a refusal, discard any partial output and show the explanation or a message of your own.

**cURL**

```bash
curl https://api.anthropic.com/v1/messages \
  -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 1024,
    "messages": [
      {"role": "user", "content": "How do I prevent buffer overflows in C?"}
    ]
  }'
```

**CLI**

```bash
ant messages create \
  --model claude-opus-5-6 \
  --max-tokens 1024 \
  --message '{role: user, content: "How do I prevent buffer overflows in C?"}'
```

**Python**

```python
client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=1024,
    messages=[
        {
            "role": "user",
            "content": "How do I prevent buffer overflows in C?",
        }
    ],
)

if response.stop_reason == "refusal":
    details = response.stop_details
    explanation = details.explanation if details else None
    print(explanation or "This request was declined.")
else:
    for block in response.content:
        if block.type == "text":
            print(block.text)
```

**TypeScript**

```typescript
const client = new Anthropic();

const response = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 1024,
  messages: [{ role: "user", content: "How do I prevent buffer overflows in C?" }]
});

if (response.stop_reason === "refusal") {
  console.log(response.stop_details?.explanation ?? "This request was declined.");
} else {
  for (const block of response.content) {
    if (block.type === "text") {
      console.log(block.text);
    }
  }
}
```

**C#**

```csharp
AnthropicClient client = new();

var response = await client.Messages.Create(
    new()
    {
        Model = Model.ClaudeOpus5_6,
        MaxTokens = 1024,
        Messages =
        [
            new UserMessageParam
            {
                Content = "How do I prevent buffer overflows in C?",
            },
        ],
    }
);

if (response.StopReason == StopReason.Refusal)
{
    Console.WriteLine(
        response.StopDetails?.Explanation ?? "This request was declined.");
}
else
{
    foreach (var block in response.Content)
    {
        if (block.TryPickText(out var text))
            Console.WriteLine(text.Text);
    }
}
```

**Go**

```go
client := anthropic.NewClient()

params := anthropic.MessageNewParams{
	Model:     anthropic.ModelClaudeOpus5_6,
	MaxTokens: 1024,
	Messages: []anthropic.MessageParam{
		anthropic.NewUserMessage(
			anthropic.NewTextBlock("How do I prevent buffer overflows in C?"),
		),
	},
}
response, err := client.Messages.New(context.Background(), params)
if err != nil {
	log.Fatal(err)
}

if response.StopReason == anthropic.StopReasonRefusal {
	fmt.Println(cmp.Or(
		response.StopDetails.Explanation,
		"This request was declined.",
	))
	return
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

Message response = client.messages().create(MessageCreateParams.builder()
    .model(Model.CLAUDE_OPUS_5_6)
    .maxTokens(1024)
    .addUserMessage("How do I prevent buffer overflows in C?")
    .build());

if (response.stopReason().filter(StopReason.REFUSAL::equals).isPresent()) {
    IO.println(response.stopDetails()
        .flatMap(RefusalStopDetails::explanation)
        .orElse("This request was declined."));
} else {
    response.content().forEach(block ->
        block.text().ifPresent(text -> IO.println(text.text())));
}
```

**PHP**

```php
$client = new Client();

$response = $client->messages->create(
    model: Model::CLAUDE_OPUS_5_6,
    maxTokens: 1024,
    messages: [
        [
            'role' => 'user',
            'content' => 'How do I prevent buffer overflows in C?',
        ],
    ],
);

if ($response->stopReason === 'refusal') {
    echo $response->stopDetails?->explanation ?: 'This request was declined.',
        PHP_EOL;
} else {
    foreach ($response->content as $block) {
        if ($block instanceof \Anthropic\Messages\TextBlock) {
            echo $block->text, PHP_EOL;
        }
    }
}
```

**Ruby**

```ruby
client = Anthropic::Client.new

response = client.messages.create(
  model: Anthropic::Model::CLAUDE_OPUS_5_6,
  max_tokens: 1024,
  messages: [
    {role: "user", content: "How do I prevent buffer overflows in C?"}
  ]
)

if response.stop_reason == :refusal
  puts response.stop_details&.explanation || "This request was declined."
else
  response.content.each do |block|
    puts block.text if block.is_a?(Anthropic::Models::TextBlock)
  end
end
```

**Rust**

```rust
let client = Client::from_env()?;

let params = MessageCreateParams::builder()
    .model(Model::ClaudeOpus5_6)
    .max_tokens(1024)
    .messages([MessageParam::user(
        "How do I prevent buffer overflows in C?",
    )])
    .build();
let response = client.messages().create(params).await?;

if response.stop_reason == Some(StopReason::Refusal) {
    let explanation = if let Some(StopDetails::Refusal(details)) = &response.stop_details {
        details.explanation.as_deref()
    } else {
        None
    };
    println!("{}", explanation.unwrap_or("This request was declined."));
} else {
    println!("{}", response.text());
}
```

Then, pick how to retry on another model. The same model usually declines the same request again.<sup>[1](#footnotes)</sup>

| Approach | Use when | Trade-off |
| --- | --- | --- |
| [Server-side fallback](refusals-and-fallback/server-side-fallback.md) | You want the API to retry inside one request | It’s in beta, and you can name only permitted models |
| [Client-side fallback](refusals-and-fallback/client-side-fallback.md) | You use the SDK and want one setting on the client | It’s in beta, and each retry is another request |
| [Your own retry](refusals-and-fallback/examples/retrying-refused-request-another-model.md) | You need custom logic | You write it, and you redeem [fallback credit](fallback-credit.md) to avoid paying for a second cache write |

A refusal with the category `reasoning_extraction` needs a different prompt, not a different model. [Reasoning extraction](refusals-and-fallback/reference/categories.md#reasoning-extraction) lists what to ask for instead. When you stream, also handle [streaming refusals](../test-and-evaluate/strengthen-guardrails/handle-streaming-refusals.md), which can come after text is on screen.

With [Resumable Messages](resumption.md) turned on, a refusal leaves the interrupted block out of `content` and can return a token to [resume on another model](resumption-refusals.md#retry-on-another-model). That token replaces the fallback credit token.

## Managed Agents

In Managed Agents, a refusal ends the agent’s turn, and the session goes idle. Treat the turn as refused when the idle event’s `stop_reason` or `stop_details` has the type `refusal`. [Refusal responses](refusals-and-fallback/reference/responses.md#managed-agents) has the rules.

## Best practices

* **Count refusals separately:** Error rates don’t include them. Log each refusal and each response that a fallback model served, then alert on the gap between the two counts.
* **Cover every request path:** Retry handlers, background workers, subagents, and model calls inside your tools each need their own fallback.
* **Set fallback on the request:** A shared flag or cached setting can drift and leave a request uncovered, with no error.

## Considerations

* **Cost:** A refusal partway through is billed. [Refusals and fallback pricing](refusals-and-fallback/pricing.md) lists the categories that are also billed before any output.
* **Rate limits:** A refused request counts against your [rate limits](../../api-reference/rate-limits.md), whether or not it’s billed.
* **Earlier reasoning:** A fallback model usually can’t read the first model’s [thinking](thinking.md). [Fallback models](refusals-and-fallback/reference/fallback-models.md#thinking-blocks) says what to send.
* **Other declines:** An answer that declines in ordinary text doesn’t trigger fallback. [Kinds of decline](refusals-and-fallback/reference/responses.md#kinds-of-decline) compares them.
* **AI research:** A refusal with the category `frontier_llm` means that the request might involve work that could speed up frontier AI development. Adjacent AI research work can also trigger this category. [Refusal categories](refusals-and-fallback/reference/categories.md) says how to handle it.
* **Math research:** Claude Opus 5.6 and Claude Sonnet 5.6 can refuse research in math and theoretical computer science. [Math research refusals](refusals-and-fallback/reference/categories.md#math-research-refusals) has the areas.
* **Schemas:** A request with a schema can get a refusal with no fallback attempt. [Structured outputs and strict tool use](refusals-and-fallback/server-side-fallback/responses.md#structured-outputs-and-strict-tool-use) lists the cases.

## More on refusals and fallback

- [Refusals and fallback pricing](refusals-and-fallback/pricing.md): Which refusals are billed, and what a retry on another model adds.
- [Refusals and fallback troubleshooting](refusals-and-fallback/troubleshooting.md): Fixes for empty responses, repeated refusals, and refusals that no fallback retried.

## Reference

- [Refusal responses](refusals-and-fallback/reference/responses.md): The fields of a refusal, when it arrives, and how it shows in batches, threads, compaction, and Managed Agents.
- [Refusal categories](refusals-and-fallback/reference/categories.md): What each value of the refusal category covers, which models return it, and how to handle it.
- [Fallback models](refusals-and-fallback/reference/fallback-models.md): Which models can take over a refused request, and what to change in the request when they do.
- [Fallback with fast mode](refusals-and-fallback/reference/fast-mode.md): Which speed a fallback attempt runs at, and what to set for each way of falling back.

## Examples

- [Retrying a refused request on another model](refusals-and-fallback/examples/retrying-refused-request-another-model.md): Detect a refusal in your own code, send the request to a second model, and keep the conversation there.

## Learn more

- [Classifier fallback and billing for Claude Fable 5](../../cookbook/fable-5-fallback-billing.md): Detect a refused request and fall back to another model, on the server or in the SDK.

## Related topics

- [Stop reasons and fallback](handling-stop-reasons.md): Find out why a Messages API response ended, and what your code does next.

## Footnotes

1. On Claude Haiku 5.5, only client-side fallback and your own retry work, and a refusal has no fallback credit. For what each model allows, see [Permitted fallback models](refusals-and-fallback/reference/fallback-models.md#permitted-fallback-models). [↩](#user-content-fnref-haiku)

## Availability

Classifier refusals are available or in beta on select models, depending on the API.

### API support

* **[Messages API](working-with-messages.md)**: Always on.
* **[Managed Agents](../managed-agents/overview.md)**: Always on.

#### Claude API

| API | Status | Models |
| --- | --- | --- |
| [Messages API](working-with-messages.md) | Available | [Claude Fable 5.2](../models/fable-5-2/overview.md), [Claude Mythos 5.2](../models/mythos-5-2/overview.md), [Claude Fable 5.1](../models/fable-5-1/overview.md), [Claude Mythos 5.1](../models/mythos-5-1/overview.md), [Claude Fable 5](../models/fable-5/overview.md), [Claude Mythos 5](../models/mythos-5/overview.md), [Claude Opus 5.6](../models/opus-5-6/overview.md), [Claude Opus 5.5](../models/opus-5-5/overview.md), [Claude Opus 5](../models/opus-5/overview.md), [Claude Sonnet 5.6](../models/sonnet-5-6/overview.md), [Claude Sonnet 5.5](../models/sonnet-5-5/overview.md), [Claude Haiku 5.5](../models/haiku-5-5/overview.md) |
| [Managed Agents](../managed-agents/overview.md) | Beta | Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Haiku 5.5 |

#### [Amazon Bedrock](claude-in-amazon-bedrock.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](working-with-messages.md) | Available | Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Haiku 5.5 |

#### [Amazon Bedrock (bedrock-runtime)](claude-on-amazon-bedrock-legacy.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](working-with-messages.md) | Available | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Haiku 5.5 |

#### [Claude Platform on AWS](claude-platform-on-aws.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](working-with-messages.md) | Available | Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Haiku 5.5 |
| [Managed Agents](../managed-agents/overview.md) | Beta | Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Haiku 5.5 |

#### [Claude Models on Google Cloud (Anthropic managed)](google-cloud/anthropic-managed.md), [Claude Models on Google Cloud (Google managed)](google-cloud/google-managed.md), [Microsoft Foundry (hosted on Anthropic)](claude-in-microsoft-foundry.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](working-with-messages.md) | Available | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Haiku 5.5 |

#### [Microsoft Foundry (hosted on Azure)](claude-in-microsoft-foundry.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](working-with-messages.md) | Available | Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Haiku 5.5 |
