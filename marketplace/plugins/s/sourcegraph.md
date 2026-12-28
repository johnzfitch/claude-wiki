---
title: "Sourcegraph"
source_url: https://claude.com/marketplace/plugins/sourcegraph
description: "Use Sourcegraph MCP from Claude Code for code search, navigation, history, and Deep Search."
updated: 2026-12-28
---

# Sourcegraph

Use Sourcegraph MCP from Claude Code for code search, navigation, history, and Deep Search.

[Add to Claude](https://claude.ai/plugins/id/4d24a0fb-46de-4295-afde-17515e8ef7e1%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install sourcegraph@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code
- **Source:** [GitHub](https://github.com/sourcegraph-community/sourcegraph-claudecode-plugin)
- **Listed:** March 2026
- **More info:** [Developer website](https://github.com/sourcegraph-community/sourcegraph-claudecode-plugin)

Search, navigate, and understand code across all your repositories directly from Claude Code. This plugin connects to your Sourcegraph instance via MCP, giving you access to semantic search, keyword/regex search, commit and diff history, symbol navigation, reference tracing, and Sourcegraph's Deep Search — all without leaving your terminal.

With twelve integrated tools spanning search, code navigation, and analysis, you can explore unfamiliar codebases, trace how symbols are used across repositories, investigate incidents through commit history, audit code for security patterns, and assess the impact of refactors before making changes.

**How to use:** Set your `SOURCEGRAPH_ENDPOINT` and `SOURCEGRAPH_ACCESS_TOKEN` environment variables, then try these commands and prompts:

`/sourcegraph:sg-search` — Run a Sourcegraph search using natural language or keyword syntax (e.g., "find all callers of parseConfig across our Go services").  
`/sourcegraph:sg-file` — Retrieve and summarize a file from any repository, highlighting key symbols and suggesting related files to explore.  
"Search for all uses of the deprecated handleAuth function and show me which repos still depend on it."  
"Find recent commits that modified database migration files across all backend repos."  
"Trace where the UserSession type is defined and list every file that references it."

## What’s included

### Connectors

- **Sourcegraph**: Sends data to another service
  - Sign-in: Required
  - Tools: `commit_search`, `compare_revisions`, `deepsearch`, `deepsearch_read`, `diff_search`, `find_references`, `get_contributor_repos`, `go_to_definition`, `keyword_search`, `list_files`, `list_repos`, `nls_search`, `read_file`

### Skills

- **searching-sourcegraph**: Use when the user needs to search or navigate code with Sourcegraph MCP tools. Provides disciplined search workflows for finding implementations, understanding systems, debugging issues, fixing bugs,…
