---
title: "Multilingual support"
source_url: https://platform.claude.com/docs/en/build-with-claude/multilingual-support
description: "Claude excels at tasks across multiple languages, maintaining strong cross-lingual performance relative to English."
---

# Multilingual support

## Overview

Claude demonstrates robust multilingual capabilities, with particularly strong performance in zero-shot tasks across languages.

Claude is capable in many languages beyond those benchmarked in the following table. Test with any languages relevant to your specific use cases.

## Performance data

The following table shows zero-shot scores for Claude models on [Global-MMLU](https://arxiv.org/abs/2412.03304), which extends the [MMLU (Massive Multitask Language Understanding)](https://en.wikipedia.org/wiki/MMLU) test set to 42 languages. Each score is a percentage of the same model’s English score:

| Language | Claude Fable 5.2 | Claude Opus 5.6 | Claude Sonnet 5.6 | Claude Haiku 5.5 |
| --- | --- | --- | --- | --- |
| English | 100% | 100% | 100% | 100% |
| Spanish | 99.8% | 99.6% | 99.2% | 98.1% |
| Portuguese (Brazil) | 99.4% | 99.3% | 99.1% | 98.1% |
| Italian | 99.5% | 99.3% | 99.0% | 97.7% |
| French | 99.6% | 99.2% | 99.0% | 97.7% |
| Indonesian | 99.4% | 99.2% | 98.6% | 97.1% |
| German | 99.5% | 99.1% | 98.8% | 97.4% |
| Arabic | 99.6% | 99.2% | 98.7% | 96.6% |
| Chinese (Simplified) | 99.6% | 99.2% | 98.9% | 97.7% |
| Korean | 99.6% | 99.0% | 98.5% | 97.0% |
| Japanese | 99.5% | 99.0% | 98.7% | 97.4% |
| Hindi | 99.4% | 99.2% | 98.8% | 96.6% |
| Bengali | 99.2% | 98.8% | 98.0% | 95.4% |
| Swahili | 99.2% | 98.4% | 97.7% | 94.0% |
| Yoruba | 98.5% | 97.2% | 95.0% | 87.0% |

All scores use [adaptive thinking](thinking.md) at the `max` [effort level](effort.md). Scores exclude questions that safety classifiers blocked or that went unanswered. For each score in the table, at most 1.7 percent of the questions are excluded.

> [!NOTE]
> Use the table to compare languages within a model, not to rank models. Differences of less than about 1 percentage point are within measurement noise.

***

## Set the response language

Claude infers the response language from the conversation, but for production applications you should state the target language explicitly. The most reliable place to do this is the system prompt, which keeps the instruction stable across every turn of a conversation.

**cURL**

```bash
curl https://api.anthropic.com/v1/messages \
  -H "content-type: application/json" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 1024,
    "system": "Always respond in French, regardless of the language the user writes in.",
    "messages": [
      {"role": "user", "content": "How do I reset my password?"}
    ]
  }'
```

**CLI**

```bash
ant messages create \
  --model claude-opus-5-6 \
  --max-tokens 1024 \
  --system "Always respond in French, regardless of the language the user writes in." \
  --message '{role: user, content: "How do I reset my password?"}'
```

**Python**

```python
client = anthropic.Anthropic()

message = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=1024,
    system="Always respond in French, regardless of the language the user writes in.",
    messages=[{"role": "user", "content": "How do I reset my password?"}],
)

print(message.content)
```

**TypeScript**

```typescript
const client = new Anthropic();

const message = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 1024,
  system: "Always respond in French, regardless of the language the user writes in.",
  messages: [{ role: "user", content: "How do I reset my password?" }]
});

console.log(message.content);
```

**C#**

```csharp
AnthropicClient client = new();

var parameters = new MessageCreateParams
{
    Model = Model.ClaudeOpus5_6,
    MaxTokens = 1024,
    System = "Always respond in French, regardless of the language the user writes in.",
    Messages = [new UserMessageParam { Content = "How do I reset my password?" }]
};

var message = await client.Messages.Create(parameters);
Console.WriteLine(message);
```

**Go**

```go
client := anthropic.NewClient()

message, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
	Model:     anthropic.ModelClaudeOpus5_6,
	MaxTokens: 1024,
	System: []anthropic.TextBlockParam{
		{Text: "Always respond in French, regardless of the language the user writes in."},
	},
	Messages: []anthropic.MessageParam{
		anthropic.NewUserMessage(anthropic.NewTextBlock("How do I reset my password?")),
	},
})
if err != nil {
	log.Fatal(err)
}
fmt.Println(message.Content)
```

**Java**

```java
AnthropicClient client = AnthropicOkHttpClient.fromEnv();

MessageCreateParams params = MessageCreateParams.builder()
    .model(Model.CLAUDE_OPUS_5_6)
    .maxTokens(1024)
    .system("Always respond in French, regardless of the language the user writes in.")
    .addUserMessage("How do I reset my password?")
    .build();

Message message = client.messages().create(params);
System.out.println(message.content());
```

**PHP**

```php
$client = new Client();

$message = $client->messages->create(
    maxTokens: 1024,
    messages: [
        ['role' => 'user', 'content' => 'How do I reset my password?']
    ],
    model: Model::CLAUDE_OPUS_5_6,
    system: 'Always respond in French, regardless of the language the user writes in.',
);

echo json_encode($message->content, JSON_PRETTY_PRINT), PHP_EOL;
```

**Ruby**

```ruby
client = Anthropic::Client.new

message = client.messages.create(
  model: Anthropic::Model::CLAUDE_OPUS_5_6,
  max_tokens: 1024,
  system: "Always respond in French, regardless of the language the user writes in.",
  messages: [
    { role: "user", content: "How do I reset my password?" }
  ]
)

puts message.content
```

**Rust**

```rust
let client = Client::from_env()?;

let question = MessageParam::user("How do I reset my password?");
let params = MessageCreateParams::builder()
    .model(Model::ClaudeOpus5_6)
    .max_tokens(1024)
    .messages([question])
    .system("Always respond in French, regardless of the language the user writes in.")
    .build();
let message = client.messages().create(params).await?;

println!("{:#?}", message.content);
```

If your application lets users pick a language at runtime, interpolate that choice into the system prompt rather than relying on Claude to infer it from the user’s message. To translate between two specific languages, name both: `Translate the user's message from German to Korean. Respond with only the translation.`

***

## Best practices

When working with multilingual content:

1. **Provide clear language context:** Although Claude can detect the target language automatically, explicitly stating the input and output languages you want improves reliability. For enhanced fluency, you can prompt Claude to use “idiomatic speech as if it were a native speaker.”
2. **Use native scripts:** Submit text in its native script rather than transliteration for optimal results.
3. **Consider cultural context:** Effective communication often requires cultural and regional awareness beyond pure translation.

Also follow the general guidance in [Prompt engineering overview](prompt-engineering/overview.md) to further improve output quality.

***

## Language support considerations

* Claude processes input and generates output in most world languages that use standard Unicode characters.
* Performance varies by language, with particularly strong capabilities in widely spoken languages.
* Even in languages with fewer digital resources, Claude maintains meaningful capabilities.

## Next steps

- [Prompt engineering overview](prompt-engineering/overview.md): Apply general prompting techniques to improve multilingual output quality.
- [Customer support agent](../about-claude/use-case-guides/customer-support-chat.md): Build a customer support chatbot. One chatbot can serve customers in many languages.
- [Models overview](../models/overview.md): Compare model tiers to balance multilingual quality against cost and latency.
- [Define success criteria and build evaluations](../test-and-evaluate/develop-tests.md): Apply general evaluation methods to measure output quality in each language you support.

## Availability

Multilingual support is available on every model.

### API support

* **[Messages API](working-with-messages.md)**: Always on.
* **[Managed Agents](../managed-agents/overview.md)**: Always on.

#### Claude API, [Claude Platform on AWS](claude-platform-on-aws.md), [Claude Models on Google Cloud (Anthropic managed)](google-cloud/anthropic-managed.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](working-with-messages.md) | Available | [All models](../models/overview.md) |
| [Managed Agents](../managed-agents/overview.md) | Available | All models |

#### [Amazon Bedrock](claude-in-amazon-bedrock.md), [Amazon Bedrock (bedrock-runtime)](claude-on-amazon-bedrock-legacy.md), [Claude Models on Google Cloud (Google managed)](google-cloud/google-managed.md), [Microsoft Foundry](claude-in-microsoft-foundry.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](working-with-messages.md) | Available | All models |
