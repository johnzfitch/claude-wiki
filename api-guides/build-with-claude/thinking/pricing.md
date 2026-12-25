---
title: "Thinking pricing"
source_url: https://platform.claude.com/docs/en/build-with-claude/thinking/pricing
description: "How thinking tokens are billed, where the response reports them, and how to limit what thinking costs."
updated: 2026-12-21
---

# Thinking pricing

## Rates

Thinking has no separate price. The tokens that Claude uses to think are billed as output tokens, whether or not the response shows them. Thinking blocks from earlier turns that stay in the context are billed as input tokens. Writing the summary of the thinking has no charge.

For each model’s token prices, see [Pricing](../../about-claude/pricing.md#model-pricing).

## How usage is counted

`usage.output_tokens` is the number that’s billed for the response. It includes the full thinking, so it doesn’t match the text that you can see. `usage.output_tokens_details.thinking_tokens` is the part of that total that went to thinking.

**Response**

```json
{
  "usage": {
    "input_tokens": 64,
    "output_tokens": 505,
    "output_tokens_details": {
      "thinking_tokens": 163
    }
  }
}
```

* **Display:** The bill is the same for every `display` value. Hiding the text doesn’t lower it.
* **Earlier turns:** A thinking block that stays in the context counts as input at the length of the full thinking, not of its summary. [Blocks kept by model](reference/context-and-caching.md#blocks-kept-by-model), in Thinking context and caching, lists which models keep them.
* **Dropped blocks:** A block that the API strips or drops isn’t billed.
* **System prompt:** While thinking is active, the API adds a system prompt that supports it.
* **Streaming:** `output_tokens_details` arrives only in the final `message_delta` event.
* **Other model calls:** Both counts leave out compaction summaries, advisor calls, and attempts before a fallback. Those are entries in `usage.iterations`, which have no thinking count of their own. See [Count compaction usage](../compaction-on-demand.md#count-compaction-usage), [Advisor tool usage and billing](../../agents-and-tools/tool-use/advisor-tool.md#usage-and-billing), and [Server-side fallback pricing](../refusals-and-fallback/server-side-fallback/pricing.md).
* **Progress updates:** [Progress updates](progress-updates.md) count toward `output_tokens` at their full length and aren’t part of `thinking_tokens`.

## Worked example

Suppose Claude Opus 5.5 gets a 2,000-token prompt, thinks for 3,000 tokens, and writes a 500-token answer. Its rates in USD are $4 per million input tokens and $20 per million output tokens.

| Part | Tokens | Billed as | Cost in USD |
| --- | --- | --- | --- |
| Prompt | 2,000 | Input | $0.008 |
| Thinking | 3,000 | Output | $0.06 |
| Answer | 500 | Output | $0.01 |

Thinking is the largest part of this bill. On the next turn, those 3,000 tokens come back as input, with the prompt and the answer.

## Controlling spend

* **Lower effort:** Claude thinks less often and for less time at a lower [effort](../effort.md) level. Hard tasks can lose quality, so compare levels on your own prompts.
* **Cache the conversation:** [Prompt caching](../prompt-caching.md) bills earlier turns, thinking included, at the cache read rate. Keep the thinking settings the same so that the cache keeps matching.
* **Clear earlier thinking:** [Thinking block clearing](../context-editing.md#thinking-block-clearing) removes blocks from earlier turns. Claude loses that reasoning, and the cache misses from the first cleared block.
* **Cap each request:** `max_tokens` is a hard limit on thinking and text together. A limit that’s too low cuts off the answer, and each request of a tool loop has its own.
* **Pace a whole task:** A [task budget](../task-budgets.md) tells Claude how many tokens an agent loop has. It’s a target and not a cap.

## More on thinking

- [Thinking](../thinking.md): Let Claude reason through a problem before it answers, and choose how much of that reasoning you see.
- [Troubleshooting](../thinking-troubleshooting.md): Fix empty or missing thinking blocks, cut-off answers, lost cache hits, and errors about thinking blocks.
- [FAQ](faq.md): Short answers about what thinking shows, what it costs, and what to store and send back.

## Reference

- [Thinking configuration](reference/configuration.md): The `thinking` field, what each model does with each value, display defaults, and the limits that apply with thinking.
- [Thinking blocks](reference/blocks.md): The thinking and redacted thinking blocks in a response, their summaries and signatures, how they stream, and how to send them back.
- [Thinking with tool use](reference/tool-use.md): How thinking works in a tool loop, with the blocks to send back, changes during a turn, tool choice, and where thinking appears.
- [Thinking context and caching](reference/context-and-caching.md): Which earlier thinking blocks each model keeps, how thinking counts against the context window, and what invalidates the prompt cache.

## Examples

- [Streaming thinking summaries](examples/streaming-thinking-summaries.md): Show a summary of Claude’s thinking as it arrives, and then the answer.
- [Build an agent that thinks across tool calls](examples/think-with-tools-across-turns.md): Build a small inventory agent that reasons between tool calls and keeps its reasoning from one turn to the next.

## Availability

- **Zero data retention:** eligible. Restrictions apply to [Covered Models](../../manage-claude/api-and-data-retention.md#model-specific-data-retention-requirements).
- **Platforms:** Claude API, Amazon Bedrock, Amazon Bedrock (bedrock-runtime), Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed), Claude Models on Google Cloud (Google managed), Microsoft Foundry
- **Models:** `claude-fable-5-2`, `claude-mythos-5-2`, `claude-fable-5-1`, `claude-mythos-5-1`, `claude-fable-5`, `claude-mythos-5`, `claude-mythos-preview`, `claude-opus-5-6`, `claude-opus-5-5`, `claude-opus-5`, `claude-sonnet-5-6`, `claude-sonnet-5-5`, `claude-sonnet-5`, `claude-haiku-5-5`, `claude-haiku-4-5-20251001`, `claude-opus-4-8`, `claude-opus-4-7`, `claude-opus-4-6`, `claude-sonnet-4-6`, `claude-opus-4-5-20251101`
