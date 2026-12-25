---
title: "Getting started with Claude for HR"
source_url: https://academy.claude.com/tutorials/getting-started-with-claude-for-hr
description: "What Claude can do for HR teams, how to set it up with your policies and tools, and how to try a first task with your team."
---

# Getting started with Claude for HR

HR work applies the same policies and processes to many different people, and much of it is written work that has to be consistent from one person to the next. Claude can work from your own sources and follow the way your team does each task.

- **Get set up once:** connectors to the apps you use, a project for your handbook and templates, and a set of HR skills.
- **Try a real task:** a document you draft with Claude and finish with your team.
- **Keep what worked for next time:** a skill your team can run again.

Decisions about people stay with you.

## What Claude can do in your HR work

After you give Claude access to your HR tools and work, it can help you create:

- **Documents and decks from your own templates:** such as an onboarding plan, a policy update, or a leadership readout.
- **Drafts you can finish with the people involved:** a manager can edit the doc directly or leave a comment asking Claude to make the change.
- **Work that follows your policies and templates:** a project can hold your files and instructions, such as your handbook and onboarding template.
- **Routine requests, saved for next time:** such as a plan for each new hire or a quarterly survey readout, saved as a skill your team can run.

## 1. Get set up once

Setup takes a few minutes. Afterward, chats in your HR project start from your handbook and templates.

### Connect Google Drive or Microsoft 365

A connector gives Claude access to a tool your team already uses, such as Google Drive. Claude can then search and read your policies and templates there, with the same permissions you have, so you don’t have to upload each file. Depending on your permission setting, Claude asks for your approval before an action such as changing a record. You can also [browse all HR connectors](https://claude.ai/directory/department-hr).

- **[Google Drive](https://claude.ai/directory/google-drive-drivemcp):** The handbook, its addenda, and your onboarding template in Drive.
- **[Microsoft 365](https://claude.ai/directory/microsoft-365):** The same, if your policy library is in SharePoint or OneDrive.
- **[Gusto](https://claude.ai/directory/gusto):** Headcount and people data for reports.
- **[BambooHR](https://claude.ai/directory/bamboohr):** Employee records, time off, and reports.

### Create a People team project

A project keeps the files and instructions you reuse in one place, and each chat you start there uses them. The example below is a project for your employee handbook. You could also make one for onboarding, a review cycle, or benefits enrollment.

1. Open [**Projects**](https://claude.ai/projects) and click **New project**.
2. Name the project. If you see a **Project coordinator** switch, make sure it’s off so you can share the project with your team. Then click **Create project**.
3. Add your own versions of the files shown below, or the closest files you have. Copy the instructions below into your project’s instructions, and change the details to match your team.
4. From now on, start new chats about HR work in this project.

On Team and Enterprise plans you can [share the project](../../help/team-features/manage-project-visibility-and-sharing.md) with your People partners, so everyone works from the same handbook and the same rules. Other members can’t see your chats in the project unless you share them. They can open its files, so leave out pay, health, and performance details about a person.

People team handbook

- Instructions

  Answer only from the documents in this project. Quote the section you used, with its heading. Say which employee group and location each answer applies to, and say plainly when the documents don’t cover something.

  Keep the policy’s own wording on entitlements (“may,” “up to”). Do not recommend a decision about a person.

- Files 4 files
  - employee-handbook-2026.pdf
  - uk-and-california-leave-addenda.pdf
  - onboarding-plan-template.docx
  - hiring-manager-notes.docx

### Add the Human Resources plugin

A skill is a saved set of instructions for one task, such as your onboarding checklist. The Human Resources plugin adds a set of HR skills at once. Once you’ve added it, you can use these skills in any chat by typing / and the skill’s name. You can also [customize the plugin](how-to-customize-plugins-in-cowork.md) so its skills follow your team’s process.

**[Human Resources](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=human-resources):** Streamline people operations: recruiting, onboarding, performance reviews, compensation analysis, and policy guidance.

- **`/policy-lookup`:** Find and explain company policies in plain language.
- **`/onboarding`:** Generate an onboarding checklist and first-week plan for a new hire.

*[The first 2 of 9 skills]*

> **On Team and Enterprise plans**
>
> Your admin chooses which connectors and plugins members can add, and can turn off features such as skills or sharing. If something on this page is missing for you, ask your admin first. The first task needs only your project files, so you can start while you wait.

## 2. Try it on a real task

A good first task can be one you’ve done several times before, so you know what a good result looks like. For instance, when someone joins, you may need to build a first-week plan from your onboarding template and the hiring manager’s notes. The hiring manager will work from the plan, so try asking for a doc.

Open a chat in the project and send a message like this one. Change the role, location, and date to match your next hire or a recent one.

> **Who it’s for, in what form**
>
> Draft the first-week plan for our new Senior Data Engineer, who starts in London on Monday 21 September. Make it a doc I can share with the hiring manager to edit.
>
> **Sources to use and cite**
>
> Build it from our onboarding template and the hiring manager’s notes in this project, and use the leave addendum for London. Only name systems and people that appear in those files, and cite the files you used.
>
> **Assumptions and gaps**
>
> List any assumptions you made at the end. Where something is missing or the hiring manager still has to confirm it, say so in the plan instead of filling it in.

The plan opens beside the chat as a doc you can edit.

*[Interactive exercise: A first-week plan as a Claude doc]*

### Read and evaluate the plan

Once Claude gives you a result, read and evaluate it before you use or share it. Ask Claude to cite its sources, so you can trace each point. Ask it to state its assumptions, so you can see where context may be missing. The message above asks for both.

Check the result in this order:

1. Open each file the plan cites, and confirm that the dates, names, and systems match.
2. Check that the plan uses the leave addendum for the hire’s location.
3. Compare it with a plan you wrote for an earlier hire.
4. Ask the hiring manager about each item marked “to confirm.”

When something is wrong, tell Claude in the same chat and ask it to correct the plan.

Anthropic’s [AI Fluency course](https://academy.claude.com/courses/ai-fluency-framework-foundations) calls this kind of evaluation discernment. It helps you keep a high standard for work that affects people, and understand the plan well enough to explain it. Claude can prepare what a decision needs, and decisions about people stay with you.

### Share the plan with your team

Using [Claude Docs](../../help/features/get-started-with-claude-docs.md), you can share and edit with your team directly in Claude. Other people can’t open the plan until you share it.

Click **Share**, add others, such as the hiring manager, and give them edit access. They can edit the plan or leave a comment. To ask Claude for a change, reply to the comment with **Send to Claude** checked. Claude can then make the edit in the doc.

*[Interactive exercise: A hiring manager and Claude edit the shared plan]*

The examples on this page use fictional companies, people, and figures.

## 3. Keep what worked for next time

The next hire needs the same plan with different details, so save the request as a skill.

### Save the request as a skill

1. In the same chat, send a message like this one. It turns your conversation into a repeatable skill called first-week-plan.
2. Save the skill when Claude finishes. If skills are off for you, keep your first message and reuse it instead.
3. Test it once. In a new chat in the project, type /first-week-plan with the same details, and compare the two plans.
4. For the next hire, replace the manager’s notes in the project, then type /first-week-plan and the details.

> Turn this request into a skill called first-week-plan. It should ask for the new hire’s name, role, location, and start date, build the plan from our onboarding template, the hiring manager’s notes, and the leave addendum for that location, mark anything still to confirm, cite the files it used, and list assumptions at the end. It should not send invitations or messages.

**/first-week-plan:** Draft a new hire’s first-week plan from the team template.

1. Ask for the new hire’s name, role, location, and start date.
2. Build the plan from the onboarding template, the hiring manager’s notes, and the leave addendum for that location.
3. Mark anything still to confirm, cite the files used, and list assumptions at the end.
4. Create the plan as a doc. Do not send invitations or messages.

### Share the skill with your team

On Team and Enterprise plans, unless skill sharing is off for your organization, you can [share a skill](../../help/features/use-skills-in-claude.md) with others, such as your People partners, or publish it to your organization if your admin allows it. Partners who have the skill turned on can produce the plan the same way.

## 4. Where to go next

- [**Turn engagement survey comments into themes and an action plan**](../use-cases/engagement-survey-themes.md): each theme is listed with a few quotes that support it, so you can check it against the export.
- [**Plan headcount with Claude for Excel**](claude-excel-hr-headcount-planning.md): a walkthrough inside a headcount workbook, through to what-if scenarios.

> **Working in Word or Excel**
>
> Add [Claude for Word](../../claude-apps/office-agents/word.md) or [Claude for Excel](../../claude-apps/office-agents/excel.md) to use Claude inside your files.
