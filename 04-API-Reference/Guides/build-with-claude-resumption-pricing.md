---
title: "Resumable Messages pricing - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/resumption-pricing"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-23T06:25:37Z"
tags: ["api"]
---

2.  [Messages API](../../01-Getting-Started/get-started.md)
3.  [Resumable Messages](build-with-claude-resumption.md)

# Resumable Messages pricing

See how the API bills the requests of a resumed turn, and how to limit what a turn costs.

Feature  
- [Resumable Messages](build-with-claude-resumption.md)

Feature of  
- [Messages API](build-with-claude-working-with-messages.md)

Status  
Beta

Models  
- All latest models
- [Some other models](build-with-claude-resumption.md#feature-availability)

Platforms  
- All platforms

Header  
- 
  Copy`resumption-2026-10-08`

[Availability details](build-with-claude-resumption.md#feature-availability)[Details](build-with-claude-resumption.md#feature-availability)

## Rates

With [Resumable Messages](build-with-claude-resumption.md), the API bills each request of the turn that it serves, retries included. [Model pricing](../../17-Billing-Plans/about-claude-pricing.md#model-pricing) lists the rates of each model. For a cloud platform, see [Cloud platform pricing](../../17-Billing-Plans/about-claude-pricing.md#cloud-platform-pricing).

Resumable Messages are in beta. This is a beta feature, provided under your agreement with Anthropic, such as the [Commercial Terms of Service](https://www.anthropic.com/legal/commercial-terms), and the Beta Services section of the [Service Specific Terms](https://www.anthropic.com/legal/service-specific-terms).

## How usage is counted

- **Output:** No output counts toward `output_tokens` twice. If another model [starts refused text again](build-with-claude-resumption-refusals.md#fallback-blocks), you pay for the output of both models.
- **Input:** On a resuming request, the earlier output that the model sees is billed as input. The incomplete block counts toward `input_tokens`.
- **Prompt caching:** With [prompt caching](build-with-claude-prompt-caching.md), complete blocks up to a cache breakpoint count as cache writes or cache reads. A 5-minute cache can expire during a long response, and the resuming request then writes the prompt to the cache again.
- **A growing prompt:** Earlier output can trigger [long context pricing](../../17-Billing-Plans/about-claude-pricing.md#long-context-pricing) on some models, or leave the last cache write outside the [lookback window](build-with-claude-prompt-caching.md#how-automatic-prefix-checking-works) and cause another write.

## Controlling spend

If you resume every pause, add up `usage` and stop at your own limit for the turn. `max_tokens`, `server_timeout_minutes`, and a server tool’s `max_uses` limit only one request. If the SDK [resumes automatically](build-with-claude-resumption.md#resume-automatically), set its limit on resuming requests.

## More on Resumable Messages



[Resumable Messages](build-with-claude-resumption.md)

Decide whether to use Resumable Messages, and resume a turn.



[Resumable Messages troubleshooting](build-with-claude-resumption-troubleshooting.md)

Continue a turn that has no token, or fix a request that fails.

## Reference



[Resumable Messages requests and limits](build-with-claude-resumption-requests.md)

Fields that can change, token lifetime and size, and stops with no token.



[Resumable Messages responses and streams](build-with-claude-resumption-responses.md)

Response fields, stop reasons, and stream events.



[Resumable Messages with other features](build-with-claude-resumption-special-cases.md)

Rules for the SDK, tools, message threads, and the Message Batches API.



[Refusals and fallback with Resumable Messages](build-with-claude-resumption-refusals.md)

How another model takes over a refused turn.

[PreviousResumable Messages](build-with-claude-resumption.md)[NextRequests and limits](build-with-claude-resumption-requests.md)
