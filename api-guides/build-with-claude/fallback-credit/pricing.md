---
title: "Fallback credit pricing"
source_url: https://platform.claude.com/docs/en/build-with-claude/fallback-credit/pricing
description: "What the credit takes off a retry's bill, and where the response shows it."
updated: 2026-12-21
---

# Fallback credit pricing

## Rates

Fallback credit has no charge. On the retry, the tokens that the refused request read from its cache are billed at the fallback model’s cache read price, not its write price. Everything else is billed at the usual [model prices](../../about-claude/pricing.md#model-pricing).

## How usage is counted

The credit moves tokens between two fields of the retry’s `usage`. `cache_creation_input_tokens` is lower, and `cache_read_input_tokens` is higher by the same amount. Only the bill changes: the cache is still written, so the next turn on that model can read it.

* The amount is measured on the prompt as the fallback model counts it and never exceeds what the refused request read from its cache.
* The amount can be zero on a redeemed token, such as when the fallback model’s cache already holds the prompt.
* The credit values the cache at the 5-minute write price.
* A partial response that you send back is billed as normal input.
* The credit doesn’t refund the refusal or server tools that ran before it. [Refusals and fallback pricing](../refusals-and-fallback/pricing.md) says which refusals are billed.
* A rejected retry isn’t billed. A retry that was served at the normal price is never credited later.

## Worked example

Suppose a request reads 100,000 tokens from Claude Opus 5.5’s cache and is refused. You retry on Claude Opus 4.8, where the prompt has the same count. Prices are in USD.

| Retry | Cached tokens billed as | Cost of those tokens |
| --- | --- | --- |
| No token | 5-minute cache writes, at $6.25 per million | $0.625 |
| With the token | Cache reads, at $0.50 per million | $0.05 |

## Controlling spend

* **Send the beta on every request that might be refused:** A refusal has a token only when its request had the beta.
* **Retry within 5 minutes:** After that, the token expires and the retry pays the write price.
* **Continue when you can:** The fallback model writes only the rest of the answer, and finished server tools aren’t billed again.
* **Watch best-effort retries:** They succeed at the normal price when the token fails. Log `usage.fallback_credit.status.reason` to find the cause.

## More on fallback credit

- [Fallback credit](../fallback-credit.md): Retry a refused request on another model without paying to cache the conversation twice.
- [Fallback credit troubleshooting](troubleshooting.md): Fixes for a missing token, a credit that didn’t apply, and each error that a retry can return.

## Reference

- [Fallback credit redemption](redemption.md): When a refusal has a credit token, what a retry must match, and how each mode and platform handles it.

## Examples

- [Recovering from a rejected fallback credit retry](../refusals-and-fallback/examples/recovering-rejected-fallback-credit.md): Step down through simpler retries when the API rejects a credit token, without running server tools twice.

## Availability

- **Status:** beta (beta header `fallback-credit-2026-07-01`)
- **Platforms:** Claude API (beta), Claude Platform on AWS (beta), Claude Models on Google Cloud (Anthropic managed) (beta), Microsoft Foundry (beta), Amazon Bedrock (beta), Amazon Bedrock (bedrock-runtime) (beta), Claude Models on Google Cloud (Google managed) (beta)
  - Amazon Bedrock (beta), Amazon Bedrock (bedrock-runtime) (beta), Claude Models on Google Cloud (Google managed) (beta): On Claude Models on Google Cloud (Google managed) and Amazon Bedrock, the token is bound to your caller identity (there are no workspaces).
- **Models:** `claude-fable-5-2`, `claude-mythos-5-2`, `claude-fable-5-1`, `claude-mythos-5-1`, `claude-fable-5`, `claude-opus-5-6`, `claude-opus-5-5`, `claude-opus-5`, `claude-sonnet-5-6`, `claude-sonnet-5-5`
