---
title: "Agentforce ADLC"
source_url: https://claude.com/marketplace/plugins/agentforce-adlc
description: "Agentforce Agent Development Life Cycle — author, discover, scaffold, deploy, test, secure, and optimize .agent files"
updated: 2026-12-28
---

# Agentforce ADLC

Agentforce Agent Development Life Cycle — author, discover, scaffold, deploy, test, secure, and optimize .agent files

[Add to Claude](https://claude.ai/plugins/id/503cc8bb-2274-4c09-93c2-76f25f5c0f9b%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install agentforce-adlc@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Software and SaaS, AI models and agents, Code, Logs and errors
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/forcedotcom/sf-skills/tree/HEAD/plugins/builder/agentforce-adlc)
- **Listed:** October 2026

Agentforce Agent Development Life Cycle — author, discover, scaffold, deploy, test, and optimize .agent files

## What’s included

### Skills

- **agentforce-architecture-analyze**: Declared architecture snapshot for one Agentforce agent: planner, topics, actions, flows, Apex, prompt templates, and NGA plugins. Renders a human-readable architecture document and Mermaid invocation…
- **agentforce-bot-upgrade**: Use this skill to Upgrade Einstein Bots into Agentforce agents end-to-end in a single pass, orchestrating per-bot Agent Spec generation, planner reconciliation across bots, agentforce-generate authori…
- **agentforce-d360-analyze**: Data Cloud 360° view of a single Agentforce session. TRIGGER when user asks to trace, inspect, summarize, or describe a specific Agentforce session by session id (Agent Session UUID \`019d…\` or Messagi…
- **agentforce-generate**: Build, modify, audit, repair, optimize, debug, and deploy agents with Agentforce Agent Script. TRIGGER when: user creates, reviews, or changes .agent files or aiAuthoringBundle metadata; asks to fix A…
- **agentforce-observe**: Analyze production Agentforce agent behavior using session traces and Data Cloud, and manage Agent Health Monitoring (AHM) alerts. TRIGGER when: user queries STDM session data or Data Cloud trace reco…
- **agentforce-persona-generate**: Use to design an AI agent persona — identity, voice, tone, behavioral style, guardrails — and encode it into Agent Script (.agent files) or Agentforce Builder field values. Runs four sequenced phases…
- **agentforce-test**: Write, run, and analyze structured test suites for Agentforce agents — functional AND security. TRIGGER when: user writes or modifies test spec YAML (AiEvaluationDefinition); runs sf agent test create…

### Agents

- **adlc-author**: Writes Agentforce Agent Script (.agent) files from requirements
- **adlc-engineer**: Platform engineer — scaffolds Flow/Apex metadata and deploys agent bundles
- **adlc-orchestrator**: Plan-mode orchestrator for the Agent Development Life Cycle
- **adlc-qa**: Tests Agentforce agents and optimizes based on session trace analysis

### Hooks

- **PostToolUse**: Runs after a tool call
- **PreToolUse**: Runs before a tool call
