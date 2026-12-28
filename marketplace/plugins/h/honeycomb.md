---
title: "Honeycomb"
source_url: https://claude.com/marketplace/plugins/honeycomb
description: "Skills, agents, and workflows for Honeycomb observability — query patterns, production investigations, SLOs, OpenTelemetry instrumentation, and Beeline migration. Designed to complement the Honeycomb MCP server."
updated: 2026-12-28
---

# Honeycomb

Skills, agents, and workflows for Honeycomb observability — query patterns, production investigations, SLOs, OpenTelemetry instrumentation, and Beeline migration. Designed to complement the Honeycomb MCP server.

[Add to Claude](https://claude.ai/plugins/id/a75110f3-b1a7-4cf6-a74a-014eabe14ae0%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install honeycomb@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, AI models and agents, Logs and errors
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/honeycombio/agent-skill/tree/HEAD/honeycomb)
- **Listed:** June 2026
- **More info:** [Developer website](https://docs.honeycomb.io/integrations/mcp/)

Skills, agents, and workflows for Honeycomb observability — query patterns, production investigations, SLOs, OpenTelemetry instrumentation, and Beeline migration. Designed to complement the Honeycomb MCP server.

## What’s included

### Connectors

- **Honeycomb**: Connects to mcp.honeycomb.io
  - Plugin URL: `https://mcp.honeycomb.io/mcp`
  - Sign-in: Required
  - Tools: `feedback`, `get_dataset`, `get_dataset_columns`, `get_environment`, `get_query_history`, `get_slos`, `get_team_info`, `get_trace`, `get_triggers`, `list_datasets`, `list_environments`, `run_unsaved_query`, `search_columns`

### Skills

- **beeline-migration**: Migrating from Honeycomb Beelines (End of Life) to OpenTelemetry. Trigger phrases: "migrate from Beelines", "upgrade from Beeline to OpenTelemetry", "migrate to OTel", "replace Beelines", "Beeline end…
- **create-honeycomb-board**: Design and create a Honeycomb board (dashboard) with queries and SLOs. Trigger phrases: "make a board", "build a dashboard", "create a Honeycomb board", "make a dashboard in Honeycomb", "set up a boar…
- **metrics-queries**: Querying OpenTelemetry metrics datasets in Honeycomb, whose rules differ from trace/event datasets: bare COUNT, RATE_SUM, RATE_AVG, RATE_MAX and CONCURRENCY are forbidden, temporal aggregation is auto…
- **observability-fundamentals**: First principles of observability: wide events, high cardinality, the core analysis loop, events vs metrics vs logs, and how instrumentation connects to debugging. Trigger phrases: "what is observabil…
- **otel-genai-instrumentation**: Instrumenting GenAI/LLM applications with OpenTelemetry for Honeycomb, including content capture and agent failure detection. Trigger phrases: "instrument my GenAI app", "add tracing to LLM calls", "t…
- **otel-instrumentation**: OpenTelemetry SDK setup, custom instrumentation, and sending data to Honeycomb. Trigger phrases: "instrument my app", "add tracing", "set up OpenTelemetry", "configure OTel", "add custom spans", "add…
- **otel-migration**: Retrofitting OpenTelemetry into an existing, uninstrumented application. Trigger phrases: "migrate existing app to OTel", "add OpenTelemetry to existing project", "retrofit OTel into my codebase", "th…
- **production-investigation**: Workflows for investigating production issues in Honeycomb: context priming, broad query, BubbleUp, trace analysis, verification, and chaining results between steps to a root cause. Trigger phrases: "…
- **query-patterns**: Constructing and interpreting Honeycomb queries on trace, log and event datasets: operation selection (percentiles not AVG, HEATMAP for distributions), relational fields (root., parent., any., none.),…
- **slos-and-triggers**: Interpreting Honeycomb SLO compliance, burn rates and trigger status, and what to do about them: detecting misconfigured SLIs, freezing deploys vs paging on-call, designing burn alert thresholds. Load…
- **verify-recent-trace**: Find a recent trace in Honeycomb, to see what happened in a recent test. Use when asked to "verify in Honeycomb", "find the most recent trace", or "show me the trace".

### Commands

- **/honeycomb-setup**: Set up the Honeycomb MCP server connection for Claude Code

### Agents

- **honeycomb-investigator**: Use this agent when the user needs an autonomous, multi-step investigation of a production issue using Honeycomb. Examples: \<example> Context: User received a PagerDuty alert about high latency user:…
- **instrumentation-advisor**: Use this agent when the user wants to improve their application's observability by analyzing their codebase against what Honeycomb actually receives. This agent autonomously scans code, queries Honeyc…

### Hooks

- **PostToolUse**: Runs after a tool call
- **PreToolUse**: Runs before a tool call
