---
title: "MLflow Skills"
source_url: https://claude.com/marketplace/plugins/mlflow
description: "Skills for tracing, evaluating, and improving AI agents with MLflow. Supports the full agent improvement loop: instrument → trace → evaluate → iterate → validate."
updated: 2026-12-28
---

# MLflow Skills

Skills for tracing, evaluating, and improving AI agents with MLflow. Supports the full agent improvement loop: instrument → trace → evaluate → iterate → validate.

[Add to Claude](https://claude.ai/plugins/id/0252bf1b-9f6a-4605-a5ea-e16a49554a96%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install mlflow@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, AI models and agents, Code, Logs and errors
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/mlflow/skills)
- **Listed:** July 2026
- **More info:** [Developer website](https://github.com/mlflow/skills)

Instrument, trace, evaluate, and improve AI agents directly from Claude Code using MLflow's open-source observability and evaluation platform. This plugin provides 11 specialized skills that cover the full agent improvement loop — from adding tracing to your code, through systematic evaluation, to targeted issue fixing with regression tests.

Key capabilities include automatic tracing instrumentation for Python and TypeScript across popular frameworks (LangGraph, LangChain, OpenAI, CrewAI, and more), trace analysis and debugging to root-cause agent failures, structured agent evaluation with custom and built-in scorers, and a disciplined fix workflow that writes regression tests before making changes. An intelligent dispatcher skill automatically routes your MLflow requests to the right specialist.

**How to use:** Ask Claude to work with MLflow naturally — the plugin routes requests to the appropriate skill. Try prompts like: `"instrument my agent with MLflow tracing"`, `"evaluate my agent's response quality"`, `"analyze this trace — why did it fail?"`, `"fix this agent issue"`, or `"set up MLflow for my project"`. You can also use `"search MLflow docs for [topic]"` to query the official documentation, or `"query my MLflow metrics"` to fetch aggregated performance data. Requires MLflow 3.8+.

## What’s included

### Skills

- **mlflow-agent**: Master dispatcher for all MLflow workflows. Use this skill when the user wants to do anything with MLflow — tracing, evaluating, debugging, or improving an agent. Routes to the right MLflow sub-skill…
- **mlflow-agent-improvement**: Find and fix AI agent quality or performance issues, or change agent behavior, using MLflow traces and regression tests. Use for wrong answers, missing tool calls, new business rules, or context and t…
- **mlflow-docs**: Searches and retrieves MLflow documentation from the official docs site. Use when the user asks about MLflow features, APIs, integrations (LangGraph, LangChain, OpenAI, etc.), tracing, tracking, or re…
- **mlflow-evaluation**: Design MLflow scorers and run GenAI evaluation on an agent, dataset, precomputed outputs, or traces. Use for quality criteria, judges, MemAlign, datasets, evaluation runs, and results analysis.
- **mlflow-onboarding**: Onboards users to MLflow by determining their use case (GenAI agents/apps or traditional ML/deep learning) and guiding them through relevant quickstart tutorials and initial integration. If an experim…
- **mlflow-sagemaker**: Connect to SageMaker Managed MLflow (mlflow-app or mlflow-tracking-server ARN) as an MLflow backend, then hand off to the other MLflow skills. Triggers on a SageMaker MLflow ARN (arn:aws:sagemaker:...…
- **mlflow-trace-analysis**: Analyze MLflow traces, agent failures, and multi-turn chat sessions. Explain errors, unexpected output, quality issues, latency, or cross-turn propagation without editing application code.
- **mlflow-trace-instrumentation**: Add or repair MLflow tracing in Python or TypeScript applications, including tracing required for evaluation. Covers framework autologging, custom spans, backend setup, and persisted trace verificatio…
- **mlflow-trace-metrics**: Query aggregate MLflow trace, span and assessment metrics for latency, tokens, counts and quality trends. Use for operational summaries rather than individual-trace diagnosis.
- **mlflow-trace-retrieval**: Retrieve MLflow traces by ID or search by run, session, user, status, time, tags, feedback, or span fields. Use for trace lookup and filtering; retrieval alone does not require diagnosis.

### Hooks

- **UserPromptSubmit**: Runs when a prompt is submitted
