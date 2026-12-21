---
title: "Comparing effort levels - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/thinking/examples/comparing-effort-levels"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-21T06:27:05Z"
tags: ["api"]
---

2.  [Thinking](build-with-claude-thinking.md)
3.  [Examples](build-with-claude-thinking-examples.md)

# Comparing effort levels

Send one prompt at every effort level and compare tokens and time.

Feature  
- [Effort](build-with-claude-effort.md)

Models  
- All latest models
- [Some other models](build-with-claude-effort.md#feature-availability)

APIs  
- Messages API
- Managed Agents

Platforms  
- All platforms

ZDR  
- Eligible

HIPAA  
- Eligible

[Availability details](build-with-claude-effort.md#feature-availability)[Details](build-with-claude-effort.md#feature-availability)

[Effort](build-with-claude-effort.md) sets how many tokens Claude spends on a response, and each model is calibrated differently. Run a sweep when you adopt a model or tune a route. Replace the prompt with real requests from your app and read the answers too.

## Loop over the levels

The program changes only `effort` and prints output tokens, thinking tokens, and time for each level.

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
    "A team of 6 engineers runs a monolith with 40 deploys a "
    "week. Should they split it into microservices? Give a "
    "recommendation in under 200 words."
)

for effort in ("low", "medium", "high", "xhigh", "max"):
    started = time.monotonic()
    response = client.messages.create(
        model="claude-opus-5-5",
        max_tokens=16000,
        output_config={"effort": effort},
        messages=[{"role": "user", "content": prompt}],
    )
    seconds = time.monotonic() - started
    details = response.usage.output_tokens_details
    thinking = details.thinking_tokens if details else 0
    output = response.usage.output_tokens
    print(f"{effort}: {output} output, {thinking} thinking, {seconds:.1f}s")
```

## Result

These counts are the range from three runs on Claude Opus 5.5. Yours depend on the prompt and the model.

| Level    | Output tokens | Thinking tokens |
|----------|---------------|-----------------|
| `low`    | 468–495       | 14–16           |
| `medium` | 540–569       | 77–97           |
| `high`   | 450–578       | 19–116          |
| `xhigh`  | 655–722       | 234–275         |
| `max`    | 3,352–6,835   | 2,958–6,427     |

## What you’ll notice

- **Thinking carries the difference:** The visible reply stayed at about 400–480 tokens at every level, because the prompt set its length.
- **Runs vary:** One run at `high` used less thinking than any run at `medium`. Use many prompts and compare averages.
- **The top level costs much more:** `max` used about 5–10 times the output tokens of `xhigh` here. Use it only where you measure a gain.
- **Levels differ by model:** Remove any level that your model lacks. [Models that support `max` and `xhigh`](build-with-claude-effort.md#models-that-support-max-and-xhigh), in Effort, lists them.

[PreviousRemind a quiet agent](build-with-claude-thinking-examples-reminding-a-quiet-agent-to-send-progress-updates.md)[NextRead a tool loop](build-with-claude-thinking-examples-reading-the-requests-of-a-tool-loop.md)
