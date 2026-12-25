---
title: "Context7 | Claude by Anthropic"
source_url: "https://www.claude.com/plugins/context7"
category: "08-Plugins-Skills"
fetched_at: "2026-12-25T06:24:18Z"
last_modified: "Fri, 25 Dec 2026 06:20:56 GMT"
tags: ["plugins"]
---

# Context7

Upstash Context7 MCP server for up-to-date documentation lookup. Connects to Context7's hosted remote MCP server (https://mcp.context7.com/mcp) — no local Node.js or npx required — to pull version-specific documentation and code examples directly from source repositories into your LLM context. Authenticate with Context7 when prompted.

[Add to Claude](https://claude.ai/plugins/id/d5615f22-570b-4276-a463-7263edeba13e%40anthropic-plugin-directory)

(opens in new tab)

- 

  Developer tier

  Verified plugins come from developers whose identity Anthropic has verified. [Learn more](https://claude.com/docs/connectors/verification).

  Verified
- 

  Install in
  Claude Code
- 

  Categories [Engineering](https://www.claude.com/marketplace/plugins?department=department-engineering), [Code](https://www.claude.com/marketplace/plugins?topic=topic-code), [Reference docs](https://www.claude.com/marketplace/plugins?topic=topic-reference-docs)
- 

  Installs 417,801

- 

  Source [GitHub](https://github.com/anthropics/claude-plugins-official/tree/c9308d8f85c0dd11919e9c9620743e5246980241/external_plugins/context7)
- 

  Listed November 2025

Context7 is an MCP server that delivers up-to-date, version-specific documentation and code examples directly into your prompts. It solves a common problem with LLMs: outdated training data leading to hallucinated APIs and deprecated code patterns. Instead of relying on stale information, Context7 pulls current documentation straight from source repositories.

The plugin provides two main tools: **resolve-library-id** for matching library names to Context7-compatible identifiers, and **query-docs** for retrieving documentation for specific libraries. You can even target specific versions by mentioning them in your prompt.

**How to use:** Simply add "use context7" to any prompt where you need current documentation. For example: "Create a Next.js middleware that checks for a valid JWT in cookies. use context7" or "Configure a Cloudflare Worker script to cache JSON API responses. use context7". You can also specify exact libraries with "use library /supabase/supabase for API and docs".

## What’s included


Connectors (1)

- Context7Connects to mcp.context7.com
  [Connect Context7 (opens in new tab)](https://claude.ai/directory/37153cd7-b17c-470e-8b46-007e2859e0f3)

## Related plugins

[View all plugins](https://www.claude.com/marketplace/plugins)

### [Superpowers](https://www.claude.com/marketplace/plugins/superpowers)

Anthropic verified

Core skills library for Claude Code: TDD, debugging, collaboration patterns, and proven techniques


Add Superpowers in Claude (opens in new tab)

### [Supabase](https://www.claude.com/marketplace/plugins/supabase-connector)

Anthropic verified

Auto-connect

Manage databases, authentication, and storage


Add Supabase in Claude (opens in new tab)

### [Vercel](https://www.claude.com/marketplace/plugins/vercel-connector)

Anthropic verified

Auto-connect

Analyze, debug, and manage projects and deployments


Add Vercel in Claude (opens in new tab)

### [Context7](https://www.claude.com/marketplace/plugins/context7-connector)

Anthropic verified

Up-to-date docs for LLMs and AI code editors


Add Context7 in Claude (opens in new tab)

### [Cloudflare](https://www.claude.com/marketplace/plugins/cloudflare-connector)

Anthropic verified

Build websites and applications, and manage your Cloudflare account


Add Cloudflare in Claude (opens in new tab)

### [Playwright](https://www.claude.com/marketplace/plugins/playwright)

Anthropic verified

Browser automation and end-to-end testing MCP server by Microsoft. Enables Claude to interact with web pages, take screenshots, fill forms, click elements, and perform automated browser testing workflows.


Add Playwright in Claude (opens in new tab)

View more
