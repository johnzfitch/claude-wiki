---
title: "Using a raw JSON schema for structured outputs - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/structured-outputs/raw-json-schema"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-19T06:26:33Z"
tags: ["api"]
---

2.  [Structured outputs](build-with-claude-structured-outputs.md)

# Using a raw JSON schema for structured outputs

Send a JSON schema from a file, an OpenAPI spec, or code that builds it at runtime.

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

[Structured outputs](build-with-claude-structured-outputs.md) make Claude’s response follow a JSON schema that you send with the request. Send the schema as plain JSON when it comes from a file, an OpenAPI spec, or code that builds it at runtime, and not from a type in your language.

## Pass the schema in the request

Set `additionalProperties` to `false` on every object, and remove any [unsupported features](build-with-claude-structured-outputs-schema-rules.md#unsupported-features), which return a 400 error. Then, pass the schema in `output_config.format`:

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
client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-opus-5-5",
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
    output_config={
        "format": {
            "type": "json_schema",
            "schema": {
                "type": "object",
                "properties": {
                    "name": {"type": "string"},
                    "email": {"type": "string"},
                    "plan_interest": {"type": "string"},
                    "demo_requested": {"type": "boolean"},
                },
                "required": ["name", "email", "plan_interest", "demo_requested"],
                "additionalProperties": False,
            },
        }
    },
)
text = next(block.text for block in response.content if block.type == "text")
contact = json.loads(text)
print(contact)
```



The previous example outputs:

Output



```
{'name': 'John Smith', 'email': 'john@example.com', 'plan_interest': 'Enterprise', 'demo_requested': True}
```

To move [constraints not supported by the API](build-with-claude-structured-outputs-schema-rules.md#json-schema-limitations) into field descriptions, pass the schema through `transform_schema()` from the `anthropic` package before sending it, and edit the result if you need to. `transform_schema()` also accepts a Pydantic model. Unlike `client.messages.parse()`, it returns the transformed schema rather than sending it.

## Next steps



[Structured outputs schema rules](build-with-claude-structured-outputs-schema-rules.md)

Supported JSON Schema features, property order, complexity limits, and caching.



[Structured outputs SDK helpers](build-with-claude-structured-outputs-sdk-helpers.md)

How the SDKs transform schemas, and the Java, PHP, and Ruby options.

[PreviousStructured outputs](build-with-claude-structured-outputs.md)[NextExtract data](build-with-claude-structured-outputs-extract-data.md)
