---
title: "KYC Screener"
source_url: https://claude.com/marketplace/plugins/kyc-screener
description: "Parses onboarding docs, runs the rules engine, flags gaps"
updated: 2026-12-28
---

# KYC Screener

Parses onboarding docs, runs the rules engine, flags gaps

[Add to Claude](https://claude.ai/plugins/id/561a127f-765f-419a-83f5-3b8c24b17fac%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** IT and security, Financial services, Contacts and leads, Files and documents
- **Source:** [GitHub](https://github.com/anthropics/financial-services/tree/HEAD/plugins/agent-plugins/kyc-screener)
- **Listed:** May 2026

## What’s included

### Skills

- **kyc-doc-parse**: Parse an investor or client onboarding packet into structured KYC fields — identity, ownership, control, source of funds, and document inventory. Use as the first step of KYC screening; output feeds t…
- **kyc-rules**: Apply the firm's KYC/AML rules grid to a parsed onboarding record — assign a risk rating, list every rule outcome with the rule cited, and flag what's missing or escalation-worthy. Use after kyc-doc-p…
- **xlsx-author**: Produce a .xlsx file on disk (headless) instead of driving a live Excel workbook — for managed-agent sessions with no open Office app.

### Agents

- **kyc-screener**: Parses an onboarding document packet, runs the firm's KYC/AML rules engine, screens against sanctions and PEP lists, and flags gaps for escalation. Use for new-client onboarding or periodic refresh —…
