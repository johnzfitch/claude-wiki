---
title: "Subtext"
source_url: https://claude.com/marketplace/plugins/subtext
description: "Review Subtext session recordings and manage privacy rules"
updated: 2026-12-28
---

# Subtext

Review Subtext session recordings and manage privacy rules

[Add to Claude](https://claude.ai/plugins/id/b1f2e4b5-e190-4d07-ad36-5ee89ef8352b%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Product, Code, Logs and errors, Websites
- **Source:** [GitHub](https://github.com/fullstorydev/subtext)
- **Listed:** April 2026
- **More info:** [Developer website](https://subtext.fullstory.com/)

## What’s included

### Connectors

- **Subtext**: Connects to api.fullstory.com
  - Plugin URL: `https://api.fullstory.com/mcp/subtext`
  - Sign-in: Required
  - Tools: `privacy-create`, `privacy-delete`, `privacy-list`, `privacy-promote`, `privacy-propose`, `review-close`, `review-snapshot`, `review-list-sessions`, `review-open`, `review-summary`, `review-zoom`, `privacy-url-list`, `privacy-url-create`, `privacy-network-list`, `privacy-network-create`
- **Subtext Eu1**: Connects to api.eu1.fullstory.com

### Skills

- **sightmap-authoring**: Use when building or maintaining a sightmap corpus — defining components, authoring .sightmap/ YAML, seeding from a live site or the codebase, running snapshot/coverage/validate/lint, or diagnosing co…
- **sightmap-browser**: Use when driving a live browser session with a sightmap — starting or navigating a Chrome session, taking annotated component snapshots to read page state, and interacting with elements by component I…
- **subtext-privacy**: Privacy rule management — detect PII in sessions and manage element-block, URL, and network privacy rules. Use when you need to propose, create, list, delete, or promote privacy rules for a Fullstory…
- **subtext-review**: Review a completed Subtext session and produce a structured summary. Use when you have a session URL and want to understand what happened — verify a flow, walk through a dev / staging / preview sessio…
- **subtext-session**: Session replay tools for analyzing Fullstory session recordings. Sparse API catalog — tools are self-describing.
- **subtext-setup-plugin**: Install the Subtext plugin and verify the MCP server is connected. Authenticates via OAuth or API key.
- **subtext-shared**: Foundation skill for the Subtext plugin. MCP tool conventions and security rules. Read this when any skill lists it in PREREQUISITE.
- **subtext-sightmap**: Connect a project's .sightmap/ corpus to Subtext session review — maintain it with the bundled sightmap skills and upload its definitions into review tools so snapshots come back with semantic compone…
- **subtext-telemetry**: Workflow telemetry logging — record AI-reported workflow milestones (currently the onboarding flow) for funnel analysis. Use when executing an instrumented Subtext workflow and you need to log step-by…
- **subtext-using-subtext**: Overview of the Subtext plugin — when to reach for session review vs privacy tools. Read to orient before reviewing a Fullstory session or managing privacy rules.
