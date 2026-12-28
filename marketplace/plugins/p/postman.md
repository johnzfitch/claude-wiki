---
title: "Postman"
source_url: https://claude.com/marketplace/plugins/postman
description: "Full API lifecycle management for Claude Code. Sync collections, generate client code, discover APIs, run tests, create mocks, publish docs, and audit security. Powered by the Postman MCP Server."
updated: 2026-12-28
---

# Postman

Full API lifecycle management for Claude Code. Sync collections, generate client code, discover APIs, run tests, create mocks, publish docs, and audit security. Powered by the Postman MCP Server.

[Add to Claude](https://claude.ai/plugins/id/511fe5c4-e17e-46fa-b303-734ffc393710%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install postman@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, APIs, Code, Logs and errors, Automation and workflows
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/postman-devrel/postman-claude-code-plugin)
- **Listed:** March 2026
- **More info:** [Developer website](https://learning.postman.com/docs/developer/postman-mcp-server/)

Full API lifecycle management for Claude Code. Sync collections, generate client code, discover APIs, run tests, create mocks, publish docs, and audit security. Powered by the Postman MCP Server.

## What’s included

### Connectors

- **Postman**: Sends data to another service
  - Plugin URL: `https://mcp.postman.com/minimal`
  - Sign-in: Required
  - Tools: `createCollection`, `updateCollection`, `deleteCollection`, `getCollection`, `getAllCollections`, `createFolder`, `updateFolder`, `deleteFolder`, `getFolder`, `createRequest`, `updateRequest`, `deleteRequest`, `getRequest`, `createResponse`, `updateResponse`, `deleteResponse`, `getResponse`, `createEnvironment`, `updateEnvironment`, `deleteEnvironment`, `getEnvironment`, `getAllEnvironments`, `createWorkspace`, `updateWorkspace`, `deleteWorkspace`, `getWorkspace`, `getAllWorkspaces`, `createMock`, `updateMock`, `deleteMock`, `getMock`, `getAllMocks`, `createMonitor`, `updateMonitor`, `deleteMonitor`, `getMonitor`, `getAllMonitors`, `createAPI`, `updateAPI`, `deleteAPI`, `getAPI`, `getAllAPIs`

### Skills

- **ai-readiness**: Scores a Postman collection or an OpenAPI spec for how well an AI agent can discover, understand, call, and recover from errors with it — missing examples, undocumented errors, and ambiguous parameter…
- **api-discovery**: Finds what APIs, collections, specs, or requests already exist before building something new, and answers questions about how they relate. Use when the user asks "does an API for X already exist," "wh…
- **api-documentation**: Generate filesystem-first agent friendly api documentation that you can share with your teammates without hassle. Use when the user asks to "publish API docs," "generate documentation for this API," "…
- **api-engineer**: Default entry point for API engineering work — designing, implementing, mocking, testing, monitoring, documenting, or deploying an API.
- **api-mocking**: Stands up a fake backend that behaves like a real API — from a collection or an OpenAPI spec, running locally or pushed to Postman's cloud for a durable URL — plus request-time scenario and status-cod…
- **api-monitoring**: Creates, schedules, and manages Postman Monitors — recurring checks against a live API — triggers ad hoc runs, inspects job/run history to diagnose failures, and hosts self-hosted execution runners fo…
- **api-testing**: Runs tests against an API from the command line — a single ad-hoc request, a full collection of pm.test assertions, or matching real captured app traffic against a collection contract. Use when the us…
- **bootstrap**: Resolves the Postman CLI, authenticates, links the workspace, and records this repo's spec path, collections directory and workspace id. Use when the user asks to "set up Postman here", "connect this…
- **ci-integration**: Common CI integrations that can added as independent pass/fail gates. Use when the user asks to "add Postman to CI," "run this collection on every PR," "fail the build on a governance violation," or "…
- **collection-schema-v3**: The reference for the git-native v3 collection file format — one YAML file per request/folder/example under postman/collections/, plus postman/environments/. Read before writing, editing, or generatin…
- **flows**: Runs, deploys, and debugs Postman Flows from the command line — executing a flow file locally, triggering a deployed flow over its webhook, deploying one so it becomes callable, and tracing a failed r…
- **performance-testing**: Load-tests a collection with concurrent virtual users, a chosen load profile, and pass/fail thresholds on latency or error rate — run locally or on Postman's cloud runners. Use when the user asks to "…
- **postman-mcp-server**: Postman concepts and MCP tool guidance. Loaded when working with Postman MCP tools to make better decisions about tool selection and workarounds.

### Hooks

- **SessionStart**: Runs when a session starts
