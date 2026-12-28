---
title: "Monta"
source_url: https://claude.com/marketplace/plugins/monta
description: "Operate EV charging infrastructure through the Monta API. Connects Claude to Monta's hosted MCP server so you can list sites and charge points, inspect charges and their cost breakdowns, pull charger and utilisation reports, investigate failed or stuck sessions, and manage teams, price groups, and webhooks. Requires Monta API credentials (Client ID and Client Secret) created in Monta Hub. Run…"
updated: 2026-12-28
---

# Monta

Operate EV charging infrastructure through the Monta API. Connects Claude to Monta's hosted MCP server so you can list sites and charge points, inspect charges and their cost breakdowns, pull charger and utilisation reports, investigate failed or stuck sessions, and manage teams, price groups, and webhooks. Requires Monta API credentials (Client ID and Client Secret) created in Monta Hub. Run /monta:setup after installing.

[Add to Claude](https://claude.ai/plugins/id/1b9cbd51-3200-44dd-9757-65459b57633b%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Operations, Energy, APIs, Logs and errors, Servers and cloud, Tickets and tasks
- **Source:** [GitHub](https://github.com/monta-app/claude-plugin-monta)
- **Listed:** September 2026
- **More info:** [Developer website](https://developer.monta.com/)

## What’s included

### Connectors

- **Monta API**: Connects to partner-api-mcp.monta.app

### Skills

- **monta-api**: Core knowledge for working with the Monta API through the Monta MCP tools. Use whenever the user asks about Monta, EV charge points, chargers, charging sessions, sites, teams, wallets, price groups, c…
- **monta-charger-troubleshooting**: Find out why a Monta charge point is failing by asking Monta AI about it. Use when the user asks why a charger, charge point or charging station fails, won't charge, keeps stopping, delivers no energy…
- **monta-charging-operations**: Step-by-step workflows for EV charging operators using Monta. Use when the user wants to investigate a failed, stuck, or zero-kWh charge, check why a charger is offline or in error, pull site or charg…
- **setup**: Connect Claude to the Monta API and verify the connection. Use when the user installs the Monta plugin, runs /monta:setup, asks how to get Monta API credentials, or when Monta tools are missing, retur…

### Commands

- **/charge-point**: Deep dive on one Monta charge point: status, connectors, recent charges, statistics, and logs
- **/charge-points**: List Monta charge points with their current state, optionally filtered by site, team, or state
- **/charger-report**: Pull the Monta charger report (sessions and kWh per charge point) for a team and period and summarise it
- **/charges**: Show recent Monta charging sessions for a period with a summary of energy, revenue, and failures
- **/diagnose**: Ask Monta AI why a charge point is failing, from its recent failed and zero-energy charges
- **/help**: Show what the Monta plugin can do, grouped by area, with example prompts
- **/sites**: List Monta sites with charge point counts and availability
- **/teams**: List Monta teams with type, currency, frozen state, and site or charge point counts
- **/wallet**: Show a Monta team's wallets, balances, and recent wallet transactions
- **/webhooks**: Show the Monta webhook configuration and recent deliveries, including failures
