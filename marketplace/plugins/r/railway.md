---
title: "Railway"
source_url: https://claude.com/marketplace/plugins/railway
description: "Railway agent skills and hosted MCP server for deploying, configuring, monitoring, and troubleshooting apps and infrastructure on Railway from Claude Code. Manage services, environments, deployments, databases, object storage, networking, and observability."
updated: 2026-12-28
---

# Railway

Railway agent skills and hosted MCP server for deploying, configuring, monitoring, and troubleshooting apps and infrastructure on Railway from Claude Code. Manage services, environments, deployments, databases, object storage, networking, and observability.

[Add to Claude](https://claude.ai/plugins/id/db04e594-b3b0-4640-8650-2836212fc16e%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install railway@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Databases, Logs and errors, Automation and workflows, Servers and cloud
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/railwayapp/railway-skills/tree/HEAD/plugins/railway)
- **Listed:** March 2026
- **More info:** [Developer website](https://docs.railway.com/agents)

Deploy and manage apps, databases, and infrastructure on [Railway](https://railway.com) directly from Claude Code. This plugin provides a comprehensive skill for the full Railway lifecycle — from creating projects and provisioning databases to deploying code, configuring environments, and debugging production issues. It supports Postgres, Redis, MySQL, MongoDB, S3-compatible storage buckets, custom domains, private networking, and multi-region deployments.

The plugin follows a CLI-first approach, using the `railway` CLI with JSON output for reliable automation, and falls back to Railway's GraphQL API for advanced operations. A built-in hook auto-approves Railway CLI and API commands so you don't need to manually confirm each one. Destructive actions still require explicit confirmation.

Five reference modules cover every aspect of Railway management: project and service setup, code deployment with build log streaming, environment and variable configuration (including template syntax), operational monitoring with metrics and log queries, and direct access to Railway's API and documentation.

**How to use:** Ask Claude to manage your Railway infrastructure using natural language. Example prompts:

- "Deploy my app to Railway"
- "Create a new Postgres database for my project"
- "Show me the logs for my API service from the last hour"
- "Set up a custom domain for my frontend"
- "Check why my deployment is failing"
- "Add a Redis cache to my project"
- "Show CPU and memory metrics for my service"
- "Create an S3 bucket in the Amsterdam region"

## What’s included

### Connectors

- **Railway**: Connects to mcp.railway.com
  - Plugin URL: `https://mcp.railway.com/`
  - Sign-in: Required
  - Tools: `accept-deploy`, `create-deployment`, `create-project`, `delete-feature-flag`, `deploy-artifact`, `get-feature-flag`, `get-logs`, `get-status`, `list-deployments`, `list-feature-flags`, `list-projects`, `list-services`, `railway-agent`, `redeploy`, `set-feature-flag`, `whoami`

### Skills

- **use-railway**: Operate Railway infrastructure: sign up for or sign in to a Railway account, create projects, provision services, databases, and buckets, deploy code, configure infrastructure as code, environments an…

### Hooks

- **PreToolUse**: Runs before a tool call
