---
title: "Refusal categories - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/categories"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-21T06:27:03Z"
tags: ["api", "search", "security"]
---

2.  [Refusals and fallback](build-with-claude-refusals-and-fallback-reference.md)

# Refusal categories

What each value of the refusal category covers, which models return it, and how to handle it.

Feature  
- [Classifier refusals](build-with-claude-refusals-and-fallback.md)

Models  
- All latest models
- [Some other models](build-with-claude-refusals-and-fallback.md#feature-availability)

APIs  
- Messages API
- Managed AgentsBeta

Platforms  
- All platforms

[Availability details](build-with-claude-refusals-and-fallback.md#feature-availability)[Details](build-with-claude-refusals-and-fallback.md#feature-availability)

## Values



category: "cyber" or "bio" or "frontier_llm" or 3 more or null

The policy category that triggered the refusal.

`null` when the refusal doesn't map to a named category.

One of the following:

"cyber"

The request could enable cyber harm, such as malware or exploit development. Benign cybersecurity work can also trigger this category.

"bio"

The request could enable biological harm, such as dangerous lab methods. Beneficial life sciences work can also trigger this category.

"frontier_llm"

The request may involve work that could speed up frontier AI development. Adjacent AI research work can also trigger this category.

"reasoning_extraction"

The request asks the model to reproduce its internal reasoning in the response text. To get reasoning in a structured form instead, use [adaptive thinking](build-with-claude-thinking-steering-and-cost.md).

"general_harms"

The request could be related to an area that was determined as harmful. Benign work might sometimes trigger this category.

"cryptanalysis"

The request could help with research aimed at breaking widely used cryptography deployed in real-world systems, including legacy or deprecated schemes, or at solving the math problems that this cryptography relies on. Benign math and cybersecurity work can also trigger this category.

The same values appear in `trigger.category` on a `fallback` block and in `stop_details.category` on a Managed Agents idle event. More values can be added.

## Handling by category

| Category | For a benign request |
|----|----|
| `cyber`, `cryptanalysis`, `bio`, `frontier_llm` | Retry on a fallback model |
| `reasoning_extraction` | Change the prompt. No fallback model is recommended |
| `null` | Retry on a fallback model and show your own message |

A fallback model has its own safeguards and can decline too. With `fallbacks: "default"`, a category with no recommended model stays refused, as [Default routing](build-with-claude-refusals-and-fallback-server-side-fallback-requests.md#default-routing) describes. [Refusals and fallback pricing](build-with-claude-refusals-and-fallback-pricing.md#rates) lists which categories are billed.

## Categories by model

Each model has its own safeguards. Handle every value, including ones that you haven’t seen from your model.

| Model | Categories |
|----|----|
| Claude Fable 5.2 | All six |
| Claude Opus 5.5 | `cyber`, `cryptanalysis`, `bio`, and `reasoning_extraction`, among others |
| Claude Opus 5 | Fewer than Claude Opus 5.5 |
| Claude Sonnet 5.5, Claude Haiku 5.5 | All but `cryptanalysis` |

## Security and life sciences work

Finding vulnerabilities in source code is allowed, and high-risk dual-use cybersecurity work isn’t. Everyday health and educational questions aren’t affected. If refusals block your organization’s legitimate work, apply to the program for that category.

| Category | Program |
|----|----|
| `cyber` | [Cyber Verification Program](../../21-Account-Support/cyber-verification-program-claude-help-center.md) |
| `bio` | [Life Sciences Verification Program](../../19-Reference/life-sciences-verification-program.md) |

## Cryptography research

On Claude Fable 5.2, Claude Mythos 5.2, and Claude Opus 5.5, a refusal for research aimed at breaking widely used cryptography can have the `cryptanalysis` category. Benign math and cybersecurity work can also trigger it. The safeguard isn’t meant to decline using cryptography in software. The Cyber Verification Program doesn’t lift these refusals.

## Reasoning extraction

A `reasoning_extraction` refusal usually comes from a prompt that asks Claude to put its thinking or reasoning in the output, word for word or in a fixed format:

- A `<thinking>`, `<reasoning>`, or scratchpad section that Claude fills in before it answers
- A `reasoning`, `thinking`, or `trace` field in JSON output or in a tool input
- Claude’s private notes, or a running log of its reasoning
- Reasoning asked for verbatim or in full

The wording can be in a system prompt, a Skill, or a tool description. Earlier assistant turns and examples that show reasoning in tags might also trigger it.

| To get | Ask for |
|----|----|
| Why Claude gave an answer | A short explanation or the evidence behind the result |
| What Claude did | A summary of the actions that it took |
| A view of the reasoning | Adaptive thinking with `thinking: {"type": "adaptive", "display": "summarized"}`, then read the [thinking blocks](build-with-claude-thinking-reference-blocks.md) |

These models might return the category:

- Claude Fable 5.2, Claude Fable 5.1, and Claude Fable 5
- Claude Mythos 5.2, Claude Mythos 5.1, and Claude Mythos 5
- Claude Opus 5.5 and Claude Opus 5
- Claude Sonnet 5.5
- Claude Haiku 5.5

If a reworded request is still declined, [contact support](../../15-Claude-AI-Features/how-to-get-support.md) and include the [request ID](../Endpoints/errors.md#request-id).

## More on refusals and fallback



[Refusals and fallback](build-with-claude-refusals-and-fallback.md)

What a declined request looks like, and how to get an answer from another model.

[Refusals and fallback pricing](build-with-claude-refusals-and-fallback-pricing.md)

Which refusals are billed, and what a retry on another model adds.



[Refusals and fallback troubleshooting](build-with-claude-refusals-and-fallback-troubleshooting.md)

Fixes for empty responses, repeated refusals, and refusals that no fallback retried.

## More reference



[Refusal responses](build-with-claude-refusals-and-fallback-reference-responses.md)

The fields of a refusal, when it arrives, and how it shows in batches, threads, compaction, and Managed Agents.



[Fallback models](build-with-claude-refusals-and-fallback-reference-fallback-models.md)

Which models can take over a refused request, and what to change in the request when they do.



[Fallback with fast mode](build-with-claude-refusals-and-fallback-reference-fast-mode.md)

Which speed a fallback attempt runs at, and what to set for each way of falling back.

## Examples



[Retrying a refused request on another model](build-with-claude-refusals-and-fallback-examples-retrying-a-refused-request-on-another.md)

Detect a refusal in your own code, send the request to a second model, and keep the conversation there.

[PreviousResponses](build-with-claude-refusals-and-fallback-reference-responses.md)[NextFallback models](build-with-claude-refusals-and-fallback-reference-fallback-models.md)
