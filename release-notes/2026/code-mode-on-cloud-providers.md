---
title: "Code Mode is now available on cloud providers"
source_url: https://claude.com/changelog/code-mode-on-cloud-providers
description: "You can now try Code Mode, an experimental feature, in Claude Code terminal sessions on Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry, and Claude Platform on AWS."
published: 2026-11-23
---

# Code Mode is now available on cloud providers

You can now try Code Mode, an experimental feature, in Claude Code terminal sessions on Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry, and Claude Platform on AWS.

If you use Claude Code through Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry, or Claude Platform on AWS, you can now turn on [Code Mode](../../claude-code/code-mode.md) in terminal sessions. Claude combines related tool calls into one piece of JavaScript, which suits jobs that need many of them, like an edit repeated across files.

To start, update to [version 2.1.331](../../claude-code/changelog.md#21331) or later, check the [requirements](../../claude-code/code-mode.md#requirements), and launch Claude Code with Code Mode on:

```bash
CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1 claude
```

Code Mode is experimental and stays off until you turn it on.

- **Product:** Claude Code
- **Department:** Engineering
- **Related links:** [Docs](../../claude-code/code-mode.md)
