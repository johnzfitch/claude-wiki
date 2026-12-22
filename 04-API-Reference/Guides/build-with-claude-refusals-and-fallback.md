---
title: "Refusals and fallback - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-22T06:27:42Z"
tags: ["agents", "api"]
---

# Refusals and fallback

What a declined request looks like, and how to get an answer from another model.

Request declined200 OK

{

"stop_reason": "refusal"

}

Models  
- All latest models
- [Some other models](#feature-availability)

APIs  
- Messages API
- Managed AgentsBeta

Platforms  
- All platforms

[Availability details](#feature-availability)[Details](#feature-availability)

/claude-api add refusal handling and fallback to this project, as this page⁠ describes

Add to my projectAdd

claude.ai/codeWeb



Safety classifiers are checks that run on requests and responses. When one declines a request, the response is a refusal: a normal response with no answer or only part of one. Your app needs to detect the refusal and can usually get an answer by falling back to another model.

## When refusals and fallback affect you

Refusals and fallback matter when you:

- Get a successful response with no answer or an answer that stops partway
- Send work in security, life sciences, machine learning, or math, where benign requests can be declined
- Ask Claude to write out its reasoning in the response
- Want users to get an answer when the first model declines

## What refusals and fallback do

A refusal ends the response before any output or partway through it. The HTTP status is still 200, so error handlers and automatic retries don’t catch it. When the request falls under a named policy area, such as cyber harm, the response says which.

Fallback sends the same request to another model. Each model has its own safeguards, so another one can usually answer. The answer then comes from that model, which might be less capable.

## What you’ll see

A refusal has `stop_reason` set to `refusal`, and `stop_details` explains it. The `category` and `explanation` fields can be `null`.

Response



```python
{
  "id": "msg_01XFDUDYJgAACzvnptvVoYEL",
  "type": "message",
  "role": "assistant",
  "model": "claude-opus-5-5",
  "content": [],
  "stop_reason": "refusal",
  "stop_sequence": null,
  "stop_details": {
    "type": "refusal",
    "category": "cyber",
    "explanation": "This request was declined because it could enable cyber harm."
  },
  "usage": { "input_tokens": 412, "output_tokens": 0 }
}
```

## What to do

Check `stop_reason` before you read the content. On a refusal, discard any partial output and show the explanation or a message of your own.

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

response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=1024,
    messages=[
        {
            "role": "user",
            "content": "How do I prevent buffer overflows in C?",
        }
    ],
)

if response.stop_reason == "refusal":
    details = response.stop_details
    explanation = details.explanation if details else None
    print(explanation or "This request was declined.")
else:
    for block in response.content:
        if block.type == "text":
            print(block.text)
```

Then, pick how to retry on another model. The same model usually declines the same request again.^([1](#user-content-fn-haiku))

| Approach | Use when | Trade-off |
|----|----|----|
| [Server-side fallback](build-with-claude-refusals-and-fallback-server-side-fallback.md) | You want the API to retry inside one request | It’s in beta, and you can name only permitted models |
| [Client-side fallback](build-with-claude-refusals-and-fallback-client-side-fallback.md) | You use the SDK and want one setting on the client | It’s in beta, and each retry is another request |
| [Your own retry](build-with-claude-refusals-and-fallback-examples-retrying-a-refused-request-on-another.md) | You need custom logic | You write it, and you redeem [fallback credit](build-with-claude-fallback-credit.md) to avoid paying for a second cache write |

A refusal with the category `reasoning_extraction` needs a different prompt, not a different model. [Reasoning extraction](build-with-claude-refusals-and-fallback-reference-categories.md#reasoning-extraction) lists what to ask for instead. When you stream, also handle [streaming refusals](../Test-Evaluate/test-and-evaluate-strengthen-guardrails-handle-streaming-refusals.md), which can come after text is on screen.

## Managed Agents

In Managed Agents, a refusal ends the agent’s turn, and the session goes idle. Treat the turn as refused when the idle event’s `stop_reason` or `stop_details` has the type `refusal`. [Refusal responses](build-with-claude-refusals-and-fallback-reference-responses.md#managed-agents) has the rules.

## Best practices

- **Count refusals separately:** Error rates don’t include them. Log each refusal and each response that a fallback model served, then alert on the gap between the two counts.
- **Cover every request path:** Retry handlers, background workers, subagents, and model calls inside your tools each need their own fallback.
- **Set fallback on the request:** A shared flag or cached setting can drift and leave a request uncovered, with no error.

## Considerations

- **Cost:** A refusal partway through is billed. [Refusals and fallback pricing](build-with-claude-refusals-and-fallback-pricing.md) lists the categories that are also billed before any output.
- **Rate limits:** A refused request counts against your [rate limits](../Endpoints/rate-limits.md), whether or not it’s billed.
- **Earlier reasoning:** A fallback model usually can’t read the first model’s [thinking](build-with-claude-thinking.md). [Fallback models](build-with-claude-refusals-and-fallback-reference-fallback-models.md#thinking-blocks) says what to send.
- **Other declines:** An answer that declines in ordinary text doesn’t trigger fallback. [Kinds of decline](build-with-claude-refusals-and-fallback-reference-responses.md#kinds-of-decline) compares them.
- **AI research:** A refusal with the category `frontier_llm` means that the request might involve work that could speed up frontier AI development. Adjacent AI research work can also trigger this category. [Refusal categories](build-with-claude-refusals-and-fallback-reference-categories.md) says how to handle it.
- **Math research:** Claude Opus 5.6 and Claude Sonnet 5.6 can refuse research in math and theoretical computer science. [Math research refusals](build-with-claude-refusals-and-fallback-reference-categories.md#math-research-refusals) has the areas.
- **Schemas:** A request with a schema can get a refusal with no fallback attempt. [Structured outputs and strict tool use](build-with-claude-refusals-and-fallback-server-side-fallback-responses.md#structured-outputs-and-strict-tool-use) lists the cases.

## More on refusals and fallback

[Refusals and fallback pricing](build-with-claude-refusals-and-fallback-pricing.md)

Which refusals are billed, and what a retry on another model adds.



[Refusals and fallback troubleshooting](build-with-claude-refusals-and-fallback-troubleshooting.md)

Fixes for empty responses, repeated refusals, and refusals that no fallback retried.

## Reference



[Refusal responses](build-with-claude-refusals-and-fallback-reference-responses.md)

The fields of a refusal, when it arrives, and how it shows in batches, threads, compaction, and Managed Agents.



[Refusal categories](build-with-claude-refusals-and-fallback-reference-categories.md)

What each value of the refusal category covers, which models return it, and how to handle it.



[Fallback models](build-with-claude-refusals-and-fallback-reference-fallback-models.md)

Which models can take over a refused request, and what to change in the request when they do.



[Fallback with fast mode](build-with-claude-refusals-and-fallback-reference-fast-mode.md)

Which speed a fallback attempt runs at, and what to set for each way of falling back.

## Examples



[Retrying a refused request on another model](build-with-claude-refusals-and-fallback-examples-retrying-a-refused-request-on-another.md)

Detect a refusal in your own code, send the request to a second model, and keep the conversation there.

## Learn more



[Classifier fallback and billing for Claude Fable 5](https://platform.claude.com/cookbook/fable-5-fallback-billing-guide)

Detect a refused request and fall back to another model, on the server or in the SDK.

## Related topics



[Stop reasons and fallback](build-with-claude-handling-stop-reasons.md)

Find out why a Messages API response ended, and what your code does next.

## Footnotes

1.  On Claude Haiku 5.5, only client-side fallback and your own retry work, and a refusal has no fallback credit. For what each model allows, see [Permitted fallback models](build-with-claude-refusals-and-fallback-reference-fallback-models.md#permitted-fallback-models). [↩](#user-content-fnref-haiku)

## Availability

Cloud platform  
Cloud platform: Claude API

Claude API

Messages API  
- Claude Fable 5.2, Fable 5.1, Fable 5
- Claude Mythos 5.2, Mythos 5.1, Mythos 5
- Claude Opus 5.6, Opus 5.5, Opus 5
- Claude Sonnet 5.6, Sonnet 5.5
- Claude Haiku 5.5

Managed Agents  
Beta

- Claude Fable 5.2, Fable 5.1, Fable 5
- Claude Opus 5.6, Opus 5.5, Opus 5
- Claude Sonnet 5.6, Sonnet 5.5
- Claude Haiku 5.5

Amazon Bedrock

API  
- Messages API

Latest models  
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1, Mythos 5
- Claude Opus 5.5, Opus 5
- Claude Sonnet 5.5

Amazon Bedrock (bedrock-runtime)

API  
- Messages API

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.6
- Claude Sonnet 5.6
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1
- Claude Opus 5.5, Opus 5
- Claude Sonnet 5.5

Claude Platform on AWS

APIs  
- Messages API
- Managed AgentsBeta

Latest models  
- Claude Fable 5.2
- Claude Opus 5.6
- Claude Sonnet 5.6
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Opus 5.5, Opus 5
- Claude Sonnet 5.5

Claude Models on Google Cloud (Anthropic managed)

API  
- Messages API

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.6
- Claude Sonnet 5.6
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1, Mythos 5
- Claude Opus 5.5, Opus 5
- Claude Sonnet 5.5

Claude Models on Google Cloud (Google managed)

API  
- Messages API

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.6
- Claude Sonnet 5.6
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1, Mythos 5
- Claude Opus 5.5, Opus 5
- Claude Sonnet 5.5

Microsoft Foundry (hosted on Azure)

API  
- Messages API

Latest models  
- Claude Sonnet 5.6
- Claude Haiku 5.5

Additional models  
- Claude Opus 5.5, Opus 5
- Claude Sonnet 5.5

Microsoft Foundry (hosted on Anthropic)

API  
- Messages API

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.6
- Claude Sonnet 5.6
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1, Mythos 5
- Claude Opus 5.5, Opus 5
- Claude Sonnet 5.5

[PreviousPDF support](build-with-claude-pdf-support.md)[NextStreaming refusals](../Test-Evaluate/test-and-evaluate-strengthen-guardrails-handle-streaming-refusals.md)
