---
title: "Pattern consistency audit"
source_url: https://academy.claude.com/use-cases/pattern-consistency-audit
description: "Every existing surface that already solves this, before you design a new one."
---

# Pattern consistency audit

## Set up

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- **[Figma](https://claude.ai/desktop/directory/figma):** Search your component libraries and shipped files for every instance of the pattern.
- **[GitHub](https://claude.ai/connect-github):** Find where the pattern is implemented in the product and who owns that surface.
- **[Amplitude](https://claude.ai/desktop/directory/amplitude) (optional):** Pull engagement and conversion for each surface so the recommendation is grounded in data.

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (your component inventory, screenshots of the surfaces you already know about, your ownership map, a usage export if you have one) into one folder and [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads from it and writes the audit back to it. [Create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from your design-system folder so the component inventory and ownership map stay attached for every audit.

- Design-system / Audits / inline-filter
- component-inventory.md Mar 18, 2026 42 KB
- search-results-current.png Apr 26, 2026 410 KB
- surface-ownership.csv Feb 9, 2026 8 KB
- filter-usage-90d.csv Aug 30, 2026 16 KB

In Cowork’s chat bar: Design-system / Audits / inline-filter

## The prompt

### Copy this into Claude

> Before I propose a new inline-filter pattern for the search results page, find every surface in our product using something similar (chips, segmented controls, dropdown filters, faceted sidebars). For each, show a screenshot or Figma link, note which team owns it and how it performed (engagement or conversion if we have it). Tell me which pattern to reuse and why.

### Why this works

- *Prompt:* **Name the variants to search for.** Chips, segmented controls, dropdowns, facets are how the same intent shows up under different names; naming them widens the search.
- *Prompt:* **Ask for the owner.** You'll need to talk to that team either way; the audit doubles as your stakeholder list.
- *Prompt:* **Back the recommendation with data.** "How that surface performed" turns the recommendation from taste into evidence for the design crit.
- *Source:* **Put your reference list in the folder.** Claude starts from your component list, then checks the live product for what's drifted.

### Get a better draft

- *Practice:* **Ask for the consolidation plan.** Add "if I should reuse one, list which other surfaces should migrate to it too" and the audit becomes a design-system roadmap item.
- *Practice:* **Add a screenshot of the destination.** Drop a screenshot of where the pattern is going and Claude weighs fit, not just precedent.

## Make Claude work for you

Tell Claude your own rules for this task, such as which component inventory to start from and which performance numbers to look up, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /pattern-audit.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Make it the default first step

This audit should run before any new pattern enters review. Update `/pattern-audit` so the whole design org can call it with one line, swapping the pattern name each time, and "did we check what already exists" stops being a crit-week surprise.

> Update /pattern-audit. It should take a pattern name, search Figma, the codebase, and our usage data for existing instances, and write the side-by-side with a reuse recommendation to Design-system/Audits/\<pattern>-audit.md.

## Share with your teammates

Your `/pattern-audit` skill now carries your component inventory, your ownership map, and your performance lookups. Share it so every designer runs the same check before crit, and the design system stops growing five ways to do one thing.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/pattern-audit`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your instructions baked in, so they don't have to build it again.

## What changes for design crit

You have every existing instance of the pattern inventoried with its owner and performance data, plus a recommendation on which to reuse. The decision is backed by evidence rather than preference.

You did this for one filter pattern. The same approach covers navigation, empty states, and form patterns. Your team runs `/pattern-audit` on each one before proposing something new.

### Finish it where the file lives

**[Claude Design](https://claude.ai/artifacts):** Mock up the reuse option with your design system
