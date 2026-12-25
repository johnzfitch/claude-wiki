---
title: "Claude Managed Agents now supports dynamic workflows for large jobs"
source_url: https://claude.com/changelog/managed-agents-dynamic-workflows-beta
description: "Claude Managed Agents can now take on work with many pieces by writing a program that sends out many agents in phases and merges the results."
published: 2026-10-09
---

# Claude Managed Agents now supports dynamic workflows for large jobs

Claude Managed Agents can now take on work with many pieces by writing a program that sends out many agents in phases and merges the results.

Claude Managed Agents now supports dynamic workflows, letting an agent take on work that comes in many pieces, such as a review of hundreds of documents.

The agent writes a program that sends many agents out in phases, then merges what they bring back. The server runs that program in the background as a workflow run.

Dynamic workflows are in beta on the Claude Platform under the `managed-agents-2026-04-01` header. Turn them on by setting the agent's `multiagent` field to

```json
{"type": "multiagent_20261001", "workflows": {"type": "enabled"}}
```

and use the system prompt to tell the agent when to start a run.

Each run reports through `workflow_run.*` events on the session's event stream.

- **Launch stage:** Beta
- **Product:** Claude Platform, Claude Managed Agents
- **Department:** Engineering
- **Account type:** API
- **Related links:** [Docs](../../api-guides/managed-agents/multiagent-orchestration.md#dynamic-workflows), [Workflow runs](../../api-guides/managed-agents/workflow-runs.md), [Release notes](../../api-guides/release-notes/overview.md#october-9-2026)
