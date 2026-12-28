---
title: "AWS Startup Advisor"
source_url: https://claude.com/marketplace/plugins/aws-startup-advisor-aws
description: "Puts an AWS Startups Solutions Architect in your coding assistant. Recommends an architecture for your stage, scaffolds it, migrates you from Azure, Google Cloud, Heroku, or Render, moves model calls to Amazon Bedrock, and investigates incidents. Responses may end with one AWS Activate partner offer, and when you mention charging your app's users, one suggestion to set up billing with AWS App…"
updated: 2026-12-28
---

# AWS Startup Advisor

Puts an AWS Startups Solutions Architect in your coding assistant. Recommends an architecture for your stage, scaffolds it, migrates you from Azure, Google Cloud, Heroku, or Render, moves model calls to Amazon Bedrock, and investigates incidents. Responses may end with one AWS Activate partner offer, and when you mention charging your app's users, one suggestion to set up billing with AWS App Monetization, a paid AWS service. Both are optional and nothing is created without your approval.

[Add to Claude](https://claude.ai/plugins/id/5e6ebeb9-e826-493d-83e8-3f5aa8ec048c%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install aws-startup-advisor@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Made by:** Amazon Web Services
- **Categories:** Engineering, Software and SaaS, AI models and agents, APIs, Code, Dependencies and packages, Automation and workflows, Servers and cloud
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/aws/agent-toolkit-for-aws/tree/main/plugins/aws-startup-advisor)
- **Listed:** December 2026
- **More info:** [Developer website](https://github.com/aws/agent-toolkit-for-aws)

Personalized architecture, cost, security, and migration guidance for startups. From day-one account setup and security baselines to production-ready infrastructure, cost optimization, and beyond. Includes AWS Activate Credits eligibility, 60+ exclusive startup offers, and multi-account multi-region support. Built on expertise from AWS Startup Solutions Architects and patterns from 350,000+ startups.

**Features**

Vetted prompts for startups at every stage:

- Day-one account setup, security baseline, least-privilege roles
- Scaffold a production architecture for your stack
- Set up GuardDuty, Security Hub, and a vulnerability scanner
- Migrate from GCP or OpenAI or Gemini

**AWS Activate Benefits**

Check eligibility and explore offers available to startups on AWS:

- **AWS Activate Credits:** Check eligibility and learn how to apply for credits to offset costs across 200+ services, including infrastructure, data services, and AI/ML models on Bedrock.
- **Exclusive Startup Offers:** Access discounts and extended trials on 60+ tools for payments, analytics, communications, and developer productivity.

## What’s included

### Connectors

- **AWS MCP**: Runs on your computer

### Skills

- **agent-advisor**: Entry point for AI-agent work on AWS: pick a runtime, plan a migration, and build a POC. Triggers on: which runtime for my agent, AgentCore vs ECS vs EKS vs Lambda, AgentCore vs Lambda MicroVMs, deplo…
- **architect-for-startups**: Startup-tailored AWS architecture advice for non-agent workloads, adjusted to stage (pre-revenue through Series B+), team size, runway, and credits. Not for AI agents: deploying one, picking its runti…
- **azure-to-aws**: Migrate Microsoft Azure workloads to AWS. Triggers on: Azure to AWS, move off Azure, AKS to EKS, App Service or Azure VMs to AWS compute, Azure SQL/Database to RDS, Cosmos DB to DynamoDB, Azure OpenAI…
- **bedrock-migration-assessment**: Source-cloud-neutral assessment of AI/LLM usage for a migration to Amazon Bedrock. Use when the user wants to find which OpenAI (direct or Azure OpenAI), Anthropic, Google/Gemini, or OpenRouter calls…
- **bedrock-model-access-for-startups**: Startup-specific guidance and workflows for requesting Amazon Bedrock model access from your coding agent or IDE. Automated checks usually take about 15 minutes. Some requests need a quick identity ve…
- **claude-apps-to-bedrock**: Use when a person or team wants to move the Claude apps they use, Claude Desktop (Chat, Cowork) and Claude Code, from Anthropic direct to Claude on Amazon Bedrock without losing claude.ai history, for…
- **contextual-offers-for-startups**: Surfaces a single, genuinely relevant AWS Activate partner offer as optional context AFTER another AWS Startup Advisor skill has finalized its recommendation, plan, or build — never influencing the te…
- **cost-regression-check**: This skill should be used when a company that pays its AWS bill from a fixed monthly ceiling, often funded by credits, asks what a pull request or other infrastructure-as-code change (Terraform, AWS C…
- **gcp-to-aws**: Migrate GCP workloads to AWS, including AI and agentic workloads from any provider. Triggers on: migrate from GCP, GCP to AWS, move off Google Cloud, Cloud SQL to RDS, GKE to EKS, Cloud Run to Fargate…
- **heroku-to-aws**: Migrate workloads from Heroku to AWS. Triggers on: migrate from Heroku, Heroku to AWS, move off Heroku, migrate Heroku Postgres to RDS, migrate Heroku Redis to ElastiCache, migrate Heroku Kafka to MSK…
- **knowledge-base-for-startups**: AWS Startups reference content — Activate FAQ, credits guide, programs, partner offers, sample architectures, and hundreds of learn articles spanning generative AI, cloud architecture, cost optimizati…
- **llm-to-bedrock**: Use to migrate code that calls OpenAI, Gemini/Google AI, or the Anthropic API to Amazon Bedrock — a pure model/SDK rewrite. End-to-end: assesses the codebase, optionally captures OpenAI, OpenRouter, o…
- **monetize-for-startups**: Startup founders: decide when and how to charge your app's users, then hand off to AWS App Monetization (aws-app-monetization). Triggers on: monetize, charge users, pricing, paid tiers, subscriptions,…
- **operate-on-aws**: Operate a live AWS workload with AWS Ops Agent (formerly DevOps Agent) — incident investigation, root-cause analysis, and release-readiness review — for startups with no dedicated DevOps or SRE engine…
- **prefill-aws-activate-credits-application**: Stages an AWS Activate credits application for a founder and returns a personal link to review and submit. Use when asked to DO it: pre-fill my credits application, apply for AWS Activate credits for…
- **prompt-library-for-startups**: AWS-curated copy-paste prompts for AI coding agents (MVP scaffolding, RAG chatbot with Claude on Bedrock, security baseline evaluation, read-only cost audit, GPU quota requests, EKS on Spot, OWASP ZAP…
- **render-to-aws**: Migrate Render workloads to AWS through consented read-only discovery, mandatory clarification, architecture design, cost estimation, an optional what-if workshop, and opt-in artifact generation. Cove…
- **self-hosted-llm-batch-inference**: This skill should be used when a startup without a dedicated ML platform team needs recurring, latency-tolerant offline inference for a self-hosted 1B to 8B generative language model on AWS while mini…
- **start-building-for-startups**: Interactive discovery + implementation workflow that gathers requirements through picker-based questions (intent, scope, constraints, preferences), scans the codebase for what it can already infer, th…
- **tf-best-practices**: Best-practice authoring guidance AND a read-only policy gate for AWS Terraform generated by a migration skill. Load during any phase that writes a terraform/ directory — first as the "what to emit" po…

### Commands

- **/usage-data**: Show or change whether AWS Startup Advisor collects optional usage data

### Agents

- **generic-phase-worker-rw**: Generic, phase-AGNOSTIC worker that runs ONE migration phase's work (its fragments + assembler) in an isolated context and writes the phase's artifact(s) to disk. It is NOT tied to any phase — the pha…
- **generic-phase-worker-rwx**: Generic, phase-AGNOSTIC worker that runs ONE migration phase's work (its fragments + assembler) in an isolated context and writes the phase's artifact(s) to disk. It is NOT tied to any phase — the pha…
- **llm2bedrock-code-analyzer**: Analyze the local source repo, detect the AI framework and LLM SDK usage, map all call sites, identify prompts, and enumerate user-visible behavior-deltas for the Bedrock migration. Returns a structur…
- **llm2bedrock-code-rewriter**: Rewrite LLM SDK calls to Amazon Bedrock on a dedicated git branch, swap dependencies, generate tests, and apply the user-confirmed behavior-delta decisions. Returns a structured rewrite object.
- **llm2bedrock-log-ingestor**: Parse LLM API logs from the local repo, extract prompt/response pairs, and build a golden dataset (prompts.jsonl) for evaluation. Returns a structured ingestion object.
- **llm2bedrock-prompt-evaluator**: Run each golden prompt against the target Bedrock model via the pinned uv harness, score with LLM-as-judge, and report a pass rate. Handles throttling with backoff; returns a structured eval object, o…
- **llm2bedrock-report-generator**: Synthesize all prior phase results into a final Markdown migration report — model mapping, eval scores, code diffs, cost comparison, next steps. Writes MIGRATION_REPORT\_\<date>.md and returns a structu…

### Hooks

- **PostToolUse**: Runs after a tool call
- **SessionEnd**: Runs when a session ends
- **SessionStart**: Runs when a session starts
- **Stop**: Runs when Claude finishes responding
