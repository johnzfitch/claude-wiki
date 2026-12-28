---
title: "Customize Cowork with plugins"
source_url: https://claude.com/resources/articles/cowork-plugins
description: "With Cowork, you set the goal and Claude delivers finished, professional work. Plugins let you go further: tell Claude how you like work done, which tools and data to pull from, how to handle critical workflows, and what slash commands to expose so your team gets even better and more consistent outcomes."
published: 2026-01-30
---

# Customize Cowork with plugins

We built Cowork to bring the power of Claude Code to everyone. Today, we're adding support for plugins, which let you bundle any skills, connectors, slash commands, and sub-agents together to turn Claude into a specialist for your role, team, and company.

With [Cowork](../../product/cowork.md), you set the goal and Claude delivers finished, professional work. Plugins let you go further: tell Claude how you like work done, which tools and data to pull from, how to handle critical workflows, and what slash commands to expose so your team gets even better and more consistent outcomes.

## Using Cowork with plugins

Plugins work for any use case, but they're especially powerful for tailoring Claude to specific job functions like sales, legal, and financial analysis.

A sales plugin, for example, could connect Claude to your CRM and knowledge base, teach it your sales process, and give you commands for everything from prospect research to call follow ups. You define what goes in the plugin once, and Claude pulls from that context whenever it's relevant.

As your team builds and shares plugins, Claude becomes a cross-functional expert. The rich context you share gets baked into every relevant interaction, so leaders and admins can spend less time enforcing processes and more time improving them.

## Plugin marketplace

To get you started, we're open-sourcing 11 plugins built and used by our own team:

- **Productivity** — Manage tasks, calendars, daily workflows, and personal context
- **Enterprise search** — Find information across your company's tools and docs
- **Plugin Create/Customize** — Create and customize new plugins from scratch
- **Sales** — Research prospects, prep deals, and follow your sales process
- [**Finance**](cowork-plugins-finance.md) — Analyze financials, build models, and track key metrics
- **Data** — Query, visualize, and interpret datasets
- **Legal** — Review documents, flag risks, and track compliance
- **Marketing** — Draft content, plan campaigns, and manage launches
- **Customer support** — Triage issues, draft responses, and surface solutions
- **Product management** — Write specs, prioritize roadmaps, and track progress
- **Biology research** — Search literature, analyze results, and plan experiments

Easily install these directly from Cowork, browse the full collection on our [website](../../marketplace/plugins.md), or upload your own plugin (which can be built using Plugin Create). They're also available on [GitHub](https://github.com/anthropics/knowledge-work-plugins) for developers. Every component of plugins ([skills](skills-explained.md), connectors, slash commands, and sub-agents) is file-based, so plugins are easy to build, edit, and share. Try customizing each plugin using Claude to make it just right for you and your team.

## Getting started

Plugin support in Cowork is available today as a research preview for all paid Claude users. Start with our open-source collection, customize them, or build something entirely new.

Plugins are currently saved locally to your machine. Better support for [org-wide sharing and management](cowork-plugins-across-enterprise.md) (support for private plugin marketplaces, etc.) is coming in the weeks ahead.
