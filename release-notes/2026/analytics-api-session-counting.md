---
title: "Claude Enterprise Analytics API changes session counting"
source_url: https://claude.com/changelog/analytics-api-session-counting
description: "The Claude Enterprise Analytics API now counts a chat in Chat and Cowork unified as a session on each UTC day that Claude successfully runs a Bash command or creates or edits a file in that chat, and the change is rolling out gradually."
published: 2026-11-20
---

# Claude Enterprise Analytics API changes session counting

The Claude Enterprise Analytics API now counts a chat in Chat and Cowork unified as a session on each UTC day that Claude successfully runs a Bash command or creates or edits a file in that chat, and the change is rolling out gradually.

The [Claude Enterprise Analytics API](../../api-guides/manage-claude/analytics-api.md) now counts a chat as a session in [Chat and Cowork unified](../../api-guides/manage-claude/analytics-api.md#how-metrics-are-defined) from the first time each UTC day that Claude successfully runs a Bash command or creates or edits a file in that chat, until that day ends.

Under the old rule, a chat counted as a session after it moved into a Cowork cloud sandbox where Claude runs code, including on later days.

The change reaches chats gradually, and existing chats can switch later than new ones, with each chat keeping the old rule until it switches. Earlier activity isn't recounted, and the API doesn't say which rule counted a chat.

Session and message counts can rise or fall, the chat count in user activity can rise, and other counts can change. The API can also leave out some spend for skills Anthropic didn't make, so some skill spend figures it reports can be lower. Check the [release note](../../api-guides/release-notes/overview.md#november-20-2026) for each field that changes.

- **Product:** Claude
- **Feature:** Usage and billing
- **Department:** IT and admins
- **Account type:** Enterprise
- **Related links:** [Docs](../../api-guides/manage-claude/analytics-api.md), [Release notes](../../api-guides/release-notes/overview.md#november-20-2026)
