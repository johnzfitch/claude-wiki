---
title: "Finance"
source_url: https://claude.com/marketplace/plugins/finance
description: "Streamline finance and accounting workflows, from journal entries and reconciliation to financial statements and variance analysis. Speed up audit prep, month-end close, and keeping your books clean."
updated: 2026-12-28
---

# Finance

Streamline finance and accounting workflows, from journal entries and reconciliation to financial statements and variance analysis. Speed up audit prep, month-end close, and keeping your books clean.

[Add to Claude](https://claude.ai/plugins/id/72eeaff8-c485-497c-a74d-f1d213168605%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Install in:** [Claude](https://claude.ai/desktop/customize/plugins/new?marketplace=anthropics/knowledge-work-plugins&plugin=finance)
- **Categories:** Finance, Finances
- **Source:** [GitHub](https://github.com/anthropics/knowledge-work-plugins/tree/HEAD/finance)
- **Listed:** January 2026

Finance supports month-end close, journal entry preparation, account reconciliation, financial statement generation, variance analysis, and SOX audit workflows. It assists with the full close cycle from booking accruals to generating the P&L.

Use `/journal-entry` to prepare accruals, fixed asset entries, prepaids, and payroll with proper debits/credits. Use `/reconciliation` to compare GL balances to subledger, bank, or third-party balances and identify reconciling items.

Generate income statements with period-over-period comparison via `/income-statement`, decompose variances into drivers with waterfall analysis using `/variance-analysis`, and create SOX compliance testing workpapers with `/sox-testing`.

Connect your ERP, data warehouse, and spreadsheet tools via MCP for direct data access, or paste data and upload files for analysis. All outputs should be reviewed by qualified financial professionals before use in reporting or filings.

## What’s included

### Connectors

- **BigQuery**: Connects to bigquery.googleapis.com
  - Plugin URL: `https://bigquery.googleapis.com/mcp`
  - Sign-in: Required
  - Tools: `list_dataset_ids`, `get_dataset_info`, `list_table_ids`, `get_table_info`, `execute_sql`
- **Databricks**: Sends data to another service
- **Gmail**: Sends data to another service
  - Plugin URL: `https://gmailmcp.googleapis.com/mcp/v1`
  - Sign-in: Required
  - Tools: `apply_sensitive_message_label`, `apply_sensitive_thread_label`, `create_draft`, `create_filter`, `create_label`, `delete_label`, `forward`, `get_message`, `get_thread`, `label_message`, `label_thread`, `list_drafts`, `list_filters`, `list_labels`, `mark_message_spam`, `mark_thread_spam`, `reply`, `search_threads`, `send_message`, `trash_message`, `trash_thread`, `unlabel_message`, `unlabel_thread`, `unmark_message_spam`, `unmark_thread_spam`, `untrash_message`, `untrash_thread`, `update_draft`, `update_label`
- **Google Calendar**: Sends data to another service
  - Plugin URL: `https://calendarmcp.googleapis.com/mcp/v1`
  - Sign-in: Required
  - Tools: `create_event`, `delete_event`, `get_event`, `list_calendars`, `list_events`, `respond_to_event`, `search_events`, `suggest_time`, `update_event`
- **Slack** (Auto-connect): Connects to mcp.slack.com
  - Plugin URL: `https://mcp.slack.com/mcp`
  - Sign-in: Required
  - Tools: `slack_send_message`, `slack_search_public_and_private`, `slack_search_users`, `slack_search_channels`, `slack_search_public`, `slack_read_channel`, `slack_read_thread`, `slack_create_canvas`, `slack_update_canvas`, `slack_read_canvas`, `slack_read_user_profile`
- **Snowflake**: Sends data to another service
  - Sign-in: Required
  - Tools: `Cortex Agents`, `Cortex Search`

### Skills

- **audit-support**: Support SOX 404 compliance with control testing methodology, sample selection, and documentation standards. Use when generating testing workpapers, selecting audit samples, classifying control deficie…
- **close-management**: Manage the month-end close process with task sequencing, dependencies, and status tracking. Use when planning the close calendar, tracking close progress, identifying blockers, or sequencing close act…
- **financial-statements**: Generate financial statements (income statement, balance sheet, cash flow) with period-over-period comparison and variance analysis. Use when preparing a monthly or quarterly P&L, closing the books an…
- **journal-entry**: Prepare journal entries with proper debits, credits, and supporting detail. Use when booking month-end accruals (AP, payroll, prepaid), recording depreciation or amortization, posting revenue recognit…
- **journal-entry-prep**: Prepare journal entries with proper debits, credits, and supporting documentation for month-end close. Use when booking accruals, prepaid amortization, fixed asset depreciation, payroll entries, reven…
- **reconciliation**: Reconcile accounts by comparing GL balances to subledgers, bank statements, or third-party data. Use when performing bank reconciliations, GL-to-subledger recs, intercompany reconciliations, or identi…
- **sox-testing**: Generate SOX sample selections, testing workpapers, and control assessments. Use when planning quarterly or annual SOX 404 testing, pulling a sample for a control (revenue, P2P, ITGC, close), building…
- **variance-analysis**: Decompose financial variances into drivers with narrative explanations and waterfall analysis. Use when analyzing budget vs. actual, period-over-period changes, revenue or expense variances, or prepar…
