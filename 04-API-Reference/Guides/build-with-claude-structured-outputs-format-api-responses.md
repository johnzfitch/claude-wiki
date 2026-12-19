---
title: "Formatting API responses with structured outputs - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/structured-outputs/format-api-responses"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-19T06:26:22Z"
tags: ["api"]
---

2.  [Structured outputs](build-with-claude-structured-outputs.md)

# Formatting API responses with structured outputs

Generate an API-ready response body in JSON that matches a schema.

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

[Structured outputs](build-with-claude-structured-outputs.md) make Claude’s response follow a JSON schema that you send with the request. Use them when Claude’s answer needs the format of an API response.

## Generate an API-ready response

This request asks for a response body with `status`, `data`, `errors`, and `metadata` fields:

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
from pydantic import BaseModel

client = Anthropic()


class Payload(BaseModel):
    message: str


class APIError(BaseModel):
    code: str
    detail: str


class Metadata(BaseModel):
    request_id: str


class APIResponse(BaseModel):
    status: str
    data: Payload
    errors: list[APIError] | None = None
    metadata: Metadata


response = client.messages.parse(
    model="claude-opus-5-5",
    max_tokens=1024,
    output_format=APIResponse,
    messages=[
        {
            "role": "user",
            "content": "Write an API response: request req_2abc3def has an invalid email.",
        }
    ],
)

print(response.parsed_output)
```

## Next steps



[Structured outputs schema rules](build-with-claude-structured-outputs-schema-rules.md)

Supported JSON Schema features, property order, complexity limits, and caching.



[Troubleshooting structured outputs](build-with-claude-structured-outputs-troubleshooting.md)

Fix schema errors and output that doesn’t match your schema.

[PreviousClassify content](build-with-claude-structured-outputs-classify-content.md)[NextWith strict tool use](build-with-claude-structured-outputs-combine-with-strict-tool-use.md)
