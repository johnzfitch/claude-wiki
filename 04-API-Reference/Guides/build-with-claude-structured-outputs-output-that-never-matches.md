---
title: "Handling output that never matches a schema - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/structured-outputs/output-that-never-matches"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-22T06:28:32Z"
tags: ["api", "sdk"]
---

2.  [Structured outputs](build-with-claude-structured-outputs.md)

# Handling output that never matches a schema

Detect the schema_enforcement_failed stop reason, recover from it, and test your handling.

Feature  
- [Structured outputs](build-with-claude-structured-outputs.md)

Feature of  
- [Messages API](build-with-claude-working-with-messages.md)

Models  
- All models

APIs  
- Messages API
- Managed Agents

Platforms  
- All platforms

ZDR  
- Eligible[With conditions](build-with-claude-structured-outputs.md#feature-data-handling)

HIPAA  
- Eligible

[Availability details](build-with-claude-structured-outputs.md#feature-availability)[Details](build-with-claude-structured-outputs.md#feature-availability)

With [structured outputs](build-with-claude-structured-outputs.md) on [models later than Claude 5.5](build-with-claude-structured-outputs-later-models.md), Claude’s output might never match your schema. Except in the cases under [Where the result differs](#where-the-result-differs), this isn’t an error:

- The response has a 200 status code and `stop_reason: "schema_enforcement_failed"`. `stop_details` is `None`. On a stream, the `message_delta` event carries the stop reason.
- `content` can be empty, and the JSON can be cut short or absent.
- A strict tool call that doesn’t match is left out, with the calls after it. Earlier calls can stay. On a stream, its block can stay open. See [Streaming strict tool calls](../Agents-Tools/agents-and-tools-tool-use-strict-tool-use.md#streaming-strict-tool-calls).

## Recover from the stop reason

To recover, follow these steps:

1.  Discard the response. Don’t run its tool calls, and leave it out of your conversation history.
2.  Server tools might have run already, and they can run again. Send the request again from your own code. Your request is valid, so it can succeed. On a message thread, send it in a new create request.
3.  If it fails again, check that your prompt and your schema ask for the same keys and values.
4.  If they do, log the request or send it to a person instead of dropping it. Sending it again rarely helps if the input lacks a value that your schema requires or is a case that your schema can’t express.

The following example shows the check for step 1. It parses the JSON only if the stop reason is `end_turn`:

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
            "content": "Extract the name: John Smith wants a demo.",
        }
    ],
    output_config={
        "format": {
            "type": "json_schema",
            "schema": {
                "type": "object",
                "properties": {"name": {"type": "string"}},
                "required": ["name"],
                "additionalProperties": False,
            },
        }
    },
)

if response.stop_reason == "end_turn":
    texts = [block.text for block in response.content if block.type == "text"]
    print(json.loads(texts[-1])["name"])
else:
    print(f"No usable output: {response.stop_reason}")
```

## Where the result differs

These platforms and features change what you receive:

- **Amazon Bedrock:** The request returns a 400 error or, on a stream, ends with an error. For JSON outputs, the 400 error says that “the response could not be completed to match the schema.” The error on a stream might not give the reason.
- **[Message threads](build-with-claude-message-threads.md#after-output-that-never-matches):** The response can stay in the thread, so start a new thread without it. A stream that has already sent part of a strict tool call ends with an `error` event.
- **[Batch results](build-with-claude-batch-processing.md#retrieving-batch-results):** The result type is `succeeded`.
- **[OpenAI SDK compatibility](../Other/cli-sdks-libraries-libraries-openai-sdk.md):** `finish_reason` is `length`, as at the token limit.

## SDK helpers

At `schema_enforcement_failed`, the SDK doesn’t retry the request. In Python and TypeScript, the helpers behave as follows:

- `client.messages.parse()` raises `pydantic.ValidationError` if the JSON is cut short. So does a stream helper with an output format. The error doesn’t name the stop reason. Catch it, or call `client.messages.create()` and check the stop reason before you parse.
- If `content` has no `text` block, `parsed_output` is `None`. Check the stop reason before you read it.
- A stream helper’s final message can end with a `tool_use` block whose `input` is incomplete.
- A tool runner doesn’t run the calls that stay. With an output format, it can raise the same error as `parse()`. For the exceptions, see [When output never matches its schema](../Agents-Tools/agents-and-tools-tool-use-tool-runner.md#when-output-never-matches-its-schema) in Tool runner (SDK).

## Test your handling

To get this stop reason on purpose, send the following [raw JSON schema](build-with-claude-structured-outputs-raw-json-schema.md) to a model later than Claude 5.5 with a short prompt. Each object must hold another one, so no JSON can match. [Recursive schemas aren’t supported](build-with-claude-structured-outputs-schema-rules.md#unsupported-features), but the API accepts this one, so use it only for this test. Set `max_tokens` to at least 1,024, or the request can stop at that limit first.

```python
{
  "type": "object",
  "properties": {
    "next": { "$ref": "#" }
  },
  "required": ["next"],
  "additionalProperties": false
}
```



With or without streaming, `content` holds only thinking or is empty, so this test doesn’t cover JSON that is cut short or strict tool calls. You’re billed for the request like any other.

## Next steps



[Structured outputs on later models](build-with-claude-structured-outputs-later-models.md)

What differs on models later than Claude 5.5.



[Troubleshooting structured outputs](build-with-claude-structured-outputs-troubleshooting.md)

Fix output that doesn’t match your schema and schema errors.

[PreviousLater models](build-with-claude-structured-outputs-later-models.md)[NextTroubleshooting structured outputs](build-with-claude-structured-outputs-troubleshooting.md)
