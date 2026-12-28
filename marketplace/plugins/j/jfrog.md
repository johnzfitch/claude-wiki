---
title: "JFrog"
source_url: https://claude.com/marketplace/plugins/jfrog
description: "Official JFrog plugin. Connect Claude Code to JFrog to manage, secure, and govern your software supply chain. Give agents the context to build secure, compliant software."
updated: 2026-12-28
---

# JFrog

Official JFrog plugin. Connect Claude Code to JFrog to manage, secure, and govern your software supply chain. Give agents the context to build secure, compliant software.

[Add to Claude](https://claude.ai/plugins/id/8fba2576-be28-4baa-8a82-c4018ae567a9%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install jfrog@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, AI models and agents, Code, Dependencies and packages, Automation and workflows
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/jfrog/claude-plugin)
- **Listed:** April 2026
- **More info:** [Developer website](https://jfrog.com/)

Connect Claude Code to your JFrog Platform to simplify platform administration and bring DevSecOps context directly into agents' development process. This plugin makes it easy for agents to consume artifacts through Artifactory, where they are scanned, verified, and governed by your organization's security and compliance policies.

It also ensures that the MCP tools the agent uses are controlled through the JFrog AI Catalog, enforcing centralized allow and block policies across all agent activity. This gives you a single point of control over both the artifacts flowing through your pipelines and the tools your agent is allowed to use.

Key capabilities include vulnerability scanning, provenance verification, and curation checks on artifacts; governance of MCP tools and AI assets; visibility into build and artifact metadata; and project administration tasks such as repository creation and permission management. The plugin integrates JFrog Platform Skills and MCP tools with simple authentication, while providing reliable, native access to the entire JFrog Platform.

**How to use:** Once installed and authenticated, interact with Claude Code in natural language as usual. Relevant requests are routed through JFrog for action. Try prompts like:

- "Is it safe to upgrade to package-name version X.Y.Z?"
- "Show me curation audit events from the last 7 days"
- "Which build produced artifact-name in repo-name?"
- "Which MCP am I allowed to install?"
- "Provision a new project and create a local NPM repository for it."

You can also orchestrate multi-step workflows, such as:

- "Show me available repositories, download package-name from repo-name, and check it for vulnerabilities."

**Install in Claude Code:** `claude plugin install jfrog@claude-plugins-official`  
**Made by:** [JFrog](https://jfrog.com/)

## What’s included

### Connectors

- **Jfrog**: Sends data to another service

### Skills

- **jfrog**: Interact with the JFrog Platform via the JFrog CLI, JFrog MCP server and REST/GraphQL APIs. Use this skill when the user wants to manage Artifactory repositories, upload or download artifacts, manage…
- **jfrog-ai-catalog**: Discover, search, install, update, remove, and publish agent skills and plugins hosted in the JFrog AI Catalog (Artifactory) via the JFrog CLI (\`jf skills\`, \`jf agent plugins\`) and JFrog Agent Guard.
- **jfrog-init**: Set up and verify the JFrog plugin. Run on first install, to complete initial configuration, or to diagnose a broken setup.
- **jfrog-mcp-management**: Use to install, list, or remove MCP servers, and to discover which MCPs the user can install — including questions about available, approved, or allowed MCPs for a project. That governed catalog is th…
- **jfrog-package-curation**: Check/download a package (npm, Maven, PyPI, Go...) via JFrog — safe, allowed, curated? Or: package op fails/blocked (ETARGET, 403, blocked by curation policy, missing version, waiver) — root cause it.…
- **jfrog-reference-architecture**: Guides JFrog Platform topology, sizing (RPM, t-shirt templates), deployment, multi-site use cases, SaaS vs self-managed, HA, air-gapped, and disaster recovery using the official Reference Architecture…
- **jfrog-setup-package-managers**: Use this skill when the user asks to set up, configure, bind, or connect a package manager (npm, pip, uv, pipenv, maven, gradle, go, docker, helm, ...) to JFrog Artifactory via \`jf setup\` and \`.jfrog/…

### Hooks

- **FileChanged**
- **PreToolUse**: Runs before a tool call
- **SessionStart**: Runs when a session starts
- **UserPromptExpansion**
