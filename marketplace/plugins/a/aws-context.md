---
title: "AWS Context"
source_url: https://claude.com/marketplace/plugins/aws-context
description: "Ground coding agents in your organization's knowledge with AWS Context: retrieve from your agent context graph, correct or extend it, and record sessions."
updated: 2026-12-28
---

# AWS Context

Ground coding agents in your organization's knowledge with AWS Context: retrieve from your agent context graph, correct or extend it, and record sessions.

[Add to Claude](https://claude.ai/plugins/id/434146a0-00b7-4b98-a754-dd29d073b8d5%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** Amazon Web Services
- **Categories:** Engineering, AI models and agents, Databases, Reference docs
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/aws/agent-toolkit-for-aws/tree/HEAD/plugins/aws-context)
- **Listed:** November 2026
- **More info:** [Developer website](https://aws.amazon.com/products/developer-tools/agent-toolkit-for-aws/)

## What’s included

### Connectors

- **AWS Context**: Connects to context-mcp.us-east-1.api.aws

### Skills

- **aws-context**: Uses AWS Context, a graph of the user's own data and documents (tables, columns, dashboards, documents, owners, business terms and how they connect), to answer questions about their organization, corr…

### Commands

- **/context-hooks**: Show or change the AWS Context hooks (prompt steering and session traces)
- **/context-login**: Sign this agent in to AWS Context, or check that it is signed in
- **/setup**: Connect this agent to AWS Context

### Hooks

- **SessionEnd**: Runs when a session ends
- **UserPromptSubmit**: Runs when a prompt is submitted
