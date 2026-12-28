---
title: "Deploy on AWS"
source_url: https://claude.com/marketplace/plugins/deploy-on-aws
description: "Deploy applications to AWS with architecture recommendations, cost estimates, and IaC deployment. Generate validated AWS architecture diagrams as draw.io XML."
updated: 2026-12-28
---

# Deploy on AWS

Deploy applications to AWS with architecture recommendations, cost estimates, and IaC deployment. Generate validated AWS architecture diagrams as draw.io XML.

[Add to Claude](https://claude.ai/plugins/id/11178764-b7f3-4024-8114-258c48c03def%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install deploy-on-aws@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code, Designs and media, Servers and cloud
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/awslabs/agent-plugins/tree/HEAD/plugins/deploy-on-aws)
- **Listed:** March 2026
- **More info:** [Developer website](https://github.com/awslabs/agent-plugins)

Deploy applications to AWS through a guided five-stage workflow: analyze your codebase, receive service recommendations, get monthly cost estimates, generate Infrastructure as Code (CDK/CloudFormation), and execute deployments — all without leaving your editor. The plugin defaults to dev-sized configurations and makes straightforward decisions automatically, only prompting you when choices are genuinely ambiguous.

Three MCP servers power the experience: **awsknowledge** for architecture validation and AWS documentation, **awspricing** for real-time cost calculations, and **awsiac** for infrastructure-as-code best practices. Security defaults are applied during code generation, and a security check runs before every deployment.

**How to use:** Trigger the deploy skill with natural language prompts such as `deploy to AWS`, `host on AWS`, `estimate AWS cost`, or `generate infrastructure`. For production workloads, specify "production-ready" to get multi-AZ, redundant configurations instead of the default minimal setup. Requires AWS CLI with configured credentials.

## What’s included

### Connectors

- **Awsiac**: Runs on your computer
- **Awsknowledge**: Connects to knowledge-mcp.global.api.aws
- **Awspricing**: Runs on your computer

### Skills

- **aws-architecture-diagram**: Generate validated AWS architecture diagrams as draw.io XML using official AWS4 icon libraries. Use this skill whenever the user wants to create, generate, or design AWS architecture diagrams, cloud i…
- **deploy**: Deploy applications to AWS. Triggers on phrases like: deploy to AWS, host on AWS, run this on AWS, AWS architecture, estimate AWS cost, generate infrastructure. Analyzes any codebase and deploys to op…
- **elastic-beanstalk**: Deploy to AWS Elastic Beanstalk, in either Beanstalk Standard mode (EC2) or Beanstalk Cluster mode (managed EKS). Triggers on: elastic beanstalk, EB, beanstalk standard, beanstalk cluster, managed EC2…

### Hooks

- **PostToolUse**: Runs after a tool call
