---
title: "Titan Email"
source_url: https://claude.com/marketplace/plugins/titan-email
description: "Your email, calendar, tasks, and contacts — all accessible to Claude through Titan's secure MCP integration."
updated: 2026-12-28
---

# Titan Email

Your email, calendar, tasks, and contacts — all accessible to Claude through Titan's secure MCP integration.

[Add to Claude](https://claude.ai/directory/2b607e5e-5d7d-413e-859f-09f0de689459)

- **Developer tier:** Verified
- **Categories:** Communication, Productivity
- **Made by:** [Titan Email](https://titan.email/)
- **Sign-in:** Required
- **Plugin URL:** Global `https://api.titan.email/mcp`, EU `https://api-euc1.titan.email/mcp`
- **Listed:** September 2026
- **More info:** [Documentation](https://support.titan.email/hc/en-us/articles/58274860326681-Titan-MCP-Connect-Titan-Mail-with-Claude-and-ChatGPT), [Support](mailto:support@titan.email), [Privacy policy](https://support.titan.email/hc/en-us/articles/360038535773-Titan-Privacy-Policy)

Titan MCP connects Claude to your Titan business email account. Claude can search and read your mail, reply and send on your behalf, check availability and book meetings, manage your to-do list, and organize your inbox with labels.

What Titan MCP can access: Claude can read your email (search, open messages and threads, browse folders and labels), your calendar availability, your tasks, and your contacts. Claude can also make changes: send and reply to email, create calendar events with invites, create and complete tasks, create folders and labels, set up mail filter rules, and apply labels to messages. Sending email and creating events notify other people, so review these before approving them. Availability depends on your Titan plan, which varies by provider. See the documentation for details.

Titan MCP uses OAuth 2.0. Claude never receives your Titan password, and you can set each tool to Always allow, Needs approval, or Blocked in Claude's connector settings.

## Tools

`completeTask`, `createFolder`, `createLabel`, `createRule`, `createTask`, `getBusySlots`, `getCalendarList`, `getCompletedTasks`, `getCurrentTime`, `getFolderMsgs`, `getFolders`, `getLabelMsgs`, `getLabelThreads`, `getLabels`, `getMsgBody`, `getRecurringRules`, `getRules`, `getTaskList`, `getThreadMsgs`, `getThreads`, `insertEvent`, `lookupContacts`, `searchMsgs`, `searchThreads`, `sendMail`, `updateMsgLabels`, `updateThreadLabels`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
