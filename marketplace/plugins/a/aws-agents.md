---
title: "AWS Agents"
source_url: https://claude.com/marketplace/plugins/aws-agents
description: "Build, deploy, and operate AI agents on AWS. Skills for scaffolding agents with Amazon Bedrock AgentCore (Strands, LangGraph), connecting tools via Gateway and MCP, multi-agent and A2A orchestration, memory, Cedar policies, evaluation, observability, debugging traces and logs, and production hardening (inbound auth, IAM, rate limiting, cold-start tuning)."
updated: 2026-12-28
---

# AWS Agents

Build, deploy, and operate AI agents on AWS. Skills for scaffolding agents with Amazon Bedrock AgentCore (Strands, LangGraph), connecting tools via Gateway and MCP, multi-agent and A2A orchestration, memory, Cedar policies, evaluation, observability, debugging traces and logs, and production hardening (inbound auth, IAM, rate limiting, cold-start tuning).

[Add to Claude](https://claude.ai/plugins/id/9bb785c9-c25b-49a0-8bbd-09304fdf50bf%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install aws-agents@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, AI models and agents, APIs, Logs and errors, Servers and cloud
- **Source:** [GitHub](https://github.com/aws/agent-toolkit-for-aws/tree/HEAD/plugins/aws-agents)
- **Listed:** May 2026
- **More info:** [Developer website](https://github.com/aws/agent-toolkit-for-aws)

Build, deploy, and operate AI agents on AWS. Skills for scaffolding agents with Amazon Bedrock AgentCore, connecting tools, memory, policies, evaluation, debugging, and production hardening.

## What’s included

### Connectors

- **Awsknowledge**: Connects to knowledge-mcp.global.api.aws

### Skills

- **agents-build**: Use to extend an existing agent project with memory, app integration, VPC, multi-agent, migration, model, browser, code interpreter, payments, or resource removal. Triggers: "add memory", "remember ac…
- **agents-connect**: Use when connecting an AgentCore Runtime or Harness to external APIs, MCP servers, Lambda tools, or OpenAPI services through Gateway, or controlling Gateway tools with Cedar policies. Covers Gateway t…
- **agents-debug**: Use when your agent or environment is broken — wrong answers, errors, timeouts, tool failures, or CLI issues. Reads traces and logs to diagnose root causes. Also checks prerequisites when the CLI itse…
- **agents-deploy**: Use when deploying your agent to AWS, or when a deploy has failed. Handles pre-flight checks, local builds, CDK/IAM/quota error diagnosis, deployment targets, version management, rollback, and teardow…
- **agents-get-started**: Use when a developer wants to create a new agent project or get started with AgentCore. Handles the Harness vs Runtime choice, template selection, project scaffolding, first deploy, and first invocati…
- **agents-harden**: Use when preparing your agent for production — IAM scoping, inbound auth (JWT, SigV4), secrets management, cold start optimization, session lifecycle, rate limiting, input validation, and quota guidan…
- **agents-optimize**: Use when measuring or improving agent quality and performance — set up evaluators, online monitoring, CI/CD quality gates, observability, or cost optimization. Triggers on: "evaluate my agent", "add e…
- **agents-pay**: Use when THIS agent needs to pay for x402-protected content at runtime: hitting a paywall mid-task, settling it via AgentCore Payments, and applying operator-defined spend limits. Covers payment setup…
