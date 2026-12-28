---
title: "GrowthX"
source_url: https://claude.com/marketplace/plugins/growthx
description: "GrowthX for Claude: write and edit briefs and articles, check drafts against the workspace's Learned Rules, keep the Context current, plan the strategy, analyze the site and read reports, through the GrowthX connector."
updated: 2026-12-28
---

# GrowthX

GrowthX for Claude: write and edit briefs and articles, check drafts against the workspace's Learned Rules, keep the Context current, plan the strategy, analyze the site and read reports, through the GrowthX connector.

[Add to Claude](https://claude.ai/plugins/id/7cfb2d90-4b2e-4363-a83e-40d266c20904%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** GrowthX
- **Categories:** Marketing, Files and documents, Reference docs, Websites
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/growthxai/growthx-plugin/tree/HEAD/plugin)
- **Listed:** December 2026
- **More info:** [Developer website](https://growthx.ai/), [Support](https://growthx.ai/support), [Privacy policy](https://growthx.ai/legal/privacy-policy)

## What’s included

### Connectors

- **Growthx**: Connects to os.growthx.ai

### Skills

- **context-update-documents**: Keeps GrowthX Context current: foundation documents, categories, personas, competitors. Use for "update our ICP", "track a category", "add a persona", "any new competitors?", "review our Context".
- **growthx**: Routes a GrowthX request to its job and holds the rules every GrowthX call follows. Use when GrowthX comes up with no job named, for "which workspace" or "what is running", and before the first call.
- **insights-analyze-performance**: Analyzes how a GrowthX site and any of its pages perform in search, Analytics and AI answers. Use for "what did our blog do last month", "which pages lost clicks", "how is our AI visibility".
- **insights-create-report**: Creates, reads, updates and shares GrowthX reports (Progress Report, SEO Overview, AI Engine Visibility and more). Use for "create a Progress Report for October", "what does the SEO Overview say".
- **page-creation-start-brief**: Finds the GrowthX briefs to work on and turns an idea into a brief after a demand check. Use for "show me the briefs I should work on", "I have an idea for a topic", "is there demand for this".
- **page-creation-write-article**: Works a GrowthX brief from outline to published article. Use for "open the brief", "can I read the draft", "write the draft", "edit the article", "back this claim up", "publish it".
- **pages-portfolio-rewrite-page**: Starts a GrowthX rewrite of a live page as a new brief. Use for "rewrite /pricing", "refresh this page", "this page is out of date", "redo this article and keep its structure".
- **strategy-plan-content**: Plans what a GrowthX workspace writes next from its strategy map and sends questions to production. Use for "what should we write next", "which clusters are we weak in", "add questions about X".
- **toolbox-run-tool**: Runs the GrowthX Toolbox on a piece written outside a brief: sourced research or a copy edit. Use for "research this for my newsletter" or "copy edit this post".
- **writing-check-draft**: Checks a draft against the workspace's Learned Rules in GrowthX and fixes what it finds. Use for "check this against our rules", "does this sound like us", "run the rule check".
- **writing-teach-rules**: Turns style preferences and corrections into Learned Rules in GrowthX. Use for "we don't like X", "always/never ...", "make this a rule", "what did we teach GrowthX", or after a run of edits.

### Hooks

- **PostToolUse**: Runs after a tool call
- **Stop**: Runs when Claude finishes responding
