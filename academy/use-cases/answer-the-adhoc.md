---
title: "Answer the ad-hoc data question"
source_url: https://academy.claude.com/use-cases/answer-the-adhoc
description: "The query, the chart, and the plain-English answer."
---

# Answer the ad-hoc data question

## Set up

### Try a plugin

The Data plugin ships with `/write-query` and other warehouse-and-BI skills as a starting point, already structured to read a data model and write queries against it. If your admin manages plugins and it's not available yet, skip this step. The prompt below works without it.

**[Data](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=data):** Skills for SQL generation, table profiling, dashboards, and charts

- **`/write-query`:** Write SQL for your warehouse's dialect from a plain-language question, then offer to run it
- **`/explore-data`:** Profile a table and summarize what's in it

*[The first 2 of 9 skills]*

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- **[Databricks](https://claude.ai/desktop/directory/databricks):** Read the semantic layer and run SQL against the lakehouse so the answer comes with the query.
- **[Microsoft 365](https://claude.ai/desktop/directory/microsoft-365):** Pull the stakeholder's question from Teams or email and write the answer back as a reply.
- **[Snowflake](https://claude.ai/desktop/directory/snowflake) (optional):** Query the warehouse directly when the answer isn't in the semantic model yet.

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (your schema export or dbt models, your metrics library, your data dictionary) into one folder and [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads the model from there and writes the SQL, the result table, and the answer memo back to it. If you field ad-hoc questions regularly, [create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from that folder so your naming conventions and certified-metric list stay attached.

- Analytics / EMEA-margin-question
- finance-schema.sql Apr 22, 2026 312 KB
- metrics-library.md Mar 30, 2026 18 KB
- data-dictionary.xlsx Feb 14, 2026 62 KB

In Cowork’s chat bar: Analytics / EMEA-margin-question

## The prompt

### Copy this into Claude

> Here's the question from the business: "Why is gross margin down in EMEA this quarter?" Write the SQL to answer it, run it against the warehouse, and tell me what's driving the move. Then give me the chart spec to add to the dashboard so nobody has to ask again.

### Why this works

- *Prompt:* **Paste the question verbatim.** Using their exact words keeps the answer aimed at what they asked, in the terms they used.
- *Prompt:* **Ask for what's driving the number.** "What's driving the move" is asking for the breakdown behind the number: which segment, which change, which date.
- *Prompt:* **Ask for a reusable output.** "Chart spec to add to the dashboard" is asking for something the asker can refresh themselves next time.
- *Source:* **Let the working folder supply context.** SQL is written against your tables and your metric names, not invented ones.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

## Make Claude work for you

Tell Claude your own preferences for this task, such as your naming rules and your answer format, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /adhoc-answer.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Run it on every inbound question

The ad-hoc queue never stops. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/adhoc-answer` runs on new questions in your analytics-requests channel and drafts the query and answer before you've even read the message.

> Set up a scheduled task that runs every hour on weekdays: check #analytics-requests in Teams for new questions, run /adhoc-answer on each one, and write the draft answer to Analytics/Inbox/\<thread-id>.md for me to review before it goes back.

> **Scheduled task:** Active
>
> Ad-hoc analytics inbox
>
> Hourly, reads new questions in #analytics-requests, runs `/adhoc-answer` against the warehouse, and writes a draft answer for review.
>
> Every **hour on weekdays**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/adhoc-answer` skill now carries your warehouse model, your certified metrics, and your answer format. Share it so every analyst writes SQL against the same definitions, and the business gets the same number no matter who they ask.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/adhoc-answer`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your model and naming rules baked in, so they don't have to build it again.

## What changes for the analytics queue

Ad-hoc data questions are answered with a working query and explanation drafted together — you review and correct instead of writing SQL from scratch.

You did this for one margin question. The same approach covers cohort retention, funnel conversion, and anomaly checks — each one becomes a skill your team runs the same way.

### Finish it where the file lives

**[Claude for Excel](../../product/claude-for-microsoft-365.md):** Validate the numbers in a workbook
