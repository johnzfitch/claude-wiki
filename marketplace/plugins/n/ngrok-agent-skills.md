---
title: "Ngrok Agent Skills"
source_url: https://claude.com/marketplace/plugins/ngrok-agent-skills
description: "Expose local services, route and secure traffic, receive webhooks, and more."
updated: 2026-12-28
---

# Ngrok Agent Skills

Expose local services, route and secure traffic, receive webhooks, and more.

[Add to Claude](https://claude.ai/plugins/id/54e48dc6-eb8f-4646-b0c8-e45fe7b16608%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Engineering, APIs, Servers and cloud
- **Source:** [GitHub](https://github.com/ngrok/skills)
- **Listed:** September 2026
- **More info:** [Developer website](https://github.com/ngrok/skills), [Privacy policy](https://ngrok.com/privacy)

## What’s included

### Connectors

- **Ngrok**: Connects to mcp.ngrok.com
  - Plugin URL: `https://mcp.ngrok.com/mcp`
  - Sign-in: Required
  - Tools: `delete_resource`, `docs_get_error`, `docs_get_page`, `docs_search`, `get_resource`, `gw_create_cloud_endpoint`, `gw_create_ip_policy`, `gw_create_ip_policy_rule`, `gw_create_secret`, `gw_create_vault`, `gw_get_connection`, `gw_get_traffic_inspector_request`, `gw_list_agents`, `gw_list_app_users`, `gw_list_certificate_authorities`, `gw_list_domains`, `gw_list_endpoints`, `gw_list_event_destinations`, `gw_list_event_subscriptions`, `gw_list_ip_policies`, `gw_list_ip_policy_rules`, `gw_list_kubernetes_operators`, `gw_list_secrets`, `gw_list_tcp_addresses`, `gw_list_tls_certificates`, `gw_list_vaults`, `gw_query_connections`, `gw_query_traffic_inspector`, `gw_reserve_domain`, `gw_reserve_tcp_address`, `gw_update_cloud_endpoint`, `gw_update_domain`, `gw_update_ip_policy`, `gw_update_ip_policy_rule`, `gw_update_secret`, `gw_update_tcp_address`, `gw_update_vault`, `gw_validate_traffic_policy`, `platform_get_endpoint_usage`, `platform_get_enforced_limits`, `platform_get_limits`, `platform_get_usage`, `platform_invite_team_member`, `platform_list_access_tokens`, `platform_list_api_keys`, `platform_list_authtokens`, `platform_list_ssh_keys`, `platform_list_team`, `platform_whoami`, `send_feedback`, `ship_configure_github_access`, `ship_connect_github`, `ship_create_app`, `ship_create_compute_pool`, `ship_create_environment`, `ship_diagnose_release`, `ship_get_compute_pool_options`, `ship_get_release_feed`, `ship_get_replica_logs`, `ship_link_compute_provider`, `ship_list_apps`, `ship_list_compute_pools`, `ship_list_compute_providers`, `ship_list_environments`, `ship_list_github_repositories`, `ship_list_integrations`, `ship_list_registry_credentials`, `ship_list_repository_build_targets`, `ship_update_app`, `ship_update_compute_pool`, `ship_update_environment`

### Skills

- **expose-localhost**: Expose a local service to the public internet using ngrok. Starts a tunnel, optionally adds OAuth or WAF via Traffic Policy. Handles HTTP services and raw TCP (SSH, RDP, databases). Use when asked to…
- **ngrok-engine**: Reference for ngrok's traffic model - what an endpoint is and what happens to traffic at the edge. Covers endpoint types (agent, cloud, internal), bindings and protocols (HTTP, TLS, TCP), and Traffic…
- **ngrok-setup**: Get authenticated and ready to use ngrok on whatever surface the task needs - agent CLI, an SDK, or infrastructure-as-code. Detects what is already installed, walks the one-time authtoken step, and ro…
- **ngrok-surfaces**: How to apply an ngrok endpoint and Traffic Policy on whichever surface the user is actually working in - the agent CLI and ngrok.yml, the ngrok SDKs (Go, JavaScript, Python, Rust) and the framework li…
- **provision-sandbox-access**: Give every sandbox, container, device, or tenant its own isolated ngrok endpoint, provisioned programmatically at runtime from a controlplane. Covers the per-workload resource set - service user, rese…
- **receive-webhooks**: Receive and verify inbound webhooks from providers like Stripe, GitHub, Twilio, Slack, or Shopify and deliver them to a local or private service without exposing that service to the public internet. V…
- **run-mcp-gateway**: Expose an in-development MCP (Model Context Protocol) server for remote testing against AI model providers like Claude and OpenAI, with per-provider authentication and traffic inspection. Puts a cloud…
- **secure-endpoint**: Put authentication, rate limiting, IP restrictions, header rules, or a custom response in front of an ngrok endpoint using a Traffic Policy, without changing application code. Covers requiring login (…
- **troubleshoot-ngrok**: Diagnose and fix ngrok errors and connection problems. Looks up the ERR_NGROK code (or the error message) in ngrok's error docs, then checks the account's live state - endpoints, agents, traffic, limi…
