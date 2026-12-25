---
title: "Reconcile transactions across your accounts"
source_url: https://academy.claude.com/use-cases/reconcile-transactions-across-your-accounts
description: "Hand Claude your bank exports and ledger files. It matches transactions across sources, flags discrepancies, and outputs an annotated reconciliation report."
---

# Reconcile transactions across your accounts

*[Video]*

## 1. Describe the task

Claude reads your bank statements, ledger, and chart of accounts, then cross-references every transaction against the source documents.

Focus your prompt on what you need back: a reconciliation report, correcting journal entries, or both. Claude handles the matching while you work on something else.

> I need to reconcile my January 2024 bank statement. I've uploaded my checking account statement export, my January general ledger export, and my current chart of accounts.
>
> Can you analyze the transactions, match them to the right accounts, and flag anything that doesn't line up? If there are discrepancies, I'd love journal entries to fix them.

## 2. Give Claude context

If you give Claude a folder in the desktop app, it reaches your files while the app is open. Claude cross-references transactions across your bank statements and ledger and identifies what's off.

**What to expect:** After your initial prompt, Claude may ask you clarifying questions about your accounts, then list its steps and mark each one done as it works. Your answers help it reconcile more thoroughly and produce a more complete output. To review the approach first, ask Claude in your prompt to share its plan and wait for your OK.

### Required context

To get started:

- Start a new conversation in Claude
- Drag in your financial files, or give Claude access to their folder in the [Claude desktop app](../../product/download.md)

## 3. What Claude creates

Claude analyzes the files, matches transactions to accounts, and surfaces exactly what needs fixing. The response shows the reconciliation logic, specific discrepancies found, and correctly-formatted journal entries ready for review.

> #### Bank Statement Summary
>
> I've analyzed your January 2024 checking account statement:
>
> - Total transactions: 147
> - Total deposits: $45,230.00
> - Total withdrawals: $38,892.45
>
> #### Transaction Matching Results
>
> - 128 matched to existing categories (87%)
> - 13 need new categorization
> - 6 have discrepancies requiring journal entries
>
> #### Discrepancies Identified
>
> 1. Bank fee not recorded - $35.00
> 2. Interest income missing - $12.45
> 3. Duplicate payment - $234.00
>
> #### Journal Entries to Correct
>
> I've prepared 13 journal entries totaling $2,563.23 in adjustments. All entries balance and use your chart of accounts IDs.

## 4. Follow up prompts

Continue the conversation with Claude to refine, expand, or explore further.

### Export journal entries as CSV

Get a CSV file you can import into your accounting system.

> *"These entries look correct. Please export them as a CSV file I can import."*

### Create a reconciliation summary

Generate a formal reconciliation report for your records or auditor.

> *"Create a reconciliation summary document I can save for my January records."*

### Analyze adjustment patterns

Identify recurring issues in how transactions are recorded so you can fix the root cause.

> *"Which expense categories needed the most adjustments? Are there patterns I should address in how I record transactions?"*

## 5. Tricks, tips, and troubleshooting

### Follow along as Claude works

Alongside the conversation, you can see the steps Claude has finished, the files it creates (like your journal entries spreadsheet), and what it's working from (such as a connected folder or attached files).

### Grant folder access for seamless file output

In the desktop app, point Claude to the folder where you want the final journal entries saved. Claude can write the reconciliation output directly there.

### Let Claude work through multiple months in parallel

If you're catching up on several months of reconciliation, Claude can coordinate parallel workstreams, analyzing January while also working on February.

### Start another task while this one runs

Start another task from the sidebar for other work while Claude reconciles. The dot or icon beside this task in the sidebar changes when it needs attention.

## 6. Ready to try for yourself?

Give Claude your source files and let it do the cross-referencing. Review the matches, refine as needed, and export the result when you're ready.
