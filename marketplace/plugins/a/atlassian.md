---
title: "Atlassian MCP"
source_url: https://claude.com/marketplace/plugins/atlassian
description: "Connect to Atlassian products including Jira and Confluence. Search and create issues, access documentation, manage sprints, and integrate your development workflow with Atlassian's collaboration tools."
updated: 2026-12-28
---

# Atlassian MCP

Connect to Atlassian products including Jira and Confluence. Search and create issues, access documentation, manage sprints, and integrate your development workflow with Atlassian's collaboration tools.

[Add to Claude](https://claude.ai/plugins/id/acf1c96e-d9cd-4f72-8565-61dcf1cf7e2c%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install atlassian@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code, Files and documents, Automation and workflows, Pull requests, Reference docs, Tickets and tasks
- **Source:** [GitHub](https://github.com/atlassian/atlassian-mcp-server)
- **Listed:** December 2025

Connect Claude Code to your Atlassian Cloud products including Jira, Confluence, and Compass. Search across your organization's knowledge base, create and manage issues, generate status reports, and automate common workflows—all through natural language commands. The integration uses OAuth 2.1 authentication and respects your existing Jira and Confluence permissions.

Key capabilities include searching and summarizing content across Jira, Compass, and Confluence, creating issues and pages via natural language, and automating workflows like converting meeting notes into Jira tickets or turning specification documents into organized backlogs with proper Epic hierarchies.

**How to use:** After connecting your Atlassian Cloud account, try prompts like "Create Jira tasks from these meeting notes", "Generate a weekly status report for the Engineering project and publish to Confluence", "Search our Confluence for documentation about the authentication system", or "Convert this spec document into a backlog with an Epic and child tickets".

Available skills include `/capture-tasks-from-meeting-notes` to extract action items and create assigned Jira tickets, `/spec-to-backlog` to convert Confluence specs into structured Jira backlogs, `/generate-status-report` to create and publish project updates, `/search-company-knowledge` to query your internal documentation, and `/triage-issue` to categorize and prioritize issues.

## What’s included

### Connectors

- **Atlassian** (Auto-connect): Connects to mcp.atlassian.com
  - Plugin URL: `https://mcp.atlassian.com/v2/mcp`
  - Sign-in: Required
  - Tools: `atlassianUserInfo`, `getAccessibleAtlassianResources`, `discover`, `executeRead`, `executeWrite`, `executeDestructive`, `getJiraIssue`, `createJiraIssue`, `editJiraIssue`, `transitionJiraIssue`, `addOrEditJiraIssueComment`, `searchJiraIssuesUsingJql`, `getConfluenceContent`, `createConfluenceContent`, `updateConfluenceContent`, `searchConfluence`, `getTeamworkGraphContext`, `getTeamworkGraphObject`, `addTeamworkGraphContext`, `search`, `getLoomVideo`

### Skills

- **assess-release**: Assess whether a release, fix version or milestone is ready to ship using Teamwork Graph across Jira, Projects, Confluence, connected code, deployments and chat. Answers in the conversation first with…
- **atlassian-design**: Apply the Atlassian Design System (ADS) to artifacts, pages, mockups and prototypes, using official tokens (light and dark), type, spacing, elevation, icons, component recipes, smart links, content an…
- **atlassian-mcp-code-search**: Find source, callers, and API consumers outside the local workspace using the Atlassian MCP code search operations (searchCode, getCodeFile, scanCodeRepo, listCodeDirectory). Use whenever an answer ne…
- **before-you-start**: Before starting an idea, plan or project, find who in the organisation is already doing, or has done, something similar, using Teamwork Graph across Projects, Jira, Confluence and connected tools. Ans…
- **capture-tasks-from-meeting-notes**: Analyze meeting notes to find action items and create Jira tasks for assigned work. When an agent needs to: (1) Create Jira tasks or tickets from meeting notes, (2) Extract or find action items from n…
- **catch-up**: Catch the current user up on a period they were away, across their own work or a project, goal, space, epic or topic, using Teamwork Graph across Jira, Confluence, Projects, Goals, Loom, the calendar…
- **decision-trace**: Trace a decision to its records: what was decided, when, who decided, the options considered, and whether it was revisited or reversed. Uses Teamwork Graph to find decision pages, DACIs, registers, me…
- **dependency-map**: Map what a project, goal, epic, team or service depends on and what depends on it, across teams and tools, using Teamwork Graph and Projects and Jira records. Answers in the conversation first with de…
- **generate-status-report**: Generate project status reports from Jira issues and publish to Confluence. When an agent needs to: (1) Create a status report for a project, (2) Summarize project progress or updates, (3) Generate we…
- **how-it-works**: Explain how a product behaviour works in plain language from the code that decides it. Searches connected Bitbucket and GitHub code, checks Confluence, Jira, chat and docs, and finds ownership from re…
- **jira-sprint-dashboard**: Create a visual Jira sprint dashboard from Jira project, space, sprint, board, filter, JQL, work item keys, or Jira URL data. Use when the user asks for a Jira sprint dashboard, standup dashboard, spr…
- **search-company-knowledge**: Search across company knowledge bases (Confluence, Jira, internal docs) to find and explain internal concepts, processes, and technical details. When an agent needs to: (1) Find or search for informat…
- **spec-to-backlog**: Automatically convert Confluence specification documents into structured Jira backlogs with Epics and implementation tickets. When an agent needs to: (1) Create Jira tickets from a Confluence page, (2…
- **teamwork-graph-context**: Gather context for a skill from Teamwork Graph through the Atlassian Rovo MCP server, across Atlassian and connected third-party tools such as Slack, Google Drive, GitHub, Zendesk and Salesforce. Fall…
- **triage-issue**: Intelligently triage bug reports and error messages by searching for duplicates in Jira and offering to create new issues or add comments to existing ones. When an agent needs to: (1) Triage a bug rep…
