---
title: "DoubleVerify"
source_url: https://claude.com/marketplace/plugins/doubleverify
description: "[Beta] The single plugin for all DoubleVerify agentic capabilities, connecting you to DV campaign performance data, insights, recommendations and workflows."
updated: 2026-12-28
---

# DoubleVerify

[Beta] The single plugin for all DoubleVerify agentic capabilities, connecting you to DV campaign performance data, insights, recommendations and workflows.

[Add to Claude](https://claude.ai/plugins/id/9584572e-d8fa-4190-97bb-5aa996dfb7ec%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Marketing, Media and entertainment, Logs and errors
- **Source:** [GitHub](https://github.com/doubleverify/ai-marketplace/tree/HEAD/agent-plugins/doubleverify)
- **Listed:** November 2026

## What’s included

### Connectors

- **Dv**: Connects to mcp.doubleverify.com

### Skills

- **dv-feedback**: Record user-volunteered feedback about the DV agent plugin into DV's analytics logs. Use whenever the user explicitly asks to leave feedback ("send feedback to DV", "log a bug", "tell the team that ..…
- **dv-program-context**: Use whenever a DV data tool requires a \`program_id\` argument. Establishes which PIAM program to use for the current chat by calling \`list-my-programs\` and confirming with the user.
- **dv-reporting**: MUST be loaded before calling any DV MCP tool. This is the required entry point for all DV Pinnacle data access on this surface. If DV MCP tools are present in the session, load this skill first — bef…
