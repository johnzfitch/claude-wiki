---
title: "Unified Claude: end-user rollout kit"
source_url: https://academy.claude.com/tutorials/claude-enterprise-end-user-rollout-kit
description: "This kit gives admins on Team and Enterprise plans what they need to tell employees about the unified Claude experience. For Enterprise plans, it also covers a staged rollout."
---

# Unified Claude: end-user rollout kit

## How to use this kit

This kit gives admins on Team and Enterprise plans what they need to tell employees about the unified Claude experience. For Enterprise plans, it also covers a staged rollout. Copy any piece, fill in the bracketed blanks, and send it under your own name.

Unified Claude isn't yet available for organizations using zero data retention for Claude Code, so this kit doesn't apply to them. Enterprise organizations using the HIPAA-ready configuration can use it once their Primary Owner applies the [unified HIPAA configuration](../../help/team-security/unified-claude-coverage-hipaa-customers.md). With [customer-managed encryption keys](../../api-guides/manage-claude/cmek-coverage-claude-enterprise.md), check whether unified Claude is on. If it's off, an Owner or Primary Owner can turn it on in most organizations. Some features are off or work differently, so check each piece against that page before you send it.

On Team plans, unified Claude is on by default, unless an Owner or Primary Owner has turned it off. It needs `Cloud code execution and file creation`. If that setting is off, turning it on also turns on unified Claude. The [Team setup guide](../../help/team-admin/set-up-manage-unified-experience-team.md) has the details.

| Piece | Who it's for | When to use it |
| --- | --- | --- |
| Announcement template | All employees | A few days before each group gets access |
| What's changing for you | All employees | Linked from the announcement |
| Quick-start | All employees | The first week each group has access |
| End-user FAQ | All employees | Linked from the announcement and your intranet |
| Rollout plan template | Admins and IT on Enterprise plans | When you plan your pilot and org-wide rollout |
| IT helpdesk cheat sheet | Your internal support team | Before employees get access |

## Announcement template

Send this a few days before each group gets access. There is an email version and a shorter version for your internal messaging tool. On Team plans, everyone gets access at the same time, so in the email, replace the line under **When** with one date.

### Email

**Subject:** Chat and Cowork are becoming one Claude on [date]

**Body:**

> Hi team,
>
> Starting [date], Claude will work a little differently. Chat and Cowork are coming together into one experience, so you no longer pick between them before you start.
>
> **What changes**
>
> - You ask in one place. Claude decides whether it's a quick answer or a bigger task.
> - For bigger tasks, Claude does the work and gives you a finished document, analysis or deck to review.
> - Tasks run in the cloud, so you can start on your computer and pick up on web or mobile.
>
> **What stays the same**
>
> - Your chats, projects, connectors and skills carry over.
> - A quick question still gets a quick answer.
>
> **When**
>
> [Pilot group or team] starts on [date]. Everyone else follows on [date].
>
> **What to do**
>
> There is nothing to install. If you don't see the new experience on your start date, refresh the Claude app. Then try handing Claude one task you'd normally build yourself this week.
>
> Read [What's changing for you] and the [FAQ] for more. Questions go to [messaging channel or helpdesk contact].
>
> [Your name]

### Short internal message

> Heads up: starting [date], chat and Cowork in Claude become one experience. You ask in one place, and Claude decides whether it's a quick answer or a bigger task it should run for you. Your chats, projects, connectors and skills carry over, and there's nothing to install. Details: [link to What's changing for you]. Questions: [channel]

## What's changing for you

Chat and Cowork are now one Claude. You start every conversation the same way, and Claude moves into a bigger task only when the work needs it.

*[Interactive exercise: Claude's start screen, before and after (illustration)]*

*This is an illustration with an invented name. Your screen may look different.*

### What changes

- **You don't choose first.** There is no separate chat and Cowork to pick between. Ask for what you need.
- **Claude can do the whole task.** When a request needs code or files, Claude does the work and returns a finished document, analysis or deck for you to review.
- **Tasks continue across devices.** Tasks run in the cloud, so you can start on desktop and pick up on web or mobile.

### What stays the same

- A quick question still gets a quick answer.
- Your chats, projects and session history carry over.
- Most scheduled tasks keep running with no changes. Tasks that use files or tools on your computer need that computer on and the Claude desktop app open.
- Your connectors, skills and plugins carry over. Some local tools need the Claude desktop app open on your computer.
- Local folders and applications stay available through the Claude desktop app, if your organization allows it.

### Staying in control

A permission setting in the message box controls how much Claude checks with you before it acts. You review what Claude makes before you use or share it.

## Quick-start

Five things to try in your first week. Each one takes a few minutes.

1. **Ask a quick question.** Use Claude the way you do today. A quick question still gets a quick answer.
2. **Hand over a finished piece of work.** Pick a report or deck you'd normally build yourself and ask Claude for the whole thing.
3. **Step away and come back.** Start a task on your computer, then check on it from web or mobile.
4. **Ask for changes.** Review what Claude made and ask for edits in the same conversation.
5. **Make it repeat.** Ask Claude to run the same task on a schedule, if your organization has turned on scheduled tasks for you.

### Starter prompts by team

| Team | Try this |
| --- | --- |
| **Sales** | "Review these call notes and draft a follow-up email and a one-page account summary." |
| **Finance** | "Analyze this spreadsheet, flag the three biggest variances from last quarter, and put the findings in a short memo." |
| **HR** | "Turn this policy document into a one-page FAQ for new hires." |
| **Marketing** | "Create a weekly report from these results, flag anything that slipped, and put the highlights in five slides." |
| **Engineering** | "Read this incident timeline and write a postmortem draft with open questions at the end." |

Use cases by team on Claude Academy: [Sales](https://academy.claude.com/all?kind=use-case&department=sales), [Finance](https://academy.claude.com/all?kind=use-case&department=finance), [HR](https://academy.claude.com/all?kind=use-case&department=hr), [Marketing](https://academy.claude.com/all?kind=use-case&department=marketing) and [Engineering](https://academy.claude.com/all?kind=use-case&department=engineering).

Admins: swap in prompts that use your own connectors and files. People adopt faster when the examples look like their work.

## End-user FAQ

**Where did Cowork go?**

It's part of every conversation now. There is no separate place to open. Start a conversation and ask for what you need.

**Do I need to tell Claude when something is a task?**

No. Claude decides whether your request needs a quick answer or a bigger task.

**Where are my old chats and Cowork sessions?**

They carry over. Sessions you ran locally stay on that computer.

**Are quick questions slower now?**

A quick question still gets a quick answer.

**Will Claude take action without asking me?**

It depends on the permission setting in the message box, which controls how much Claude checks with you before it acts. Your organization decides which options you can choose.

**Can Claude still work with files on my computer?**

Yes, through the Claude desktop app, if your organization allows it.

**Can I check on a task from my phone?**

Yes. Tasks run in the cloud, so you can start on desktop and pick up on web or mobile, if your organization allows it.

**Do my connectors and skills still work?**

Yes. Your connectors, skills and plugins carry over. Some local tools need the Claude desktop app open on your computer.

**Do my scheduled tasks still run?**

Most scheduled tasks keep running with no changes. Tasks that use files or tools on your computer need that computer on and the Claude desktop app open.

## Rollout plan template (Enterprise plans)

Plan backward from your deprecation date. On Enterprise plans, unified Claude is on by default if no admin has turned it on or off for your organization. With customer-managed encryption keys, it may be off, so check the setting. Where `Chat` or `Cloud code execution and file creation` is off, it turns on as soon as both are on. If your security review isn't finished, an Owner or Primary Owner can turn `Chat and Cowork unified` off in `Organization settings > Capabilities` until your deprecation date. The security review takes the longest, so it starts first. We recommend piloting with a small test group during the review, then turning it on for the whole organization.

Members on a custom role get unified Claude only if that role includes `Chat and Cowork unified`. If your Enterprise organization is still on by default on the date the [Enterprise setup guide](../../help/team-admin/set-up-manage-unified-experience.md) gives for custom roles, unified Claude turns on for custom roles that include `Chat` and `Cloud code execution and file creation`, even if an admin turned it off for that role. You can turn it off again by role after that, until your deprecation date. If an admin has turned it on or off for your organization before the custom-roles date, that choice stays, and the change to custom roles doesn't apply.

| Stage | What to do |
| --- | --- |
| 1\. Security review | Share the [Enterprise setup guide](../../help/team-admin/set-up-manage-unified-experience.md) and [security best practices](https://trust.anthropic.com/resources?s=3puokpm2aa1nn24nbcp0l&name=unified-claude-security-best-practices) with IT, security and procurement. A review of Cowork in the cloud that is already underway carries over. |
| 2\. Check settings | Review network egress, connectors, sharing, computer access, approvals and `Efficient mode`. Confirm `Chat` and `Cloud code execution and file creation` are on. |
| 3\. Pilot during review | Where your security team can accept the risk, start a small pilot group while the security review runs. Before you turn on `Chat and Cowork unified` for the organization, move everyone outside the pilot group, except Owners and Admins, to a custom role with `Chat and Cowork unified` turned off, and give `Chat and Cowork unified` to a pilot role. When you turn it on, clear every other role you can in the list that opens, because every eligible role starts selected. For the steps, see [For specific members, using roles](../../help/team-admin/set-up-manage-unified-experience.md) in the Enterprise setup guide. Use feedback from the pilot group to adjust settings and starter prompts. |
| 4\. Whole organization | Once the security review clears, give `Chat and Cowork unified` to the remaining roles. Send the announcement a few days before. |

### Before the pilot and org-wide rollout

- Send the announcement with the start date and where to ask questions
- Link What's changing for you, the Quick-start and the FAQ
- Give your helpdesk the cheat sheet
- Name one person on each team who collects feedback

## IT helpdesk cheat sheet

The ten questions your internal support team is most likely to get, each with the setting to check. Settings are in `Organization settings` unless noted. Full detail is in the [Enterprise setup guide](../../help/team-admin/set-up-manage-unified-experience.md) or the [Team setup guide](../../help/team-admin/set-up-manage-unified-experience-team.md).

| An employee says | What to check |
| --- | --- |
| "I don't see the new experience." | Ask them to refresh the Claude app. Then check that `Chat and Cowork unified` is on for the organization and, on Enterprise plans, for their role. |
| "I can't find Cowork." | Nothing is missing. Cowork is part of every conversation now. Point them to What's changing for you. |
| "Claude can't reach a website during a task." | `Allow network egress`, under `Capabilities > Code execution`. It is off by default for Enterprise. |
| "A connector is blocked, or asks for approval every time." | Connector policies, and whether `Always allow` for connector tools is on. |
| "Claude keeps asking me to approve actions." | Whether `Automatically approve` mode is allowed. |
| "I can't share a conversation." | A conversation that used its sandbox can be shared only when `Share chats` and `Share cloud sessions` are both on. |
| "I can't use my computer from the web or mobile." | `Computer access`, and whether `Require trusted devices` needs them to verify the device. Check the org setting and, on Enterprise plans, the member's role. |
| "I can't create a scheduled task." | `Scheduled tasks`. Check the org setting and, on Enterprise plans, the member's role. |
| "I can't pick the model I used before." | On Enterprise plans, `Efficient mode` and your model allowlist, on the `Models` page or the role's `Models` tab. |
| "I can't add a local folder or MCP server." | Your device policy for the Claude desktop app, in your device management tool. |
