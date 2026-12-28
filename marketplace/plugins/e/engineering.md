---
title: "Engineering"
source_url: https://claude.com/marketplace/plugins/engineering
description: "Streamline engineering workflows — standups, code review, architecture decisions, incident response, and technical documentation. Works with your existing tools or standalone."
updated: 2026-12-28
---

# Engineering

Streamline engineering workflows — standups, code review, architecture decisions, incident response, and technical documentation. Works with your existing tools or standalone.

[Add to Claude](https://claude.ai/plugins/id/2da0c8d9-1e96-4394-b0f4-3249613186f8%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Install in:** [Claude](https://claude.ai/desktop/customize/plugins/new?marketplace=anthropics/knowledge-work-plugins&plugin=engineering)
- **Categories:** Engineering, Code, Files and documents, Logs and errors, Pull requests
- **Source:** [GitHub](https://github.com/anthropics/knowledge-work-plugins/tree/HEAD/engineering)
- **Listed:** February 2026

Streamline engineering workflows — standups, code review, architecture decisions, incident response, and technical documentation.

You can use Engineering to:

**Code Review:**  
"Review this pull request and flag potential issues with error handling and performance"

**Architecture Decision:**  
"Draft an ADR for migrating our monolith to microservices"

**Incident Response:**  
"Write a post-mortem for yesterday's database outage with root cause analysis"

**Standup Summary:**  
"Summarize our team's recent commits and PRs into a standup update"

## What’s included

### Connectors

- **Asana** (Auto-connect): Connects to mcp.asana.com
  - Plugin URL: `https://mcp.asana.com/v2/mcp`
  - Sign-in: Required
  - Tools: `create_project_preview`, `create_task_preview`, `search_tasks_preview`, `get_status_overview`, `get_items_for_portfolio`, `get_portfolio`, `get_portfolios`, `get_project`, `get_projects`, `get_task`, `get_tasks`, `get_user`, `get_workspace_users`, `search_objects`, `update_task`
- **Atlassian** (Auto-connect): Connects to mcp.atlassian.com
  - Plugin URL: `https://mcp.atlassian.com/v2/mcp`
  - Sign-in: Required
  - Tools: `atlassianUserInfo`, `getAccessibleAtlassianResources`, `discover`, `executeRead`, `executeWrite`, `executeDestructive`, `getJiraIssue`, `createJiraIssue`, `editJiraIssue`, `transitionJiraIssue`, `addOrEditJiraIssueComment`, `searchJiraIssuesUsingJql`, `getConfluenceContent`, `createConfluenceContent`, `updateConfluenceContent`, `searchConfluence`, `getTeamworkGraphContext`, `getTeamworkGraphObject`, `addTeamworkGraphContext`, `search`, `getLoomVideo`
- **Datadog** (Auto-connect): Connects to mcp.datadoghq.com
  - Plugin URL: US1 `https://mcp.datadoghq.com/v1/mcp?toolsets=all,visualizations`, US3 `https://mcp.us3.datadoghq.com/v1/mcp?toolsets=all,visualizations`, US5 `https://mcp.us5.datadoghq.com/v1/mcp?toolsets=all,visualizations`, EU `https://mcp.datadoghq.eu/v1/mcp?toolsets=all,visualizations`, AP1 `https://mcp.ap1.datadoghq.com/v1/mcp?toolsets=all,visualizations`, AP2 `https://mcp.ap2.datadoghq.com/v1/mcp?toolsets=all,visualizations`, UK1 `https://mcp.uk1.datadoghq.com/v1/mcp?toolsets=all,visualizations`
  - Sign-in: Required
  - Tools: `search_datadog_logs`, `analyze_datadog_logs`, `search_datadog_events`, `aggregate_events`, `get_datadog_metric`, `search_datadog_metrics`, `get_datadog_metric_context`, `search_datadog_monitors`, `get_datadog_trace`, `search_datadog_spans`, `aggregate_spans`, `search_datadog_incidents`, `get_datadog_incident`, `search_datadog_hosts`, `search_datadog_services`, `search_datadog_service_dependencies`, `search_datadog_dashboards`, `get_datadog_notebook`, `search_datadog_notebooks`, `create_datadog_notebook`, `edit_datadog_notebook`, `search_datadog_rum_events`, `aggregate_rum_events`, `submit_mcp_feedback`, `validate_monitor_definition`, `get_monitor_templates`, `monitor_groups_search`, `search_datadog_slos`, `create_datadog_monitor`, `get_monitor_coverage`, `search_datadog_database_plans`, `search_datadog_database_samples`, `search_datadog_error_tracking_issues`, `get_datadog_error_tracking_issue`, `list-feature-flags`, `get-feature-flag`, `list-environments`, `list-allocations-for-feature-flag`, `create-feature-flag`, `check-flag-implementation`, `update-feature-flag-environment`, `sync-allocations-for-feature-flag-environment`, `get-canary-results`, `list-guardrail-metrics`, `get-guardrail-metric`, `search_llmobs_spans`, `get_llmobs_trace`, `get_llmobs_span_details`, `get_llmobs_span_content`, `find_llmobs_error_spans`, `expand_llmobs_spans`, `get_llmobs_agent_loop`, `get_llmobs_evaluator`, `list_llmobs_evals`, `get_llmobs_eval_aggregate_stats`, `get_llmobs_experiment_summary`, `list_llmobs_experiment_events`, `get_llmobs_experiment_event`, `get_llmobs_experiment_metric_values`, `get_llmobs_experiment_dimension_values`, `search_ndm_devices`, `get_ndm_device`, `search_ndm_interfaces`, `get_network_path_test_runs`, `analyze_cloud_network_monitoring`, `aap_onboarding`, `browser_onboarding`, `code_coverage_onboarding`, `devices_onboarding`, `docker_onboarding`, `ecs_onboarding`, `kubernetes_onboarding`, `llm_observability_onboarding`, `serverless_onboarding`, `source_map_uploads`, `studio_onboarding`, `test_optimization_onboarding`, `search_security_findings`, `analyze_security_findings`, `security_findings_schema`, `search_datadog_security_signals`, `security_signals_schema`, `search_cws_agent_events`, `cws_agent_events_schema`, `list_datadog_skills`, `load_datadog_skill`, `search_datadog_ci_pipeline_events`, `aggregate_datadog_ci_pipeline_events`, `get_datadog_flaky_tests`, `search_datadog_test_events`, `aggregate_datadog_test_events`, `get_datadog_code_coverage_branch_summary`, `get_datadog_code_coverage_commit_summary`, `search_pr_insights`, `get_prs_by_head_branch`, `get_synthetics_tests`, `edit_synthetics_tests`, `synthetics_test_wizard`, `list_datadog_workflows`, `get_datadog_workflow`, `execute_datadog_workflow`, `get_datadog_workflow_instance`, `update_datadog_workflow_with_agent_trigger`, `analyze_datadog_security_signals`, `get_datadog_security_signal`, `get_datadog_security_signals_schema`, `get_datadog_security_detection_rule`, `get_datadog_security_detection_rules_schema`, `list_datadog_security_detection_rules`, `create_datadog_security_detection_rule`, `update_datadog_security_detection_rule`, `delete_datadog_security_detection_rules`, `get_datadog_security_suppressions`, `create_datadog_security_suppression`, `update_datadog_security_suppression`, `delete_datadog_security_suppression`, `update_datadog_security_signals_triage`, `ddsql_create_link`, `ddsql_get_spec`, `ddsql_run_query`, `ddsql_schema_get_table_columns`, `ddsql_schema_search_tables`, `ddsql_schema_search_unstructured_fields`, `ddsql_read_saved_query`, `ddsql_search_saved_queries`, `ddsql_upsert_saved_query`, `get_datadog_dashboard`, `upsert_datadog_dashboard`, `delete_datadog_dashboard`, `ask_widget_expert`, `get_widget_reference`, `validate_dashboard_widget`, `search_datadog_k8s_resources`, `describe_datadog_k8s_resource`, `get_datadog_k8s_manifest`, `get_kafka_client_configuration`, `get_kafka_schema_registry_subject_versions`, `list_kafka_schema_registry_schemas`, `list_kafka_broker_configuration_versions`, `list_kafka_topic_configuration_versions`, `read_kafka_messages`, `list_reference_tables`, `get_reference_table_rows`, `list_reference_table_rows`, `create_reference_table`, `append_reference_table_rows`, `find_datadog_database_instances`, `get_datadog_database_calling_services`, `get_datadog_database_explain_plans`, `get_datadog_database_health_signals`, `get_datadog_database_query_performance`, `get_datadog_database_query_statement`, `get_datadog_database_recommendations`, `get_datadog_database_schemas`, `optimize_datadog_database_query`, `get_profiling_field_values`, `get_profiling_fields`, `get_profiling_profile_types`, `get_profiling_runtime_ids`, `get_profiling_service_insights`, `get_profiling_services`, `get_profiling_tag_names`, `get_profiling_tag_values`, `get_profiling_timeseries`, `explore_profiling_call_graph`, `explore_profiling_flame_graph`, `explore_profiling_timeline`, `aggregate_dora_deployments`, `search_dora_deployments`, `get_datadog_flaky_tests_management_policies`, `update_datadog_flaky_test_states`, `get_datadog_test_optimization_settings`, `retry_datadog_ci_job`, `update_datadog_error_tracking_issue`, `generate_monitor_message`, `recommend_monitor_threshold`, `linux_onboarding`, `list_llmobs_evals_by_ml_app`, `upsert_llmobs_evaluator`, `delete_llmobs_evaluator`, `get_widget`, `visualize_tabular_data`
- **GitHub**: Connects to api.githubcopilot.com
- **Gmail**: Sends data to another service
  - Plugin URL: `https://gmailmcp.googleapis.com/mcp/v1`
  - Sign-in: Required
  - Tools: `apply_sensitive_message_label`, `apply_sensitive_thread_label`, `create_draft`, `create_filter`, `create_label`, `delete_label`, `forward`, `get_message`, `get_thread`, `label_message`, `label_thread`, `list_drafts`, `list_filters`, `list_labels`, `mark_message_spam`, `mark_thread_spam`, `reply`, `search_threads`, `send_message`, `trash_message`, `trash_thread`, `unlabel_message`, `unlabel_thread`, `unmark_message_spam`, `unmark_thread_spam`, `untrash_message`, `untrash_thread`, `update_draft`, `update_label`
- **Google Calendar**: Sends data to another service
  - Plugin URL: `https://calendarmcp.googleapis.com/mcp/v1`
  - Sign-in: Required
  - Tools: `create_event`, `delete_event`, `get_event`, `list_calendars`, `list_events`, `respond_to_event`, `search_events`, `suggest_time`, `update_event`
- **Linear** (Auto-connect): Connects to mcp.linear.app
  - Plugin URL: `https://mcp.linear.app/mcp`
  - Sign-in: Required
  - Tools: `list_comments`, `create_comment`, `list_cycles`, `get_document`, `list_documents`, `get_issue`, `list_issues`, `create_issue`, `update_issue`, `list_issue_statuses`, `get_issue_status`, `list_my_issues`, `list_issue_labels`, `list_projects`, `get_project`, `create_project`, `update_project`, `list_teams`, `get_team`, `list_users`, `get_user`, `search_documentation`
- **Notion** (Auto-connect): Connects to mcp.notion.com
  - Plugin URL: `https://mcp.notion.com/mcp`
  - Sign-in: Required
  - Tools: `notion-search`, `notion-fetch`, `notion-create-pages`, `notion-update-page`, `notion-query-data-sources`, `notion-memory-search`, `notion-create-comment`, `notion-get-comments`, `notion-query-meeting-notes`, `notion-create-database`, `notion-update-data-source`, `notion-duplicate-page`, `notion-get-enabled-skills`, `notion-update-enabled-skills`, `notion-convert-page-to-skill`, `notion-upload-skill`, `notion-download-skill`, `notion-list-recent-pages`, `notion-list-favorite-pages`, `notion-list-shared-pages`, `notion-list-private-pages`, `notion-query-multiple-data-sources`, `notion-create-view`, `notion-update-view`, `notion-update-comment`, `notion-set-discussion-resolved`, `notion-set-comment-reaction`, `notion-delete-comment`, `notion-create-attachment`, `notion-download-attachment`, `notion-create-file-upload`, `notion-get-file-download-urls`, `notion-list-page-backlinks`, `notion-delete-pages`, `notion-restore-pages`, `notion-create-folder`, `notion-update-folder`, `notion-delete-databases`, `notion-move-pages`, `notion-connector-search`, `notion-complete-mcp-setup`, `notion-create-suggested-edit`, `notion-get-suggested-edit`, `notion-resolve-suggested-edit`, `notion-view-version`, `notion-calendar-list-calendars`, `notion-calendar-list-events`, `notion-calendar-list-coworkers-events`, `notion-calendar-list-calendar-resources`, `notion-calendar-list-contacts`, `notion-calendar-create-events`, `notion-calendar-update-events`, `notion-calendar-cancel-events`, `notion-search-agents`, `notion-spawn-session`, `notion-send-message-to-session`, `notion-query-sessions`, `notion-search-sessions`, `notion-get-session-status`, `notion-wait-session`, `notion-stop-session`, `notion-list-session-events`, `notion-read-session-event`, `notion-get-tool-access`, `notion-get-async-task`, `notion-get-users`, `notion-get-teams`, `notion-get-groups`, `notion-get-self`
- **PagerDuty** (Auto-connect): Connects to mcp.pagerduty.com
  - Plugin URL: `https://mcp.pagerduty.com/mcp`
  - Sign-in: Required
  - Tools: `browse_incidents`, `manage_incidents`, `browse_services`, `manage_services`, `browse_schedules`, `manage_schedules`, `browse_teams`, `manage_teams`, `browse_event_orchestrations`, `manage_event_orchestrations`, `browse_alert_grouping`, `manage_alert_grouping`, `browse_status_pages`, `manage_status_pages`, `browse_escalation_policies`, `browse_users`, `browse_change_events`, `browse_activity`
- **Slack** (Auto-connect): Connects to mcp.slack.com
  - Plugin URL: `https://mcp.slack.com/mcp`
  - Sign-in: Required
  - Tools: `slack_send_message`, `slack_search_public_and_private`, `slack_search_users`, `slack_search_channels`, `slack_search_public`, `slack_read_channel`, `slack_read_thread`, `slack_create_canvas`, `slack_update_canvas`, `slack_read_canvas`, `slack_read_user_profile`

### Skills

- **architecture**: Create or evaluate an architecture decision record (ADR). Use when choosing between technologies (e.g., Kafka vs SQS), documenting a design decision with trade-offs and consequences, reviewing a syste…
- **code-review**: Review code changes for security, performance, and correctness. Trigger with a PR URL or diff, "review this before I merge", "is this code safe?", or when checking a change for N+1 queries, injection…
- **debug**: Structured debugging session — reproduce, isolate, diagnose, and fix. Trigger with an error message or stack trace, "this works in staging but not prod", "something broke after the deploy", or when be…
- **deploy-checklist**: Pre-deployment verification checklist. Use when about to ship a release, deploying a change with database migrations or feature flags, verifying CI status and approvals before going to production, or…
- **documentation**: Write and maintain technical documentation. Trigger with "write docs for", "document this", "create a README", "write a runbook", "onboarding guide", or when the user needs help with any form of techn…
- **incident-response**: Run an incident response workflow — triage, communicate, and write postmortem. Trigger with "we have an incident", "production is down", an alert that needs severity assessment, a status update mid-in…
- **standup**: Generate a standup update from recent activity. Use when preparing for daily standup, summarizing yesterday's commits and PRs and ticket moves, formatting work into yesterday/today/blockers, or struct…
- **system-design**: Design systems, services, and architectures. Trigger with "design a system for", "how should we architect", "system design for", "what's the right architecture for", or when the user needs help with A…
- **tech-debt**: Identify, categorize, and prioritize technical debt. Trigger with "tech debt", "technical debt audit", "what should we refactor", "code health", or when the user asks about code quality, refactoring p…
- **testing-strategy**: Design test strategies and test plans. Trigger with "how should we test", "test strategy for", "write tests for", "test plan", "what tests do we need", or when the user needs help with testing approac…
