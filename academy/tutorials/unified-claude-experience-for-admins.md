---
title: "The unified Claude experience: what admins need to know"
source_url: https://academy.claude.com/tutorials/unified-claude-experience-for-admins
description: "Chat and Cowork merge together into one Claude experience on web, desktop, and mobile."
---

# The unified Claude experience: what admins need to know

**Availability.** Available on Team and Enterprise plans. Owners and Primary Owners can turn it on for the whole organization. Or, to start with selected roles, first move other members to a custom role with it turned off and add some members to a role with `Chat and Cowork unified` turned on. When you turn it on, clear any role in the list that shouldn't have it.

On Enterprise plans, if no admin had turned it on or off for your organization, it turned on by default on November 16, 2026, except in the organizations listed under Important exceptions at the end of this page. Where `Chat` or `Cloud code execution and file creation` was off, it turns on as soon as both are on. Role settings didn't change on November 16, so members on a custom role get it only if that role includes `Chat and Cowork unified`. To keep it off until your deprecation date, turn off `Chat and Cowork unified` in `Organization settings > Capabilities`.

> **Team plans**
>
> On Team plans, unified Claude is on by default, unless an Owner or Primary Owner has turned it off. It needs `Cloud code execution and file creation`. If that setting is off, turning it on also turns on unified Claude. The [Team setup guide](../../help/team-admin/set-up-manage-unified-experience-team.md) has the details.

## Overview

Members no longer choose between chat and Cowork before they start. Conversations start as a chat. When a task needs to run code or work with files, Claude continues the same conversation in an isolated cloud sandbox managed by Anthropic, then returns the finished work for review.

**One conversation, two modes.** Claude makes the call to upgrade a chat to a workspace when your task needs to do something, like run code, create or edit files, analyze a dataset, or work across connected tools. Claude usually stays in chat for questions, brainstorming, and summarizing something you paste in.

- **Work moves across devices.** Members can start a task in the desktop app and pick it up on web or mobile.
- **Local access stays optional.** Through the desktop app, members can link their computers so Claude can work with local folders, local MCP servers, and applications, governed by your device policies, and by `Computer access` for web, mobile, and scheduled tasks.
- **The conversation stays on record.** Chat history, sharing, export, the Compliance API, and your data retention setting all work from the conversation.
- **A sandbox for each conversation.** Each conversation that needs one gets its own virtual machine, managed by Anthropic. After a few minutes idle, it stops and its disk is saved as an encrypted snapshot.

## Cost and controls

### Spend

- **Pricing stays usage-based** on usage-based Enterprise plans, and the spend controls you have today apply. Depending on the task, agentic work can use more tokens than a quick chat; admins have controls for managing this usage.
- **Spend limits** can be set at the organization, group, and member level, and pooled group budgets give a group one shared monthly amount to draw from.
- **Model access** settings apply to unified Claude. Turn models on or off for the whole organization on the `Models` page, or for specific custom roles.
- **`Efficient mode`** keeps unified Claude on Sonnet and Haiku models, and new sessions start on a lower-cost model and effort level that Anthropic may update. Turn it on for the whole organization on the `Models` page, or for specific custom roles. Other products aren't affected.

> **Team plans**
>
> On Team plans, each seat comes with included usage, and agentic work can use more of it than a quick chat. If you've turned on usage credits, work beyond the included usage is billed at standard API rates, so your costs may increase; if not, members wait for their usage limit to reset. In `Organization settings > Usage`, Owners and Primary Owners can set a monthly limit on usage-credit spend for the whole organization and, where available, for individual members. Group spend limits, pooled group budgets, model access settings, and `Efficient mode` are on Enterprise plans.

### Security controls

- **Identity carries over.** SSO (SAML/OIDC), SCIM provisioning, and tenant restrictions apply, with no separate sign-in.
- **Connector policies** (`Blocked`, `Needs approval`, and per-role restrictions) are enforced by Anthropic outside the sandbox, on every remote connector call. Turn off `Always allow` to have Claude ask permission
- **Sharing.** Conversations where Claude did agentic work, like running code or creating files, can be shared only when both `Share chats` and `Share cloud sessions` are on.
- **Network egress** is off by default for Enterprise. Choose off, package managers only, a custom list of domains, or all domains.
- **Approval modes.** Turn off `Skip all approvals`, `Automatically approve`, and `Always allow` so Claude asks before calling a connector or using a linked computer. Shell and file work inside the cloud sandbox doesn't ask.
- **`Computer access` and `Trusted Devices`** control whether web, mobile, and scheduled tasks can use a member's linked computer, and require members to verify each new device.

> **Team plans**
>
> On Team plans, the connector policies `Blocked` and `Needs approval` apply to the whole organization. Per-role connector restrictions are on Enterprise plans.

## Management and visibility

### Turn on the unified experience

- **Requires** `Chat` and `Cloud code execution and file creation`. `Cowork` and `Cowork in the cloud` don't need to be on. Keep `Cowork` on for a role while its members still want to continue earlier Cowork tasks that ran on their computers: with `Cowork` off, those tasks open read-only and scheduled tasks on those computers stop. Before you turn `Cowork` off for a role, ask its members to run `/export` in those tasks.
- **Owners or Primary Owners** turn on `Chat and Cowork unified` in `Organization settings > Capabilities`, which gives it to everyone on a built-in role. To limit access, first move other members to a custom role with it turned off in `Organization settings > Roles`. When you turn it on, a list opens with every eligible custom role selected. Clear any role that shouldn't have it, then confirm. Roles on `All capabilities` or `All generally available` can't be cleared. Sync role membership through SCIM to add members in waves.
- **Role access applies on web, desktop, and mobile.** Until your deprecation date, members on custom roles don't get unified Claude on any device unless one of their roles includes `Chat and Cowork unified`.
- **Custom roles on December 8, 2026.** If your organization is still on by default, unified Claude turns on for custom roles that have both Chat and code execution selected, even if an admin turned it off for that role. Admins can turn it off again by role after that, until your deprecation date. If an admin has turned it on or off for your organization, nothing changes.
- **Most scheduled tasks keep running with no changes.** Tasks that use files or tools on a member's computer need that computer on and the Claude desktop app open. Session history carries over, and sessions run locally stay on that computer.

> **Team plans**
>
> On Team plans, unified Claude requires `Cloud code execution and file creation`, and turning it on turns it on for the whole organization. Custom roles are on Enterprise plans, so the steps on roles don't apply.

### Recommended rollout

1. **Review.** Share with IT, security, and procurement. Your review covers two components: Claude chat and Cowork in the cloud.
2. **Pilot.** First check your egress, connector, sharing, and `Computer access` settings. Then pilot in a sandbox organization or with one role.
3. **Expand in waves** after two to four weeks of monitoring usage and feedback.

### Usage and analytics

- **Its own line.** Usage is reported as `Chat and Cowork unified`. Only where it's filed changes, not how it's counted or billed.
- **Add it in.** When you total Chat and Cowork spend, tokens, or messages, include the unified line. For headcount, use the overall active users count.
- **Analytics.** Admins who can view analytics will find a `Chat and Cowork unified` page under Apps. New activity can take up to two days to show up.
- **APIs.** Existing keys work with the Compliance, Analytics, Cost and Usage, and Admin APIs.

> **Team plans**
>
> The Compliance API, the Analytics API, including its cost and usage endpoints, and the Admin API are on Enterprise plans.

### Data retention

- **Conversations,** and the cloud sessions started in them, follow member deletion or your custom retention setting (30-day minimum), [per our data retention practices](../../help/privacy-center/how-long-we-store-data-commercial.md).
- Custom retention deletes [many scheduled task runs](../../help/team-admin/set-up-manage-unified-experience.md#data-retention-and-deletion) in the cloud, including the files stored in them.
- **Not covered by custom retention:** standalone Cowork cloud sessions, Cowork history stored on a member's computer, and memory of members who have left your organization.

> **Team plans**
>
> On Team plans, conversations are kept until the member deletes them. Custom data retention is on Enterprise plans.

**Important exceptions.** Not yet available for organizations using zero data retention for Claude Code. These organizations stay on their current configuration. Enterprise organizations using the HIPAA-ready configuration can use it once their Primary Owner applies the [unified HIPAA configuration](../../help/team-security/unified-claude-coverage-hipaa-customers.md). With [customer-managed encryption keys](../../api-guides/manage-claude/cmek-coverage-claude-enterprise.md), check whether unified Claude is on. If it's off, an Owner or Primary Owner can turn it on in most organizations. Some features are off or work differently. Admins can restrict Claude's mobile apps for the whole organization in `Organization settings > Capabilities`, or for specific custom roles in `Organization settings > Roles`. The restriction also covers Claude in mobile browsers. Some mobile browsers can't be detected and aren't blocked.

## Learn more

- [Set up and manage the new unified Claude experience for your Enterprise organization (Help Center)](../../help/team-admin/set-up-manage-unified-experience.md)
- [Set up and manage the new unified Claude experience for your Team organization (Help Center)](../../help/team-admin/set-up-manage-unified-experience-team.md)
- [Unified Claude security best practices (Trust Center)](https://trust.anthropic.com/resources?s=3puokpm2aa1nn24nbcp0l&name=unified-claude-security-best-practices)
