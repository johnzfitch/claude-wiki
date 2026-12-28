---
title: "Render"
source_url: https://claude.com/marketplace/plugins/render
description: "Deploy, debug, and monitor applications on Render. Includes skills, an agent, slash commands, a render.yaml validation hook, and the Render MCP server preconfigured over OAuth."
updated: 2026-12-28
---

# Render

Deploy, debug, and monitor applications on Render. Includes skills, an agent, slash commands, a render.yaml validation hook, and the Render MCP server preconfigured over OAuth.

[Add to Claude](https://claude.ai/plugins/id/32a2a4ac-3ec9-4f39-8909-70c1c3ffca1b%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install render@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code, Databases, Logs and errors, Automation and workflows, Servers and cloud
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/render-oss/render-plugin-claude-code)
- **Listed:** May 2026
- **More info:** [Developer website](https://github.com/render-oss/render-plugin-claude-code), [Privacy policy](https://render.com/privacy)

Deploy, debug, and monitor applications on Render. Includes skills, an agent, slash commands, and a render.yaml validation hook.

## What’s included

### Connectors

- **Render**: Connects to mcp.render.com
  - Plugin URL: `https://mcp.render.com/mcp`
  - Sign-in: Required
  - Tools: `create_cron_job`, `create_key_value`, `create_postgres`, `create_static_site`, `create_web_service`, `get_deploy`, `get_key_value`, `get_metrics`, `get_postgres`, `get_selected_workspace`, `get_service`, `list_deploys`, `list_key_value`, `list_log_label_values`, `list_logs`, `list_postgres_instances`, `list_services`, `list_workspaces`, `query_render_postgres`, `select_workspace`, `trigger_deploy`, `update_cron_job`, `update_environment_variables`, `update_static_site`, `update_web_service`

### Skills

- **render-background-workers**: Sets up and configures background workers on Render for queue-based job processing. Use when the user needs to process async jobs, consume from a queue, run Celery/Sidekiq/BullMQ/Asynq/Oban workers, h…
- **render-blueprints**: Authors and validates render.yaml Blueprints for Render infrastructure. Use when the user needs to write or edit a render.yaml, wire services together with fromDatabase/fromService/fromGroup, set up p…
- **render-cli**: Installs and uses the Render CLI for deploys, logs, SSH, psql, Blueprint planning, approval, validation, and automation. Use when the user needs to run Render CLI commands, script deploys in CI/CD, au…
- **render-cron-jobs**: Configures and troubleshoots scheduled tasks on Render using cron job services. Use when the user needs to run something on a schedule, write a cron expression, set up a periodic job, migrate from Her…
- **render-debug**: Debug failed Render deployments by analyzing logs, metrics, and database state. Identifies errors (missing env vars, port binding, OOM, etc.) and suggests fixes. Use when deployments fail, services wo…
- **render-deploy**: Deploys applications to Render by analyzing codebases, authoring Blueprints, reviewing infrastructure plans, and applying authorized changes through MCP or CLI. Use when the user wants to deploy, host…
- **render-disks**: Attaches and manages persistent disks on Render services—mount paths, sizing, snapshots, file transfers, and single-instance constraints. Use when the user needs persistent storage, file uploads, a cu…
- **render-docker**: Builds and deploys Docker containers on Render—Dockerfiles, multi-stage builds, Blueprint Docker fields, private registries, layer caching, and platform constraints. Use when the user mentions Docker,…
- **render-domains**: Configures custom domains and TLS certificates on Render—DNS setup, CNAME records, apex domains, wildcard domains, and certificate troubleshooting. Use when the user needs to add a custom domain, conf…
- **render-env-vars**: Configures environment variables, secrets, and env groups on Render. Use when the user needs to set env vars, wire secrets between services, create env groups, use generateValue, set sync: false, or t…
- **render-keyvalue**: Provisions and configures Render Key Value (Redis-compatible Valkey 8) instances for caching, session storage, and job queues. Use when the user needs Key Value, uses Redis or Valkey, or needs a cache…
- **render-mcp**: Connects and configures the Render MCP server for AI coding tools—setup per tool (Cursor, Claude Code, Codex), authentication, workspace selection, capability discovery, and troubleshooting. Use when…
- **render-migrate-from-heroku**: Migrate from Heroku to Render by reading local project files and generating equivalent Render services. Triggers: any mention of migrating from Heroku, moving off Heroku, Heroku to Render migration, o…
- **render-monitor**: Monitor Render services in real-time. Check health, performance metrics, logs, and resource usage. Use when users want to check service status, view metrics, monitor performance, or verify deployments…
- **render-networking**: Connects Render services over the private network—internal DNS, service discovery, and cross-service communication. Use when the user needs to wire services together, resolve internal hostnames, troub…
- **render-postgres**: Sets up and optimizes Managed PostgreSQL on Render—connection strings (internal vs external), creation constraints, storage autoscaling, connection limits, high availability, read replicas, backups, a…
- **render-private-services**: Configures Render private services—internal-only apps that accept traffic exclusively from other Render services over the private network. Use when the user needs an internal API, microservice, gRPC s…
- **render-sandboxes**: Run untrusted code in Render Sandboxes using the SDK or CLI. Use for user-submitted or agent-generated code, isolated builds and tests, file transfer, snapshots and reusable environments, egress polic…
- **render-scaling**: Scales Render services—configures autoscaling targets, chooses instance compute plans, sets manual instance counts, and optimizes cost. Use when the user needs to handle more traffic, set up autoscali…
- **render-static-sites**: Deploys and configures static sites on Render's global CDN—build commands, publish paths, SPA routing, redirects, custom headers, and PR previews. Use when the user needs to deploy a static site, set…
- **render-web-services**: Configures Render web services—port binding, TLS, health checks, custom domains, auto-deploy, PR previews, persistent disks, and deploy lifecycle. Use when the user needs to set up a web service, fix…
- **render-workflows**: Onboard first-time users, build, validate locally, deploy, and troubleshoot Render Workflows with the current Python or TypeScript SDK. Use for guided first-prompt setup (local testing, deploying an e…

### Commands

- **/check-render-status**: Check the health and status of Render services.
- **/deploy-to-render**: Deploy the current project to Render.

### Agents

- **render-assistant**: Render deployment specialist that helps with render.yaml authoring, service configuration, debugging, and monitoring.

### Hooks

- **PostToolUse**: Runs after a tool call
