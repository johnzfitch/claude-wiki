---
title: "Remote.com"
source_url: https://claude.com/marketplace/plugins/remote-com
description: "Access Remote's HR, payroll, contractor, time-off, and expense tools directly from Claude Code via the Remote MCP server."
updated: 2026-12-28
---

# Remote.com

Access Remote's HR, payroll, contractor, time-off, and expense tools directly from Claude Code via the Remote MCP server.

[Add to Claude](https://claude.ai/plugins/id/518c5f12-4d50-4025-9307-7d2ddd2aa4dd%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** HR, Contacts and leads, Email and messages, Finances, Tickets and tasks
- **Source:** [GitHub](https://github.com/remoteoss/remote-for-ai)
- **Listed:** May 2026
- **More info:** [Developer website](https://remote.com/)

## What’s included

### Connectors

- **Remote**: Connects to mcp.remote.com
  - Plugin URL: `https://mcp.remote.com/mcp`
  - Sign-in: Required
  - Tools: `get_personal_information`, `get_home_address`, `get_emergency_contact`, `get_default_bank_account`, `list_bank_accounts`, `get_employee_personal_info`, `get_payroll_calendar`, `list_employee_payslip_files`, `get_payslip_breakdown`, `list_employee_payroll_outputs`, `get_employee_time_balance`, `get_timeoff_leave_policies_summary`, `list_employee_timeoffs`, `get_employee_timeoff`, `list_paid_timeoff_days`, `list_employee_holidays`, `get_work_calendar`, `list_employee_expenses`, `get_employee_expense_stats`, `list_contractor_invoices`, `get_contractor_invoice`, `list_employee_career_goals`, `list_career_feedback`, `list_employee_documents`, `list_employee_notifications`, `get_employee_org_chart`, `get_company`, `get_company_stats`, `list_company_employees`, `list_company_employments`, `list_company_admins`, `list_company_departments`, `list_team_members`, `list_company_public_holidays`, `get_employee_pay_details_aggregates`, `list_employer_payroll_history`, `list_payroll_inputs`, `get_billing_dashboard`, `list_billing_documents`, `get_timeoff_dashboard`, `get_timeoff_team_absence_dashboard`, `list_timeoffs`, `list_expenses`, `get_expense_dashboard`, `get_headcount_over_time_report`, `get_workforce_breakdown`, `get_turnover_and_retention_report`, `list_employer_legal_entities`, `list_jobs`, `list_compensation_cycles`, `list_employer_performance_cycles`

### Skills

- **remote-api-auth**: Authenticate to the Remote.com REST API and obtain access tokens for an integration. Use when setting up API access, choosing between customer (API token) and partner (OAuth) auth, implementing the fo…
- **remote-api-forms**: Build and validate request bodies for Remote.com's dynamic JSON-Schema form endpoints - the schema-first mechanism behind most REST writes. Use when fetching a form schema (GET /v1/countries/{country\_…
- **remote-api-integration**: Build integrations that call the Remote.com REST API (developer.remote.com) - global HR/payroll/EOR. Use when finding the right endpoint or scope, reading an endpoint's contract, calling REST endpoint…
- **remote-api-onboarding**
- **remote-api-webhooks**: Receive and verify Remote.com webhooks in an integration. Use when subscribing to events (POST /v1/webhook-callbacks), building a receiver, verifying the X-Remote-Signature HMAC, parsing the flat even…
- **remote-payroll-and-payslips**: View payslips, salary history, and payroll breakdowns in Remote for employees and employers. Use when the user mentions payslips, pay stubs, paychecks, salary, net pay, deductions, payroll period, pay…
- **remote-reporting**: Create and download reports via tools for employers. Use when asked about reports, reporting library, report builder, payroll reports, exporting report data, CSV/XLS/XLSX downloads, filtered report ru…
- **remote-time-off-workflow**: Submit, approve, decline, or cancel time-off requests, check leave balances, and manage public holidays in Remote. Use when the user mentions PTO, vacation, sick days, leave, days off, time-off balanc…
