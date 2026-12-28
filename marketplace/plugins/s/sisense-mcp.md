---
title: "Sisense MCP"
source_url: https://claude.com/marketplace/plugins/sisense-mcp
description: "Ask your Sisense natural language questions, get visuals and insights"
updated: 2026-12-28
---

# Sisense MCP

Ask your Sisense natural language questions, get visuals and insights

[Add to Claude](https://claude.ai/directory/30f0dbb6-13a8-491b-9e58-04a893d3cb84)

- **Developer tier:** Verified
- **Categories:** Data & analytics
- **Made by:** [Sisense Inc.](https://sisense.com/)
- **Sign-in:** Required
- **Plugin URL:** `https://mcp.sisense.com/mcp`
- **Listed:** August 2026
- **More info:** [Documentation](https://docs.sisense.com/main/SisenseLinux/mcp-server.htm), [Support](https://sisense.com/support/), [Privacy policy](https://sisense.com/about/legal/privacy-policy/)

Sisense connects Claude to your organization's analytics, so you can ask questions of governed company data in plain language and get answers grounded in the models your data team maintains. No query language, no dashboard hunting.

Admins, one setting first: add https://\*.claudemcpcontent.com to Sisense's CORS allowed origins. Without it, charts and dashboards don't render and users get text only.

Self-hosted Sisense: Add to Claude works only for Sisense Managed Cloud. Self-hosted customers add a custom connector with their own /mcp URL: https://docs.sisense.com/main/SisenseLinux/mcp-connect-ai-agent.htm

What you can do:

\- Discover the data sources your account can access

\- Inspect a model's tables and fields, and how they join

\- Ask a business question in plain language. Sisense builds and runs the query and returns the numbers.

\- Chart the result, then refine it: add a filter, switch the chart type, break a metric down another way. Each turn builds on the last.

\- Open an existing dashboard, or build one from charts in the chat, then filter it or add an AI summary. Dashboards are drafts in the chat and are never saved to Sisense.

\- Check your Pulses: see what fired, why, and the data behind it.

Charts and dashboards render as live Sisense visualizations in the conversation, using the same engine as your Sisense dashboards, so you can explore them instead of looking at a static image.

Access and governance: every request runs as the signed-in Sisense user, and existing permissions and data security apply unchanged. The connector never creates, edits or deletes dashboards, widgets, models or data. Running a Pulse on demand sends its notifications if it fires.

Before you connect, you need a Sisense account on an instance with Sisense Intelligence (Cloud-Linked Features) enabled, and access to the data you want to ask about.

## Tools

`getDataSources`, `getDataSourceFields`, `getDataPreview`, `buildQuery`, `loadSkill`, `createWidget`, `updateWidgetTitle`, `updateChartType`, `rebindWidgetQuery`, `updateWidgetSorting`, `updateChartTrendForecast`, `updateWidgetStyle`, `updateWidgetDataOptions`, `updateChartMeasureTypes`, `loadDashboard`, `createDashboard`, `addDashboardWidgets`, `removeDashboardWidgets`, `replaceDashboardWidgets`, `addDashboardFilters`, `addDashboardNarration`, `updateDashboardTitle`, `updateDashboardRowHeight`, `listPulses`, `getPulse`, `listPulseEvals`, `getPulseEval`, `getPulseEvalResults`, `listPulseNotifications`, `evaluatePulse`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
