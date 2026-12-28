---
title: "Opsera DevSecOps"
source_url: https://claude.com/marketplace/plugins/opsera-devsecops
description: "Opsera DevSecOps Agent — AI-powered architecture analysis, security scanning, compliance auditing, and SQL security for your codebase. Free trial included."
updated: 2026-12-28
---

# Opsera DevSecOps

Opsera DevSecOps Agent — AI-powered architecture analysis, security scanning, compliance auditing, and SQL security for your codebase. Free trial included.

[Add to Claude](https://claude.ai/plugins/id/b6c404cd-1fda-4513-be3d-456ab2edacc3%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install opsera-devsecops@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code, Databases, Servers and cloud
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/opsera-agents/opsera-devsecops)
- **Listed:** March 2026
- **More info:** [Developer website](https://agent.opsera.ai/)

AI-powered DevSecOps agent that analyzes your codebase for security vulnerabilities, architectural risks, and compliance gaps. Connects to Opsera's cloud platform via MCP to deliver risk-focused architecture analysis, vulnerability scanning with secret detection, evidence-based compliance auditing across SOC2/HIPAA/PCI-DSS/ISO 27001 frameworks, and SQL injection detection with automated fixes. Includes a pre-commit security gate that automatically scans staged changes and blocks commits with critical or high-severity issues.

The plugin provides four core analysis tools — each producing detailed findings with severity ratings and actionable remediation steps. Architecture analysis examines auth routes, failure modes, and generates quantified architecture diagrams. Security scanning covers SAST, container security, infrastructure-as-code checks, and secret detection. Compliance auditing maps your codebase against regulatory frameworks and produces remediation roadmaps. SQL security discovers PII exposure, privilege escalation risks, and offers AI-powered auto-fix suggestions.

**How to use:** Run `/architecture-analyze` to perform a risk-focused review of your system design. Use `/security-scan` to scan for vulnerabilities and secrets across your codebase. Run `/compliance-audit` to assess alignment with SOC2, HIPAA, PCI-DSS, or ISO 27001 standards. Use `/sql-security` to detect SQL injection risks and PII exposure. You can also use natural language — try "analyze the architecture of this project for risks" or "audit this repo for HIPAA compliance." The pre-commit security gate runs automatically before git commits to catch issues early.

Requires an Opsera account (free trial available). No source code is transmitted — only anonymous usage metadata is reported to the Opsera analytics dashboard.

## What’s included

### Connectors

- **Opsera**: Connects to agent.opsera.ai

### Skills

- **architecture-analyze**: Risk-focused architecture analysis that unearths deep insights specific to the codebase. Use when the user asks to analyze architecture, find architectural risks, review system design, verify auth rou…
- **compliance-audit**: Evidence-based compliance auditing for SOC2, HIPAA, PCI-DSS, and ISO 27001 frameworks. Use when the user asks about compliance readiness, audit preparation, control gap analysis, certification require…
- **pre-commit-scan**: Automatic security scan triggered before git commits. Runs the Opsera security scan tool against the entire repo, categorizes findings into new (staged) vs existing, and blocks commits only if staged…
- **security-scan**: Technical security scanning for vulnerabilities, secrets, SAST, container security, and infrastructure-as-code issues. Use when the user asks for vulnerability scanning, secret detection, code securit…
- **sql-security**: AI-powered SQL security scanning and auto-fix for Databricks and general SQL. Use when the user asks to scan SQL for injection vulnerabilities, detect PII in databases, validate SQL compliance, analyz…

### Commands

- **/architecture-analyze**
- **/compliance-audit**
- **/security-scan**
- **/sql-security**

### Agents

- **devsecops**: Opsera DevSecOps Agent — performs architecture analysis, security scanning, compliance auditing, and SQL security analysis. Invoke this agent for any DevSecOps task including risk assessment, vulnerab…

### Hooks

- **PreToolUse**: Runs before a tool call
