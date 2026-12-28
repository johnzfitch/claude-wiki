---
title: "Sentry"
source_url: https://claude.com/marketplace/plugins/sentry
description: "Sentry Plugin for Claude Code to help with debugging including MCP and skill capabilities."
updated: 2026-12-28
---

# Sentry

Sentry Plugin for Claude Code to help with debugging including MCP and skill capabilities.

[Add to Claude](https://claude.ai/plugins/id/6c9aa41d-665b-4586-a45d-58e53d24dc11%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install sentry@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code, Logs and errors, Servers and cloud
- **Source:** [GitHub](https://github.com/getsentry/plugin-claude)
- **Listed:** June 2026
- **More info:** [Support](https://sentry.help/)

The Sentry plugin brings powerful error monitoring and debugging capabilities directly into Claude Code. Connect to your Sentry environment to analyze production errors, investigate stack traces, and identify patterns across issues—all through natural language queries. The plugin provides real-time access to your error data with severity indicators, user impact metrics, and direct links to Sentry issues.

Key features include the issue-summarizer agent for parallel analysis of multiple issues, automatic pattern detection across error types, and root cause investigation with actionable fix suggestions. The plugin quantifies user impact and prioritizes issues by severity, helping you focus on what matters most.

**How to use:**

Use `/seer` followed by natural language queries like "What are the top errors in the last 24 hours?" or "Show me unresolved issues assigned to me." Run `/getIssues [projectName]` to retrieve recent issues from a specific project. The sentry-code-review skill automatically analyzes and fixes detected bugs in GitHub Pull Requests.

## What’s included

### Connectors

- **Sentry**: Connects to mcp.sentry.dev
  - Plugin URL: `https://mcp.sentry.dev/mcp`
  - Sign-in: Required
  - Tools: `whoami`, `find_organizations`, `find_teams`, `find_projects`, `find_issues`, `find_releases`, `find_tags`, `get_issue_details`, `get_event_attachment`, `update_issue`, `find_errors`, `find_transactions`, `create_team`, `create_project`, `update_project`, `create_dsn`, `find_dsns`, `analyze_issue_with_seer`, `search_docs`, `get_doc`

### Skills

- **sentry-create-alert**: Create Sentry alerts using the workflow engine API. Use when asked to create alerts, set up notifications, configure issue priority alerts, or build workflow automations. Supports email, Slack, PagerD…
- **sentry-debug-issue**: Debug and fix a Sentry issue — find it (by link, ID, or search), pull full context (stack trace, breadcrumbs, trace, logs), optionally run Seer root-cause / autofix, apply the code fix, and resolve it…
- **sentry-fix-stack-traces**: Make Sentry stack traces readable — upload source maps for JavaScript/TypeScript, or debug files for native and mobile (dSYM, ProGuard/R8, NDK symbols, Dart obfuscation maps, .NET PDBs). Use when fram…
- **sentry-get-started**: Guided entry point for using Sentry through your agent. Orients you to your current setup and, for a new project, sets up Sentry end to end with sane defaults — provision a project, install the SDK (e…
- **sentry-instrument**: Instrument an application with Sentry — detect the platform, install and initialize the SDK if needed, and wire up any signal — error monitoring, tracing/performance, logging, metrics, profiling, sess…
- **sentry-otel-exporter-setup**: Configure the OpenTelemetry Collector with Sentry Exporter for multi-project routing and automatic project creation. Use when setting up OTel with Sentry, configuring collector pipelines for traces an…
- **sentry-setup-releases**: Set up Sentry releases and deploy tracking — tag events with a version and environment, create the release in CI with its commits, and wire up suspect commits and code mappings, so Sentry can show whi…
- **sentry-snapshots-cocoa**: Full Sentry Snapshots setup for Apple/Cocoa projects. Use when asked to "setup SnapshotPreviews", "setup Apple snapshot testing", "upload Apple snapshots to Sentry", "setup Apple snapshot GitHub Actio…
