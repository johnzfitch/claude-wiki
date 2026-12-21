---
title: "Fallback credit pricing - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/fallback-credit/pricing"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-21T06:27:25Z"
tags: ["api"]
---

2.  [Refusals and fallback](build-with-claude-refusals-and-fallback.md)
3.  [Fallback credit](build-with-claude-fallback-credit.md)

# Fallback credit pricing

What the credit takes off a retry’s bill, and where the response shows it.

Feature  
- [Fallback credit](build-with-claude-fallback-credit.md)

Feature of  
- [Classifier refusals](build-with-claude-refusals-and-fallback.md)

Status  
Beta

Models  
- Claude Fable 5.2Includes Mythos
- Claude Opus 5.5
- Claude Sonnet 5.5
- [Some other models](build-with-claude-fallback-credit.md#feature-availability)

APIs  
- Messages API
- Managed Agents

Platforms  
- All platforms

Header  
- [Varies](build-with-claude-fallback-credit.md#feature-availability)

[Availability details](build-with-claude-fallback-credit.md#feature-availability)[Details](build-with-claude-fallback-credit.md#feature-availability)

## Rates

Fallback credit has no charge. On the retry, the tokens that the refused request read from its cache are billed at the fallback model’s cache read price, not its write price. Everything else is billed at the usual [model prices](../../17-Billing-Plans/about-claude-pricing.md#model-pricing).

## How usage is counted

The credit moves tokens between two fields of the retry’s `usage`. `cache_creation_input_tokens` is lower, and `cache_read_input_tokens` is higher by the same amount. Only the bill changes: the cache is still written, so the next turn on that model can read it.

- The amount is measured on the prompt as the fallback model counts it and never exceeds what the refused request read from its cache.
- The amount can be zero on a redeemed token, such as when the fallback model’s cache already holds the prompt.
- The credit values the cache at the 5-minute write price.
- A partial response that you send back is billed as normal input.
- The credit doesn’t refund the refusal or server tools that ran before it. [Refusals and fallback pricing](build-with-claude-refusals-and-fallback-pricing.md) says which refusals are billed.
- A rejected retry isn’t billed. A retry that was served at the normal price is never credited later.

## Worked example

Suppose a request reads 100,000 tokens from Claude Opus 5.5’s cache and is refused. You retry on Claude Opus 4.8, where the prompt has the same count. Prices are in USD.

| Retry | Cached tokens billed as | Cost of those tokens |
|----|----|----|
| No token | 5-minute cache writes, at \$6.25 per million | \$0.625 |
| With the token | Cache reads, at \$0.50 per million | \$0.05 |

## Controlling spend

- **Send the beta on every request that might be refused:** A refusal has a token only when its request had the beta.
- **Retry within 5 minutes:** After that, the token expires and the retry pays the write price.
- **Continue when you can:** The fallback model writes only the rest of the answer, and finished server tools aren’t billed again.
- **Watch best-effort retries:** They succeed at the normal price when the token fails. Log `usage.fallback_credit.status.reason` to find the cause.

## More on fallback credit



[Fallback credit](build-with-claude-fallback-credit.md)

Retry a refused request on another model without paying to cache the conversation twice.



[Fallback credit troubleshooting](build-with-claude-fallback-credit-troubleshooting.md)

Fixes for a missing token, a credit that didn’t apply, and each error that a retry can return.

## Reference



[Fallback credit redemption](build-with-claude-fallback-credit-redemption.md)

When a refusal has a credit token, what a retry must match, and how each mode and platform handles it.

## Examples



[Recovering from a rejected fallback credit retry](build-with-claude-refusals-and-fallback-examples-recovering-from-a-rejected-fallback.md)

Step down through simpler retries when the API rejects a credit token, without running server tools twice.
