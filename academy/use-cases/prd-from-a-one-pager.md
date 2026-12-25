---
title: "PRD from a problem statement"
source_url: https://academy.claude.com/use-cases/prd-from-a-one-pager
description: "A structured PRD with the open questions flagged."
---

# PRD from a problem statement

## Set up

### Try a plugin

The Product Management plugin ships with `/write-spec` and other product management skills as a starting point, already structured to interview you on the problem and produce a sectioned PRD. Once you've added the plugin, type `/write-spec` before your prompt. If your admin manages plugins and it's not available yet, skip this step. The prompt below works without it.

**[Product Management](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=product-management):** Skills to write specs, synthesize research, run competitive analysis, and keep the roadmap honest

- **`/write-spec`:** Interview the PM on a problem statement and draft a structured PRD

*[The first 1 of 8 skills]*

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- [Linear](https://claude.ai/desktop/directory/linear)
- [Notion](https://claude.ai/desktop/directory/notion)
- [Google Drive](https://claude.ai/desktop/directory/google-drive-drivemcp) (optional)

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (your org's PRD template, a recent PRD you like the depth of, any research notes on the problem) into one folder on your machine, then [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads from it and writes the new PRD back to it.

- Product / prds
- prd-template.docx Jan 5, 2026 14 KB
- PRD-bulk-export.docx Mar 20, 2026 38 KB
- saved-views-research-notes.md (optional) Apr 14, 2026 22 KB

In Cowork’s chat bar: Product / prds

## The prompt

### Copy this into Claude

> Write a PRD for the saved-views problem. Interview me first about the problem, who hits it, the constraints, and how we'd measure success. Then draft it in prd-template.docx, call out the goals and non-goals, match the depth of PRD-bulk-export.docx, and flag every open question for design review.

### Why this works

- *Prompt:* **Ask to be interviewed.** "Interview me first" turns a blank-page problem into a guided conversation; Claude pulls the problem, users, constraints, and metrics out of your head before it writes a word of the spec.
- *Source:* **Point at your template.** Naming prd-template.docx sends the draft into your section order and depth, so the output reads like one of yours and not a generic spec.
- *Prompt:* **List what's in and out of scope.** Calling out goals and non-goals keeps scope honest; the things you decided not to do are as load-bearing in review as the things you did.
- *Source:* **Show it what good looks like.** Pointing at PRD-bulk-export.docx hands Claude your quality bar; it matches the structure and depth of a PRD you already trust instead of guessing at both.
- *Prompt:* **Give open questions a named owner.** "For design review" means each unresolved item gets a clear next owner instead of sitting in a list nobody picks up.

### Get a better draft

What Claude gives you back is mostly determined by what you put in. A real template, one PRD you like, and honest interview answers move the draft further than any rewording of the prompt, so invest there first.

- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

> **Try dictation for the interview.** The thought dump is faster spoken than typed. Hit the mic in Claude, talk through the problem and the users out loud, and let Claude turn the transcript into the structured PRD.

- *Practice:* **Check the goals and open questions before it goes to review.** Read the draft's goals and non-goals against what you said in the interview, and confirm every flagged open question is one you actually left open. Claude fills gaps with reasonable guesses, and unchecked guesses are what design review catches. Fix what you didn't decide, then send it.

## Going forward

### Now set up in Claude

**Your plugins:** Product Management plugin

**Your tools:** Linear Notion Google Drive

**Your folder:** Product / prds

Spec writing starts from a structured draft in your template with the open questions flagged, so you spend your time reviewing instead of writing from scratch.
