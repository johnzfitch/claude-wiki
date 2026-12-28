---
title: "Graphify"
source_url: https://claude.com/marketplace/plugins/graphify
description: "Explore your codebase's structure, trace dependencies, assess change impact, and recall repository knowledge from Graphify inside Claude."
updated: 2026-12-28
---

# Graphify

Explore your codebase's structure, trace dependencies, assess change impact, and recall repository knowledge from Graphify inside Claude.

[Add to Claude](https://claude.ai/directory/d9baa043-a612-406e-a410-79498e857d85)

- **Developer tier:** Verified
- **Categories:** Developer tools
- **Made by:** [Graphify Labs Inc](https://graphify.com/)
- **Sign-in:** Required
- **Plugin URL:** `https://api.graphify.com/mcp`
- **Listed:** August 2026
- **More info:** [Documentation](https://docs.graphify.com/), [Support](mailto:safi@graphify.com), [Privacy policy](https://graphify.com/privacy)

Connect Claude to your Graphify workspace to explore indexed repositories and their code relationships. Find symbol definitions, inspect callers and callees, trace paths, locate related files and tests, and investigate the likely impact of a change using source locations and graph evidence.

Graphify also provides repository memory: recall saved decisions and constraints, or explicitly save a note for future work. Saved notes may require workspace review before normal recall returns them. Workspace selection can change your account default. When trail capture is enabled, some queries can also save query intent as repository memory.

A Graphify account, access to an indexed workspace, and a repository ready to query are required. Memory features depend on your workspace plan. Connect through OAuth; no API key is needed. Tools do not edit source files. Results reflect the indexed graph's coverage; semantic symbol matches are suggestions, and impact and test results are not guarantees of complete coverage.

## Tools

`graph_stats`, `graphify_callees`, `graphify_callers`, `graphify_expand`, `graphify_file_neighbors`, `graphify_find`, `graphify_find_seeds`, `graphify_impact`, `graphify_imports_exports`, `graphify_node`, `graphify_rank_files`, `graphify_references`, `graphify_render_subgraph`, `graphify_tests_for`, `graphify_trace`, `impact_and_risk`, `list_repositories`, `list_workspaces`, `memories_about`, `query_graph`, `recall`, `remember`, `set_workspace`, `shortest_path`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
