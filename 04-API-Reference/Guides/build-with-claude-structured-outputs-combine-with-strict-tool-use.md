---
title: "Combining JSON outputs and strict tool use - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/structured-outputs/combine-with-strict-tool-use"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-19T06:26:44Z"
tags: ["api"]
---

2.  [Structured outputs](build-with-claude-structured-outputs.md)

# Combining JSON outputs and strict tool use

Get valid tool parameters and a structured JSON response in the same request.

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

[Structured outputs](build-with-claude-structured-outputs.md) include two features that solve different problems and work together. JSON outputs (`output_config.format`) control Claude’s response format (what Claude says). [Strict tool use](../Agents-Tools/agents-and-tools-tool-use-strict-tool-use.md) validates tool parameters (how Claude calls your functions). Combine them in agentic workflows that need both reliable tool calls and structured final outputs.

## Send a schema and a strict tool

Set `output_config.format` and mark the tool `strict: true`. Claude can then call tools with guaranteed-valid parameters and return structured JSON responses. Claude might call the tool first (a `tool_use` block) or respond with the JSON (a `text` block), so check each block’s type.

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
    model="claude-opus-5-5",
    max_tokens=1024,
    messages=[
        {
            "role": "user",
            "content": "Help me plan a trip to Paris departing May 15, 2026",
        }
    ],
    # JSON outputs: structured response format
    output_config={
        "format": {
            "type": "json_schema",
            "schema": {
                "type": "object",
                "properties": {
                    "summary": {"type": "string"},
                    "next_steps": {"type": "array", "items": {"type": "string"}},
                },
                "required": ["summary", "next_steps"],
                "additionalProperties": False,
            },
        }
    },
    # Strict tool use: guaranteed tool parameters
    tools=[
        {
            "name": "search_flights",
            "description": "Search for available flights to a destination on a specific date",
            "strict": True,
            "input_schema": {
                "type": "object",
                "properties": {
                    "destination": {"type": "string"},
                    "date": {"type": "string", "format": "date"},
                },
                "required": ["destination", "date"],
                "additionalProperties": False,
            },
        }
    ],
)

print(response)
```

## Next steps



[Structured outputs schema rules](build-with-claude-structured-outputs-schema-rules.md)

Supported JSON Schema features, property order, complexity limits, and caching.



[Troubleshooting structured outputs](build-with-claude-structured-outputs-troubleshooting.md)

Fix schema errors and output that doesn’t match your schema.

[PreviousFormat API responses](build-with-claude-structured-outputs-format-api-responses.md)[NextSchema rules](build-with-claude-structured-outputs-schema-rules.md)
