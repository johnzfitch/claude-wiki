---
title: "Clean up promotional emails"
source_url: https://academy.claude.com/use-cases/clean-up-promotional-emails
description: "Claude in Chrome can scan your inbox, identify promotional and marketing emails, and flag them for your review. You decide what to delete in bulk rather than clicking through one by one."
---

# Clean up promotional emails

## 1. Describe the task

Promotional emails accumulate faster than you can unsubscribe. Claude in Chrome can scan through your inbox, identify marketing emails, newsletters, and automated notifications, then present them as a list for you to review before deleting in bulk.

Tell Claude what to look for and what to leave alone. It flags candidates for deletion and is instructed to wait for your approval before deleting them.

> Find emails I likely don't need so I can review and bulk delete.
>
> **Flag these:**
>
> - Promotional emails from retailers/brands
> - Newsletters I haven't opened in 3+ months
> - Automated notifications (delivered shipping updates, expired calendar reminders)
> - Marketing emails from SaaS products
>
> **Don't flag:**
>
> - Emails from actual people (not automated)
> - Anything with attachments
> - Anything from [my company domain]
>
> **Output:** Show me the list organized by sender so I can review before deleting.

## 2. Give Claude context

Claude works within your Gmail session. It can read email content, see sender information, and check whether you've opened messages.

### Required context

Before starting your Claude in Chrome session, make sure you're logged into your Gmail account.

## 3. What Claude creates

Claude uses your session to scan and sort through your inbox. Claude presents what it found, organized for your review.

> I've scanned your inbox and found 847 emails that match your criteria. Here's the breakdown by sender:
>
> **Retailers and brands (312 emails)**
>
> - Amazon promotional: 89 emails
> - Target Circle: 45 emails
> - Nordstrom: 38 emails
> - Best Buy deals: 31 emails
> - Various other retailers: 109 emails
>
> **Unopened newsletters (203 emails)**
>
> - Morning Brew: 67 emails (last opened 4 months ago)
> - The Hustle: 52 emails (never opened)
> - Various Substack newsletters: 84 emails
>
> **Automated notifications (198 emails)**
>
> - Amazon shipping updates: 76 emails (all delivered)
> - Google Calendar reminders: 44 emails (past events)
> - LinkedIn notifications: 78 emails
>
> **SaaS marketing (134 emails)**
>
> - Notion tips: 23 emails
> - Figma updates: 19 emails
> - Various trial follow-ups: 92 emails
>
> I left alone:
>
> - All emails from people (not automated senders)
> - 34 emails with attachments
> - Everything from your company domain
>
> Ready to delete all 847, or would you like to keep any of these senders?

## 4. Follow up prompts

Continue the conversation with Claude to refine, expand, or explore further.

### Adjust and proceed

Keep certain senders or categories, then confirm the deletion.

> Keep Morning Brew and the Figma updates. Delete everything else.

### Unsubscribe from unwanted messages

For senders that keep filling your inbox, have Claude unsubscribe instead of just deleting.

> For the retailers with more than 15 emails, go through and unsubscribe me instead of just deleting. I don't want to continue receiving these messages.

### Flag subscription emails you may have missed

While scanning emails, Claude can spot receipts and payment confirmations from services you might have forgotten about.

> While you're in there, can you find any recurring payment emails? I want to see which subscriptions I'm paying for and see if there are some I forgot to cancel.

## 5. Tricks, tips, and troubleshooting

### Permissions before taking actions

Whether Claude asks for approval before clicking "send," "publish," "post," "submit," or similar action buttons depends on your request and your [permission mode](../../help/chrome/claude-in-chrome-permissions-guide.md). These actions include sending emails, posting to social media, submitting forms, or messaging others on your behalf. To review them first, say so in your prompt and consider switching to **Manually approve** (**Ask before acting** in the classic side panel).

### Save and schedule your cleanup

Once your cleanup prompt works well, ask Claude to save it as a [skill](../../help/features/use-skills-in-claude.md). Next time, just type "/" to select it instead of rewriting the whole prompt. If you still have the classic side panel, click the shortcut icon below the prompt to save it as a shortcut.

To run it on a schedule, open Claude Desktop and set up a [scheduled task](../../help/cowork/schedule-recurring-tasks-claude-cowork.md) with the same prompt, plus a line asking Claude to use Claude in Chrome. Set the task to require your computer. It works only while your computer is awake, with Claude Desktop and Chrome open.

### Claude keeps working in the background

Claude keeps scanning even when you switch to other tabs—as long as Chrome is open. Turn on notifications in extension settings to get alerted when Claude finishes or needs your approval. You'll see a desktop notification when the cleanup list is ready.

## 6. Ready to try for yourself?

[Claude in Chrome](../../product/claude-in-chrome.md) is available to all paid plan users. [Install the extension](../../product/download.md), sign in with your Claude account, and try this workflow on your inbox today. Pin the extension to your toolbar for quick access.
