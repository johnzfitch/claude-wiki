---
title: "Sumo Logic"
source_url: https://claude.com/marketplace/plugins/sumo-logic
description: "Query logs, investigate security insights, search alerts, and manage dashboards across your Sumo Logic environment."
updated: 2026-12-28
---

# Sumo Logic

Query logs, investigate security insights, search alerts, and manage dashboards across your Sumo Logic environment.

[Add to Claude](https://claude.ai/directory/11062319-9e92-4c64-8776-c34c01593fc1)

- **Developer tier:** Verified
- **Categories:** Data & analytics, Developer tools
- **Made by:** [Sumo Logic](https://www.sumologic.com/)
- **Sign-in:** Required
- **Plugin URL:** Asia Pacific (Seoul) `https://mcp.kr.sumologic.com/mcp`, Asia Pacific (Sydney) `https://mcp.au.sumologic.com/mcp`, Asia Pacific (Tokyo) `https://mcp.jp.sumologic.com/mcp`, Canada (Central) `https://mcp.ca.sumologic.com/mcp`, Europe (Frankfurt) `https://mcp.de.sumologic.com/mcp`, Europe (Ireland) `https://mcp.eu.sumologic.com/mcp`, US East (N. Virginia) `https://mcp.sumologic.com/mcp`, US East (N. Virginia) - FedRAMP `https://mcp.fed.sumologic.com/mcp`, US West (Oregon) `https://mcp.us2.sumologic.com/mcp`
- **Listed:** October 2026
- **More info:** [Documentation](https://www.sumologic.com/help/docs/api/mcp-server/), [Support](https://support.sumologic.com), [Privacy policy](https://www.sumologic.com/privacy-statement/)

Connect Claude to your Sumo Logic environment to query logs, investigate security insights, and manage operational dashboards through natural language.

\*\*Log Search\*\* — Run Sumo Logic queries with time-range filtering, aggregation, and auto-parsing. Discover partitions, custom fields, and field extraction rules to build targeted queries.

\*\*Cloud SIEM\*\* — List and investigate security insights by severity, entity, or status. Update insight status and assignees. Query and create detection rules (match and threshold rules).

\*\*Alerts\*\* — Search and retrieve alerts by status, severity, and monitor name.

\*\*Dashboards\*\* — Create, retrieve, list, and update dashboards.

Supports OAuth 2.0 authentication with deployment-specific regional endpoints. Requires a Sumo Logic account with MCP Server access enabled (enabled by default).

## Tools

`alerts___alertsReadById`, `alerts___alertsSearch`, `dashboards___createDashboard`, `dashboards___getDashboard`, `dashboards___listDashboards`, `dashboards___updateDashboard`, `discovery___listCustomFields`, `discovery___listExtractionRules`, `discovery___listPartitions`, `insights___getAllInsights`, `insights___getInsight`, `insights___getInsights`, `insights___updateInsightAssignee`, `insights___updateInsightStatus`, `log-search___runLogSearch`, `rules___createTemplatedMatchRule`, `rules___createThresholdRule`, `rules___getRule`, `rules___getRules`, `x_amz_bedrock_agentcore_search`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
