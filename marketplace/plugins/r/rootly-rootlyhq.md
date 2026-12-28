---
title: "Rootly"
source_url: https://claude.com/marketplace/plugins/rootly-rootlyhq
description: "Incident response, alert triage, deploy checks, service health, on-call, communications, and retrospectives."
updated: 2026-12-28
---

# Rootly

Incident response, alert triage, deploy checks, service health, on-call, communications, and retrospectives.

[Add to Claude](https://claude.ai/plugins/id/05e79c95-cb9f-420f-907c-99114ecdfa1b%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** Rootly
- **Categories:** Engineering, Logs and errors, Automation and workflows, Pull requests, Tickets and tasks
- **Source:** [GitHub](https://github.com/rootlyhq/agent-skills)
- **Listed:** December 2026
- **More info:** [Developer website](https://github.com/rootlyhq/agent-skills), [Privacy policy](https://rootly.com/legal/privacy)

## What’s included

### Connectors

- **Rootly**: Connects to mcp.rootly.com
  - Plugin URL: `https://mcp.rootly.com/mcp`
  - Sign-in: Required
  - Tools: `attach_alert`, `check_responder_availability`, `collect_incidents`, `create_alert`, `create_alert_event`, `create_alert_group`, `create_alert_route`, `create_alert_routing_rule`, `create_alert_urgency`, `create_alerts_source`, `create_catalog`, `create_catalog_entity`, `create_cause`, `create_custom_field`, `create_custom_form`, `create_dashboard`, `create_environment`, `create_escalation_level`, `create_escalation_level_paths`, `create_escalation_path`, `create_escalation_policy`, `create_form_field`, `create_form_field_option`, `create_form_set`, `create_functionality`, `create_heartbeat`, `create_incident`, `create_incident_action_item`, `create_incident_custom_field_selection`, `create_incident_event`, `create_incident_form_field_selection`, `create_incident_type`, `create_live_call_router`, `create_on_call_role`, `create_on_call_shadow`, `create_override_recommendation`, `create_override_shift`, `create_playbook`, `create_pulse`, `create_retrospective_process`, `create_schedule`, `create_schedule_rotation`, `create_schedule_rotation_active_day`, `create_schedule_rotation_user`, `create_service`, `create_severity`, `create_status_page`, `create_status_page_template`, `create_sub_status`, `create_team`, `create_user_email_address`, `create_user_notification_rule`, `create_user_phone_number`, `create_workflow`, `create_workflow_form_field_condition`, `create_workflow_group`, `create_workflow_run`, `create_workflow_task`, `find_related_incidents`, `get_alert`, `get_alert_by_short_id`, `get_alert_event`, `get_alert_group`, `get_alert_route`, `get_alert_routing_rule`, `get_alert_urgency`, `get_alerts_source`, `get_catalog`, `get_catalog_entity`, `get_cause`, `get_current_user`, `get_custom_field`, `get_custom_field_option`, `get_custom_form`, `get_dashboard`, `get_dashboard_panel`, `get_environment`, `get_escalation_level`, `get_escalation_path`, `get_escalation_policy`, `get_form_field`, `get_form_field_option`, `get_form_field_placement`, `get_form_field_placement_condition`, `get_form_set`, `get_form_set_condition`, `get_functionality`, `get_functionality_incidents_chart`, `get_functionality_uptime_chart`, `get_heartbeat`, `get_incident`, `get_incident_action_items`, `get_incident_custom_field_selection`, `get_incident_form_field_selection`, `get_incident_meeting_transcripts`, `get_incident_retrospective_step`, `get_incident_sub_status`, `get_incident_type`, `get_live_call_router`, `get_meeting_recording`, `get_on_call_role`, `get_on_call_shadow`, `get_oncall_handoff_summary`, `get_oncall_schedule_summary`, `get_oncall_shift_metrics`, `get_override_shift`, `get_playbook`, `get_playbook_task`, `get_pulse`, `get_retrospective_process`, `get_retrospective_process_group`, `get_retrospective_step`, `get_schedule`, `get_schedule_rotation`, `get_schedule_shifts`, `get_server_version`, `get_service`, `get_service_incidents_chart`, `get_service_uptime_chart`, `get_severity`, `get_shift_coverage_request`, `get_shift_incidents`, `get_status_page`, `get_status_page_template`, `get_sub_status`, `get_team`, `get_team_incidents_chart`, `get_user`, `get_user_email_addresses`, `get_user_phone_numbers`, `get_workflow`, `get_workflow_form_field_condition`, `get_workflow_group`, `get_workflow_task`, `list_alert_events`, `list_alert_groups`, `list_alert_routes`, `list_alert_routing_rules`, `list_alert_urgencies`, `list_alerts`, `list_alerts_sources`, `list_all_incident_action_items`, `list_all_meeting_recordings`, `list_audits`, `list_catalog_entities`, `list_catalogs`, `list_causes`, `list_custom_fields`, `list_custom_forms`, `list_dashboards`, `list_endpoints`, `list_environments`, `list_escalation_levels`, `list_escalation_levels_paths`, `list_escalation_paths`, `list_escalation_policies`, `list_form_field_options`, `list_form_fields`, `list_form_sets`, `list_functionalities`, `list_heartbeats`, `list_incident_action_items`, `list_incident_alerts`, `list_incident_custom_field_selections`, `list_incident_events`, `list_incident_form_field_selections`, `list_incident_roles`, `list_incident_types`, `list_incidents`, `list_live_call_routers`, `list_meeting_recordings`, `list_on_call_roles`, `list_on_call_shadows`, `list_override_shifts`, `list_playbooks`, `list_pulses`, `list_retrospective_processes`, `list_schedule_rotation_active_days`, `list_schedule_rotation_users`, `list_schedule_rotations`, `list_schedules`, `list_services`, `list_severities`, `list_shift_coverage_requests`, `list_shifts`, `list_status_page_templates`, `list_status_pages`, `list_sub_statuses`, `list_teams`, `list_user_notification_rules`, `list_users`, `list_workflow_form_field_conditions`, `list_workflow_groups`, `list_workflow_runs`, `list_workflow_tasks`, `list_workflows`, `patch_alert_route`, `search_incidents`, `suggest_solutions`, `update_alert`, `update_alert_event`, `update_alert_group`, `update_alert_route`, `update_alert_routing_rule`, `update_alert_urgency`, `update_alerts_source`, `update_catalog`, `update_catalog_entity`, `update_cause`, `update_custom_field`, `update_custom_field_option`, `update_custom_form`, `update_dashboard`, `update_dashboard_panel`, `update_environment`, `update_escalation_level`, `update_escalation_path`, `update_escalation_policy`, `update_form_field`, `update_form_field_option`, `update_form_field_placement`, `update_form_field_placement_condition`, `update_form_set`, `update_form_set_condition`, `update_functionality`, `update_heartbeat`, `update_incident`, `update_incident_action_item`, `update_incident_custom_field_selection`, `update_incident_form_field_selection`, `update_incident_retrospective_step`, `update_incident_sub_status`, `update_incident_type`, `update_live_call_router`, `update_on_call_role`, `update_on_call_shadow`, `update_override_shift`, `update_playbook`, `update_playbook_task`, `update_pulse`, `update_retrospective_process`, `update_retrospective_process_group`, `update_retrospective_step`, `update_schedule`, `update_schedule_rotation`, `update_service`, `update_severity`, `update_status_page`, `update_status_page_template`, `update_sub_status`, `update_team`, `update_workflow`, `update_workflow_form_field_condition`, `update_workflow_group`, `update_workflow_task`

### Skills

- **alert-triage**: Assess a Rootly alert or alert group and recommend opening an incident, attaching it to one, waiting with a clear recheck condition, or dismissing verified noise. Use for pages and alerts before the i…
- **deploy-check**: Assess a proposed deploy using its diff, review and test evidence, rollout safeguards, and Rootly incident context. Recommend GO, CAUTION, or NO-GO with reasons; use before deploying a branch, PR, rel…
- **incident-communications**: Draft responder, executive, customer, or incident commander handoff updates from Rootly incident evidence. Use for stakeholder briefs and status-update drafts; distinguish confirmed impact from intern…
- **incident-response**: Investigate outages and active incidents with Rootly context. Use when asked to investigate a failure, assess impact, compare simultaneous incidents, choose mitigation or responders, or decide whether…
- **on-call**: Look up Rootly on-call coverage and personal shifts, prepare shift handoffs, and recommend coverage changes using schedule, workload, expertise, and explicit availability. Use for shifts, handoffs, sw…
- **retrospective**: Prepare a Rootly post-incident review with sourced metadata, timeline, impact evidence, facilitation questions, and action proposals. Use for retrospectives and incident action-item reviews; preserve…
- **service-health**: Assess whether a service is down, healthy, or deteriorating from errors, latency, traffic, and their baselines. Use for zero-traffic questions, recurring spikes, health checks and trends, service or o…

### Commands

- **/action**: Rootly action; alias for retrospective
- **/alert**: Rootly alert; alias for alert-triage
- **/announce**: Rootly announce; alias for incident-communications
- **/brief**: Rootly brief; alias for incident-communications
- **/cover**: Rootly cover; alias for on-call
- **/handoff**: Prepare a Rootly shift or incident commander handoff
- **/incident**: Rootly incident; alias for incident-response
- **/lookup**: Rootly lookup; alias for service-health
- **/my**: Rootly my; alias for on-call
- **/oncall**: Rootly oncall; alias for on-call
- **/respond**: Rootly respond; alias for incident-response
- **/retro**: Rootly retro; alias for retrospective
- **/setup**: Check Rootly skill installation and connection prerequisites
- **/status**: Rootly status; alias for service-health
- **/swap**: Rootly swap; alias for on-call
- **/trend**: Rootly trend; alias for service-health
