---
title: "Vaadin"
source_url: https://claude.com/marketplace/plugins/vaadin
description: "Build Vaadin applications with current Vaadin documentation and Java API lookups, Vaadin Directory add-on search, and skills for project setup, Aura theming, visual design, form layouts, browserless UI tests, and reviewing code for workarounds where Vaadin already has an API. Checks theme usage automatically after styling edits."
updated: 2026-12-28
---

# Vaadin

Build Vaadin applications with current Vaadin documentation and Java API lookups, Vaadin Directory add-on search, and skills for project setup, Aura theming, visual design, form layouts, browserless UI tests, and reviewing code for workarounds where Vaadin already has an API. Checks theme usage automatically after styling edits.

[Add to Claude](https://claude.ai/plugins/id/dec98d22-e40c-48a1-b966-c59d9902c1e1%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** Vaadin
- **Categories:** Engineering, Code, Dependencies and packages, Designs and media
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/vaadin/agent-plugin/tree/HEAD/plugin)
- **Listed:** December 2026
- **More info:** [Developer website](https://vaadin.com/docs/latest/building-apps/agentic-development), [Documentation](https://vaadin.com/docs/latest/building-apps/agentic-development), [Support](https://github.com/vaadin/agent-plugin/issues), [Privacy policy](https://vaadin.com/privacy-policy), [Terms of service](https://vaadin.com/terms-of-service)

## What’s included

### Connectors

- **Vaadin**: Connects to mcp.vaadin.com
- **Vaadin Directory**: Connects to vaadin.com

### Skills

- **aura-theme**: Generate and customize Vaadin Aura theme CSS configurations. Use when the user wants to create a new theme, adjust visual styles, customize a design system, pick colors, change typography, or configur…
- **vaadin-add-ons**: Find, evaluate, and install third-party Vaadin add-ons from Vaadin Directory. Use when a Vaadin application needs a component, integration, or theme that Vaadin does not ship (a date range picker, a m…
- **vaadin-browserless-testing**: Writes browserless tests for Vaadin Flow (Java) applications: tests that verify use cases end to end inside the JVM, without a browser or a server, written so that a human can read the use case straig…
- **vaadin-check-aura-usage**: Validate how a Vaadin project uses the Aura theme's custom properties — in its CSS, and in the inline styles its Java sources set through getStyle().set — catching assignments the browser silently dis…
- **vaadin-check-theme-mixing**: Detect whether a Vaadin project mixes the Aura and Lumo base themes, which produces conflicting styles and unresolved CSS custom properties. Use when reviewing or building a Vaadin UI, switching or co…
- **vaadin-create-project**: Bootstrap a new Vaadin project by downloading a fresh skeleton from start.vaadin.com and extracting it into a directory. Use when the user asks to create, scaffold, bootstrap, or start a new Vaadin ap…
- **vaadin-form-layout**: Builds the visual structure and layout of a form, entity editor, or data-entry view in Vaadin Flow (Java) from any spec source — Figma URL, screenshot, text, or prompt — choosing the fields and compon…
- **vaadin-frontend-design**: Guide the agent on creating visually distinctive, polished Vaadin 25 interfaces that go beyond default theme styling. This skill should be used when the user asks to "make it look good", "improve the…
- **vaadin-usage-review**: Reviews Vaadin code for custom workarounds where an official Vaadin API or component already exists, and reports them without editing anything. Use when asked to review, audit, or check whether Vaadin…

### Hooks

- **PostToolUse**: Runs after a tool call
