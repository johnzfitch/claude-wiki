---
title: "Legal research"
source_url: https://academy.claude.com/use-cases/legal-research-memo
description: "A structured memo with citations, not a list of links."
---

# Legal research

## Set up

### Try a plugin

The Litigation Legal plugin adds skills for the litigation work around a research memo. For example, `/brief-section-drafter` drafts a brief section in house style and flags every place a fact or cite needs verification, so you know what to confirm before anyone relies on the draft. Later on this page you'll save the way you run this memo as your own `/research-memo` skill. If your admin manages plugins and Litigation Legal isn't available yet, skip this step. The prompt below works without it.

**[Litigation Legal](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fclaude-for-legal&plugin=litigation-legal):** Manages the litigation portfolio — matters, deadlines, holds, demands, outside counsel — and does the work: claim charts (patent and civil), chronologies, depo prep, privilege logs, brief drafting. Adapts to how you work litigation: in-house, firm, or solo.

- **`/brief-section-drafter`:** Draft a brief section in house style, consistent with the case theory — every fact cited, every case checked, every argument tied to the theory.
- **`/chronology`:** Build or update a chronology from declared document sources and uploads — dated events extracted, de-duped, and tagged by significance per the matter theory.
- **`/cold-start-interview`:** House cold-start for the litigation plugin — branches by role (in-house, firm associate, solo) and side (plaintiff, defense, both), captures risk calibration, landscape, and house style, and writes the practice profile.

*[The first 3 of 19 skills]*

> **First run**
>
> Litigation Legal comes from Anthropic's Legal marketplace, which has to be added once under **Browse Anthropic sources**. On a Team or Enterprise plan an admin does that from the organization's plugin settings (it then shows up for everyone); on an individual plan you can do it yourself. If **Add** doesn't take you straight to the plugin, that's usually the missing step. Once you've added Litigation Legal, run `/cold-start-interview` (a two-minute quick start on sensible defaults, or ten-plus minutes with your real documents) so the plugin learns how your practice works, and pair it with the research connector below.

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- **[CoCounsel Legal (Thomson Reuters)](https://claude.ai/desktop/directory/cocounsel-legal):** Surface relevant case law and regulatory guidance from authoritative content so every citation is verifiable.
- **[Microsoft 365](https://claude.ai/desktop/directory/microsoft-365):** The memo lands as a Word doc in your house format and saves to SharePoint, not a chat reply you reformat.
- **[iManage](https://claude.ai/desktop/directory/imanage):** Pull prior memos on the same question from the matter workspace so the answer builds on what the team already knows.

### Set the working folder

Put the research request, the relevant facts, and a prior memo in your house format in one folder on your machine, then in the Claude desktop app choose [**Add folder**](../tutorials/navigating-the-claude-desktop-app.md#folders) and select it. [Save it as a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) so your memo format, instructions, and memory stay attached for the next question — Claude reads from the folder and writes the memo back to it.

> **Just want to try it once first?** Skip the project — choose **Add folder** for a one-off folder and jump to the prompt below.

- Research / Norwell-Indemnity-Tender
- research-request-and-facts.docx Aug 24, 2026 24 KB
- memo-template-house-format.docx Jan 8, 2026 38 KB

In Cowork’s chat bar: Research / Norwell-Indemnity-Tender

## The prompt

### Copy this into Claude

> Research this question. Surface the relevant case law and regulatory guidance via Thomson Reuters and draft a research memo: question presented, short answer, the discussion grouped by authority, and a list of open issues. Cite every proposition to the source you relied on.

### Why this works

- *Prompt:* **Name the source.** "Via Thomson Reuters" routes the search to authoritative content, so the citations are verifiable instead of plausible.
- *Prompt:* **Dictate the structure.** Question presented, short answer, discussion, open issues is the format your readers expect, so the draft is editable rather than rewritable.
- *Prompt:* **Require a citation for every proposition.** Forces the memo to show its work, and you can spot the unsupported sentence at a glance.
- *Source:* **Let the working folder supply the facts.** The request and the relevant facts sit in the folder, so the memo applies the law to your situation rather than restating it in the abstract.

### Get a better draft

- *Practice:* **Add an example to match.** Drop a memo you like into the folder and Claude matches your structure, citation style, and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

## Make Claude work for you

Tell Claude your own rules for research memos, such as your citation style and your jurisdictions, then save the way you just ran this memo as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /research-memo, with my house format, citation style, and jurisdictions built in.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Run it on every new question

Add your main Research folder the way you added the working folder, and put each new request in an Intake subfolder. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/research-memo` runs each weekday morning on any new request.

> Set up a scheduled task for weekdays at 9am: check Research/Intake for new requests and run /research-memo on each one, saving the memo to a subfolder named for the question.

> **Scheduled task:** Active
>
> First-draft research memo
>
> Runs `/research-memo` on every new request in Research/Intake and saves the cited memo to a subfolder named for the question.
>
> Every **weekday at 9am**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/research-memo` skill now carries your house format, your citation style, and your jurisdictions. Share it so every memo the team produces reads the same way, and the requester gets a consistent first draft no matter who picks it up.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/research-memo`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your house format and citation style baked in, so they don't have to build it again.

## Going forward

### Now set up in Claude

**Your plugins:** Litigation Legal plugin

**Your tools:** CoCounsel Legal (Thomson Reuters) Microsoft 365 iManage

**Your folder:** Research

Research questions come back as a structured, cited memo in your house format. Your review starts at checking the authorities, not finding them.
