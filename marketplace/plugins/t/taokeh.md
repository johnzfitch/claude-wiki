---
title: "Taokeh"
source_url: https://claude.com/marketplace/plugins/taokeh
description: "Accounting and payroll for Malaysian small businesses. Claude reads your live books and files drafts you approve in Taokeh. Nothing posts by itself."
updated: 2026-12-28
---

# Taokeh

Accounting and payroll for Malaysian small businesses. Claude reads your live books and files drafts you approve in Taokeh. Nothing posts by itself.

[Add to Claude](https://claude.ai/directory/e6806529-ef0d-4f45-b778-724a3426cddd)

- **Developer tier:** Verified
- **Categories:** Financial services, Productivity
- **Made by:** [Taokeh](https://taokeh.my/)
- **Sign-in:** Required
- **Plugin URL:** `https://taokeh.my/mcp`
- **Listed:** November 2026
- **More info:** [Documentation](https://taokeh.my/mcp-server), [Support](mailto:hello@taokeh.my), [Privacy policy](https://taokeh.my/privacy)

Taokeh is accounting software for Malaysian small businesses: double-entry books, invoicing, stock, payroll and SST. This connector links Claude to one Taokeh company.

Reading: ask about sales, cash, who owes you money, stock, expenses, payroll, or the profit and loss for any period. The figures come straight from the ledger.

Writing: hand Claude a receipt or a supplier bill and it files a pending draft in Taokeh. Someone in your company checks the draft against the original and approves it there, and only that approval posts it. Bank statement lines land in a review queue, where a person confirms each one. The connector has no tool that posts to the ledger, changes a posted document, deletes anything or sends an email.

Claude reads your documents. Taokeh's server never calls a language model on connector requests. It checks the fields Claude sends, recomputes the arithmetic and files the draft.

Sign-in is OAuth. Before anything is granted, the consent screen names the company and the access you are giving, and each connection is bound to that one company.

You need a Taokeh account (taokeh.my). The connector is an RM29/month add-on and is included in the 14-day free trial.

## Tools

`ap_aging`, `ar_aging`, `asset_register`, `balance_sheet`, `bank_reconciliation_report`, `bank_reconciliation_status`, `bank_review_queue`, `business_snapshot`, `cash_forecast`, `cash_position`, `channel_summary`, `counter_day`, `create_asset_disposal_draft`, `create_asset_draft`, `create_bank_account_draft`, `create_bank_clearing_draft`, `create_bill_draft`, `create_contact_draft`, `create_contra_draft`, `create_credit_note_draft`, `create_customer_refund_draft`, `create_debit_note_draft`, `create_delivery_order_draft`, `create_delivery_order_invoice_draft`, `create_depreciation_draft`, `create_expense_draft`, `create_invoice_draft`, `create_journal_draft`, `create_leave_draft`, `create_leave_void_draft`, `create_payment_draft`, `create_payment_match_draft`, `create_payroll_run_draft`, `create_purchase_order_draft`, `create_quote_conversion_draft`, `create_quote_draft`, `create_receipt_draft`, `create_recurring_invoice_draft`, `create_supplier_debit_note_draft`, `create_supplier_refund_draft`, `customer_statement`, `daily_brief`, `draft_bank_classification`, `employer_cost_estimate`, `expense_accounts`, `expenses_summary`, `financial_timeseries`, `find_in_taokeh`, `general_ledger`, `get_attachment`, `get_document_pdf`, `import_bank_statement`, `income_statement`, `intake_contract`, `leave_register`, `loan_register`, `low_stock`, `my_work`, `open_invoices`, `payer_history`, `payroll_summary`, `profit_drivers`, `request_attachment_upload`, `resolve_customer`, `resolve_product`, `resolve_vendor`, `revise_draft`, `sales_summary`, `search_document_lines`, `search_documents`, `search_expenses`, `search_journal`, `shoebox_items`, `stage_document`, `stage_master_data`, `stage_opening_balances`, `stock_level`, `stock_movements`, `tax_position`, `trial_balance`, `update_bill_draft`, `update_contact_draft`, `update_credit_note_draft`, `update_delivery_order_draft`, `update_employee_draft`, `update_expense_draft`, `update_invoice_draft`, `update_logo_draft`, `update_product_draft`, `update_purchase_order_draft`, `update_quote_draft`, `update_recurring_invoice_draft`, `update_supplier_debit_note_draft`, `withdraw_draft`, `working_capital`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
