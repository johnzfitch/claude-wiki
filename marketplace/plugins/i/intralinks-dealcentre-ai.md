---
title: "Intralinks DealCentre AI"
source_url: https://claude.com/marketplace/plugins/intralinks-dealcentre-ai
description: "AI-powered access to DealCentre AI data rooms for M&A due diligence"
updated: 2026-12-28
---

# Intralinks DealCentre AI

AI-powered access to DealCentre AI data rooms for M&A due diligence

[Add to Claude](https://claude.ai/directory/89d62304-d4c0-43d2-8c2f-2fb57229dc60)

- **Developer tier:** Verified
- **Categories:** Financial services, Legal
- **Made by:** [SS&C Intralinks](https://www.intralinks.com/)
- **Sign-in:** Required
- **Plugin URL:** `https://deals.intralinks.com/mcp/dealcentre`
- **Listed:** September 2026
- **More info:** [Documentation](https://www.intralinks.com/guides/dealcentre-mcp), [Support](https://support.intralinks.com), [Privacy policy](https://www.intralinks.com/privacy-policy)

DealCentre AI is Intralinks' AI-enabled dealmaking platform used for M&A due diligence, divestitures, and other secure financial transactions. This MCP server connects Claude directly to a user's deals: it can list and inspect deal records, browse and search a data room's folder structure, and pull AI-generated document insights such as classification, summaries, keywords, and redaction detection. Its "Ask Link" AI tool answers natural-language questions using only the deal's own documents as source material, with citations back to the underlying files. On the transaction-management side, it supports reviewing buyer and third-party document activity (views, downloads) on advisor-side deals, submitting or proposing due diligence questions on buyer-side deals, and creating document requests (DRLs) to chase down missing materials from counterparties. Together these tools let dealmakers query, monitor, and drive an active M&A data room from within Claude, rather than switching to the DealCentre web app. Because these AI capabilities are embedded natively in DealCentre rather than layered on as a separate integration, every MCP tool call is scoped to only the documents the authenticated user is already permissioned to see in the platform. There's no separate copy or cache of permissions the connector could serve stale data from. If a document's access is changed or revoked, that change is reflected immediately in what the tools can return.

## Tools

`ask_deal_ai`, `create_document_request`, `get_all_deals`, `get_data_room_index`, `get_deal`, `get_deal_activity`, `get_deal_contents`, `get_document_insights`, `search_deal_contents`, `submit_question`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
