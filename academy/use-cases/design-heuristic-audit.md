---
title: "Competitive teardown and heuristic audit"
source_url: https://academy.claude.com/use-cases/design-heuristic-audit
description: "Heuristic-scored teardown of competitor flows with evidence."
---

# Competitive teardown and heuristic audit

## Set up

### Try a plugin

The Design plugin ships with `/design-critique` already structured to review a screen for usability, hierarchy, and consistency. If your admin manages plugins and it's not available yet, skip this step. The prompt below works without it.

**[Design](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=design):** Accelerate design workflows — critique, design system management, UX writing, accessibility audits, research synthesis, and dev handoff. From exploration to pixel-perfect specs.

- **`/design-critique`:** Get structured design feedback on usability, hierarchy, and consistency.
- **`/design-system`:** Audit, document, or extend your design system.

*[The first 2 of 7 skills]*

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- **[Figma](https://claude.ai/desktop/directory/figma):** Compare competitor screens against your own current frames side by side.
- **[Miro](https://claude.ai/desktop/directory/miro):** Drop the scored teardown onto a board for the competitive workshop.
- **[Google Drive](https://claude.ai/desktop/directory/google-drive-drivemcp) (optional):** Read the competitor docs folder and write the teardown back as a shareable Doc.

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (competitor flow screenshots, their help-center PDFs, your own current screens, your heuristic rubric) into one folder on your machine, then [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads from the folder and writes the scored teardown back to it. If you do teardowns regularly, [create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from that folder so your rubric and memory stay attached.

- Competitive / Teardown-Q2
- competitor-a-onboarding.png Apr 23, 2026 2.4 MB
- competitor-b-checkout.png Apr 23, 2026 1.9 MB
- heuristic-rubric.pdf Jan 12, 2026 64 KB

In Cowork’s chat bar: Competitive / Teardown-Q2

## The prompt

### Copy this into Claude

> Run a heuristic audit of these competitors. Score each screen against Nielsen's ten heuristics plus our three custom ones, note where each competitor is stronger or weaker than us, and end with the three patterns worth stealing and the three to avoid.

### Why this works

- *Prompt:* **Score against a named rubric.** Ten plus three: comparable scores, not vibes.
- *Prompt:* **Compare against your own baseline.** Every finding is measured against your current product.
- *Prompt:* **Ask for a clear recommendation.** The teardown becomes a decision, not a report.
- *Source:* **Your source files are the evidence.** Every score points at a frame in the folder.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

## Make Claude work for you

Tell Claude your own rules for this task, such as your severity scale and your steal/avoid framing, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /heuristic-audit.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Share it as an artifact

Competitors ship weekly; a static teardown ages fast. Ask Claude to publish the scorecard as an artifact and product leadership has one link — re-run the skill or schedule it to refresh.

> Publish that teardown scorecard as an artifact. Keep a "what changed since last quarter" note at the top.

### Run it after every competitor release

Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and set `/heuristic-audit` to run every Monday, picking up any new screenshots dropped in the folder.

> Set up a scheduled task for Mondays at 10am: check Competitive/Teardown-Q2 for new screenshots and re-run /heuristic-audit, updating the scorecard and flagging any heuristic where a competitor overtook us.

> **Scheduled task:** Active
>
> Weekly competitive rescore
>
> Each Monday at 10am, checks the teardown folder for new screenshots, re-runs `/heuristic-audit`, and flags any heuristic where a competitor overtook us.
>
> Every **Monday at 10 am**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/heuristic-audit` skill now carries your rubric, your severity scale, and your steal/avoid framing. Share it so every designer and PM scores competitors the same way, and the quarterly review compares like with like.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/heuristic-audit`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your rubric baked in, so they don't have to build it again.

## What changes for competitive review

Every competitor flow is scored against the same rubric, with evidence for each finding and a short list of what to adopt or avoid — consistent enough to compare and specific enough to act on.

You did this for one set of competitor flows. The same approach works for accessibility audits, design-system drift checks, and heuristic reviews of your own product — each one a skill your team runs the same way.

### Finish it where the file lives

**[Claude Design](https://claude.ai/artifacts):** Turn the teardown into the on-brand competitive deck
