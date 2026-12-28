---
title: "Parallel"
source_url: https://claude.com/marketplace/plugins/parallel
description: "Web search, web research, and web scraping for public pages. Search the web and read pages without an account. Find sources for a fact check or competitor analysis. Use Parallel as a web scraper for data extraction from pricing pages. Fact-check code examples against API docs. Sign in for deep research with citations. CLI skills add data enrichment, FindAll, and web monitoring for company…"
updated: 2026-12-28
---

# Parallel

Web search, web research, and web scraping for public pages. Search the web and read pages without an account. Find sources for a fact check or competitor analysis. Use Parallel as a web scraper for data extraction from pricing pages. Fact-check code examples against API docs. Sign in for deep research with citations. CLI skills add data enrichment, FindAll, and web monitoring for company research and market research. Eligible users can search flights and use Shopping for price comparison.

[Add to Claude](https://claude.ai/plugins/id/898625cc-d5d2-448a-882d-f164f784c262%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** Parallel Web Systems
- **Categories:** APIs, Files and documents, Reference docs, Websites
- **Source:** [GitHub](https://github.com/parallel-web/parallel-agent-skills)
- **Listed:** October 2026
- **More info:** [Developer website](https://docs.parallel.ai/home), [Documentation](https://docs.parallel.ai/home), [Privacy policy](https://parallel.ai/privacy-policy)

## What’s included

### Connectors

- **Parallel Search**: Connects to mcp.parallel.ai
  - Plugin URL: `https://mcp.parallel.ai/mcp/claude`
  - Sign-in: Not required
  - Tools: `web_search`, `web_fetch`, `web_research`, `web_decisions`, `find_verticals`, `search_vertical`, `image_search`, `send_feedback`, `web_monitor_create`, `web_monitor_list`, `web_monitor_events`, `web_monitor_cancel`

### Skills

- **migrate-to-parallel**: Migrate Exa, Tavily, Perplexity, or Firecrawl web-data integrations completely to the appropriate Parallel products while preserving application behavior. Use when replacing these providers' SDKs or R…
- **parallel-api**: Build apps and agents on the Parallel API: Search, Extract, Responses, Task, Decisions and Monitor, through the parallel-web Python and TypeScript SDKs or REST. Use when writing, reviewing or debuggin…
- **parallel-cli-setup**: Install or upgrade the Parallel CLI, authenticate, and check the account balance.
- **parallel-data-enrichment**: Bulk data enrichment. Adds web-sourced fields (CEO names, funding, contact info) to lists of companies, people, or products. Use for enriching CSV files or inline data. Supports multi-turn: pass --pre…
- **parallel-decide**: CLI-backed decisions grounded in current web evidence. Use when the user asks for a yes/no probability, a choice among named options, or a score on an ordered scale, such as whether it will rain tomor…
- **parallel-deep-research**: ONLY use when user explicitly says 'deep research', 'exhaustive', 'comprehensive report', or 'thorough investigation'. Slower and more expensive than parallel-web-search. For normal research/lookup re…
- **parallel-findall**: Discover entities (companies, people, products, etc.) matching a natural-language description. Use when the user asks to 'find all X' or 'list every Y that…' — e.g., 'Find AI startups that raised Seri…
- **parallel-memory**: Recall past Parallel Task, Monitor, and FindAll runs when they may help; evict runs or clear memory when asked.
- **parallel-monitor**: Continuously track the web for changes on a recurring cadence. Use when the user asks to 'monitor', 'track changes to', 'watch', or 'alert me when' something on the web changes — e.g., 'Track price ch…
- **parallel-search-evaluation**: Use for search evaluation, a POC or bake-off, Parallel vs Exa/Tavily comparisons, SimpleQA/DeepSearchQA benchmarks, or diagnosing search evaluation results. For product selection use parallel-api; for…
- **parallel-search-setup**: Set up, authenticate, verify, or troubleshoot Parallel MCP, including the Claude, Codex, and Antigravity plugins. Use when the user installs the plugin, says "set up Parallel Search", reports missing…
- **parallel-web-extract**: CLI-backed URL extraction. Use when the user explicitly invokes this skill, needs CLI-only controls or saved JSON output, or no Parallel web_fetch MCP tool is available. When the bundled Parallel Sear…
- **parallel-web-monitor**: Watch the web for new events on a schedule through the Parallel MCP web_monitor tools. Only works when the Parallel MCP connection is signed in and has the monitor tools selected. Use when the user as…
- **parallel-web-search**: CLI-backed web search. Use when the user explicitly invokes this skill, needs CLI-only controls or saved JSON output, or no Parallel web_search MCP tool is available. When the bundled Parallel Search…
- **result**: Get completed research task result by run ID
- **status**: Check running research task status by run ID

### Agents

- **parallel-subagent**: Runs parallel-cli commands and returns output. Cannot read files.
