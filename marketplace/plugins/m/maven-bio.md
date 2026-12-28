---
title: "Maven Bio"
source_url: https://claude.com/marketplace/plugins/maven-bio
description: "Biopharma catalysts, pipelines, trials, deals, and the citable primary sources behind them"
updated: 2026-12-28
---

# Maven Bio

Biopharma catalysts, pipelines, trials, deals, and the citable primary sources behind them

[Add to Claude](https://claude.ai/directory/f5a911e0-39a7-4dc3-bbde-fb9b6b2aaa02)

- **Developer tier:** Verified
- **Categories:** Health and life sciences, Files and documents, Finances, Papers and articles, Reference docs
- **Made by:** [Maven Bio](https://mavenbio.com/)
- **Sign-in:** Required
- **Plugin URL:** `https://mcp.mavenbio.com/`
- **Listed:** August 2026
- **More info:** [Documentation](https://mavenbio.com/mcp/docs), [Support](mailto:help@mavenbio.io), [Privacy policy](https://mavenbio.com/mcp/privacy)

Maven Bio gives Claude real-time structured life sciences data. Drug products, companies, clinical trials, indications, deals, financings, mechanisms, and targets, linked to each other and to the source documents behind them.

Ask in plain language. Claude resolves the entity, pulls canonical records, then reads the primary source. "AZD6738" and "ceralasertib" land on the same drug. A landscape query returns the programs in a given indication. A claim about an approval traces back to the FDA letter itself.

The Maven Bio connector enables:

\- Resolving messy names, aliases, and internal codes to canonical entities

\- Proactively monitoring opportunities: FDA actions, trial readouts, and press releases scoped to the entities a monitor tracks, each signal carrying its source

\- Discovery by criteria: "Phase 3 KRAS G12C inhibitors," "public oncology companies with late-stage pipelines"

\- Competitive landscaping by indication, grouped by phase, company, or mechanism

\- Evidence-based analysis: Search and read FDA filings, SEC filings, clinical papers, press releases, and conference abstracts as full text, structured sections, or extracted citations

\- Deal benchmarking: Public-company financials, financing rounds, and BD deals filterable by indication

\- Counts and aggregations across the entity graph

Maven Bio MCP server authenticates every call, enforces read-only access and response limits. Users sign in with OAuth 2.1 against their existing Maven Bio identity.

## Tools

`aggregate_records`, `fetch_related`, `get_artifact`, `get_deals`, `get_financials`, `get_financings`, `get_monitors`, `get_recent_events`, `list_artifacts`, `match_entity`, `read_document`, `research_bio_evidence`, `research_entity`, `research_landscape`, `search_documents`, `search_entities`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
