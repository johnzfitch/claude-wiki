---
title: "NVIDIA FLARE"
source_url: https://claude.com/marketplace/plugins/nvidia-flare
description: "NVIDIA FLARE skills for federated learning conversion, job diagnosis, federated statistics, and Auto-FL optimization and reporting."
updated: 2026-12-28
---

# NVIDIA FLARE

NVIDIA FLARE skills for federated learning conversion, job diagnosis, federated statistics, and Auto-FL optimization and reporting.

[Add to Claude](https://claude.ai/plugins/id/0585acd0-9877-4b3c-a66e-9b42ac7e4d6a%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** NVIDIA FLARE Team
- **Categories:** Engineering, AI models and agents, Code, Automation and workflows
- **Source:** [GitHub](https://github.com/nvidia/skills/tree/HEAD/plugins/nvidia-nvflare)
- **Listed:** December 2026
- **More info:** [Developer website](https://nvidia.github.io/NVFlare/)

## What’s included

### Skills

- **nvflare-autofl**: Use for agent-assisted Auto-FL optimization of an existing NVFLARE job in simulation, POC, or production. Do not use for code conversion, diagnosis-only work, or deployment setup.
- **nvflare-autofl-report**: Generate a reproducible final report, literature-outcome synthesis, JSON summary, and refreshed progress plot for a stopped or interrupted NVFLARE Auto-FL campaign.
- **nvflare-convert-huggingface**: Convert existing Hugging Face Transformers Trainer or TRL SFTTrainer training code into an NVFLARE federated job using flare.patch(trainer), local validation, and job export; use when the user names H…
- **nvflare-convert-lightning**: Convert existing PyTorch Lightning training code into an NVFLARE federated job using the Lightning Client API patch, local validation, and job export; use only when the request names federated/NVFLARE…
- **nvflare-convert-pytorch**: Convert existing plain or manual PyTorch training code into an NVFLARE federated job using Client API model exchange, local validation, and job export; use when the user names plain PyTorch or prelimi…
- **nvflare-diagnose-job**: Use when the user asks why a reported NVFLARE job failure signal occurred: the job failed, stalled, timed out, lost clients, ended with EXECUTION_EXCEPTION, or produced suspicious errors. Diagnose in…
- **nvflare-fed-stats**: Compute federated statistics over tabular data (count, sum, mean, stddev, var, histogram, quantile, noise-protected min/max) and image data (count, failure_count, pixel-intensity histogram) across NVF…
- **nvflare-orient**: Route open-ended NVFLARE advice and only conversion requests whose preliminary source inspection reports unresolved or conflicting ownership; never load this skill merely to inspect a concrete convers…
- **nvflare-shared**: Internal NVFLARE conversion references and templates. Use only when another NVFLARE skill directs you to a shared workflow, policy, or asset.
