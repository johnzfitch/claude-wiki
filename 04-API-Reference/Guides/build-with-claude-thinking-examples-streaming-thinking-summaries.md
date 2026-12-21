---
title: "Streaming thinking summaries - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/thinking/examples/streaming-thinking-summaries"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-21T06:27:17Z"
tags: ["api"]
---

2.  [Thinking](build-with-claude-thinking.md)
3.  [Examples](build-with-claude-thinking-examples.md)

# Streaming thinking summaries

Show a summary of Claude’s thinking as it arrives, and then the answer.

Feature  
- [Thinking](build-with-claude-thinking.md)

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

[Availability details](build-with-claude-thinking.md#feature-availability)[Details](build-with-claude-thinking.md#feature-availability)

[Thinking](build-with-claude-thinking.md) lets Claude work through a problem before it answers, which can leave a chat window empty for a while. Stream a summary of the thinking to show people what Claude is working on until the answer starts.

## Print thinking and text as they arrive

The request sets `display` to `"summarized"`, and the loop prints `thinking_delta` events apart from `text_delta` events.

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
    "A $120 jacket is 25% off, and I have a $15 coupon. "
    "Sales tax is 8%. Which should the store apply first for "
    "the lowest total, and what do I pay?"
)

with client.messages.stream(
    model="claude-opus-5-5",
    max_tokens=16000,
    thinking={"type": "adaptive", "display": "summarized"},
    messages=[{"role": "user", "content": prompt}],
) as stream:
    for event in stream:
        match event.type:
            case "content_block_start":
                print(f"\n[{event.content_block.type}]")
            case "content_block_delta":
                delta = event.delta
                match delta.type:
                    case "thinking_delta":
                        print(delta.thinking, end="", flush=True)
                    case "text_delta":
                        print(delta.text, end="", flush=True)
```

## Result

The SDK programs print a label when each block starts. The summary here is an illustration.

Output



```
[thinking]
Compare both orders. Discount first gives $75.00, and coupon first gives $78.75. Add 8% tax to the lower one.
[text]
**Apply the 25% discount first, then the $15 coupon.** You'll pay **$81.00**. ...
```

## What you’ll notice

- **The block is optional:** Claude can skip thinking, and the stream then starts with text.
- **Text comes in bursts:** Thinking can arrive in large chunks, with pauses between them.
- **The signature comes last:** To continue the conversation, build the final message with the SDK’s helper so that the signature is kept. [Thinking block streaming](build-with-claude-thinking-reference-blocks.md#streaming), in Thinking blocks, has the event order.

## More on thinking



[Thinking](build-with-claude-thinking.md)

Let Claude reason through a problem before it answers, and choose how much of that reasoning you see.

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

## More examples



[Build an agent that thinks across tool calls](build-with-claude-thinking-examples-think-with-tools-across-turns.md)

Build a small inventory agent that reasons between tool calls and keeps its reasoning from one turn to the next.

[PreviousThinking examples](build-with-claude-thinking-examples.md)[NextThink across tool calls](build-with-claude-thinking-examples-think-with-tools-across-turns.md)
