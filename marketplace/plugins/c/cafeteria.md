---
title: "Cafeteria"
source_url: https://claude.com/marketplace/plugins/cafeteria
description: "Ask what young consumers think: brand mentions, demographics and real responses from Cafeteria's Gen Next research, scoped to your organization's data."
updated: 2026-12-28
---

# Cafeteria

Ask what young consumers think: brand mentions, demographics and real responses from Cafeteria's Gen Next research, scoped to your organization's data.

[Add to Claude](https://claude.ai/directory/d2410548-5823-4dfd-ab7d-a25db6b8eec9)

- **Developer tier:** Verified
- **Categories:** Data & analytics, Sales & marketing
- **Made by:** [Cafeteria, Inc.](https://www.teamcafeteria.com/)
- **Sign-in:** Required
- **Plugin URL:** `https://mcp.cafeteria.page/mcp`
- **Listed:** October 2026
- **More info:** [Documentation](https://www.teamcafeteria.com/client-faqs/), [Support](mailto:hello@teamcafeteria.com), [Privacy policy](https://www.teamcafeteria.com/privacy/)

Cafeteria collects answers from young consumers (Gen Next) through short question sessions in the Cafeteria app. This connector lets brand and research teams with a Cafeteria account query the responses their organization has access to, straight from Claude.

What you can do:

\- Find what's most mentioned: ranked brands, products, people, shows and songs for a topic, with mention and unique-respondent counts, filterable by age, gender and US state.

\- Analyze named brands or topics: mention counts, unique respondents, age/gender/state breakdowns and sample verbatim responses for each, side by side.

\- Run read-only ClickHouse SQL against documented Cafeteria tables for slices the other tools don't cover (results capped at 1,000 rows).

\- When the data doesn't cover a question, see an offer for a custom research table and, only if you ask for it, send that request to the Cafeteria team.

Requirements and limits: you need a Cafeteria account. Sign-in uses OAuth, and every query is scoped server-side to the tables your organization is licensed for. The data tools are read-only; the only write action notifies the Cafeteria team about a custom table you asked for. Results depend on the data available to your organization and the filters you choose.

## Tools

`custom_table_offer`, `mention_count`, `query_cafeteria_tables`, `request_custom_table`, `top_entities`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
