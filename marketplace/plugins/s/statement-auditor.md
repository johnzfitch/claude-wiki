---
title: "Statement Auditor"
source_url: https://claude.com/marketplace/plugins/statement-auditor
description: "Audits pre-generated LP statements before distribution"
updated: 2026-12-28
---

# Statement Auditor

Audits pre-generated LP statements before distribution

[Add to Claude](https://claude.ai/plugins/id/05fda2ef-b4cc-4e9a-a2d6-7e7beb2b3c93%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Finance, Financial services, Files and documents, Finances
- **Source:** [GitHub](https://github.com/anthropics/financial-services/tree/HEAD/plugins/agent-plugins/statement-auditor)
- **Listed:** May 2026

## What’s included

### Skills

- **audit-xls**: Audit a spreadsheet for formula accuracy, errors, and common mistakes. Scopes to a selected range, a single sheet, or the entire model (including financial-model integrity checks like BS balance, cash…
- **nav-tieout**: Tie an LP statement to the fund's NAV pack — recompute the LP's capital account from the NAV components and flag any line that doesn't agree. Use before LP statements are distributed.
- **xlsx-author**: Produce a .xlsx file on disk (headless) instead of driving a live Excel workbook — for managed-agent sessions with no open Office app.

### Agents

- **statement-auditor**: Audits a batch of pre-generated LP capital-account statements against the fund NAV pack before distribution — ties out balances, allocations, and fees, and flags discrepancies. Use as the final check…
