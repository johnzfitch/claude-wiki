---
title: "Conviso MCP Server"
source_url: https://claude.com/marketplace/plugins/conviso-mcp-server
description: "Read and write Conviso Platform data (companies, projects, issues, assets, tickets, requirements, applications, scans, supply chain, AI-pentest, threat modelin…"
updated: 2026-12-28
---

# Conviso MCP Server

Read and write Conviso Platform data (companies, projects, issues, assets, tickets, requirements, applications, scans, supply chain, AI-pentest, threat modeling) from MCP clients.

[Add to Claude](https://claude.ai/directory/ant.dir.gh.convisoappsec.conviso-mcp)

- **Developer tier:** Verified
- **Made by:** [Conviso](https://github.com/convisoappsec)
- **Listed:** March 2026
- **More info:** [Documentation](https://github.com/convisoappsec/conviso-mcp#readme), [Support](https://github.com/convisoappsec/conviso-mcp/issues), [Privacy policy](https://www.iubenda.com/privacy-policy/55589285)

This MCP server exposes the Conviso Platform to MCP clients. It provides read tools for companies, projects, issues, assets, tickets, requirements, applications, scan histories, SBOM/supply-chain components, AI-pentest artifacts/executions and threat-model artifacts, plus write tools: a generic allowlisted mutation engine (list/describe/execute) and curated shortcuts for the most common writes (change issue status, create vulnerabilities/projects/assets/tickets, run DAST, trigger AI-pentest).

## Tools

`get_companies`, `get_company_info`, `get_issue`, `get_issues`, `get_top_vulnerabilities`, `get_projects`, `get_project`, `get_project_types`, `get_project_statuses`, `get_asset`, `get_assets`, `create_project_url`, `create_issue_url`, `get_mttr_over_time`, `get_overall_risk_score_history`, `get_today_date`, `get_tickets`, `get_ticket`, `get_requirements`, `get_requirement`, `get_project_requirements`, `get_applications`, `get_application`, `get_scan_histories`, `get_asset_scans_count`, `get_sbom_components`, `get_pentest_artifacts`, `get_pentest_artifact`, `get_pentest_execution`, `get_threat_model_artifacts`, `get_threat_model_artifact`, `list_mutations`, `describe_mutation`, `execute_mutation`, `change_issue_status`, `create_source_code_vulnerability`, `create_project`, `create_asset`, `create_ticket`, `run_dast`, `trigger_pentest`, `create_pentest_artifact`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
