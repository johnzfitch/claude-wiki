---
title: "Elmah.io"
source_url: https://claude.com/marketplace/plugins/elmah-io-elmahio
description: "Error monitoring and log management for your production apps. Query logs, investigate errors, track deployments, and check uptime — directly from Claude Code via the elmah.io MCP server."
updated: 2026-12-31
---

# Elmah.io

Error monitoring and log management for your production apps. Query logs, investigate errors, track deployments, and check uptime — directly from Claude Code via the elmah.io MCP server.

[Add to Claude](https://claude.ai/plugins/id/4ac388e2-77fa-4e49-aa83-3a47a417392c%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** elmah.io
- **Categories:** Engineering, Logs and errors, Automation and workflows, Servers and cloud
- **Source:** [GitHub](https://github.com/elmahio/elmah-io-claude-plugin)
- **Listed:** December 2026
- **More info:** [Developer website](https://elmah.io/), [Privacy policy](https://elmah.io/legal/privacy-policy/)

## What’s included

### Connectors

- **Elmahio**: Connects to mcp.elmah.io

### Skills

- **check-uptime-status**: Check the status of uptime monitors in elmah.io. Use when the user wants to know if their services are up, or investigate a downtime event.
- **debug-production-error**: Investigate a specific production error in elmah.io. Use when the user reports an error, shares an error ID, stack trace, or asks what's going wrong in production.
- **investigate-frequent-errors**: Analyze the most common errors in a log to find the highest-impact issues to fix. Use when the user wants to understand their error landscape or prioritize what to fix next.
- **post-deployment-check**: Check for new or increased errors after a deployment. Use when the user just shipped code and wants to confirm nothing broke in production.

### Agents

- **deployment-watchdog**: Monitor for new errors and regressions after a deployment. Runs after you ship code and reports back with a health verdict once enough data has accumulated.
