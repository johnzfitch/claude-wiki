---
title: "Engagement survey to action plan"
source_url: https://academy.claude.com/use-cases/engagement-survey-themes
description: "Top themes, supporting quotes, and a 30-day action plan."
---

# Engagement survey to action plan

## Set up

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- **[Slack](https://claude.ai/desktop/directory/slack) (optional):** Read the open-ended responses dropped in the survey channel so nothing handwritten gets missed.
- **[Gusto](https://claude.ai/desktop/directory/gusto):** Pull headcount and team structure so themes break down by org, tenure, and manager.
- [Google Drive](https://claude.ai/desktop/directory/google-drive-drivemcp)

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (the raw survey CSV, the org roster for segmentation, last cycle's brief) into one folder on your machine, then [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads from the folder and writes the People brief and action plan back to it. If you run engagement each quarter, [create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from the parent People folder so prior cycles and your anonymization rules stay attached.

- People / engagement-Q2
- engagement-q2-export.csv Apr 20, 2026 612 KB
- org-roster-apr.csv Apr 1, 2026 34 KB
- q1-people-brief.docx Jan 28, 2026 52 KB

In Cowork’s chat bar: People / engagement-Q2

## The prompt

### Copy this into Claude

> Theme the open-text survey responses, segment by team and tenure where the data allows, and separate loud-minority comments from broad signal. Output a one-page People brief: the top three themes, two or three supporting quotes per theme, and a draft 30-day action plan for each. Never attribute a quote to an individual.

### Why this works

- *Prompt:* **State the privacy rule explicitly.** "Never attribute a quote to an individual" tells Claude to leave names off quotes. A colleague may still recognize who wrote one, so read each quote before you share the brief.
- *Prompt:* **Say how to weight the responses.** "Loud-minority from broad signal" tells Claude to weight a theme by how many distinct respondents raised it, not how forcefully a few wrote about it.
- *Prompt:* **Ask for an action per theme.** Asking for "a draft 30-day action plan for each" turns the readout into something a leader can commit to in the meeting, not a finding to file.
- *Source:* **Let the working folder supply context.** The raw export and the org roster sit in the working folder, so team and tenure cuts come from your real structure and the brief is saved next to the source data.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

## Make Claude work for you

Tell Claude your own standards for this task, such as your anonymization rules and your segment thresholds (the smallest group you report on). Then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /survey-brief.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Run it every survey cycle

Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/survey-brief` runs against the newest export and writes the brief and action plan to that quarter's folder.

> Set up a scheduled task for every Monday at 9am: if a new export is in People/engagement-\<quarter>, run /survey-brief against it and write the People brief and action plan to that folder.

> **Scheduled task:** Active
>
> Engagement survey brief
>
> Runs `/survey-brief` on the newest export in the People folder and writes the one-page brief and 30-day action plans to that quarter's folder.
>
> Every **Monday at 9:00am**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/survey-brief` skill now carries your anonymization rules, your segment thresholds, and your action-plan format. Share it so HRBPs across the org produce the same shape of brief, and leaders see consistent readouts whether the survey ran in Lattice, CultureAmp, or a Google Form.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/survey-brief`, select **Share**, and pick your People partners. For your whole organization, open the skill and select **Publish to org**, if your admin allows. Your teammates get the skill with your privacy rules and format baked in, so they don't have to build it again.

## Going forward

### Now set up in Claude

**Your tools:** Google Drive

**Your folder:** People / engagement-Q2

Open-text survey responses are themed, segmented, and written up in a one-page brief with unattributed quotes and a draft action plan for each theme, ready to act on instead of compile.

You did this for one engagement survey. The same approach works for exit-interview notes, onboarding feedback, and pulse-survey comments — each one becomes a skill your team runs the same way.
