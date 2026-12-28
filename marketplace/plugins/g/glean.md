---
title: "Glean"
source_url: https://claude.com/marketplace/plugins/glean
description: "Use Glean to search your company's knowledge, chat with Glean Assistant, and discover and use the skills and connected tools available to your organization."
updated: 2026-12-28
---

# Glean

Use Glean to search your company's knowledge, chat with Glean Assistant, and discover and use the skills and connected tools available to your organization.

[Add to Claude](https://claude.ai/plugins/id/0a865e72-01e6-4e49-9194-dfb7e4f8169a%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Engineering, Claude history, Code, Contacts and leads, Reference docs
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/gleanwork/claude-plugins/tree/HEAD/plugins/glean)
- **Listed:** September 2026
- **More info:** [Developer website](https://docs.glean.com/administration/platform/mcp/about)

## What’s included

### Connectors

- **Glean Plugin**: Runs on your computer

### Skills

- **catch-up**: Catch up on what you missed while away — meetings, decisions, action items, mentions, and important threads from a defined time window. Trigger phrases include "what did I miss", "catch me up", "I was…
- **code-owners**: Identify who owns, maintains, or has expertise in a specific code area — use when asked who to talk to about a system, who to request a code review from, or who has been actively working in a codebase…
- **codebase-context**: Gather architectural context about an internal system from code and documentation across the organization — use when asked to understand a system's architecture, find its repos, or get an overview bef…
- **find-examples**: Find usage examples of an API, library, or code pattern across internal repositories — use when looking for how other teams use an internal API, library, or pattern before implementing something new.
- **find-expert**: Find subject matter experts on a topic, technology, or internal system by combining real expertise signals (code contributions, document authorship, and meeting or discussion activity) rather than rel…
- **glean_run**: Discover and run Glean skills for enterprise app tasks
- **meeting-prep**: Prepare for an upcoming meeting — surface context from past meetings, related docs, and attendee information. Trigger phrases include "prep for my meeting", "context for the meeting", "what should I k…
- **onboarding**: Get up to speed on a new team, project, or area — surface key people, foundational docs, current priorities, and recent activity. Trigger phrases include "onboard me on", "get me up to speed on", "int…
- **plan-prep**: Research enterprise context before plan mode — surface design docs, similar implementations, stakeholders, and related systems before architecting or designing a feature.
- **project-awareness**: Quick project context — surface a project's status, owner, recent activity, and key links. Use when the user wants a fast situational read on a project (trigger phrases include what's the status of, w…
- **project-handoff**: Generate a comprehensive handoff document so someone new can take over a project — current state, key people, essential knowledge, open items, and a first-30-days plan. Use when the user is handing of…
- **search**: Search Glean enterprise knowledge - use for find the doc about, search for, where is, look up, search company knowledge, search Glean for; returns vetted results with freshness and authority indicator…
- **similar-code**: Find similar implementations and prior art for a code pattern across internal repositories — use when checking whether something already exists internally before building it, or looking for reference…
- **skill-creation-guide**: Guide the user through authoring a new agent skill — when a skill is worth creating, the SKILL.md format, progressive disclosure, and common pitfalls. Also covers discovering skill opportunities from…
- **stakeholders**: Identify people who need to approve, consult on, or be informed about a change or project — use when someone asks who needs to know about a change, who should be looped in, who needs to approve, who s…
- **using-glean**: Use Glean MCP tools to answer questions about company documents, internal wikis, policies, RFCs, design docs, people, teams, meetings, decisions, action items, email, calendar events, internal code, a…
- **using-glean-code**: Search and analyze internal source code across the organization's repositories — use when asked how something is implemented, where the code for a system lives, who has been working on a codebase, or…
- **using-glean-productivity**: Synthesize the user's own work activity, priorities, and recent context using Glean — use when the user asks about their recent work, what they accomplished, what is urgent, what needs their attention…
- **verify-rfc**: Verify an RFC or design doc against the actual implementation — find drift, missing pieces, and undocumented changes. Trigger phrases include "verify the RFC", "compare design doc to implementation",…

### Agents

- **activity-analyzer**: Analyzes user activity data to categorize by priority, identify patterns, and extract accomplishments
- **codebase-navigator**: Navigates internal code repositories to find implementations, understand patterns, and trace dependencies across systems via Glean code search
- **doc-reader**: Reads and analyzes enterprise documents to extract key information, requirements, or structured summaries
- **enterprise-searcher**: Searches enterprise knowledge across documents, Slack, email, and other sources to find relevant information on a topic
- **meeting-analyzer**: Searches and analyzes meeting transcripts to extract decisions, action items, and key discussion points
- **people-finder**: Finds people by role, expertise, activity, or organizational relationship using employee search and activity signals
- **plan-prep-researcher**: Research enterprise context and similar patterns for planning tasks
- **project-synthesizer**: Gathers and synthesizes all project-related information from multiple sources
- **skill-generator**: Generates properly formatted SKILL.md files following best practices
- **work-pattern-analyzer**: Analyzes Glean data to identify skill automation opportunities

### Hooks

- **PreToolUse**: Runs before a tool call
- **SessionStart**: Runs when a session starts
