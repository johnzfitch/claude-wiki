---
title: "Prefix checks on thinking blocks"
source_url: https://platform.claude.com/docs/en/build-with-claude/preserved-thinking/prefix-checks
description: "What the prefix check compares, which models run it, what happens when a request fails it, and how to handle the 400 error and the case with no error."
updated: 2026-12-14
---

# Prefix checks on thinking blocks

Each request that sends thinking blocks back to a [model with preserved thinking](#what-each-model-does-when-the-prefix-check-fails) gets a prefix check. A prefix check fails if `system`, `tools`, or an earlier message changed after Claude produced a block. It also fails if a thinking block between others was left out or moved.

Failing the prefix check might or might not result in a 400 error, [depending on the model](#what-each-model-does-when-the-prefix-check-fails). The defensive approach is to [handle both cases](#handle-both-cases).

## Who the prefix check affects

You have nothing to change if one of these is true:

* Claude Code, claude.ai, or Claude Managed Agents manages your conversation history.
* The Claude Agent SDK manages the history, and the system prompt you give the SDK stays the same.
* Your code follows [the three habits of an append-only integration](#what-must-stay-the-same-and-why), and nothing rewrites its requests on the way. With the MCP connector, your code must also [pin each server’s tool list](../../agents-and-tools/mcp-connector.md#pin-an-mcp-servers-tool-list-beta).
* You call no [model with preserved thinking](#what-each-model-does-when-the-prefix-check-fails).

If your requests pass through a library, proxy, or gateway, [compare what it sends with what you sent](fix-bound-to-a-different-conversation.md#you-have-no-error-or-one-that-doesnt-say-what-changed). If you run one, see [Libraries, proxies, and gateways](change-tools-or-instructions.md#libraries-proxies-and-gateways) for what to pass through.

## What must stay the same, and why

Make your integration append-only. Three habits do it:

1. Send each assistant turn back exactly as the API returned it, including thinking blocks whose text is empty.
2. Build `system` and `tools` once for each conversation, and send that copy every time.
3. Put every update in a new message at the end, and leave it there.

Each thinking block’s reasoning is about exactly what came before it: `system`, `tools`, and every earlier message. That content is the block’s *prefix*, and it’s what the [prefix check](#how-the-prefix-check-works) compares.

The prefix check is similar to prompt caching, except that a change makes the thinking after it invalid instead of only missing the cache.

Take an app that puts today’s date in its system prompt. At midnight the date changes, and so does the prefix of the thinking already in the conversation. That thinking becomes invalid, and the next request can fail. An append-only app keeps the system prompt as it was, and states the new date in [a message at the end](change-tools-or-instructions.md#update-the-date-files-or-other-context).

*[Image: An update at the end keeps all thinking valid; a change to turn 2, or to system, invalidates the thinking after it]*

* Three versions of the conversation
  * Add an update at the end
    * Add an update at the end
      * system
        * tools
      * message 1
        * thinking 1, valid
      * message 2
        * thinking 2, valid
      * message 3
        * thinking 3, valid
      * message 4, added
        * thinking 4, valid
  * Change turn 2’s message
    * Change turn 2’s message
      * system
        * tools
      * message 1
        * thinking 1, valid
      * message 2, changed
        * thinking 2, invalid
      * message 3
        * thinking 3, invalid
      * message 4
        * thinking 4, valid
  * Change system or tools
    * Change system or tools
      * system
        * tools
      * message 1
        * thinking 1, invalid
      * message 2
        * thinking 2, invalid
      * message 3
        * thinking 3, invalid
      * message 4
        * thinking 4, valid
* Key
  * your message
  * thinking, valid
  * changed or added
  * thinking, invalid

A change makes only the thinking that already follows it invalid. The thinking before it and the thinking Claude produces afterward stay valid.

## If your code changes the system prompt, tools, or history

| If your code… | What to do |
| --- | --- |
| Rebuilds the system prompt with the date, a mode, or instruction files | Stop changing `system`. [Append your own instructions as a system message](change-tools-or-instructions.md#change-instructions), a `role: "system"` entry in `messages`, and [state new values in the newest turn](change-tools-or-instructions.md#update-the-date-files-or-other-context). For text that other people can edit, see [Text that other people can edit](change-tools-or-instructions.md#text-that-other-people-can-edit) instead. |
| Adds, removes, or rewords a tool, or gains tools when an MCP server connects | Stop changing `tools`, and [add or remove tools in a system message](change-tools-or-instructions.md#add-remove-or-turn-off-tools). |
| Trims, collapses, or summarizes older turns, and keeps the latest ones unchanged | [Let the API write the summary, or remove the kept turns’ thinking](change-tools-or-instructions.md#trim-or-summarize-older-turns). |

Other causes, such as skipping thinking blocks whose text is empty or rebuilding a saved conversation, have fixes of their own: see [Change tools or instructions without failing the prefix check](change-tools-or-instructions.md). To find yours, [have an agent check your code](../preserved-thinking.md#have-an-agent-check-your-code).

## What each model does when the prefix check fails

The following models have preserved thinking. They run the prefix check on the Claude API and [some cloud platforms](../preserved-thinking.md#availability). Unless you [choose a behavior](#set-prefix_mismatch_behavior) with `prefix_mismatch_behavior` (java, php: `prefixMismatchBehavior`; csharp, go: `PrefixMismatchBehavior`), the result of a failed check depends on the model you send the request to:

| Model with preserved thinking | Result |
| --- | --- |
| Claude Fable 5.2 | 400 error |
| Claude Mythos 5.2 | 400 error |
| Claude Mythos 5.1 | 400 error |
| Claude Opus 5.6 | 400 error |
| Claude Sonnet 5.6 | 400 error |
| Claude Fable 5.1 | [Possible 400 error](#models-with-a-possible-400-error) |
| Claude Opus 5.5 | [Possible 400 error](#models-with-a-possible-400-error) |
| Claude Sonnet 5.5 | [Possible 400 error](#models-with-a-possible-400-error) |
| Claude Haiku 5.5 | [Possible 400 error](#models-with-a-possible-400-error) |

The Message Batches API is an exception. [Batch items](fix-bound-to-a-different-conversation.md#batches-and-token-counting) that leave `prefix_mismatch_behavior` (java, php: `prefixMismatchBehavior`; csharp, go: `PrefixMismatchBehavior`) unset get no error, and the API can drop the failing blocks.

> [!TIP]
> Code that follows [the three habits of an append-only integration](#what-must-stay-the-same-and-why) doesn’t cause prefix check failures.

### Models with a possible 400 error

On a model marked “Possible 400 error,” there are two cases for a request that fails the prefix check:

* **A 400 error:** The API rejects the request.
* **No error:** The failing blocks reach the model like any other input, and you’re billed for them. Claude works from reasoning about content that has since changed.

You can [check which case a request gets](#check-which-case-you-get), but write your code to [handle both cases](#handle-both-cases).

On two platforms, the 400 error on these models depends on when your account or project first used any Claude model there:

* **Amazon Bedrock:** The error applies to AWS accounts that first used Claude on Bedrock on or after August 31, 2026.
* **Claude Models on Google Cloud (Google managed):** The error applies to Google Cloud projects that first used Claude there on or after August 31, 2026.

Accounts and projects that first used Claude on those platforms before that date can get either case.

## Handle both cases

For one result on every request, make your integration append-only or set `prefix_mismatch_behavior`. Otherwise, your code must handle both behaviors.

* **Append-only:** with [the three habits](#what-must-stay-the-same-and-why), your code doesn’t make a request fail the prefix check.
* **The setting:** with `"error"` on every request, each failure is a 400 error, and you [catch it in code](fix-bound-to-a-different-conversation.md#handle-the-error-in-code).
* **Both behaviors:** if you leave the setting unset, catch the 400 error, and [watch for failing thinking that reached Claude](#watch-production-traffic).

After a 400 error, send `"drop_block"` on that conversation’s later requests to recover. It has a cost: see [What dropping thinking costs](fix-bound-to-a-different-conversation.md#what-dropping-thinking-costs). Don’t send it on all your conversations to hide errors.

## Technical details

### How the prefix check works

The models with preserved thinking record a fingerprint of each thinking block’s prefix in its `signature`. The API reference calls the prefix check the conversation check, and the 400 error says that a failing block `is bound to a different conversation`.

### Which models run the prefix check

The prefix check runs on the Claude API and on [some cloud platforms](../preserved-thinking.md#availability). It checks thinking blocks that a [model with preserved thinking](#what-each-model-does-when-the-prefix-check-fails) produced, on requests to one of those models. On the Claude API, other models, such as Claude Opus 5, don’t run it, and it doesn’t cover their blocks.

### What counts as a change

* **Each block is checked against its own record.** The API compares what’s before a block in this request with what its signature recorded when Claude produced it. Your last request plays no part. The prefix check looks only at content, not at sessions, IDs, or users. The same content in a new request or a fork passes it.
* **The prefix check compares what you sent, not what Claude read.** [Compaction at a token threshold](../compaction-threshold.md) and context editing change only what Claude reads, so they never count. After a threshold compaction block, the API compares only the messages from that block on, plus `system` and `tools`. With [async tools](../../agents-and-tools/tool-use/async-tools-with-other-features.md#preserved-thinking), it also compares each tool call that was still running at that block and the call’s last result before it. On-demand compaction has its own conditions: see [Conditions for kept thinking to stay valid](../compaction-thinking-blocks.md#conditions-for-kept-thinking-to-stay-valid). For a file sent by URL and, on the Claude API, [an MCP tool list](../../agents-and-tools/mcp-connector.md#pin-an-mcp-servers-tool-list-beta), the API compares what it fetched instead.
* **The thinking you send must be an unbroken run.** Thinking blocks aren’t compared as content. But each one you send, apart from the first, must have the same previous thinking block as when Claude produced it. So you can [leave out the oldest, the newest, or all of them](change-tools-or-instructions.md#leave-out-thinking), but not one in between.

A change can be as small as one word of a tool description. Changing, inserting, moving, or deleting an earlier message counts, whatever its role. So does changing text before a thinking block in its own message.

### What doesn’t count

| This doesn’t count | Because |
| --- | --- |
| `model`, `effort`, `max_tokens`, `tool_choice`, `metadata`, `thinking.display`, and other parameters | Only `system`, `tools`, and messages are compared |
| JSON formatting or key order | The API compares parsed JSON, not its text |
| `cache_control` markers | They say where to cache, and aren’t content that Claude reads |
| A tool with `defer_loading: true` that nothing has referred to | It isn’t in Claude’s context until something refers to it |

### Set `prefix_mismatch_behavior`

The [beta header](../../../api-reference/beta-headers.md#beta-features-on-other-platforms) `thinking-binding-controls-2026-08-01` adds the setting `thinking.block_binding.prefix_mismatch_behavior` and the response’s `input_transformations` array.

| Value | If a block fails the prefix check |
| --- | --- |
| `"error"` | The API rejects the request with a 400 error that names the first invalid block |
| `"drop_block"` | The API drops the invalid blocks, and the request succeeds. You aren’t billed for those blocks, but [dropping them can cost more](fix-bound-to-a-different-conversation.md#what-dropping-thinking-costs) |
| Not set or `null` | [Depends on the model](#what-each-model-does-when-the-prefix-check-fails) |

Blocks that fail the prefix check stay invalid on every later request that sends them, while the change is in place. The setting acts on the one request that carries it. With thinking off (`"disabled"` or `"between_tools"`), sending it is a 400 error on every model.

The following request sets `prefix_mismatch_behavior` to `"drop_block"`. On a first turn there’s no thinking to send back, so `input_transformations` comes back empty:

**cURL**

```bash
curl https://api.anthropic.com/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: thinking-binding-controls-2026-08-01" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 16000,
    "thinking": {
      "type": "adaptive",
      "block_binding": {
        "prefix_mismatch_behavior": "drop_block"
      }
    },
    "messages": [
      {
        "role": "user",
        "content": "What is the greatest common divisor of 1071 and 462?"
      }
    ]
  }'
```

**CLI**

```bash
ant beta:messages create --beta thinking-binding-controls-2026-08-01 <<'YAML'
model: claude-opus-5-6
max_tokens: 16000
thinking:
  type: adaptive
  block_binding:
    prefix_mismatch_behavior: drop_block
messages:
  - role: user
    content: What is the greatest common divisor of 1071 and 462?
YAML
```

**Python**

```python
client = anthropic.Anthropic()

response = client.beta.messages.create(
    model="claude-opus-5-6",
    max_tokens=16000,
    thinking={
        "type": "adaptive",
        "block_binding": {"prefix_mismatch_behavior": "drop_block"},
    },
    messages=[
        {
            "role": "user",
            "content": "What is the greatest common divisor of 1071 and 462?",
        }
    ],
    betas=["thinking-binding-controls-2026-08-01"],
)

for block in response.content:
    if block.type == "text":
        print(block.text)

print(f"Input transformations: {len(response.input_transformations or [])}")
```

**TypeScript**

```typescript
const client = new Anthropic();

const response = await client.beta.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 16000,
  thinking: {
    type: "adaptive",
    block_binding: { prefix_mismatch_behavior: "drop_block" }
  },
  messages: [
    { role: "user", content: "What is the greatest common divisor of 1071 and 462?" }
  ],
  betas: ["thinking-binding-controls-2026-08-01"]
});

for (const block of response.content) {
  if (block.type === "text") {
    console.log(block.text);
  }
}
console.log(`Input transformations: ${response.input_transformations?.length ?? 0}`);
```

**C#**

```csharp
using Anthropic.Models.Beta;
using Anthropic.Models.Beta.Messages;
using Model = Anthropic.Models.Messages.Model;

AnthropicClient client = new();

var response = await client.Beta.Messages.Create(
    new()
    {
        Model = Model.ClaudeOpus5_6,
        MaxTokens = 16000,
        Thinking = new BetaThinkingConfigAdaptive
        {
            BlockBinding = new()
            {
                PrefixMismatchBehavior = BetaThinkingPrefixMismatchBehavior.DropBlock,
            },
        },
        Messages =
        [
            new BetaUserMessageParam
            {
                Content = "What is the greatest common divisor of 1071 and 462?",
            },
        ],
        Betas = [AnthropicBeta.ThinkingBindingControls2026_08_01],
    }
);

foreach (var block in response.Content)
{
    if (block.TryPickText(out var textBlock))
    {
        Console.WriteLine(textBlock.Text);
    }
}

Console.WriteLine($"Input transformations: {response.InputTransformations?.Count ?? 0}");
```

**Go**

```go
client := anthropic.NewClient()

response, err := client.Beta.Messages.New(context.TODO(), anthropic.BetaMessageNewParams{
	Model:     anthropic.ModelClaudeOpus5_6,
	MaxTokens: 16000,
	Thinking: anthropic.BetaThinkingConfigParamUnion{
		OfAdaptive: &anthropic.BetaThinkingConfigAdaptiveParam{
			BlockBinding: anthropic.BetaThinkingBlockBindingParam{
				PrefixMismatchBehavior: anthropic.BetaThinkingPrefixMismatchBehaviorDropBlock,
			},
		},
	},
	Messages: []anthropic.BetaMessageParam{
		anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("What is the greatest common divisor of 1071 and 462?")),
	},
	Betas: []anthropic.AnthropicBeta{anthropic.AnthropicBetaThinkingBindingControls2026_08_01},
})
if err != nil {
	log.Fatal(err)
}

for _, block := range response.Content {
	if textBlock, ok := block.AsAny().(anthropic.BetaTextBlock); ok {
		fmt.Println(textBlock.Text)
	}
}
fmt.Printf("Input transformations: %d\n", len(response.InputTransformations))
```

**Java**

```java
import com.anthropic.models.beta.AnthropicBeta;
import com.anthropic.models.beta.messages.BetaMessage;
import com.anthropic.models.beta.messages.BetaThinkingBlockBinding;
import com.anthropic.models.beta.messages.BetaThinkingConfigAdaptive;
import com.anthropic.models.beta.messages.BetaThinkingPrefixMismatchBehavior;
import com.anthropic.models.beta.messages.MessageCreateParams;
import com.anthropic.models.messages.Model;

void main() {
    AnthropicClient client = AnthropicOkHttpClient.fromEnv();

    MessageCreateParams params = MessageCreateParams.builder()
        .model(Model.CLAUDE_OPUS_5_6)
        .maxTokens(16000L)
        .addBeta(AnthropicBeta.THINKING_BINDING_CONTROLS_2026_08_01)
        .thinking(BetaThinkingConfigAdaptive.builder()
            .blockBinding(BetaThinkingBlockBinding.builder()
                .prefixMismatchBehavior(BetaThinkingPrefixMismatchBehavior.DROP_BLOCK)
                .build())
            .build())
        .addUserMessage("What is the greatest common divisor of 1071 and 462?")
        .build();

    BetaMessage response = client.beta().messages().create(params);

    response.content().stream()
        .flatMap(block -> block.text().stream())
        .forEach(textBlock -> IO.println(textBlock.text()));
    IO.println("Input transformations: "
        + response.inputTransformations().map(List::size).orElse(0));
}
```

**PHP**

```php
use Anthropic\Beta\AnthropicBeta;
use Anthropic\Beta\Messages\BetaTextBlock;
use Anthropic\Beta\Messages\BetaThinkingBlockBinding;
use Anthropic\Beta\Messages\BetaThinkingConfigAdaptive;
use Anthropic\Beta\Messages\BetaThinkingPrefixMismatchBehavior;
use Anthropic\Client;
use Anthropic\Messages\Model;

$client = new Client();

$response = $client->beta->messages->create(
    model: Model::CLAUDE_OPUS_5_6,
    maxTokens: 16000,
    thinking: BetaThinkingConfigAdaptive::with(
        blockBinding: BetaThinkingBlockBinding::with(
            prefixMismatchBehavior: BetaThinkingPrefixMismatchBehavior::DROP_BLOCK,
        ),
    ),
    messages: [
        ['role' => 'user', 'content' => 'What is the greatest common divisor of 1071 and 462?'],
    ],
    betas: [AnthropicBeta::THINKING_BINDING_CONTROLS_2026_08_01],
);

foreach ($response->content as $block) {
    if ($block instanceof BetaTextBlock) {
        echo $block->text, PHP_EOL;
    }
}

echo 'Input transformations: ', count($response->inputTransformations ?? []), PHP_EOL;
```

**Ruby**

```ruby
client = Anthropic::Client.new

response = client.beta.messages.create(
  model: Anthropic::Model::CLAUDE_OPUS_5_6,
  max_tokens: 16_000,
  thinking: {
    type: "adaptive",
    block_binding: { prefix_mismatch_behavior: "drop_block" }
  },
  messages: [
    { role: "user", content: "What is the greatest common divisor of 1071 and 462?" }
  ],
  betas: [Anthropic::AnthropicBeta::THINKING_BINDING_CONTROLS_2026_08_01]
)

response.content.each do |block|
  puts block.text if block.is_a?(Anthropic::Beta::BetaTextBlock)
end

puts "Input transformations: #{response.input_transformations&.length || 0}"
```

**Rust**

```rust
use anthropic::{
    Client,
    types::{
        beta::{
            AnthropicBeta,
            messages::{
                BetaMessageParam, BetaThinkingBlockBinding, BetaThinkingConfigAdaptive,
                BetaThinkingPrefixMismatchBehavior, MessageCreateParams,
            },
        },
        messages::Model,
    },
};

#[tokio::main]
async fn main() -> anthropic::Result<()> {
    let client = Client::from_env()?;

    let binding = BetaThinkingBlockBinding::new()
        .prefix_mismatch_behavior(BetaThinkingPrefixMismatchBehavior::DropBlock);
    let question = BetaMessageParam::user("What is the greatest common divisor of 1071 and 462?");
    let params = MessageCreateParams::builder()
        .model(Model::ClaudeOpus5_6)
        .max_tokens(16_000)
        .messages([question])
        .thinking(BetaThinkingConfigAdaptive::new().block_binding(binding))
        .add_beta(AnthropicBeta::ThinkingBindingControls2026_08_01)
        .build();
    let response = client.beta().messages().create(params).await?;
    println!("{}", response.text());

    let transformations = response.input_transformations.unwrap_or_default();
    println!("Input transformations: {}", transformations.len());
    Ok(())
}
```

### Watch production traffic

With `prefix_mismatch_behavior` unset, a request that fails the prefix check might get no error on [some models](#what-each-model-does-when-the-prefix-check-fails). The thinking blocks that failed it then reach the model. To find those blocks in production traffic, send the `thinking-binding-controls-2026-08-01` beta header, leave the setting unset, and log each response’s `input_transformations` array. The header adds that array and doesn’t change what the model receives.

Each of those blocks gets its own `thinking_mismatch_allowed` entry in that array. One entry looks like this:

```json
{
  "input_transformations": [
    {
      "type": "thinking_mismatch_allowed",
      "path": "messages.1.content.0",
      "reason": "prefix_binding_mismatch"
    }
  ]
}
```

To find the change, see [Find what your code changed](fix-bound-to-a-different-conversation.md#find-what-your-code-changed).

### Check which case you get

On [some models](#what-each-model-does-when-the-prefix-check-fails), a request that fails the prefix check might get the 400 error or no error. This test shows which one a request gets:

1. Take a conversation that holds a thinking block from one of those models. Change or add the system prompt (`system`). The block then fails the prefix check, because the system prompt changed after Claude produced the block.
2. Send it to the same model with the `thinking-binding-controls-2026-08-01` beta header, and leave `prefix_mismatch_behavior` unset.

The response is one of these:

* **A [400 error](fix-bound-to-a-different-conversation.md#error-the-block-is-bound-to-a-different-conversation) that says `bound to a different conversation`:** The request got the 400 error.
* **A 200 response whose `input_transformations` array has `thinking_mismatch_allowed` entries:** The request got no error. Each entry names a thinking block that failed the prefix check and reached Claude.
* **A 200 response whose `input_transformations` array is empty:** No block failed the prefix check, so the test shows nothing. Check that the conversation holds a thinking block from that model.

The result describes that one request and promises nothing about later ones, so write your code to [handle both cases](#handle-both-cases).

## Next steps

- [Change tools or instructions without failing the prefix check](change-tools-or-instructions.md): What to send instead of each change your code makes to a conversation.
- [Fix a thinking block bound to a different conversation](fix-bound-to-a-different-conversation.md): Recover a failing conversation, find what your code changes, and test that it’s gone.
- [Preserved thinking](../preserved-thinking.md): What preserved thinking is, what a thinking block is tied to, and switching models or accounts.

## Availability

- **Platforms:** Claude API, Amazon Bedrock, Amazon Bedrock (bedrock-runtime), Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed), Claude Models on Google Cloud (Google managed), Microsoft Foundry
- **Models:** `claude-fable-5-2`, `claude-mythos-5-2`, `claude-fable-5-1`, `claude-mythos-5-1`, `claude-opus-5-6`, `claude-opus-5-5`, `claude-sonnet-5-6`, `claude-sonnet-5-5`, `claude-haiku-5-5`
