---
title: "Extended thinking - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/extended-thinking"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-22T06:26:58Z"
tags: ["api"]
---

2.  [Thinking](build-with-claude-thinking.md)

# Extended thinking

A deprecated setting for earlier models. Set a fixed thinking budget with budget_tokens where adaptive thinking isn’t available.

"budget_tokens": 10000

Thinking6,200 used

Feature of  
- [Thinking](build-with-claude-thinking.md)

Status  
Legacy

Models  
- [Some models](#feature-availability)

APIs  
- Messages API
- Managed Agents

Platforms  
- All platforms

[Availability details](#feature-availability)[Details](#feature-availability)



Extended thinking is a legacy feature

Extended thinking (`thinking.type: "enabled"` with `budget_tokens`) is deprecated. Claude 4.7 and later models do not support it and reject requests that use it, returning a 400 error.

Recommended alternative

[Adaptive thinking](build-with-claude-thinking-adaptive.md)Thinking mode in which Claude decides, for each request, whether to think and how much.

Migration guide[Migration guide](build-with-claude-extended-thinking-migration.md)

Extended thinking is a special case of thinking for earlier models, where you set a token budget on each request. Claude thinks against that budget before it starts its answer. You need it only to get thinking from a model that lacks adaptive thinking.

## When to use extended thinking

Use extended thinking when you:

- Need thinking from a model that rejects adaptive thinking
- Maintain code that sets a thinking budget, until you can migrate it

Use [adaptive thinking](build-with-claude-thinking-adaptive.md) for everything else, including any model that accepts both. Adjust [effort](build-with-claude-effort.md) when you want control over depth and cost on those models.

Setting a thinking budget is available only on the Messages API. With Managed Agents, set [effort](build-with-claude-effort.md) on the agent’s model.

## What extended thinking does

With extended thinking, Claude thinks at the start of each assistant turn, whether or not the request is hard. The budget is a target and not a cap: Claude can stop well short of it, and only `max_tokens` is a hard limit. Thinking blocks, summaries, signatures, and billing work as they do for all [thinking](build-with-claude-thinking.md).

## Set a thinking budget

Set `thinking` to `{"type": "enabled"}` with `budget_tokens`. The budget must be at least 1,024 tokens and less than `max_tokens`, so that the answer has room.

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
    model="claude-haiku-4-5",
    max_tokens=16000,
    thinking={"type": "enabled", "budget_tokens": 10000},
    messages=[{"role": "user", "content": prompt}],
)

for block in response.content:
    match block.type:
        case "thinking":
            print(f"Thinking: {block.thinking}\n")
        case "text":
            print(f"Answer: {block.text}")
```

## Tune the budget

Start near 1,024 tokens for short tasks and at 16,000 or more for complex ones, and adjust from your results. A larger budget allows more reasoning, with diminishing returns and more latency. Read `usage.output_tokens_details.thinking_tokens` to see how much Claude used.

## Move to adaptive thinking

Remove the budget, set the type to `"adaptive"`, and pick an effort level. [Extended thinking migration](build-with-claude-extended-thinking-migration.md) has the steps and the behavior that changes.

## Considerations

- **Caching:** Changing the budget between requests makes cached messages miss. Keep one budget for a conversation.
- **Tool use:** With extended thinking, forced tool calls return an error, and thinking between tool calls needs a beta. [Extended thinking reference](build-with-claude-extended-thinking-reference.md) has both rules.
- **Long requests:** For budgets over 32,000 tokens, use [batch processing](build-with-claude-batch-processing.md) to avoid timeouts.
- **Cache pre-warming:** A request with `max_tokens` set to 0 can’t have a budget, so [cache pre-warming](build-with-claude-prompt-caching.md#pre-warming-the-cache) doesn’t work with extended thinking.

## More on extended thinking



[Migration](build-with-claude-extended-thinking-migration.md)

Move requests that set `budget_tokens` to adaptive thinking and effort.



[Troubleshooting](build-with-claude-extended-thinking-troubleshooting.md)

Fix errors about `budget_tokens` and `"enabled"`, and thinking that’s missing between tool calls.

## Reference



[Extended thinking reference](build-with-claude-extended-thinking-reference.md)

Budget rules, model support, interleaving, turn structure, and caching for extended thinking.

## Availability

Cloud platform  
Cloud platform: Claude API

Claude API

Status  
Legacy

APIs  
- Messages API

- Managed Agents

Models  
- Claude Mythos Preview
- Claude Opus 4.6Deprecated
- Claude Opus 4.5
- Claude Sonnet 4.6Deprecated
- Claude Haiku 4.5

Amazon Bedrock

Status  
Legacy

APIs  
- Messages API

- Managed Agents

Model  
- Claude Haiku 4.5

Amazon Bedrock (bedrock-runtime)

Status  
Legacy

API  
- Messages API

Models  
- Claude Opus 4.6Deprecated
- Claude Opus 4.5
- Claude Sonnet 4.6Deprecated
- Claude Haiku 4.5

Claude Platform on AWS

Status  
Legacy

APIs  
- Messages API

- Managed Agents

Models  
- Claude Opus 4.6Deprecated
- Claude Opus 4.5
- Claude Sonnet 4.6Deprecated
- Claude Haiku 4.5

Claude Models on Google Cloud (Anthropic managed)

Status  
Legacy

APIs  
- Messages API

- Managed Agents

Models  
- Claude Opus 4.6Deprecated
- Claude Opus 4.5
- Claude Sonnet 4.6Deprecated
- Claude Haiku 4.5

Claude Models on Google Cloud (Google managed)

Status  
Legacy

API  
- Messages API

Models  
- Claude Opus 4.6Deprecated
- Claude Opus 4.5
- Claude Sonnet 4.6Deprecated
- Claude Haiku 4.5

Microsoft Foundry (hosted on Azure)

Status  
Legacy

API  
- Messages API

Model  
- Claude Haiku 4.5

Microsoft Foundry (hosted on Anthropic)

Status  
Legacy

API  
- Messages API

Models  
- Claude Opus 4.6Deprecated
- Claude Opus 4.5
- Claude Sonnet 4.6Deprecated
- Claude Haiku 4.5

[PreviousInterleaved thinking](build-with-claude-thinking-interleaved.md)[NextTurn off thinking](build-with-claude-thinking-turn-off.md)
