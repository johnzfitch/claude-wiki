---
title: "LegalZoom"
source_url: https://claude.com/marketplace/plugins/legalzoom
description: "LegalZoom Plugin - AI-powered business legal assistance with contract review and attorney consultation"
updated: 2026-12-28
---

# LegalZoom

LegalZoom Plugin - AI-powered business legal assistance with contract review and attorney consultation

[Add to Claude](https://claude.ai/plugins/id/854c66aa-945d-44f1-80f4-931e3488971c%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install legalzoom@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Legal, Legal, Code, Files and documents, Law
- **Source:** [GitHub](https://github.com/legalzoom/claude-plugins/tree/HEAD/plugins/legalzoom)
- **Listed:** March 2026
- **More info:** [Developer website](https://github.com/legalzoom/claude-plugins)

AI-powered legal assistance for business and personal needs. The LegalZoom plugin provides contract review with automated risk assessment, identifies critical clauses and potential issues using a RED/YELLOW/GREEN risk framework, and connects you to LegalZoom's network of licensed attorneys when professional expertise is needed. All AI-generated analysis includes confidence scores and clear disclaimers that it does not constitute legal advice.

The `/review-contract` command analyzes contracts in PDF, DOCX, or pasted text. It classifies the agreement type, extracts the governing jurisdiction, and evaluates key provisions — liability, IP, confidentiality, payment terms, and more — flagging clauses that need negotiation and recommending attorney review when warranted.

The attorney-assist skill connects you directly to a LegalZoom attorney with full conversation context. It verifies your plan entitlements, matches you with the right legal specialty, compiles relevant documentation, and shows real-time attorney availability with named professionals and specific time slots. Requires a LegalZoom Business Attorney Plan.

**How to use:** Paste or attach a contract and type `/review-contract` to get an AI-driven risk assessment. After reviewing the analysis, use the attorney-assist skill to schedule a consultation with a licensed attorney for any flagged issues. You can also ask questions like "Review this NDA for red flags" or "What are the liability risks in this agreement?"

## What’s included

### Connectors

- **LegalZoom**: Connects to www.legalzoom.com
  - Plugin URL: `https://www.legalzoom.com/mcp/claude/v1`
  - Sign-in: Required
  - Tools: `check-attorney-consultation-entitlements`, `get_consultation_topics`, `get_valid_locations`, `get_attorney_availability`, `request_attorney_review`, `attach_document_to_attorney_review`, `prepare_document_upload`, `add-bap-to-cart`

### Skills

- **attorney-assist**: Connects the user with a LegalZoom attorney for legal consultation. Use when a user asks about attorneys, lawyers, or legal help, or when contract review reveals high risks or low-confidence findings.…

### Commands

- **/review-contract**: In-depth contract analysis with risk assessment and attorney review recommendations
