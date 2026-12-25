---
title: "Structured outputs on Claude 5.5 and earlier"
source_url: https://platform.claude.com/docs/en/build-with-claude/structured-outputs/earlier-models
description: "How responses, schema rules, complexity limits, and schema caching differ for structured outputs on Claude 5.5 and earlier models."
updated: 2026-12-23
---

# Structured outputs on Claude 5.5 and earlier

This page covers Claude Mythos Preview and every model with a version number of 5.5 or lower, such as Claude Haiku 5.5 and Claude Fable 5.2.

## Responses

Responses differ in these ways:

* **Stop reason:** These models don’t return `schema_enforcement_failed`.
* **Enum values:** The capitalization of a value can differ from your schema. See [Enum value capitalization](#enum-value-capitalization).
* **Optional properties:** Claude can [skip an optional property](#property-ordering) that your schema lists before a required one, even when your input has a value for it.
* **Streaming:** Structured outputs stream in smaller pieces than on later models.

### Enum value capitalization

Compare enum values case-insensitively, and avoid enum values that differ only in capitalization.

Structured outputs don’t guarantee the capitalization of string `enum` and `const` values. Claude might return a value that differs from your schema only in capitalization, typically in the first letter of a word following a space. For example, given this schema:

```json
{
  "type": "string",
  "enum": ["Conversation Topic 1", "Conversation Topic 2", "Conversation topic 3"]
}
```

The output might contain `"Conversation Topic 3"` (capital “T”) even though that exact value isn’t in the enum. The response completes normally, with no error and no special `stop_reason`. This applies to both JSON outputs and strict tool use.

### Property ordering

Claude writes properties in the order that your schema lists them, whether they’re required or optional. It can skip an optional property, and it can’t go back to that property after it writes a later one.

In this schema, the optional `notes` comes before the required properties:

```json
{
  "type": "object",
  "properties": {
    "notes": { "type": "string" },
    "name": { "type": "string" },
    "email": { "type": "string" },
    "age": { "type": "integer" }
  },
  "required": ["name", "email"],
  "additionalProperties": false
}
```

If Claude starts with `name`, the output can’t include `notes`, even when your input has a value for it. The request still succeeds:

```json
{
  "name": "John Smith",
  "email": "john@example.com",
  "age": 35
}
```

To avoid a lost value, mark all properties as required, and allow `null` for a value that your input might lack. Each property that allows `null` counts toward the [limit on union types](#complexity-limits). If you keep optional properties, list them after the required ones.

## Schema rules

The [JSON Schema limitations](schema-rules.md#json-schema-limitations) apply, with these differences:

* **Nonstandard keywords:** These models accept most [keywords that aren’t part of JSON Schema](schema-rules.md#nonstandard-keywords), such as OpenAPI’s `nullable`. Don’t rely on them, because later models return an error.
* **Enum values:** The output can differ from an `enum` or `const` value in [capitalization](#enum-value-capitalization).
* **References to the root schema:** The API accepts `"$ref": "#"` outside `$defs` and `definitions`, but Claude can’t nest a value there. The output has an empty or invalid value, with no error.

### Complexity limits

These limits apply along with the [additional internal limits](schema-rules.md#additional-internal-limits):

| Limit | Value | Description |
| --- | --- | --- |
| Strict tools per request | 20 | Maximum number of tools with `strict: true`. Non-strict tools don’t count toward this limit. |
| Optional parameters | 24 | Total optional parameters across all strict tool schemas and JSON output schemas. Each parameter not listed in `required` counts toward this limit. |
| Parameters with union types | 16 | Total parameters that use `anyOf` or type arrays (for example, `"type": ["string", "null"]`) across all strict schemas. These are especially expensive because they create exponential compilation cost. |

These limits apply to the combined total across all strict schemas in a single request. For example, four strict tools with six optional parameters each reach the 24-parameter limit, even though no single tool seems complex.

If a request reaches the limit on optional parameters or returns `Schema is too complex for compilation.`, make parameters `required` where possible. Each optional parameter roughly doubles a portion of the grammar’s state space. If a parameter always has a reasonable default, consider making it required and having Claude provide that default explicitly. For other ways to simplify a schema, see [The schema is too complex](troubleshooting.md#the-schema-is-too-complex).

## Grammar compilation and caching

The API compiles each schema into a grammar and caches it:

* **First request latency:** The first time you use a specific schema, there is additional latency while the grammar compiles.
* **Automatic caching:** Compiled grammars are cached for 24 hours from last use, making subsequent requests much faster.
* **Cache invalidation:** Changing the JSON schema structure invalidates the grammar cache. When a request uses both structured outputs and tool use, changing its set of tools does too. Changing only `description` fields doesn’t.
* **Grammar state:** Grammar state resets between sections, so [thinking](../thinking.md) stays free of the schema.

## Aliases and fallbacks

A request with a schema moves from one of these models to a later one only if you name the later model in `model` or in a `fallbacks` entry (see [Server-side fallback](../refusals-and-fallback/server-side-fallback.md)). A model alias or `fallbacks: "default"` doesn’t move it.

## Sections for later models only

These pages and sections describe only models later than Claude 5.5:

* [Streaming structured outputs](../structured-outputs.md#streaming-structured-outputs), and the note on citations with web search in [Structured outputs](../structured-outputs.md#feature-compatibility)
* [A strict tool call is missing or cut off](troubleshooting.md#a-strict-tool-call-is-missing-or-cut-off) in Troubleshooting structured outputs, except the advice to run tools only at `tool_use`
* The notes in [The JSON is cut off](troubleshooting.md#the-json-is-cut-off) on leaving room for twice the output, on output that the response doesn’t return, and on stopping before the limit
* [When a call doesn’t match](../../agents-and-tools/tool-use/strict-tool-use.md#when-a-call-doesnt-match) and [Streaming strict tool calls](../../agents-and-tools/tool-use/strict-tool-use.md#streaming-strict-tool-calls) in Strict tool use. The warning there about when to run tool calls applies to all models.
* The notes on strict tool inputs in [Streaming messages](../streaming.md#input-json-delta) and [Fine-grained tool streaming](../../agents-and-tools/tool-use/fine-grained-tool-streaming.md)
* The order of properties in [Property ordering](schema-rules.md#property-ordering), and [Schema compilation](schema-rules.md#schema-compilation) in Structured outputs schema rules, except the 429 error, which applies to all models

## Next steps

- [Structured outputs](../structured-outputs.md): What structured outputs are, when to use them, and a first request.
- [Migration guides](../../about-claude/models/migration-guide.md): Move to another Claude model.

## Availability

- **Zero data retention:** qualified. Restrictions apply to [Covered Models](../../manage-claude/api-and-data-retention.md#model-specific-data-retention-requirements). Your prompts and Claude's outputs are not stored. Only the JSON schema is cached, for up to 24 hours since last use. This also covers strict tool use (`strict: true` on tools), which uses the same grammar pipeline.
- **Platforms:** Claude API, Amazon Bedrock, Amazon Bedrock (bedrock-runtime), Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed), Claude Models on Google Cloud (Google managed), Microsoft Foundry
- **Models:** `claude-fable-5-2`, `claude-mythos-5-2`, `claude-fable-5-1`, `claude-mythos-5-1`, `claude-fable-5`, `claude-mythos-5`, `claude-mythos-preview`, `claude-opus-5-6`, `claude-opus-5-5`, `claude-opus-5`, `claude-sonnet-5-6`, `claude-sonnet-5-5`, `claude-sonnet-5`, `claude-haiku-5-5`, `claude-haiku-4-5-20251001`, `claude-opus-4-8`, `claude-opus-4-7`, `claude-opus-4-6`, `claude-sonnet-4-6`, `claude-opus-4-5-20251101`
