---
title: "Context7"
source_url: https://claude.com/marketplace/plugins/context7
description: "Upstash Context7 MCP server for up-to-date documentation lookup. Connects to Context7's hosted remote MCP server (https://mcp.context7.com/mcp) — no local Node.js or npx required — to pull version-specific documentation and code examples directly from source repositories into your LLM context. Authenticate with Context7 when prompted."
updated: 2026-12-28
---

# Context7

Upstash Context7 MCP server for up-to-date documentation lookup. Connects to Context7's hosted remote MCP server (https://mcp.context7.com/mcp) — no local Node.js or npx required — to pull version-specific documentation and code examples directly from source repositories into your LLM context. Authenticate with Context7 when prompted.

[Add to Claude](https://claude.ai/plugins/id/d5615f22-570b-4276-a463-7263edeba13e%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install context7@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code, Reference docs
- **Source:** [GitHub](https://github.com/anthropics/claude-plugins-official/tree/HEAD/external_plugins/context7)
- **Listed:** November 2025

Context7 is an MCP server that delivers up-to-date, version-specific documentation and code examples directly into your prompts. It solves a common problem with LLMs: outdated training data leading to hallucinated APIs and deprecated code patterns. Instead of relying on stale information, Context7 pulls current documentation straight from source repositories.

The plugin provides two main tools: **resolve-library-id** for matching library names to Context7-compatible identifiers, and **query-docs** for retrieving documentation for specific libraries. You can even target specific versions by mentioning them in your prompt.

**How to use:** Simply add "use context7" to any prompt where you need current documentation. For example: "Create a Next.js middleware that checks for a valid JWT in cookies. use context7" or "Configure a Cloudflare Worker script to cache JSON API responses. use context7". You can also specify exact libraries with "use library /supabase/supabase for API and docs".

## What’s included

### Connectors

- **Context7**: Connects to mcp.context7.com
  - Plugin URL: `https://mcp.context7.com/mcp`
  - Sign-in: Required
  - Tools: `resolve-library-id`, `query-docs`
