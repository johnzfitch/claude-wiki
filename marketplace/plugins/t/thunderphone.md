---
title: "ThunderPhone"
source_url: https://claude.com/marketplace/plugins/thunderphone
description: "Build, test and run AI phone agents from Claude: create agents, get numbers, place calls, run test suites and campaigns, and review recordings and transcripts."
updated: 2026-12-28
---

# ThunderPhone

Build, test and run AI phone agents from Claude: create agents, get numbers, place calls, run test suites and campaigns, and review recordings and transcripts.

[Add to Claude](https://claude.ai/directory/b2184228-bfe7-4a83-baf7-b8b95461a988)

- **Developer tier:** Verified
- **Categories:** Communication, Developer tools, Sales & marketing
- **Made by:** [ThunderPhone](https://thunderphone.com/)
- **Sign-in:** Required
- **Plugin URL:** `https://api.thunderphone.com/v1/mcp`
- **Listed:** September 2026
- **More info:** [Documentation](https://thunderphone.com/docs/guides/thunderphone-mcp-server), [Support](mailto:support@thunderphone.com), [Privacy policy](https://thunderphone.com/privacy)

ThunderPhone is a voice AI platform for phone agents that answer and place real calls. This connector gives Claude your ThunderPhone workspace.

What you can do:

\- Create an agent from a plain-language description, pick a voice and languages, attach a knowledge base, and deploy it.

\- Search for and provision phone numbers, or bring your own SIP/VoIP numbers.

\- Generate test scenarios, run simulated calls against a draft, and read per-scenario results before going live.

\- Place outbound calls and run campaigns, with pause and stop.

\- Review calls: status, transcript, grade, recording link and exports.

\- Import existing agents from Vapi, Retell, ElevenLabs or Bland.

\- Check balance and pricing, manage webhooks and integrations, and search the ThunderPhone docs.

Safety: sign-in is OAuth 2.1 with scoped access, and every tool is limited to the organization you approve. Deleting an agent or phone number, discarding a draft, and starting a campaign all need a second confirmation step before anything changes. Pausing or stopping a campaign never waits. Outbound calling requires consent from the people you call.

## Tools

`add_campaign_contacts`, `add_knowledge_document`, `campaign_action`, `create_agent`, `create_campaign`, `create_integration`, `create_knowledge_base`, `create_mcp_server`, `create_test_scenario`, `create_webhook_endpoint`, `delete_agent`, `delete_phone_number`, `deploy_agent`, `discard_agent_draft`, `duplicate_agent`, `export_calls`, `generate_test_scenarios`, `get_agent`, `get_billing_summary`, `get_call`, `get_call_audio_url`, `get_call_grade`, `get_call_transcript`, `get_campaign_stats`, `get_connection_identity`, `get_doc_page`, `get_phone_number_limits`, `get_test_run`, `get_validation_status`, `import_knowledge_url`, `import_voip_numbers`, `list_agent_versions`, `list_agents`, `list_calls`, `list_campaigns`, `list_integrations`, `list_knowledge_bases`, `list_mcp_servers`, `list_phone_numbers`, `list_test_scenarios`, `list_validation_runs`, `list_voice_clones`, `list_voices`, `list_voip_connections`, `list_webhook_deliveries`, `list_webhook_endpoints`, `place_call`, `preview_voice`, `provision_phone_number`, `run_agent_tests`, `search_docs`, `search_knowledge`, `search_voip_numbers`, `send_sms`, `sync_mcp_server_tools`, `test_integration`, `test_webhook_endpoint`, `update_agent`, `update_phone_number`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
