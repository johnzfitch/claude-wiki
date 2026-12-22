---
title: "Structured outputs - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/structured-outputs"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-22T06:27:42Z"
tags: ["api"]
---

# Structured outputs

Get responses from Claude as JSON that follows your schema.

{

"vendor": "Northwind Paper",

"total": 1284.50,

"due_date": "2026-12-15"

}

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
- Eligible[With conditions](#feature-data-handling)

HIPAA  
- Eligible

[Availability details](#feature-availability)[Details](#feature-availability)

If your code parses Claude’s answer, one missing field can break the step that comes next. Structured outputs make Claude’s responses follow a specific schema, so your code can parse them. They include two features: JSON outputs (`output_config.format`), which set the format of Claude’s response, and strict tool use. This page covers JSON outputs.

## When to use structured outputs

Use structured outputs when you:

- Need to [extract data](build-with-claude-structured-outputs-extract-data.md) from text or images
- Want content [sorted into categories](build-with-claude-structured-outputs-classify-content.md)
- Generate structured reports or [format API responses](build-with-claude-structured-outputs-format-api-responses.md)
- Get invalid JSON, missing fields, inconsistent types, or other schema violations, even with careful prompting

If invalid tool inputs break your application, use [strict tool use](../Agents-Tools/agents-and-tools-tool-use-strict-tool-use.md) (`strict: true`) to guarantee schema validation on tool names and inputs. You can use JSON outputs and strict tool use independently or [together in the same request](build-with-claude-structured-outputs-combine-with-strict-tool-use.md).

## How structured outputs work

To pull a name and an email address out of a sales email, you describe those two fields, and Claude’s answer is JSON with those fields. You describe the structure as a JSON schema or as a type in your language, and send it with the request. Claude returns JSON that follows your schema in the response’s text content block.

On Claude 5.5 and earlier models, structured outputs guarantee schema-compliant responses:

- **Always valid:** No JSON parsing errors
- **Type safe:** Guaranteed field types and required fields
- **Reliable:** No retries needed for schema violations

On models later than Claude 5.5, output might never match your schema, and streaming, schema rules, and billing differ. See [Structured outputs on later models](build-with-claude-structured-outputs-later-models.md).

For the cases where a response doesn’t match your schema, see [Troubleshooting structured outputs](build-with-claude-structured-outputs-troubleshooting.md).

The response schema applies only to Claude’s direct output, not to tool calls, tool results, or [thinking](build-with-claude-thinking.md). Claude can think freely and still produce structured output in the final response.

## Basic usage

Send your schema in `output_config.format` with `type: "json_schema"`, and read the JSON from the response. SDK helpers set this field for you and parse the response into your type.

cURLcURL

CLICLI

PythonPython

TypeScriptTypeScript

C#C#

GoGo

JavaJava

PHPPHP

RubyRuby

RustRust

Python

```python
from pydantic import BaseModel
# ...


class ContactInfo(BaseModel):
    name: str
    email: str
    plan_interest: str
    demo_requested: bool


client = Anthropic()

response = client.messages.parse(
    model="claude-opus-5-6",
    max_tokens=1024,
    messages=[
        {
            "role": "user",
            "content": (
                "Extract the key information from this email: "
                "John Smith (john@example.com) is interested in our Enterprise plan "
                "and wants to schedule a demo for next Tuesday at 2pm."
            ),
        }
    ],
    output_format=ContactInfo,
)

print(response.parsed_output)
```



Pass a [Pydantic](https://docs.pydantic.dev/) model to `client.messages.parse()`, the recommended method, as `output_format`. The SDK transforms the model’s schema, sends it as `output_config.format`, validates the response, and returns the parsed model in `parsed_output`.

The previous example outputs:

Output



```
name='John Smith' email='john@example.com' plan_interest='Enterprise' demo_requested=True
```

List every key of an object in your schema, because a map, dictionary, or record type lists no keys for Claude to fill. For what to use when you don’t know the keys, see [Objects with arbitrary keys](build-with-claude-structured-outputs-schema-rules.md#objects-with-arbitrary-keys) in Structured outputs schema rules.

## Considerations

- **Invalid output:** Parse JSON output only when the stop reason is `end_turn`. A refusal or the `max_tokens` limit can end a response that doesn’t match your schema. On models later than Claude 5.5, the output might also [never match your schema](build-with-claude-structured-outputs-output-that-never-matches.md). On Claude 5.5 and earlier models, an `enum` or `const` value can also come back with [different capitalization](build-with-claude-structured-outputs-troubleshooting.md#enum-value-casing), with no error.
- **Schema support:** Structured outputs support standard JSON Schema, subject to the [JSON Schema limitations](build-with-claude-structured-outputs-schema-rules.md#json-schema-limitations) and [complexity limits](build-with-claude-structured-outputs-schema-rules.md#schema-complexity-limits).
- **Latency:** The first request with a schema takes longer because of [grammar compilation](build-with-claude-structured-outputs-schema-rules.md#grammar-compilation-and-caching). Models later than Claude 5.5 [compile schemas differently](build-with-claude-structured-outputs-later-models.md#schema-compilation).
- **Token costs:** Claude automatically receives an additional system prompt that explains the output format. It raises your input token count slightly, and costs tokens like any other system prompt. For token rates, see [Pricing](../../17-Billing-Plans/about-claude-pricing.md).
- **Prompt caching:** Changing `output_config.format` invalidates any [prompt cache](build-with-claude-prompt-caching.md) for that conversation thread.

## Feature compatibility

Structured outputs work with these features:

- **[Batch processing](build-with-claude-batch-processing.md):** Process structured outputs at scale with a 50 percent discount
- **[Token counting](build-with-claude-token-counting.md):** Count tokens without compiling the schema
- **[Streaming](build-with-claude-streaming.md):** Stream structured outputs (in [larger pieces](build-with-claude-structured-outputs-later-models.md#streaming-structured-outputs) on models later than Claude 5.5)

JSON outputs are incompatible with these features:

- **[Citations](build-with-claude-citations.md):** Citations require interleaving citation blocks with text, which conflicts with strict JSON schema constraints. The API returns a 400 error if citations are enabled with `output_config.format`. To extract structured data with a citation for each value, see [Get structured data with citations](build-with-claude-citations.md#get-structured-data-with-citations).
- **Message prefilling:** You can’t prefill Claude’s response in a request that uses JSON outputs.

## Migrate from the beta

Move your schema from the API’s `output_format` field to `output_config.format`, which doesn’t require a beta header. The `output_format` field is deprecated. To use it anyway, add the `structured-outputs-2025-11-13` beta header. Without that header, the API returns a 400 error.

In the Python SDK (v1.0 and later), a schema dictionary passed as `output_format={...}` raises a `TypeError`. Use `output_config` instead. A Pydantic model passed as `output_format=Model` to `parse()` or `stream()` works with no change and no beta header, because the SDK sends it as `output_config`. For a full `output_config.format` request, see [Using a raw JSON schema for structured outputs](build-with-claude-structured-outputs-raw-json-schema.md).

## Availability

Cloud platform  
Cloud platform: Claude API

Claude API

APIs  
- Messages API

- Managed Agents

Models  
- All models

Amazon Bedrock

APIs  
- Messages API

- Managed Agents

Models  
- All models

Amazon Bedrock (bedrock-runtime)

API  
- Messages API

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

Claude Models on Google Cloud (Google managed)

API  
- Messages API

Models  
- All models

Microsoft Foundry

API  
- Messages API

Models  
- All models

### Data handling

[Data handling overview](../Other/manage-claude-api-and-data-retention.md#feature-eligibility)

Endpoints  
- `/v1/messages`

Zero data retention  
Eligible (qualified)Restrictions apply to [Covered Models](../Other/manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements)Your prompts and Claude’s outputs are not stored. Only the JSON schema is cached, for up to 24 hours since last use. This also covers strict tool use (`strict: true` on tools), which uses the same grammar pipeline. [Learn more](build-with-claude-structured-outputs.md#data-retention)

HIPAA  
EligiblePHI must not be included in JSON schema definitions; see PHI handling guidelines. [Learn more](../Other/manage-claude-api-and-data-retention.md#phi-handling-guidelines)

Prompts and responses are processed with ZDR when using structured outputs. They are not retained beyond the API response unless a model’s own [data retention requirements](../Other/manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements) apply, or where needed to comply with law or combat misuse. The JSON schema itself is temporarily cached for up to 24 hours since last use for optimization purposes.

Structured outputs are HIPAA eligible, but **PHI must not be included in JSON schema definitions**. The API compiles JSON schemas into grammars that are cached separately from message content, and these cached schemas do not receive the same PHI protections as prompts and responses. Do not include PHI in schema property names, `enum` values, `const` values, or `pattern` regular expressions. PHI should only appear in message content (prompts and responses), where it is protected under HIPAA safeguards.

## Next steps



[Using a raw JSON schema for structured outputs](build-with-claude-structured-outputs-raw-json-schema.md)

Send a schema from a file, an OpenAPI spec, or code.



[Extracting data with structured outputs](build-with-claude-structured-outputs-extract-data.md)

Turn unstructured text into typed fields.



[Classifying content with structured outputs](build-with-claude-structured-outputs-classify-content.md)

Sort content into categories.



[Formatting API responses with structured outputs](build-with-claude-structured-outputs-format-api-responses.md)

Generate API-ready responses.



[Combining JSON outputs and strict tool use](build-with-claude-structured-outputs-combine-with-strict-tool-use.md)

Get valid tool calls and a structured answer in one request.



[Structured outputs schema rules](build-with-claude-structured-outputs-schema-rules.md)

Supported JSON Schema features, property order, complexity limits, and caching.



[Structured outputs SDK helpers](build-with-claude-structured-outputs-sdk-helpers.md)

How the SDKs transform schemas, and the Java, PHP, and Ruby options.



[Troubleshooting structured outputs](build-with-claude-structured-outputs-troubleshooting.md)

Fix schema errors and output that doesn’t match your schema.



[Tool use with Claude](../Agents-Tools/agents-and-tools-tool-use-overview.md)

Connect Claude to external tools and APIs. Learn where tools run and how the agentic loop works.

[PreviousReference](../Other/managed-agents-reference.md)[NextRaw JSON schema](build-with-claude-structured-outputs-raw-json-schema.md)
