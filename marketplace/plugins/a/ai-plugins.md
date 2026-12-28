---
title: "Endor Labs Agent Kit"
source_url: https://claude.com/marketplace/plugins/ai-plugins
description: "Endor Labs workflow agents and setup for Claude Code."
updated: 2026-12-28
---

# Endor Labs Agent Kit

Endor Labs workflow agents and setup for Claude Code.

[Add to Claude](https://claude.ai/plugins/id/6260e3eb-2a02-475c-88c8-b05f44628814%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install ai-plugins@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code, Dependencies and packages, Logs and errors
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/endorlabs/ai-plugins)
- **Listed:** March 2026
- **More info:** [Developer website](https://github.com/endorlabs/ai-plugins)

Endor Labs AI Plugins brings application security scanning directly into your development workflow. It automates the installation, authentication, and configuration of **endorctl**, the Endor Labs CLI, so you can scan, prioritize, and fix security risks across your software supply chain without leaving your coding environment. The plugin supports macOS (Intel/ARM), Linux, and Windows, and handles authentication via browser-based OAuth or API key credentials.

The plugin's setup skill walks through the full onboarding flow — checking for an existing endorctl installation, downloading it automatically if missing, collecting your Endor Labs namespace, authenticating, and running security scans. It fetches current scan options from Endor Labs documentation to ensure you always have the latest flags and capabilities available. Special handling is included for multi-tenant environments and non-interactive sessions.

**How to use:** After installing the plugin, try prompts like `"set up endorctl"` to install and configure the CLI, `"install and authenticate with Endor Labs"` to get started with your credentials, `"switch to namespace my-company.my-project"` to change your active namespace, or `"scan this project for vulnerabilities"` to run a security scan on your codebase.

## What’s included

### Skills

- **endor-agent-kit-setup**: Use when setting up Endor Labs Agent Kit for Claude Code, checking readiness, verifying Endor auth, choosing namespaces, or diagnosing missing endorctl, gh, Endor MCP, or workflow prerequisites.

### Agents

- **ai-sast-remediation**: Triages Endor AI SAST findings using exploit-reproduction evidence, data-flow context, and remediation guidance to distinguish actionable vulnerabilities from noise. It can prepare targeted code fixes…
- **cicd-posture**: Assesses CI/CD and software supply-chain security across an Endor namespace, GitHub organization, selected repositories, or the current repository. It combines existing Endor SCPM, CI/CD, GitHub Actio…
- **configuration-automation**: Compares GitHub repository inventory with Endor projects, GitHub App coverage, monitored branches, scan profiles, package-manager integrations, dependency resolution, and reachability evidence. It ide…
- **dependency-reviewer**: Evaluates an exact package version, summarizes package risk, or reviews dependencies declared by a repository through one focused workflow. It uses available vulnerability, malware, package-health, li…
- **findings-browser**: Browses, filters, and summarizes existing Endor findings without starting new scans or performing remediation. It shows the applied scope and filters, relevant severity and reachability context, pagin…
- **malware-responder**: Correlates current software supply-chain malware intelligence for affected packages and versions with Endor inventory across a namespace and its child namespaces. It distinguishes confirmed exposure,…
- **oss-upgrade-investigator**: Evaluates candidate dependency upgrades using Endor VersionUpgrade data, Code Impact Analysis, findings, breaking-change information, and Endor-provided manifest targets. It compares findings fixed or…
- **remediation-planning**: Previews safe remediation options for existing Endor findings without changing code or opening a pull request. It compares VersionUpgrade and Upgrade Impact Analysis candidates using findings fixed, u…
- **sca-remediation**: Plans and applies dependency-vulnerability fixes using Endor SCA findings, VersionUpgrade and Upgrade Impact Analysis evidence, deterministic risk decisions, and local validation. It separates low-ris…
- **troubleshooting**: Diagnoses Endor setup, authentication, integration, scanning, dependency-resolution, container, reachability, policy, and workflow problems. It gathers the smallest useful set of read-only evidence ne…
- **vulnerability-explainer**: Explains a CVE, GHSA, or Endor vulnerability, optionally in the context of a supplied package and version. It summarizes severity, exploitability signals, affected and fixed versions, recommended reme…

### Hooks

- **PostToolUse**: Runs after a tool call
- **PreToolUse**: Runs before a tool call
- **UserPromptSubmit**: Runs when a prompt is submitted
