---
title: "Thread to decision doc"
source_url: https://academy.claude.com/use-cases/thread-to-decision
description: "What was decided, who owns it, what's still open."
---

# Thread to decision doc

## Set up

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- [Slack](https://claude.ai/desktop/directory/slack)
- [Gmail](https://claude.ai/desktop/directory/gmail-gmailmcp)
- [Google Drive](https://claude.ai/desktop/directory/google-drive-drivemcp) (optional)

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Keep a `Decisions/` folder and [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Drop exported email chains or pasted threads there when connectors aren't an option, and Claude adds each new entry to your running decision log. If your team logs decisions regularly, [create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from that folder so the log format stays attached.

- Team / Decisions
- decision-log.md Apr 24, 2026 31 KB
- pricing-thread-export.txt Apr 23, 2026 48 KB
- vendor-email-chain.pdf Apr 22, 2026 210 KB

In Cowork’s chat bar: Team / Decisions

## The prompt

### Copy this into Claude

> Tell me what was actually decided, who owns each next step with the date they committed to, and what's still open or contested. Append it to the decision log: decision, owners, open questions, links back to the source messages. No commentary, just the record.

### Why this works

- *Prompt:* **Ask for what was actually decided.** Asking for what was "actually decided" is asking to skip the deliberation — outcome, owners, and open questions without the back-and-forth.
- *Prompt:* **Require an owner and a date.** "Who owns each next step with the date they committed to" turns vague agreement into accountable line items you can follow up on.
- *Prompt:* **Call out what's still open.** Calling out "still open or contested" means the entry doesn't paper over disagreement, and the team knows exactly what still needs a call.
- *Source:* **Link each item to its source.** The thread permalink and the email chain in the folder mean every line in the entry is one click from the conversation that produced it.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

## Make Claude work for you

Tell Claude your own rules for this task, such as your entry format and your sign-off rules, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /decision-log.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Run it whenever a thread gets long

Decisions get buried the moment a thread crosses fifty replies. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/decision-log` runs on each thread in your key channels that is marked decided.

> Set up a scheduled task for weekdays at 5pm: check #marketing-ops and #leadership for threads with a :decided: reaction since the last run, run /decision-log on each, and append to decision-log.md in Decisions.

> **Scheduled task:** Active
>
> Decision-log capture
>
> Runs `/decision-log` on threads marked decided in watched channels since the last run and appends each to the running log.
>
> Every **weekday at 5pm**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/decision-log` skill now carries your entry format, your sign-off rules, and your log location. Share it so anyone on the team can turn a thread into a log entry the same way, and the running log stays consistent no matter who captures it.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/decision-log`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your format and sign-off rules baked in, so they don't have to build it again.

## Going forward

### Now set up in Claude

**Your tools:** Slack Gmail Google Drive

**Your folder:** Team / Decisions

Decisions from long discussions are logged in a consistent format with owners and source links — one record to check instead of re-reading the thread.

You did this for one thread. The same approach covers meeting notes, incident reviews, and project retros — each one a skill your team runs the same way.
