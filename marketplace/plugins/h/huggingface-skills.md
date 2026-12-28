---
title: "Hugging Face Skills"
source_url: https://claude.com/marketplace/plugins/huggingface-skills
description: "Core Hugging Face Hub operations through the hf CLI, including skill installation, repo management, jobs, datasets, models, Spaces, and discovery."
updated: 2026-12-28
---

# Hugging Face Skills

Core Hugging Face Hub operations through the hf CLI, including skill installation, repo management, jobs, datasets, models, Spaces, and discovery.

[Add to Claude](https://claude.ai/plugins/id/5d62d4be-37d5-4741-9f28-24b4b2ae34f1%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install huggingface-skills@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, AI models and agents, Code, Databases, Designs and media, Papers and articles, Automation and workflows, Servers and cloud
- **Source:** [GitHub](https://github.com/huggingface/skills)
- **Listed:** January 2026
- **More info:** [Developer website](https://github.com/huggingface/skills)

Hugging Face Skills provides a comprehensive suite of AI/ML capabilities for working with the Hugging Face ecosystem. Train and fine-tune language models using TRL with cloud GPU infrastructure, create and manage datasets with SQL-based querying, run model evaluations, track experiments, and publish research papers—all without leaving Claude Code.

The plugin includes 8 specialized skills: model training (SFT, DPO, GRPO, Reward Modeling), dataset creation and management, model evaluation, compute job execution, experiment tracking with Trackio, research paper publishing, reusable tool building, and Hub operations via the HF CLI.

**How to use:** Invoke skills with natural language prompts like "Train a model on my dataset using SFT", "Create a new dataset for instruction tuning", "Run evaluations on my model and update the model card", or "Query this Hugging Face dataset with SQL". Use `/hugging-face-model-trainer` to fine-tune LLMs on cloud GPUs, `/hugging-face-datasets` to manage datasets, and `/hugging-face-evaluation` to run benchmarks.

Key features include automatic model saving to the Hugging Face Hub, real-time training monitoring, GGUF conversion for local deployment, cost estimation tools, and multi-GPU support. Requires a Hugging Face account with an HF_TOKEN for authentication.

## What’s included

### Connectors

- **Hugging Face Skills**: Connects to huggingface.co
  - Plugin URL: `https://huggingface.co/mcp?login&gradio=none`
  - Sign-in: Required
  - Tools: `hf_whoami`, `space_search`, `model_search`, `model_details`, `paper_search`, `dataset_search`, `dataset_details`, `hf_doc_search`, `gr1_flux1_schnell_infer`, `gr2_0_abidlabs_easyghiblis_ndition_generate_image`

### Skills

- **hf-cli**: Requires a terminal. Hugging Face Hub CLI (\`hf\`): download, upload and manage models, datasets, Spaces, buckets, repos, Jobs, papers, collections, discussions, webhooks and Inference Endpoints. Use wh…
- **hf-cloud-aws-context-discovery**: Discover the user's local AWS context (active profile, region, account ID, caller identity) at the start of any AWS task. Use this skill before any other AWS work — deploying to SageMaker, creating re…
- **hf-cloud-python-env-setup**: Set up an isolated Python environment for SageMaker / AWS work, with the right Python version and current boto3. Use this skill whenever Python code will be executed for a SageMaker deployment, traini…
- **hf-cloud-sagemaker-deployment-planner**: Plan and coordinate the deployment of a model to Amazon SageMaker AI. Use this skill whenever the user wants to deploy, host, serve, or expose a model on SageMaker or AWS — including phrases like "dep…
- **hf-cloud-sagemaker-iam-preflight**: Ensure a usable SageMaker execution role exists before deploying or training. Use this skill whenever about to create a SageMaker endpoint, model, training job, or any resource that requires an execut…
- **hf-cloud-sagemaker-production-defaults**: Create a SageMaker endpoint (real-time, real-time scale-to-zero, or async) with autoscaling, CloudWatch alarms, and tagging enabled by default. Use this skill whenever about to create a SageMaker endp…
- **hf-cloud-serving-image-selection**: Pick the right serving container for a SageMaker model deployment and find its current image URI. Use this skill whenever about to deploy a model to a SageMaker endpoint and an image URI needs to be c…
- **hf-mem**: Estimate the GPU memory needed to run a Hugging Face model (weights, KV cache and inference overhead) and whether it fits on given GPUs, without downloading it. Use when asked how much VRAM a model ne…
- **huggingface-datasets**: Use this skill for Hugging Face Dataset Viewer API workflows that fetch subset/split metadata, paginate rows, search text, apply filters, download parquet URLs, and read size or statistics.
- **huggingface-gradio**: Build Gradio web UIs and demos in Python. Use when creating, modifying, debugging, or answering questions about Gradio and its capabilities, components, event listeners, or layouts.
- **huggingface-papers**: Look up and read Hugging Face paper pages in markdown, and use the papers API for structured metadata such as authors, linked models/datasets/spaces, Github repo and project page. Use when the user sh…
- **huggingface-spaces**: Build, deploy, and maintain applications on Hugging Face Spaces — Gradio / Docker / Static SDKs, ZeroGPU and dedicated hardware, model loading, debugging, buckets, inference providers, community grant…
- **huggingface-trackio**: Track and visualize ML training experiments with Trackio. Use when logging metrics during training (Python API), firing alerts for training diagnostics, or retrieving/analyzing logged metrics (CLI). S…
- **huggingface-vision-trainer**: Trains and fine-tunes vision models for object detection (D-FINE, RT-DETR v2, DETR, YOLOS), image classification (timm models — MobileNetV3, MobileViT, ResNet, ViT/DINOv3 — plus any Transformers class…
- **huggingface-zerogpu**: AI demos and GPU compute with Gradio Spaces and Hugging Face Spaces ZeroGPU. Use when writing or reviewing code that uses \`@spaces.GPU\`, configuring \`python_version\` or \`requirements.txt\` for a ZeroGP…
- **train-sentence-transformers**: Train or fine-tune sentence-transformers models across \`SentenceTransformer\` (bi-encoder, dense or static embedding model for retrieval, similarity, clustering, classification, paraphrase mining, dedu…
- **transformers-js**: Use Transformers.js to run state-of-the-art machine learning models directly in JavaScript/TypeScript. Supports NLP (text classification, translation, summarization), computer vision (image classifica…
- **trl-training**: Post-train LLMs with TRL (Transformers Reinforcement Learning) — SFT, DPO, GRPO, KTO, and reward-model training. Use when writing or debugging training code with the TRL Python API or the trl CLI.
