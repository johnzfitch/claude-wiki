---
title: "Zapier for Customer Support"
source_url: https://claude.com/marketplace/plugins/zapier-for-customer-support
description: "Work the support queue in Zendesk, Freshdesk, Help Scout, Intercom and Front: find tickets and read their history, draft replies for agent approval, look up the customer's Recharge subscription, ShipStation shipment or Vitally account, escalate bugs to GitHub, GitLab or Shortcut, flag urgent tickets and send a daily ticket digest. Works through Zapier, once from a chat or as an automation for…"
updated: 2026-12-28
---

# Zapier for Customer Support

Work the support queue in Zendesk, Freshdesk, Help Scout, Intercom and Front: find tickets and read their history, draft replies for agent approval, look up the customer's Recharge subscription, ShipStation shipment or Vitally account, escalate bugs to GitHub, GitLab or Shortcut, flag urgent tickets and send a daily ticket digest. Works through Zapier, once from a chat or as an automation for every new ticket.

[Add to Claude](https://claude.ai/plugins/id/450c4067-6936-4d26-9378-4f8a8b49b945%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** Zapier
- **Categories:** Customer support, Code, Contacts and leads, Files and documents, Tickets and tasks
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/zapier/mcp/tree/HEAD/plugins/zapier-customer-support)
- **Listed:** December 2026
- **More info:** [Developer website](https://zapier.com/mcp), [Privacy policy](https://zapier.com/privacy)

## What’s included

### Connectors

- **Zapier**: Connects to mcp.zapier.com
  - Plugin URL: `https://mcp.zapier.com/api/v1/connect`
  - Sign-in: Required
  - Tools: `create_workflow`, `search_triggers`, `execute_zapier_write_action`, `execute_zapier_read_action`, `discover_zapier_actions`, `inspect_zapier_actions`, `enable_zapier_action`, `run_workflow`, `enable_workflow`, `publish_workflow_draft`, `create_workflow_draft`, `update_workflow_draft`, `run_workflow_draft`, `import_zap_to_workflow`, `list_workflows`, `get_workflow`, `list_workflow_runs`, `check_workflow_run`, `get_run_output`, `get_trigger_fields`, `get_trigger_field_choices`, `get_trigger_run`, `update_workflow`, `disable_workflow`, `delete_workflow`, `list_workflow_versions`, `get_workflow_version`, `list_workflow_drafts`, `get_workflow_draft`, `discard_workflow_draft`, `write_code_action`, `list_zapier_connections`, `manage_zapier_connections`, `disable_zapier_action`, `auto_provision_mcp`, `list_zapier_skills`, `get_zapier_skill`, `create_zapier_skill`, `update_zapier_skill`, `delete_zapier_skill`, `get_configuration_url`, `send_feedback`

### Skills

- **customer-context**: Looks up the customer behind a ticket through Zapier, with Recharge subscriptions, ShipStation shipments, Vitally accounts, Kustomer profiles and Shopify orders, so the agent replies with the full pic…
- **daily-ticket-digest**: Sends a digest of the open queue from Zendesk, Freshdesk, Help Scout or Front through Zapier each weekday by Slack or email, with new tickets since yesterday, tickets waiting on the team and the oldes…
- **escalate-to-engineering**: Turns a support ticket into a GitHub or GitLab issue or a Shortcut story through Zapier, with what the customer saw and the steps to reproduce, then notes the link on the ticket in Zendesk, Freshdesk…
- **support-setup**: Sets up Zapier for a support team by connecting the help desk (Zendesk, Freshdesk, Help Scout, Intercom or Front) and Slack, then showing the open queue and one ticket worth answering. Use when the us…
- **ticket-lookup-reply**: Finds tickets and conversations in Zendesk, Freshdesk, Help Scout, Intercom or Front through Zapier, reads the history, says where things stand and drafts a reply for agent approval. Use when the user…
- **urgent-ticket-alerts**: Spots urgent and VIP tickets in Zendesk, Freshdesk, Help Scout or Intercom through Zapier and tells the right person in Slack or email, once for today's queue or for every new ticket that mentions an…

### Hooks

- **SessionStart**: Runs when a session starts
