---
title: "Prisma"
source_url: https://claude.com/marketplace/plugins/prisma
description: "Prisma MCP integration for Postgres database management, schema migrations, SQL queries, and connection string management. Provision Prisma Postgres databases, run migrations, and interact with your data directly."
updated: 2026-12-28
---

# Prisma

Prisma MCP integration for Postgres database management, schema migrations, SQL queries, and connection string management. Provision Prisma Postgres databases, run migrations, and interact with your data directly.

[Add to Claude](https://claude.ai/plugins/id/270be693-343f-409c-9c8f-48bbcaa381f0%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install prisma@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code, Databases
- **Source:** [GitHub](https://github.com/prisma/claude-plugin)
- **Listed:** March 2026

Prisma MCP integration brings natural language database management to Claude Code. Connect to Prisma Postgres databases to provision new instances, run schema migrations, execute SQL queries, analyze data, and manage connection strings — all through conversational prompts. The plugin configures both a local MCP server (via `npx prisma mcp`) and a remote hosted server at `mcp.prisma.io`, giving you flexibility for local development and cloud workflows.

Key capabilities include creating and configuring databases, executing queries and analyzing results, managing schema migrations, handling backups and connection strings, and opening Prisma Studio to browse your data. The integration supports enterprise-grade security with OAuth, and is compliant with GDPR, HIPAA, ISO 27001, and SOC 2.

**How to use:** Once installed, interact with your Postgres databases using natural language prompts like:

- `"Set up this project with a new database in us-east-1"`
- `"Show me all users who signed up this week and their activity levels"`
- `"Check my migration status and create a new user preferences table"`
- `"Create a new database from the most recent backup"`
- `"Open Prisma Studio and show me the data in my users table"`

## What’s included

### Connectors

- **Prisma-Local**: Runs on your computer
- **Prisma-Remote**: Connects to mcp.prisma.io
