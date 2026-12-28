---
title: "OpenAlex"
source_url: https://claude.com/marketplace/plugins/openalex-ourresearch
description: "Search OpenAlex, the free and open index of the world's scholarly research, with skills that teach Claude to find literature on a topic, check reference lists, and map who works on a field."
updated: 2026-12-28
---

# OpenAlex

Search OpenAlex, the free and open index of the world's scholarly research, with skills that teach Claude to find literature on a topic, check reference lists, and map who works on a field.

[Add to Claude](https://claude.ai/plugins/id/4116f320-4e65-47da-a04d-b33ffabd1f32%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** OpenAlex
- **Categories:** Research, Papers and articles, Reference docs, Science
- **Source:** [GitHub](https://github.com/ourresearch/openalex-claude-plugin)
- **Listed:** December 2026
- **More info:** [Developer website](https://help.openalex.org/access/connector/), [Documentation](https://help.openalex.org/access/connector/), [Support](https://help.openalex.org/how-to/support/), [Privacy policy](https://openalex.org/OpenAlex_privacy_policy.pdf), [Terms of service](https://openalex.org/OpenAlex_termsofservice.pdf)

## What’s included

### Connectors

- **Openalex**: Connects to mcp.openalex.org
  - Plugin URL: `https://mcp.openalex.org/mcp`
  - Sign-in: Required
  - Tools: `analyze_works`, `claim_author_profile`, `find_candidate_works`, `get_entity`, `get_my_account`, `get_work`, `group_works`, `list_citations`, `list_my_curations`, `read_docs`, `resolve_references`, `search_entities`, `search_works`, `submit_curations`

### Skills

- **check-references**: Check a reference list or citations against OpenAlex and flag the ones that don't exist, don't match, or were retracted. Use when the user pastes a bibliography or citations, asks whether references a…
- **literature-search**: Find scholarly papers on a topic with OpenAlex and report them with the exact query behind them. Use when the user asks for papers, studies, evidence or prior work on a topic, a reading list, the most…
- **research-landscape**: Map who works on a research topic with OpenAlex: the leading authors, institutions, countries, journals and funders, and how output has grown. Use when the user asks who publishes most on something, w…
