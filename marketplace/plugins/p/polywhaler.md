---
title: "Polywhaler"
source_url: https://claude.com/marketplace/plugins/polywhaler
description: "Whale trades, trade scores and Smart Money rankings for Polymarket and Kalshi, so Claude can research prediction market flow for you."
updated: 2026-12-28
---

# Polywhaler

Whale trades, trade scores and Smart Money rankings for Polymarket and Kalshi, so Claude can research prediction market flow for you.

[Add to Claude](https://claude.ai/directory/ecab8068-d202-4b8a-bf32-ebc1ac50be39)

- **Developer tier:** Verified
- **Categories:** Data & analytics, Financial services
- **Made by:** [Polywhaler](https://polywhaler.com/)
- **Sign-in:** Required
- **Plugin URL:** `https://polywhaler.com/api/mcp`
- **Listed:** November 2026
- **More info:** [Documentation](https://polywhaler.com/docs/mcp), [Support](mailto:info@polywhaler.com), [Privacy policy](https://polywhaler.com/privacy#mcp)

Polywhaler tracks the large trades behind prediction markets. Connect it and Claude can look up whale trades on Polymarket and Kalshi, see which wallets placed them, and read Polywhaler's analysis of that flow.

What you can ask about:

\- Whale trades: the largest recent trades, filtered by market, category, side, size, wallet or date, with the trade score of each Polymarket buy and, once a market resolves, how the trade did.

\- Wallets: a trader's record, open and closed positions, score history, and the clusters of wallets that appear to be one trader.

\- Smart Money: wallets ranked by Smart Money Score, what they are buying, and net whale flow by category.

\- Markets: events ranked by whale volume or by their buys with high trade scores, positions built from many smaller fills, Polymarket's crypto price markets, the Black Swan tail-risk radar and The Prophet's daily briefings.

\- Forecasts: Polywhaler's hourly Bitcoin price forecast, fitted to Polymarket and Kalshi price markets, with its source markets and history.

\- Your watchlist: the wallets you follow and where they agree. If you allow it when you connect, Claude can also follow and unfollow wallets for you.

Apart from your watchlist, every tool is read only. None of them can place orders, move money or access a trading account.

The trade score (0 to 100) reads one Polymarket buy: how large a stake it puts on long odds, the kind of market, its share of the market's volume, the wallet's age and the timing. It is about the buy, not the trader: a specialist can score high on a routine bet, and a high score is not evidence of insider trading. Trade and Smart Money scores are algorithmic estimates from public trading activity: they are not findings about any person and not financial advice.

Requires a Polywhaler account on the Quant plan. Each tool call counts as one request against the account's daily API quota.

## Tools

`add_to_watchlist`, `get_active_methodology`, `get_black_swan_status`, `get_btc_forecast`, `get_smart_money_flow`, `get_trade`, `get_usage`, `get_wallet`, `get_wallet_clusters`, `get_wallet_positions`, `get_wallet_score_history`, `list_aggregated_positions`, `list_btc_forecast_history`, `list_btc_forecast_markets`, `list_clusters`, `list_crypto_markets`, `list_insider_events`, `list_markets`, `list_oracle_editions`, `list_outcomes`, `list_smart_money_leaderboard`, `list_smart_money_trades`, `list_trades`, `list_wallet_trades`, `list_watchlist`, `list_watchlist_consensus`, `remove_from_watchlist`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
