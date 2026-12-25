---
title: "Competitive teardown and positioning gaps"
source_url: https://academy.claude.com/use-cases/competitive-teardown
description: "Where you win, where you're exposed, what they shipped."
---

# Competitive teardown and positioning gaps

## Set up

### Try a plugin

The Product Management plugin ships with `/competitive-brief` as a starting point, already structured to build a matrix and find gaps. If your admin manages plugins and it's not available yet, skip this step. The prompt below works without it.

**[Product Management](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=product-management):** Write feature specs, plan roadmaps, and synthesize user research faster. Keep stakeholders updated and stay ahead of the competitive landscape.

- **`/competitive-brief`:** Create a competitive analysis brief for one or more competitors or a feature area.
- **`/roadmap-update`:** Update, create, or reprioritize your product roadmap.

*[The first 2 of 8 skills]*

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- [Figma](https://claude.ai/desktop/directory/figma)
- [Linear](https://claude.ai/desktop/directory/linear)
- [Google Drive](https://claude.ai/desktop/directory/google-drive-drivemcp) (optional)

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (your product overview doc, last quarter's positioning one-pager, any competitor screenshots or pricing PDFs you've already collected) into one folder on your machine, then [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads from it and writes the matrix and gap brief back to it. If you refresh this every quarter, [create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from that folder so your competitor list, instructions, and memory stay attached.

- Product / competitive / q2
- our-product-overview.docx Apr 4, 2026 96 KB
- positioning-one-pager-q1.pdf Jan 12, 2026 412 KB
- acme-pricing-apr.png (optional) Apr 18, 2026 388 KB
- northwind-onboarding-01.png (optional) Apr 18, 2026 356 KB

In Cowork’s chat bar: Product / competitive / q2

## The prompt

### Copy this into Claude

> Build a competitive teardown of Acme and Northwind against us. Browse their product, docs, changelog, pricing page, and recent reviews, and produce a feature and positioning matrix. Call out where we clearly win, where we're exposed, and everything they shipped last quarter that we haven't answered.

### Why this works

- *Prompt:* **Name the competitors, not the category.** Two or three named products keeps the research targeted and the matrix readable; "the market" turns into a survey nobody finishes.
- *Source:* **List the sources to browse.** "Product, docs, changelog, pricing page, and recent reviews" sets the research scope so the teardown covers what they ship, what they charge, and what customers actually say.
- *Source:* **Use internal sources, not your website.** "Our docs and Figma" means your column in the matrix reflects what you've actually built and designed, not what marketing says on the website.
- *Prompt:* **Ask what still needs a response.** "Everything they shipped last quarter that we haven't answered" turns the changelog into a backlog conversation, separate from the evergreen positioning.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

## Make Claude work for you

Tell Claude your own rules for this task, such as your matrix taxonomy and your scoring language, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /competitive-teardown.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Refresh it every quarter

Competitors keep shipping after you've looked. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/competitive-teardown` re-browses the competitor set and writes a new matrix when a weekly check finds the newest quarter folder has no matrix yet. For that check, give Claude access to the parent folder, Product / competitive.

> Set up a scheduled task for every Monday at 9am: if the newest quarter folder under Product/competitive has no matrix yet, run /competitive-teardown, write the matrix and gap brief there, and give me a one-line summary of new exposed cells.

> **Scheduled task:** Active
>
> Competitive teardown refresh
>
> Runs `/competitive-teardown` against the standing competitor set when the newest quarter folder has no matrix yet, and writes a new matrix and gap brief to that folder.
>
> Every **Monday at 9:00am**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/competitive-teardown` skill now carries your competitor set, your matrix taxonomy, and your scoring language. Share it so PMs, marketers, and sellers all read the market against the same grid, and the "where are we exposed" conversation starts from one source of truth.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/competitive-teardown`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your competitor set and scoring baked in, so they don't have to build it again.

## Going forward

### Now set up in Claude

**Your plugins:** Product Management plugin

**Your tools:** Figma Linear Google Drive

**Your folder:** Product / competitive

Your position against named competitors is documented with each gap identified and sourced — ready to prioritize instead of research.
