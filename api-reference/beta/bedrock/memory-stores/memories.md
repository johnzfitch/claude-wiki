---
title: "Memories (Amazon Bedrock) (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/bedrock/memory_stores/memories
description: "Create a Memory, Delete a Memory, List Memories, Retrieve a Memory, Update a Memory"
---

# Memories (Amazon Bedrock) (Beta)

## Create a Memory

**POST** `/anthropic/v1/memory_stores/{memory_store_id}/memories`

Create a Memory

[Parameters, response and examples](memories/create.md)

## List Memories

**GET** `/anthropic/v1/memory_stores/{memory_store_id}/memories`

List Memories

[Parameters, response and examples](memories/list.md)

## Retrieve a Memory

**GET** `/anthropic/v1/memory_stores/{memory_store_id}/memories/{memory_id}`

Retrieve a Memory

[Parameters, response and examples](memories/retrieve.md)

## Update a Memory

**POST** `/anthropic/v1/memory_stores/{memory_store_id}/memories/{memory_id}`

Update a Memory

[Parameters, response and examples](memories/update.md)

## Delete a Memory

**DELETE** `/anthropic/v1/memory_stores/{memory_store_id}/memories/{memory_id}`

Delete a Memory

[Parameters, response and examples](memories/delete.md)
