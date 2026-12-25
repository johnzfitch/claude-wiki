---
title: "Your app can now decide when a conversation gets summarized"
source_url: https://claude.com/changelog/compaction-on-demand
description: "Send the top-level compaction parameter and the API returns a signed compaction block that summarizes the messages you sent."
published: 2026-09-14
---

# Your app can now decide when a conversation gets summarized

Send the top-level compaction parameter and the API returns a signed compaction block that summarizes the messages you sent.

Your application can now decide when a conversation gets summarized, instead of waiting until it hits a limit. Send the top-level `compaction` parameter and the API returns a signed compaction block that summarizes the messages you sent. On later requests, send that block first, in place of those messages.

The request can run in the background, and you can keep recent turns word for word after the summary. On-demand compaction is in beta on select models on the Claude API, with the `compact-2026-09-04` header.

- **Launch stage:** Beta
- **Product:** Claude Platform
- **Department:** Engineering
- **Account type:** API
- **Related links:** [Docs](../../api-guides/build-with-claude/compaction-on-demand.md), [Release notes](../../api-guides/release-notes/overview.md#september-14-2026)
