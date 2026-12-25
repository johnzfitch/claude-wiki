---
title: "Build the competitive comparison doc"
source_url: https://academy.claude.com/use-cases/competitor-comparison
description: "Claude reads competitor materials against your positioning, writes the win/lose/draw, and outputs a sales deck and Excel matrix."
---

# Build the competitive comparison doc

## Set up

### Try a plugin

The Marketing plugin ships with `/competitive-brief` as a starting point, already structured to read a competitor's public materials against your positioning and write the comparison brief. If your admin manages plugins and it's not available yet, skip this step. The prompt below works without it.

**[Marketing](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=marketing):** Skills to draft content, plan campaigns, hold brand voice, and report on performance

- **`/competitive-brief`:** Read competitor materials against your positioning and write the comparison brief
- **`/campaign-plan`:** Draft the campaign brief from a goal

*[The first 2 of 7 skills]*

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- **[Google Drive](https://claude.ai/desktop/directory/google-drive-drivemcp):** Your positioning doc, messaging framework, and the last comparison deck so the new one matches.
- **[Slack](https://claude.ai/desktop/directory/slack):** The #competitive channel where the question came in — and where the answer goes back.
- **[HubSpot](https://claude.ai/desktop/directory/hubspot) (optional):** Win/loss notes and deal context so the comparison reflects what actually closes.

> **Want to try this task before setting anything up?** Paste the competitor's URL and drag your positioning doc into the chat, then start with the prompt.

### Set your working folder

Drag the files you'll use (the competitor's pricing page PDF, their datasheet, your positioning doc, last quarter's comparison deck) into one folder on your machine, then [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads from it and writes the deck and the Excel matrix back to it. If you track this competitor every quarter, [create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from that folder so the sources and instructions stay attached.

- Competitive / Acme
- acme-pricing-page.pdf Apr 28, 2026 312 KB
- acme-datasheet.pdf Apr 28, 2026 1.1 MB
- positioning-v7.docx Apr 12, 2026 88 KB
- comparison-Q1.pptx Jan 30, 2026 2.3 MB

In Cowork’s chat bar: Competitive / Acme

## The prompt

### Copy this into Claude

> Here's the competitor's site, pricing page, and recent announcements, plus our positioning doc. Build a structured comparison: where we win, where they win, and where it's a draw. Output a PowerPoint deck for sales and an Excel workbook with the feature-by-feature matrix.

### Why this works

- *Prompt:* **Ask for a verdict, not a list.** "Where we win, where they win, where it's a draw" forces a position on every row instead of a neutral feature dump.
- *Prompt:* **Name both output formats.** The deck is what sales presents. The Excel matrix is what they filter when a prospect asks about one specific feature.
- *Source:* **Anchor to your positioning.** Including your own positioning doc means the "where we win" rows use your language, not the competitor's framing.
- *Source:* **Use their public materials.** Pricing pages and datasheets are what prospects see — comparing against those keeps the deck defensible in front of a customer.

### Get a better draft

- *Practice:* **Add the audience.** Say "for an enterprise security buyer" or "for a mid-market ops lead" and the win/lose framing shifts to what that buyer cares about.
- *Practice:* **Add your last deck as the template.** Drop last quarter's comparison into the folder and Claude matches the slide structure and tone.

## Make Claude work for you

Tell Claude your own rules for this task, such as your deck template and your matrix columns, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /competitor-comparison.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Run it on a schedule

Competitors ship and reprice without telling you. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/competitor-comparison` re-reads their public pages, refreshes the matrix, and flags what changed since last time.

> Set up a scheduled task for the 1st of each month: run /competitor-comparison against the competitor's public pages and the sources in this folder, refresh the Excel matrix, and draft a summary of what changed for me to post to #competitive.

> **Scheduled task:** Active
>
> Monthly competitor refresh
>
> Runs `/competitor-comparison` against the competitor's public pages and the sources in this folder, refreshes the Excel matrix, and drafts a summary of what changed for you to post to #competitive.
>
> Every **1st of the month**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/competitor-comparison` skill now carries your positioning, your deck template, and your matrix columns. Share it so PMM, sales enablement, and the field answer the same competitor question the same way.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/competitor-comparison`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your positioning and templates baked in, so they don't have to build it again.

## Going forward

### Now set up in Claude

**Your plugins:** Marketing plugin

**Your tools:** Google Drive Slack HubSpot

**Your folder:** Competitive / Acme

Your `/competitor-comparison` skill turns the next "how do we stack up against X" into a deck and a matrix in one pass — grounded in your positioning, not theirs.

You did this for one competitor. The same approach covers your whole competitive set — one folder per name, one scheduled refresh, one consistent answer for the field.
