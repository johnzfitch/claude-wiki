---
title: "Use case library"
source_url: https://claude.com/docs/claude-tag/users/use-cases
description: "Shapes of work teams hand Claude Tag in Slack, each with prompts to paste. See triage, catch-up, docs and tickets, project tracking, data, deals, monitoring, and bug fixes."
updated: 2026-12-04
---

# Use case library

Each use case below links to a page with prompts to paste, what it needs connected, and how to set it up to [run on a schedule or watch the channel](proactivity.md) instead of asking each time.

> [!NOTE]
> If typing `@Claude` doesn't show **Claude** with an **APP** badge, the Claude app isn't installed in your Slack workspace; ask your Slack admin to install it. If the mention sends but Claude doesn't reply, ask your Claude organization admin to enable Claude Tag for the channel and send them the [setup guide](../admins/setup-overview.md).

## All use cases

| Use case | Who it's for | What Claude does | Connections needed |
| :--- | :--- | :--- | :--- |
| [Catch up](use-cases/catch-up.md) | Anyone | Summarizes a thread, a channel, or what's waiting on you | Nothing |
| [Work from your own channel](use-cases/your-own-channel.md) | Anyone | Answers scratch questions, digests channels you don't follow, and chases what you said you'd do | Nothing (issue tracker or GitHub optional) |
| [Triage requests](use-cases/triage-requests.md) | Support, ops, IT, any intake channel | Answers what it can, flags duplicates, routes the rest, rolls up themes | Nothing (issue tracker optional for filing) |
| [Turn threads into docs and tickets](use-cases/create-artifacts.md) | Anyone | Produces a decision doc, status memo, ticket, send-ready reply, or hosted web page from a discussion | Nothing (Drive or issue tracker optional) |
| [Track projects and chase approvals](use-cases/track-projects.md) | PMs, leads, anyone running a project channel | Posts standing status digests; follows up on stalled sign-offs | Nothing (issue tracker optional) |
| [Find answers in your docs](use-cases/find-answers.md) | Anyone | Looks up policies, runbooks, prior decisions; replies with the source | Google Drive, Notion, or Confluence |
| [Review documents against a checklist](use-cases/review-documents.md) | Ops, compliance, anyone reviewing against criteria | Checks documents in a connected tool against a checklist or policy; posts findings per item | Google Drive, Notion, or Confluence |
| [Answer data questions](use-cases/answer-data-questions.md) | Analysts, data-adjacent teams | Runs warehouse queries, returns charts; or charts from Slack history alone | BigQuery, Snowflake, or Redshift (charts from Slack need none) |
| [Fix bugs](use-cases/fix-bugs.md) | Engineering | Reproduces the bug, opens a draft PR, follows CI to green | GitHub (Datadog, Sentry optional) |
| [Work with GitHub](use-cases/work-with-github.md) | Engineering, anyone with repository questions | Answers repository questions in-thread, watches pull requests for you, turns postponed chores into draft PRs | GitHub |
| [Watch monitors and alerts](use-cases/watch-monitors.md) | On-call, SRE | Checks dashboards on a schedule; investigates alerts before anyone asks | Datadog, Sentry, or PagerDuty |
| [Pull deal and account state](use-cases/pull-deal-state.md) | Sales, customer success | Answers account questions in-thread; pre-call briefs; weekly pipeline digest | Salesforce, HubSpot, or Gong |
| [Claude Tag for marketing teams](use-cases/marketing-team.md) | Marketing | Answers policy questions from team docs, drafts from campaign threads, checks lead state, posts a weekly metrics digest | HubSpot or Salesforce, plus Google Drive, Notion, or Confluence; BigQuery or Snowflake for the metrics digest (varies by recipe) |

## Use cases by connection

A connection is a tool an admin linked for the channel. Each one adds a category of work; ask `@Claude what can you access from this channel?` to see which your channel has.

| Connection | Examples | What it adds |
| :--- | :--- | :--- |
| Knowledge and docs | Google Drive, Notion, Confluence | [Find answers in your docs](use-cases/find-answers.md) |
| Issue tracking | Linear, Jira, Asana | [Turn threads into tickets](use-cases/create-artifacts.md), [track projects](use-cases/track-projects.md) |
| Data warehouse | BigQuery, Snowflake | [Answer data questions](use-cases/answer-data-questions.md) with charts |
| Go-to-market | Salesforce, HubSpot, Gong | [Pull deal and account state](use-cases/pull-deal-state.md) |
| Monitoring | Datadog, Sentry, PagerDuty | [Watch monitors and alerts](use-cases/watch-monitors.md) |
| Code | GitHub | [Fix bugs](use-cases/fix-bugs.md), open pull requests, follow CI |

If a connection your work needs is missing, an admin can [add it](../admins/add-connections.md).

## Related resources

* [Prompt library](prompt-library.md): the prompts from every entry, plus the operational ones, on one page
* [Good habits](good-habits.md): make any of these reliable
* [Set up routines](proactivity.md): turn any entry into a scheduled job
