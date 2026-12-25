---
title: "Your agent can now read and act in a browser your app hosts"
source_url: https://claude.com/changelog/browser-use-tool
description: "A client toolset lets your agent read and act in a browser your application hosts."
published: 2026-08-19
---

# Your agent can now read and act in a browser your app hosts

A client toolset lets your agent read and act in a browser your application hosts.

If your agent only needs the web, `browser_toolset_20260801` now lets it read a page directly instead of working from pictures of a whole desktop.

This client toolset works inside the viewport of a browser your application hosts, reading the accessibility tree, elements, forms, and tabs, and adding element references, form input, tab management, download reporting, and opt-in file upload on top of screenshot-and-click control.

Anthropic doesn't run the browser actions, so the browser stays in your environment.

- **Launch stage:** Generally available
- **Product:** Claude Platform
- **Feature:** Browser and computer use
- **Department:** Engineering
- **Account type:** API
- **Related links:** [Docs](../../api-guides/agents-and-tools/tool-use/browser-use-tool.md), [Blog](../../blog/2026/computer-use-skills-api-files-api.md), [Release notes](../../api-guides/release-notes/overview.md#august-19-2026)
