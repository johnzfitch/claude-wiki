---
title: "Per-message effort - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/effort-per-message"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-22T06:27:59Z"
tags: ["api"]
---

2.  [Effort](build-with-claude-effort.md)

# Per-message effort

Use a system message to change the effort level partway through a conversation and keep the prompt cache.

Summarize this ticketlow

Draft a replylow

Find the root causemax

Feature of  
- [Effort](build-with-claude-effort.md)

Status  
Beta

Models  
- All latest models
- [Some other models](#feature-availability)

APIs  
- Messages API
- Managed Agents

Platforms  
- All platforms

Header  
- 
  Copy`mid-conversation-output-config-2026-07-01`

[Availability details](#feature-availability)[Details](#feature-availability)

A per-message effort change sets a new effort level for later turns of a conversation without changing the request’s top-level value, so the cached prefix still matches.

## Change the effort level

To change the level partway through a conversation:

1.  Add a `role: "system"` message to `messages`, with empty `content` and the new [effort](build-with-claude-effort.md) level in `output_config.effort`.
2.  Send the `mid-conversation-output-config-2026-07-01` [beta header](../Endpoints/beta-headers.md).
3.  Leave the top-level value unchanged.

The following example keeps the top-level value at `high` and drops to `low` for a routine follow-up:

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

With the Amazon Bedrock InvokeModel API, send the beta in the `anthropic_beta` array of the request body instead of the header. [Availability](#feature-availability) lists that API’s supported models under Amazon Bedrock (`bedrock-runtime`).

### Where to put the message

Put the `system` message after everything you’ve already sent, and keep it in place on later requests. On models with [preserved thinking](build-with-claude-preserved-thinking.md), inserting it earlier, moving it, or removing it invalidates the thinking blocks after it. For how the API handles those blocks, see [Set `prefix_mismatch_behavior`](build-with-claude-preserved-thinking-prefix-checks.md#mismatch-behavior).

If the message sits next to a `system` message that has content, both must follow the [placement rules for mid-conversation system messages](build-with-claude-mid-conversation-system-messages.md#limitations).

### When the new level starts

The new level starts at a `user` turn with new input and stays in effect until a later message changes it. A turn that holds only `tool_result` blocks doesn’t count as new input.

The `system` message’s position determines the starting turn:

- **Directly after a `user` turn with new input:** Claude’s reply to that turn uses the new level.
- **Anywhere else, such as after an `assistant` turn:** The level starts at the next `user` turn with new input.

## Errors

A per-message effort change can return a 400 error for the following reasons:

- **The beta header is missing.** The error is `messages.N.output_config: Extra inputs are not permitted`, where `N` is the index of the `system` message in `messages`.
- **The model doesn’t [support per-message effort](#feature-availability).** Models without it, such as Claude Fable 5, return `output_config.effort requires a model that supports per-turn effort; this model does not`. On Amazon Bedrock, those models and Claude Opus 5 return `Extra inputs are not permitted` instead.
- **[Thinking is off](build-with-claude-thinking-turn-off.md).** The error says that [effort cannot change when thinking is disabled](build-with-claude-thinking-turn-off-troubleshooting.md#effort-changed-during-the-conversation). To vary effort, omit the `thinking` field or send `thinking: {"type": "adaptive"}`. The error applies to the following models:
  - Claude Opus 5 and Claude Haiku 5.5, with `thinking: {"type": "disabled"}`
  - Claude Sonnet 5.5, with `thinking: {"type": "between_tools"}`

## Per-message or top-level effort

Prefer per-message effort over [changing the top-level value](build-with-claude-effort.md#top-level-effort-on-the-next-request) between requests. A per-message change leaves everything before it unchanged, so the cached prefix still matches. A top-level change can invalidate all or part of the cache. On Claude Fable 5.1, a top-level change also steers the model less reliably. The model’s earlier replies were written at the previous level, and the model tends to stay consistent with them.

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
  Copy`mid-conversation-output-config-2026-07-01`

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.6
- Claude Sonnet 5.6
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1
- Claude Mythos 5.1
- Claude Opus 5.5, Opus 5
- Claude Sonnet 5.5

Amazon Bedrock

Status  
Beta

APIs  
- Messages API

- Managed Agents

Beta header  
- 
  Copy`mid-conversation-output-config-2026-07-01`

Models  
- Claude Fable 5.1
- Claude Mythos 5.1
- Claude Opus 5.5

Amazon Bedrock (bedrock-runtime)

Status  
Beta

API  
- Messages API

Beta header  
- 
  Copy`mid-conversation-output-config-2026-07-01`

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.6
- Claude Sonnet 5.6

Additional models  
- Claude Fable 5.1
- Claude Opus 5.5

Note  
Send the beta value in the `anthropic_beta` array of the request body.

Claude Platform on AWS

Status  
Beta

APIs  
- Messages API

- Managed Agents

Beta header  
- 
  Copy`mid-conversation-output-config-2026-07-01`

Latest models  
- Claude Fable 5.2
- Claude Opus 5.6
- Claude Sonnet 5.6
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1
- Claude Opus 5.5, Opus 5
- Claude Sonnet 5.5

Claude Models on Google Cloud (Anthropic managed)

Status  
Beta

APIs  
- Messages API

- Managed Agents

Beta header  
- 
  Copy`mid-conversation-output-config-2026-07-01`

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.6
- Claude Sonnet 5.6
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1
- Claude Mythos 5.1
- Claude Opus 5.5, Opus 5
- Claude Sonnet 5.5

Claude Models on Google Cloud (Google managed)

Status  
Beta

API  
- Messages API

Beta header  
- 
  Copy`mid-conversation-output-config-2026-07-01`

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.6
- Claude Sonnet 5.6
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1
- Claude Mythos 5.1
- Claude Opus 5.5, Opus 5
- Claude Sonnet 5.5

Microsoft Foundry (hosted on Azure)

Status  
Beta

API  
- Messages API

Beta header  
- 
  Copy`mid-conversation-output-config-2026-07-01`

Latest models  
- Claude Sonnet 5.6
- Claude Haiku 5.5

Additional models  
- Claude Opus 5.5, Opus 5
- Claude Sonnet 5.5

Microsoft Foundry (hosted on Anthropic)

Status  
Beta

API  
- Messages API

Beta header  
- 
  Copy`mid-conversation-output-config-2026-07-01`

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.6
- Claude Sonnet 5.6
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1
- Claude Mythos 5.1
- Claude Opus 5.5, Opus 5
- Claude Sonnet 5.5

[PreviousEffort](build-with-claude-effort.md)[NextContext editing](build-with-claude-context-editing.md)
