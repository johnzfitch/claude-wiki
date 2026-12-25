---
title: "Design system drift review"
source_url: https://academy.claude.com/use-cases/design-police
description: "Shipped screens and PRs flagged for design-system drift."
---

# Design system drift review

## Set up

### Try a plugin

The Design plugin ships with `/design-system` already structured to audit components for naming, token use, and hardcoded values. If your admin manages plugins and it's not available yet, skip this step. The prompt below works without it.

**[Design](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=design):** Accelerate design workflows — critique, design system management, UX writing, accessibility audits, research synthesis, and dev handoff. From exploration to pixel-perfect specs.

- **`/design-system`:** Audit, document, or extend your design system.
- **`/ux-copy`:** Write or review UX copy — microcopy, error messages, empty states, CTAs.

*[The first 2 of 7 skills]*

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- **[GitHub](https://claude.ai/connect-github):** Read open PRs that touch UI and post the drift report as a review comment.
- **[Figma](https://claude.ai/desktop/directory/figma):** Use the published library as the source of truth for tokens and components.
- **[Slack](https://claude.ai/desktop/directory/slack) (optional):** Post the daily drift summary to the design-system channel for triage.

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (production screenshots, the PR diffs you're reviewing, your tokens file, the component inventory) into one folder on your machine, then [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads from the folder and writes the drift report back to it. If you run design QA regularly, [create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from that folder so your system source stays attached.

- Design-QA / Sprint-42
- prod-settings-billing.png Apr 27, 2026 820 KB
- pr-4821-billing-panel.diff Apr 27, 2026 14 KB
- tokens.json Apr 20, 2026 18 KB

In Cowork’s chat bar: Design-QA / Sprint-42

## The prompt

### Copy this into Claude

> Review the shipped screens and open PRs in this folder against our design system. For each one, list every place it drifts from our tokens, components, spacing, or interaction patterns, rate the severity, and suggest the system-compliant fix. Skip anything that already matches.

### Why this works

- *Prompt:* **Spell out what to check for.** Tokens, components, spacing, interaction: the checklist is explicit.
- *Prompt:* **Ask for a severity on each finding.** Triage knows what to fix this sprint.
- *Prompt:* **Say what to leave out.** The report is only the work, never the noise.
- *Source:* **Put the reference files in the folder.** Tokens and inventory are read, not remembered.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

## Make Claude work for you

Once the prompt produces a drift report you'd actually post on a PR, tell Claude to save what you've done as a skill of your own. Layer in your severity thresholds, your allowed exceptions, your component-to-code mapping, and the comment tone your engineers respond to. A few minutes of conversation and the skill runs with your standards from then on.

> Make what we've done in this task so far into a skill called /drift-review.

Review the skill, and save it if Claude hasn't already.

## Make it repeatable

### Share it as an artifact

Drift compounds quietly between sprints. Ask Claude to publish the report as an artifact and the design-system team has one link — re-run the skill or schedule it to refresh.

> Publish that drift report as an artifact for the design-system channel. Keep a running tally of high-severity items still open.

### Run it on every PR that touches UI

Drift is cheapest to catch before merge. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and set `/drift-review` to run twice a day, checking open PRs and the latest production screenshots.

> Set up a scheduled task for weekdays at 10am and 4pm: check open PRs labeled "ui" and Design-QA/Sprint-42 for new screens, run /drift-review on each, and draft the drift report as a PR comment or a #design-system post for me to approve.

> **Scheduled task:** Active
>
> UI drift check
>
> At 10am and 4pm, checks open UI PRs and the QA folder, runs `/drift-review`, and drafts the drift report as a PR comment or a #design-system post for your approval.
>
> Every **weekday at 10 am & 4 pm · checks open UI PRs and Design-QA/Sprint-42**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/drift-review` skill now carries your tokens, your component map, your severity scale, and your exception list. Share it so every squad gets the same review on every PR, and the system team stops being the bottleneck for "is this on-system."

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/drift-review`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your system rules baked in, so they don't have to build it again.

## What changes for design QA

Screens and PRs are checked against your design system, with each deviation rated, explained, and paired with the compliant fix — ready to correct instead of spot-check.

You did this for one set of screens. The same approach covers your marketing pages, mobile app, and internal tools — each one becomes a skill your team runs the same way.

### Finish it where the file lives

**[Claude Design](https://claude.ai/artifacts):** Redraw the flagged screens with on-system components
