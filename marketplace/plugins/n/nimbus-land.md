---
title: "Nimbus Land"
source_url: https://claude.com/marketplace/plugins/nimbus-land
description: "Say \"Deploy this to Nimbus Land\" and Claude puts your artifact, page or project online, then checks, debugs and configures it: the Nimbus Land connector, a skill that tells Claude how to use it, and in Claude Code a card that shows each deploy as it happens."
updated: 2026-12-28
---

# Nimbus Land

Say "Deploy this to Nimbus Land" and Claude puts your artifact, page or project online, then checks, debugs and configures it: the Nimbus Land connector, a skill that tells Claude how to use it, and in Claude Code a card that shows each deploy as it happens.

[Add to Claude](https://claude.ai/plugins/id/2d1b1e3f-2786-4f14-aca3-7e26a3c47dce%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** Nimbus Land
- **Categories:** Engineering, Code, Files and documents, Servers and cloud
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/nimbus-land/claude-plugin)
- **Listed:** October 2026
- **More info:** [Developer website](https://nimbusland.ca/), [Privacy policy](https://nimbusland.ca/privacy)

## What’s included

### Connectors

- **Nimbus**: Connects to nimbusland.ca
  - Plugin URL: `https://nimbusland.ca/mcp`
  - Sign-in: Required
  - Tools: `add_sqlite_database`, `add_volume`, `connect_repo`, `create_source_upload`, `deploy_app`, `deploy_source`, `detect_source`, `get_analytics`, `get_app`, `get_app_health`, `get_app_logs`, `get_browser_vitals`, `get_build`, `get_build_logs`, `get_env`, `get_error`, `get_trace`, `get_traffic`, `list_apps`, `list_builds`, `list_databases`, `list_errors`, `list_incidents`, `list_traces`, `query_database`, `rebuild`, `run_command`, `set_env`, `wait_for_build`

### Skills

- **nimbus-cli**: Use when the user says "deploy this to Nimbus Land", or wants to deploy, check, debug or configure an app hosted on Nimbus Land (nimbusland.ca). Deploys what is in the conversation (an artifact, an HT…

### Agents

- **build-doctor**: Diagnoses a failed Nimbus Land build or deploy. Use proactively when a deploy, rebuild or build answers Failed, or an app that just deployed does not start. Give it the build id and the app's name. It…

### Hooks

- **register.tsx**
