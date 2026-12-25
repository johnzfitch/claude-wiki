---
title: "Clickable prototype from real components"
source_url: https://academy.claude.com/use-cases/clickable-prototype
description: "A clickable HTML prototype built from your real library."
---

# Clickable prototype from real components

## Set up

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- **[Figma](https://claude.ai/desktop/directory/figma):** Read the published components and variables so the prototype uses the real library.
- **[GitHub](https://claude.ai/connect-github):** Pull the design-system package so generated markup matches what engineering ships.
- **[Google Drive](https://claude.ai/desktop/directory/google-drive-drivemcp) (optional):** Read the flow description from the project doc.

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (the flow description or spec, the component library export, your tokens, sample content) into one folder on your machine, then [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads from it and writes the prototype HTML back into a subfolder. If you prototype regularly, [create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from that folder so your library and conventions stay attached.

- Prototypes / Invite-Flow
- invite-flow-spec.docx Apr 26, 2026 31 KB
- tokens.json Apr 20, 2026 18 KB
- design-system.css Apr 20, 2026 142 KB

In Cowork’s chat bar: Prototypes / Invite-Flow

## The prompt

### Copy this into Claude

> Build a clickable HTML prototype of the flow in this folder using only components from our design system library. Wire up the navigation, use realistic placeholder data, and write it to prototype/index.html so I can click through in a browser.

### Why this works

- *Prompt:* **Limit it to your own materials.** No invented UI; everything maps to the real library.
- *Prompt:* **Describe what each interaction should do.** Clicking actually moves; users test a flow, not pictures.
- *Prompt:* **Ask for realistic sample content.** No lorem ipsum; the screens read like the product.
- *Source:* **Give it the source files directly.** Tokens and CSS ship into the prototype unchanged.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

## Make Claude work for you

Once the prompt produces a build you'd actually put in front of a participant, tell Claude to turn what you've done into a skill of your own. Layer in your component naming, your data fixtures, your interaction conventions, and the wrapper page your prototypes always sit in. A few minutes of conversation and the skill runs with your standards from then on.

> Make what we've done in this task so far into a skill called /clickable-prototype.

Review the skill, and save it if Claude hasn't already.

## Make it repeatable

### Share it as an artifact

A prototype you have to email around gets stale. Ask Claude to publish it as an artifact and everyone you share it with has one link. Re-run the skill (or schedule it) to refresh.

> Publish that prototype as an artifact. Add a small version stamp in the corner, starting at v1.

### Rebuild it on every spec change

The spec moves, the prototype should follow without a request. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and set `/clickable-prototype` to rebuild each morning from whatever is in the folder.

> Set up a scheduled task for weekdays at 7am: check Prototypes/Invite-Flow for changes and re-run /clickable-prototype, rebuilding prototype/index.html and bumping the version stamp.

> **Scheduled task:** Active
>
> Prototype rebuild
>
> Each weekday at 7am, checks the project folder for spec or library changes, re-runs `/clickable-prototype`, and rebuilds the clickable HTML with a bumped version stamp.
>
> Every **weekday at 7 am · checks Prototypes/Invite-Flow for changes**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/clickable-prototype` skill now carries your component naming, your data fixtures, and your wrapper page. Share it so any designer on the team can go from spec to clickable build the same way, and concept testing stops waiting on someone who knows how to wire frames by hand.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/clickable-prototype`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your library and conventions baked in, so they don't have to build it again.

## What changes for early concept testing

A clickable prototype built from your real component library, with working navigation and realistic content — ready to test with users and gather feedback on the flow.

You did this for one flow. The same approach covers onboarding, checkout, and side-by-side variant comparisons — each one becomes a skill your team runs the same way.

### Finish it where the file lives

**[Claude Design](https://claude.ai/artifacts):** Refine the screens with your design system
