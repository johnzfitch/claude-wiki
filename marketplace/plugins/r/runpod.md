---
title: "Runpod"
source_url: https://claude.com/marketplace/plugins/runpod
description: "Official Runpod agent skills and MCP server — run Runpod tasks (pods, serverless, templates, volumes) with runpodctl and flash, plus conceptual guidance and worked golden paths."
updated: 2026-12-28
---

# Runpod

Official Runpod agent skills and MCP server — run Runpod tasks (pods, serverless, templates, volumes) with runpodctl and flash, plus conceptual guidance and worked golden paths.

[Add to Claude](https://claude.ai/plugins/id/0dbb6d55-3464-4e9e-90d5-9f9787507ba8%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Engineering, Code, Dependencies and packages, Automation and workflows, Servers and cloud
- **Source:** [GitHub](https://github.com/runpod/runpod-plugins-official/tree/HEAD/plugins/runpod)
- **Listed:** September 2026
- **More info:** [Developer website](https://github.com/runpod/runpod-plugins-official)

## What’s included

### Connectors

- **Runpod**: Connects to mcp.getrunpod.io

### Skills

- **companion-clis**: Companion CLIs for Runpod workflows — HuggingFace, GitHub, Docker, and AWS. Use the ComfyUI model-repair guide in runpod-templates instead when an imported ComfyUI workflow lacks model download metada…
- **flash**: runpod-flash — code-first serverless: write Python locally, run it on remote Runpod GPUs/CPUs with \`flash dev\` (hot-reload + live worker logs), then \`flash deploy\`. Use for @Endpoint/@remote functions…
- **runpod**: Start here for any Runpod task — running GPU/CPU pods, deploying serverless endpoints, templates, network volumes, building images, or understanding how Runpod works. Routes to the right skill (runpod…
- **runpod-mcp**: Manage Runpod infrastructure — pods, serverless endpoints, jobs, templates, network volumes, container-registry auth, GPU/CPU catalog, and billing — via the Runpod MCP server's structured tool calls.
- **runpod-migrate**: Migrate a codebase from the Runpod GraphQL API or REST v1 to REST v2 — inventory which parts use which API version, rewrite the call sites, flag breaking changes, and verify. Use when someone asks to…
- **runpod-templates**: Runpod's official prebuilt pod templates (ComfyUI, PyTorch, and others): what each image ships, which ports and paths it uses, how to pick one, how to pin a version, and what is missing on first boot.…
- **runpod-usage**: How Runpod works and how to work it — pods vs serverless, GPU/VRAM selection, storage, building a container, networking, plus the agentic pod development loop (provision → ssh-exec → set up → poll rea…
- **runpodctl**: Runpod CLI for managing GPU/CPU workloads from the terminal — pods, serverless endpoints, templates, network volumes, Hub deploys, models, SSH, and file transfer (send/receive). Use for terminal/CI/sc…

### Commands

- **/migrate**: Migrate this codebase from the Runpod GraphQL API or REST v1 to REST v2 — inventory, rewrite, verify.
