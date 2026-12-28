---
title: "Rootly"
source_url: https://claude.com/marketplace/plugins/rootly
description: "Full-lifecycle incident management from your IDE. Prevent incidents before deploy, respond in real-time, and learn from post-mortems -- powered by Rootly."
updated: 2026-12-28
---

# Rootly

Full-lifecycle incident management from your IDE. Prevent incidents before deploy, respond in real-time, and learn from post-mortems -- powered by Rootly.

[Add to Claude](https://claude.ai/plugins/id/dedc327e-958a-4a4a-a7f6-8ea2e14a35a8%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install rootly@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code, Logs and errors, Automation and workflows, Tickets and tasks
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/rootly-ai-labs/claude-rootly-plugin)
- **Listed:** March 2026
- **More info:** [Developer website](https://rootly.com/integrations/claude)

Full-lifecycle incident management: deploy safety, incident response, on-call management, and retrospectives.

## What’s included

### Connectors

- **Rootly**: Connects to mcp.rootly.com
  - Plugin URL: `https://mcp.rootly.com/mcp`
  - Sign-in: Required
  - Tools: `attach_alert`, `check_responder_availability`, `collect_incidents`, `create_alert`, `create_alert_event`, `create_alert_group`, `create_alert_route`, `create_alert_routing_rule`, `create_alert_urgency`, `create_alerts_source`, `create_catalog`, `create_catalog_entity`, `create_cause`, `create_custom_field`, `create_custom_form`, `create_dashboard`, `create_environment`, `create_escalation_level`, `create_escalation_level_paths`, `create_escalation_path`, `create_escalation_policy`, `create_form_field`, `create_form_field_option`, `create_form_set`, `create_functionality`, `create_heartbeat`, `create_incident`, `create_incident_action_item`, `create_incident_custom_field_selection`, `create_incident_event`, `create_incident_form_field_selection`, `create_incident_type`, `create_live_call_router`, `create_on_call_role`, `create_on_call_shadow`, `create_override_recommendation`, `create_override_shift`, `create_playbook`, `create_pulse`, `create_retrospective_process`, `create_schedule`, `create_schedule_rotation`, `create_schedule_rotation_active_day`, `create_schedule_rotation_user`, `create_service`, `create_severity`, `create_status_page`, `create_status_page_template`, `create_sub_status`, `create_team`, `create_user_email_address`, `create_user_notification_rule`, `create_user_phone_number`, `create_workflow`, `create_workflow_form_field_condition`, `create_workflow_group`, `create_workflow_run`, `create_workflow_task`, `find_related_incidents`, `get_alert`, `get_alert_by_short_id`, `get_alert_event`, `get_alert_group`, `get_alert_route`, `get_alert_routing_rule`, `get_alert_urgency`, `get_alerts_source`, `get_catalog`, `get_catalog_entity`, `get_cause`, `get_current_user`, `get_custom_field`, `get_custom_field_option`, `get_custom_form`, `get_dashboard`, `get_dashboard_panel`, `get_environment`, `get_escalation_level`, `get_escalation_path`, `get_escalation_policy`, `get_form_field`, `get_form_field_option`, `get_form_field_placement`, `get_form_field_placement_condition`, `get_form_set`, `get_form_set_condition`, `get_functionality`, `get_functionality_incidents_chart`, `get_functionality_uptime_chart`, `get_heartbeat`, `get_incident`, `get_incident_action_items`, `get_incident_custom_field_selection`, `get_incident_form_field_selection`, `get_incident_meeting_transcripts`, `get_incident_retrospective_step`, `get_incident_sub_status`, `get_incident_type`, `get_live_call_router`, `get_meeting_recording`, `get_on_call_role`, `get_on_call_shadow`, `get_oncall_handoff_summary`, `get_oncall_schedule_summary`, `get_oncall_shift_metrics`, `get_override_shift`, `get_playbook`, `get_playbook_task`, `get_pulse`, `get_retrospective_process`, `get_retrospective_process_group`, `get_retrospective_step`, `get_schedule`, `get_schedule_rotation`, `get_schedule_shifts`, `get_server_version`, `get_service`, `get_service_incidents_chart`, `get_service_uptime_chart`, `get_severity`, `get_shift_coverage_request`, `get_shift_incidents`, `get_status_page`, `get_status_page_template`, `get_sub_status`, `get_team`, `get_team_incidents_chart`, `get_user`, `get_user_email_addresses`, `get_user_phone_numbers`, `get_workflow`, `get_workflow_form_field_condition`, `get_workflow_group`, `get_workflow_task`, `list_alert_events`, `list_alert_groups`, `list_alert_routes`, `list_alert_routing_rules`, `list_alert_urgencies`, `list_alerts`, `list_alerts_sources`, `list_all_incident_action_items`, `list_all_meeting_recordings`, `list_audits`, `list_catalog_entities`, `list_catalogs`, `list_causes`, `list_custom_fields`, `list_custom_forms`, `list_dashboards`, `list_endpoints`, `list_environments`, `list_escalation_levels`, `list_escalation_levels_paths`, `list_escalation_paths`, `list_escalation_policies`, `list_form_field_options`, `list_form_fields`, `list_form_sets`, `list_functionalities`, `list_heartbeats`, `list_incident_action_items`, `list_incident_alerts`, `list_incident_custom_field_selections`, `list_incident_events`, `list_incident_form_field_selections`, `list_incident_roles`, `list_incident_types`, `list_incidents`, `list_live_call_routers`, `list_meeting_recordings`, `list_on_call_roles`, `list_on_call_shadows`, `list_override_shifts`, `list_playbooks`, `list_pulses`, `list_retrospective_processes`, `list_schedule_rotation_active_days`, `list_schedule_rotation_users`, `list_schedule_rotations`, `list_schedules`, `list_services`, `list_severities`, `list_shift_coverage_requests`, `list_shifts`, `list_status_page_templates`, `list_status_pages`, `list_sub_statuses`, `list_teams`, `list_user_notification_rules`, `list_users`, `list_workflow_form_field_conditions`, `list_workflow_groups`, `list_workflow_runs`, `list_workflow_tasks`, `list_workflows`, `patch_alert_route`, `search_incidents`, `suggest_solutions`, `update_alert`, `update_alert_event`, `update_alert_group`, `update_alert_route`, `update_alert_routing_rule`, `update_alert_urgency`, `update_alerts_source`, `update_catalog`, `update_catalog_entity`, `update_cause`, `update_custom_field`, `update_custom_field_option`, `update_custom_form`, `update_dashboard`, `update_dashboard_panel`, `update_environment`, `update_escalation_level`, `update_escalation_path`, `update_escalation_policy`, `update_form_field`, `update_form_field_option`, `update_form_field_placement`, `update_form_field_placement_condition`, `update_form_set`, `update_form_set_condition`, `update_functionality`, `update_heartbeat`, `update_incident`, `update_incident_action_item`, `update_incident_custom_field_selection`, `update_incident_form_field_selection`, `update_incident_retrospective_step`, `update_incident_sub_status`, `update_incident_type`, `update_live_call_router`, `update_on_call_role`, `update_on_call_shadow`, `update_override_shift`, `update_playbook`, `update_playbook_task`, `update_pulse`, `update_retrospective_process`, `update_retrospective_process_group`, `update_retrospective_step`, `update_schedule`, `update_schedule_rotation`, `update_service`, `update_severity`, `update_status_page`, `update_status_page_template`, `update_sub_status`, `update_team`, `update_workflow`, `update_workflow_form_field_condition`, `update_workflow_group`, `update_workflow_task`

### Skills

- **action**: Manage incident action items from the terminal. Subcommands - list (default - your open action items) or add \<incident> "\<summary>" (create one on an incident). Use to capture follow-ups during or aft…
- **alert**: Triage a Rootly alert by short ID. Pulls the alert record, its event timeline, related alerts in the same group, and any incident the alert is attached to. Use when a page comes in and you want contex…
- **announce**: Draft a stakeholder-facing status update for an active incident, then post it after explicit confirmation. Useful for incident commanders pushing public-status-page or internal updates without opening…
- **ask**: Ask natural language questions about incidents, on-call, services, and reliability data. Translates your question into Rootly API calls and returns structured answers.
- **brief**: Generate a concise stakeholder brief for an incident. Creates executive summary with key details, impact, timeline, and current status.
- **cover**: Offer to cover someone else's on-call shift. Lists upcoming shifts on a team or schedule and creates an override placing you on the chosen one after explicit confirmation. Write action - never execute…
- **deploy-check**: [experimental] Evaluate deployment risk by analyzing code changes against incident history, active incidents, and on-call readiness. Forked-subagent flow may not have MCP access in all Claude Code con…
- **handoff**: Prepare an incident or on-call handoff document. Creates structured summary for shift changes or incident commander transitions.
- **lookup**: Look up a service, team, or catalog entity in Rootly. Returns owner, on-call, recent reliability, dependencies, and any active incidents. Use when something breaks and the first question is who owns t…
- **my**: Personal Rootly dashboard. Shows your open action items, your active incidents (where you're a responder), and your upcoming on-call shifts. Use to start the day or to context-switch back into inciden…
- **oncall**: Show current on-call status, shift metrics, and health indicators for your team. Use to check who's on-call, handoff context, or on-call workload.
- **respond**: [experimental] Investigate and respond to a production incident. Pulls context, finds similar past incidents, suggests solutions, and enables coordination. Forked-subagent flow may not have MCP access…
- **retro**: [experimental] Generate a structured post-incident retrospective from incident data. Forked-subagent flow may not have MCP access in all Claude Code contexts.
- **setup**: Set up the Rootly plugin. Verifies MCP server connection via OAuth2 or API token and guides through configuration. Run this after installing the plugin.
- **status**: Show a compact service health overview including active incidents by severity. Use for a quick health check of your services.
- **swap**: Request someone to cover one of your upcoming on-call shifts. Lists your shifts, helps identify a candidate based on availability, and creates an override after explicit confirmation. Write action - n…
- **test**: Simple test skill
- **trend**: Reliability trend summary for a service, team, or the whole org. Reports incident volume, severity mix, and MTTR direction over a window (default 30 days). Use for standups, 1-on-1s, or quarterly revi…

### Agents

- **deploy-guardian**: Deployment safety specialist for blast-radius analysis, downstream dependency checks, and cross-team coordination planning.
- **incident-investigator**: Deep production-incident investigator for root-cause analysis, evidence gathering, and remediation planning beyond the initial response brief.
- **retro-analyst**: Reliability pattern analyst for retrospectives, recurring-incident clustering, and systemic improvement recommendations.

### Hooks

- **PreToolUse**: Runs before a tool call
- **SessionStart**: Runs when a session starts
