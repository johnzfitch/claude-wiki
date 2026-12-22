---
title: "Thinking - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/thinking"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-22T06:27:07Z"
tags: ["agents", "api"]
---

# Thinking

Let Claude reason through a problem before it answers, and choose how much of that reasoning you see.

Thinking

The test only fails after midnight UTC, so the date is compared in two time zones…

The bug is in how dates are compared.

Models  
- All models

APIs  
- Messages API
- Managed Agents

Platforms  
- All platforms

ZDR  
- Eligible

HIPAA  
- Eligible

[Availability details](#feature-availability)[Details](#feature-availability)

Usage differs by product

Messages API

On by default`thinking: {"type": "disabled"}` turns it off on models that accept that value. Where it is off by default, set `thinking` to turn it on.

Managed Agents

Always onManaged Agents sets the thinking configuration; the agent definition has no `thinking` field.

/claude-api handle thinking blocks correctly in this project, as this page⁠ describes

Add to my projectAdd

claude.ai/codeWeb



Thinking lets Claude work through a problem before it answers, the way a person uses scratch paper. Claude determines how much thinking each request needs and keeps that work apart from the answer. Tasks with several steps, such as debugging, analysis, and agent work, gain the most from it.

## When to adjust thinking

Adjust thinking when you:

- Want to see how Claude reached an answer
- Get shallow answers to hard questions
- Pay for more reasoning than routine requests need
- Run long agent tasks, and users can’t tell what’s happening

By default, Claude thinks when a request calls for it, and the response leaves out the text of that thinking. Keep the default when you show only answers, and their quality and cost meet your needs. Use [fast mode](build-with-claude-fast-mode.md) when you want the same response written sooner.

## What thinking does

Claude writes a response one token at a time, and a token is a word or part of one. Without thinking, the first words are already the answer. Claude has no room to test an idea or catch a mistake first.

Thinking gives Claude that room. Before it answers, Claude restates the problem, tests approaches, checks results, and drops paths that don’t hold up. Then, it writes the answer from that work. Thinking doesn’t add facts: Claude still works from your prompt, tool results, and its training.

The amount of thinking adapts to the request. With [adaptive thinking](build-with-claude-thinking-adaptive.md), Claude thinks little or not at all about a one-fact question, and at length about a tricky bug. When it uses tools, Claude can also think after each result, which is [interleaved thinking](build-with-claude-thinking-interleaved.md).

The thinking comes back in thinking blocks, ahead of the answer. A block holds a summary or no text, never the raw thinking. It also holds a signature, an encrypted copy of the full thinking that Claude can pick up in a later turn.

## Get a response with thinking

Set `thinking` to `{"type": "adaptive"}` and read the response by block type, because the first block isn’t always the answer. Thinking counts toward `max_tokens`, so leave room for both.

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

LanguagePython

Python



```python
client = anthropic.Anthropic()

prompt = (
    "A $120 jacket is 25% off, and I have a $15 coupon. Sales "
    "tax is 8%. Which should the store apply first for the "
    "lowest total, and what do I pay?"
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

Response



```python
{
  "content": [
    {
      "type": "thinking",
      "thinking": "",
      "signature": "EosnCkYICxIMMb3LzNrMu..."
    },
    {
      "type": "text",
      "text": "**Apply the 25% discount first, then the $15 coupon.** You'll pay **$81.00**. ..."
    }
  ]
}
```

The thinking block has a signature and no text, because the text is hidden by default.

## Show a summary of the thinking

Set `display` to `"summarized"` to fill each thinking block with a readable summary. Use the summary to show users Claude’s reasoning or to debug a prompt. The cost is the same with or without it.

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

LanguagePython

Python



```python
client = anthropic.Anthropic()

prompt = (
    "A $120 jacket is 25% off, and I have a $15 coupon. Sales "
    "tax is 8%. Which should the store apply first for the "
    "lowest total, and what do I pay?"
)

response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=16000,
    thinking={"type": "adaptive", "display": "summarized"},
    messages=[{"role": "user", "content": prompt}],
)

for block in response.content:
    match block.type:
        case "thinking":
            print(f"Thinking: {block.thinking}\n")
        case "text":
            print(f"Answer: {block.text}")
```

To show the summary in a stream, follow [Streaming thinking summaries](build-with-claude-thinking-examples-streaming-thinking-summaries.md). On Claude Opus 5.6 and Claude Sonnet 5.6, it [arrives after the reasoning ends](build-with-claude-thinking-reference-blocks.md#summaries-that-dont-stream). To show a short status line while Claude thinks, use [thinking titles](build-with-claude-thinking-titles.md).

## Tune how much Claude thinks

Adjust [effort](build-with-claude-effort.md) to change how readily and how deeply Claude thinks. Raise it when answers are shallow and lower it when routine requests cost too much or take too long. For one hard or routine turn, [steer thinking from the prompt](build-with-claude-thinking-adaptive.md#steer-thinking-from-the-prompt).

## Continue the conversation

Add the whole response to `messages`, thinking blocks included, so that Claude keeps its earlier reasoning. Send the blocks unchanged, even the empty ones. The blocks are required when you return tool results, under the rules in [Thinking with tool use](build-with-claude-thinking-reference-tool-use.md).

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

Python



```python
client = anthropic.Anthropic()

messages: list[MessageParam] = [
    {
        "role": "user",
        "content": "A $120 jacket is 25% off, and I have a $15 coupon. "
        "Sales tax is 8%. Which should the store apply first for "
        "the lowest total, and what do I pay?",
    }
]

first = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=16000,
    thinking={"type": "adaptive"},
    messages=messages,
)

messages.append({"role": "assistant", "content": first.content})
messages.append({"role": "user", "content": "What if the coupon is $30?"})

second = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=16000,
    thinking={"type": "adaptive"},
    messages=messages,
)

for block in second.content:
    if block.type == "text":
        print(block.text)
```

## Show progress during tool use

Show [progress updates](build-with-claude-thinking-progress-updates.md) as a status line while the reasoning stays hidden. They’re short notes that Claude writes between tool calls, on what it found and what comes next.

## Managed Agents

In Managed Agents, thinking is always on, and an agent has no `thinking` field. Set [effort](build-with-claude-effort.md) on the agent’s model to tune it. A session reports thinking with an `agent.thinking` event, one of the [session events](../Other/managed-agents-events-and-streaming.md). The event has no text.

## Considerations

- **Cost:** You pay for all thinking as output tokens, whether or not you see it. [Thinking pricing](build-with-claude-thinking-pricing.md) shows how to measure and limit it.
- **Cut-off answers:** Long thinking can use all of `max_tokens` before the answer starts. Raise the limit or lower effort.
- **Context:** Earlier thinking blocks stay in the conversation and count as input. [Thinking block clearing](build-with-claude-context-editing.md#thinking-block-clearing) frees that space.
- **Caching:** Changing the thinking type between requests makes cached messages miss. [Thinking context and caching](build-with-claude-thinking-reference-context-and-caching.md) lists what each change invalidates.
- **Edited history:** Changing the system prompt, tools, or earlier messages can make later thinking blocks invalid. [Preserved thinking](build-with-claude-preserved-thinking.md) says which edits are safe.
- **Conflicts:** A forced tool call or a prefill skips thinking or returns an error. [Other request fields](build-with-claude-thinking-reference-configuration.md#other-request-fields), in Thinking configuration, lists how each field behaves.
- **Special cases:** [Extended thinking](build-with-claude-extended-thinking.md), a fixed token budget, is deprecated and belongs to earlier models. A few models let you [turn off thinking](build-with-claude-thinking-turn-off.md), but lower effort is the better first step.

## More on thinking

[Pricing](build-with-claude-thinking-pricing.md)

How thinking tokens are billed, where the response reports them, and how to limit what thinking costs.



[Troubleshooting](build-with-claude-thinking-troubleshooting.md)

Fix empty or missing thinking blocks, cut-off answers, lost cache hits, and errors about thinking blocks.



[FAQ](build-with-claude-thinking-faq.md)

Short answers about what thinking shows, what it costs, and what to store and send back.

## Reference



[Thinking configuration](build-with-claude-thinking-reference-configuration.md)

The `thinking` field, what each model does with each value, display defaults, and the limits that apply with thinking.



[Thinking blocks](build-with-claude-thinking-reference-blocks.md)

The thinking and redacted thinking blocks in a response, their summaries and signatures, how they stream, and how to send them back.



[Thinking with tool use](build-with-claude-thinking-reference-tool-use.md)

How thinking works in a tool loop, with the blocks to send back, changes during a turn, tool choice, and where thinking appears.



[Thinking context and caching](build-with-claude-thinking-reference-context-and-caching.md)

Which earlier thinking blocks each model keeps, how thinking counts against the context window, and what invalidates the prompt cache.

## Examples



[Streaming thinking summaries](build-with-claude-thinking-examples-streaming-thinking-summaries.md)

Show a summary of Claude’s thinking as it arrives, and then the answer.



[Build an agent that thinks across tool calls](build-with-claude-thinking-examples-think-with-tools-across-turns.md)

Build a small inventory agent that reasons between tool calls and keeps its reasoning from one turn to the next.

## Learn more



[Work with thinking blocks](https://platform.claude.com/cookbook/extended-thinking-extended-thinking)

Use adaptive thinking, read and stream Claude’s reasoning, and count the tokens that it takes.



[Use thinking with tools](https://platform.claude.com/cookbook/extended-thinking-extended-thinking-with-tool-use)

Combine adaptive thinking with one or several tool calls, and pass thinking blocks back correctly.

## Related topics



[Effort](build-with-claude-effort.md)

Control how many tokens Claude spends on a response, and trade depth for speed and cost with one model.



[Preserved thinking](build-with-claude-preserved-thinking.md)

The checks that determine whether Claude can use the thinking blocks that you send back from earlier turns.

## Availability

Cloud platform  
Cloud platform: Claude API

Claude API

APIs  
- Messages API
- Managed Agents

Models  
- All models

Amazon Bedrock

API  
- Messages API

Models  
- All models

Amazon Bedrock (bedrock-runtime)

API  
- Messages API

Models  
- All models

Claude Platform on AWS

APIs  
- Messages API
- Managed Agents

Models  
- All models

Claude Models on Google Cloud (Anthropic managed)

APIs  
- Messages API
- Managed Agents

Models  
- All models

Claude Models on Google Cloud (Google managed)

API  
- Messages API

Models  
- All models

Microsoft Foundry

API  
- Messages API

Models  
- All models

### Data handling

[Data handling overview](../Other/manage-claude-api-and-data-retention.md#feature-eligibility)

Endpoints  
- `/v1/messages` with `thinking`

Zero data retention  
EligibleRestrictions apply to [Covered Models](../Other/manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements)

HIPAA  
EligibleThinking titles aren’t HIPAA eligible. A request from a HIPAA-enabled organization that sends the `thinking-display-titles-2026-12-01` beta header returns a 400 error.

For each model’s default and accepted values, see [Thinking configuration](build-with-claude-thinking-reference-configuration.md).

[PreviousMultilingual support](build-with-claude-multilingual-support.md)[NextAdaptive thinking](build-with-claude-thinking-adaptive.md)
