---
title: "Skills for organizations, partners, the ecosystem"
source_url: https://claude.com/resources/articles/organization-skills-and-directory
description: "In October, we introduced skills—a way to teach Claude repeatable workflows tailored to how you work. Today we're making skills easier to deploy, discover, and build: organization-wide management for admins; a directory of partner-built skills from Notion, Canva, Figma, Atlassian, and others; and an open standard so skills work across AI platforms."
published: 2025-12-18
---

# Skills for organizations, partners, the ecosystem

In October, we introduced [skills](skills.md)—a way to teach Claude repeatable workflows tailored to how you work. Today we're making skills easier to deploy, discover, and [build](how-to-create-skills.md): organization-wide management for admins; a directory of partner-built skills from Notion, Canva, Figma, Atlassian, and others; and an open standard so skills work across AI platforms.

## Manage skills across your organization

Claude Team and Enterprise plan admins can now provision skills centrally from admin settings. Admin-provisioned skills are enabled by default for all users. Users can still toggle individual skills off if they choose. This gives organizations consistent, approved workflows across teams while letting individual users customize their experience.

## Discover, create, and edit new skills

Creating skills is now simpler. Describe what you want and Claude helps build it, or write instructions directly. For complex workflows, upload skill folders or use the skill-creator. Claude can also help you edit existing skills, and new previews show full contents so you can understand exactly what a skill does before enabling it.

## Skills directory

A growing collection of partner-built skills is now available at [claude.com/connectors](https://claude.com/connectors).

[Video](https://youtu.be/NGAFwBfuiJ8)

Admins can provision these partner skills across their organization, giving teams immediate access to workflows for tools they already use without any custom development.

> “Atlassian’s skills bring our decades of teamwork expertise and best practices to Claude. Now Claude doesn’t just see Jira tickets or Confluence pages, it knows what to do: turning specs into backlogs, generating status reports, surfacing company knowledge, triaging issues, and more.”
>
> — Josh Devenny, Head of Product, Rovo Skills, Atlassian

> “With Skills, Claude now understands how to work within Canva - not just connect to it. Anyone can create full multi-platform campaigns, generate on-brand presentations, and translate content, all with a single, simple prompt.”
>
> — Anwar Haneef, GM & Head of Ecosystem, Canva

> “Skills have made it possible to one-shot deploying AI Agents and MCP servers onto Cloudflare. We're really excited for people to deploy the apps onto Region:Earth from a quick chat.”
>
> — Kate Reznykova, Engineering Manager, Cloudflare Agents

> “Figma skills help teams build higher quality, differentiated products with Claude Code. Now, Claude can better understand the context, details, and intent of designs in Figma and translate those designs into code with accuracy and consistency.”
>
> — Emil Sjölander, Director of Dev Tools, Figma

> “MCP gave us an open foundation for bringing Sentry’s context to developers wherever they work. With skills we can turn that context into focused workflows, and plugins make them easy to ship and keep updated. We’re excited to see how teams use these to build applications and debug issues faster.”
>
> — Cody De Arkland, Head of Developer Experience, Sentry

> “Skills are a powerful way to extend Claude from figuring out a task to actually doing it. Vercel wants to enable everyone to ship sites, apps, and agents. We built the Vercel Deploy Skill alongside the Claude team to allow more people to go from idea to production.”
>
> — Andrew Qu, Chief of Software, Vercel

> “By combining skills with Zapier MCP, organizations get AI that not only knows how work should be done, but actually does it reliably. Skills encode repeatable procedures and best practices; Zapier MCP Tools run them at scale across thousands of apps. The result is faster turnaround, reduced busywork, and repeatable AI-powered processes.”
>
> — Lisa Chapello, Head of AI Platform, Zapier

## An open standard

We're also publishing [Agent Skills](../../agent-skills/home.md) as an open standard. Like MCP, we believe skills should be portable across tools and platforms—the same skill should work whether you're using Claude or other AI platforms. We've been collaborating with members of the ecosystem, and we're excited to see early adoption of the standard.

## Getting started

- **Claude Apps:** Browse the [skills directory](https://claude.com/connectors) and enable in Settings > Capabilities > Skills.
- **Claude Code:** Install from the plugin directory or check skills into your repository.
- **Claude Developer Platform (API):** Use skills via the /v1/skills endpoint. See [documentation](../../api-guides/agents-and-tools/agent-skills/overview.md).

Admins can provision skills org-wide through Admin Settings. Skills require [Code Execution and File Creation](https://claude.ai/settings/capabilities) to be enabled.
