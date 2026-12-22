---
title: "Thinking titles - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/thinking/titles"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-22T06:27:43Z"
tags: ["api"]
---

**Thinking titles are in beta**Send the `thinking-display-titles-2026-12-01` beta with each request.

1.  [Build](../Other/home.md)
2.  [Thinking](build-with-claude-thinking.md)

# Thinking titles

Stream short status lines that say what Claude is working on while it thinks.

Feature of  
- [Thinking](build-with-claude-thinking.md)

Status  
Beta

Models  
- All models

APIs  
- Messages API
- Managed Agents

Platforms  
- All platforms

Header  
- 
  Copy`thinking-display-titles-2026-12-01`

ZDR  
- Eligible

HIPAA  
- Not eligible

[Availability details](#feature-availability)[Details](#feature-availability)

Usage differs by product

Messages API

Stream the request, and set `thinking.display` to `"titles"`.

Managed Agents

Not availableAn agent has no `thinking` field, so it has no display setting.

A thinking title is a short status line that says what Claude is working on. Titles stream while Claude thinks, so your interface can show progress during long reasoning.

## When to use thinking titles

Use thinking titles when you:

- Stream responses, and users wait with no text while Claude thinks
- Want a status line during the reasoning, not the reasoning itself

[Show a summary of the thinking](build-with-claude-thinking.md#show-a-summary-of-the-thinking) when you want to show the reasoning. Use [progress updates](build-with-claude-thinking-progress-updates.md) when you want only the notes between tool calls.

Thinking titles are available only on the Messages API. With Managed Agents, follow an agent’s progress with [session events](../Other/managed-agents-events-and-streaming.md).

## What thinking titles do

Titles take the place of the summary in each thinking block, so a request gets titles or summaries, not both. They work on Claude 4 and later models, with [adaptive thinking](build-with-claude-thinking-adaptive.md) or [extended thinking](build-with-claude-extended-thinking.md). If a request can’t get titles, such as when it doesn’t stream, the API treats `"titles"` as `"omitted"`.

## Show thinking titles

Stream the request, set `display` to `"titles"`, and send the beta.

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

with client.beta.messages.stream(
    model="claude-opus-5-6",
    max_tokens=16000,
    betas=["thinking-display-titles-2026-12-01"],
    thinking={"type": "adaptive", "display": "titles"},
    messages=[
        {
            "role": "user",
            "content": "In five steps, plan a no-downtime move of a 2 TB orders table.",
        }
    ],
) as stream:
    for event in stream:
        match event.type:
            case "thinking":
                print(event.thinking, end="", flush=True)
            case "text":
                print(event.text, end="", flush=True)
```

Each title arrives as its own `thinking_delta` event and ends in a newline. Show the latest title, and skip events whose `thinking` string is empty.

Output



```python
event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"thinking_delta","thinking":"Outlining the provisioning and replication setup step.\n"}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"thinking_delta","thinking":""}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"thinking_delta","thinking":"Outlining the bulk copy and change capture step.\n"}}
```

## Best practices

- **Show your own indicator until a title arrives:** A block can have several titles or none.
- **Don’t treat a pause as a stall:** Titles can stop before the reasoning ends. To keep showing progress, add an [estimated token count](build-with-claude-thinking-reference-blocks.md#showing-progress) to the same stream.
- **Don’t parse titles:** Their wording, number, and language can change.
- **Send the blocks back unchanged:** They work like any other `thinking` block, under the rules in [Send thinking blocks back](build-with-claude-thinking-reference-blocks.md#send-thinking-blocks-back).

## Considerations

- **Cost:** You pay for the full thinking tokens. [Thinking pricing](build-with-claude-thinking-pricing.md) shows how to measure them.
- **Missing beta:** Without the beta header, `"titles"` returns a 400 error. To send the header on a cloud platform, see [Beta features on other platforms](../Endpoints/beta-headers.md#beta-features-on-other-platforms).
- **Amazon Bedrock:** On the `bedrock-runtime` endpoint, Claude 4.6 and earlier models might reject the header with a 400 error. If so, omit it and use another display value.
- **HIPAA:** Titles aren’t eligible for [HIPAA readiness](../Other/manage-claude-api-and-data-retention.md#hipaa-readiness). If your organization is HIPAA-enabled, any request that sends the titles beta header returns a 400 error. Omit the header, and use a display value other than `"titles"`.

## Reference



[Thinking configuration](build-with-claude-thinking-reference-configuration.md)

The `thinking` field, what each model does with each value, display defaults, and the limits that apply with thinking.



[Thinking blocks](build-with-claude-thinking-reference-blocks.md)

The thinking and redacted thinking blocks in a response, their summaries and signatures, how they stream, and how to send them back.

## Availability

Cloud platform  
Cloud platform: Claude API

Claude API

Status  
Beta

APIs  
- Messages API

- Managed Agents

Beta header  
- 
  Copy`thinking-display-titles-2026-12-01`

Models  
- All models

Amazon Bedrock

Status  
Beta

APIs  
- Messages API

- Managed Agents

Beta header  
- 
  Copy`thinking-display-titles-2026-12-01`

Models  
- All models

Amazon Bedrock (bedrock-runtime)

Status  
Beta

API  
- Messages API

Beta header  
- 
  Copy`thinking-display-titles-2026-12-01`

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.6
- Claude Sonnet 5.6
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1
- Claude Opus 5.5, Opus 5, Opus 4.8, Opus 4.7
- Claude Opus 4.6, Opus 4.5, Sonnet 4.6, Haiku 4.5Claude 4.6 and earlier models might reject the beta header with a 400 error.
- Claude Sonnet 5.5, Sonnet 5

Claude Platform on AWS

Status  
Beta

APIs  
- Messages API

- Managed Agents

Beta header  
- 
  Copy`thinking-display-titles-2026-12-01`

Models  
- All models

Claude Models on Google Cloud (Anthropic managed)

Status  
Beta

APIs  
- Messages API

- Managed Agents

Beta header  
- 
  Copy`thinking-display-titles-2026-12-01`

Models  
- All models

Claude Models on Google Cloud (Google managed)

Status  
Beta

API  
- Messages API

Beta header  
- 
  Copy`thinking-display-titles-2026-12-01`

Models  
- All models

Microsoft Foundry

Status  
Beta

API  
- Messages API

Beta header  
- 
  Copy`thinking-display-titles-2026-12-01`

Models  
- All models

### Data handling

[Data handling overview](../Other/manage-claude-api-and-data-retention.md#feature-eligibility)

Endpoints  
- `/v1/messages` with `display: "titles"`

Zero data retention  
EligibleRestrictions apply to [Covered Models](../Other/manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements)

HIPAA  
Not eligibleA request from a HIPAA-enabled organization that sends the beta header returns a 400 error.

[PreviousProgress updates](build-with-claude-thinking-progress-updates.md)[NextInterleaved thinking](build-with-claude-thinking-interleaved.md)
