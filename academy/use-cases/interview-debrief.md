---
title: "Interview debrief synthesis"
source_url: https://academy.claude.com/use-cases/interview-debrief
description: "Where the panel agreed, where they split, what to resolve."
---

# Interview debrief synthesis

## 1. Set up

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- [Google Drive](https://claude.ai/desktop/directory/google-drive-drivemcp)
- [Slack](https://claude.ai/desktop/directory/slack)
- [Microsoft 365](https://claude.ai/desktop/directory/microsoft-365)

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (the scorecard export or pasted feedback, the role's competency rubric, the interview plan) into one folder on your machine, then [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads from the folder and writes the debrief brief back to it. If you run debriefs every week, [create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from the role folder so the rubric and instructions stay attached.

- Hiring / Senior-PM-Growth / debrief
- scorecards-export-ARivera.csv Apr 29, 2026 28 KB
- competency-rubric.pdf Feb 10, 2026 142 KB
- interview-plan.docx Feb 10, 2026 36 KB

In Cowork’s chat bar: Hiring / Senior-PM-Growth / debrief

## 2. The prompt

### Copy this into Claude

> Synthesize the interviewer scorecards into the debrief brief: where the panel converged, where they split, which signals are strong versus anecdotal, which competencies weren't covered, and the three questions to resolve in the debrief. Do not recommend hire or no-hire; that decision belongs to the panel.

### Why this works

- *Prompt:* **State what not to do.** "Do not recommend hire or no-hire" is in the prompt because Claude does not make hiring decisions; the brief organizes the evidence so the people in the room can.
- *Prompt:* **Ask it to weigh the evidence.** Asking which signals are "strong versus anecdotal" forces the brief to weight a pattern across four scorecards differently from one interviewer's aside.
- *Prompt:* **Ask for what's missing.** "Which competencies weren't covered" checks the scorecards against the rubric in the folder so the panel knows where it's deciding without evidence.
- *Source:* **Include your criteria with the data.** The scorecards, the competency rubric, and the interview plan sit in the working folder, so convergence and gaps are measured against the bar you set for this role.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

## 3. Make Claude work for you

Tell Claude your own rules for this task, such as how many interviewers must agree to count as convergence, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /interview-debrief.

Review the skill, take out anything about this candidate (name, scores, interview feedback), and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## 4. Make it repeatable

### Run it when the last scorecard is in

The brief should be waiting before the debrief starts. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/interview-debrief` runs every weekday morning. Give Claude access to the whole Hiring folder, and Claude checks it for candidates with all scorecards submitted and no brief yet, and runs the skill on each.

> Set up a scheduled task for weekdays at 9am: check the hiring folder for candidates with all scorecards in and no brief yet, run /interview-debrief on each, and write the brief to Hiring/\<role>/debrief.

> **Scheduled task:** Active
>
> Debrief brief when scorecards are in
>
> Runs `/interview-debrief` each weekday morning on any candidate with all scorecards in the hiring folder and no brief yet, and writes the brief to that role's debrief folder.
>
> Every **Weekdays at 9am · checks the hiring folder for complete scorecard sets**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## 5. Share with your teammates

Your `/interview-debrief` skill now carries your rubric, your convergence threshold, and the rule that the decision stays with humans. Share it so every hiring manager and recruiter walks into debrief with the same brief, and the panel spends its time on the open questions instead of re-reading scorecards.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/interview-debrief`, select **Share**, and pick your hiring managers and recruiters. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your rubric and guardrails baked in, so they don't have to build it again.

## Going forward

### Now set up in Claude

**Your tools:** Google Drive

**Your folder:** Hiring / Senior-PM-Growth / debrief

Interviewer feedback is organized into one brief before the meeting, so the panel starts from the same summary and uses the time to decide instead of re-reading scorecards.
