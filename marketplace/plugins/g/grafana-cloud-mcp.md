---
title: "Grafana Cloud"
source_url: https://claude.com/marketplace/plugins/grafana-cloud-mcp
description: "Hosted MCP server for AI-assisted Grafana Cloud observability — no local installation required."
updated: 2026-12-28
---

# Grafana Cloud

Hosted MCP server for AI-assisted Grafana Cloud observability — no local installation required.

[Add to Claude](https://claude.ai/plugins/id/6e668e47-be89-4071-bd00-62c5ea20ec72%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install grafana-cloud-mcp@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Logs and errors, Servers and cloud
- **Source:** [GitHub](https://github.com/grafana/ai-marketplace/tree/HEAD/plugins/grafana-cloud-mcp)
- **Listed:** June 2026
- **More info:** [Developer website](https://github.com/grafana/ai-marketplace/tree/main/plugins/grafana-cloud-mcp)

Hosted MCP server for AI-assisted Grafana Cloud observability — no local installation required.

## What’s included

### Connectors

- **Grafana Cloud**: Connects to mcp.grafana.com
  - Plugin URL: `https://mcp.grafana.com/mcp`
  - Sign-in: Required
  - Tools: `add_activity_to_incident`, `alerting_manage_routing`, `alerting_manage_rules`, `ask_assistant`, `create_annotation`, `create_folder`, `create_incident`, `describe_clickhouse_table`, `describe_infrastructure`, `find_error_pattern_logs`, `find_slow_requests`, `generate_deeplink`, `get_alert_group`, `get_annotation_tags`, `get_annotations`, `get_assertions`, `get_current_oncall_users`, `get_dashboard_by_uid`, `get_dashboard_panel_queries`, `get_dashboard_property`, `get_dashboard_summary`, `get_datasource`, `get_incident`, `get_oncall_shift`, `get_panel_image`, `get_query_examples`, `get_sift_analysis`, `get_sift_investigation`, `list_alert_groups`, `list_clickhouse_tables`, `list_cloudwatch_dimensions`, `list_cloudwatch_metrics`, `list_cloudwatch_namespaces`, `list_datasources`, `list_incidents`, `list_loki_label_names`, `list_loki_label_values`, `list_oncall_schedules`, `list_oncall_teams`, `list_oncall_users`, `list_prometheus_label_names`, `list_prometheus_label_values`, `list_prometheus_metric_metadata`, `list_prometheus_metric_names`, `list_pyroscope_label_names`, `list_pyroscope_label_values`, `list_pyroscope_profile_types`, `list_sift_investigations`, `query_clickhouse`, `query_cloudwatch`, `query_elasticsearch`, `query_loki_logs`, `query_loki_patterns`, `query_loki_stats`, `query_prometheus`, `query_prometheus_histogram`, `query_pyroscope`, `search_dashboards`, `search_folders`, `update_annotation`, `update_dashboard`

### Skills

- **grafana-cloud-mcp-tools**: Connect to and use the Grafana Cloud MCP server effectively, including natural-language Grafana Assistant questions and observability investigations. Covers setup, OAuth authorization, the Read, Query…
