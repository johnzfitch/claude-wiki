---
title: "Structured outputs schema rules - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/structured-outputs/schema-rules"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-19T06:26:45Z"
tags: ["api"]
---

2.  [Structured outputs](build-with-claude-structured-outputs.md)

# Structured outputs schema rules

The JSON Schema features that structured outputs support, property order, complexity limits, and schema caching.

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

## JSON Schema limitations

Structured outputs support standard JSON Schema with some limitations. JSON outputs and [strict tool use](../Agents-Tools/agents-and-tools-tool-use-strict-tool-use.md) share these limitations.

### Supported features

You can use these features in a schema:

- All basic types: object, array, string, integer, number, boolean, null
- `enum` and `const` (strings, numbers, booleans, or nulls only), with a [capitalization caveat](build-with-claude-structured-outputs-troubleshooting.md#enum-value-casing)
- `anyOf` and `allOf`, except the uses listed under [Unsupported features](#unsupported-features)
- `$ref`, `$defs`, and `definitions`
- `default` property for all supported types
- `required` and `additionalProperties` (must be set to `false` for objects)
- String formats: `date-time`, `time`, `date`, `duration`, `email`, `hostname`, `uri`, `ipv4`, `ipv6`, `uuid`
- `pattern`, with the features listed under [Regex patterns](#regex-patterns)
- Array `minItems` (only values 0 and 1 supported)

### Unsupported features

These features return a 400 error with details:

- Recursive schemas
- `oneOf` (use `anyOf` instead)
- `not`
- `anyOf` in the same schema object as keywords such as `type` or `properties` (annotations such as `title` and `description` are fine)
- `allOf` with schemas that conflict (for example, different `type` values)
- `allOf` with two or more schemas when one of them directly contains `$ref`, `anyOf`, or `allOf`
- Complex types within enums
- External `$ref` (for example, `'$ref': 'http://...'`)
- Numerical constraints (such as `minimum`, `maximum`, `multipleOf`)
- String constraints (`minLength`, `maxLength`)
- Array constraints beyond `minItems` of 0 or 1
- `additionalProperties` set to anything other than `false` (see [Objects with arbitrary keys](#objects-with-arbitrary-keys))

Most SDK helpers can [transform a schema](build-with-claude-structured-outputs-sdk-helpers.md#how-sdk-transformation-works) that uses unsupported constraints.

### Regex patterns

The `pattern` keyword supports these regex features:

- Full matching (`^...$`) and partial matching
- Quantifiers: `*`, `+`, `?`, simple `{n,m}` cases
- Character classes: `[]`, `.`, `\d`, `\w`, `\s`
- Groups: `(...)`

It doesn’t support these features:

- Backreferences to groups (for example, `\1`, `\2`)
- Lookahead/lookbehind assertions (for example, `(?=...)`, `(?!...)`)
- Word boundaries: `\b`, `\B`
- Complex `{n,m}` quantifiers with large ranges

Simple regex patterns work well. Complex patterns might result in 400 errors.

## Objects with arbitrary keys

List every key of an object, either in `properties` or as a field of the class or schema you pass to the SDK. Because `additionalProperties` must be `false`, Claude can only return the keys you list.

The API accepts an object with empty or missing `properties`, but Claude can only return `{}` for it. A map, dictionary, or record type lists no keys:

- **Python and TypeScript:** The SDK sends a `dict` or `z.record()` field as an object with empty `properties`. If you know the keys, use a nested Pydantic model or `z.object()`.
- **Java and Ruby:** The SDK raises an error.

If you don’t know the keys in advance, use an array instead. Give each item a `key` and a `value`, as in this schema:

```python
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "key": { "type": "string" },
      "value": { "type": "string" }
    },
    "required": ["key", "value"],
    "additionalProperties": false
  }
}
```



## Property ordering

Properties keep the order of your schema, with one caveat: **required properties appear first, followed by optional properties**.

For example, given this schema:

```python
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



The output lists `name` and `email` (required, in schema order), then `notes` and `age` (optional, in schema order):

```python
{
  "name": "John Smith",
  "email": "john@example.com",
  "notes": "Interested in enterprise plan",
  "age": 35
}
```



If property order in the output is important to your application, mark all properties as required, or account for this reordering in your parsing logic.

## Schema complexity limits

Structured outputs work by compiling your JSON schemas into a grammar. More complex schemas produce larger grammars that take longer to compile. To protect against excessive compilation times, the API enforces several complexity limits.

### Explicit limits

The following limits apply to all requests with `output_config.format` or `strict: true`:

| Limit | Value | Description |
|----|----|----|
| Strict tools per request | 20 | Maximum number of tools with `strict: true`. Non-strict tools don’t count toward this limit. |
| Optional parameters | 24 | Total optional parameters across all strict tool schemas and JSON output schemas. Each parameter not listed in `required` counts toward this limit. |
| Parameters with union types | 16 | Total parameters that use `anyOf` or type arrays (for example, `"type": ["string", "null"]`) across all strict schemas. These are especially expensive because they create exponential compilation cost. |

These limits apply to the combined total across all strict schemas in a single request. For example, four strict tools with six optional parameters each reach the 24-parameter limit, even though no single tool seems complex.

### Additional internal limits

Additional internal limits apply to the compiled grammar size. Features such as optional parameters, union types, nested objects, and the number of tools interact in ways that can make the compiled grammar disproportionately large. A request can exceed these limits even if it meets each explicit limit.

A request that exceeds the internal limits returns a 400 error with the message `Schema is too complex for compilation.` The error means that the combined complexity of your schemas exceeds what can be efficiently compiled. As a final limit, the API also enforces a **compilation timeout of 180 seconds**. Schemas that pass all explicit checks but produce very large compiled grammars might reach it. To fix either one, [reduce your schema’s complexity](build-with-claude-structured-outputs-troubleshooting.md#tips-for-reducing-schema-complexity).

## Grammar compilation and caching

The API compiles each schema into a grammar and caches it:

- **First request latency:** The first time you use a specific schema, there is additional latency while the grammar compiles.
- **Automatic caching:** Compiled grammars are cached for 24 hours from last use, making subsequent requests much faster.
- **Cache invalidation:** Changing the JSON schema structure invalidates the grammar cache. When a request uses both structured outputs and tool use, changing its set of tools does too. Changing only `name` or `description` fields doesn’t.
- **Grammar state:** Grammar state resets between sections, so [thinking](build-with-claude-thinking.md) stays free of the schema.

## Next steps



[Troubleshooting structured outputs](build-with-claude-structured-outputs-troubleshooting.md)

Fix schema errors and output that doesn’t match your schema.



[Structured outputs SDK helpers](build-with-claude-structured-outputs-sdk-helpers.md)

How the SDKs transform schemas, and the Java, PHP, and Ruby options.

[PreviousWith strict tool use](build-with-claude-structured-outputs-combine-with-strict-tool-use.md)[NextSDK helpers](build-with-claude-structured-outputs-sdk-helpers.md)
