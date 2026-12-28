---
title: "Tray iPaaS"
source_url: https://claude.com/marketplace/plugins/tray-ipaas
description: "Build, run, and validate Tray workflows in natural language. Research connectors, configure authentication, and test integrations without leaving your AI IDE. For Tray workspaces in the US region."
updated: 2026-12-28
---

# Tray iPaaS

Build, run, and validate Tray workflows in natural language. Research connectors, configure authentication, and test integrations without leaving your AI IDE. For Tray workspaces in the US region.

[Add to Claude](https://claude.ai/plugins/id/eddd609f-a9a7-4789-aad4-78dd357ed085%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** Tray.ai
- **Categories:** Engineering, Software and SaaS, APIs, Automation and workflows
- **Source:** [GitHub](https://github.com/trayio/tray-plugins/tree/HEAD/plugins/tray-workflows)
- **Listed:** December 2026
- **More info:** [Developer website](https://tray.ai/platform/ai-development/tray-headless/), [Documentation](https://tray.ai/documentation/platform/tray-headless/headless-for-claude-code), [Support](https://support.tray.ai/hc/en-us), [Privacy policy](https://tray.ai/legal/privacy-policy/), [Terms of service](https://tray.ai/legal/msa/)

## What’s included

### Connectors

- **Tray**: Connects to api.tray.io

### Skills

- **build-workflow**: Build or modify Tray workflows. Use this skill whenever the user asks to create, build, or modify a workflow — including requests like "build a workflow that...", "create a workflow to...", "set up an…
- **research-connector**: Systematic process for researching unknown Tray connectors via DDL discovery
- **tray-connectors**: Load when adding workflow steps, picking a trigger, or wrapping step properties — covers core connector names and versions (including the non-obvious \`noop\`/\`scheduled\`/\`callable-trigger\` trigger name…
- **tray-gotchas**: Load when debugging a Tray workflow error or working with known-weird surfaces — \`raw_http_request\` input format, \`has_dynamic_output\` rules, \`trigger-reply\`'s empty inputSchema, callable workflow syn…
- **tray-patterns**: Load when structuring a workflow — branches, loops (the \`\_loop\` wrapper), callable workflows (sync vs async + the \`callable-workflow-response\` pairing), scheduled triggers (the full \`day_of_week\` obje…

### Agents

- **tray-researcher**: Research a Tray connector — discover version, operations, auth, required fields, DDL values, and return a step-level prescriptive result (the typed \`update_workflow\` step input, ready to drop in). Kee…
