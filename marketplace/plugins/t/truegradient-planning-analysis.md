---
title: "TrueGradient Planning Analysis"
source_url: https://claude.com/marketplace/plugins/truegradient-planning-analysis
description: "TrueGradient Planning Analysis — five skills that make Claude answer demand, supply and inventory questions from final, approved TrueGradient data only: forecast lookup with uncertainty intervals, accuracy and bias measurement, forecast-risk ranking, forecast-family change comparison, and supply/inventory analysis covering stock position, coverage, stockout timing, reorder plans and excess…"
updated: 2026-12-28
---

# TrueGradient Planning Analysis

TrueGradient Planning Analysis — five skills that make Claude answer demand, supply and inventory questions from final, approved TrueGradient data only: forecast lookup with uncertainty intervals, accuracy and bias measurement, forecast-risk ranking, forecast-family change comparison, and supply/inventory analysis covering stock position, coverage, stockout timing, reorder plans and excess. Requires the TrueGradient connector, published in Claude's connector directory.

[Add to Claude](https://claude.ai/plugins/id/e55da6df-be39-417e-b560-4d046d3c1131%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Operations, Databases
- **Source:** [GitHub](https://github.com/truegradient/tg-claude-connector-plugin)
- **Listed:** September 2026
- **More info:** [Developer website](https://www.truegradient.ai/integrations/claude-connector)

## What’s included

### Connectors

- **Truegradient**: Connects to mcp-server.truegradient.ai

### Skills

- **truegradient-forecast-accuracy**: Measure TrueGradient forecast accuracy, bias, or error trend over past months — accuracy percentages computed as 1 − WMAPE, whether the forecast systematically over- or under-forecasts, and which prod…
- **truegradient-forecast-change**: Compare two TrueGradient forecast families within one experiment and report exactly what changed — for example the frozen baseline versus the current operational forecast, the model output versus a pl…
- **truegradient-forecast-lookup**: Look up the final forecast, actual sales, or forecast uncertainty interval for a specific product, SKU, variant, category, brand, channel, customer, region, or time period from TrueGradient demand pla…
- **truegradient-forecast-risk**: Rank which products, SKUs, variants, categories, brands, channels or regions carry the most forecast risk in TrueGradient, combining the stored accuracy, bias, volume-contribution and trust_zone colum…
- **truegradient-supply-inventory**: Answer supply and inventory questions from TrueGradient inventory-optimization data — stock on hand, total inventory, days of cover, stockout timing, reorder plans, points and quantities, safety stock…
