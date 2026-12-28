---
title: "Chatbase"
source_url: https://claude.com/marketplace/plugins/chatbase
description: "Official MCP server for your AI customer support chatbot and help desk: work tickets, fix wrong answers, update knowledge, review conversations, leads and call…"
updated: 2026-12-28
---

# Chatbase

Official MCP server for your AI customer support chatbot and help desk: work tickets, fix wrong answers, update knowledge, review conversations, leads and calls.

[Add to Claude](https://claude.ai/directory/48ba489e-160f-4965-913b-667cce063da2)

- **Developer tier:** Verified
- **Categories:** Communication, Data & analytics, Productivity, Sales & marketing
- **Made by:** [Chatbase](https://www.chatbase.co/)
- **Sign-in:** Required
- **Plugin URL:** `https://mcp.chatbase.co/api/mcp`
- **Listed:** September 2026
- **More info:** [Documentation](https://www.chatbase.co/docs/developer-guides/mcp), [Support](mailto:support@chatbase.co), [Privacy policy](https://www.chatbase.co/legal/privacy)

The official Chatbase customer support MCP server and Claude connector. Chatbase is an AI customer support platform and AI agent builder for customer service and customer experience. Teams train AI chatbots on their own documents, help center and private data (a no-code knowledge base) and run them as live chat on their website, WhatsApp, Instagram, Messenger, Slack and email, and as AI voice agents on the phone. Human handoff goes through the Chatbase help desk, HubSpot or Salesforce. Agents also take ecommerce actions such as Shopify orders and Stripe refunds, and handle lead generation and lead capture, with leads sent to your CRM or Zapier.

What Claude can do in your Chatbase workspace:

Help desk ticketing: search, read, create and update support tickets, reply to customers, add internal notes, and check teams and statuses.

Fix wrong answers: search and export conversations and call transcripts, find the questions your AI agent could not answer, then add or edit knowledge sources (links, text, Q&A) and retrain.

Leads: read the leads and customer data your agents collect, for follow-up in your CRM.

Analytics: conversations, sentiment, escalations and ratings per agent.

Agents: create, clone and update support agents, for example one per store, brand or agency client, and configure actions and widgets.

Example requests: "Find the questions my agent couldn't answer this week and turn the top ones into Q&A." "Rank today's leads as hot, warm or cold." "Our return window is now 45 days, not 30: update my agent." "Write this week's support report for leadership."

Setup and access: remote MCP server, nothing to install. Sign in with Chatbase over OAuth 2.1, no API key. You choose permissions per resource, read-only is supported, and delete and export are off by default. Works in Claude, Claude Code and any MCP client. A Chatbase account is required.

## Tools

`chatbase_list_agents`, `chatbase_create_agent`, `chatbase_create_source`, `chatbase_search_conversations`, `chatbase_list_tickets`, `chatbase_get_agent_analytics`, `chatbase_create_ticket_message`, `chatbase_update_ticket`, `chatbase_open_app`, `chatbase_whoami`, `chatbase_chat`, `chatbase_get_agent`, `chatbase_clone_agent`, `chatbase_update_agent`, `chatbase_update_agent_styles`, `chatbase_update_agent_auto_retrain`, `chatbase_delete_agent`, `chatbase_list_sources`, `chatbase_get_source`, `chatbase_get_sources_summary`, `chatbase_update_source`, `chatbase_delete_source`, `chatbase_export_conversations`, `chatbase_update_conversation`, `chatbase_delete_conversation`, `chatbase_list_collected_data`, `chatbase_list_activity_segments`, `chatbase_list_attendance_rows`, `chatbase_get_product_report`, `chatbase_update_product_finding`, `chatbase_search_tickets`, `chatbase_get_ticket`, `chatbase_create_ticket`, `chatbase_list_ticket_messages`, `chatbase_list_ticket_statuses`, `chatbase_list_helpdesk_teams`, `chatbase_list_actions`, `chatbase_get_action`, `chatbase_create_action`, `chatbase_update_action`, `chatbase_delete_action`, `chatbase_get_action_config`, `chatbase_patch_action_config`, `chatbase_test_action_endpoint`, `chatbase_list_procedures`, `chatbase_get_procedure`, `chatbase_create_procedure`, `chatbase_update_procedure`, `chatbase_delete_procedure`, `chatbase_get_widget_reference`, `chatbase_list_widgets`, `chatbase_get_widget`, `chatbase_create_widget`, `chatbase_update_widget`, `chatbase_delete_widget`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
