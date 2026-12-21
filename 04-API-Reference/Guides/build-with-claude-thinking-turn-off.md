---
title: "Turn off thinking - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/thinking/turn-off"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-21T06:27:19Z"
tags: ["api"]
---

2.  [Thinking](build-with-claude-thinking.md)

# Turn off thinking

Get an answer with no up-front thinking, on the models that allow it.

Label this ticket

ThinkingOff

billing

Feature of  
- [Thinking](build-with-claude-thinking.md)

Models  
- Claude Sonnet 5.5
- Claude Haiku 5.5
- [Some other models](#feature-availability)

APIs  
- Messages API
- Managed Agents

Platforms  
- All platforms

ZDR  
- Eligible

HIPAA  
- Eligible

[Availability details](#feature-availability)[Details](#feature-availability)

Usage differs by product

Messages API

Set `thinking.type` to the value that the model accepts.

Managed Agents

Not availableThinking is always on.Use [Effort](build-with-claude-effort.md) instead.

Turning off thinking makes Claude answer a request with no reasoning first. It saves time and tokens on short, routine tasks, and it lowers quality on tasks with several steps. Many models don’t allow it, and lower effort is the better first step.

## When to turn off thinking

Turn off thinking when you:

- Have measured that a short task is still too slow at `low` effort
- Run code that was built and tested with no thinking, until you can test it again

Lower [effort](build-with-claude-effort.md) when you want faster or cheaper responses, because Claude can still think about the rare hard request. When you only want to hide thinking text from users, set `display` to `"omitted"`, one of the [display values](build-with-claude-thinking-reference-configuration.md#display-values) in Thinking configuration.

Turning off thinking is available only on the Messages API. With Managed Agents, lower [effort](build-with-claude-effort.md) on the agent’s model.

## What turning off thinking does

With thinking off, Claude starts its answer or its first tool call right away, and the response has no reasoning blocks. Effort still applies to the text and tool calls.

Available on models including Claude Sonnet 5.5 and Claude Haiku 5.5. See [Availability](#feature-availability) for all supported models.

## Turn off thinking for a request

Set `thinking.type` to the value that your model accepts. A model accepts one of these values or neither, and `thinking` then takes no other field.

| Value | Use when | Trade-off |
|----|----|----|
| `"disabled"` | The model accepts it, as Claude Haiku 5.5 does | Claude doesn’t think at any point in the turn. |
| `"between_tools"` | The model is Claude Sonnet 5.5 | Claude doesn’t think up front. [Progress updates](build-with-claude-thinking-progress-updates.md) still arrive as thinking blocks. |

disableddisabled

between_toolsbetween_tools

disabled

With `"disabled"`, the response has only text and tool calls.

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
    "Classify this support ticket as billing, bug, or feature "
    "request. Reply with the label only: I was charged twice "
    "for my March invoice."
)

response = client.messages.create(
    model="claude-haiku-5-5",
    max_tokens=1024,
    thinking={"type": "disabled"},
    messages=[{"role": "user", "content": prompt}],
)

for block in response.content:
    if block.type == "text":
        print(block.text)
```

Output



```
Billing
```

between_tools

With `"between_tools"`, a request with no tools returns only text.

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

Python



```python
client = anthropic.Anthropic()

prompt = (
    "Classify this support ticket as billing, bug, or feature "
    "request. Reply with the label only: I was charged twice "
    "for my March invoice."
)

response = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=1024,
    thinking={"type": "between_tools"},
    messages=[{"role": "user", "content": prompt}],
)

for block in response.content:
    if block.type == "text":
        print(block.text)
```

Output



```
billing
```

## Check which value a model accepts

Read `capabilities.thinking.types` from the [Models API](../../20-Models/about-claude-models-overview.md#using-the-models-api) before you send a request. A value whose `supported` is `false` returns a 400 error.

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

model = client.models.retrieve("claude-haiku-5-5")

if model.capabilities:
    types = model.capabilities.thinking.types
    print("disabled:", types.disabled.supported)
    print("between_tools:", types.between_tools.supported)
```

## Considerations

- **Quality:** With no thinking, Claude can skip a tool call that it needs or write a tool call as plain text. [Turn off thinking troubleshooting](build-with-claude-thinking-turn-off-troubleshooting.md) has the fixes.
- **Effort limit:** Several models turn off thinking only at `high` effort or lower, and effort can’t change partway through a conversation on them. [Thinking types by model](build-with-claude-thinking-reference-configuration.md#thinking-types-by-model), in Thinking configuration, names them.
- **Timing:** Change `thinking.type` between turns, not during a tool loop. A change also makes cached messages miss, and [blocks kept from earlier turns](build-with-claude-thinking-reference-context-and-caching.md#blocks-kept-by-model) are still billed as input.
- **Conflicts:** [Thinking block clearing](build-with-claude-context-editing.md#thinking-block-clearing) and the `block_binding` field of [preserved thinking](build-with-claude-preserved-thinking-prefix-checks.md#preserved-thinking-controls) return a 400 error with thinking off.
- **Portability:** Code that turns off thinking fails on a model that always thinks. Low effort works on both.

## More on turning off thinking



[Troubleshooting](build-with-claude-thinking-turn-off-troubleshooting.md)

Fix errors about `"disabled"` and `"between_tools"`, and output problems when thinking is off.

## Availability

Cloud platform  
Cloud platform: Claude API

Claude API

APIs  
- Messages API

- Managed Agents

Latest models  
- Claude Sonnet 5.5Claude Sonnet 5.5 takes `between_tools`, at `high` effort or lower.
- Claude Haiku 5.5Claude Haiku 5.5 and Claude Opus 5 take `disabled`, at `high` effort or lower.

Additional models  
- Claude Opus 5Claude Haiku 5.5 and Claude Opus 5 take `disabled`, at `high` effort or lower.
- Claude Opus 4.8, Opus 4.7, Opus 4.6, Opus 4.5
- Claude Sonnet 5, Sonnet 4.6
- Claude Haiku 4.5

Amazon Bedrock

APIs  
- Messages API

- Managed Agents

Latest models  
- Claude Sonnet 5.5Claude Sonnet 5.5 takes `between_tools`, at `high` effort or lower.
- Claude Haiku 5.5Claude Haiku 5.5 and Claude Opus 5 take `disabled`, at `high` effort or lower.

Additional models  
- Claude Opus 5Claude Haiku 5.5 and Claude Opus 5 take `disabled`, at `high` effort or lower.
- Claude Opus 4.8, Opus 4.7
- Claude Sonnet 5
- Claude Haiku 4.5

Amazon Bedrock (bedrock-runtime)

API  
- Messages API

Latest models  
- Claude Sonnet 5.5Claude Sonnet 5.5 takes `between_tools`, at `high` effort or lower.
- Claude Haiku 5.5Claude Haiku 5.5 and Claude Opus 5 take `disabled`, at `high` effort or lower.

Additional models  
- Claude Opus 5Claude Haiku 5.5 and Claude Opus 5 take `disabled`, at `high` effort or lower.
- Claude Opus 4.8, Opus 4.7, Opus 4.6, Opus 4.5
- Claude Sonnet 5, Sonnet 4.6
- Claude Haiku 4.5

Claude Platform on AWS

APIs  
- Messages API

- Managed Agents

Latest models  
- Claude Sonnet 5.5Claude Sonnet 5.5 takes `between_tools`, at `high` effort or lower.
- Claude Haiku 5.5Claude Haiku 5.5 and Claude Opus 5 take `disabled`, at `high` effort or lower.

Additional models  
- Claude Opus 5Claude Haiku 5.5 and Claude Opus 5 take `disabled`, at `high` effort or lower.
- Claude Opus 4.8, Opus 4.7, Opus 4.6, Opus 4.5
- Claude Sonnet 5, Sonnet 4.6
- Claude Haiku 4.5

Claude Models on Google Cloud (Anthropic managed)

APIs  
- Messages API

- Managed Agents

Latest models  
- Claude Sonnet 5.5Claude Sonnet 5.5 takes `between_tools`, at `high` effort or lower.
- Claude Haiku 5.5Claude Haiku 5.5 and Claude Opus 5 take `disabled`, at `high` effort or lower.

Additional models  
- Claude Opus 5Claude Haiku 5.5 and Claude Opus 5 take `disabled`, at `high` effort or lower.
- Claude Opus 4.8, Opus 4.7, Opus 4.6, Opus 4.5
- Claude Sonnet 5, Sonnet 4.6
- Claude Haiku 4.5

Claude Models on Google Cloud (Google managed)

API  
- Messages API

Latest models  
- Claude Sonnet 5.5Claude Sonnet 5.5 takes `between_tools`, at `high` effort or lower.
- Claude Haiku 5.5Claude Haiku 5.5 and Claude Opus 5 take `disabled`, at `high` effort or lower.

Additional models  
- Claude Opus 5Claude Haiku 5.5 and Claude Opus 5 take `disabled`, at `high` effort or lower.
- Claude Opus 4.8, Opus 4.7, Opus 4.6, Opus 4.5
- Claude Sonnet 5, Sonnet 4.6
- Claude Haiku 4.5

Microsoft Foundry (hosted on Azure)

API  
- Messages API

Latest models  
- Claude Sonnet 5.5Claude Sonnet 5.5 takes `between_tools`, at `high` effort or lower.
- Claude Haiku 5.5Claude Haiku 5.5 and Claude Opus 5 take `disabled`, at `high` effort or lower.

Additional models  
- Claude Opus 5Claude Haiku 5.5 and Claude Opus 5 take `disabled`, at `high` effort or lower.
- Claude Opus 4.8
- Claude Sonnet 5
- Claude Haiku 4.5

Microsoft Foundry (hosted on Anthropic)

API  
- Messages API

Latest models  
- Claude Sonnet 5.5Claude Sonnet 5.5 takes `between_tools`, at `high` effort or lower.
- Claude Haiku 5.5Claude Haiku 5.5 and Claude Opus 5 take `disabled`, at `high` effort or lower.

Additional models  
- Claude Opus 5Claude Haiku 5.5 and Claude Opus 5 take `disabled`, at `high` effort or lower.
- Claude Opus 4.8, Opus 4.7, Opus 4.6, Opus 4.5
- Claude Sonnet 5, Sonnet 4.6
- Claude Haiku 4.5

### Data handling

[Data handling overview](../Other/manage-claude-api-and-data-retention.md#feature-eligibility)

Endpoints  
- `/v1/messages` with `thinking`

Zero data retention  
EligibleRestrictions apply to [Covered Models](../Other/manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements)

HIPAA  
Eligible

[PreviousExtended thinking](build-with-claude-extended-thinking.md)[NextThinking examples](build-with-claude-thinking-examples.md)
