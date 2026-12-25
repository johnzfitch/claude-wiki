---
title: "Triage on-call alerts and diagnose incidents"
source_url: https://academy.claude.com/use-cases/triage-on-call-alerts-and-diagnose-incidents
description: "With proactive replies on in the on-call channel, Claude Tag investigates each paging alert and posts what broke, why and a proposed fix, and the rollback waits for the on-call engineer's yes."
---

# Triage on-call alerts and diagnose incidents

When an alert pages the on-call engineer, the first job is to find out whether it is real and what changed. The engineer reads dashboards, logs and recent deploys before deciding anything, sometimes from a phone at night.

Add Claude Tag to the on-call channel and connect monitoring, paging and the code host. With **[proactive replies](../../claude-apps/claude-tag/users/when-claude-responds.md#turn-automatic-replies-on-or-off)** on, Claude picks up each paging alert that tags it, so no one on the team has to tag it. Give it the job and the runbook once as a **[standing responsibility](../../claude-apps/claude-tag/users/proactivity.md#set-up-standing-work)**, and it posts what broke, why and a proposed fix in the alert's thread. In the thread, **[anyone on the team can reply to correct it](../../claude-apps/claude-tag/concepts/how-it-works.md#reply-in-the-thread-to-steer)**. Claude runs the rollback only after the on-call engineer approves it there. Then it opens the fix as a draft pull request.

## Set up

- **Ask in the right spot:** [The on-call channel](../../claude-apps/claude-tag/concepts/how-it-works.md#team-channels-and-personal-dms). The channel that receives the paging alerts. Post the instruction in the channel itself rather than in a thread, so it applies to every alert from then on.
- **Give Claude the right tools:**
  - **Datadog, Grafana or Sentry, with PagerDuty:** Connected to the channel, so Claude can read dashboards, logs and alert state. Include `@Claude` in the alert integration's message template so each alert reaches Claude without anyone tagging it. If it can't, a person tags Claude in the alert's thread.
  - **GitHub:** Connected with the services' repositories, so Claude can read recent deploys and open the fix as a draft pull request.
  - **Deploy or feature-flag tool:** If connected, Claude can run the runbook's rollback step when the on-call engineer approves. Without it, Claude writes the step out for a person to run.
- **Make sure Claude has the right settings:**
  - **[Respond automatically](../../claude-apps/claude-tag/users/when-claude-responds.md#turn-automatic-replies-on-or-off) is on:** Claude then acts on alerts without an @-mention from a person.

> **Make sure Claude is in the channel:** `/invite @Claude`.
>
> **Check what tools are connected:** `@Claude what can you access from this channel?`
>
> For help, ask your admin or visit our [troubleshooting docs](../../claude-apps/claude-tag/users/troubleshooting.md).

## What to ask Claude, and what it does

Send this once, as a new message in your on-call channel. Claude saves it for the channel and investigates each paging alert that tags it after that. In your own message, say who to mention when something breaks and that Claude waits for a person's approval before a rollback, and link your runbook and owner list if they are not already in the channel.

The alert integration posted the two alerts below one Tuesday morning. Nobody on the team tagged Claude. It replied in the checkout alert's thread and covered both:

> *In #on-call*
>
> **You (sent once, last week):** @Claude remember for this channel: investigate paging alerts. On an incident, post what broke, why, and a proposed fix, and mention whoever is on call. Don't roll anything back until whoever is on call says yes.
>
> **Watchline (6:50 AM):** [Warning] batch-worker-3 disk usage 82% · WL-7730 · not paging · @Claude
>
> **Watchline (6:52 AM):** [Triggered] checkout-api p95 latency above 2s · p95 4.1s (threshold 2s) · error rate 2.4% and climbing · since 6:49 · paging @Sana · @Claude
>
> **Claude:**
>
> Two alerts since 6:50, and one needs action. The batch-worker-3 disk warning is the nightly compaction. It has peaked near 82% every night this week and clears by 7:30, so there is nothing to do. *(batch-worker-3 disk, 7 days)*
>
> Checkout latency is real. p95 on checkout-api went from 0.4s to 4.1s at 6:49, and the error rate is 2.4% and rising. *(checkout-api latency)* Payments owns this service, with Dev as the listed owner. Sana is on call and was paged at 6:52.
>
> **What broke:** checkout calls to tax-service are timing out, and six in ten checkout errors since 6:49 trace to those timeouts. *(checkout error logs)*
>
> **Why:** the 6:41 deploy of tax-service v3.12 halved its connection pool from 40 to 20, so requests queue for a connection under morning traffic. It is the only production change in the hour before the alert. *(tax-service v3.12, pool.ts)*
>
> **Proposed fix:** roll tax-service back to v3.11. That is step 2 of the checkout runbook and needs no checkout-api deploy. *(checkout runbook, step 2)* @Sana, your call. Say yes here and I'll run the rollback step through the deploy connection.

The alert integration includes @Claude in each alert. With Respond automatically on, Claude replied without a person tagging it. It mentioned Sana because the instruction says to mention whoever is on call.

Before approving, open the linked pull request and the latency dashboard and check that the deploy came before the latency rise.

## Follow ups

### Approve the rollback from the thread

Anyone in the alert's thread can answer or correct Claude there ([reply in the thread to steer](../../claude-apps/claude-tag/concepts/how-it-works.md#reply-in-the-thread-to-steer)). When the on-call engineer approves, Claude runs the runbook's rollback step through the channel's deploy connection and confirms the recovery. Later it posts the fix as a draft pull request with an incident summary page.

> *In #on-call, in a thread*
>
> **Sana:** Matches the dashboard. @Claude roll it back, I'm five minutes from a laptop.
>
> **Claude (7:05 AM · updated 7:40 AM):**
>
> Rolled back to v3.11 at 7:05. p95 is under 600ms again and errors are falling; I'll confirm once it holds for 15 minutes. *(checkout-api latency)*
>
> 7:40 update: it has held since 7:06, so you can close INC-240 in PagerDuty when you are ready. I opened a draft PR that restores the pool size. It also adds a load test on connection wait, so a pool change like this fails CI next time. *(#377)* The incident summary for the 9:00 review is below. Dev, the PR is yours to review as the service owner, and it stays a draft until you do.
>
> - **Rolled tax-service back to v3.11**: in the connected deploy tool · runbook step 2 · on Sana's yes
> - **#377 · Restore tax-service pool size; add connection-wait load test** (Draft): fernwood/tax-service · opened by Claude · CI green · linked to this thread
> - **INC-240 · incident summary**: posted in this thread at 7:40 · anyone in the channel can open it; Timeline: 6:41 deploy, 6:49 latency, 7:05 rollback, 7:06 recovered; Cause: connection pool halved in tax-service v3.12; Fix: draft PR #377, owner Dev, in review

### Check the alerting dashboard on a schedule

A [routine](../../claude-apps/claude-tag/users/proactivity.md#alert-investigation-when-a-monitor-fires) can compare the alerting dashboard with its state at the last check and post the same investigation for anything new. That way, a problem that builds slowly and pages nobody is still investigated. It posts only when something changed.

> *In #on-call*
>
> **You:** @Claude every two hours, check the alerting dashboard against its last state. For anything new, post when it started, what changed around then, and what to look at first.

### Post the on-call handoff every Monday

Claude can post the handoff for the incoming on-call engineer as a [scheduled routine](../../claude-apps/claude-tag/users/proactivity.md#scheduled-jobs). It builds the handoff from the week's alert threads in this channel, so the next person starts with what happened and what is still open. Keep a time zone in the message.

> *In #on-call*
>
> **You:** @Claude every Monday at 9am Eastern, post the on-call handoff: this week's alerts from this channel, what was resolved, and what is still open.

### Ask Claude which routines are set up in this channel

Claude lists a channel's routines when asked, and anyone in the channel can change or disable one by naming it ([manage standing work](../../claude-apps/claude-tag/users/proactivity.md#manage-standing-work)).

> *In #on-call*
>
> **You:** @Claude what routines do you have set up in this channel?

## Tips

### Tailor Claude's proactive replies in high-volume channels

With proactive replies on, Claude looks at every new post in the channel. That suits a channel where each new message is an alert someone would investigate anyway. It still works in noisier threads like a busy feed of warnings or deploy notices. In this case, specify to Claude in a message which types of posts it should look into and which to ignore.

### Decide what Claude is allowed to change

What Claude can do in a channel's tool connection depends on the access and permissions your admin gives it there. In this channel that decides whether Claude runs the rollback step itself or writes it out for a person to run.

## Related resources

- Learn more in the [Introduction to Claude Tag](https://academy.claude.com/courses/introduction-to-claude-tag) course.
- [Get started with Claude Tag](../../claude-apps/claude-tag/users/getting-started.md): add @Claude to a channel and see what it can read there.
- [Watch monitors and alerts](../../claude-apps/claude-tag/users/use-cases/watch-monitors.md): the Claude Tag docs on watching monitors and alerts.
- [Claude on call: How Claude Tag serves as Anthropic's first responder for CI/CD failures](../../blog/2026/ai-ci-cd-on-call.md): how Anthropic's engineering team runs this in its CI on-call channel.
