---
title: "Intuit Accountant Suite"
source_url: https://claude.com/marketplace/plugins/intuit-accountant-suite
description: "Bring your client books and firm permissions into Claude. Don't have an Intuit Accountant Suite account? Create a free account to get started. Switch between clients in one conversation with the same role-based access. Categorize and match transactions, reconcile accounts, close the books, and run reports like P&L, balance sheet and A/R and A/P aging. You choose which actions need your approval…"
updated: 2026-12-28
---

# Intuit Accountant Suite

Bring your client books and firm permissions into Claude. Don't have an Intuit Accountant Suite account? Create a free account to get started. Switch between clients in one conversation with the same role-based access. Categorize and match transactions, reconcile accounts, close the books, and run reports like P&L, balance sheet and A/R and A/P aging. You choose which actions need your approval, with a full audit log of completed work. Running a small business? Use Intuit QuickBooks instead.

[Add to Claude](https://claude.ai/plugins/id/6e25549e-5a3e-491e-88c5-2ea0e502a4b1%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** Intuit
- **Categories:** Finance, Financial services, Databases, Finances
- **Source:** [GitHub](https://github.com/intuit/quickbooks-claude-plugin/tree/HEAD/ias-plugin)
- **Listed:** December 2026
- **More info:** [Developer website](https://free.app.intuit.com/quickbooks-labs/accountants), [Documentation](https://free.app.intuit.com/quickbooks-labs/accountants), [Support](https://quickbooks.intuit.com/learn-support/en-us), [Privacy policy](https://intuit.com/privacy/statement), [Terms of service](https://intuit.com/legal/terms/en-us/quickbooks/online)

## What’s included

### Connectors

- **Intuit Accountant Suite**: Connects to mcp.quickbooks.intuit.com
  - Plugin URL: `https://mcp.quickbooks.intuit.com/mcp/accountant`
  - Sign-in: Required
  - Tools: `accounts_balances`, `accounts_create`, `accounts_get`, `accounts_search`, `accounts_update`, `attachments_begin_upload`, `attachments_delete`, `attachments_link`, `attachments_search`, `attachments_upload`, `bank_feed_categorize`, `bank_feed_check_posting_status`, `bank_feed_create_rule`, `bank_feed_delete_excluded`, `bank_feed_delete_rule`, `bank_feed_get_match_candidates`, `bank_feed_list_connections`, `bank_feed_list_rules`, `bank_feed_list_transactions`, `bank_feed_review`, `bank_feed_run_read`, `bank_feed_sync`, `bank_feed_transaction_import_check`, `bank_feed_transaction_import_start`, `bank_feed_undo`, `bank_feed_update_rule`, `changes_list`, `company_close_books`, `company_directory`, `company_get_connection_status`, `company_get_context`, `company_get_exchange_rate`, `company_get_info`, `company_get_preferences`, `company_list`, `company_select`, `company_set_exchange_rate`, `company_update_info`, `company_wait`, `contacts_create`, `contacts_deactivate`, `contacts_get`, `contacts_search`, `contacts_update`, `feedback_send`, `items_create`, `items_get`, `items_search`, `items_update`, `lists_create`, `lists_get`, `lists_search`, `lists_update`, `onboarding_wait`, `quickbooks_labs_connect`, `quickbooks_labs_ping`, `reconciliation_begin`, `reconciliation_cancel`, `reconciliation_finish`, `reconciliation_get`, `reconciliation_history`, `reconciliation_list_accounts`, `reconciliation_list_lines`, `reconciliation_review`, `reconciliation_set_cleared`, `reconciliation_undo`, `reconciliation_update`, `recurring_create`, `recurring_delete`, `recurring_search`, `recurring_update`, `reports_balance_sheet`, `reports_list`, `reports_profit_and_loss`, `reports_run`, `reports_trial_balance`, `tax_create_agency`, `tax_create_code`, `tax_get`, `tax_search`, `transactions_create`, `transactions_delete`, `transactions_get`, `transactions_get_pdf`, `transactions_reclassify_lines`, `transactions_search`, `transactions_search_lines`, `transactions_send`, `transactions_update`, `transactions_void`

### Skills

- **accountant-reports**: Build an accountant's month-end close pack for one QuickBooks client with Intuit Accountant Suite, in one snapshot Artifact - a close readiness check, Profit & Loss, Balance Sheet, cash flow, trial ba…
- **advisory**: Advise an accounting firm on one client, or on the firm's own practice, with Intuit Accountant Suite. Reads the books, shows a short snapshot, then offers what it can do: a health check, where the mon…
- **books-close-dashboard**: Build or open a live close dashboard Artifact for an accounting firm that reads every client's month-end close through Intuit Accountant Suite. Use for /books-close-dashboard, a request to set up, sho…
- **categorize-transactions**: Categorize QuickBooks pending transactions with the Intuit Accountant Suite connector. Reads the Pending rows of each connected bank or card account with QuickBooks' suggestions, records a category, s…
- **client-requests**: Ask an accounting firm's client about specific transactions by email with Intuit Accountant Suite, then read and summarize the client's replies: draft numbered questions with each transaction's date,…
- **configure**: Set up Intuit Accountant Suite. Runs the plugin's setup skill from its first step - onboard-accountant in the accounting-firm plugin, onboard otherwise (connect QuickBooks, show bank and card balances…
- **create-reports**: Create QuickBooks financial reports and visualizations from the Intuit Accountant Suite connector as Claude Artifacts (live pages that rerun the report through the Intuit Accountant Suite connector ea…
- **onboard-accountant**: Set up Intuit Accountant Suite for an accounting firm: sign in, stay on the firm's QuickBooks Online Accountant company rather than a client book, then build the firm's close dashboard with a portfoli…
- **qb-labs-feedback**: Send the user's feedback about the Intuit Accountant Suite MCP connector itself (its tools, skills and results) to the team that builds it, with one feedback_send call. Use when the user invokes /qb-l…
- **reconcile**: Reconcile a QuickBooks bank or credit-card account to its statement with the Intuit Accountant Suite connector. Picks the account, takes the statement ending date and balance, begins only after a yes…
- **review-bank-feed**: Opens the Intuit Accountant Suite bank feed MCP App for the active QuickBooks company, or lists its Pending rows in chat where cards don't show. Use only when the user invokes /review-bank-feed or /in…
- **switch-company**: Opens the QuickBooks company picker MCP App. Use only when the user invokes /switch-company or /intuit-accountant-suite:switch-company.
