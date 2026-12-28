---
title: "Lukka Prediction Markets Data MCP"
source_url: https://claude.com/marketplace/plugins/lukka-predmar
description: "Prediction market intelligence across several venues, including Kalshi and Polymarket: market discovery, classification, pricing, open interest and volume."
updated: 2026-12-28
---

# Lukka Prediction Markets Data MCP

Prediction market intelligence across several venues, including Kalshi and Polymarket: market discovery, classification, pricing, open interest and volume.

[Add to Claude](https://claude.ai/directory/0eb4afc8-faa6-4735-a84f-74650bd99434)

- **Developer tier:** Verified
- **Categories:** Data & analytics, Financial services
- **Made by:** [Lukka Inc](https://lukka.tech/)
- **Sign-in:** Required
- **Plugin URL:** `https://predmar.mcp.lukka.tech/`
- **Listed:** July 2026
- **More info:** [Documentation](https://github.com/lukkatech/lukka-mcps/blob/main/docs/lukka-predmar-mcp/README.md), [Support](mailto:mcp-support@lukka.global), [Privacy policy](https://lukka.tech/privacy-policy)

Lukka Prediction Markets Data MCP brings prediction market intelligence to Claude, normalized across several venues, including Kalshi and Polymarket.

Ask for markets on a topic, a specific event, or a price history and get back structured data: events with their outcomes, current and latest pricing with bid/ask, open interest, traded volume and trade counts over 1-hour and 24-hour windows, and OHLC price history per outcome. Because venues are normalized behind one interface, the same question listed on two platforms can be compared side by side.

Events are classified under PMCS, the Prediction Market Classification System - a hierarchy from category through supersector, macrosector and midsector down to subsector - so you can navigate by subject matter rather than by venue-specific tags. Embedding-based similarity surfaces related markets on the same underlying question, and each venue carries its Lukka VASP identifier, classification, jurisdiction and quality grade.

Typical uses: finding what markets exist on a given topic, comparing implied probabilities across venues, tracking how a market's pricing moved, measuring open interest and volume trends, and using market-implied odds as a signal alongside other research.

Lukka is a digital-asset data company serving institutional clients, and this connector exposes the same prediction market data behind its commercial products. Access is read-only.

## Tools

`prediction-markets___GetExchanges`, `prediction-markets___GetMarketNews`, `prediction-markets___GetMarketOverview`, `prediction-markets___GetMarketRecap`, `prediction-markets___GetOpenInterest`, `prediction-markets___GetPMCSstats`, `prediction-markets___GetPredictionMarketTotalVolume`, `prediction-markets___GetPredictionMarkets`, `prediction-markets___GetPredictionMarketsTaxonomy`, `prediction-markets___GetPriceHistory`, `prediction-markets___GetSimilarMarkets`, `x_amz_bedrock_agentcore_search`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
