---
title: "Prep the vendor negotiation"
source_url: https://academy.claude.com/use-cases/vendor-negotiation
description: "Talking points, leverage, and a redline summary from the contract."
---

# Prep the vendor negotiation

## Set up

### Try a plugin

The Operations plugin ships with `/vendor-review` already structured to break down a renewal's cost and risk and list your negotiation points. If your admin manages plugins and it's not available yet, skip this step. The prompt below works with `/vendor-review` in front of it or on its own.

**[Operations](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=operations):** Optimize business operations — vendor management, process documentation, change management, capacity planning, and compliance tracking. Keep your organization running efficiently.

- **`/vendor-review`:** Evaluate a vendor — cost analysis, risk assessment, and recommendation.
- **`/risk-assessment`:** Identify, assess, and mitigate operational risks.

*[The first 2 of 9 skills]*

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- **[Google Drive](https://claude.ai/desktop/directory/google-drive-drivemcp):** Pull the signed agreement, the renewal PDF, and the comparable quotes from the procurement folder.
- **[Brex](https://claude.ai/desktop/directory/brex):** Pull current spend with the vendor so the negotiation opens with the real number, not list price.
- **[Slack](https://claude.ai/desktop/directory/slack) (optional):** Pull stakeholder asks and pain points from the vendor channel so the brief covers what the business actually wants.

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Put the current agreement, the renewal proposal, your usage export, and the comparable quotes in one folder, then [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude diffs the two contracts there and writes the redline table and the brief back next to them. [Create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from your procurement folder so your fallback positions and standard contract terms stay attached for every renewal.

- Procurement / Northwind-renewal-2026
- Northwind-MSA-2024-signed.pdf May 12, 2024 412 KB
- Northwind-renewal-proposal-2026.pdf Apr 18, 2026 388 KB
- usage-and-comparables.xlsx Apr 24, 2026 38 KB

In Cowork’s chat bar: Procurement / Northwind-renewal-2026

## The prompt

### Copy this into Claude

> Compare the current agreement to the renewal proposal and summarize every material change as a redline table (clause, current, proposed, our position). Then write the negotiation brief: our leverage, their likely pushback, three asks ranked by value, and the walk-away line. Keep it to one page I can take into the call.

### Why this works

- *Prompt:* **Name the columns you want.** Clause, current, proposed, our position: nothing slips through and Legal can scan it in two minutes.
- *Prompt:* **Ask for a ranked shortlist.** Three, by value. You walk in knowing what to trade and what to hold.
- *Prompt:* **Ask for the decision point.** The brief isn't done until it says when you'd leave the table.
- *Source:* **Ground it in your own spend data.** The argument is built from your numbers, not the vendor's slide.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

## Make Claude work for you

Tell Claude your own rules for this task, such as your standard fallback positions and what your Legal team will and won't accept, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /negotiation-brief.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Run it before every renewal

The brief should exist before the vendor's AE books the call. Keep a contracts register with each vendor's renewal date in your procurement folder. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/negotiation-brief` runs for each renewal in the register and drops a brief 60 days out.

> Set up a scheduled task for every Monday at 9am: check the contracts register for any vendor renewing in the next 60 days whose folder has no brief yet, run /negotiation-brief against that vendor's folder, and write the brief to Procurement/\<vendor>-renewal-\<year>/. Tell me which vendors you skipped because they already have a brief.

> **Scheduled task:** Active
>
> Renewal negotiation briefs
>
> Weekly, finds vendors renewing in the next 60 days that have no brief yet, runs `/negotiation-brief` on each, and writes the redline and brief to the vendor folder. Lists the vendors it skipped.
>
> Every **Mondays at 9:00am**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/negotiation-brief` skill now carries your standard fallback positions, your redline format, and what your Legal team will and won't accept. Share it so every category owner walks into renewals with the same prep.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/negotiation-brief`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your positions and redline format baked in, so they don't have to build it again.

## What changes for the renewal call

Every material change in the renewal is documented with your position on it, and the negotiation brief is written from your own usage and spend data. You start the conversation prepared rather than reacting to the vendor's terms.

You did this for one renewal. The same approach covers SOW reviews, contract amendments, and price-increase notices — each one becomes a skill your team runs the same way.
