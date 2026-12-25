---
title: "Getting started with Claude for finance"
source_url: https://academy.claude.com/tutorials/getting-started-with-claude-for-finance
description: "What Claude can do for finance teams, how to set it up with your data and templates, and how to try a first task with your team."
---

# Getting started with Claude for finance

Finance teams spend much of their time gathering numbers, explaining them, and getting them reviewed. A lot of that work comes back on a regular schedule.

Claude can help with each of those steps. It can work from your own data and templates, draft the explanation, and point to its sources so a reviewer can check them. With your sources connected, you can finish the work with your team and set up the parts that repeat.

## What Claude can do in your finance work

After you give Claude access to your finance tools and work, it can help you create:

- **Reports and commentary from your own numbers:** such as variance commentary, a board update, or a budget summary, as a doc, slides, or a dashboard.
- **Drafts your team can finish together:** a reviewer can edit the work directly or leave a comment asking Claude to make the change.
- **Work that follows your templates and rules:** a project can hold your files and instructions, such as a reporting template or an account mapping.
- **Recurring work, ready on time:** such as a flash report after close or a weekly cash summary, saved as a skill or run on a schedule.

## 1. Get set up once

After setup, chats in your finance project start from your ledger exports and templates, without you pasting anything in.

### Connect your ledger and your files

A connector gives Claude access to a tool your team already uses, such as your ledger. Claude can then look up the numbers it needs, so you don’t have to export and upload them first.

- **Add connectors:** connect your ledger first, then the place where your workbooks and templates are stored.
- **Permissions:** in each connected tool, Claude works through your account, so it has the same access you do.
- **Approvals:** depending on your permission setting, Claude asks for your approval before an action such as changing a record. Scheduled tasks have their own approval mode, and a new one may be set to act without asking. After you create one, open it and check its mode.

- **[NetSuite](https://claude.ai/directory/netsuite):** GL detail, balances, and budget lines for close and variance questions.
- **[Ramp](https://claude.ai/directory/ramp):** Your Ramp spend data, for a closer look at a variance.
- **[Microsoft 365](https://claude.ai/directory/microsoft-365):** Workbooks, templates, and past commentary in SharePoint or OneDrive.
- **[Snowflake](https://claude.ai/directory/snowflake):** Actuals and budget tables, if finance reports from a data warehouse.

If your books are in QuickBooks, Xero, or another system, [browse all finance connectors](https://claude.ai/directory/department-finance).

### Add the Finance plugin

The Finance plugin gives Claude a method for variance analysis, reconciliation, journal entries, and other close tasks before you’ve written any instructions. Each method is a skill, a written procedure Claude follows for one task. Once you’ve added it, you can use these skills in any chat by typing / and the skill’s name. You can also [customize the plugin](how-to-customize-plugins-in-cowork.md) so its skills follow your team’s process.

**[Finance](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=finance):** Streamline finance and accounting workflows, from journal entries and reconciliation to financial statements and variance analysis. Speed up audit prep, month-end close, and keeping your books clean.

- **`/variance-analysis`:** Decompose financial variances into drivers with narrative explanations and waterfall analysis.
- **`/reconciliation`:** Reconcile accounts by comparing GL balances to subledgers, bank statements, or third-party data.

*[The first 2 of 5 skills]*

### Create a Variance review project

A project keeps the files and instructions you reuse in one place, and each chat you start there uses them. The example below is a project for monthly variance commentary. You could also make one for board reporting or the annual budget.

1. Open [**Projects**](https://claude.ai/projects) and click **New project**.
2. Name the project. If you see a **Project coordinator** switch, make sure it’s off so you can share the project with your team. Then click **Create project**.
3. Add your own versions of the files shown below, or the closest files you have. Last month’s approved commentary is there as an example of your format. Copy the instructions below into your project’s instructions, and change the details to match your team.
4. After each close, add that month’s budget-vs-actuals export, with its transaction detail.
5. From now on, start new chats about variance commentary in this project.

[Share the project](../../help/team-features/manage-project-visibility-and-sharing.md) with financial planning and analysis (FP&A) so analysts work from the same template, mapping, and threshold. Sharing needs a Team or Enterprise plan. Give **Can edit** to whoever owns those files and **Can view** to everyone else, because editors can also change who has access. Everyone you share it with can open its files, so leave out payroll detail and anything else they shouldn’t see.

Variance review

- Instructions

  Use only numbers from the files in this project or from our connected ledger, and give the export row or account for each figure. A variance is material when it is over 10% or $10,000. A positive variance on an expense line is unfavorable. Follow the order in commentary-template.docx.

  If something you need isn’t available, say so instead of estimating. Do not post anything to the ledger, and do not give tax or audit advice.

- Files 4 files
  - commentary-template.docx
  - account-mapping.xlsx
  - february-commentary-approved.docx
  - march-budget-vs-actuals.xlsx

> **On Team and Enterprise plans**
>
> Your admin chooses which connectors and plugins members can add, and can turn off features such as skills, sharing, or dashboards. If something on this page is missing for you, ask your admin first. The doc and slides below need only your project files, so you can start while you wait.

## 2. Try it on a real task

In your Variance review project, with your ledger connected and your templates added, Claude has the context it needs to work on your finance tasks.

A good first task can draw on these sources and be something you can easily check. For instance, after a month closes, you may need to explain the variances for a cost center. Try it on a month you’ve already closed, where you know the reason for each variance. Leave that month’s approved commentary out of the project for this test.

Open a chat in the project and send a message like this one. Change the month, cost center, and threshold to match yours.

> **Who it’s for, in what form**
>
> Draft the March variance commentary for Commercial operations, cost center 410. Our controller reviews it before Thursday’s staff meeting. Make it a doc I can share with the controller to edit.
>
> **Sources to use and cite**
>
> Build it from the budget-vs-actuals export in this project, in the order of our commentary template. Explain every variance over 10% or $10,000, and cite the export row for each figure.
>
> **Assumptions and gaps**
>
> Where the data doesn’t explain a variance, or the budget owner still has to confirm something, mark it “To confirm” instead of filling it in. List the assumptions you made at the end.

To get the same numbers as slides or a dashboard, change the sentence that asks for a doc. For a dashboard, also name your ledger as the source in place of the export.

- **Doc:** choose a doc when a reviewer, such as your controller, will read the explanation closely and edit it.
- **Slides:** choose slides when you will present the numbers.
- **Dashboard:** choose a dashboard when the team checks the numbers through the close.

**Doc**

*[Interactive exercise: March variance commentary as a Claude doc]*

**Slides**

> Make it five slides I can present at Thursday’s staff meeting.

*[Interactive exercise: March variance review as Claude slides]*

**Dashboard**

> Make it a dashboard the FP&A team can open, built on our connected ledger data so it stays current.

*[Interactive exercise: March budget against actuals as a Claude dashboard]*

> **Working in Excel or PowerPoint**
>
> Add [Claude for Excel](../../claude-apps/office-agents/excel.md) or [Claude for PowerPoint](../../claude-apps/office-agents/powerpoint.md) to use Claude inside your files.

### Read and evaluate the commentary

Once Claude gives you a result, read and evaluate it before you use or share it. Ask Claude to cite its sources, so you can trace each point. Ask it to state its assumptions, so you can see where context may be missing. The message above asks for both.

Check the result in this order:

1. Match the total to the export before you read any explanation. If the two differ, ask Claude which rows it added up.
2. Compare each figure with the row it cites.
3. Compare each explanation with the reason you already know.

When something is wrong, tell Claude in the same chat and ask it to correct the commentary.

Anthropic’s [AI Fluency course](https://academy.claude.com/courses/ai-fluency-framework-foundations) calls this kind of evaluation discernment. You and your reviewer, such as your controller, sign off on the commentary.

### Share the commentary with your team

Using Claude Docs, you can share and edit the commentary with your team directly in Claude. Other people can’t open the doc until you share it.

Once the figures match, click **Share** and give edit access to a reviewer, such as your controller. They can rewrite a line, or leave a comment for Claude with **Send to Claude** checked.

You share slides or a dashboard the same way. By default, a shared dashboard loads its data through each person’s own connections, so they need the ledger connected too. If your organization allows [live sharing](../../help/features/get-started-with-claude-data.md) (beta) and you turn it on, everyone who can open the dashboard sees results from your connection, even without access to the ledger. That includes people who get access later. They can see everything a shared query returns, including data that isn’t on the page. They can also change a query’s parameters, and it still runs with your access. Check each chart’s query before you turn on live sharing.

*[Interactive exercise: A controller and Claude finish the shared commentary]*

The examples on this page use fictional companies, people, and figures.

## 3. Keep what worked for next time

Save the request as a skill, then put it on a schedule so a draft is ready after each close.

### Turn the request into a skill

A skill lets you run the same request for any cost center.

1. In the same chat, send a message like this one. It turns your conversation into a repeatable skill called variance-commentary.
2. Save the skill when Claude finishes. If skills are off for you, keep your first message and reuse it instead.
3. Test it once. In a new chat in the project, type /variance-commentary with the same cost center and month, and compare the two drafts.
4. After the next close, add the new export and run the skill again.

> Save this request as a skill called variance-commentary. It should ask which cost center, month, and export to use, and keep the rest of this request as it is. It should not send or post anything.

/variance-commentary

1. Ask which cost center, month, and export to use.
2. Explain every variance over 10% or $10,000, and cite the export row for each figure.
3. Mark open items “To confirm,” and list assumptions at the end.
4. Do not send or post anything.

### Run the skill on a schedule

For tasks you do on a regular schedule, such as variance commentary or a flash report, you can have Claude run them as [scheduled tasks](../../help/cowork/schedule-recurring-tasks-claude-cowork.md). This one runs **the variance-commentary skill from the last step** on weekdays, when it finds a new export. Check each draft against its export before you share it.

Scheduled tasks run when no one is watching, and our [safety guidance](../../help/cowork/use-claude-cowork-safely.md) says not to schedule tasks that access sensitive files. Use this one only if your team doesn’t treat this export as sensitive. Otherwise, run /variance-commentary yourself after close.

To set it up, describe the task and how often it should run. Review what Claude proposes, then click **Schedule**. If Claude doesn’t propose a schedule, click **Open Scheduled** below, then **New task**, then **Create with Claude**. If a connector tool needs your approval during a run, the run may wait for your answer or finish without that tool. Change the folder and file names in the example to ones Claude can open through your connectors.

Scheduled

Post-close variance commentary

If a budget-vs-actuals export was added to the Close folder in SharePoint since 8:00 AM on the previous weekday, **run /variance-commentary** for cost center 410 and the month it covers, using that export. Make the draft a doc, in the order of commentary-template.docx. Do not send or post anything.

Active · Weekdays at 8:00 AM

### Share the skill with FP&A

A skill packages your process, so others can run it on their own cost centers and get commentary in the same format.

- **To share it:** on Team and Enterprise plans, you can share the skill unless sharing is off for your organization.
- **What colleagues can do:** they can turn on and run a [shared skill](../../help/features/use-skills-in-claude.md) but can’t change it.

## 4. Where to go next

- [**Validate a revenue model with Claude for Excel**](excel-accounting-revenue-model.md): a video walkthrough inside the workbook.
- [**Explain a variance**](../use-cases/explain-a-variance.md): the task on this page, run with the Finance plugin’s variance skill.
- [**Reconcile transactions across your accounts**](../use-cases/reconcile-transactions-across-accounts.md): bank exports matched to ledger files, with the discrepancies listed for review.
