---
title: "Share and unshare chats | Claude Help Center"
source_url: "https://support.claude.com/en/articles/10593882-sharing-and-unsharing-chats"
category: "15-Claude-AI-Features"
fetched_at: "2026-12-10T06:25:31Z"
tags: ["claude-ai"]
---

# Share and unshare chats

Updated today


Learn how to create shareable links to your chats with Claude. While chats are always private by default, you can easily create snapshots of your conversations to share via direct link. This guide walks you through the process of sharing and unsharing chats.

## Share chats

To share a chat:

1.  Click "Share" in the upper right corner of your chat. If you don't see it, click the three-dot menu "···" next to the chat's title and select "Share session" or "Share chat."

2.  Click the "Share" button in the pop out to create a shareable link.

Once a chat has been shared, anyone with the link can view the chat snapshot. The chat snapshot includes all messages that were sent prior to sharing the chat, including any artifacts. All messages sent after sharing a chat will remain private by default. However, if you unshare the chat and share it again, the snapshot will be updated to include any new messages.

**Note:** Users on Team and Enterprise plans can't share chats publicly. By default, they can share only with other members of the same organization. An admin can also allow them to invite specific people outside it. Learn more in **[Share a chat with specific people](share-a-chat-with-specific-people.md#h_c3551baed0)** and **[Project visibility and sharing](project-visibility-and-sharing.md)**.

### Share chats with files or MCP integrations

When sharing chats that include uploaded files or MCP (Model Context Protocol) integrations, it's important to understand what information is included in the shared snapshot.

**Attached files:** If you share a chat that contains an attached file, the file itself is not included in the shared snapshot and remains private, except for some files when you share the chat within your organization. On Team and Enterprise plans, members of your organization who open the shared chat can also see the contents of some attached files, such as text files.

**MCP tool calls:** When sharing chats that use MCP integrations, the raw data retrieved from MCP tool calls remains hidden in the shared snapshot. The underlying tool call data stays private.

This keeps raw tool data out of the snapshot.

If Claude used your linked accounts in Personal Finance, the snapshot shows your messages and Claude’s responses, including any figures from your accounts. It can also show a chart or artifact that Claude made, figures included. Learn more in **[Use Personal Finance in Claude](https://support.claude.com/en/articles/18185620-use-personal-finance-with-claude)**.

## Unshare chats

To unshare a chat:

1.  Click "Share" in the upper right corner of your chat. If you don't see it, click the three-dot menu "···" next to the chat's title and select "Share session" or "Share chat."

2.  Click the visibility dropdown.

3.  Change the chat from "Public" to "Private" to disable the direct link.

## Manage shared chats

Users on Free, Pro, Max, or Ultra plans can review a log of shared chats by navigating to **[Settings \> Privacy](https://claude.ai/settings/data-privacy-controls)**. Find the **Privacy settings** section and click “Manage” next to **Shared chats:**


This will open a **Shared chats** modal listing the title, date shared, and link to each chat, allowing you to easily review and access all your previously-shared content. From here, you also have the option to click “Unshare” next to each listed chat to revoke access to the last snapshot you shared:


If you don’t have any shared chat snapshots, the **Shared chats** modal will show “No shared content found”:
