---
title: "Paycor WISE Assistant"
source_url: https://claude.com/marketplace/plugins/paycor-wise-assistant-paycorinc
description: "Bring the intelligence of Paycor WISE Assistant into Claude. Paycor's AI-powered assistant helps users complete common Paycor workflow tasks, find workforce insights, and answer HR and payroll questions."
updated: 2026-12-28
---

# Paycor WISE Assistant

Bring the intelligence of Paycor WISE Assistant into Claude. Paycor's AI-powered assistant helps users complete common Paycor workflow tasks, find workforce insights, and answer HR and payroll questions.

[Add to Claude](https://claude.ai/plugins/id/77901742-1414-416a-a5e9-4085bebb2671%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** Paycor
- **Categories:** HR, Contacts and leads, Files and documents, Tickets and tasks
- **Source:** [GitHub](https://github.com/paycorinc/paycor-wise-claude-plugin)
- **Listed:** December 2026
- **More info:** [Developer website](https://www.paycor.com/), [Documentation](https://knowledge.paycor.com/connect-wise-to-your-company-s-tools), [Support](https://www.paycor.com/services-support/), [Privacy policy](https://www.paycor.com/privacy-policy/), [Terms of service](https://www.paycor.com/terms-of-use/)

## What’s included

### Connectors

- **Wise**: Connects to apis.paycor.com
  - Plugin URL: `https://apis.paycor.com/mcp/wise-assistant/mcp`
  - Sign-in: Required
  - Tools: `ask_wise`, `create_wise_upload_ticket`, `get_wise_file_status`, `upload_wise_file`, `upload_wise_workbook`, `get_wise_workbook_status`, `get_wise_decision_result`, `get_wise_decision_status`, `resolve_wise_decision`

### Skills

- **ask-wise**: This skill should be used whenever the user asks an HR, payroll, benefits, time, or employee-data question that should be answered from their Paycor data — for example "ask WISE", "check my PTO balanc…
- **send-excel-data-to-wise**: ONLY for Claude for Excel (the Claude add-in running inside Microsoft Excel, with the workbook open and no file access). Use there when the user wants data from the open workbook stored in or processe…
- **upload-to-wise**: This skill should be used whenever the user wants to put a document INTO their Paycor records — for example "attach this certificate to employee Z", "upload this signed form to Paycor", "file this W-4…
