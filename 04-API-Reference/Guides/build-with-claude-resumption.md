---
title: "Resumable Messages - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/resumption"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-23T06:26:24Z"
tags: ["api"]
---

2.  [Messages API](../../01-Getting-Started/get-started.md)

# Resumable Messages

Continue a long response from where it stopped, with a resumption token.

Feature of  
- [Messages API](build-with-claude-working-with-messages.md)

Status  
Beta

Models  
- All latest models
- [Some other models](#feature-availability)

Platforms  
- All platforms

Header  
- 
  Copy`resumption-2026-10-08`

[Availability details](#feature-availability)[Details](#feature-availability)

Suppose you ask Claude for a 30,000-word guide, and the response reaches its length limit in the middle of a sentence. You want the rest of that guide, not a new one.

Resumable Messages let one assistant turn span several requests. A long response can pause and finish in a later request, so Claude continues its work instead of starting again.

Resumable Messages are in beta. This is a beta feature, provided under your agreement with Anthropic, such as the [Commercial Terms of Service](https://www.anthropic.com/legal/commercial-terms), and the Beta Services section of the [Service Specific Terms](https://www.anthropic.com/legal/service-specific-terms).

## When to use Resumable Messages

Use Resumable Messages when you:

- Need more output in a turn than one request allows
- Need more time for a turn than one request allows
- Have long responses that stop in the middle of a sentence or a tool call

Resumable Messages are intended for long responses, and a short response might not get a resumption token. In that case, follow [The response has no token](build-with-claude-resumption-troubleshooting.md#the-response-has-no-token) in Resumable Messages troubleshooting.

## How Resumable Messages work

When a response stops at `max_tokens`, at the [server timeout](build-with-claude-resumption-requests.md#server-timeout), or with `pause_turn`, the API can pause the turn and return a resumption token. The client can send the complete blocks back with the token, and Claude continues from where it stopped.

The API replays incomplete blocks when you resume, so you don’t send them back. A resuming request can pause too: a turn can take several resuming requests when the output is large compared to `max_tokens` or the server timeout.

## Resume automatically

The SDK can resume for you. Pass `BetaAutoResumeMiddleware` when you create the client, with a limit on the resuming requests of each turn. For requests through `client.beta.messages`, the SDK enables Resumable Messages, sends the beta header, and returns the output of all the requests as one response. Its stream doesn’t repeat the output from before a pause. The API bills each of those requests. The points to check in [Resume a turn](#resume-a-turn) apply too, and [SDK helpers](build-with-claude-resumption-special-cases.md#sdk-helpers) lists the rules.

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
from anthropic import Anthropic, BetaAutoResumeMiddleware

client = Anthropic(middleware=[BetaAutoResumeMiddleware(max_resumes=3)])

with client.beta.messages.stream(
    model="claude-opus-5-6",
    max_tokens=32768,
    messages=[{"role": "user", "content": "Write a 30,000-word guide to SQL indexes."}],
) as stream:
    response = stream.get_final_message()

print(response.stop_details)
```

The response can be unfinished if the turn reaches your limit or gets no token. Check it as [Handle the last response](#handle-the-last-response) describes.

## Resume a turn

Without automatic resuming, send a request that enables Resumable Messages, then send back the token of each paused response until the turn ends. Check these points first, even if the SDK resumes for you:

- **Credentials:** On the Claude API, sign in with the CLI, as [Interactive sign-in](../Other/cli-sdks-libraries-cli-authentication.md#interactive-login) describes. The requests on this page [take their access token from that sign-in](../Other/cli-sdks-libraries-cli-scripting.md#authenticate-curl-requests-with-cli-credentials). [Authentication](../Other/manage-claude-authentication.md) lists other credentials.
- **Cloud platforms:** On a cloud platform, use that platform’s credentials, and read [Cloud platforms](build-with-claude-resumption-requests.md#cloud-platforms) first. Some of its rules prevent a lost token or a higher cost.
- **SDK:** The SDK can [resume automatically](#resume-automatically). If you use the SDK, read [SDK helpers](build-with-claude-resumption-special-cases.md#sdk-helpers) first. Some helpers don’t work with Resumable Messages.
- **Client timeout:** If your client limits the time of a whole request, set that timeout to the [server timeout](build-with-claude-resumption-requests.md#server-timeout) or higher, so that it waits for the response.

### Send the first request

Send the `resumption-2026-10-08` [beta header](../Endpoints/beta-headers.md) and `"resumption": {"type": "enabled"}`, with no token. Stream each request, as you do other [long requests](../Endpoints/errors.md#long-requests). Build each response from its [stream events](build-with-claude-resumption-responses.md#stream-events), and leave a block out of `content` if it closes with `incomplete: true`. With the SDK, read the [final message](build-with-claude-streaming.md#get-the-final-message-without-handling-events) instead. It has the same fields as a response without streaming.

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

with client.beta.messages.stream(
    model="claude-opus-5-6",
    max_tokens=32768,
    messages=[{"role": "user", "content": "Write a 30,000-word guide to SQL indexes."}],
    resumption={"type": "enabled"},
    betas=["resumption-2026-10-08"],
) as stream:
    response = stream.get_final_message()

print(response.stop_details)
```

In this example, the response completes a [`thinking` block](build-with-claude-thinking.md), then reaches `max_tokens` inside a `text` block. Without streaming, the response looks like this:

Paused response



```python
{
  "id": "msg_01XFDUDYJgAACzvnptvVoYEL",
  "type": "message",
  "role": "assistant",
  "content": [{ "type": "thinking", "thinking": "", "signature": "EqQBCgIYAhIM..." }],
  "incomplete_content": [{ "type": "incomplete_text", "text": "An ind", "citations": null }],
  "stop_reason": "max_tokens",
  "stop_details": {
    "type": "max_tokens",
    "resumption": { "type": "available", "token": "Er0BCkYIBxgC..." }
  }
}
```

`content` holds the complete blocks, and `stop_details.resumption` holds the token. `incomplete_content` is for information only, so don’t send its items back in `messages`. [Response fields](build-with-claude-resumption-responses.md#response-fields) describes each field.

### Send the token back

The API bills each request that it serves, retries included, so [set a budget for the turn](build-with-claude-resumption-pricing.md#controlling-spend). While `stop_details.resumption` has the type `available`, repeat these steps:

1.  Add the response’s `content` to one `assistant` message at the end of `messages`. Use the same message for every response of the turn. If no block of the paused turn is complete, leave `messages` as it is. Send a complete `tool_use` block back without a `tool_result`, as [Client tools](build-with-claude-resumption-special-cases.md#client-tools) describes.
2.  Set `resumption.token` to the token of that response. If a response returned a `container`, [send the container ID](build-with-claude-resumption-special-cases.md#server-tools) too.
3.  Send the request again. Change only the [fields that can change](build-with-claude-resumption-requests.md#fields-that-can-change).

If the request fails, see [Resumable Messages troubleshooting](build-with-claude-resumption-troubleshooting.md). A retry can run server tools again.

This example resumes the turn once. To resume again, add the new blocks to the same `assistant` message and use the new token. Where the example shows blocks and a token, use those of your paused response:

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
from anthropic.types.beta import BetaMessageParam

client = anthropic.Anthropic()

messages: list[BetaMessageParam] = [
    {"role": "user", "content": "Write a 30,000-word guide to SQL indexes."}
]

with client.beta.messages.stream(
    model="claude-opus-5-6",
    max_tokens=32768,
    messages=messages,
    resumption={"type": "enabled"},
    betas=["resumption-2026-10-08"],
) as stream:
    paused = stream.get_final_message()

resumption = None
if details := paused.stop_details:
    match details.type:
        case "max_tokens" | "server_timeout" | "pause_turn":
            resumption = details.resumption

if resumption and resumption.type == "available":
    # Add the complete blocks, if any
    if paused.content:
        messages.append({"role": "assistant", "content": paused.content})

    # Send the same request with the token
    with client.beta.messages.stream(
        model="claude-opus-5-6",
        max_tokens=32768,
        messages=messages,
        resumption={"type": "enabled", "token": resumption.token},
        betas=["resumption-2026-10-08"],
    ) as stream:
        resumed = stream.get_final_message()
    print(resumed.stop_details)
```

When a block completes, it arrives in `content` with all of its output from every request. You never join two parts of a block.

## Handle the last response

Stop when `stop_details` has no `available` token. At a stop such as `end_turn` or `tool_use`, it has no `resumption` field at all.

Then, check `stop_reason`. At `tool_use`, `refusal`, `model_context_window_exceeded`, `max_tokens`, `server_timeout`, or `pause_turn`, follow [Stop reasons](build-with-claude-resumption-responses.md#stop-reasons). Don’t run the tool calls of a refused response.

With a value such as `end_turn`, the turn ends. Add this response’s `content` to the same `assistant` message, and send the next `user` message with no token. In the rare case of [`schema_enforcement_failed`](build-with-claude-structured-outputs-troubleshooting.md#schema-enforcement-failed), discard the response instead, and don’t run its tool calls.

If the response stops inside a block, `content` leaves that block out and can be empty. Unless the stop is a `refusal`, you can show that output. Read it from [`incomplete_content`](build-with-claude-resumption-responses.md#response-fields), or from the [stream events](build-with-claude-resumption-responses.md#stream-events) of the block.

## Show a resumed stream

In your display only, skip output that you already showed. The stream of a resuming request sends the incomplete block again from its start and marks that output with `replayed: true`. Build the block itself from every delta, as [Stream events](build-with-claude-resumption-responses.md#stream-events) shows.

## Best practices

- **Set a limit for the turn:** A turn can pause many times, so stop at [your own limit](build-with-claude-resumption-pricing.md#controlling-spend).
- **Keep what a later request needs:** To resume later, keep the request, the complete blocks, the latest `container` ID if there is one, and the last token, which [expires after 24 hours](build-with-claude-resumption-requests.md#token-lifetime-scope-and-size). Keep any incomplete text too, in case you have to [continue without a token](build-with-claude-resumption-troubleshooting.md#the-response-has-no-token).
- **Pause sooner when you need to:** Shorten the [server timeout](build-with-claude-resumption-requests.md#server-timeout) if a request can’t run for 60 minutes.

## Considerations

- **Cost:** Each resuming request counts the earlier output as input, as [Resumable Messages pricing](build-with-claude-resumption-pricing.md) describes.
- **Stops with no token:** Some requests, such as those with a strict tool or an output format, [pause at fewer points](build-with-claude-resumption-requests.md#stops-with-no-token).
- **Other features:** [Resumable Messages with other features](build-with-claude-resumption-special-cases.md) has the rules for tools, message threads, and the Message Batches API. [Refusals and fallback with Resumable Messages](build-with-claude-resumption-refusals.md) has the rules for a refusal and for server-side fallback.

## More on Resumable Messages

[Resumable Messages pricing](build-with-claude-resumption-pricing.md)

See how the requests of a turn are billed.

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

## Related topics



[Streaming messages](build-with-claude-streaming.md)

Read every event type of a stream.



[Handling stop reasons](build-with-claude-handling-stop-reasons.md)

Handle each reason that a response stops.

## Availability

On the Claude API, Claude Opus 4.8 and Claude 5 and later models support Resumable Messages. Earlier models accept the request, but they [can pause only directly after a server tool call or result](build-with-claude-resumption-requests.md#stops-with-no-token). A cloud platform might support fewer models.

Cloud platform  
Cloud platform: Claude API

Claude API

Status  
Beta

API  
- Messages API

Beta header  
- 
  Copy`resumption-2026-10-08`

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.6
- Claude Sonnet 5.6
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1, Mythos 5
- Claude Opus 5.5, Opus 5, Opus 4.8
- Claude Sonnet 5.5, Sonnet 5

Amazon Bedrock

Status  
Beta

API  
- Messages API

Beta header  
- 
  Copy`resumption-2026-10-08`

Latest models  
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1, Mythos 5
- Claude Opus 5.5, Opus 5, Opus 4.8
- Claude Sonnet 5.5, Sonnet 5

Note  
Not available in AWS GovCloud.

Amazon Bedrock (bedrock-runtime)

Status  
Beta

API  
- Messages API

Beta header  
- 
  Copy`resumption-2026-10-08`

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1
- Claude Opus 5.5, Opus 5, Opus 4.8
- Claude Sonnet 5.5, Sonnet 5

Note  
Through InvokeModel only (not Converse). Not available in AWS GovCloud.

Claude Platform on AWS

Status  
Beta

API  
- Messages API

Beta header  
- 
  Copy`resumption-2026-10-08`

Latest models  
- Claude Fable 5.2
- Claude Opus 5.6
- Claude Sonnet 5.6
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Opus 5.5, Opus 5, Opus 4.8
- Claude Sonnet 5.5, Sonnet 5

Claude Models on Google Cloud (Anthropic managed)

Status  
Beta

API  
- Messages API

Beta header  
- 
  Copy`resumption-2026-10-08`

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.6
- Claude Sonnet 5.6
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1, Mythos 5
- Claude Opus 5.5, Opus 5, Opus 4.8
- Claude Sonnet 5.5, Sonnet 5

Claude Models on Google Cloud (Google managed)

Status  
Beta

API  
- Messages API

Beta header  
- 
  Copy`resumption-2026-10-08`

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.6
- Claude Sonnet 5.6
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1, Mythos 5
- Claude Opus 5.5, Opus 5, Opus 4.8
- Claude Sonnet 5.5, Sonnet 5

Microsoft Foundry (hosted on Azure)

Status  
Beta

API  
- Messages API

Beta header  
- 
  Copy`resumption-2026-10-08`

Latest models  
- Claude Sonnet 5.6
- Claude Haiku 5.5

Additional models  
- Claude Opus 5.5, Opus 5, Opus 4.8
- Claude Sonnet 5.5, Sonnet 5

Microsoft Foundry (hosted on Anthropic)

Status  
Beta

API  
- Messages API

Beta header  
- 
  Copy`resumption-2026-10-08`

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.6
- Claude Sonnet 5.6
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1, Mythos 5
- Claude Opus 5.5, Opus 5, Opus 4.8
- Claude Sonnet 5.5, Sonnet 5

### Data handling

Resumable Messages are eligible for [zero data retention (ZDR)](../Other/manage-claude-api-and-data-retention.md). A model’s own [data retention requirements](../Other/manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements) still apply. Under ZDR, a pause adds no retention, because you hold the token. The token is opaque, and its holder can’t read the output in it. Message threads and Message Batches aren’t eligible for ZDR, with or without Resumable Messages.

[PreviousStop reasons](build-with-claude-handling-stop-reasons.md)[NextResumable Messages pricing](build-with-claude-resumption-pricing.md)
