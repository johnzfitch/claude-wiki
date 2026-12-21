---
title: "Fallback credit redemption - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/fallback-credit/redemption"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-21T06:27:14Z"
tags: ["api"]
---

2.  [Refusals and fallback](build-with-claude-refusals-and-fallback-reference.md)

# Fallback credit redemption

When a refusal has a credit token, what a retry must match, and how each mode and platform handles it.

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

## Betas

Send one of these on the request that might be refused and one on the retry. They don’t have to be the same. The outcome is the `usage.fallback_credit` object.

| Beta | Token fields on a refusal | Object form and outcome |
|----|----|----|
| `fallback-credit-2026-07-01` | Yes | Yes |
| `fallback-credit-2026-06-01` | Yes | No |
| `server-side-fallback-2026-07-01` | Yes | No |
| `server-side-fallback-2026-06-01` | Yes | No |

Amazon Bedrock and Claude Models on Google Cloud (Google managed) return a 400 error for `server-side-fallback-2026-07-01`.

## When a refusal has a token

`stop_details.fallback_credit_token` has a value only when all of these hold. Otherwise, it and `fallback_has_prefill_claim` are `null`.

- The model supports [fallback credit](build-with-claude-fallback-credit.md#feature-availability).
- The request read tokens from the cache or produced output that another model can continue.
- The request isn’t part of a batch.

In a stream, both fields arrive in the final `message_delta`. A token from partial output alone lets the retry continue and credits nothing. A retry that’s refused too can return a new token.

## The token field



fallback_credit_token: optional string or [BetaFallbackCreditTokenParam](../Endpoints/platform-claude-com-http-beta-messages.md#beta_fallback_credit_token_param) or null

⁠



The `fallback_credit_token` from a prior refusal's `stop_details`.

When a preceding request was refused and returned a `fallback_credit_token`, pass that code here on the retry to have the retry's cache-creation tokens for the prefix that was warm on the refused model billed at the cache-read rate. Must be redeemed by the same organization and workspace, with the same request body (optionally extended by one appended `assistant` message whose content is the partial text — with any trailing whitespace stripped from the final text block — and paired server-tool blocks streamed before the refusal; the appended-assistant form is not available for requests with `output_format` set or forced `tool_choice`), on an eligible fallback model, on the same platform, and within 5 minutes of the refusal; a mismatch is a 400. A token minted mid-server-tool-loop whose partial content was continuable may only be redeemed with the appended-assistant form — if an exact-body retry is rejected with a 400 saying the token must be redeemed by continuing the partial response, retry with the appended-assistant form instead.

When the appended-assistant form is used on a model that otherwise disallows assistant-turn prefill, this token also authorizes that one prefill.

One of the following:

string



BetaFallbackCreditTokenParam object{ token, mode }

Object form of `fallback_credit_token`: the token plus a redemption mode.

Requires `anthropic-beta: fallback-credit-2026-07-01`; without that header the field accepts the bare string only. The bare string and the mode-less object are equivalent (both select `strict`), so wrapping an existing token changes nothing by itself.



token: string

The opaque `fallback_credit_token` from a prior refusal's `stop_details` — the same string the bare-string form carries.

minLength1

maxLength2048



mode: optional "strict" or "best_effort"

How a failing token affects the retry. `strict` (the default, and the bare-string behavior): a failing redemption is a 400 and the retry is not served. `best_effort`: the retry is served either way — a token-layer failure no longer rejects the request; the retry proceeds at normal price and the outcome is reported on the response's `usage.fallback_credit`. Two failures stay hard in both modes: a malformed token, and combining `fallback_credit_token` with `fallbacks`.

One of the following:

"strict"

"best_effort"

## Retry forms



fallback_has_prefill_claim: boolean or null

⁠



Whether the accompanying `fallback_credit_token` may be redeemed with the appended-assistant retry form. Only set when `fallback_credit_token` is present.

`true`: retry by resending the same request body plus one appended `assistant` message whose content is this response's `content` with any trailing whitespace stripped from the final text block and unpaired `tool_use` blocks omitted (the same appended-turn shape described on `fallback_credit_token`), with the token attached. `false`: retry by resending the original request body unchanged, with the token attached — the appended-assistant form is not available for this refusal (no continuable partial content, or the request uses `output_format` or a `tool_choice` that forces tool use). One exception: when the request used `output_format` or a forced `tool_choice` and the refusal arrived after server tools (including MCP connector tools) had already executed, the token may not be redeemable by either retry form; if the exact-body retry is then rejected with a 400 saying the token must be redeemed by continuing the partial response, discard the token and retry without it.

Advisory: if an appended-assistant retry is rejected with a 400 despite `true`, fall back to resending the original request body with the token.

- With `true`, the unchanged request also redeems, unless server or MCP tools ran before the refusal.
- `output_format` stands for `output_config.format` too, and a forced `tool_choice` has the type `any` or `tool`.
- The field can be missing while the token has a value. [Cloud platforms](#cloud-platforms) says where, and which form to send.
- Thinking stays on for a continued response only when the partial output ended with a server or MCP tool result. Otherwise, the model resumes the text directly.

### Content to send back

When the token can continue the response, `content` holds only the model’s output, and the explanation is in `stop_details.explanation`. Make these changes, in order:

1.  Leave out each client `tool_use` block that has no `tool_result`.
2.  Leave out a `fallback` block from an earlier server-side fallback. To keep it in place, send a `server-side-fallback` beta, which the block needs.
3.  If the last block is `text`, strip its trailing whitespace.

## Fields that must match

The API compares the parsed requests, so key order and whitespace don’t matter.

| Rule | Fields |
|----|----|
| Must match | `system`, `messages`, `tools`, `tool_choice`, `thinking`, `cache_control`, `output_config`, `mcp_servers`, `context_management`, and `container` |
| Can change | `model`, `max_tokens`, `stop_sequences`, `stream`, `metadata`, `service_tier` |
| Can be removed, not added | `speed: "fast"`. It can stay only where the fallback model has fast mode |
| Must be removed | `fallbacks` |

- Don’t remove `thinking`, `redacted_thinking`, or `connector_text` blocks from earlier turns. The API handles them.
- On the Claude API, Claude Platform on AWS, and Microsoft Foundry, the retry can change, add, or remove the top-level `output_config.effort`, unless the token came from a message thread or the retry also has to leave out `thinking` or `output_config.task_budget`.
- If the refused request left out `thinking`, the retry can send `{"type": "disabled"}`, unless it also leaves out a field under the next rule.
- A token from a request with `server-side-fallback-2026-07-01` also lets the retry leave out `thinking`, `output_config.effort`, or `output_config.task_budget` when the fallback model rejects that value. Remove the field. Don’t substitute a value.
- With any other token, a setting that the fallback model rejects leaves no valid retry, apart from effort and speed. Retry without the token.

### Betas that must match

Send the same betas on both requests. Don’t add or drop one because of the model. These are exempt:

- `server-side-fallback` and `fallback-credit` betas. The retry still needs one of them.
- `fast-mode-2026-02-01`, on the Claude API. On Claude Models on Google Cloud (Google managed), the retry must leave it out.
- `thinking-binding-controls-2026-08-01`, except on Amazon Bedrock and Claude Models on Google Cloud (Google managed).

`context-1m-2025-08-07` has no effect on models whose context window is 1M tokens, so leave it off both requests.

## Redemption modes

|  | `strict` | `best_effort` |
|----|----|----|
| A token check fails | 400 error, and nothing is billed | The retry is served at the normal price |
| Redemption is unavailable | 529 error | The retry is served at the normal price |
| The token must continue the response, and the retry doesn’t | 400 error | Served, so server tools run and are billed again |
| A continued response whose token fails | 400 error | 400 error on models that reject prefill |

Besides the two failures that `mode` lists, a continued response for a request that can’t be continued returns a 400 error in both modes.

## Outcome



BetaFallbackCreditUsage object{ status }

Outcome of the `fallback_credit_token` presented on this request.



status: [BetaFallbackCreditRedeemed](../Endpoints/platform-claude-com-http-beta-messages.md#beta_fallback_credit_redeemed) or [BetaFallbackCreditNotApplied](../Endpoints/platform-claude-com-http-beta-messages.md#beta_fallback_credit_not_applied)

Whether the fallback-credit reprice was applied to this response's billing.

A union discriminated on `type`. `redeemed`: the retry is billed as if the conversation had been on the retry model all along — including when the resulting shift is zero because there was nothing to move. `not_applied`: no reprice was applied; the arm's `reason` says why.

One of the following:



BetaFallbackCreditRedeemed object{ type: "redeemed" }

The reprice was applied: the retry is billed as if the conversation had been on the retry model all along.



type: "redeemed"

defaultredeemed



BetaFallbackCreditNotApplied object{ type: "not_applied", reason, remove_to_redeem }

No reprice was applied; `reason` says why.

In a stream, the object arrives in `message_start` and again in the final `message_delta`. It describes that response only.

| `reason` | Meaning | To redeem within the 5 minutes |
|----|----|----|
| `body_mismatch` | A field, a message, or a beta differs from the refused request | Restore it or leave out the assistant message that you added |
| `variant_fields_present` | The fallback model doesn’t accept some settings | Remove the fields in `remove_to_redeem` |
| `continuation_only` | Server tools ran, and the retry didn’t continue the response | Add the refused `content` |
| `invalid_target_model` | The model isn’t a permitted fallback model for this refusal | Use a [permitted one](build-with-claude-refusals-and-fallback-reference-fallback-models.md#permitted-fallback-models) |
| `wrong_organization`, `wrong_workspace`, `wrong_platform` | The token was issued somewhere else | Retry from where the refusal came |
| `temporarily_unavailable` | The token couldn’t be checked | Send the same request again |
| `expired` | The 5 minutes have passed, or a single-use token can’t be used | Not possible |
| `reprice_unavailable`, `not_enabled` | The request was served with no credit. These two appear in either mode | Nothing to change |
| `continuation_excluded` | Not returned, because that case is a 400 error in both modes | Nothing to handle |

## Scope and lifetime

| Limit | Value | At the limit |
|----|----|----|
| Lifetime | 5 minutes from the refusal | 400 error, or `expired` |
| Scope | The organization and workspace that got the refusal | 400 error, or `wrong_organization` or `wrong_workspace` |
| Uses | Any number within the lifetime. 1 for a token from a message thread | 400 error, or `expired` |

Outside message threads, a token is stateless: the API stores nothing about it. No endpoint reads or revokes a token. Token counting rejects the field.

## Message threads

With [message threads](build-with-claude-message-threads.md), a refused request returns a single-use token. Retry with a request that creates a thread or uses none. Send the whole conversation with the `system` and `tools` in effect. A continue request can’t redeem a token. A failure such as a timeout can use up the token without saying so.

## Cloud platforms

| Platform | Difference |
|----|----|
| Amazon Bedrock | The token is bound to your caller identity and redeems only with the unchanged request |
| Claude Models on Google Cloud (Google managed) | The token is bound to your caller identity and redeems only with the unchanged request |
| Microsoft Foundry | The token is bound to the organization and workspace, as on the Claude API |

On these platforms, `fallback_has_prefill_claim` can be missing while the token has a value. On Microsoft Foundry, try continuing the response first, then the unchanged request. On the other two, send the unchanged request. A token from Amazon Bedrock or Claude Models on Google Cloud (Google managed) redeems only on the platform that issued it.

## More on fallback credit



[Fallback credit](build-with-claude-fallback-credit.md)

Retry a refused request on another model without paying to cache the conversation twice.

[Fallback credit pricing](build-with-claude-fallback-credit-pricing.md)

What the credit takes off a retry’s bill, and where the response shows it.



[Fallback credit troubleshooting](build-with-claude-fallback-credit-troubleshooting.md)

Fixes for a missing token, a credit that didn’t apply, and each error that a retry can return.

## Examples



[Recovering from a rejected fallback credit retry](build-with-claude-refusals-and-fallback-examples-recovering-from-a-rejected-fallback.md)

Step down through simpler retries when the API rejects a credit token, without running server tools twice.

[PreviousClient-side fallback reference](build-with-claude-refusals-and-fallback-client-side-fallback-reference.md)
