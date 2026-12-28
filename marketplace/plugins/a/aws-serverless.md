---
title: "AWS Serverless"
source_url: https://claude.com/marketplace/plugins/aws-serverless
description: "Design, build, deploy, test, and debug serverless applications with AWS Serverless services."
updated: 2026-12-28
---

# AWS Serverless

Design, build, deploy, test, and debug serverless applications with AWS Serverless services.

[Add to Claude](https://claude.ai/plugins/id/ebd0ade1-165d-4dc6-95dc-624381cc99ec%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install aws-serverless@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code, Automation and workflows, Servers and cloud
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/awslabs/agent-plugins/tree/HEAD/plugins/aws-serverless)
- **Listed:** March 2026
- **More info:** [Developer website](https://github.com/awslabs/agent-plugins)

Build, deploy, test, and debug serverless applications on AWS directly from your editor. This plugin equips Claude with deep knowledge of AWS Lambda, API Gateway, EventBridge, and Step Functions, along with an MCP server that enables direct interaction with your AWS serverless resources. It supports project scaffolding with SAM CLI and CDK, event-driven architecture design, multi-environment deployments, and CI/CD pipeline setup.

The plugin includes three specialized skills. The core **AWS Lambda** skill covers full-lifecycle serverless development — from initializing projects and configuring event sources (DynamoDB, SQS, Kinesis, Kafka) to performance tuning, cold-start mitigation, and observability with CloudWatch and X-Ray. The **AWS Serverless Deployment** skill handles infrastructure-as-code generation, SAM template validation, container-based local testing, and production deployment workflows. The **AWS Lambda Durable Functions** skill enables building resilient, long-running multi-step applications with automatic state persistence, saga patterns, and human-in-the-loop callbacks.

Defaults to TypeScript and CDK, but supports Python, JavaScript, CloudFormation, and SAM — just ask. Requires AWS CLI credentials and SAM CLI to be installed.

**How to use:** The plugin's skills activate automatically based on context. Try prompts like "Create a new Lambda function triggered by an SQS queue", "Deploy my serverless app using SAM", "Set up an EventBridge rule to route events to my Lambda", "Build a durable function workflow with retry and checkpoint logic", or "Help me debug cold starts in my Lambda function".

## What’s included

### Connectors

- **AWS Serverless MCP**: Runs on your computer

### Skills

- **api-gateway**: Build, manage, and operate APIs with Amazon API Gateway (REST, HTTP, and WebSocket). Triggers on phrases like: API Gateway, REST API, HTTP API, WebSocket API, custom domain, Lambda authorizer, usage p…
- **aws-lambda**: Design, build, deploy, test, and debug serverless applications with AWS Lambda. Triggers on phrases like: Lambda function, event source, serverless application, API Gateway, EventBridge, Step Function…
- **aws-lambda-durable-functions**: Build resilient, long-running, multi-step applications with AWS Lambda durable functions with automatic state persistence, retry logic, and orchestration for long-running executions. Covers the critic…
- **aws-lambda-managed-instances**: Evaluate, configure, and migrate workloads to AWS Lambda Managed Instances (LMI). Triggers on: Lambda Managed Instances, LMI, capacity provider, multi-concurrency Lambda, dedicated instance Lambda, EC…
- **aws-lambda-microvms**: Build, run, debug, and operate applications on AWS Lambda MicroVMs — Firecracker-isolated, snapshot-resumable serverless compute environments that run inside a container with up to 8-hour lifetimes. T…
- **aws-serverless-deployment**: AWS SAM and AWS CDK deployment for serverless applications. Triggers on phrases like: use SAM, SAM template, SAM init, SAM deploy, CDK serverless, CDK Lambda construct, NodejsFunction, PythonFunction,…
- **aws-step-functions**: Build workflows with AWS Step Functions state machines using the JSONata query language. Covers Amazon States Language (ASL) structure, state types, variables, data transformation, error handling, AWS…

### Hooks

- **PostToolUse**: Runs after a tool call
