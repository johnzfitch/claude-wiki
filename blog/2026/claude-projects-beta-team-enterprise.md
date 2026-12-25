---
title: "Claude projects are now in beta on Team and Enterprise plans"
source_url: https://claude.com/resources/articles/claude-projects-beta-on-team-and-enterprise
description: "Claude projects are in beta on Team and Enterprise plans, so members can run bigger projects with Claude, from research and documents to code."
published: 2026-11-30
---

# Claude projects are now in beta on Team and Enterprise plans

Start one conversation, and Claude runs the work in parallel threads.

We're bringing the [redesigned projects experience](projects-redesigned.md) to Team and Enterprise plans. Each project gives you one conversation for work that would otherwise take several chats, from research and documents to code.

Send Claude every ask and fix as it comes to you, and it sorts each one into its own [thread](../../claude-code/claude-projects.md) and runs them in parallel. New work builds on what the project already knows, so decisions you've made carry forward. You see what's finished and what needs you in one place.

Claude projects work on the web and in the desktop and mobile apps, so you can steer any thread from your computer or phone.

*[Image: Claude replies to one launch ask by starting three threads in a project]*

## What changes for Team and Enterprise members

Until now, projects were folders that grouped your chats with files and instructions, and you started each chat yourself. Now each new project has a main chat, called the coordinator, where you describe the work and Claude helps manage and guide it to completion by creating threads.

You can follow progress in that chat or open any thread to direct the details. Every new thread gets a head start from the project's instructions, and cloud threads also draw on its memory, so they already know what you've decided and keep working after you close your laptop. Each new project opens from both the Chat and Code tabs and isn't shared with other members.

Your existing projects are now called classic projects and keep working as they do today, so members can still create them and see both kinds in one list.

Upgrading a classic project is optional and only the member who created it can do so, though shared projects and some others can't be upgraded, and organizations with custom data retention can't upgrade at launch. An upgrade archives the original, which you can restore later, though work done in the new project doesn't move back to it.

## What you can do with a project

A project fits any job you'd otherwise split across several chats. A few ways to use one:

- **Get ready for a launch:** ask Claude to prepare for a launch, and it builds the launch page, writes the support FAQ, and drafts the announcement email in separate threads.
- **Find patterns in support tickets:** upload a ticket export and ask for the 10 most common integration mistakes, and Claude writes them up in the project so later threads can build on them.
- **Change every repository at once:** ask Claude to bring every service up to a new lint config, and it runs a thread for each repository, each with its own pull request.
- **Work through a migration:** ask Claude to move an app off a deprecated library, and it splits the work into threads that follow the project's instructions, while new bugs go into the same conversation.

## What admins control

Projects aren't available to some organizations, including those with the HIPAA-ready configuration, zero data retention (Claude Code included), customer-managed encryption keys, some custom data retention settings, or access through a third-party provider, such as Amazon Bedrock.

As the Project coordinator setting rolls out, Owners can turn on projects in [Organization settings > Projects](https://claude.ai/admin-settings/projects).

A project uses plan limits faster than a single chat does. Use is billed by where the project was created (as Cowork from the Chat tab or as Claude Code from the Code tab), and prices don't change on either plan. On Enterprise, project tags, like cost codes, can be added to new projects by the member who created them, with some limits, and projects upgraded after November 30 keep their tags.

## Getting started

Once an Owner [turns projects on](https://claude.ai/admin-settings/projects) for your organization, open Projects in the sidebar on the web or in the Claude desktop or mobile app, and select New project. The [Projects documentation](../../claude-code/claude-projects.md) covers setup and limits.
