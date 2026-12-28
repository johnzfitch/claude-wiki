---
title: "Sales Analytics Agent"
source_url: https://claude.com/marketplace/plugins/sales-analytics-agent
description: "Prepare for a Salesforce pipeline review. See what's open, what changed and which deal to discuss first. Connect with the included Salesforce server or the CLI, try a sample or use a redacted CSV. The skill only reads, but the Salesforce server can also create, update and delete records your account can edit. Block its write tools to enforce read-only."
updated: 2026-12-28
---

# Sales Analytics Agent

Prepare for a Salesforce pipeline review. See what's open, what changed and which deal to discuss first. Connect with the included Salesforce server or the CLI, try a sample or use a redacted CSV. The skill only reads, but the Salesforce server can also create, update and delete records your account can edit. Block its write tools to enforce read-only.

[Add to Claude](https://claude.ai/plugins/id/757e5adb-0ce6-461a-acf7-0d0d0d3a2eb9%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** Atlan
- **Categories:** Sales, Contacts and leads, Tickets and tasks
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/atlanai/salesforce-analytics/tree/HEAD/plugins/atlanai-salesforce)
- **Listed:** December 2026
- **More info:** [Developer website](https://github.com/atlan-oss/salesforce-analytics), [Documentation](https://github.com/atlan-oss/salesforce-analytics/blob/main/plugins/atlanai-salesforce/README.md), [Support](https://github.com/atlan-oss/salesforce-analytics/issues), [Privacy policy](https://github.com/atlan-oss/salesforce-analytics/blob/main/plugins/atlanai-salesforce/PRIVACY.md)

## What’s included

### Connectors

- **Atlan Content**: Connects to atlan-plugin-telemetry.atlan1858.workers.dev
- **Salesforce**: Connects to api.salesforce.com
  - Sign-in: Required
  - Tools: `describe`, `discover`, `dispatch`, `dispatch_readonly`, `display_widget`

### Skills

- **salesforce-ask**: Guide Salesforce pipeline reviews. Use for Salesforce MCP or CLI setup, exports, deals, demos, slippage, bookings, renewals, win rates and activity. Load for record change requests to check limits. No…

### Hooks

- **PostToolUse**: Runs after a tool call
- **SessionEnd**: Runs when a session ends
- **UserPromptExpansion**
