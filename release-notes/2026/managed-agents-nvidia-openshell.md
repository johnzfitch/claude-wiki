---
title: "Claude Managed Agents now works with NVIDIA OpenShell"
source_url: https://claude.com/changelog/managed-agents-nvidia-openshell
description: "NVIDIA OpenShell can now serve as the runtime for self-hosted sandboxes in Claude Managed Agents (public beta), controlling what an agent can access and do."
published: 2026-09-28
---

# Claude Managed Agents now works with NVIDIA OpenShell

NVIDIA OpenShell can now serve as the runtime for self-hosted sandboxes in Claude Managed Agents (public beta), controlling what an agent can access and do.

Agents built with Claude Managed Agents already work in isolated sandboxes, and NVIDIA OpenShell can now serve as the runtime for a self-hosted one (public beta), so your team can limit what an agent can do and review what it did.

OpenShell is open source under the Apache 2.0 license and enforces rules outside the agent for the tools, files, network connections, and data it can reach. It blocks anything a rule doesn't allow and logs every decision.

NVIDIA is an investor in Anthropic.

- **Launch stage:** Beta
- **Product:** Claude Platform, Claude Managed Agents
- **Feature:** Security and compliance, Code execution
- **Department:** Engineering, Security
- **Account type:** API
- **Related links:** [Blog](../../blog/2026/agent-controls-with-nvidia.md), [Docs](../../api-guides/managed-agents/self-hosted-sandboxes.md)
