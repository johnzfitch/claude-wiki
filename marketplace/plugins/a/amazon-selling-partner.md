---
title: "Amazon Selling Partner"
source_url: https://claude.com/marketplace/plugins/amazon-selling-partner
description: "Connect your Amazon Seller Central account to Claude. Ask about sales, inventory, and listing performance and get recommendations grounded in your own data, not generic advice. Review and approve every action, without switching back to Seller Central. Currently in beta."
updated: 2026-12-28
---

# Amazon Selling Partner

Connect your Amazon Seller Central account to Claude. Ask about sales, inventory, and listing performance and get recommendations grounded in your own data, not generic advice. Review and approve every action, without switching back to Seller Central. Currently in beta.

[Add to Claude](https://claude.ai/plugins/id/c039ef37-2d1c-42d1-82b7-b38414731063%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** Amazon
- **Categories:** Sales, Retail and e-commerce, Databases, Files and documents, Finances, Tickets and tasks
- **Source:** [GitHub](https://github.com/amzn/selling-partner-agentic-toolkit)
- **Listed:** September 2026
- **More info:** [Developer website](https://developer.amazonservices.com/amazon-selling-partner-plugin), [Privacy policy](https://www.amazon.com/gp/help/customer/display.html)

## What’s included

### Connectors

- **Amazon Selling Partner**: Connects to sellingpartner-ai.amazon.com
  - Plugin URL: `https://sellingpartner-ai.amazon.com/mcp`
  - Sign-in: Required
  - Tools: `accounts_getMerchants`, `call_read_only_tool`, `call_write_tool`, `functional_feedback`, `get_tool_schema`, `search_tools`, `sellerAssistant_sellerAssistantCreate`, `sellerAssistant_sellerAssistantGet`

### Skills

- **fba-inbound-management**: Guides a seller end-to-end through sending inventory to Amazon's fulfillment network: creating an inbound plan, packing, placement, transportation, delivery windows, and shipment confirmation — plus s…
- **finance-month-end-closer**: Closes and reconciles a seller's completed Amazon month: it retrieves the monthly activity, the settlements overlapping the month, the balances carried across month boundaries, and the payout statuses…
- **invite-secondary-users**: Helps the account owner, an administrator, or a permissions manager of a Seller Central account invite their secondary users to use the Selling Partner plugin. Runs right after the Amazon Selling Part…
- **listing-buyability**: Diagnoses why a seller's listing isn't buyable and relays the specific reason plus the next step. Checks the three things that make a listing buyable — a complete product, a valid purchasable offer, a…
- **listing-compliance**: Pre-flight compliance gate before any listing write. Identifies which Amazon listing and regulatory requirements (FDA, EPA, CPSC, FCC, FTC, disclosures, GTIN, category gating) apply, asks the seller o…
- **listing-issues**: Fixes listing problems that surface as reported issues on a listing — missing or invalid attributes, and suppressions tied to an issue. Reads the listing's issues (severity + enforcement), prioritizes…
- **listing-searchability**: Diagnoses why a seller's listing isn't found in search and helps make it more discoverable. Checks whether the listing is discoverable at all, then optimizes the content shoppers search on — title, de…
- **listing-troubleshooter**: Top-level entry point for any "something's wrong with my listing" question. Does a quick scan to read the listing's status and issues, identifies the symptom, and routes the seller to the right specia…
- **seller-analytics**: Answers a seller's business-performance questions — inventory health, traffic, and sales — by querying the Amazon Selling Partner Connector analytics tools. Always discovers the real metric IDs first…
- **sp-api-knowledge**: Answers Selling Partner API (SP-API) questions and guides developers from idea to working code, grounded strictly in the SP-API documentation knowledge base, never from general knowledge or web guesse…
- **stockout-prevention**: Monitors FBA inventory health, identifies stockout risks from sales velocity, and orchestrates prevention actions — primarily inbound-shipment gap analysis and restocking. Triggers on: inventory check…
- **support-case-helper**: Guides an Amazon seller (Seller Central) who has a Selling Partner account or selling issue to the right Amazon support path. It gathers a few case details, assembles a clean, PII-free summary, and ei…

### Commands

- **/sp-fix-listing**: Find your suppressed/inactive listings and fix them (with your approval)
- **/sp-sales-drop**: Diagnose why your Amazon sales dropped and get safe next steps
- **/sp-stockout-check**: Check your FBA inventory for stockout risk and get restock/price options (with your approval)
