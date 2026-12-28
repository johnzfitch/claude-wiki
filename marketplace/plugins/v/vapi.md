---
title: "Vapi"
source_url: https://claude.com/marketplace/plugins/vapi
description: "Build, test, and manage Vapi voice AI agents from Claude: the Vapi connector plus skills for assistants, prompts, tools, calls, squads, phone numbers, webhooks, structured outputs, and simulations. Calls through the connector need your approval and open by saying an AI assistant is calling on your behalf; the skills tell Claude to do the same for direct API calls and to tell people when a call is…"
updated: 2026-12-28
---

# Vapi

Build, test, and manage Vapi voice AI agents from Claude: the Vapi connector plus skills for assistants, prompts, tools, calls, squads, phone numbers, webhooks, structured outputs, and simulations. Calls through the connector need your approval and open by saying an AI assistant is calling on your behalf; the skills tell Claude to do the same for direct API calls and to tell people when a call is recorded.

[Add to Claude](https://claude.ai/plugins/id/fd45f599-d772-442d-8f51-5cc7d1769778%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** Vapi
- **Categories:** AI models and agents, APIs, Servers and cloud
- **Source:** [GitHub](https://github.com/vapiai/skills/tree/HEAD/plugins/claude/vapi)
- **Listed:** December 2026
- **More info:** [Developer website](https://vapi.ai/), [Documentation](https://docs.vapi.ai/sdk/mcp-server), [Support](https://docs.vapi.ai/support), [Privacy policy](https://vapi.ai/privacy), [Terms of service](https://vapi.ai/terms-of-service)

## What’s included

### Connectors

- **Vapi**: Connects to mcp.vapi.ai
  - Plugin URL: `https://mcp.vapi.ai/mcp`
  - Sign-in: Required
  - Tools: `ask_vapi_docs`, `create_assistant`, `create_call`, `create_simulation`, `create_simulation_personality`, `create_simulation_scenario`, `create_simulation_suite`, `create_tool`, `get_api_schema`, `get_assistant`, `get_call`, `get_connection_info`, `get_phone_number`, `get_simulation_run`, `get_simulation_run_item`, `get_tool`, `list_assistants`, `list_calls`, `list_phone_numbers`, `list_simulation_personalities`, `list_simulation_runs`, `list_simulation_scenarios`, `list_simulation_suites`, `list_simulations`, `list_tools`, `load_skill`, `run_simulations`, `search_skills`, `send_feedback`, `update_assistant`, `update_tool`

### Skills

- **create-assistant**: Design, create, or validate saved and transient Vapi voice assistants. Use for new phone or web agents, production system prompts and first messages, saved-versus-transient architecture, model/voice/t…
- **create-call**: Create one-off outbound phone calls and web calls using the Vapi API. Place one outbound call at a time after user approval; connector phone calls open with an AI disclosure and a recording notice whe…
- **create-phone-number**: Plan, provision, import, route, update, and verify Vapi phone numbers through the public API. Use for Vapi-hosted US PSTN numbers, explicitly requested SIP addresses, Twilio/Vonage/Telnyx or BYO carri…
- **create-squad**: Design, create, update, and verify Vapi Squads and documented handoff tools through the public API. Use for choosing a single assistant versus a multi-assistant Squad, persistent or transient members,…
- **create-structured-output**: Design, create, inspect, update, attach, detach, preview, execute, and verify reusable Vapi Structured Outputs through public API or Server SDK workflows. Use for post-call extraction, typed call arti…
- **create-tool**: Select, define, create, inspect, update, attach, detach, and verify reusable Vapi tools through the public API. Use for native call-control tools, supported provider integrations, API Request tools, c…
- **setup-api-key**: Guide users through obtaining and configuring a Vapi API key. Use when the user needs to set up Vapi, when API calls fail due to missing keys, or when the user mentions needing access to Vapi's voice…
- **setup-webhook**: Configure Vapi server URLs and webhooks to receive real-time call events, transcripts, tool calls, and end-of-call reports. Use when setting up webhook endpoints, building tool servers, or integrating…
- **simulations**: Design, create, run, monitor, and maintain Vapi Simulations for assistants and squads. Use for turning plain-language requirements into a coverage plan or an agreed-requirements generated suite, simul…
- **vapi-prompt-builder**: Create, improve, or audit Vapi voice agent and Squad system prompts for production phone and web based voice agents. Use when the user wants help designing a Vapi assistant prompt, multi-assistant Squ…
