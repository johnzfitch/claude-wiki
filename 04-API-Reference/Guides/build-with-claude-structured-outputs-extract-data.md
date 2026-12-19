---
title: "Extracting data with structured outputs - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/structured-outputs/extract-data"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-19T06:26:53Z"
tags: ["api"]
---

2.  [Structured outputs](build-with-claude-structured-outputs.md)

# Extracting data with structured outputs

Extract invoice fields from unstructured text into JSON that matches a schema.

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

[Structured outputs](build-with-claude-structured-outputs.md) make Claude’s response follow a JSON schema that you send with the request. Use them to turn unstructured text, such as an invoice, into fields that your code can read.

## Extract invoice fields

This request extracts the invoice number, date, customer name, line items, and total from the text of an invoice:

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


class LineItem(BaseModel):
    description: str
    quantity: float
    unit_price: float


class Invoice(BaseModel):
    invoice_number: str
    date: str
    total_amount: float
    line_items: list[LineItem]
    customer_name: str


client = anthropic.Anthropic()
invoice_text = """
Invoice #12345
Date: 2024-01-15
Customer: Acme Corp
2 widgets at $150.00 each
1 setup fee at $200.00
Total: $500.00
"""

response = client.messages.parse(
    model="claude-opus-5-5",
    max_tokens=4096,
    output_format=Invoice,
    messages=[
        {"role": "user", "content": f"Extract invoice data from: {invoice_text}"}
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

[PreviousRaw JSON schema](build-with-claude-structured-outputs-raw-json-schema.md)[NextClassify content](build-with-claude-structured-outputs-classify-content.md)
