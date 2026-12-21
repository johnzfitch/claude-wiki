---
title: "Interleaved thinking - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/thinking/interleaved"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-21T06:27:21Z"
tags: ["api"]
---

2.  [Thinking](build-with-claude-thinking.md)

# Interleaved thinking

Claude thinks between tool calls, so that each step builds on what the last result showed.

Thinks

`get_record`**

Thinks about the result

Feature of  
- [Thinking](build-with-claude-thinking.md)

Models  
- All latest models
- [Some other models](#feature-availability)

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

On by defaultPart of adaptive thinking.

Managed Agents

Always onPart of adaptive thinking, which Managed Agents sets.

Interleaved thinking is thinking that happens between tool calls. After a tool returns, Claude can reason about the result before it makes the next call or answers. Agents then adjust their plan to what they find, instead of following the plan that they started with.

## When interleaved thinking affects you

Interleaved thinking matters when you:

- Build an agent whose next step depends on what a tool returns
- See reasoning appear partway through a loop of tool calls
- Set output limits or estimate cost for a task with many tool calls

Use [progress updates](build-with-claude-thinking-progress-updates.md) when you want a status line for users between calls and no reasoning on screen.

## What interleaved thinking does

Without interleaved thinking, Claude thinks once, at the start of its turn. With it, Claude can think again after each result. Interleaved thinking is part of [adaptive thinking](build-with-claude-thinking-adaptive.md), so Claude determines when a result needs more thought. It changes where thinking appears, and Claude can chain tool calls with or without it.

## Read thinking between tool calls

Set `display` to `"summarized"` and read the thinking blocks in each response of the loop. This request returns a tool result, and the response can start with thinking about it.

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

tool_use_id = "toolu_01D7FLrfh4GYq7yT1ULFeyMV"

response = client.messages.create(
    model="claude-opus-5-5",
    max_tokens=16000,
    thinking={"type": "adaptive", "display": "summarized"},
    tools=[
        {
            "name": "get_record",
            "description": "Get a product or supplier record by ID.",
            "input_schema": {
                "type": "object",
                "properties": {"id": {"type": "string"}},
                "required": ["id"],
            },
        }
    ],
    messages=[
        {
            "role": "user",
            "content": "Will product MUG-7 sell out before a reorder lands?",
        },
        # Claude's first response. Send it back whole, with any thinking
        # blocks.
        {
            "role": "assistant",
            "content": [
                {
                    "type": "tool_use",
                    "id": tool_use_id,
                    "name": "get_record",
                    "input": {"id": "MUG-7"},
                }
            ],
        },
        {
            "role": "user",
            "content": [
                {
                    "type": "tool_result",
                    "tool_use_id": tool_use_id,
                    "content": "stock: 140, sales by week: 20, 35, 61, "
                    "suppliers: SUP-2, SUP-5",
                }
            ],
        },
    ],
)

for block in response.content:
    match block.type:
        case "thinking" if block.thinking:
            print(f"Thinking: {block.thinking}")
        case "tool_use":
            print(f"Tool call: {block.name}")
        case "text":
            print(block.text)
```

Send each response back whole, with its thinking blocks, when you return the next result. [Thinking with tool use](build-with-claude-thinking-reference-tool-use.md) has the rules.

## Ask for more reflection on results

When Claude moves on too fast, raise [effort](build-with-claude-effort.md) or add a line to the system prompt. Claude often skips thinking when the next call is obvious.

System



```
After each tool result, reflect on what it shows and plan your next step before you act.
```

## Considerations

- **Cost:** Each round of thinking is billed as output and then as input for the rest of the turn. [Thinking pricing](build-with-claude-thinking-pricing.md) shows how to measure it.
- **Output limit:** `max_tokens` applies to each request, so it doesn’t bound the whole loop. A [task budget](build-with-claude-task-budgets.md) gives Claude a target for the turn.
- **Caching:** More thinking blocks sit between tool results, so dropping or clearing one invalidates more of the cache. [Thinking context and caching](build-with-claude-thinking-reference-context-and-caching.md) lists what each change invalidates.
- **Extended thinking:** With [extended thinking](build-with-claude-extended-thinking.md), which is deprecated, interleaved thinking needs a beta. [Interleaving by model](build-with-claude-extended-thinking-reference.md#interleaving-by-model), in Extended thinking reference, lists where it works.

## Examples



[Build an agent that thinks across tool calls](build-with-claude-thinking-examples-think-with-tools-across-turns.md)

Build a small inventory agent that reasons between tool calls and keeps its reasoning from one turn to the next.

## Availability

Cloud platform  
Cloud platform: Claude API

Claude API

Messages API  
- Claude Fable 5.2, Fable 5.1, Fable 5
- Claude Mythos 5.2, Mythos 5.1, Mythos 5, Mythos Preview
- Claude Opus 5.5, Opus 5, Opus 4.8, Opus 4.7, Opus 4.6
- Claude Opus 4.5, Haiku 4.5BetaRequires `interleaved-thinking-2025-05-14`Claude Opus 4.5 and Claude Haiku 4.5 interleave only with the deprecated extended thinking and the beta. See [Interleaving by model](build-with-claude-extended-thinking-reference.md#interleaving-by-model).
- Claude Sonnet 5.5, Sonnet 5, Sonnet 4.6
- Claude Haiku 5.5

Managed Agents  
- Claude Fable 5.2, Fable 5.1, Fable 5
- Claude Mythos 5.2, Mythos 5.1, Mythos 5, Mythos Preview
- Claude Opus 5.5, Opus 5, Opus 4.8, Opus 4.7, Opus 4.6
- Claude Sonnet 5.5, Sonnet 5, Sonnet 4.6
- Claude Haiku 5.5

Amazon Bedrock

API  
- Messages API

Latest models  
- Claude Opus 5.5
- Claude Sonnet 5.5
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1, Mythos 5
- Claude Opus 5, Opus 4.8, Opus 4.7
- Claude Sonnet 5
- Claude Haiku 4.5BetaRequires `interleaved-thinking-2025-05-14`Claude Opus 4.5 and Claude Haiku 4.5 interleave only with the deprecated extended thinking and the beta. See [Interleaving by model](build-with-claude-extended-thinking-reference.md#interleaving-by-model).

Amazon Bedrock (bedrock-runtime)

API  
- Messages API

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.5
- Claude Sonnet 5.5
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1
- Claude Opus 5, Opus 4.8, Opus 4.7, Opus 4.6
- Claude Opus 4.5, Haiku 4.5BetaRequires `interleaved-thinking-2025-05-14`Claude Opus 4.5 and Claude Haiku 4.5 interleave only with the deprecated extended thinking and the beta. See [Interleaving by model](build-with-claude-extended-thinking-reference.md#interleaving-by-model).
- Claude Sonnet 5, Sonnet 4.6

Claude Platform on AWS

Messages API  
- Claude Fable 5.2, Fable 5.1, Fable 5
- Claude Opus 5.5, Opus 5, Opus 4.8, Opus 4.7, Opus 4.6
- Claude Opus 4.5, Haiku 4.5BetaRequires `interleaved-thinking-2025-05-14`Claude Opus 4.5 and Claude Haiku 4.5 interleave only with the deprecated extended thinking and the beta. See [Interleaving by model](build-with-claude-extended-thinking-reference.md#interleaving-by-model).
- Claude Sonnet 5.5, Sonnet 5, Sonnet 4.6
- Claude Haiku 5.5

Managed Agents  
- Claude Fable 5.2, Fable 5.1, Fable 5
- Claude Opus 5.5, Opus 5, Opus 4.8, Opus 4.7, Opus 4.6
- Claude Sonnet 5.5, Sonnet 5, Sonnet 4.6
- Claude Haiku 5.5

Claude Models on Google Cloud (Anthropic managed)

Messages API  
- Claude Fable 5.2, Fable 5.1, Fable 5
- Claude Mythos 5.2, Mythos 5.1, Mythos 5
- Claude Opus 5.5, Opus 5, Opus 4.8, Opus 4.7, Opus 4.6
- Claude Opus 4.5, Haiku 4.5BetaRequires `interleaved-thinking-2025-05-14`Claude Opus 4.5 and Claude Haiku 4.5 interleave only with the deprecated extended thinking and the beta. See [Interleaving by model](build-with-claude-extended-thinking-reference.md#interleaving-by-model).
- Claude Sonnet 5.5, Sonnet 5, Sonnet 4.6
- Claude Haiku 5.5

Managed Agents  
- Claude Fable 5.2, Fable 5.1, Fable 5
- Claude Mythos 5.2, Mythos 5.1, Mythos 5
- Claude Opus 5.5, Opus 5, Opus 4.8, Opus 4.7, Opus 4.6
- Claude Sonnet 5.5, Sonnet 5, Sonnet 4.6
- Claude Haiku 5.5

Claude Models on Google Cloud (Google managed)

API  
- Messages API

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.5
- Claude Sonnet 5.5
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1, Mythos 5
- Claude Opus 5, Opus 4.8, Opus 4.7, Opus 4.6
- Claude Opus 4.5, Haiku 4.5BetaRequires `interleaved-thinking-2025-05-14`Claude Opus 4.5 and Claude Haiku 4.5 interleave only with the deprecated extended thinking and the beta. See [Interleaving by model](build-with-claude-extended-thinking-reference.md#interleaving-by-model).
- Claude Sonnet 5, Sonnet 4.6

Microsoft Foundry (hosted on Azure)

API  
- Messages API

Latest models  
- Claude Opus 5.5
- Claude Sonnet 5.5
- Claude Haiku 5.5

Additional models  
- Claude Opus 5, Opus 4.8
- Claude Sonnet 5
- Claude Haiku 4.5BetaRequires `interleaved-thinking-2025-05-14`Claude Opus 4.5 and Claude Haiku 4.5 interleave only with the deprecated extended thinking and the beta. See [Interleaving by model](build-with-claude-extended-thinking-reference.md#interleaving-by-model).

Microsoft Foundry (hosted on Anthropic)

API  
- Messages API

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.5
- Claude Sonnet 5.5
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1, Mythos 5
- Claude Opus 5, Opus 4.8, Opus 4.7, Opus 4.6
- Claude Opus 4.5, Haiku 4.5BetaRequires `interleaved-thinking-2025-05-14`Claude Opus 4.5 and Claude Haiku 4.5 interleave only with the deprecated extended thinking and the beta. See [Interleaving by model](build-with-claude-extended-thinking-reference.md#interleaving-by-model).
- Claude Sonnet 5, Sonnet 4.6

### Data handling

[Data handling overview](../Other/manage-claude-api-and-data-retention.md#feature-eligibility)

Endpoints  
- `/v1/messages`

Zero data retention  
EligibleRestrictions apply to [Covered Models](../Other/manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements)

HIPAA  
Eligible

[PreviousProgress updates](build-with-claude-thinking-progress-updates.md)[NextExtended thinking](build-with-claude-extended-thinking.md)
