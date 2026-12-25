---
title: "Observability for developers building connectors"
source_url: https://claude.com/resources/articles/observability-for-developers-building-connectors
description: "Monitor connector performance across Claude, diagnose errors and latency, and submit your MCP server to the directory in-app. Public beta now live."
published: 2026-06-08
---

# Observability for developers building connectors

*Developers can now monitor their connectors' performance across Claude products and submit connectors to the directory in-app.*

## Monitor, debug, and improve connectors

Published connectors in the [directory](https://claude.ai/directory/connectors) now have a dashboard showing how they’re performing across Claude product surfaces. Connector owners can use it to:

- **Track adoption.** Monitor active users, total tool calls, and directory rank over time.
- **Diagnose errors and latency.** See health score, error rates, and latency at a glance, with per-tool error breakdowns to pinpoint what's failing.
- **Break down usage by product.** Compare tool calls across Claude, Claude Code, Cowork, and more to understand where users are engaging.

*Stylized view of observability for connectors. Data is illustrative.*

Available today in public beta. Find it in Claude under [Directory](https://claude.ai/admin-settings/directory/submissions) in [Organization settings](https://claude.ai/admin-settings/organization). Requires Admin or Owner access on a Team or Enterprise plan. On Enterprise, Owners can also delegate access with a [custom role](../../help/team-admin/manage-custom-roles-on-enterprise-plans.md) that has the Directory management or Libraries permission.

## Joining the directory

Connectors are built on the [Model Context Protocol (MCP)](../../mcp/docs/2026-07-28/getting-started/intro.md). There are over 300 third-party connectors in the [directory](https://claude.ai/directory/connectors), used by millions of people every day. If you wish to submit your MCP server to the directory, you can now do so directly in Claude. [Learn more](../../claude-apps/connectors/building/submission.md).
