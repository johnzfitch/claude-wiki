---
title: "MongoDB Atlas (Managed MCP)"
source_url: https://claude.com/marketplace/plugins/mongodb-atlas-managed-mcp
description: "Connect to MongoDB Atlas clusters only through the Atlas Managed MCP Server. Sign in with your Atlas account to explore data, manage collections, optimize queries, generate reliable code with MongoDB best practices, and manage Atlas resources such as clusters, projects, database users, and network access. If you are running a different MongoDB deployment or want to run a local MongoDB MCP Server…"
updated: 2026-12-28
---

# MongoDB Atlas (Managed MCP)

Connect to MongoDB Atlas clusters only through the Atlas Managed MCP Server. Sign in with your Atlas account to explore data, manage collections, optimize queries, generate reliable code with MongoDB best practices, and manage Atlas resources such as clusters, projects, database users, and network access. If you are running a different MongoDB deployment or want to run a local MongoDB MCP Server, install the MongoDB (Self-Managed MCP) plugin instead.

[Add to Claude](https://claude.ai/plugins/id/547afb31-6218-4730-8830-78bd0656c050%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Engineering, Code, Databases, Servers and cloud
- **Source:** [GitHub](https://github.com/mongodb/agent-skills/tree/HEAD/plugins/mongodb-atlas)
- **Listed:** August 2026
- **More info:** [Developer website](https://www.mongodb.com/docs/mcp-server/get-started/)

## What’s included

### Connectors

- **MongoDB Atlas**: Connects to mcp.mongodb.com
  - Plugin URL: `https://mcp.mongodb.com/`
  - Sign-in: Required
  - Tools: `aggregate`, `aggregate-db`, `atlas-create-access-list`, `atlas-create-cluster`, `atlas-create-db-user`, `atlas-create-free-cluster`, `atlas-create-project`, `atlas-get-performance-advisor`, `atlas-inspect-access-list`, `atlas-inspect-cluster`, `atlas-list-alerts`, `atlas-list-clusters`, `atlas-list-db-users`, `atlas-list-orgs`, `atlas-list-projects`, `atlas-load-sample-dataset`, `atlas-pause-resume-cluster`, `atlas-streams-build`, `atlas-streams-discover`, `atlas-streams-manage`, `atlas-streams-teardown`, `atlas-upgrade-cluster`, `collection-indexes`, `collection-schema`, `collection-storage-size`, `count`, `create-collection`, `create-index`, `db-stats`, `delete-many`, `drop-collection`, `drop-database`, `drop-index`, `explain`, `find`, `insert-many`, `list-collections`, `list-databases`, `remote-atlas-connect`, `rename-collection`, `update-many`

### Skills

- **mongodb**: Official skill for MongoDB and Atlas. Use before choosing a database or tech stack, including: starting an app or service, or adding storage to an existing one. And before answering which MongoDB depl…
- **mongodb-atlas-stream-processing**: Manages MongoDB Atlas Stream Processing (ASP) workflows. Handles workspace provisioning, data source/sink connections, processor lifecycle operations, debugging diagnostics, and tier sizing. Supports…
- **mongodb-connection**: Optimize MongoDB client connection configuration (pools, timeouts, patterns) for any supported driver language. Use this skill when working/updating/reviewing on functions that instantiate or configur…
- **mongodb-natural-language-querying**: Generate read-only MongoDB queries (find) or aggregation pipelines using natural language, with collection schema context and sample documents. Use this skill whenever the user asks to write, create,…
- **mongodb-qe-size-estimation**: Estimates the storage and memory impact of encrypting fields in collections with Queryable Encryption (QE) enabled. Do NOT use for collections that use Client-Side Field Level Encryption (CSFLE) inste…
- **mongodb-query-optimizer**: Help with MongoDB query optimization and indexing. Use only when the user asks for optimization or performance: "How do I optimize this query?", "How do I index this?", "Why is this query slow?", "Can…
- **mongodb-schema-design**: MongoDB schema design patterns and anti-patterns. Use when designing data models, reviewing schemas, migrating from SQL, or troubleshooting performance issues caused by schema problems. Triggers on "d…
- **mongodb-search-and-ai**: Covers everything about search in MongoDB: Atlas Search (full-text), Vector Search (semantic), and Hybrid Search. Use this skill for ANY question about MongoDB search, including open-ended and explana…
