---
title: "AWS Agents for DevSecOps"
source_url: https://claude.com/marketplace/plugins/aws-agents-for-devsecops
description: "Investigate incidents, review code and execute UAT for release readiness, scan code for vulnerabilities, and run penetration tests with AWS Ops Agent and AWS Security Agent."
updated: 2026-12-28
---

# AWS Agents for DevSecOps

Investigate incidents, review code and execute UAT for release readiness, scan code for vulnerabilities, and run penetration tests with AWS Ops Agent and AWS Security Agent.

[Add to Claude](https://claude.ai/plugins/id/297790a7-dbf0-4763-980f-137e9a173560%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install aws-agents-for-devsecops@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code, Logs and errors, Pull requests, Servers and cloud
- **Source:** [GitHub](https://github.com/aws/agent-toolkit-for-aws/tree/HEAD/plugins/aws-agents-for-devsecops)
- **Listed:** June 2026
- **More info:** [Developer website](https://docs.aws.amazon.com/devopsagent/latest/userguide/)

Bring your AWS Ops Agent and AWS Security Agent capabilities into Claude Code. Investigate production incidents by querying logs, metrics, and traces across your connected observability tools. Scan source code for vulnerabilities, run penetration tests against live endpoints, and apply auto-generated fixes — all through conversational prompts without leaving your editor.

Two agents power the experience: AWS Ops Agent for release readiness review of code changes, automated release testing of web and API based applications, and operational incident response, topology exploration, and telemetry queries across Grafana, Datadog, Splunk, New Relic, and CloudWatch; and AWS Security Agent for automated code security scanning, penetration testing, and vulnerability remediation. The plugin connects to your existing Agent Spaces and respects all configured IAM policies, tool allowlists, and integration settings.

**How to use:** After installing, configure your AWS credentials. Then use natural-language prompts such as:

- "Investigate why my service is returning 500 errors"
- "Scan this directory for security vulnerabilities"
- "Run a pentest against my staging endpoint"
- "What's alarming in my Grafana dashboards?"

## What’s included

### Connectors

- **AWS Ops Agent**: Connects to connect.aidevops.us-east-1.api.aws

### Skills

- **analyzing-release-readiness**: Trigger a pre-merge code change risk analysis on a GitHub PR, GitLab MR, or local branch. Use when the user wants to analyze code changes for risk, correctness, and potential rollback issues before me…
- **chatting-with-aws-ops-agent**: Have a fast, conversational analysis with the AWS Ops Agent. Use for cost optimization, architecture review, topology mapping, knowledge / runbook discovery, security audits, dependency questions, and…
- **coordinating-multi-space-ops-agent**: Coordinate the AWS Ops Agent across multiple AgentSpaces from one Claude Code session — route questions to the right space (prod vs staging vs knowledge), query several spaces in parallel and synthesi…
- **diff-scanning-with-aws-security-agent**: Run a fast AWS Security Agent diff scan on only the changed code since a git ref. Use when the user asks to scan changes, run a diff scan, check what changed for security issues, scan before committin…
- **investigating-incidents-with-aws-ops-agent**: Run a deep root-cause investigation on the AWS Ops Agent. Use when the user describes an incident, alarm, outage, or unexplained behavior — keywords like "5xx", "503", "OOM", "latency spike", "deploym…
- **pentesting-with-aws-security-agent**: Run an AWS Security Agent penetration test against a live web application — registers and verifies the target domain, exercises the supplied endpoints with the managed Security Agent service, and retu…
- **remediating-with-aws-security-agent**: Pull AWS Security Agent findings (penetration tests and code reviews) and drive remediation. Use this whenever the user mentions Security Agent, security findings, pentest or penetration test results,…
- **running-release-tests**: Run automated release testing (UI or API) via the AWS Ops Agent using a pre-configured test profile. Use when the user wants to validate multi-step workflows, verify features, check for regressions, o…
- **scanning-with-aws-security-agent**: Run an AWS Security Agent scan on the workspace — uploads the source to AWS, scans it with the managed Security Agent service, and returns ranked, verified findings with code locations and remediation…
- **setup**: Set up the AWS Ops Agent and AWS Security Agent connections. Use when the user says "set up", "configure", "connect", or when MCP tools are missing.
- **setup-ops-agent**: Setup and diagnostics for the AWS Ops Agent MCP connection. Triggers when aws-ops-agent is missing from .mcp.json, when the connection is broken, or when the user says "set up ops agent" / "set up dev…
- **setup-security-agent**: Configure AWS Security Agent for the current workspace — provision or reuse an agent space, IAM service role, and S3 bucket. Use when the user asks to "set up security agent", "configure security scan…
- **threat-modeling-with-aws-security-agent**: Run an AWS Security Agent threat model review on spec/design documents. Use when the user asks to review a spec for security, run a threat model, check if a design introduces security risks, review re…

### Commands

- **/chat**: Open a chat session with the AWS Ops Agent and ask a question
- **/cost**: Ask the AWS Ops Agent for cost optimization opportunities, scoped to your local IaC
- **/investigate**: Start a deep root-cause investigation on the AWS Ops Agent and stream progress
- **/release-readiness**: Trigger a pre-merge code change risk analysis on a GitHub PR, GitLab MR, or local branch
- **/release-testing**: Run automated UAT tests (UI or API) using a test profile on the AWS Ops Agent
- **/setup**: Set up both AWS Ops Agent and AWS Security Agent connections
- **/setup-ops-agent**: Set up the AWS Ops Agent MCP connection
- **/setup-security-agent**: Set up the AWS Security Agent workspace
- **/spaces**: List configured AgentSpaces and summarize each one's accounts and capabilities
