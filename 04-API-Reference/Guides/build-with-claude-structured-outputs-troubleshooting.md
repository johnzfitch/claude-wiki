---
title: "Troubleshooting structured outputs - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/structured-outputs/troubleshooting"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-19T06:26:23Z"
tags: ["api"]
---

2.  [Structured outputs](build-with-claude-structured-outputs.md)

# Troubleshooting structured outputs

Fix responses that don’t match your schema, unexpected values, and schema errors.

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

Structured outputs guarantee schema compliance in most cases. Parse JSON output only when `stop_reason` is `end_turn`, and a strict tool’s input only when it’s `tool_use`. With any other stop reason, the output might not match your schema.

## The JSON is cut off

Retry with a higher `max_tokens` value to get the complete structured output. Leave room for both thinking and the JSON: thinking tokens count toward that limit, and [thinking is on by default for many models](build-with-claude-thinking.md#configuring-thinking).

A response that reaches the limit has `stop_reason: "max_tokens"`. Its output might be incomplete and not match your schema.

## Claude refuses the request

If a property asks for the model’s thinking or step-by-step reasoning, ask for a short explanation instead. Such a property might lead to a `reasoning_extraction` refusal. For the details, see [Keep reasoning in thinking blocks](build-with-claude-refusals-and-fallback.md#keep-reasoning-in-thinking-blocks) in Refusals and fallback.

Claude keeps its safety and helpfulness properties with structured outputs. If Claude refuses a request for safety reasons:

- The response has a 200 status code and `stop_reason: "refusal"`.
- You’re billed for the tokens generated.
- The output might not match your schema, because the refusal message takes precedence over schema constraints.

## An enum value has different capitalization

Compare enum values case-insensitively, and avoid enum values that differ only in capitalization.

Structured outputs don’t guarantee the capitalization of string `enum` and `const` values. Claude might return a value that differs from your schema only in capitalization, typically in the first letter of a word following a space. For example, given this schema:

```python
{
  "type": "string",
  "enum": ["Conversation Topic 1", "Conversation Topic 2", "Conversation topic 3"]
}
```



The output might contain `"Conversation Topic 3"` (capital “T”) even though that exact value isn’t in the enum. The response completes normally, with no error and no special `stop_reason`. This applies to both JSON outputs and strict tool use.

## A field comes back as an empty object

List the object’s keys, or use an array if you don’t know them. See [Objects with arbitrary keys](build-with-claude-structured-outputs-schema-rules.md#objects-with-arbitrary-keys) in Structured outputs schema rules.

## The API rejects the schema with a 400 error

Remove the [unsupported features](build-with-claude-structured-outputs-schema-rules.md#unsupported-features) from your schema. Most SDK helpers can [transform a schema](build-with-claude-structured-outputs-sdk-helpers.md#how-sdk-transformation-works) that uses unsupported constraints.

## The schema is too complex

If a request hits the [complexity limits](build-with-claude-structured-outputs-schema-rules.md#schema-complexity-limits) or returns `Schema is too complex for compilation.`, try these strategies in order:

1.  **Mark only critical tools as strict.** If you have many tools, reserve strict tool use for those where schema violations cause real problems, and rely on Claude’s natural adherence for simpler tools.
2.  **Reduce optional parameters.** Make parameters `required` where possible. Each optional parameter roughly doubles a portion of the grammar’s state space. If a parameter always has a reasonable default, consider making it required and having Claude provide that default explicitly.
3.  **Simplify nested structures.** Deeply nested objects with optional fields compound the complexity. Flatten structures where possible.
4.  **Split into multiple requests.** If you have many strict tools, consider splitting them across separate requests or subagents.

For persistent issues with valid schemas, [contact support](https://support.claude.com/en/articles/9015913-how-to-get-support) with your schema definition.

## Next steps



[Structured outputs schema rules](build-with-claude-structured-outputs-schema-rules.md)

Supported JSON Schema features, property order, complexity limits, and caching.



[Structured outputs](build-with-claude-structured-outputs.md)

What structured outputs are, when to use them, and a first request.

[PreviousSDK helpers](build-with-claude-structured-outputs-sdk-helpers.md)[NextTool use](../Agents-Tools/agents-and-tools-tool-use-overview.md)
