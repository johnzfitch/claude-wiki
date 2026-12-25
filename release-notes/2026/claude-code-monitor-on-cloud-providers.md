---
title: "The Monitor tool is now supported on Amazon Bedrock, Google Cloud, and Microsoft Foundry"
source_url: https://claude.com/changelog/claude-code-monitor-on-cloud-providers
description: "The tool that lets Claude watch logs and status as they change now works on all three clouds, and with telemetry off."
published: 2026-10-23
---

# The Monitor tool is now supported on Amazon Bedrock, Google Cloud, and Microsoft Foundry

The tool that lets Claude watch logs and status as they change now works on all three clouds, and with telemetry off.

The Monitor tool and plugin monitors now work on Amazon Bedrock, Google Cloud, and Microsoft Foundry, and when telemetry or nonessential traffic is disabled.

Monitor runs a command in the background and feeds each output line back to Claude, so it can wait on a build or a deploy and respond when something happens, instead of sleeping and checking back.

Long foreground sleeps are blocked in those setups too. You'll need Claude Code 2.1.310 or later.

- **Launch stage:** Generally available
- **Product:** Claude Code
- **Department:** Engineering
- **Account type:** API
- **Related links:** [Docs](../../claude-code/tools-reference.md), [Release notes](../../claude-code/changelog.md#21310)
