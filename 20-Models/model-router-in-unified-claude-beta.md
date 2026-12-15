---
title: "Model router in unified Claude (beta) | Claude Help Center"
source_url: "https://support.claude.com/en/articles/18415222-model-router-in-unified-claude-beta"
category: "20-Models"
fetched_at: "2026-12-15T06:25:17Z"
tags: ["billing", "models"]
---

# Model router in unified Claude (beta)

Updated today


Learn how the model router in unified Claude picks a model and effort level for each chat, and how to turn it on.

The model router is in beta for Enterprise plan organizations. It's available only in the **[new unified Claude experience](../13-Enterprise-Admin/set-up-and-manage-the-new-unified-claude-experience-for-your-enterprise-organization.md)**, not in the separate chat and Cowork products or Claude Code. It isn’t available for some organizations, including those that use zero data retention, a HIPAA-ready configuration, or customer-managed encryption keys.

**Important note:**

- **The router is roughly cost neutral overall, but varies by organization.** In our testing, total spend across organizations came out about even, though ones that defaulted or tended to select less intelligent models tended to pay slightly more. Your cost may go up or down with your mix of work: up when Auto picks a larger model than you’d normally use, down when it picks a smaller one.

## How the model router works

The router shows up as "auto," a new option in the model picker. When someone starts a new chat on "auto," Claude reads their first message and picks the model and effort level for that conversation, choosing among Haiku 5.5, Sonnet 5.5, and Opus 5.5.


- **More details:** Simpler tasks tend to route to smaller models, and more complex tasks to larger ones. If the first message has no task yet, like a greeting, the chat usually starts on Sonnet 5.5. If Auto can't match a task, it uses the member's default model. The chat stays on the model it picked to preserve the prompt cache. It can change if the member switches models.

- **Models available to the router:** Auto chooses among Haiku 5.5, Sonnet 5.5, and Opus 5.5. This set is not configurable, and it may change over time.

------------------------------------------------------------------------

## Turn on Auto

**Note:** Turning on Auto gives members access to Haiku 5.5, Sonnet 5.5, and Opus 5.5 in the unified Claude experience, overriding model and effort entitlements on those models for the role or organization. Other models and Claude Code keep their entitlements.

1.  Navigate to **[Organization settings \> Models](https://claude.ai/admin-settings/models)**.

2.  Find "Auto model for unified Chat and Cowork."

3.  Choose "Default for whole organization," or choose "Default for specific roles" and select your custom roles.

4.  Save your changes.

To start with fewer members, turn it on for a **[custom role](../17-Billing-Plans/manage-custom-roles-on-enterprise-plans.md)**. If you don't have a custom role yet, create one and add members to it first. To test the model router before rolling it out to members, choose "Owners and Admins only."

Auto now appears in the model picker for those members and becomes their default. Members can still choose any other model they have access to.


**Don’t see “auto”?** Members with a role that has Efficient mode on don’t get Auto, and Auto and Efficient mode can’t both be on for the whole organization, so turn Efficient mode off and save first. To test the model router as an admin before rolling it out to members, choose “Default for specific roles” and select Owners, Admins, or both. **** Check that your users are testing with a “Custom” role under **[Organization settings \> Members](https://claude.ai/admin-settings/members)**. Users should also reload Claude after enabling the router.

------------------------------------------------------------------------

## Analytics on how your organization uses Auto

Once Auto is on, you can track it in Analytics. To see how many members and chats use Auto, which models handle those chats, and how usage and spend have changed since you turned it on, follow the steps below:

1.  Go to **[Analytics](https://claude.ai/analytics/overview)**.

2.  Select "Auto model" in the sidebar.

The page shows:

- **Adoption**: The share of members who use Auto, and the share of their chats that run on it, week by week.

- **Model mix**: The share of chats on Opus, Sonnet, Haiku, and other models, compared with the 30 days before Auto. You can also see which models Auto picked and which ones members picked themselves.

- **Cost**: How usage and spend per member have changed since you turned Auto on.

- **Member feedback:** Summarized results from the optional survey admins can send to their end users on Auto’s performance.

Usage and cost data can take up a couple of days to show up after you turn on Auto. Analytics for Auto isn't available for some organizations.

Under **[Settings \> Usage](https://claude.ai/settings/usage)**, members can also see how many of their chats used Auto in the last 30 days and what it picked. It needs Member analytics on.

------------------------------------------------------------------------

## Cost and billing

Chats on Auto are billed at the normal price of the model Auto picks. There's no added charge for the router itself.

The router is roughly cost neutral overall, but varies by organization. In our testing, total spend across organizations came out about even, though ones that defaulted or tended to select less intelligent models tended to pay slightly more.

Your cost may go up or down with your mix of work: up when Auto picks a larger model than you’d normally use, down when it picks a smaller one.

------------------------------------------------------------------------

## Data handling

To pick a model, Auto has a Claude model read up to 2,000 characters of a chat’s first message, plus the types of any attached files. If that message is just a greeting or plain chat, Auto does the same with the next one, up to the third message. Anthropic keeps each request, with account and tool details, and its answer for 28 days, even if the chat is deleted or your retention period ends sooner. Anthropic keeps it longer if it’s flagged for safety, under a legal hold, or if your agreement with Anthropic sets a longer period. These requests aren’t currently part of data exports, and the same terms that cover your chats apply to them. The router classification is saved with the chat and in Anthropic’s usage records, and stays in those records if the chat is deleted.

------------------------------------------------------------------------

## Share feedback

Once Auto is on, tell us what's working and what isn't. Go to the Analytics tab for Auto model, and scroll to the bottom of the page, where you'll see a box that asks **How is Auto working for your organization?**
