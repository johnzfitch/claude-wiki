---
title: "Shippo"
source_url: https://claude.com/marketplace/plugins/shippo
description: "Ship packages with Shippo. Multi-carrier rate shopping, label generation, package tracking, address validation, customs declarations, and batch processing from CSV files."
updated: 2026-12-28
---

# Shippo

Ship packages with Shippo. Multi-carrier rate shopping, label generation, package tracking, address validation, customs declarations, and batch processing from CSV files.

[Add to Claude](https://claude.ai/plugins/id/df131048-741a-448d-84f6-9255bc684a6a%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install shippo@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Operations, APIs, Files and documents
- **Source:** [GitHub](https://github.com/goshippo/shippo-claude-plugin)
- **Listed:** March 2026
- **More info:** [Developer website](https://docs.goshippo.com/)

Shippo connects you to USPS, UPS, FedEx, DHL, and 40+ carriers, so you can handle a shipment end to end right inside Claude. Compare live rates and pick the cheapest or best option, buy and print labels (domestic and international, with customs declarations), validate and standardize addresses, and track packages across carriers. Just ask in plain language: rate-shop a parcel, buy the right label, check a delivery status, or confirm an address before you ship. Whether you run a store or just need to send a package, Shippo turns a pile of carrier accounts into one simple conversation.

## What’s included

### Connectors

- **Shippo MCP**: Connects to mcp.shippo.com
  - Plugin URL: `https://mcp.shippo.com/`
  - Sign-in: Required
  - Tools: `shippo_list_tools`, `shippo_describe_tool`, `shippo_read_execute_tool`, `shippo_write_execute_tool`

### Skills

- **address-validation**: Validate, parse, and standardize shipping addresses via the Shippo API
- **batch-shipping**: Process bulk shipments from CSV files, create and purchase batch labels, and generate end-of-day manifests via the Shippo API
- **label-purchase**: Purchase domestic and international shipping labels, handle customs declarations, return labels, and void/refund labels via the Shippo API
- **rate-shopping**: Compare multi-carrier shipping rates, find cheapest/fastest options, and get shipping recommendations via the Shippo API
- **shipping-analysis**: Analyze shipping costs, compare carriers, optimize package dimensions, and review historical shipping spend via the Shippo API
- **shippo-best-practices**: Guides Shippo integration decisions, choosing between Rates at Checkout vs. full Shipments+Transactions vs. Batch processing, address validation strategy (v1 vs v2 fields), domestic vs international w…
- **shippo-support-ticket**: Generate a complete, auto-classified, ready-to-paste Shippo support ticket for a single shipment or label. Use when a support agent or customer needs to escalate a shipping issue (lost/delayed package…
- **tracking**: Track packages across carriers, view tracking history, and set up tracking webhooks via the Shippo API
- **upgrade-shippo**: Guide for Shippo API version changes, webhook payload versioning, and how the hosted MCP server handles updates. Use when reasoning about backward compatibility, handling new fields in webhook payload…
