---
title: "Open a new role"
source_url: https://academy.claude.com/use-cases/open-new-role
description: "A consistent role spec without the kickoff meeting."
---

# Open a new role

## 1. Set up

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- [Google Drive](https://claude.ai/desktop/directory/google-drive-drivemcp)
- [Slack](https://claude.ai/desktop/directory/slack)
- [Microsoft 365](https://claude.ai/desktop/directory/microsoft-365)

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (your role spec template, the leveling guide, the team charter) into one folder on your machine, then [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads from the folder during the intake and writes the finished spec back to it. If you open roles regularly, [create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from the parent Hiring folder so your templates and instructions stay attached.

- Hiring / Senior-PM-Growth
- role-spec-template.docx Jan 9, 2026 42 KB
- leveling-guide-2026.pdf Feb 2, 2026 318 KB
- growth-team-charter.docx Mar 18, 2026 61 KB

In Cowork’s chat bar: Hiring / Senior-PM-Growth

## 2. The prompt

### Copy this into Claude

> I'm opening a new role on my team. Walk me through the intake: what this person will own, the must-have versus nice-to-have skills, the level and reporting line, and what good looks like at 90 days. Push back where I'm vague. Then write the role spec in our standard format and list what's still open for the recruiter.

### Why this works

- *Prompt:* **Ask to be interviewed before it drafts.** "Walk me through the intake" makes the conversation the deliverable, so the spec is built from your answers rather than guessed from a job title.
- *Prompt:* **Give permission to push back.** "Push back where I'm vague" gives Claude permission to do what a good recruiter does: notice when "strong communicator" needs to become a testable signal.
- *Prompt:* **List open questions separately.** Asking for "what's still open for the recruiter" keeps undecided comp bands or location flex out of the spec and on a short list for the live sync.
- *Source:* **Put your templates in the working folder.** Your spec template and leveling guide sit in the working folder, so "our standard format" and the level definition mean the same thing for every manager who runs this.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

## 3. Make Claude work for you

Tell Claude your own rules for this task, such as your intake questions and how you apply your leveling guide, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /role-intake.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## 4. Make it repeatable

### Run it whenever a headcount is approved

When a new role is approved, the intake should be waiting for the hiring manager. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/role-intake` runs each weekday morning in any new role folder you add under Hiring.

> Set up a scheduled task for weekdays at 9am: check Hiring for any new subfolder, run /role-intake in each one, and save the intake questions there so the intake is ready to start.

> **Scheduled task:** Active
>
> New role intake
>
> Runs `/role-intake` in every new subfolder under Hiring and writes the intake questions to that role's folder.
>
> Every **Weekdays at 9am**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## 5. Share with your teammates

Your `/role-intake` skill now carries your intake questions, your leveling guide, and your spec template. Share it so every hiring manager runs the same intake, and recruiting receives a complete spec before the first call instead of after it.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/role-intake`, select **Share**, and pick your hiring managers. For your whole organization, open the skill and select **Publish to org**, if your admin allows. Your teammates get the skill with your intake and templates baked in, so they don't have to build it again.

## Going forward

### Now set up in Claude

**Your tools:** Google Drive

**Your folder:** Hiring

Every role you open gets the same structured intake and a complete spec in your standard format, with open questions listed for the recruiter — ready before the first call.
