---
title: "Road trip planner has moved"
source_url: https://github.com/anthropics/claude-cookbooks/blob/main/managed_agents/roadtrip_planner/README.md
description: "It is a runnable app rather than a notebook, and runnable apps belong in claude-quickstarts."
---

# Road trip planner has moved

This example now lives in the Claude Quickstarts repo:

**[claude-quickstarts/managed-agents/roadtrip-planner](https://github.com/anthropics/claude-quickstarts/tree/main/managed-agents/roadtrip-planner)**

It is a runnable app rather than a notebook, and runnable apps belong in [claude-quickstarts](https://github.com/anthropics/claude-quickstarts). This repo keeps the notebook demos, including [`CMA_coordinate_specialist_team.ipynb`](coordinate-specialist-team.md) and [`CMA_watch_subagents_live.ipynb`](watch-subagents-live.md), which cover the same `multiagent` and `event_deltas` features in notebook form.

## If you set up the old version

The app demonstrates the same four features. Three things changed in the move:

- The two agents, the environment, and the vault are defined in YAML under `agents/` and created with `./agents/setup.sh` and the [`ant` CLI](../../api-guides/cli-sdks-libraries/cli/quickstart.md). `npm run setup` and `npm run teardown` are gone. Teardown is `./agents/teardown.sh`.
- Configuration is read from `.env`, not `.env.local`, and the resource IDs are named `CLAUDE_*` (`CLAUDE_VAULT_ID`, `CLAUDE_AGENT_ID`), not `ROADTRIP_PLANNER_*`.
- The directory is `roadtrip-planner`, with a hyphen.

The last version of the code that lived here is at [`a97b9a2`](https://github.com/anthropics/claude-cookbooks/tree/a97b9a2dc300635f0c26b5e05d0b54bbe0279ee5/managed_agents/roadtrip_planner).
