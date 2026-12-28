---
title: "Speko"
source_url: https://claude.com/marketplace/plugins/speko
description: "Make phone calls, transcribe audio, and narrate text."
updated: 2026-12-28
---

# Speko

Make phone calls, transcribe audio, and narrate text.

[Add to Claude](https://claude.ai/directory/e70653f5-76ec-4712-b8d7-8454ebf955c1)

- **Developer tier:** Verified
- **Categories:** AI models and agents
- **Made by:** [Speko](https://speko.ai/)
- **Sign-in:** Required
- **Plugin URL:** `https://mcp.speko.ai/mcp`
- **Listed:** August 2026
- **More info:** [Documentation](https://docs.speko.ai/quickstart/mcp), [Support](mailto:team@speko.ai), [Privacy policy](https://speko.ai/privacy-policy)

Speko is a voice AI platform: voice agents that make and take phone calls, with one API across 73 text-to-speech, 54 speech-to-text and 20 speech-to-speech models.

Connect it and Claude can make phone calls, transcribe audio, and narrate text. Say “Call this number and ask if they are open on Sunday” and Claude calls from a number on your Speko account, then brings back the transcript and recording. Paste a link and say “Transcribe this Dropbox recording with word timestamps”. Paste a script, pick one of 100+ voices, and get the audio file back. Claude can also build and test voice agents in a simulated conversation (no phone rings), buy a phone number after a short business declaration so an agent takes inbound calls, and turn a Vapi, Retell, LiveKit or Pipecat config into a Speko draft.

Sign in once with OAuth; Google or GitHub sign-up works in the flow. No API keys to paste.

Start by typing: “Narrate this paragraph in a calm voice.”

First prompts for the Use cases step:

1\. Call this number and ask if they are open on Sunday.

2\. Transcribe this Drive recording and give me word timestamps.

3\. Narrate this paragraph in a calm voice and send me the audio file.

## Tools

`agent_access.oauth_grant.revoke`, `agent_access.overview`, `agents.apply_prompt_fix`, `agents.apply_stack_fix`, `agents.calls.list`, `agents.config_structure.get`, `agents.create`, `agents.delete`, `agents.deploy`, `agents.duplicate`, `agents.evals.character.set`, `agents.evals.create`, `agents.evals.delete`, `agents.evals.generate`, `agents.evals.list`, `agents.evals.run`, `agents.evals.runs.list`, `agents.evals.runs.suggest_fix`, `agents.evals.suggest_prompt_fix`, `agents.evals.trends.get`, `agents.evals.update`, `agents.get`, `agents.graph.get`, `agents.graph.replace`, `agents.graph.seed`, `agents.list`, `agents.monitoring.results.list`, `agents.monitors.create`, `agents.monitors.delete`, `agents.monitors.events.list`, `agents.monitors.list`, `agents.monitors.update`, `agents.preview_stacks`, `agents.rollback`, `agents.test_call`, `agents.tools.create`, `agents.tools.delete`, `agents.tools.get`, `agents.tools.list`, `agents.tools.update`, `agents.update`, `agents.versions.list`, `api_keys.create`, `api_keys.list`, `api_keys.revoke`, `audio.synthesize`, `audio.transcribe`, `billing.auto_topup.get`, `billing.auto_topup.resume`, `billing.auto_topup.setup`, `billing.auto_topup.update`, `billing.checkout.create`, `billing.invoices.list`, `billing.portal.create`, `calls.get`, `calls.recording.get`, `capabilities.describe`, `capabilities.search`, `code_snippets.get`, `credits.balance.get`, `credits.ledger.list`, `docs.search`, `evals.get`, `gateway.activity.list`, `gateway.instances.list`, `gateway.legacy_keys.list`, `gateway.legacy_keys.revoke`, `gateway.models.list`, `gateway.overview.get`, `gateway.profiler.conversations.get`, `gateway.profiler.conversations.list`, `gateway.profiler.turn_trace.get`, `gateway.provider_credentials.delete`, `gateway.provider_credentials.list`, `gateway.provider_credentials.replace`, `gateway.relay.activity.list`, `gateway.relay.credit.get`, `gateway.relay.tts_preview.create`, `gateway.relay.usage.get`, `gateway.usage.get`, `gateway.workloads.list`, `knowledge_bases.create`, `knowledge_bases.delete`, `knowledge_bases.documents.create`, `knowledge_bases.documents.delete`, `knowledge_bases.documents.finalize`, `knowledge_bases.documents.get`, `knowledge_bases.documents.list`, `knowledge_bases.get`, `knowledge_bases.list`, `migration.briefing.render`, `migration.external_config.parse`, `migration.session_config.build`, `migration.workspace.inspect`, `models.list`, `operations.cancel`, `operations.get`, `operations.list`, `operations.wait`, `organization.get`, `phone_numbers.available.search`, `phone_numbers.create`, `phone_numbers.delete`, `phone_numbers.get`, `phone_numbers.kyb.get`, `phone_numbers.kyb.submit`, `phone_numbers.list`, `phone_numbers.update`, `scenarios.archive`, `scenarios.attach`, `scenarios.create`, `scenarios.detach`, `scenarios.list`, `scenarios.runs.list`, `sessions.create`, `sessions.get`, `sessions.list`, `sessions.phone.create`, `sessions.recording.get`, `sessions.transcript.get`, `share_cards.create`, `usage.summary.get`, `voices.list`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
