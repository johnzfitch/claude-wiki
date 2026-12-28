---
title: "Morningstar"
source_url: https://claude.com/marketplace/plugins/morningstar
description: "The Morningstar plugin enables financial analysis using Morningstar's proprietary data and research through the Morningstar MCP server."
updated: 2026-12-28
---

# Morningstar

The Morningstar plugin enables financial analysis using Morningstar's proprietary data and research through the Morningstar MCP server.

[Add to Claude](https://claude.ai/plugins/id/493be229-5a8f-4677-b19b-ef09274d984e%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Money and personal finance, Finances
- **Source:** [GitHub](https://github.com/morningstar/morningstar-plugins/tree/HEAD/plugins/morningstar)
- **Listed:** September 2026
- **More info:** [Developer website](https://www.morningstar.com/business/products/direct-ai-solutions)

## What’s included

### Connectors

- **Morningstar**: Connects to mcp.morningstar.com
  - Plugin URL: `https://mcp.morningstar.com/mcp`
  - Sign-in: Required
  - Tools: `morningstar-id-lookup-tool`, `morningstar-data-tool`, `morningstar-analyst-research-tool`, `morningstar-articles-tool`, `morningstar-screener-tool`, `morningstar-fund-holdings-tool`

### Skills

- **datapoint-finder**: Finds official Morningstar datapoint names using topic-organized buckets. Use when the user asks to find, browse, or name a datapoint — e.g. "what's the datapoint for expense ratio", "find the datapoi…
- **fund-comparison**: Compares exactly 2 funds or ETFs using a structural-first Morningstar analysis. Starts with a Markdown structural snapshot, supports targeted follow-up analysis, and can generate a self-contained HTML…
- **fund-screener**: Use when screening funds or ETFs by Morningstar category, ratings, fees, assets, returns, or risk.
- **fund-summarizer**: Use when summarizing a fund or ETF with Morningstar ratings, returns, risk, holdings, fees, and caveats.
- **medalist-rating-analyzer**: Analyze a fund's Morningstar Medalist Rating using live Morningstar MCP data. Use when asked to rate, analyze, or look up a specific fund by ticker, name, or Morningstar ID, including pillar scores, r…
