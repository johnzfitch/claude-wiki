---
title: "Intuit QuickBooks"
source_url: https://claude.com/marketplace/plugins/quickbooks-labs
description: "Do your QuickBooks Online bookkeeping in Claude. New to QuickBooks? Create your company right in Claude and connect your bank to get started. Categorize and match transactions, reconcile accounts, and run reports like P&L, balance sheet, cash flow and A/R and A/P aging. Create and send invoices, estimates and payment links, and record bills, expenses and payments, always with a preview and your…"
updated: 2026-12-28
---

# Intuit QuickBooks

Do your QuickBooks Online bookkeeping in Claude. New to QuickBooks? Create your company right in Claude and connect your bank to get started. Categorize and match transactions, reconcile accounts, and run reports like P&L, balance sheet, cash flow and A/R and A/P aging. Create and send invoices, estimates and payment links, and record bills, expenses and payments, always with a preview and your confirmation first. Switch between companies in one conversation.

[Add to Claude](https://claude.ai/plugins/id/0be2c5a5-bebd-4f0d-b854-4637f5d25f16%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** Intuit
- **Categories:** Finance, Financial services, Finances, Servers and cloud
- **Source:** [GitHub](https://github.com/intuit/intuit-plugins-official/tree/HEAD/plugins/quickbooks-labs)
- **Listed:** October 2026
- **More info:** [Developer website](https://free.app.intuit.com/quickbooks-labs), [Documentation](https://free.app.intuit.com/quickbooks-labs), [Support](https://quickbooks.intuit.com/learn-support/en-us), [Privacy policy](https://intuit.com/privacy/statement), [Terms of service](https://intuit.com/legal/terms/en-us/quickbooks/online)

## What’s included

### Connectors

- **Intuit QuickBooks**: Connects to mcp.quickbooks.intuit.com
  - Plugin URL: `https://mcp.quickbooks.intuit.com/mcp/smb`
  - Sign-in: Not required
  - Tools: `accounts_balances`, `accounts_create`, `accounts_get`, `accounts_search`, `accounts_update`, `attachments_delete`, `attachments_search`, `attachments_upload`, `bank_feed_categorize`, `bank_feed_check_posting_status`, `bank_feed_create_rule`, `bank_feed_delete_excluded`, `bank_feed_delete_rule`, `bank_feed_get_match_candidates`, `bank_feed_list_connections`, `bank_feed_list_rules`, `bank_feed_list_transactions`, `bank_feed_review`, `bank_feed_run_read`, `bank_feed_sync`, `bank_feed_transaction_import_check`, `bank_feed_transaction_import_start`, `bank_feed_undo`, `bank_feed_update_rule`, `benchmarking_quickbooks_account`, `changes_list`, `company_close_books`, `company_get_connection_status`, `company_get_context`, `company_get_exchange_rate`, `company_get_info`, `company_get_preferences`, `company_list`, `company_select`, `company_set_exchange_rate`, `company_update_info`, `company_wait`, `contacts_create`, `contacts_get`, `contacts_search`, `contacts_update`, `industry_benchmark_widget`, `industry_recommendation`, `items_create`, `items_get`, `items_search`, `items_update`, `lists_create`, `lists_get`, `lists_search`, `lists_update`, `money_onboarding_application_metadata`, `onboarding_wait`, `qbo_lending_estimate_loan_payments`, `qbo_lending_help`, `qbo_payroll_assign_employee_work_location`, `qbo_payroll_get_company_deductions_contributions`, `qbo_payroll_get_company_info`, `qbo_payroll_get_company_last_payroll_run`, `qbo_payroll_get_company_pay_types`, `qbo_payroll_get_company_payroll_readiness`, `qbo_payroll_get_company_timeoff_details`, `qbo_payroll_get_employee_compensations`, `qbo_payroll_get_employee_contract_details`, `qbo_payroll_get_employee_deductions`, `qbo_payroll_get_employee_details`, `qbo_payroll_get_employee_manager_details`, `qbo_payroll_get_employee_payroll_readiness`, `qbo_payroll_get_employee_timeoff_assignments`, `qbo_payroll_get_employees`, `qbo_payroll_get_employees_by_work_location`, `qbo_payroll_get_employer_tax_setup`, `qbo_payroll_get_pay_schedules`, `qbo_payroll_get_payslip_details`, `qbo_payroll_get_payslips`, `qbo_payroll_get_submitted_payroll`, `qbo_payroll_get_tax_filings_summary`, `qbo_payroll_preview_payroll`, `qbo_payroll_save_employee_contract_details`, `qbo_payroll_search_employee`, `qbo_sales_create_payment_link`, `qbo_sales_get_payment_links`, `qbo_sales_send_payment_link`, `qbo_sales_update_payment_link`, `quickbooks_labs_ping`, `reconciliation_begin`, `reconciliation_cancel`, `reconciliation_finish`, `reconciliation_get`, `reconciliation_history`, `reconciliation_list_accounts`, `reconciliation_list_lines`, `reconciliation_review`, `reconciliation_set_cleared`, `reconciliation_undo`, `reconciliation_update`, `recurring_create`, `recurring_delete`, `recurring_search`, `recurring_update`, `reports_balance_sheet`, `reports_list`, `reports_profit_and_loss`, `reports_run`, `reports_trial_balance`, `tax_create_agency`, `tax_create_code`, `tax_get`, `tax_search`, `transactions_create`, `transactions_delete`, `transactions_get`, `transactions_reclassify_lines`, `transactions_search`, `transactions_search_lines`, `transactions_send`, `transactions_update`, `transactions_void`, `attachments_begin_upload`, `attachments_link`, `company_directory`, `contacts_deactivate`, `feedback_send`, `qbo_payroll_create_employee`, `qbo_payroll_update_employee`, `qbo_sales_create_estimate`, `qbo_sales_create_invoice`, `qbo_sales_create_recurring_invoice`, `qbo_sales_delete_estimate`, `qbo_sales_delete_invoice`, `qbo_sales_delete_recurring_invoice`, `qbo_sales_duplicate_estimate`, `qbo_sales_duplicate_invoice`, `qbo_sales_get_estimates`, `qbo_sales_get_invoices`, `qbo_sales_get_recurring_invoices`, `qbo_sales_get_settings`, `qbo_sales_operate_recurring_invoice`, `qbo_sales_send_estimate`, `qbo_sales_send_invoice`, `qbo_sales_send_invoice_reminder`, `qbo_sales_update_estimate`, `qbo_sales_update_invoice`, `qbo_sales_update_recurring_invoice`, `qbo_sales_update_settings`, `quickbooks_labs_connect`, `transactions_get_pdf`

### Skills

- **categorize-transactions**: Categorize QuickBooks pending transactions with the Intuit QuickBooks connector. Reads the Pending rows of each connected bank or card account with QuickBooks' suggestions, records a category, split,…
- **configure**: Set up Intuit QuickBooks. Runs the plugin's setup skill from its first step - onboard-accountant in the accounting-firm plugin, onboard otherwise (connect QuickBooks, show bank and card balances with…
- **connect-bank**: Opens the Intuit QuickBooks connection status MCP App for the active QuickBooks company, or writes its connected accounts and a connect link in chat where cards don't show. Use only when the user invo…
- **create-reports**: Create QuickBooks financial reports and visualizations from the Intuit QuickBooks connector as Claude Artifacts (live pages that rerun the report through the Intuit QuickBooks connector each time they…
- **onboard**: Connect bank and card accounts to QuickBooks with the Intuit QuickBooks connector, then offer one next job: categorize waiting transactions, reconcile an account to its statement, or run a business he…
- **qb-labs-feedback**: Send the user's feedback about the Intuit QuickBooks MCP connector itself (its tools, skills and results) to the team that builds it, with one feedback_send call. Use when the user invokes /qb-labs-fe…
- **reconcile**: Reconcile a QuickBooks bank or credit-card account to its statement with the Intuit QuickBooks connector. Picks the account, takes the statement ending date and balance, begins only after a yes to tho…
- **review-bank-feed**: Opens the Intuit QuickBooks bank feed MCP App for the active QuickBooks company, or lists its Pending rows in chat where cards don't show. Use only when the user invokes /review-bank-feed or /quickboo…
- **switch-company**: Opens the QuickBooks company picker MCP App. Use only when the user invokes /switch-company or /quickbooks:switch-company.
