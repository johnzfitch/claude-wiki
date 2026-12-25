---
title: "Draft a credit memo from spreads and statements with Claude for Excel"
source_url: https://academy.claude.com/use-cases/draft-a-credit-memo-from-spreads-and-statements-with-claude-for-excel
description: "Claude pulls the borrower's filings and spreads through the S&P Global connector and reads the underwriting workbook from your deal folder. You take the ratios and exceptions into Claude for Excel to update the model, then bring the writeup into Claude for Word for the credit memo."
---

# Draft a credit memo from spreads and statements with Claude for Excel

## 1. Describe the task

The deal goes to committee Thursday. You've got three years of statements in the deal folder, a half-built spread in Excel, a covenant package the relationship manager sent over Friday, and a borrower that doesn't quite look like the last one you underwrote.

Claude pulls the borrower's filings and peer spreads through the S&P Global connector, reads your underwriting workbook from the deal folder, and tells you where the ratios trip your policy thresholds — and which assumptions in the model don't square with what's in the statements. You take that brief into Claude for Excel to update the spread and run the covenants, then open the memo template in Claude for Word. The Excel-to-Word handoff carries the conversation, so Claude already knows which ratios moved when you draft the writeup.

Claude pulls the spreads and runs the ratios; you make the credit decision.

> Acme Manufacturing — $25M revolver renewal, committee Thursday. Walk me through the credit before I touch the spread.
>
> Steps:
>
> - Pull three years of financials and peer spreads from S&P Global
> - Read the underwriting workbook in the deal folder and flag where ratios trip policy
> - Tell me which assumptions in the model don't match what's in the statements
> - Give me a brief I can take into Excel — cell refs, what to change, why
>
> Show me the exceptions before I touch anything.

## 2. Give Claude context

The ratio analysis and policy check come first, in a conversation with Claude. Claude pulls borrower data through the S&P Global connector and reads your spread. Cell edits happen in Claude for Excel with the workbook open, and that Excel conversation carries into Claude for Word so the memo draft picks up where you left off.

### Required context

Drag in the underwriting workbook, the statements, and the covenant package, or give Claude access to the deal folder in the Claude desktop app. Enable the S&P Global connector, listed in Claude as S&P - Deterministic Retrieval. Have the Claude for Excel and Claude for Word add-ins installed — that's where the spread updates and memo drafts happen.

[S&P Global](https://claude.ai/desktop/directory/s-p-global)

- Deal folder
- Acme spread workbook
- Credit memo template

In Cowork’s chat bar: Deal folder

## 3. What Claude creates

A brief you can act on: where the borrower stands against policy, which ratios moved since last review, and the exact cells to look at when you open the spread.

> **Acme Manufacturing — $25M revolver renewal, FY25 review**
>
> **Where it stands vs. policy**
>
> - DSCR: 1.42x — passes 1.25x minimum, down from 1.68x last review
> - Funded debt / EBITDA: 3.1x — passes 3.5x ceiling, up from 2.4x
> - Fixed charge coverage: 1.18x — **fails 1.20x minimum**
> - Current ratio: 1.35x — passes 1.20x minimum
>
> **2 exceptions to flag for committee**
>
> *FCCR!D14 — Fixed charge coverage at 1.18x* Tripping the covenant by 0.02x. Driver is the new equipment lease ($840K annual) that started in March; rent is now in fixed charges but the lease wasn't in the FY24 base. If you add back one quarter of pre-lease run-rate, FCCR comes to 1.23x. Your call on whether that warrants a waiver request or a covenant reset.
>
> *Assumptions!B22 — FY26E revenue growth at 8%* Borrower's own forward guidance in the Q4 commentary is "mid-single digits, 4-6%." Your 8% is above their own range. RM notes from the site visit mention a contract with their largest customer is up for rebid in Q2 — not in the model.

**In your Excel workbook**

With the Claude for Excel add-in installed, paste this into the sidebar with the spread open:

> FY25 spread done. FCCR at 1.18x fails 1.20x — driver is the equipment lease. Walk me through FCCR!D14, then build me a covenant cushion view at +/- 5% revenue and +/- 100bp on the lease assumption.
>
> Also flag Assumptions!B22 — my 8% growth is above the 4-6% the borrower guided to. Show me what base/downside looks like at their range.

Once you've signed off on the spread, open the memo template in Claude for Word. The conversation carries from Excel, so the memo draft already knows which ratios flipped and which exceptions need committee narrative.

## 4. Follow up prompts

Continue the conversation with Claude to refine, expand, or explore further.

### Compare to last review

Back in your first conversation, ask what's moved since the last credit cycle.

> what changed vs. the FY24 review — leverage, coverage, working capital

### Pressure-test an assumption against the call

See if anything in the borrower's own commentary should move a cell.

> is my 8% FY26 growth too rich? what did the borrower actually say about the pipeline in their Q4 narrative

### Build the downside case

In Claude for Excel, once you've signed off on the base.

> build me a downside scenario in a new tab — revenue down 10%, gross margin down 200bp, hold opex flat. show me where covenants break

## 5. Tricks, tips, and troubleshooting

### Ask Claude for the Excel-ready brief

Before you move to Excel, ask Claude for a one-paragraph brief with the cell references and the policy exceptions. Claude for Excel starts its own conversation, so paste the brief there to give it what it needs.

### Click the cell reference

When Claude flags FCCR!D14 in the Excel sidebar, click it and Excel jumps to that cell. Check the formula and the inputs before you agree to change anything.

### Excel to Word carries the conversation

When you open the memo template in Claude for Word, it already knows which ratios moved and which exceptions you decided to surface. You're not re-explaining the deal — just say "draft the credit summary and the exceptions section."

### Save it as a skill

Renewal underwriting is the same loop every cycle. Once it works for one deal, ask Claude to save it as a skill so the next renewal in the portfolio follows the same steps.

## 6. Ready to try for yourself?

Try it on your next renewal. Give Claude the underwriting workbook and the statements, ask where the borrower stands against policy, and review the exceptions before anything changes.
