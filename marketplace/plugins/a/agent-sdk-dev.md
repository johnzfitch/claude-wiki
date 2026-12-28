---
title: "Agent SDK Dev"
source_url: https://claude.com/marketplace/plugins/agent-sdk-dev
description: "Claude Agent SDK Development Plugin"
updated: 2026-12-28
---

# Agent SDK Dev

Claude Agent SDK Development Plugin

[Add to Claude](https://claude.ai/plugins/id/1889ed54-7436-4d44-90c5-fbaa7687e1d3%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install agent-sdk-dev@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Source:** [GitHub](https://github.com/anthropics/claude-plugins-official/tree/HEAD/plugins/agent-sdk-dev)
- **Listed:** November 2025

A comprehensive development kit for building Claude Agent SDK applications in TypeScript and Python. This plugin streamlines the entire lifecycle of Agent SDK development, from initial project scaffolding to verification against best practices.

Key features include an interactive project creation command that guides you through setup, automatically installs the latest SDK version, configures environment files, and creates working examples tailored to your use case. The plugin also includes verification agents that thoroughly check your application for correct SDK usage patterns, type safety, security practices, and documentation completeness.

**How to use:** Run `/new-sdk-app` to create a new Agent SDK project with interactive prompts for language choice (TypeScript/Python), project name, agent type, and starting point. After development, ask Claude to "Verify my Agent SDK application" to run comprehensive checks and receive a detailed report with recommendations.

The verification agents check SDK installation, environment setup, correct usage patterns, type safety (TypeScript), import structures, error handling, and documentation — providing an overall status of PASS, PASS WITH WARNINGS, or FAIL along with specific recommendations referencing official SDK documentation.

## What’s included

### Commands

- **/new-sdk-app**: Create and setup a new Claude Agent SDK application

### Agents

- **agent-sdk-verifier-py**: Use this agent to verify that a Python Agent SDK application is properly configured, follows SDK best practices and documentation recommendations, and is ready for deployment or testing. This agent sh…
- **agent-sdk-verifier-ts**: Use this agent to verify that a TypeScript Agent SDK application is properly configured, follows SDK best practices and documentation recommendations, and is ready for deployment or testing. This agen…
