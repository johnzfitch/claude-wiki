---
title: "The Python and TypeScript SDKs now run the tool loop for browser and computer use"
source_url: https://claude.com/changelog/sdk-browser-computer-use-classes
description: "The Python and TypeScript SDKs now run the tool loop, your URL and file policies, and your approval callback. In beta."
published: 2026-10-07
---

# The Python and TypeScript SDKs now run the tool loop for browser and computer use

The Python and TypeScript SDKs now run the tool loop, your URL and file policies, and your approval callback. In beta.

If you build on the browser use tool or the computer use tool, the Python and TypeScript SDKs have a class for each, in beta. Subclass it, then add one method per tool that drives your own browser or desktop automation.

You write only the part that's specific to your setup. The SDK runs the tool loop, applies the URL and file policies you set for the browser, and calls your approval callback.

- **Launch stage:** Beta
- **Product:** Claude Platform
- **Feature:** Browser and computer use
- **Department:** Engineering
- **Account type:** API
- **Related links:** [Browser use SDK docs](../../api-guides/agents-and-tools/tool-use/browser-use-sdk.md), [Computer use tool docs](../../api-guides/agents-and-tools/tool-use/computer-use-tool.md), [Release notes](../../api-guides/release-notes/overview.md#october-7-2026)
