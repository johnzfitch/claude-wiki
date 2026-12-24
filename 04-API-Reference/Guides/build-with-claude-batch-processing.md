---
title: "Batch processing - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/batch-processing"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-22T06:27:55Z"
tags: ["api", "rag"]
---

# Batch processing

Process large volumes of Messages requests asynchronously with the Message Batches API, cutting costs by 50 percent and increasing throughput.

Batch in progress50% off

Feature of  
- [Messages API](build-with-claude-working-with-messages.md)

Models  
- All models

APIs  
- Messages API
- Managed Agents

Platforms  
- Claude API
- Claude Platform on AWS
- Google CloudAnthropic managed

ZDR  
- Not eligible

HIPAA  
- Not eligible

Pricing  
- [See rates](#pricing)

[Availability details](#feature-availability)[Details](#feature-availability)

Batch processing is a powerful approach for handling large volumes of requests efficiently. Instead of processing requests one at a time with immediate responses, batch processing allows you to submit multiple requests together for asynchronous processing. This pattern is particularly useful when:

- You need to process large volumes of data
- Immediate responses are not required
- You want to optimize for cost efficiency
- You’re running large-scale evaluations or analyses

The Message Batches API implements this pattern.

# Message Batches API

The Message Batches API is a powerful, cost-effective way to asynchronously process large volumes of [Messages](../Endpoints/messages-create.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. requests. This approach is well-suited to tasks that do not require immediate responses, with most batches finishing in less than 1 hour while reducing costs by 50 percent and increasing throughput.

You can [explore the API reference directly](../Endpoints/messages-batches-create.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return., in addition to this guide.

## How the Message Batches API works

When you send a request to the Message Batches API:

1.  The system creates a new Message Batch with the provided Messages requests.
2.  The batch is then processed asynchronously, with each request handled independently.
3.  You can poll for the status of the batch and retrieve results when processing has ended for all requests.

This is especially useful for bulk operations that don’t require immediate results, such as:

- Large-scale evaluations: Process thousands of test cases efficiently.
- Content moderation: Analyze large volumes of user-generated content asynchronously.
- Data analysis: Generate insights or summaries for large datasets.
- Bulk content generation: Create large amounts of text for various purposes (for example, product descriptions, article summaries).

### Batch limitations

- A Message Batch is limited to either 100,000 Message requests or 256 MB in size, whichever is reached first.
- The system processes each batch as fast as possible, with most batches completing within 1 hour. You can access batch results when all messages have completed or after 24 hours, whichever comes first. Batches expire if processing does not complete within 24 hours.
- Batch results are available for 29 days after creation. After that, you can still view the batch, but its results are no longer available for download.
- Batches are scoped to a [Workspace in the Claude Console](../Other/platform-claude-com-settings-users.md). You can view all batches (and their results) that were created within the Workspace your request runs in.
- Rate limits apply to both Batches API HTTP requests and the number of requests within a batch waiting to be processed. See [Message Batches API rate limits](../Endpoints/rate-limits.md#message-batches-api). Additionally, processing might be slowed down based on current demand and your request volume. In that case, you might see more requests expiring after 24 hours.
- Because of high throughput and concurrent processing, batches might go slightly over the [spend limit](../Other/manage-claude-workspaces.md#setting-workspace-limits) configured in the Claude Console for your Workspace.
- Each batched request must have [`max_tokens`](../Endpoints/messages-create.md#create.max_tokens)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. of at least `1`. `max_tokens: 0` ([cache pre-warming](build-with-claude-prompt-caching.md#pre-warming-the-cache)) is not supported inside a batch, because an ephemeral cache entry written during batch processing would likely expire before the follow-up request runs.

### Supported models

All [active models](../../20-Models/about-claude-models-overview.md) support the Message Batches API.

### What can be batched

Almost any request you can make to the Messages API can be included in a batch. This includes:

- Vision
- Tool use, including all [server tools](../Agents-Tools/agents-and-tools-tool-use-server-tools.md) (web search, web fetch, code execution, MCP connectors, advisor, and tool search)
- System messages
- Multi-turn conversations
- Extended thinking
- Most beta features

Because each request in the batch is processed independently, you can mix different types of requests within a single batch.

A small number of Messages API parameters are **not** supported in batch requests. Including any of these returns a validation error:

| Parameter | Why |
|----|----|
| `stream: true` | Batch results come back as a single file, not a stream. |
| `speed` ([Fast mode](build-with-claude-fast-mode.md)) | Fast mode tunes synchronous latency, which doesn’t apply to asynchronous batch processing. |
| `fallbacks` ([Server-side fallback](build-with-claude-refusals-and-fallback-server-side-fallback.md)) | Server-side fallback doesn’t apply to batches. To retry refused requests, see [Retrying refused batch requests](build-with-claude-refusals-and-fallback-examples-retrying-refused-batch-requests.md). |
| `max_tokens: 0` | See [Batch limitations](#batch-limitations). |
| `status` on a `tool_result` block and the `wait_20261101` tool ([Async tools](../Agents-Tools/agents-and-tools-tool-use-async-tools.md)) | Async tools aren’t available in batch requests. |

Because batches can take longer than 5 minutes to process, consider using the [1-hour cache duration](build-with-claude-prompt-caching.md#1-hour-cache-duration) with prompt caching for better cache hit rates when processing batches with shared context.

## Pricing

The Batches API offers significant cost savings. All usage is charged at 50 percent of the standard API prices.

[TABLE]

## How to use the Message Batches API

### Prepare and create your batch

A Message Batch is composed of a list of requests to create a Message. The shape of an individual request comprises:

- A unique [`custom_id`](../Endpoints/messages-batches-create.md#create.requests.custom_id)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. for identifying the Messages request. Must be 1 to 64 characters and contain only alphanumeric characters, hyphens, and underscores (matching `^[a-zA-Z0-9_-]{1,64}$`).
- A [`params`](../Endpoints/messages-batches-create.md#create.requests.params)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. object with the standard [Messages API](../Endpoints/messages-create.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. parameters

You can [create a batch](../Endpoints/messages-batches-create.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. by passing this list into the `requests` parameter:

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
from anthropic.types.message_create_params import MessageCreateParamsNonStreaming
from anthropic.types.messages.batch_create_params import Request

client = anthropic.Anthropic()

message_batch = client.messages.batches.create(
    requests=[
        Request(
            custom_id="my-first-request",
            params=MessageCreateParamsNonStreaming(
                model="claude-opus-5-6",
                max_tokens=1024,
                messages=[
                    {
                        "role": "user",
                        "content": "Hello, world",
                    }
                ],
            ),
        ),
        Request(
            custom_id="my-second-request",
            params=MessageCreateParamsNonStreaming(
                model="claude-opus-5-6",
                max_tokens=1024,
                messages=[
                    {
                        "role": "user",
                        "content": "Hi again, friend",
                    }
                ],
            ),
        ),
    ]
)

print(message_batch)
```

In this example, two separate requests are batched together for asynchronous processing. Each request has a unique `custom_id` and contains the standard parameters you’d use for a Messages API call.



**Test your batch requests with the Messages API**

The API validates the `params` object of each message request asynchronously, and returns validation errors when processing of the entire batch has ended. To check that you build your input correctly, verify your request shape with the [Messages API](../Endpoints/messages-create.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. first.

When a batch is first created, the response has a processing status of `in_progress`.

Output



```python
{
  "id": "msgbatch_01HkcTjaV5uDC8jWR4ZsDV8d",
  "type": "message_batch",
  "processing_status": "in_progress",
  "request_counts": {
    "processing": 2,
    "succeeded": 0,
    "errored": 0,
    "canceled": 0,
    "expired": 0
  },
  "ended_at": null,
  "created_at": "2024-09-24T18:37:24.100435Z",
  "expires_at": "2024-09-25T18:37:24.100435Z",
  "cancel_initiated_at": null,
  "results_url": null
}
```

### Tracking your batch

The Message Batch’s [`processing_status`](../Endpoints/messages-batches-retrieve.md#message_batch.processing_status)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. field indicates the stage of processing the batch is in. It starts as `in_progress`, then updates to `ended` once all the requests in the batch have finished processing, and results are ready. You can monitor the state of your batch by visiting the [Console](https://platform.claude.com/workspaces/default/messages/batches), or using the retrieval endpoint.

#### [Retrieve a Message Batch](../Endpoints/messages-batches-retrieve.md)

GET/v1/messages/batches/{message_batch_id}

This endpoint is idempotent and can be used to poll for Message Batch completion. To access the results of a Message Batch, make a request to the `results_url` field in the response.

##### Path parameters `message_batch_id`

message_batch_id: string

ID of the Message Batch.

##### Headers `anthropic-version` `anthropic-workspace-id`



"anthropic-version": optional string

The version of the Claude API you want to use.

Read more about versioning and our version history [here](../Endpoints/versioning.md).



"anthropic-workspace-id": optional string

Optional header to select the Workspace for this request. The value is a Workspace ID (for example, `wrkspc_011CZkZaBF1tNoB5wlCeusgy`).

Only needed for credentials that can act on more than one Workspace. A credential that belongs to a specific Workspace may omit it; if sent, it must match that Workspace.

##### Returns `type` `id` `archived_at` `cancel_initiated_at` `created_at` `ended_at` +4 more



MessageBatch object{ type: "message_batch", id, archived_at, 7 more }

#### Polling for Message Batch completion

To poll a Message Batch, you’ll need its `id`, which is provided in the response when creating a batch or by listing batches. You can implement a polling loop that checks the batch status periodically until processing has ended:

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
import time

client = anthropic.Anthropic()

MESSAGE_BATCH_ID = "msgbatch_01HkcTjaV5uDC8jWR4ZsDV8d"

message_batch = None
while True:
    message_batch = client.messages.batches.retrieve(MESSAGE_BATCH_ID)
    if message_batch.processing_status == "ended":
        break

    print(f"Batch {MESSAGE_BATCH_ID} is still processing...")
    time.sleep(60)
print(message_batch)
```

### Listing all Message Batches

You can list all Message Batches in your Workspace using the [list endpoint](../Endpoints/messages-batches-list.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return.. Results are paginated. The SDK fetches additional pages as needed:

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

# Automatically fetches more pages as needed.
for message_batch in client.messages.batches.list(limit=20):
    print(message_batch)
```

### Retrieving batch results

Once batch processing has ended, each Messages request in the batch has a result. There are four result types:

| Result type | Description |
|----|----|
| `succeeded` | Request was successful. Includes the message result. |
| `errored` | Request encountered an error and a message was not created. Possible errors include invalid requests and internal server errors. You aren’t billed for these requests. |
| `canceled` | User canceled the batch before this request could be sent to the model. You aren’t billed for these requests. |
| `expired` | Batch reached its 24-hour expiration before this request could be sent to the model. You aren’t billed for these requests. |

On [models later than Claude 5.5](build-with-claude-structured-outputs-later-models.md), a request whose [output never matches its schema](build-with-claude-structured-outputs-output-that-never-matches.md) has the result type `succeeded`, with `stop_reason: "schema_enforcement_failed"`. Check the stop reason before you use a result. You’re billed for the request. You can send it again, but it can fail the same way.

The batch’s `request_counts` object counts the requests still processing and the requests with each result type.



request_counts: [MessageBatchRequestCounts](https://platform.claude.com/docs/en/api/http/messages/batches#message_batch_request_counts) { canceled, errored, expired, 2 more }

Tallies requests within the Message Batch, categorized by their status.

Requests start as `processing` and move to one of the other statuses only once processing of the entire batch ends. The sum of all values always matches the total number of requests in the batch.



canceled: number

Number of requests in the Message Batch that have been canceled.

This is zero until processing of the entire Message Batch has ended.

default0



errored: number

Number of requests in the Message Batch that encountered an error.

This is zero until processing of the entire Message Batch has ended.

default0



expired: number

Number of requests in the Message Batch that have expired.

This is zero until processing of the entire Message Batch has ended.

default0



processing: number

Number of requests in the Message Batch that are processing.

default0



succeeded: number

Number of requests in the Message Batch that have completed successfully.

This is zero until processing of the entire Message Batch has ended.

default0

Results of the batch are available for download at the [`results_url`](../Endpoints/messages-batches-retrieve.md#message_batch.results_url)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. property on the Message Batch and, if your organization’s permissions allow, in the Console. Because the results can be large, [stream results](../Endpoints/messages-batches-results.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. back rather than download them all at once.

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

# Stream results file in memory-efficient chunks, processing one at a time
for result in client.messages.batches.results(
    "msgbatch_01HkcTjaV5uDC8jWR4ZsDV8d",
):
    outcome = result.result
    match outcome.type:
        case "succeeded":
            print(f"Success! {result.custom_id}")
        case "errored":
            if outcome.error.error.type == "invalid_request_error":
                # Request body must be fixed before re-sending request
                print(f"Validation error {result.custom_id}")
            else:
                # Request can be retried directly
                print(f"Server error {result.custom_id}")
        case "expired":
            print(f"Request expired {result.custom_id}")
```

The results are in `.jsonl` format, where each line is a valid JSON object representing the result of a single request in the Message Batch. For each streamed result, you can do something different depending on its `custom_id` and result type. Here is an example set of results:

.jsonl file



```python
{"custom_id":"my-second-request","result":{"type":"succeeded","message":{"id":"msg_014VwiXbi91y3JMjcpyGBHX5","type":"message","role":"assistant","model":"claude-opus-5-6","content":[{"type":"text","text":"Hello again! It's nice to see you. How can I assist you today? Is there anything specific you'd like to chat about or any questions you have?"}],"stop_reason":"end_turn","stop_sequence":null,"usage":{"input_tokens":11,"output_tokens":36}}}}
{"custom_id":"my-first-request","result":{"type":"succeeded","message":{"id":"msg_01FqfsLoHwgeFbguDgpz48m7","type":"message","role":"assistant","model":"claude-opus-5-6","content":[{"type":"text","text":"Hello! How can I assist you today? Feel free to ask me any questions or let me know if there's anything you'd like to chat about."}],"stop_reason":"end_turn","stop_sequence":null,"usage":{"input_tokens":10,"output_tokens":34}}}}
```

If your result has an error, its `result.error` will be set to the standard [error shape](../Endpoints/errors.md#error-shapes).

Batch results use the API version of the request that created the batch.



**Batch results might not match input order**

Batch results can be returned in any order, and might not match the ordering of requests when the batch was created. In the preceding example, the result for the second batch request is returned before the first. To correctly match results with their corresponding requests, always use the `custom_id` field.

### Canceling a Message Batch

You can cancel a Message Batch that is currently processing using the [cancel endpoint](../Endpoints/messages-batches-cancel.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return.. Immediately after cancellation, a batch’s `processing_status` is `canceling`. You can use the same polling technique described earlier to wait until cancellation is finalized. Canceled batches end up with a status of `ended` and might contain partial results for requests that were processed before cancellation.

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

MESSAGE_BATCH_ID = "msgbatch_01HkcTjaV5uDC8jWR4ZsDV8d"

message_batch = client.messages.batches.cancel(
    MESSAGE_BATCH_ID,
)
print(message_batch)
```

The response shows the batch in a `canceling` state:

Output



```python
{
  "id": "msgbatch_013Zva2CMHLNnXjNJJKqJ2EF",
  "type": "message_batch",
  "processing_status": "canceling",
  "request_counts": {
    "processing": 2,
    "succeeded": 0,
    "errored": 0,
    "canceled": 0,
    "expired": 0
  },
  "ended_at": null,
  "created_at": "2024-09-24T18:37:24.100435Z",
  "expires_at": "2024-09-25T18:37:24.100435Z",
  "cancel_initiated_at": "2024-09-24T18:39:03.114875Z",
  "results_url": null
}
```

### Using prompt caching with Message Batches

The Message Batches API supports prompt caching, allowing you to potentially reduce costs and processing time for batch requests. The pricing discounts from prompt caching and Message Batches can stack, providing even greater cost savings when both features are used together. However, because batch requests are processed asynchronously and concurrently, cache hits are provided on a best-effort basis. Users typically experience cache hit rates ranging from 30 percent to 98 percent, depending on their traffic patterns.

To maximize the likelihood of cache hits in your batch requests:

1.  Include identical `cache_control` blocks in every Message request within your batch.
2.  Maintain a steady stream of requests to prevent cache entries from expiring after their 5-minute lifetime.
3.  Structure your requests to share as much cached content as possible.

Example of implementing prompt caching in a batch:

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
from anthropic.types.message_create_params import MessageCreateParamsNonStreaming
from anthropic.types.messages.batch_create_params import Request

client = anthropic.Anthropic()

message_batch = client.messages.batches.create(
    requests=[
        Request(
            custom_id="my-first-request",
            params=MessageCreateParamsNonStreaming(
                model="claude-opus-5-6",
                max_tokens=1024,
                system=[
                    {
                        "type": "text",
                        "text": "You are an AI assistant tasked with analyzing literary works. Your goal is to provide insightful commentary on themes, characters, and writing style.\n",
                    },
                    {
                        "type": "text",
                        "text": "<the entire contents of Pride and Prejudice>",
                        "cache_control": {"type": "ephemeral"},
                    },
                ],
                messages=[
                    {
                        "role": "user",
                        "content": "Analyze the major themes in Pride and Prejudice.",
                    }
                ],
            ),
        ),
        Request(
            custom_id="my-second-request",
            params=MessageCreateParamsNonStreaming(
                model="claude-opus-5-6",
                max_tokens=1024,
                system=[
                    {
                        "type": "text",
                        "text": "You are an AI assistant tasked with analyzing literary works. Your goal is to provide insightful commentary on themes, characters, and writing style.\n",
                    },
                    {
                        "type": "text",
                        "text": "<the entire contents of Pride and Prejudice>",
                        "cache_control": {"type": "ephemeral"},
                    },
                ],
                messages=[
                    {
                        "role": "user",
                        "content": "Write a summary of Pride and Prejudice.",
                    }
                ],
            ),
        ),
    ]
)
```

In this example, both requests in the batch include identical system messages and the full text of Pride and Prejudice marked with `cache_control` to increase the likelihood of cache hits.

### Server tools and the agentic loop

All [server tools](../Agents-Tools/agents-and-tools-tool-use-server-tools.md) (web search, web fetch, code execution, MCP connectors, advisor, and tool search) work in batch requests. The batch worker runs the same server-side agentic loop as the synchronous Messages API.

Because there is no open connection to maintain, the batch loop can run **more iterations in a turn** than a synchronous request before it returns `stop_reason: "pause_turn"`. If a batch result comes back with `pause_turn`, the turn did not complete; you can continue it by submitting the paused assistant content in a follow-up request (batch or synchronous) exactly as shown in the [pause_turn continuation pattern](../Agents-Tools/agents-and-tools-tool-use-server-tools.md#the-server-side-loop-and-pause-turn).

The batch worker additionally throttles `web_search` for each organization so that highly concurrent batch processing does not exhaust your organization’s web-search rate limit. The batch retries throttled requests automatically; you don’t need to handle this yourself, but very large web-search batches might take longer to complete.

### Extended output (beta)

Use extended output for long single-turn responses, such as book-length drafts, technical documentation, exhaustive data extraction, large code scaffolds, and long reasoning chains. Send the `output-300k-2026-03-24` beta header to raise a batch request’s `max_tokens` cap from 128,000 to 300,000.

Extended output works only on the Message Batches API. Use a model that has a batches ceiling in the [output limits table](build-with-claude-thinking-reference-configuration.md#output-limit). On Claude Opus 5.6 and Claude Sonnet 5.6, a request for more than 128,000 output tokens fails, even with the header. You might not see the error until the batch ends.

The following example requests extended output from Claude Opus 5.5:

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
from anthropic.types.beta.message_create_params import MessageCreateParamsNonStreaming
from anthropic.types.beta.messages.batch_create_params import Request

client = anthropic.Anthropic()

message_batch = client.beta.messages.batches.create(
    betas=["output-300k-2026-03-24"],
    requests=[
        Request(
            custom_id="long-form-request",
            params=MessageCreateParamsNonStreaming(
                model="claude-opus-5-5",
                max_tokens=300_000,
                messages=[
                    {
                        "role": "user",
                        "content": "Write a comprehensive technical guide to building distributed systems, covering architecture patterns, consistency models, fault tolerance, and operational best practices.",
                    }
                ],
            ),
        ),
    ],
)

print(message_batch)
```

A single 300,000-token response can take over an hour, so plan your batches around the 24-hour processing window. Standard [batch pricing](#pricing) applies.

### Best practices for effective batching

To use the Batches API effectively:

- Monitor batch processing status regularly and implement appropriate retry logic for failed requests.
- Use meaningful `custom_id` values to easily match results with requests, because order is not guaranteed.
- Consider breaking very large datasets into multiple batches for better manageability.
- Dry run a single request shape with the Messages API to avoid validation errors.

### Troubleshooting common issues

If experiencing unexpected behavior:

- Verify that the total batch request size doesn’t exceed 256 MB. If the request size is too large, you might get a 413 `request_too_large` error.
- Check that you’re using [supported models](#supported-models) for all requests in the batch.
- Ensure each request in the batch has a unique `custom_id`.
- Ensure that it has been less than 29 days since batch `created_at` (not processing `ended_at`) time. After 29 days, results are no longer available for download.
- Confirm that the batch has not been canceled.

Note that the failure of one request in a batch does not affect the processing of other requests.

## Batch storage and privacy

- **Workspace isolation:** Batches are isolated within the Workspace they are created in. They can only be accessed by API requests in that same Workspace, or users with permission to view Workspace batches in the Console.

- **Result availability:** Batch results are available for 29 days after the batch is created, allowing ample time for retrieval and processing.

## FAQ

### How long does it take for a batch to process?

Batches might take up to 24 hours for processing, but many complete sooner. Actual processing time depends on the size of the batch, current demand, and your request volume. It is possible for a batch to expire and not complete within 24 hours.

### Is the Batches API available for all models?

See [Supported models](#supported-models) for the list of supported models.

### Can I use the Message Batches API with other API features?

Yes, the Message Batches API supports nearly all features available in the Messages API, including most beta features. A small number of parameters (`stream`, `speed`, `fallbacks`, and `max_tokens: 0`) are not supported. [Async tools](../Agents-Tools/agents-and-tools-tool-use-async-tools.md) aren’t available either. See [What can be batched](#what-can-be-batched) for the full list.

### How does the Message Batches API affect pricing?

The Message Batches API offers a 50 percent discount on all usage compared to standard API prices. This applies to input tokens, output tokens, and any special tokens. For more on pricing, visit [Pricing](../../17-Billing-Plans/pricing.md#anthropic-api).

### Can I update a batch after it’s been submitted?

No, once a batch has been submitted, it cannot be modified. If you need to make changes, cancel the current batch and submit a new one. Note that cancellation might not take immediate effect.

### Are there Message Batches API rate limits and do they interact with the Messages API rate limits?

The Message Batches API has HTTP requests-based rate limits in addition to limits on the number of requests in need of processing. See [Message Batches API rate limits](../Endpoints/rate-limits.md#message-batches-api). Usage of the Batches API does not affect rate limits in the Messages API.

### How do I handle errors in my batch requests?

When you retrieve the results, each request has a `result` field indicating whether it `succeeded`, `errored`, was `canceled`, or `expired`. For `errored` results, additional error information is provided. View the error response object in the [API reference](../Endpoints/messages-batches-create.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return..

### How does the Message Batches API handle privacy and data separation?

The Message Batches API is designed with strong privacy and data separation measures:

1.  Batches and their results are isolated within the Workspace in which they were created. This means they can only be accessed by API requests in that same Workspace.
2.  Each request within a batch is processed independently, with no data leakage between requests.
3.  Results are only available for a limited time (29 days), and follow Anthropic’s [data retention policy](../../13-Enterprise-Admin/how-long-do-you-store-personal-data.md).
4.  Downloading batch results in the Console can be disabled on the organization level or on a per-workspace basis.

### Can I use prompt caching in the Message Batches API?

Yes, it is possible to use prompt caching with the Message Batches API. However, because asynchronous batch requests can be processed concurrently and in any order, cache hits are provided on a best-effort basis.

## Availability

Cloud platform  
Cloud platform: Claude API

Availability requirements for Batch processing are the same across all supported platforms.

Claude API

APIs  
- Messages API

- Managed Agents

Models  
- All models

Claude Platform on AWS

APIs  
- Messages API

- Managed Agents

Models  
- All models

Claude Models on Google Cloud (Anthropic managed)

APIs  
- Messages API

- Managed Agents

Models  
- All models

### Data handling

[Data handling overview](../Other/manage-claude-api-and-data-retention.md#feature-eligibility)

Endpoints  
- `/v1/messages/batches`

Zero data retention  
Not eligible29-day retention; async storage required. [Learn more](build-with-claude-batch-processing.md#data-retention)

HIPAA  
Not eligible

Batch processing stores request and response data for up to 29 days after batch creation. You can delete a message batch at any time after processing using the [`DELETE /v1/messages/batches/{batch_id}`](../Endpoints/messages-batches-delete.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. endpoint. To delete an in-progress batch, cancel it first. Asynchronous processing requires server-side storage of both inputs and outputs until batch completion and result retrieval.

## Next steps



[Search results](build-with-claude-search-results.md)

Get natural citations for RAG applications by providing search results with source attribution.



[Prompt caching](build-with-claude-prompt-caching.md)

Reduce cost and latency by caching prompt prefixes shared across requests in a batch.

[PreviousCache diagnostics](build-with-claude-cache-diagnostics.md)[NextToken counting](build-with-claude-token-counting.md)
