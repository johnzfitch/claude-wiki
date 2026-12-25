---
title: "A mod can now let read-only tool calls through and ask a person about the rest"
source_url: https://claude.com/changelog/claude-code-mods-read-only-check
description: "A mod can now see when a tool reports its call as read-only, so a hook can let those calls through and ask about the rest."
published: 2026-10-19
---

# A mod can now let read-only tool calls through and ask a person about the rest

A mod can now see when a tool reports its call as read-only, so a hook can let those calls through and ask about the rest.

A mod's `tool.check` event now has `e.isReadOnly`, set when the tool reports the call as read-only, so a hook can now let those calls through and ask about the rest.

Its answer can also carry `decider: "person"`: only the permission dialog or a host's callback can then approve the ask, and where nobody can be asked the call is refused with the mod's reason.

`settings.read` hooks now receive each settings layer and can rewrite the merged settings, so a managed mod can make an organization's setting a ceiling. And when a plugin that runs first skips one of your mod's hooks, the transcript says so, naming the event and the plugin.

- **Launch stage:** Generally available
- **Product:** Claude Code
- **Feature:** Plugins
- **Department:** Engineering
- **Account type:** Individual, Team, Enterprise, API
- **Related links:** [Docs](../../claude-code/plugins/mods/events.md#check-whether-a-tool-call-is-read-only)
