---
title: "AMD Skills"
source_url: https://claude.com/marketplace/plugins/amd-skills
description: "AMD's verified Agent Skills in one plugin: route image/audio through local AI on Ryzen AI, serve LLMs on AMD Instinct GPUs with vLLM, optimize inference throughput with Hyperloom, and analyze GPU kernel and PyTorch trace performance."
updated: 2026-12-28
---

# AMD Skills

AMD's verified Agent Skills in one plugin: route image/audio through local AI on Ryzen AI, serve LLMs on AMD Instinct GPUs with vLLM, optimize inference throughput with Hyperloom, and analyze GPU kernel and PyTorch trace performance.

[Add to Claude](https://claude.ai/plugins/id/4d5f9ff4-bb3c-4dd3-a095-7aac7616cd6e%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install amd-skills@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, AI models and agents, Code, Logs and errors, Servers and cloud
- **Source:** [GitHub](https://github.com/amd/skills/tree/HEAD/skills)
- **Listed:** July 2026

AMD’s verified Agent Skills in one plugin: route image/audio through local AI on Ryzen AI, serve LLMs on AMD Instinct GPUs with vLLM, optimize inference throughput with Hyperloom, and analyze GPU kernel and PyTorch trace performance.

## What’s included

### Skills

- **eval-post-processing**
- **hyperloom-workload-optimizer**: Autonomously optimizes end-to-end LLM inference throughput on AMD Instinct GPUs and reports a validated gain, using the Hyperloom multi-agent optimizer. Given a model, framework, workload (TP/EP, conc…
- **local-ai-app-integration**: Integrates local AI capabilities into applications using Embeddable Lemonade. Use when the user wants to add local AI, offline AI, private AI, on-device AI, a local LLM, local chat, embeddings, image…
- **local-ai-use**: Makes this agent generate images, transcribe audio, and synthesize speech on the user's own machine through a local Lemonade Server instead of a paid cloud API. Use it above all to change that routing…
- **quality-llm-eval**
- **serving-llms-on-instinct**: Serves AI models on AMD Instinct GPU hardware using vLLM. Use this skill whenever the user wants to run, serve, deploy, start, host, or launch a language model on an AMD GPU, AMD Instinct, MI300X, MI3…
- **tracelens-analysis-orchestrator**: Orchestrates modular PyTorch profiler trace analysis with TraceLens: generates perf reports, prepares category data, runs system-level and compute-kernel subagents in parallel, validates outputs, and…
- **workflow-llm-eval**
