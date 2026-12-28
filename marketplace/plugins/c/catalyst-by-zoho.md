---
title: "Catalyst by Zoho"
source_url: https://claude.com/marketplace/plugins/catalyst-by-zoho
description: "Official Claude Code plugin for Catalyst by Zoho — full-stack serverless cloud platform. With Skills that covers all services, SDKs, CLI, architecture patterns, pricing, migration guides, and Zoho MCP tool-based resource management."
updated: 2026-12-28
---

# Catalyst by Zoho

Official Claude Code plugin for Catalyst by Zoho — full-stack serverless cloud platform. With Skills that covers all services, SDKs, CLI, architecture patterns, pricing, migration guides, and Zoho MCP tool-based resource management.

[Add to Claude](https://claude.ai/plugins/id/d376a22e-83e7-49fb-8480-b8d9129c23fe%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install catalyst-by-zoho@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, APIs, Code, Databases, Files and documents, Automation and workflows, Servers and cloud
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/catalystbyzoho/claude-plugin)
- **Listed:** July 2026
- **More info:** [Developer website](https://github.com/catalystbyzoho/claude-plugin)

Official Claude Code plugin for Catalyst by Zoho — full-stack serverless cloud platform. With Skills that covers all services, SDKs, CLI, architecture patterns, pricing, migration guides, and Zoho MCP tool-based resource management.

## What’s included

### Connectors

- **Catalyst By Zoho**: Connects to catalyst.zohomcp.com
  - Sign-in: Required
  - Tools: `ZohoMCP_executeTool`, `ZohoMCP_getFeatures`, `ZohoMCP_getSchema`, `ZohoMCP_listTools`

### Skills

- **catalyst-appsail**: Catalyst AppSail — persistent backend PaaS with managed runtimes (Node.js, Java, Python) and custom Docker containers. Trigger on 'AppSail', 'persistent server', 'Docker on Catalyst', 'X_ZOHO_CATALYST…
- **catalyst-authentication**: Catalyst Authentication — user login/signup, ZAID, Web SDK auth flows, and OAuth token management via Connections. Trigger on 'authentication', 'login', 'signup', 'getCurrentUser', 'ZAID', 'isUserAuth…
- **catalyst-basics**: Core Catalyst project setup — directory structure, environments, CLI commands, and all Catalyst IDs (Project ID, ZAID, Table ID, Segment ID, Org ID). Trigger on 'start a Catalyst project', 'what is .c…
- **catalyst-by-zoho**: Expert coding assistant for Catalyst by Zoho — Zoho's full-stack serverless cloud platform. Use for any question about Catalyst services, CLI, SDKs, architecture, pricing, or Zoho MCP tool-based infra…
- **catalyst-cache**: Catalyst Cache — in-memory key-value store with TTL for ephemeral session and temporary data. Trigger on 'Cache', 'cache segment', 'cache key', 'TTL', 'segment.put', 'segment.get', or 'temporary data…
- **catalyst-datastore**: Catalyst Data Store — relational cloud database with ZCQL, CRUD operations, table permissions, and result pagination. Requires MCP connection — check for the ZohoMCP\_\* meta-tools before any operation.…
- **catalyst-functions**: Catalyst serverless functions — all 7 types (Basic I/O, Advanced I/O, Event, Cron, Job, Integration, Browser Logic), handler signatures, catalyst-config.json, Security Rules, API Gateway routing, file…
- **catalyst-nosql**: Catalyst NoSQL — key-value table store with typed items built via NoSQLItem builder. Partition key required. Trigger on 'NoSQL', 'nosql.table', 'insertItems', 'fetchItem', 'updateItems', 'deleteItems'…
- **catalyst-pricing**: Catalyst pricing — free tier limits, pay-as-you-go rates, GB-seconds calculation, and cost estimation for functions, storage, and other services. Trigger on 'pricing', 'cost', 'free tier', 'how much d…
- **catalyst-sdk**: Catalyst SDKs — initialization patterns, service access, and method reference for Node.js, Web (browser), Python, Java, Android, iOS, and Flutter. Trigger on 'SDK', 'zcatalyst-sdk-node', 'Node.js SDK'…
- **catalyst-signals**: Catalyst Signals — event-driven architecture platform for near-instantaneous communication between decoupled applications. Supports Zoho publishers, Catalyst publishers, custom publishers, webhooks, f…
- **catalyst-slate**: Catalyst Slate — Git-based frontend hosting for React, Next.js, Vue, Angular, Svelte, Astro, SolidJS, Preact and other frameworks with preview deploys. Trigger on 'Slate', 'frontend hosting', 'slate-c…
- **catalyst-smartbrowz**: Catalyst SmartBrowz — browser automation and document generation service. Includes Headless (connect to a remote Chrome browser with Puppeteer/Playwright/Selenium), Browser Logic (serverless functions…
- **catalyst-stratus**: Catalyst Stratus — object storage service with upload/download, signed URLs, and multipart upload support. Stratus uses its own SDK-based APIs (not S3-API-compatible). Migrate from AWS S3 or GCS using…
- **catalyst-zia**: Catalyst Zia Services and QuickML — OCR, Face Analytics, Text Analytics, Object Detection, Barcode Scanner, Content Moderation, and AutoML predictions. Trigger on 'Zia', 'QuickML', 'OCR', 'face detect…
- **catalyst-zoho-mcp**: Catalyst Zoho MCP — manage Catalyst infrastructure (tables, buckets, cache) via CatalystbyZoho\_\* MCP tools using natural language. Trigger on 'Zoho MCP', 'MCP tools', 'catalyst MCP', 'CatalystbyZoho',…

### Commands

- **/switch-dc**: Switch the Catalyst by Zoho MCP server to a specified data center

### Hooks

- **SessionStart**: Runs when a session starts
