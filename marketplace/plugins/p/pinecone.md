---
title: "Pinecone"
source_url: https://claude.com/marketplace/plugins/pinecone
description: "Pinecone vector database integration. Streamline your Pinecone development with powerful tools for managing vector indexes, querying data, and rapid prototyping. Use slash commands like /quickstart to generate AGENTS.md files and initialize Python projects and /query to quickly explore indexes. Access the Pinecone MCP server for creating, describing, upserting and querying indexes with Claude…"
updated: 2026-12-28
---

# Pinecone

Pinecone vector database integration. Streamline your Pinecone development with powerful tools for managing vector indexes, querying data, and rapid prototyping. Use slash commands like /quickstart to generate AGENTS.md files and initialize Python projects and /query to quickly explore indexes. Access the Pinecone MCP server for creating, describing, upserting and querying indexes with Claude. Perfect for developers building semantic search, RAG applications, recommendation systems, and other ve

[Add to Claude](https://claude.ai/plugins/id/1df7c5bf-c1b5-4d58-972e-c5c0c87adc3d%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install pinecone@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, AI models and agents, Databases, Files and documents
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/pinecone-io/pinecone-claude-code-plugin)
- **Listed:** January 2026

Integrate Pinecone vector database directly into your Claude Code workflow. This plugin provides a complete toolkit for managing vector indexes, querying data with natural language, and rapidly prototyping semantic search applications—all without leaving your editor.

The MCP server gives you access to seven powerful tools: list-indexes, describe-index, describe-index-stats, search-records, create-index-for-model, upsert-records, and rerank-documents. Build RAG applications, recommendation systems, and semantic search features with full control over your vector data.

**How to use:** Run `/pinecone:quickstart` to generate AGENTS.md files and walk through a Python tutorial. Use `/pinecone:query` to search your indexes interactively—specify an index name, namespace, and optional reranker. Run `/pinecone:help` for setup guidance and troubleshooting. You can also ask Claude directly to "list my Pinecone indexes" or "create a new index for my embeddings model."

Requires a Pinecone API key set as `PINECONE_API_KEY` environment variable before starting Claude Code. Sign up for a free account at pinecone.io to get started.

## What’s included

### Connectors

- **Pinecone**: Runs on your computer

### Skills

- **pinecone:assistant**: Create, manage, and chat with Pinecone Assistants for document Q&A with citations. Handles all assistant operations - create, upload, sync, chat, context retrieval, and list. Recognizes natural langua…
- **pinecone:cli**: Guide for using the Pinecone CLI (pc) to manage Pinecone resources from the terminal. The CLI supports ALL index types (standard, integrated, sparse) and all vector operations — unlike the MCP which o…
- **pinecone:docs**: Curated documentation reference for developers building with Pinecone. Contains links to official docs organized by topic and data format references. Use when writing Pinecone code, looking up API par…
- **pinecone:full-text-search**: Create, ingest into, and query a Pinecone full-text-search (FTS) document index using the graduated document-schema API (Python SDK 10.0.0, API version 2026-07). Use when the user or agent asks to bui…
- **pinecone:help**: Overview of all available Pinecone skills and what a user needs to get started. Invoke when a user asks what skills are available, how to get started with Pinecone, or what they need to set up before…
- **pinecone:mcp**: Reference for the Pinecone MCP server tools. Documents all available tools - list-indexes, describe-index, describe-index-stats, create-index-for-model, upsert-records, search-records, cascading-searc…
- **pinecone:n8n**: Build n8n workflows using the Pinecone Assistant node or Pinecone Vector Store node. Use when building RAG pipelines, chat-with-docs workflows, configuring Pinecone nodes in n8n, troubleshooting Pinec…
- **pinecone:query**: Query integrated indexes using text with Pinecone MCP. IMPORTANT - This skill ONLY works with integrated indexes (indexes with built-in Pinecone embedding models like multilingual-e5-large). For stand…
- **pinecone:quickstart**: Interactive Pinecone quickstart for new developers. Choose between two paths - Database (create an integrated index, upsert data, and query using Pinecone MCP + Python) or Assistant (create a Pinecone…

### Commands

- **/join-discord**: Opens a link to join the Pinecone Discord, allowing users to learn from each other, contact the Pinecone team, and get help in our dedicated help channel.

### Hooks

- **SessionStart**: Runs when a session starts
