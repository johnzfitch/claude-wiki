---
title: "LSEG"
source_url: https://claude.com/marketplace/plugins/lseg
description: "Price bonds, analyze yield curves, evaluate FX carry trades, value options, and build macro dashboards using LSEG financial data and analytics."
updated: 2026-12-28
---

# LSEG

Price bonds, analyze yield curves, evaluate FX carry trades, value options, and build macro dashboards using LSEG financial data and analytics.

[Add to Claude](https://claude.ai/plugins/id/c9c12a9b-7dde-4367-ac14-11fd1ec7924e%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Install in:** [Claude](https://claude.ai/desktop/customize/plugins/new?marketplace=anthropics/financial-services-plugins&plugin=lseg)
- **Categories:** Finance, Financial services, APIs, Finances
- **Source:** [GitHub](https://github.com/lseg-api-samples/lseg-claude-plugin)
- **Listed:** April 2026

The LSEG plugin gives financial professionals direct access to LSEG's market data and analytics from within Claude. Build DCF models with live yield curves, draft morning notes with real-time news, rebalance portfolios with current cross-asset pricing, and analyse deals with actual financing economics. Claude handles the orchestration; LSEG provides the institutional-grade content. Designed for analysts, portfolio managers, traders, and strategists with active LSEG data entitlements.

**Fixed Income & Rates**

**Bond Relative Value:**  
Price a bond, decompose its spread into G-spread, credit spread, and residual, then stress test across rate scenarios to determine if it's rich or cheap.

**Swap Curve Strategy:**  
Build a full swap curve with government and inflation overlays, compute curve metrics like 2s10s slope and butterflies, and get DV01-neutral trade recommendations.

**Bond Futures Basis:**  
Identify the cheapest-to-deliver, compute gross and net basis, compare implied repo to market repo, and assess basis trade opportunities.

**Portfolio Review:**  
Price an entire bond portfolio, aggregate risk metrics, project cashflows, and run scenario analysis in one step.

**FX & Macro**

**FX Carry Trade:**  
Evaluate carry opportunities with spot and forward curves, map carry-to-vol ratios across tenors, and assess vol skew for risk signals.

**Macro & Rates Dashboard:**  
Monitor economic indicators, yield curve shapes, real rate decomposition, and financial conditions for any major economy.

**Equities & Derivatives**

**Equity Research:**  
Generate a research snapshot combining IBES consensus estimates, historical fundamentals, price performance, and macro context into an investment thesis.

**Option Volatility:**  
Analyze the vol surface, price specific options with full Greeks, and compare implied versus realized volatility to identify trading opportunities.

## What’s included

### Connectors

- **Lseg**: Connects to api.analytics.lseg.com
  - Plugin URL: `https://api.analytics.lseg.com/lfa/mcp/server-cl`
  - Sign-in: Required
  - Tools: `fx_spot_price`, `fx_forward_price`, `bond_price`, `bond_future_price`, `option_value`, `ir_swap`, `interest_rate_curve`, `credit_curve`, `inflation_curve`, `fx_forward_curve`, `qa_ibes_consensus`, `qa_macroeconomic`, `qa_company_fundamentals`, `fx_vol_surface`, `equity_vol_surface`, `insight_headlines`, `tscc_historical_pricing_summaries`, `fixed_income_bond_reference`, `fixed_income_risk_analytics`, `yieldbook_scenario_calculation`

### Skills

- **bond-futures-basis**: Analyze the bond futures basis by pricing futures, identifying the cheapest-to-deliver, and comparing with yield curves to assess delivery option value and basis trading opportunities. Use when analyz…
- **bond-relative-value**: Perform relative value analysis on bonds by combining pricing, yield curve context, credit spreads, and scenario stress testing. Use when analyzing bond richness/cheapness, computing spread decomposit…
- **equity-research**: Generate comprehensive equity research snapshots combining analyst consensus estimates, company fundamentals, historical prices, and macroeconomic context. Use when researching stocks, comparing estim…
- **fixed-income-portfolio**: Review fixed income portfolios by pricing multiple bonds, retrieving reference data, analyzing cashflows, and running scenario analysis. Use when reviewing bond portfolios, computing portfolio duratio…
- **fx-carry-trade**: Evaluate FX carry trade opportunities by combining spot rates, forward points, interest rate differentials, volatility surface analysis, and historical price trends. Use when analyzing carry trades, c…
- **macro-rates-monitor**: Build macroeconomic and rates dashboards combining macro indicators, yield curves, inflation breakevens, and swap rates. Use when monitoring macro conditions, analyzing yield curve shape, decomposing…
- **option-vol-analysis**: Analyze option volatility by combining vol surface data, option pricing with Greeks, and historical price data to assess implied vs realized volatility. Use when pricing options, analyzing volatility…
- **swap-curve-strategy**: Analyze the interest rate swap curve by pricing swaps at multiple tenors, overlaying government and inflation curves, and identifying curve trade opportunities. Use when analyzing swap curves, computi…

### Commands

- **/analyze-bond-basis**: Analyze the bond futures basis with CTD identification, implied repo rate, and basis trade assessment
- **/analyze-bond-rv**: Analyze a bond's relative value vs yield curves and credit spreads with scenario stress testing
- **/analyze-fx-carry**: Evaluate FX carry trade opportunities with spot, forwards, vol surface, and historical context
- **/analyze-option-vol**: Analyze option volatility with vol surface, Greeks, and implied vs realized vol comparison
- **/analyze-swap-curve**: Analyze the swap curve with government and inflation overlays to identify curve trade opportunities
- **/macro-rates**: Build a macro and rates dashboard with economic indicators, yield curves, inflation, and swap spreads
- **/research-equity**: Generate a comprehensive equity research snapshot with consensus estimates, fundamentals, and price performance
- **/review-fi-portfolio**: Review a fixed income portfolio with pricing, reference data, cashflows, and scenario analysis
