---
title: "Breezing"
source_url: https://claude.com/marketplace/plugins/breezing
description: "Crypto accounting for Xero, QuickBooks and Bexio Alternative: Categorize, reconcile and book crypto in your ledger"
updated: 2026-12-28
---

# Breezing

Crypto accounting for Xero, QuickBooks and Bexio Alternative: Categorize, reconcile and book crypto in your ledger

[Add to Claude](https://claude.ai/directory/6af0ef66-c76e-4ce1-a63d-95554e60b4ca)

- **Developer tier:** Verified
- **Categories:** Developer tools, Financial services, Productivity
- **Made by:** [Breezing SA](https://breezing.io/)
- **Sign-in:** Required
- **Plugin URL:** `https://mcp.breezing.io/mcp`
- **Listed:** September 2026
- **More info:** [Documentation](https://learn.breezing.io/mcp/introduction), [Support](mailto:hello@breezing.io), [Privacy policy](https://breezing.io/privacy/)

Breezing is crypto accounting software for accountants, finance teams and Web3 businesses. It imports transactions from more than 70 blockchains and exchanges, prices them in your base currency, computes cost basis and net gain or loss, and books journals to Xero, QuickBooks Online and Bexio.

The Breezing connector gives Claude the same Public API your team uses behind the dashboard. Claude can list companies, wallets, transactions, balances, contacts, rules, reports and tasks. It can categorize transactions by assigning accounts from your chart of accounts, create and apply rules for recurring patterns, group trades and internal transfers, lock closed periods, start balance and net gain or loss calculations, generate token and account reports, and trigger the sync to your accounting platform.

What it never does: the connector cannot move funds. Breezing reads blockchain and exchange data through public addresses and read-only exchange keys, and it has no ability to sign transactions or transfer assets. It also never deletes records. Destructive actions stay in the Breezing dashboard.

Every tool that changes data is flagged, so Claude asks you to confirm before it writes. Access uses a Breezing API key you create in your company settings, scoped to the companies you choose with read or write permission per company, and you can revoke it at any time.

Setup: sign in to Breezing, create an API key under Company settings, then add the Breezing connector in Claude and paste the key on the authorization page. Documentation: https://learn.breezing.io/mcp/introduction

## Tools

`active_issues_list`, `active_issues_refresh`, `assets_list`, `assets_update`, `balances_calculate`, `balances_get`, `bexio_accounts_refresh`, `bexio_sync`, `companies_list`, `company_get`, `company_update`, `contacts_create`, `contacts_get`, `contacts_list`, `contacts_update`, `ngl_calculate`, `qbo_accounts_create`, `qbo_accounts_refresh`, `qbo_classes_refresh`, `qbo_entities_refresh`, `qbo_sync`, `reports_create_account`, `reports_create_explorer_balances`, `reports_create_token`, `reports_get`, `reports_get_details`, `reports_list`, `reports_regenerate`, `rules_apply`, `rules_create`, `rules_get`, `rules_list`, `rules_update`, `tasks_list`, `transactions_batchUpdate`, `transactions_count`, `transactions_create`, `transactions_get`, `transactions_get_history`, `transactions_groupInternals`, `transactions_groupTrades`, `transactions_list`, `transactions_lock`, `transactions_rollUp`, `transactions_ungroupTrades`, `transactions_unlock`, `transactions_update`, `transactions_updatePriceAuto`, `wallets_create`, `wallets_get`, `wallets_list`, `wallets_sync`, `xero_accounts_create`, `xero_accounts_refresh`, `xero_categories_refresh`, `xero_invoices_refresh`, `xero_ngl_submit`, `xero_payment_submit`, `xero_payments_list`, `xero_sync`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
