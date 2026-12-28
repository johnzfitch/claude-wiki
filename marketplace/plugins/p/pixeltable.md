---
title: "Pixeltable"
source_url: https://claude.com/marketplace/plugins/pixeltable
description: "Build multimodal AI applications with Pixeltable -- tables, computed columns, embedding search, UDFs, tool-calling agents, and 25+ AI provider integrations."
updated: 2026-12-28
---

# Pixeltable

Build multimodal AI applications with Pixeltable -- tables, computed columns, embedding search, UDFs, tool-calling agents, and 25+ AI provider integrations.

[Add to Claude](https://claude.ai/plugins/id/18b7b05e-dbf8-420b-b932-81a147ebd872%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install pixeltable@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** AI models and agents, Databases, Files and documents
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/pixeltable/pixeltable-skill)
- **Listed:** June 2026

Pixeltable is a plugin that helps you build multimodal AI applications using Pixeltable's declarative table framework. It provides expert guidance on tables, computed columns, embedding indexes, user-defined functions (UDFs), tool-calling agents, and integrations with 25+ AI providers including OpenAI, Anthropic, Gemini, Groq, Bedrock, Together, Fireworks, and Ollama. Instead of stitching together LangChain, pandas, and vector databases, you work with a single unified system where inserting a row automatically triggers the entire computed-column pipeline.

The plugin includes two specialist agents: a **Pipeline Architect** that designs Pixeltable schemas for multimodal ML pipelines — mapping out tables, views, computed columns, indexes, and UDFs — and a **Debugger** that diagnoses failing or stale pipelines using CLI inspection and SDK validation. Both agents encode Pixeltable-specific best practices and anti-patterns so you avoid common pitfalls.

Two slash commands round out the plugin: `/scaffold` generates new Pixeltable projects from templates (knowledge bases, chat agents, audio transcription, video search, and more) and `/add-provider` walks you through wiring up any supported AI provider as a computed column in your tables.

**How to use:** Type `/scaffold` to create a new Pixeltable project from a template. Use `/add-provider` to integrate an AI provider like OpenAI or Anthropic into your pipeline. Ask questions like "design a RAG pipeline for PDF documents", "debug why my computed column returns empty results", or "set up a video search table with embedding indexes" to get expert Pixeltable guidance from the built-in agents.

## What’s included

### Skills

- **pixeltable**: Build multimodal AI apps with Pixeltable. One application file (app.py) declares TableModel tables and FastAPIRouter routes. Create tables with pxt schema update. Start HTTP with pxt service update. I…

### Commands

- **/add-provider**: Add an AI provider call as a Pixeltable computed column (correct import + output shape).
- **/scaffold**: Start a Pixeltable project with pxt init and a CLI example file.

### Agents

- **pixeltable-debugger**: Diagnoses failing or stale Pixeltable pipelines. Errored computed columns, no-op recomputes, retrieval problems, rate limits, deprecated-API misuse. Use when Pixeltable code errors, returns empty/stal…
- **pixeltable-pipeline-architect**: Designs Pixeltable TableModel schemas. Tables, views/iterators, computed columns, embedding indexes, and UDFs. Use when the user needs to model a data/AI workflow or decide between a view, a computed…

### Hooks

- **PostToolUse**: Runs after a tool call
- **SessionStart**: Runs when a session starts
