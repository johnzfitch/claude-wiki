---
title: "Claude Academy"
source_url: https://claude.com/marketplace/plugins/claude-academy
description: "Search, read, and work through Claude Academy courses and tutorials"
updated: 2026-12-28
---

# Claude Academy

Search, read, and work through Claude Academy courses and tutorials

[Add to Claude](https://claude.ai/directory/3a7c3660-f7a6-4274-8ecd-8b6337a77cd1)

- **Developer tier:** Verified
- **Categories:** Developer tools, Education
- **Made by:** [Anthropic](https://academy.claude.com/)
- **Sign-in:** Not required
- **Plugin URL:** `https://academy.claude.com/mcp`
- **Listed:** August 2026
- **More info:** [Documentation](../../../academy/help/mcp.md), [Support](../../../academy/help/mcp.md), [Privacy policy](../../../company/legal/privacy.md)

Claude Academy (academy.claude.com) is Anthropic’s free learning site for Claude. Its courses, lessons, tutorials, and use cases cover Claude, Claude Cowork, Claude Code, the Claude Developer Platform, and more.

Ask Claude to find a course on a topic, list what’s available for a product, or walk you through a tutorial. In apps that support it, the item appears as an interactive card you can read in place, images included. Picking a lesson on a course’s card usually opens it there. Most exercises run in the card in recent versions of the Claude desktop app, or of Chrome on a computer. Videos, quizzes, quick checks, and members-only lessons open outside the card. Other apps get the item’s text and link.

Claude uses 4 read-only tools. search_academy searches courses, lessons, tutorials, and use cases, with filters for kind and product. show_content shows one item, as a card where the app supports it. get_content returns one item’s text, or a course’s summary, objectives, and lesson list. Quizzes and members-only lessons don’t return their full text. list_content lists what’s published, with individual lessons only on request. Content is in English.

No account or sign-in is needed, and the connector doesn’t know who you are or see your conversation. It receives the search words, filters, or page path Claude sends, and the card requests the pages, images, and exercise code it needs. Server logs never record search text or who you are. Where search ranks by meaning, one of Anthropic’s service providers also processes the search words. What you type in an exercise isn’t saved, and the card doesn’t send it to the connector or to Claude. Learn more at academy.claude.com/help/mcp.

## Tools

`search_academy`, `get_content`, `list_content`, `show_content`
