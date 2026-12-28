---
title: "Databricks Genie"
source_url: https://claude.com/marketplace/plugins/databricks-connector
description: "Ground your agent in Genie's trusted data insights."
updated: 2026-12-28
---

# Databricks Genie

Ground your agent in Genie's trusted data insights.

[Add to Claude](https://claude.ai/directory/5f6045b0-e8c9-4ef7-ade5-f5030a69d4ba)

- **Developer tier:** Verified
- **Categories:** Data, Databases
- **Made by:** [Databricks](https://www.databricks.com/)
- **Sign-in:** Required
- **Listed:** November 2025
- **More info:** [Documentation](https://docs.databricks.com/aws/en/agents/mcp/genie-mcp), [Support](https://help.databricks.com/s/), [Privacy policy](https://www.databricks.com/legal/privacypolicy)

The Databricks Genie connector exposes Genie as an agentic analytics tool over MCP. Claude sends a natural-language question, and Genie searches your enterprise structured and unstructured data, writes SQL, and returns an answer grounded in the Genie ontology with deep links back to your cited Databricks sources. Unity Catalog permissions are always enforced, so users and agents can only query data they're allowed to access. Ask with view_ask/genie_ask, get responses with genie_poll_response, and fetch full query datasets with genie_get_query_result if needed. Pass a conversation id to ask follow-ups in the same context. Clients that support MCP Apps render an interactive View showing Genie's progress, visualizations, and results inline.

## Tools

`genie_ask`, `genie_poll_response`, `genie_get_query_result`, `genie_cancel_response`, `view_ask`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
