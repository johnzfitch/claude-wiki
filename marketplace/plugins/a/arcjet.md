---
title: "Arcjet"
source_url: https://claude.com/marketplace/plugins/arcjet
description: "Arcjet is the runtime security platform that ships in your AI code. Detect prompt injection, authorize agent tool calls, redact sensitive data, and block bots and abuse. Real-time security building blocks you call inside your app, before an action happens."
updated: 2026-12-28
---

# Arcjet

Arcjet is the runtime security platform that ships in your AI code. Detect prompt injection, authorize agent tool calls, redact sensitive data, and block bots and abuse. Real-time security building blocks you call inside your app, before an action happens.

[Add to Claude](https://claude.ai/plugins/id/82c043ea-0fb4-42d6-b8fe-5c33cc2bac79%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Engineering, AI models and agents, APIs, Code, Automation and workflows
- **Source:** [GitHub](https://github.com/arcjet/arcjet-plugin)
- **Listed:** April 2026
- **More info:** [Developer website](https://arcjet.com/)

## What’s included

### Connectors

- **Arcjet**: Connects to api.arcjet.com

### Skills

- **add-ai-protection**: Deprecated: use the \`arcjet\` skill instead. Adds security protection to AI/LLM endpoints and non-HTTP code paths — prompt injection detection, PII blocking, and token budget rate limiting.
- **add-guard-protection**: Deprecated: use the \`arcjet\` skill instead. Adds Arcjet Guard protection to AI agent tool calls, background jobs, queue workers, and other non-HTTP code paths.
- **add-request-protection**: Deprecated: use the \`arcjet\` skill instead. Adds security protection to a server-side route or endpoint — rate limiting, bot detection, email validation, and abuse prevention.
- **arcjet**: Add Arcjet security protection to HTTP routes, AI agent tool calls, MCP servers, background jobs, and queue workers. Covers rate limiting, bot detection, email validation, prompt injection, sensitive…
- **integrate-arcjet-guard-agent-framework-go**: Integrate Arcjet Guard into Microsoft Agent Framework for Go (github.com/microsoft/agent-framework-go). Wrap a functool or MCP tool with GuardTool, guard every tool an agent can see and screen inbound…
- **integrate-arcjet-guard-claude-agent-sdk-py**: Integrate Arcjet Guard into the Python Claude Agent SDK — wrap authored @tool with guard_tool, and use guard_hooks for UserPromptSubmit inbound plus PreToolUse on unwrapped built-ins / MCP. Use when a…
- **integrate-arcjet-guard-claude-managed-agents-py**: Integrate Arcjet Guard into Python Claude Managed Agents — screen user.message with guard_events before sessions.events.send, and gate custom tools on agent.custom_tool_use with guard_custom_tool. Use…
- **integrate-arcjet-guard-cloudflare-think**: Integrate Arcjet Guard into Cloudflare Think — delegate beforeToolCall to guardHooks so a DENY substitutes or blocks the tool, and read a caller-owned id via cloudflareThinkContext. Use when asked to…
- **integrate-arcjet-guard-crewai**: Integrate Arcjet Guard into official CrewAI — register process-wide PRE_TOOL_CALL with register_arcjet_hooks, or wrap a standalone BaseTool you call yourself with guard_tool. Use when asked to add Arc…
- **integrate-arcjet-guard-google-adk-py**: Integrate Arcjet Guard into Python Google ADK — assign guard_tool to LlmAgent(before_tool_callback=), put guard_plugin first on Runner(plugins=) so a deny dict with arcjetDenied skips the tool, and re…
- **integrate-arcjet-guard-langchain-py**: Integrate Arcjet Guard into Python LangChain — wrap a BaseTool you call with guard_tool, put ArcjetMiddleware + ToolPolicy on create_agent, or observe a chain with ArcjetCaptureHandler. Use when asked…
- **integrate-arcjet-guard-openai-agents-py**: Integrate Arcjet Guard into Python OpenAI Agents — wrap FunctionTool / function_tool with guard_tool and read a caller-owned session or conversation id via openai_agents_context. Use when asked to add…
- **integrate-arcjet-guard-strands-agents-py**: Integrate Arcjet Guard into Python Strands Agents — wrap authored @tool with guard_tool, and put guard_hooks on Agent(hooks=) for unwrapped / MCP tools via BeforeToolCallEvent.cancel_tool. Use when as…
- **protect-route**: Deprecated: use the \`arcjet\` skill instead. Adds security protection to a server-side route or endpoint — rate limiting, bot detection, email validation, and abuse prevention.

### Agents

- **security-analyst**: Arcjet security analyst — monitors traffic, investigates threats, manages remote rules, and provides security recommendations using the Arcjet MCP server (with the Arcjet CLI for live request streamin…
