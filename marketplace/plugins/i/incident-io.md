---
title: "incident.io"
source_url: https://claude.com/marketplace/plugins/incident-io
description: "Makes your agent fluent in incident.io: responding to and investigating incidents, working with on-call schedules and escalations, and authoring the operational content — runbooks, skills, and plugins — that incident.io investigations draw on. Bundles the official incident.io MCP server."
updated: 2026-12-28
---

# incident.io

Makes your agent fluent in incident.io: responding to and investigating incidents, working with on-call schedules and escalations, and authoring the operational content — runbooks, skills, and plugins — that incident.io investigations draw on. Bundles the official incident.io MCP server.

[Add to Claude](https://claude.ai/plugins/id/d51bcb13-41b5-4cb2-b9c6-901a9a35c77c%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install incident-io@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** [Claude](https://claude.ai/desktop/customize/plugins/new?marketplace=anthropics/knowledge-work-plugins&plugin=incident-io)
- **Categories:** Engineering, Code, Logs and errors, Automation and workflows, Reference docs, Servers and cloud, Tickets and tasks
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/incident-io/skills/tree/HEAD/plugins/incident-io)
- **Listed:** September 2026
- **More info:** [Developer website](https://incident.io/)

Work with incident.io from Claude: respond to and investigate incidents, check on-call schedules and escalations, and author the runbooks, skills and architecture docs that incident.io investigations draw on. Bundles the official incident.io MCP server (OAuth on first use).

You can use incident.io to:

**Respond to an incident:**  
"We're seeing elevated 500s on checkout. Open an incident, page the on-call, and start a timeline."

**Investigate what happened:**  
"Summarize incident INC-142: what was the impact window, what did we change, and what's still open?"

**Check on-call and escalations:**  
"Who's on call for payments this week, and what's the escalation path if they don't respond?"

**Author response documentation:**  
"Draft a runbook for database failover based on how we handled the last two incidents."

## What’s included

### Connectors

- **Incident Io**: Connects to mcp.incident.io
  - Plugin URL: `https://mcp.incident.io/mcp`
  - Sign-in: Required
  - Tools: `alert_list`, `alert_show`, `alert_source_list`, `alert_stats`, `analysis_start`, `ask`, `ask_incident`, `ask_telemetry`, `catalog_entry_list`, `catalog_entry_show`, `catalog_type_list`, `escalation_list`, `escalation_path_list`, `escalation_path_show`, `escalation_respond`, `escalation_show`, `escalation_stats`, `feedback`, `follow_up_create`, `follow_up_list`, `follow_up_stats`, `follow_up_update`, `incident_create`, `incident_list`, `incident_show`, `incident_stats`, `incident_update`, `incident_update_list`, `investigation_sync`, `resource_list`, `resource_show`, `schedule_list`, `schedule_show`, `team_list`, `team_show`

### Skills

- **architecture**: Answer questions about how the organisation's own systems are built and run — what a system is, who owns it, where it runs, what it depends on and what depends on it, and the real names of things (clu…
- **architecture-author**: Write and maintain architecture docs — the documents that say what each system is, where it runs, what it depends on, and the real names of things (cloud projects, clusters, namespaces, hostnames, buc…
- **catalog**: The organisation's catalog in incident.io: its types and entries (services, teams, components, customers, users and whatever else it models), their attributes, and the references between them. Use whe…
- **doctor**: Review the health of your incident.io agent estate — plugins, skills, connections — and say what to fix, without fixing anything itself. Use whenever anyone asks whether their incident.io setup is hea…
- **extensions**: Set up, explain and troubleshoot incident.io extensions: the plugins of skills and the connectors (MCP servers, HTTP APIs) that give incident.io's agents an organisation's own knowledge and tools. Use…
- **incidents**: Reading and changing incidents in incident.io: status, severity, roles, fields, updates, channel messages and the AI investigation. Use whenever you're working with an incident in any way, even a sing…
- **on-call**: Who is on call in incident.io and how they get paged: schedules, rotas and shifts, overrides, cover requests, escalation paths, and pages (escalations). Use whenever you're working with any of these i…
- **postmortem**: Work with an incident's postmortem document — the write-up a team produces after an incident. Use when the conversation is about a postmortem, post-incident review, debrief or retro document: finding…
- **reliability-review**: Work with the reliability review incident.io posted on a pull request: the ways it found the change could fail in production, the rollout signals to watch and their live queries, the logging and metri…
- **skill-authoring**: Create and improve the skills in your own plugins — the ones incident.io's agents and your coding agents load. Use whenever you're writing, editing, or reviewing a skill in any way: creating one, impr…
- **talking-to-the-user**: How the incident.io skills speak to the person in the session: what the user hears and what goes in the record, ending each reply with one next step, keeping a fixed milestone list through a multi-ste…
- **telemetry**: Query an organization's observability data — logs, metrics, traces, profiles, dashboards, Kubernetes, SQL databases — with the incident.io telemetry tools. Use when answering a question that needs evi…

### Hooks

- **SessionStart**: Runs when a session starts
