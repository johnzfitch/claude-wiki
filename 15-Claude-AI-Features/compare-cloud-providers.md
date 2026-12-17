---
title: "Compare cloud providers | Claude Help Center"
source_url: "https://support.claude.com/en/articles/18466110-compare-cloud-providers"
category: "15-Claude-AI-Features"
fetched_at: "2026-12-17T06:20:11Z"
tags: ["claude-ai"]
---

# Compare cloud providers

November 16, 2026


Claude Desktop on 3P works with Amazon Bedrock, Google Cloud, and Microsoft Foundry. The biggest difference is who processes conversation data. AWS and Google Cloud do this on their own platforms. On Microsoft Foundry, Anthropic does.

This guide is for admins of organizations on Claude Enterprise plans.

This article is part of **[Move from Claude Enterprise to Claude Desktop on a cloud provider](../13-Enterprise-Admin/move-from-claude-enterprise-to-claude-desktop-on-a-cloud-provider-claude-help-center.md)**, which defines the terms wave, overlap period, and cutoff date.

[TABLE]

**Note:** **[Covered Models](covered-models.md)** have their own retention rules. Their prompts and outputs are **[retained for at least 30 days by default on every platform where they're offered](https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models)**, and how you enable that retention differs by provider. Decide whether you need these models before you promise users a zero-retention setup.

For setup steps and provider-specific limits, use the setup guides in the first row of the table. Claude Desktop on 3P also supports an **[LLM gateway](https://claude.com/docs/third-party/claude-desktop/gateway)**, **[Amazon Bedrock Mantle](https://claude.com/docs/third-party/claude-desktop/mantle)**, and the **[Claude API](https://claude.com/docs/third-party/claude-desktop/claude-api)**. Most organizations won't need them for this move.
