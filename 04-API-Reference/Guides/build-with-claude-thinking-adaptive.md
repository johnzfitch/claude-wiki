---
title: "Adaptive thinking - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/thinking/adaptive"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-21T06:27:19Z"
tags: ["api", "prompting"]
---

2.  [Thinking](build-with-claude-thinking.md)

# Adaptive thinking

Claude determines for each request whether to think and how much. Steer it with effort and with your prompt.

Claude decides how much to think

Greeting

Summary

Proof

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

/claude-api use adaptive thinking in this project, as this page⁠ describes

Add to my projectAdd

claude.ai/codeWeb



Adaptive thinking is how Claude thinks: for each request, it determines whether to think and for how long. You set no token budget, so hard requests get the reasoning that they need and routine ones stay fast. It suits traffic that mixes both, and agent work where the need changes from step to step.

## When to adjust adaptive thinking

Adjust adaptive thinking when you:

- See long reasoning on requests that don’t need it
- Get a fast, shallow answer to a request that needed care
- Have a conversation where only some turns are hard
- Call a model that answers without thinking unless you ask

By default, Claude thinks as much as the request and the model’s default effort call for. Keep that until your own tests show too much or too little thinking. Use [per-message effort](build-with-claude-effort-per-message.md) when the right depth changes partway through a cached conversation.

## What adaptive thinking does

With adaptive thinking, Claude weighs how complex the input is and whether reasoning would improve the answer. A factual question can get no thinking block at all, and a multistep problem gets a long one. In one test at the default effort, a question about a capital city took 0–6 thinking tokens. A pricing problem with two options took 90–163.

Adaptive thinking starts over for every request. In a tool loop, Claude can think before the first call, after any result, or not at all. Your code has to handle responses with and without thinking blocks.

## Use adaptive thinking

Set `thinking` to `{"type": "adaptive"}`. The same request then works on models that think by default and on models that think only when asked.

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
    "Our nightly job fails on the last day of some months, but "
    "not all. It adds one month to the current date. What is the "
    "likely bug?"
)

response = client.messages.create(
    model="claude-opus-5-5",
    max_tokens=16000,
    thinking={"type": "adaptive"},
    messages=[{"role": "user", "content": prompt}],
)

for block in response.content:
    if block.type == "text":
        print(block.text)
```

## Set how readily Claude thinks

Set [effort](build-with-claude-effort.md) first, because it’s the main control. Each level changes how often Claude thinks and how deeply. No level guarantees a thinking block.

| Effort | How Claude thinks |
|----|----|
| `low` | As little as possible. It skips thinking where speed matters most. |
| `medium` | A moderate amount. It can skip thinking on routine questions. |
| `high` | On most requests that gain from it, and deeply on complex ones. |
| `xhigh` | More readily and more deeply than at `high`, for long exploration. |
| `max` | The most readily and the most deeply, with no limit on length apart from `max_tokens`. |

## Steer thinking from the prompt

Add guidance when Claude still thinks too little or too much at the level that you chose. A line in the system prompt applies to every turn. This one asks for more thinking.

System



```
This task involves multistep reasoning. Think carefully before responding.
```

This one asks for less.^([1](#user-content-fn-less))

System



```
Thinking adds latency and should only be used when it will meaningfully improve answer quality, typically for problems that require multistep reasoning. When in doubt, respond directly.
```

To steer one turn, end the user message with `Please think hard before responding.` or `Answer directly without deliberating.` The cached prompt stays as it is.

## Check how much Claude thought

Read `thinking_tokens` in the response’s usage. Track it across a sample of real traffic to see what a change did.

Response



```python
{
  "usage": {
    "output_tokens": 505,
    "output_tokens_details": {
      "thinking_tokens": 163
    }
  }
}
```

## Best practices

- **Measure before you ship:** Run the same requests with and without a change. Compare how often Claude thinks, output tokens, latency, and answer quality.
- **Prefer effort to wording:** Effort levels are calibrated, and prompts are sensitive to exact words. If one phrasing has no effect, use a more direct one. Asking for less thinking can lower quality on tasks that need it.
- **Leave room in the output limit:** At `high` effort and higher, Claude is more likely to use all of `max_tokens`.
- **Expect less thinking in long conversations:** Thinking for each request tends to drop as a conversation grows, so steer a late, hard turn from the prompt.

## Considerations

- **Fixed budgets:** Adaptive thinking takes no `budget_tokens`. To move code that sets one, follow [Extended thinking migration](build-with-claude-extended-thinking-migration.md).
- **Forced tool calls:** When `tool_choice` forces a call, the response starts with the call and has no thinking. Some models reject [forced tool use](../Agents-Tools/agents-and-tools-tool-use-implement-tool-use.md#forcing-tool-use).

## Learn more



[Work with thinking blocks](https://platform.claude.com/cookbook/extended-thinking-extended-thinking)

Use adaptive thinking, read and stream Claude’s reasoning, and count the tokens that it takes.



[Use thinking with tools](https://platform.claude.com/cookbook/extended-thinking-extended-thinking-with-tool-use)

Combine adaptive thinking with one or several tool calls, and pass thinking blocks back correctly.

## Availability

Cloud platform  
Cloud platform: Claude API

Claude API

APIs  
- Messages API
- Managed Agents

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.5
- Claude Sonnet 5.5
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1, Mythos 5, Mythos Preview
- Claude Opus 5, Opus 4.8, Opus 4.7, Opus 4.6
- Claude Sonnet 5, Sonnet 4.6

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
- Claude Sonnet 5, Sonnet 4.6

Claude Platform on AWS

APIs  
- Messages API
- Managed Agents

Latest models  
- Claude Fable 5.2
- Claude Opus 5.5
- Claude Sonnet 5.5
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Opus 5, Opus 4.8, Opus 4.7, Opus 4.6
- Claude Sonnet 5, Sonnet 4.6

Claude Models on Google Cloud (Anthropic managed)

APIs  
- Messages API
- Managed Agents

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
- Claude Sonnet 5, Sonnet 4.6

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
- Claude Sonnet 5, Sonnet 4.6

### Data handling

[Data handling overview](../Other/manage-claude-api-and-data-retention.md#feature-eligibility)

Endpoints  
- `/v1/messages`

Zero data retention  
EligibleRestrictions apply to [Covered Models](../Other/manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements)

HIPAA  
Eligible

For each model’s default, see [Thinking configuration](build-with-claude-thinking-reference-configuration.md).

## Footnotes

1.  On Claude Fable 5.2, Claude Sonnet 5.5, and Claude Haiku 5.5, a prompt doesn’t reliably reduce thinking. Lower [effort](build-with-claude-effort.md) instead. [↩](#user-content-fnref-less)

[PreviousThinking](build-with-claude-thinking.md)[NextProgress updates](build-with-claude-thinking-progress-updates.md)
