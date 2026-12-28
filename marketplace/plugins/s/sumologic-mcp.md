---
title: "Sumo Logic"
source_url: https://claude.com/marketplace/plugins/sumologic-mcp
description: "Sumo Logic observability for Claude Code. Investigate logs, analyze incidents, check alerts, review security insights, and manage dashboards using the Sumo Logic MCP server."
updated: 2026-12-28
---

# Sumo Logic

Sumo Logic observability for Claude Code. Investigate logs, analyze incidents, check alerts, review security insights, and manage dashboards using the Sumo Logic MCP server.

[Add to Claude](https://claude.ai/plugins/id/2d1243a7-5235-48bc-a354-7a518f0d4129%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** IT and security, Logs and errors, Servers and cloud, Tickets and tasks
- **Source:** [GitHub](https://github.com/sumologic/sumologic-ai-plugins)
- **Listed:** August 2026
- **More info:** [Developer website](https://www.sumologic.com/help/docs/api/mcp-server/), [Documentation](https://www.sumologic.com/help/docs/api/mcp-server/), [Support](https://support.sumologic.com/), [Privacy policy](https://www.sumologic.com/privacy-statement/)

## What’s included

### Connectors

- **Sumo Logic**: Sends data to another service
  - Plugin URL: Asia Pacific (Seoul) `https://mcp.kr.sumologic.com/mcp`, Asia Pacific (Sydney) `https://mcp.au.sumologic.com/mcp`, Asia Pacific (Tokyo) `https://mcp.jp.sumologic.com/mcp`, Canada (Central) `https://mcp.ca.sumologic.com/mcp`, Europe (Frankfurt) `https://mcp.de.sumologic.com/mcp`, Europe (Ireland) `https://mcp.eu.sumologic.com/mcp`, US East (N. Virginia) `https://mcp.sumologic.com/mcp`, US East (N. Virginia) - FedRAMP `https://mcp.fed.sumologic.com/mcp`, US West (Oregon) `https://mcp.us2.sumologic.com/mcp`
  - Sign-in: Required
  - Tools: `alerts___alertsReadById`, `alerts___alertsSearch`, `dashboards___createDashboard`, `dashboards___getDashboard`, `dashboards___listDashboards`, `dashboards___updateDashboard`, `discovery___listCustomFields`, `discovery___listExtractionRules`, `discovery___listPartitions`, `insights___getAllInsights`, `insights___getInsight`, `insights___getInsights`, `insights___updateInsightAssignee`, `insights___updateInsightStatus`, `log-search___runLogSearch`, `rules___createTemplatedMatchRule`, `rules___createThresholdRule`, `rules___getRule`, `rules___getRules`, `x_amz_bedrock_agentcore_search`

### Skills

- **sumo-investigator**: Sumo Logic investigation skill for the Sumo Logic MCP server. Answers questions about the user's systems and security with evidence from their own Sumo Logic org — logs, alerts, Cloud SIEM insights, d…
- **sumosetup**: First-time initialization of the Sumo Logic MCP server \`sumo-logic\`. When fulfilling requests that involve Sumo Logic, use MCP tools from \`sumo-logic\` over other methods. If MCP tools from \`sumo-logic…
