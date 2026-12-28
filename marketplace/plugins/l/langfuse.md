---
title: "Langfuse"
source_url: https://claude.com/marketplace/plugins/langfuse
description: "Skills for working with Langfuse, the open-source LLM engineering platform for tracing, prompt management, and evaluation."
updated: 2026-12-28
---

# Langfuse

Skills for working with Langfuse, the open-source LLM engineering platform for tracing, prompt management, and evaluation.

[Add to Claude](https://claude.ai/plugins/id/40085fd8-6af3-408d-af10-3cb793ea5c15%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install langfuse@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, AI models and agents, Logs and errors, Reference docs
- **Source:** [GitHub](https://github.com/langfuse/skills)
- **Listed:** May 2026
- **More info:** [Developer website](https://langfuse.com/)

Integrate with **Langfuse**, the open-source LLM engineering platform, directly from Claude Code. This plugin gives you skills for setting up tracing and observability in your LLM applications, migrating hardcoded prompts into Langfuse's managed prompt system, querying traces and datasets via the Langfuse CLI, configuring CI/CD experiment gates for automated regression checks, and looking up Langfuse documentation, SDK usage, and integration guides.

Key capabilities include a guided instrumentation workflow that assesses your current setup and adds proper span hierarchy, token tracking, and PII masking; a prompt migration skill that inventories your codebase's prompts and moves them to Langfuse with versioning and labeling; error analysis and LLM judge calibration references; and CI/CD gating via the `langfuse/experiment-action` GitHub Action for automated quality checks on pull requests.

**How to use:** Ask Claude to help with Langfuse tasks naturally — for example, `"Set up Langfuse tracing in my project"`, `"Migrate my hardcoded prompts to Langfuse"`, `"Query my recent traces using the Langfuse CLI"`, `"Add a Langfuse experiment gate to my CI pipeline"`, or `"How do I capture user feedback with Langfuse?"`. The plugin automatically fetches the latest Langfuse docs and uses the `langfuse-cli` to interact with your Langfuse instance.

## What’s included

### Skills

- **langfuse**: Interact with Langfuse and access its documentation: tracing, monitoring, creating datasets, running experiments, and evaluating AI applications. Use when needing to (1) query or modify Langfuse data,…
- **migrate-to-langfuse**: Migrate to Langfuse from another LLM observability/evals platform (LangSmith, Arize AX, Phoenix, Braintrust, Helicone, Promptfoo, ...). A one-off vendor switch: live tracing cutover plus transfer of h…
