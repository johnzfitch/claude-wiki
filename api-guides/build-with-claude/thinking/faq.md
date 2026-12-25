---
title: "Thinking FAQ"
source_url: https://platform.claude.com/docs/en/build-with-claude/thinking/faq
description: "Short answers about what thinking shows, what it costs, and what to store and send back."
updated: 2026-12-21
---

# Thinking FAQ

## Is the text in a thinking block what Claude actually thought?

No, it’s a summary. A different model writes it from Claude’s full thinking, and it keeps the key ideas. No `display` value returns the raw thinking. In the rare case that you need it, [contact Anthropic sales](mailto:sales@anthropic.com).

## Does hiding thinking make a response cheaper or faster?

Faster in a stream, but not cheaper. You pay for the full thinking with any `display` value. With `"omitted"`, the API sends no thinking text ahead of a streamed answer, so the answer can start sooner.

## Does Claude think on every request?

No. With [adaptive thinking](adaptive.md), Claude determines for each request whether to think. One conversation can have turns with thinking and turns without it. Claude Fable 5.2 thinks before almost every reply at `high` effort and higher.

## Does thinking make every answer better?

No. Thinking helps most when the answer depends on steps, as in math, coding, analysis, and agent work. A lookup or a short label gains little, and Claude thinks little about those. Thinking adds no facts that Claude lacks.

## Do I still need to ask Claude to think step by step?

No. Start without that instruction, because thinking already does the work. If answers are shallow, raise [effort](../effort.md) first. Then, [steer thinking from the prompt](adaptive.md#steer-thinking-from-the-prompt).

## Do I have to store thinking blocks and send them back?

Yes, during a tool loop. In other turns, it’s recommended, because the models that keep earlier blocks use that reasoning. [Send thinking blocks back](reference/blocks.md#send-thinking-blocks-back), in Thinking blocks, has the rules.

## Can I send thinking blocks to another model or platform?

Yes, send them unchanged. The API drops a block that the model can’t read and doesn’t bill it. [Switch models and back](../preserved-thinking.md#switch-models-and-back) says which switches keep the reasoning.

## How is thinking different from effort?

Thinking is the work that Claude does before it answers. [Effort](../effort.md) sets how many tokens Claude spends on the whole response, which includes how often and how deeply it thinks. `adaptive` is a thinking type, not an effort level.

## More on thinking

- [Thinking](../thinking.md): Let Claude reason through a problem before it answers, and choose how much of that reasoning you see.
- [Pricing](pricing.md): How thinking tokens are billed, where the response reports them, and how to limit what thinking costs.
- [Troubleshooting](../thinking-troubleshooting.md): Fix empty or missing thinking blocks, cut-off answers, lost cache hits, and errors about thinking blocks.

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
