---
title: "Tree-Structured Planning"
source_url: https://claude.com/marketplace/plugins/tree-structured-planning
description: "Tree-Structured Planning integration for coding agents. Read TSP plans, route implementation work, record progress back to the canvas, and reverse-map code to governing nodes. Learn more at https://treestructuredplanning.com."
updated: 2026-12-28
---

# Tree-Structured Planning

Tree-Structured Planning integration for coding agents. Read TSP plans, route implementation work, record progress back to the canvas, and reverse-map code to governing nodes. Learn more at https://treestructuredplanning.com.

[Add to Claude](https://claude.ai/plugins/id/02ca42ea-6047-428e-af98-95403921775f%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** Tree-Structured Planning
- **Categories:** Engineering, Code, Automation and workflows
- **Source:** [GitHub](https://github.com/webifyservices/tsp-plugin/tree/HEAD/tsp)
- **Listed:** December 2026
- **More info:** [Developer website](https://treestructuredplanning.com/), [Documentation](https://treestructuredplanning.com/docs/drive-with-your-agent/connect-your-agent), [Support](https://treestructuredplanning.com/docs/reference/support), [Privacy policy](https://treestructuredplanning.com/privacy), [Terms of service](https://treestructuredplanning.com/terms)

## What’s included

### Connectors

- **Tsp**: Connects to treestructuredplanning.com

### Skills

- **align**: Detect drift between code and a TSP node's intent, scope, and acceptance criteria. Triggers on "align \<node-id>", "/tsp:align", "check alignment", "is this code aligned with the plan", or any drift-de…
- **debug**: Identify which TSP nodes likely govern a failing path from a stack trace, error message, or test failure. Triggers on "debug \<stack-trace>", "/tsp:debug", "which node owns this failure", or any incide…
- **explain**: Explain a topic from a TSP plan, with the nodes that govern it, how they relate and where the gaps are. Triggers on "explain \<topic>", "/tsp:explain", "what does the plan say about X", or any plan-ori…
- **handoff**: Close the loop on a coding session by writing status, touched files, blockers, next steps, and a free-text session note back to TSP. Triggers on "handoff", "/tsp:handoff", "wrap up", "finish session",…
- **impact**: Reverse-map a file or diff to the TSP nodes that govern it. Triggers on "impact \<path>", "/tsp:impact", "what nodes does this change affect", before-refactor or before-review intent.
- **implement**: Implement a TSP node and report the result. Use for "implement \<node-id>" or "/tsp:implement".
- **next-actionable**: Recommend the next TSP node to work on, ranked by downstream critical path. Triggers on "next", "/tsp:next-actionable", "what should I work on", "what's the next thing to ship", or queue/todo question…
- **node-sections**: Put a drawing or a picture on a TSP node's card, or keep its facts in tables behind it - states and moves, amounts, timelines, messages between parties, limits, a screen or object. Use with tsp_sectio…
- **plan-author**: Author high-quality TSP plans over MCP (tsp_plan_create, tsp_nodes_create, tsp_edge_create, tsp_node_update). Encodes the generative system's structure discipline - the tree carries the architecture,…
- **plan-repo**: Author a faithful TSP plan of an existing repository from its code - nodes from its units and modules, edges from its real dependencies. Triggers on "plan this repo", "map this codebase in TSP", "impo…
- **verify**: Check the work named in a Verify launch and attach evidence for each acceptance criterion.
