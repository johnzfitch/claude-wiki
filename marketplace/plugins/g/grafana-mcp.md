---
title: "Grafana (self-hosted)"
source_url: https://claude.com/marketplace/plugins/grafana-mcp
description: "For self-hosted Grafana, or any Grafana with a service-account token: dashboards, Prometheus, Loki, alerting, incidents, and OnCall via the Grafana MCP server, run locally in Docker."
updated: 2026-12-28
---

# Grafana (self-hosted)

For self-hosted Grafana, or any Grafana with a service-account token: dashboards, Prometheus, Loki, alerting, incidents, and OnCall via the Grafana MCP server, run locally in Docker.

[Add to Claude](https://claude.ai/plugins/id/9ffe9bb0-06d6-4adb-8a32-5677385b3094%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install grafana-mcp@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Logs and errors, Automation and workflows, Servers and cloud
- **Source:** [GitHub](https://github.com/grafana/ai-marketplace/tree/HEAD/plugins/grafana-mcp)
- **Listed:** June 2026
- **More info:** [Developer website](https://github.com/grafana/ai-marketplace/tree/main/plugins/grafana-mcp)

Connects Claude Code to a live Grafana instance via the official Grafana MCP server, adding 40+ tools for AI-assisted observability workflows. Manage dashboards, datasources, alerting rules, incidents, and on-call schedules directly from your editor. Query Prometheus metrics and Loki logs, create and patch dashboards, manage contact points, and deep-link to specific panels — all through natural language.

The plugin runs the official `grafana/mcp-grafana` Docker image and covers nine major tool categories: Dashboards (search, summarize, patch), Datasources (list, retrieve), Prometheus (query execution, metric exploration), Loki (log and metric analysis), Alerting (rule and contact point management), Incidents (creation and activity tracking), OnCall (schedule and shift visibility), Navigation (deep linking), and Annotations (CRUD and tag management).

Requires Docker and a Grafana service account token. Viewer role provides read access; Editor role enables write operations. Works with both self-hosted Grafana and Grafana Cloud instances.

**How to use:** After installing and configuring your Grafana URL and service account token, try prompts like: `"Show me all dashboards related to API latency"`, `"Query Prometheus for the p99 request duration over the last hour"`, `"Create an alert rule for when error rate exceeds 5%"`, `"Search Loki logs for errors in the auth service"`, or `"List all active incidents and their current status"`.

## What’s included

### Connectors

- **Grafana**: Runs on your computer

### Skills

- **grafana-mcp-tools**: Install, configure, and use the Grafana MCP server (mcp-grafana) effectively. Covers setup via Docker or binary, environment variables, CLI flags, choosing tools, RBAC, and best practices for context…
