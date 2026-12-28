---
title: "AWS Startups Solution Architecture"
source_url: https://claude.com/marketplace/plugins/aws-startups-solution-architecture
description: "Technical AWS solutions for the problems startups get stuck on, from the AWS Startups Solution Architecture team. Multi-tenant SaaS isolation enforced in IAM rather than application code, and running a judgment agent such as an LLM reviewer inside a CI path. Startup here means the technical constraints are startup constraints: no dedicated platform or security team, a cost ceiling that is…"
updated: 2026-12-28
---

# AWS Startups Solution Architecture

Technical AWS solutions for the problems startups get stuck on, from the AWS Startups Solution Architecture team. Multi-tenant SaaS isolation enforced in IAM rather than application code, and running a judgment agent such as an LLM reviewer inside a CI path. Startup here means the technical constraints are startup constraints: no dedicated platform or security team, a cost ceiling that is someone's runway, and a deadline that is a funding milestone. Draws all general-purpose AWS service depth

[Add to Claude](https://claude.ai/plugins/id/f014d1d3-e186-416e-be5f-e79619e2b8b6%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Engineering, AI models and agents, Code, Logs and errors, Automation and workflows, Servers and cloud
- **Source:** [GitHub](https://github.com/awslabs/startups/tree/HEAD/solution-architecture/plugins/aws-startups-solution-architecture)
- **Listed:** June 2026

## What’s included

### Skills

- **agentcore-patterns**: This skill should be used when an automated agent's output is published under its own identity and carries weight in someone else's work, such as a reviewer whose verdict lands on a pull request, and…
- **cost-regression-check**: This skill should be used when a company that pays its AWS bill from a fixed monthly ceiling, often funded by credits, asks what a pull request or other infrastructure-as-code change (Terraform, AWS C…
- **hcls-stack-check**: Reads an AWS account's resource inventory (a live AWS Resource Explorer pull, or a local export) and reports two facts per resource: whether its service is on AWS's published HIPAA Eligible Services R…
- **multi-tenant-isolation**: This skill should be used when designing or fixing tenant isolation for a multi-tenant SaaS on AWS, where a team with no dedicated security engineer must make a cross-tenant leak structurally impossib…
- **self-hosted-llm-batch-inference**: This skill should be used when a startup without a dedicated ML platform team needs recurring, latency-tolerant offline inference for a self-hosted 1B to 8B generative language model on AWS while mini…
- **self-hosted-llm-serving**: This skill should be used when a startup that pays every GPU replica from a fixed cost ceiling and cannot commit to capacity for years decides whether to serve an open-weight or fine-tuned LLM online…
