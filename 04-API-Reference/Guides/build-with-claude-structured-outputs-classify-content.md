---
title: "Classifying content with structured outputs - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/structured-outputs/classify-content"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-19T06:26:33Z"
tags: ["api"]
---

2.  [Structured outputs](build-with-claude-structured-outputs.md)

# Classifying content with structured outputs

Classify feedback by category, tags, and sentiment in JSON that matches a schema.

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

[Structured outputs](build-with-claude-structured-outputs.md) make Claude’s response follow a JSON schema that you send with the request. Use them to sort content, such as feedback, into categories that your code can act on.

## Classify customer feedback

This request asks for the feedback’s category, confidence score, tags, and sentiment:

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


class Classification(BaseModel):
    category: str
    confidence: float
    tags: list[str]
    sentiment: str


feedback_text = "Great product, but the delivery was slow."
response = client.messages.parse(
    model="claude-opus-5-5",
    max_tokens=1024,
    output_format=Classification,
    messages=[{"role": "user", "content": f"Classify this feedback: {feedback_text}"}],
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

[PreviousExtract data](build-with-claude-structured-outputs-extract-data.md)[NextFormat API responses](build-with-claude-structured-outputs-format-api-responses.md)
