---
title: "NDA triage at scale"
source_url: https://academy.claude.com/use-cases/nda-review
description: "Standard NDAs cleared for signature; only exceptions go to counsel."
---

# NDA triage at scale

## Set up

### Try a plugin

The Commercial Legal plugin ships with `/review` and other commercial-contracting skills as a starting point, already structured to screen an NDA against your playbook and sort it green, yellow, or red so standard paper splits from the exceptions. It's one of twelve practice-area plugins for legal teams. If your admin manages plugins and it's not available yet, skip this step. The prompt below works without it.

**[Commercial Legal](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fclaude-for-legal&plugin=commercial-legal):** Reviews vendor agreements, NDAs, and SaaS subscriptions against your sales-side or purchasing-side playbook, tracks renewals and cancel-by deadlines before they’re missed, routes escalations to the right approver, and translates reviews into summaries business stakeholders will actually read.

- **`/review`:** Review a vendor agreement, NDA, or SaaS subscription against your playbook.
- **`/stakeholder-summary`:** Translate a contract review into a summary the business stakeholder will actually read.
- **`/cold-start-interview`:** Run the cold-start interview to learn your commercial contracts practice and write your team practice profile.

*[The first 3 of 9 skills]*

> **First run**
>
> Commercial Legal comes from Anthropic's Legal marketplace, which has to be added once under **Browse Anthropic sources**. On a Team or Enterprise plan an admin does that from the organization's plugin settings (it then shows up for everyone); on an individual plan you can do it yourself. If **Add** doesn't take you straight to the plugin, that's usually the missing step. Once you've added Commercial Legal, run `/cold-start-interview` (a two-minute quick start on sensible defaults, or ten-plus minutes with your real documents) so the plugin learns your playbook. Every other skill reads from that. The full pass, with your NDA positions in it, is what lets `/review` clear standard paper to green.

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- [Google Drive](https://claude.ai/desktop/directory/google-drive-drivemcp)
- [Microsoft 365](https://claude.ai/desktop/directory/microsoft-365)
- [Docusign](https://claude.ai/desktop/directory/docusign) (optional)

### Set the working folder

Put your standard mutual template and your NDA playbook in one folder on your machine, then in the Claude desktop app choose [**Add folder**](../tutorials/navigating-the-claude-desktop-app.md#folders) and select it. [Save it as a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) so your playbook and template are loaded once and every inbound NDA runs against the same project knowledge — Claude reads from the folder and writes the triage card back to it.

> **Just want to try it once first?** Skip the project — choose **Add folder** for a one-off folder with a single NDA and your playbook, then jump to the prompt below.

- NDAs / Intake
- mutual-nda-northwind.docx Apr 24, 2026 64 KB
- nda-playbook.pdf Jan 6, 2026 318 KB
- standard-mutual-nda.docx Nov 20, 2025 48 KB

In Cowork’s chat bar: NDAs / Intake

## The prompt

### Copy this into Claude

> Triage this NDA against our NDA playbook. For each criterion in the playbook, mark whether this paper meets our standard. If everything passes, mark it cleared for signature so I can send it. If anything is off-standard, list only the exceptions with a one-line reason each so counsel reviews just those.

### Why this works

- *Prompt:* **Check against your playbook.** "Each criterion in the playbook" turns triage into your team's fixed checklist, so every NDA is screened the same way against positions you've already taken.
- *Prompt:* **Define the two outcomes.** "Mark it cleared for signature" or "list only the exceptions" gives Claude a binary decision to make.
- *Prompt:* **Set a length limit.** "One-line reason each" means the exception list is a scan, not a memo, so counsel opens the file already knowing which clause to go to.
- *Source:* **Let the working folder supply context.** Your mutual template and NDA playbook sit in the working folder, so "our standard" means your positions on term, law, and carve-outs, not a generic checklist.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

## Make Claude work for you

Tell Claude your own rules for this task, such as your approved jurisdictions and your escalation triggers, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /nda-intake.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Run it on every new NDA

NDAs arrive throughout the day. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and Claude checks NDAs/Intake each weekday morning and runs `/nda-intake` on any new files before your day starts.

> Set up a scheduled task for weekdays at 9am: run /nda-intake on every file in NDAs/Intake that wasn't there on the last run. Move cleared NDAs to NDAs/Intake/Processed, ready for me to send for signature. For anything with exceptions, write the triage card to NDAs/Intake/Exceptions and draft a message with the list so I can review it and send it to counsel.

> **Scheduled task:** Active
>
> NDA intake triage
>
> Each weekday morning, runs `/nda-intake` on files added to NDAs/Intake since the last run. Cleared paper moves to NDAs/Intake/Processed, ready for you to send for signature; exceptions get a triage card in NDAs/Intake/Exceptions and a draft message for counsel that you review and send.
>
> Every **weekday at 9:00 AM — checks NDAs/Intake for new files**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/nda-intake` skill now carries your full playbook checklist, your approved jurisdictions, and your escalation triggers. Share it so every requester and paralegal screens NDAs the same way, and counsel only sees the paper that actually needs them.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/nda-intake`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. Your teammates get the skill with your checklist and escalation triggers built in, so they don't have to build it again; each teammate who uses the plugin still runs `/cold-start-interview` the first time, pointed at the same playbook, because the plugin keeps its setup per person.

## Going forward

### Now set up in Claude

**Your plugins:** Commercial Legal plugin

**Your tools:** Google Drive Microsoft 365 Docusign

**Your folder:** NDAs/Intake

Each incoming NDA is screened against your playbook, with non-standard terms listed and everything else cleared for signature — review starts at the exceptions, not the full document.
