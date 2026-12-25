---
title: "Per-message effort"
source_url: https://platform.claude.com/docs/en/build-with-claude/effort-per-message
description: "Use a system message to change the effort level partway through a conversation and keep the prompt cache."
---

# Per-message effort

A per-message effort change sets a new effort level for later turns of a conversation without changing the request’s top-level value, so the cached prefix still matches.

## Change the effort level

To change the level partway through a conversation:

1. Add a `role: "system"` message to `messages`, with empty `content` and the new [effort](effort.md) level in `output_config.effort`.
2. Send the `mid-conversation-output-config-2026-07-01` [beta header](../../api-reference/beta-headers.md).
3. Leave the top-level value unchanged.

The following example keeps the top-level value at `high` and drops to `low` for a routine follow-up:

**cURL**

```bash
# Effort-only system message: the new level takes effect from the next user turn.
curl https://api.anthropic.com/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: mid-conversation-output-config-2026-07-01" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 4096,
    "output_config": {"effort": "high"},
    "messages": [
      {"role": "user", "content": "Plan a migration from SQLite to PostgreSQL in three short steps."},
      {"role": "assistant", "content": "1. Export the SQLite data. 2. Create the PostgreSQL schema. 3. Import the data and verify row counts."},
      {"role": "system", "content": [], "output_config": {"effort": "low"}},
      {"role": "user", "content": "Summarize the plan in one sentence."}
    ]
  }'
```

**CLI**

```bash
ant beta:messages create \
  --beta mid-conversation-output-config-2026-07-01 <<'YAML'
model: claude-opus-5-6
max_tokens: 4096
output_config:
  effort: high
messages:
  - role: user
    content: Plan a migration from SQLite to PostgreSQL in three short steps.
  - role: assistant
    content: "1. Export the SQLite data. 2. Create the PostgreSQL schema. 3. Import the data and verify row counts."
  # Effort-only system message: the new level takes effect from the next user turn.
  - role: system
    content: []
    output_config:
      effort: low
  - role: user
    content: Summarize the plan in one sentence.
YAML
```

**Python**

```python
client = anthropic.Anthropic()

response = client.beta.messages.create(
    model="claude-opus-5-6",
    max_tokens=4096,
    output_config={"effort": "high"},
    messages=[
        {
            "role": "user",
            "content": "Plan a migration from SQLite to PostgreSQL in three short steps.",
        },
        {
            "role": "assistant",
            "content": "1. Export the SQLite data. 2. Create the PostgreSQL schema. 3. Import the data and verify row counts.",
        },
        # Effort-only system message: the new level takes effect from the next user turn.
        {"role": "system", "content": [], "output_config": {"effort": "low"}},
        {"role": "user", "content": "Summarize the plan in one sentence."},
    ],
    betas=["mid-conversation-output-config-2026-07-01"],
)

for block in response.content:
    if block.type == "text":
        print(block.text)
```

**TypeScript**

```typescript
const client = new Anthropic();

const response = await client.beta.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 4096,
  output_config: { effort: "high" },
  messages: [
    {
      role: "user",
      content: "Plan a migration from SQLite to PostgreSQL in three short steps."
    },
    {
      role: "assistant",
      content:
        "1. Export the SQLite data. 2. Create the PostgreSQL schema. 3. Import the data and verify row counts."
    },
    // Effort-only system message: the new level takes effect from the next user turn.
    { role: "system", content: [], output_config: { effort: "low" } },
    { role: "user", content: "Summarize the plan in one sentence." }
  ],
  betas: ["mid-conversation-output-config-2026-07-01"]
});

for (const block of response.content) {
  if (block.type === "text") {
    console.log(block.text);
  }
}
```

**C#**

```csharp
using Anthropic.Models.Beta;
using Anthropic.Models.Beta.Messages;
// ...

AnthropicClient client = new();

var response = await client.Beta.Messages.Create(new MessageCreateParams
{
    Model = Model.ClaudeOpus5_6,
    MaxTokens = 4096,
    OutputConfig = new() { Effort = Effort.High },
    Messages =
    [
        new BetaUserMessageParam { Content = "Plan a migration from SQLite to PostgreSQL in three short steps." },
        new BetaAssistantMessageParam { Content = "1. Export the SQLite data. 2. Create the PostgreSQL schema. 3. Import the data and verify row counts." },
        // Effort-only system message: the new level takes effect from the next user turn.
        new BetaSystemMessageParam
        {
            Content = new([]),
            OutputConfig = new() { Effort = BetaSystemMessageOutputConfigEffort.Low },
        },
        new BetaUserMessageParam { Content = "Summarize the plan in one sentence." },
    ],
    Betas = [AnthropicBeta.MidConversationOutputConfig2026_07_01],
});

foreach (var block in response.Content)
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

response, err := client.Beta.Messages.New(context.Background(), anthropic.BetaMessageNewParams{
	Model:     anthropic.ModelClaudeOpus5_6,
	MaxTokens: 4096,
	OutputConfig: anthropic.BetaOutputConfigParam{
		Effort: anthropic.BetaOutputConfigEffortHigh,
	},
	Messages: []anthropic.BetaMessageParam{
		anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("Plan a migration from SQLite to PostgreSQL in three short steps.")),
		{OfAssistant: &anthropic.BetaAssistantMessageParam{
			Content: []anthropic.BetaContentBlockParamUnion{anthropic.NewBetaTextBlock("1. Export the SQLite data. 2. Create the PostgreSQL schema. 3. Import the data and verify row counts.")},
		}},
		// Effort-only system message: the new level takes effect from the next user turn.
		anthropic.NewBetaSystemMessage(anthropic.BetaSystemMessageOutputConfigParam{
			Effort: anthropic.BetaSystemMessageOutputConfigEffortLow,
		}),
		anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("Summarize the plan in one sentence.")),
	},
	Betas: []anthropic.AnthropicBeta{anthropic.AnthropicBetaMidConversationOutputConfig2026_07_01},
})
if err != nil {
	log.Fatal(err)
}

for _, block := range response.Content {
	if textBlock, ok := block.AsAny().(anthropic.BetaTextBlock); ok {
		fmt.Println(textBlock.Text)
	}
}
```

**Java**

```java
import com.anthropic.models.beta.AnthropicBeta;
import com.anthropic.models.beta.messages.BetaMessage;
import com.anthropic.models.beta.messages.BetaOutputConfig;
import com.anthropic.models.beta.messages.BetaSystemMessageOutputConfig;
import com.anthropic.models.beta.messages.BetaSystemMessageParam;
import com.anthropic.models.beta.messages.MessageCreateParams;
// ...

void main() {
    AnthropicClient client = AnthropicOkHttpClient.fromEnv();

    MessageCreateParams params = MessageCreateParams.builder()
        .model(Model.CLAUDE_OPUS_5_6)
        .maxTokens(4096L)
        .addBeta(AnthropicBeta.MID_CONVERSATION_OUTPUT_CONFIG_2026_07_01)
        .outputConfig(BetaOutputConfig.builder()
            .effort(BetaOutputConfig.Effort.HIGH)
            .build())
        .addUserMessage("Plan a migration from SQLite to PostgreSQL in three short steps.")
        .addAssistantMessage("1. Export the SQLite data. 2. Create the PostgreSQL schema. 3. Import the data and verify row counts.")
        // Effort-only system message: the new level takes effect from the next user turn.
        .addMessage(BetaSystemMessageParam.builder()
            .contentOfBlocks(List.of())
            .outputConfig(BetaSystemMessageOutputConfig.builder()
                .effort(BetaSystemMessageOutputConfig.Effort.LOW)
                .build())
            .build())
        .addUserMessage("Summarize the plan in one sentence.")
        .build();

    BetaMessage response = client.beta().messages().create(params);
    response.content().stream()
        .flatMap(block -> block.text().stream())
        .forEach(textBlock -> IO.println(textBlock.text()));
}
```

**PHP**

```php
use Anthropic\Beta\AnthropicBeta;
use Anthropic\Beta\Messages\BetaMessageParam;
use Anthropic\Beta\Messages\BetaOutputConfig;
use Anthropic\Beta\Messages\BetaSystemMessageOutputConfig;
use Anthropic\Beta\Messages\BetaTextBlock;
// ...

$client = new Client();

$response = $client->beta->messages->create(
    model: Model::CLAUDE_OPUS_5_6,
    maxTokens: 4096,
    outputConfig: BetaOutputConfig::with(effort: 'high'),
    messages: [
        BetaMessageParam::with(role: 'user', content: 'Plan a migration from SQLite to PostgreSQL in three short steps.'),
        BetaMessageParam::with(role: 'assistant', content: '1. Export the SQLite data. 2. Create the PostgreSQL schema. 3. Import the data and verify row counts.'),
        // Effort-only system message: the new level takes effect from the next user turn.
        BetaMessageParam::with(
            role: 'system',
            content: [],
            outputConfig: BetaSystemMessageOutputConfig::with(effort: 'low'),
        ),
        BetaMessageParam::with(role: 'user', content: 'Summarize the plan in one sentence.'),
    ],
    betas: [AnthropicBeta::MID_CONVERSATION_OUTPUT_CONFIG_2026_07_01],
);

foreach ($response->content as $block) {
    if ($block instanceof BetaTextBlock) {
        echo $block->text, PHP_EOL;
    }
}
```

**Ruby**

```ruby
client = Anthropic::Client.new

response = client.beta.messages.create(
  model: Anthropic::Model::CLAUDE_OPUS_5_6,
  max_tokens: 4096,
  output_config: { effort: :high },
  messages: [
    { role: "user", content: "Plan a migration from SQLite to PostgreSQL in three short steps." },
    { role: "assistant", content: "1. Export the SQLite data. 2. Create the PostgreSQL schema. 3. Import the data and verify row counts." },
    # Effort-only system message: the new level takes effect from the next user turn.
    { role: "system", content: [], output_config: { effort: :low } },
    { role: "user", content: "Summarize the plan in one sentence." }
  ],
  betas: [Anthropic::AnthropicBeta::MID_CONVERSATION_OUTPUT_CONFIG_2026_07_01]
)

response.content.each do |block|
  case block
  when Anthropic::Beta::BetaTextBlock
    puts block.text
  end
end
```

**Rust**

```rust
use anthropic::{
    Client,
    types::{
        beta::{
            AnthropicBeta,
            messages::{
                BetaEffortLevel, BetaMessageParam, BetaOutputConfig, BetaSystemMessageOutputConfig,
                BetaSystemMessageParam, BetaSystemMessageParamContent, MessageCreateParams,
            },
        },
        messages::Model,
    },
};

#[tokio::main]
async fn main() -> anthropic::Result<()> {
    let client = Client::from_env()?;

    let low_effort = BetaSystemMessageOutputConfig::new().effort(BetaEffortLevel::Low);
    let messages = [
        BetaMessageParam::user("Plan a migration from SQLite to PostgreSQL in three short steps."),
        BetaMessageParam::assistant(
            "1. Export the SQLite data. 2. Create the PostgreSQL schema. \
             3. Import the data and verify row counts.",
        ),
        // Effort-only system message: the new level takes effect from the next user turn.
        BetaSystemMessageParam::new(BetaSystemMessageParamContent::Blocks(vec![]))
            .output_config(low_effort)
            .into(),
        BetaMessageParam::user("Summarize the plan in one sentence."),
    ];
    let params = MessageCreateParams::builder()
        .model(Model::ClaudeOpus5_6)
        .max_tokens(4096)
        .messages(messages)
        .output_config(BetaOutputConfig::new().effort(BetaEffortLevel::High))
        .add_beta(AnthropicBeta::MidConversationOutputConfig2026_07_01)
        .build();
    let response = client.beta().messages().create(params).await?;
    println!("{}", response.text());
    Ok(())
}
```

With the Amazon Bedrock InvokeModel API, send the beta in the `anthropic_beta` array of the request body instead of the header. [Availability](#availability) lists that API’s supported models under Amazon Bedrock (`bedrock-runtime`).

### Where to put the message

Put the `system` message after everything you’ve already sent, and keep it in place on later requests. On models with [preserved thinking](preserved-thinking.md), inserting it earlier, moving it, or removing it invalidates the thinking blocks after it. For how the API handles those blocks, see [Set `prefix_mismatch_behavior`](preserved-thinking/prefix-checks.md#set-prefix_mismatch_behavior).

If the message sits next to a `system` message that has content, both must follow the [placement rules for mid-conversation system messages](mid-conversation-system-messages.md#limitations).

### When the new level starts

The new level starts at a `user` turn with new input and stays in effect until a later message changes it. A turn that holds only `tool_result` blocks doesn’t count as new input.

The `system` message’s position determines the starting turn:

* **Directly after a `user` turn with new input:** Claude’s reply to that turn uses the new level.
* **Anywhere else, such as after an `assistant` turn:** The level starts at the next `user` turn with new input.

## Errors

A per-message effort change can return a 400 error for the following reasons:

* **The beta header is missing.** The error is `messages.N.output_config: Extra inputs are not permitted`, where `N` is the index of the `system` message in `messages`.

* **The model doesn’t [support per-message effort](#availability).** Models without it, such as Claude Fable 5, return `output_config.effort requires a model that supports per-turn effort; this model does not`. On Amazon Bedrock, those models and Claude Opus 5 return `Extra inputs are not permitted` instead.

* **[Thinking is off](thinking/turn-off.md).** The error says that [effort cannot change when thinking is disabled](thinking/turn-off/troubleshooting.md#effort-changed-during-the-conversation). To vary effort, omit the `thinking` (csharp, go: `Thinking`) field or send `thinking: {"type": "adaptive"}`. The error applies to the following models:

  * Claude Opus 5 and Claude Haiku 5.5, with `thinking: {"type": "disabled"}`
  * Claude Sonnet 5.5, with `thinking: {"type": "between_tools"}`

## Per-message or top-level effort

Prefer per-message effort over [changing the top-level value](effort.md#top-level-effort-on-the-next-request) between requests. A per-message change leaves everything before it unchanged, so the cached prefix still matches. A top-level change can invalidate all or part of the cache. On Claude Fable 5.1, a top-level change also steers the model less reliably. The model’s earlier replies were written at the previous level, and the model tends to stay consistent with them.

## Availability

Per-message effort is in beta on select models.

### API support

* **[Managed Agents](../managed-agents/overview.md)**: Not available. Instead, set effort for a session by overriding the agent’s model settings.

#### Claude API, [Claude Models on Google Cloud (Anthropic managed)](google-cloud/anthropic-managed.md), [Claude Models on Google Cloud (Google managed)](google-cloud/google-managed.md), [Microsoft Foundry (hosted on Anthropic)](claude-in-microsoft-foundry.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](working-with-messages.md) | Beta | [Claude Fable 5.2](../models/fable-5-2/overview.md), [Claude Mythos 5.2](../models/mythos-5-2/overview.md), [Claude Fable 5.1](../models/fable-5-1/overview.md), [Claude Mythos 5.1](../models/mythos-5-1/overview.md), [Claude Opus 5.6](../models/opus-5-6/overview.md), [Claude Opus 5.5](../models/opus-5-5/overview.md), [Claude Opus 5](../models/opus-5/overview.md), [Claude Sonnet 5.6](../models/sonnet-5-6/overview.md), [Claude Sonnet 5.5](../models/sonnet-5-5/overview.md), [Claude Haiku 5.5](../models/haiku-5-5/overview.md) |

#### [Amazon Bedrock](claude-in-amazon-bedrock.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](working-with-messages.md) | Beta | Claude Fable 5.1, Claude Mythos 5.1, Claude Opus 5.5 |

#### [Amazon Bedrock (bedrock-runtime)](claude-on-amazon-bedrock-legacy.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](working-with-messages.md) | Beta<sup>1</sup> | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Opus 5.6, Claude Opus 5.5, Claude Sonnet 5.6 |

1. Send the beta value in the `anthropic_beta` array of the request body.

#### [Claude Platform on AWS](claude-platform-on-aws.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](working-with-messages.md) | Beta | Claude Fable 5.2, Claude Fable 5.1, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Haiku 5.5 |

#### [Microsoft Foundry (hosted on Azure)](claude-in-microsoft-foundry.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](working-with-messages.md) | Beta | Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Haiku 5.5 |

### Required beta headers

[Beta headers overview](../../api-reference/beta-headers.md)

Beta headers allow you to access experimental features and new model capabilities before they become part of the standard API.

* `mid-conversation-output-config-2026-07-01`
