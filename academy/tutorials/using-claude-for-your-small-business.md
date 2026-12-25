---
title: "Using Claude for your small business"
source_url: https://academy.claude.com/tutorials/using-claude-for-your-small-business
description: "Walk through three workflows from the Small Business plugin — plan payroll, close the month, get a Monday brief — and what Claude does at each step."
---

# Using Claude for your small business

*[Video]*

*This video shows Claude in Cowork. If you don't see Cowork, start a new conversation in Claude and follow the same steps.*

Running a small business means working across a lot of tools — your books, your payments, your CRM, your inbox. The answers you need usually live across all of them.

With the [Claude for Small Business](../../news/2026/claude-for-small-business.md) plugin installed and set up in [Claude](get-started-claude-cowork-three-steps.md), a short prompt can help run a multi-step workflow for your business.

Below are three examples: what each prompt runs, what Claude does at each step, and what you have when it's done.

> ***Tip***: To set up the plugin that enables the workflows below and see the full inventory of skills, visit [How to install and use the Claude for Small Business plugin](install-claude-small-business-plugin.md)
>
> **To learn more:** see [Customize Claude](customize-claude-cowork.md) and [Customizing plugins in Claude](how-to-customize-plugins-in-cowork.md)

In this guide

1. **[Get a pulse on your business](#get-a-pulse-on-your-business):** One Monday-morning page that covers what you'd otherwise check across four browser tabs.
2. **[Close the month with fewer errors](#close-the-month-with-fewer-errors):** Reconcile your books against your settlements and hand your accountant a packet that's already done.
3. **[Plan payroll with confidence](#plan-payroll-with-confidence):** See whether payroll is covered, then chase what's owed — with reminders calibrated to how each customer pays.

## Get a pulse on your business

> Help me build a Monday morning brief every week in Slack. Pull my cash position from QuickBooks, incoming settlements from PayPal, pipeline movement from HubSpot, and what's on my calendar this week. Tell me the three things that need my attention today.

This prompt starts the /monday-brief skill, which gives Claude instructions for reading every connected business tool and writing a single page you can scan in a minute. After [customizing the plugin](install-claude-small-business-plugin.md), Claude leads with what matters most for your business.

1. **Claude reads every connected tool:** Accounting for cash and receivables, payment processor for sales trend, CRM for pipeline, calendar for the week, email for anything urgent.

2. **Claude writes a section per connected tool:** With one tool you get one section; each tool you add fills in another. The skill notes which tools it read from so you can verify any number at its source.

3. **Claude ranks what most needs you:** A short list of things to act on first, with the reason each one made the list.

**Outcome:** A one-page brief, ready every Monday morning if you put it on a schedule.

## Close the month with fewer errors

> Close out March for me. Reconcile my QuickBooks transactions against PayPal settlements, flag anything that doesn't match, and write the P&L narrative as a document I can send straight to my accountant.

This prompt starts the /close-month skill, which gives Claude instructions for reconciling your books, flagging anything that doesn't line up, and writing a close packet for your accountant. After [customizing the plugin](install-claude-small-business-plugin.md), Claude follows your category conventions and the flags you care about.

1. **Claude reconciles accounting against payments:** Compares what each system recorded, matches by amount and date, and lists what doesn't line up — missed settlements, missed deposits, fee mismatches.

2. **Claude flags what needs a second look:** Uncategorized transactions, likely duplicates, expenses without a receipt.

**You sort the flags:** Tell Claude what each one is — *“the Coastline charge is packaging, cost of goods”* — and it updates the spreadsheet.

3. **Claude writes the close packet:** A reconciliation spreadsheet with every transaction matched or flagged, plus a one-page plain-English summary you can forward to your accountant.

**Outcome:** The close packet, ready for your accountant to work from. Claude prepares the reconciliation; the call on what to change in your books stays with you and your accountant.

## Plan payroll with confidence

> Get me ready for payroll on the 15th. Pull my cash position from QuickBooks, my incoming PayPal settlements, and any overdue invoices. Show me whether the next 30 days covers payroll, then draft a reminder for each overdue customer matched to how they've paid before. Show me the drafts before anything sends.

This prompt starts the /plan-payroll skill, which gives Claude instructions for forecasting the next 30 days of cash and drafting reminders for overdue invoices. After [customizing the plugin](install-claude-small-business-plugin.md), Claude knows your team and how each customer pays.

1. **Claude reads cash and builds the forecast:** Reads your bank balance, open invoices, bills due, and incoming settlements, and builds a 30-day cash view with the low point and payroll dates marked.

**You review the forecast and decide whether to chase:** Chase what's overdue, or skip ahead to the next payroll.

2. **Claude ranks overdue and drafts the reminders:** Reads each overdue invoice, scores the customer on how they've paid before, and drafts a reminder calibrated to that history — friendly for someone who pays on time, firmer for a repeat late payer.

**You read each draft, change what you want, and approve:** Tell Claude which reminders to send.

**Outcome:** A 30-day cash chart, a ranked overdue list with payment history, a reminder for each one ready to send, and a clear read on whether payroll is covered.

## Things to note

- **Choose how Claude checks with you.** The plugin's skills tell Claude to get your approval before it sends, posts, or pays. Your [permission settings](../../help/cowork/get-started-with-claude-cowork.md#choose-how-claude-checks-with-you) and [what you allow each tool to do](../../claude-apps/connectors/getting-started.md#manage-or-disconnect-a-connector) also decide when Claude has to stop and ask. Some settings let it go ahead without asking, and one of them may be your default. For anything that involves money or customers, check both, set Claude to ask you first, and read each action before you approve it.
- **The big decisions stay with you** — Claude prepares the work and shows you what it found, but the calls that matter — what to charge, what to sign, what to send your accountant — are yours and your professionals' to make.
- **The skills update when you correct them** — tell `/invoice-chase` you chase at 15 days, or tell `/monday-brief` what to lead with, and ask Claude to add the change to the plugin. Save the plugin again when Claude shows the updated version, and the next run uses the change. The pattern is in [How to customize plugins in Claude](how-to-customize-plugins-in-cowork.md).
- **Your existing permissions hold** — Claude reads what your account in each tool can read. It can't see data you don't already have access to.
- **How Anthropic uses your data depends on your plan.** Read the policy for [individual plans](../../help/privacy-center/data-used-for-training-consumer.md) or for [Team and Enterprise plans](../../help/privacy-center/data-used-for-training-commercial.md).

## Learn more

- [Introducing Claude for Small Business](../../news/2026/claude-for-small-business.md) — the launch announcement
- [How to install and use the Claude for Small Business plugin](install-claude-small-business-plugin.md) — install the plugin, browse what's in it, and run your first task
- [How to customize plugins in Claude](how-to-customize-plugins-in-cowork.md) — make the skills run from your context
- [What are skills](teach-claude-your-way-of-working.md) — how skills work in Claude
- [AI Fluency for Small Business](https://academy.claude.com/courses/ai-fluency-for-small-businesses) — a free course on running a small business with AI
