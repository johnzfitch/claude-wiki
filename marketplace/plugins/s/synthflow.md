---
title: "Synthflow"
source_url: https://claude.com/marketplace/plugins/synthflow
description: "Connects Claude Code to the Synthflow AI voice-agent platform through its hosted MCP server, with skills for reviewing calls and auditing agent prompts, plus a docs-search connector."
updated: 2026-12-28
---

# Synthflow

Connects Claude Code to the Synthflow AI voice-agent platform through its hosted MCP server, with skills for reviewing calls and auditing agent prompts, plus a docs-search connector.

[Add to Claude](https://claude.ai/plugins/id/8cf09b95-db42-4ca3-a9e4-a4e1c206e061%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install synthflow@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Operations, AI models and agents, Files and documents, Logs and errors
- **Source:** [GitHub](https://github.com/synthflowai/anthropicplugin/tree/HEAD/plugins/synthflow)
- **Listed:** August 2026
- **More info:** [Developer website](https://docs.synthflow.ai/anthropic), [Documentation](https://docs.synthflow.ai/anthropic), [Support](https://synthflow.portal.usepylon.com/forms/bug-report), [Privacy policy](https://docs.synthflow.ai/privacy-policy), [Terms of service](https://docs.synthflow.ai/terms-conditions)

Connects Claude to the Synthflow AI voice-agent platform through Synthflow's hosted MCP server. Create and configure voice assistants, manage phone numbers, calls, knowledge bases and actions, and run agent simulations from Claude. Ships two skills: **call-review** audits an agent's recent calls for unresolved outcomes, repetition, dropout and compliance risks; **prompt-review** checks a voice-agent prompt for contradictions, missing context, tool/action alignment and escalation gaps before deployment. A docs-search connector lets Claude look up Synthflow setup and features without signing in.

**Example prompts**

- Create a new inbound support assistant with a friendly tone that greets callers and routes billing questions to a human.
- Pull the transcript and outcome of my last 10 calls and summarize the most common reasons people called.
- Review the last 100 calls for my Appointment Booking agent and flag anything that went wrong.
- Audit my workspace: which assistants have no phone number assigned, and which numbers are unused?

## What’s included

### Connectors

- **Synthflow**: Connects to mcp.synthflow.ai
  - Plugin URL: https://mcp.synthflow.ai/mcp `https://mcp.synthflow.ai/mcp`, https://mcp.us.synthflow.ai/mcp `https://mcp.us.synthflow.ai/mcp`, https://mcp.eu.synthflow.ai/mcp `https://mcp.eu.synthflow.ai/mcp`
  - Sign-in: Required
  - Tools: `add_knowledge_base_files`, `add_knowledge_base_item`, `attach_action_to_agent`, `attach_knowledge_base_to_agent`, `attach_phone_numbers_to_agent_pooling`, `batch_update_agents_by_filter`, `create_action`, `create_agent`, `create_contact`, `create_knowledge_base`, `create_phone_book`, `create_simulation_case`, `create_simulation_suite`, `delete_action`, `delete_agent`, `delete_knowledge_base`, `delete_knowledge_base_items`, `delete_phone_book`, `delete_simulation_case`, `delete_simulation_suite`, `detach_action_from_agent`, `detach_knowledge_base_from_agent`, `detach_phone_number_from_agent_pooling`, `execute_simulation_suite`, `fetch_url`, `get_action`, `get_agent`, `get_agent_actions`, `get_agent_knowledge_base`, `get_agent_version_diff`, `get_call_analytics`, `get_call_details`, `get_knowledge_base`, `get_more_tools`, `get_phone_book`, `get_simulation_session`, `get_webhook_log_detail`, `initialize_action`, `list_actions`, `list_agent_versions`, `list_agents`, `list_calls`, `list_contacts`, `list_integrations`, `list_knowledge_bases`, `list_phone_books`, `list_phone_numbers`, `list_simulation_cases`, `list_simulation_suites`, `list_simulations`, `list_subaccounts`, `list_voices`, `list_webhook_logs`, `publish_agent_draft`, `rollback_agent_version`, `save_learning`, `search_agents_by_prompt`, `search_docs`, `start_test_call`, `test_api_call`, `update_action`, `update_phone_book`
- **Synthflow Docs**: Connects to docs.synthflow.ai

### Skills

- **agency-audit**: Audit the agents across a Synthflow agency's subaccounts — check every location or client has the agents it needs (inbound agent on a number, the right language, voice and LLM, the expected actions an…
- **build-action**: Create, update, test, and attach Synthflow agent actions over MCP — custom HTTP actions, information extractors, transfers, SMS, real-time booking (Cal.com, GoHighLevel), IVR navigation, custom evalua…
- **build-knowledge-base**: Turn a website, document, FAQ or pasted content into a Synthflow knowledge base an agent can search during calls — reuse or create the knowledge base, split the content into well-named items, attach i…
- **call-report**: Build a call-volume and outcome report for a Synthflow agent, workspace, or agency — counts, durations, statuses, end-call reasons, call reasons from information extractors, transfer and booking resul…
- **call-review**: Review a batch of an agent's calls — by default the last 100, or a period the user names — read the transcripts, and report the problems with evidence. Use this whenever the user wants a call-quality…
- **debug-action**: Find out why a Synthflow action or webhook keeps failing, repeatedly or across calls, and fix it — custom HTTP actions that fail or return the wrong data, post-call webhooks that never arrive, booking…
- **diagnose-call**: Investigate what went wrong on one specific Synthflow call, or a few similar calls, that the user identifies by call id, phone number or time — a failed or missed transfer, a call cut off, the agent g…
- **prompt-review**: Review a Synthflow voice agent's prompt for contradictions, missing business context, unsafe action and transfer behaviour, escalation and end-call gaps, compliance risk, and regression risk between v…
- **regression-test**: Build and run simulated-caller tests against a Synthflow voice agent, then report which scenarios pass or fail with transcript evidence. Use this whenever the user wants to test an agent before or aft…
- **safe-agent-change**: Edit, publish or roll back a live Synthflow voice agent safely — record a baseline, save a draft, review the diff, publish only on approval, verify, and roll back if needed. Use this whenever the user…
