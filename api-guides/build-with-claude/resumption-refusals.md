---
title: "Refusals and fallback with Resumable Messages"
source_url: https://platform.claude.com/docs/en/build-with-claude/resumption-refusals
description: "Look up how another model takes over a refused turn when the request enables Resumable Messages."
updated: 2026-12-23
---

# Refusals and fallback with Resumable Messages

Suppose Claude writes half of a long report and then refuses to continue.

When Claude refuses a request that enables [Resumable Messages](resumption.md), another model might be able to take over the turn. The resumption token replaces the [fallback credit](fallback-credit.md) token and gives the same credit.

Follow this page at a `refusal` stop or when the request uses server-side fallback. Where this page and [Refusals and fallback](refusals-and-fallback.md) differ, follow this page.

Resumable Messages are in beta. This is a beta feature, provided under your agreement with Anthropic, such as the [Commercial Terms of Service](../../company/legal/commercial-terms.md), and the Beta Services section of the [Service Specific Terms](../../company/legal/service-specific-terms.md).

## Retry on another model

Don’t run tool calls from a refused response. `stop_details.resumption` says whether another model can take over the turn:

**stop_details of a refusal**

```json
{
  "type": "refusal",
  "category": "cyber",
  "explanation": "This request was declined because it could enable cyber harm.",
  "resumption": { "type": "available_on_other_model", "token": "Er0BCkYIBxgC..." }
}
```

If the type is `available_on_other_model`, send the request again within 5 minutes with these changes:

1. Set `resumption.token` to the token.
2. Set `model` to a [model that a fallback credit retry allows](refusals-and-fallback/reference/fallback-models.md#permitted-fallback-models), and leave `fallbacks` out.
3. Choose what `messages` holds:

| `messages` | What the other model does |
| --- | --- |
| Ends in all the complete blocks of the turn, including those of the refused response | Takes over the turn. The response opens with a `fallback` block. Add the response’s `content` to the same `assistant` message, and follow [Fallback blocks](#fallback-blocks). |
| Has none of them, or no block completed | Starts again, and server tools can run again. Discard those blocks, and send `container` as the first request of the turn did. |

These rules apply to both choices:

* The other model never sees the incomplete block, so remove it from your display.
* Apart from `resumption`, the request can also change the fields that a fallback credit retry can change. The “Can change” and “Can be removed, not added” rows of [Fields that must match](fallback-credit/redemption.md#fields-that-must-match) list them.
* On a message thread, send the full conversation in a new create request or without `thread`.

For the token’s limits and errors, see [Token lifetime, scope, and size](resumption-requests.md#token-lifetime-scope-and-size), [Message Batches](resumption-special-cases.md#message-batches), and [Resumable Messages errors](resumption-troubleshooting.md#errors).

If the type is `unavailable`, [continue without a token](resumption-troubleshooting.md#the-response-has-no-token). If you start again on another model, you get no fallback credit.

The type is always `unavailable` when Claude refuses a request that [resumes a turn](resumption.md#resume-a-turn) paused at `max_tokens` or the [server timeout](resumption-requests.md#server-timeout). In that case, start the turn again.

## Server-side fallback

When a request uses [server-side fallback](refusals-and-fallback/server-side-fallback.md) and enables Resumable Messages, these rules apply:

* The complete blocks of the model that refused stay in `content`. An incomplete block doesn’t, so remove it from your display.
* In a stream, leave out any block that closes with `incomplete: true`. The `fallback` block then takes that block’s `index`.
* A refusal inside a tool call can fall back.
* To resume a paused turn, keep `model` and `fallbacks` the same. The model that paused continues the turn, even if it’s the fallback model.
* A resuming request doesn’t fall back. If Claude refuses it, start the turn again. If the turn paused at `pause_turn`, you might be able to [retry on another model](#retry-on-another-model) instead.
* A message thread doesn’t store a response from the fallback model. If that response pauses, resume with its token and the full conversation, as [Thread errors](resumption-special-cases.md#thread-errors) describes. When the turn ends, follow [Use fallbacks with a thread](message-threads.md#use-fallbacks-with-a-thread).

After a fallback, follow [Fallback blocks](#fallback-blocks).

## Fallback blocks

The other model sees text from the refused output only if a tool result comes after that text. It starts any other text again after the `fallback` block. Remove the earlier copy from your display, but not from `messages`.

Send every complete block back as you received it, and keep the `resumption-2026-10-08` beta header on later requests. The API skips each tool call with no result that comes before a `fallback` block in the same `assistant` message. Don’t run a skipped call.

## More on Resumable Messages

- [Resumable Messages](resumption.md): Decide whether to use Resumable Messages, and resume a turn.
- [Resumable Messages pricing](resumption-pricing.md): See how the requests of a turn are billed.
- [Resumable Messages troubleshooting](resumption-troubleshooting.md): Continue a turn that has no token, or fix a request that fails.

## More reference

- [Resumable Messages requests and limits](resumption-requests.md): Fields that can change, token lifetime and size, and stops with no token.
- [Resumable Messages responses and streams](resumption-responses.md): Response fields, stop reasons, and stream events.
- [Resumable Messages with other features](resumption-special-cases.md): Rules for the SDK, tools, message threads, and the Message Batches API.

## Availability

- **Status:** beta (beta header `resumption-2026-10-08`)
- **Platforms:** Claude API (beta), Claude Platform on AWS (beta), Claude Models on Google Cloud (Anthropic managed) (beta), Claude Models on Google Cloud (Google managed) (beta), Microsoft Foundry (beta), Amazon Bedrock (beta), Amazon Bedrock (bedrock-runtime) (beta)
  - Amazon Bedrock (beta): Not available in AWS GovCloud.
  - Amazon Bedrock (bedrock-runtime) (beta): Through InvokeModel only (not Converse). Not available in AWS GovCloud.
- **Models:** `claude-fable-5-2`, `claude-mythos-5-2`, `claude-fable-5-1`, `claude-mythos-5-1`, `claude-fable-5`, `claude-mythos-5`, `claude-opus-5-6`, `claude-opus-5-5`, `claude-opus-5`, `claude-sonnet-5-6`, `claude-sonnet-5-5`, `claude-sonnet-5`, `claude-haiku-5-5`, `claude-opus-4-8`
