---
title: "Circleback"
source_url: https://claude.com/marketplace/plugins/circleback
description: "Circleback conversational context integration. Search and access meetings, emails, calendar events, and more."
updated: 2026-12-28
---

# Circleback

Circleback conversational context integration. Search and access meetings, emails, calendar events, and more.

[Add to Claude](https://claude.ai/plugins/id/4ded7c02-18e2-411b-a6cd-e0785e960ba1%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install circleback@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Claude history, Email and messages, Events and tickets
- **Source:** [GitHub](https://github.com/circlebackai/claude-code-plugin)
- **Listed:** January 2026

Circleback brings your meeting notes, transcripts, emails, and calendar events directly into Claude Code. Search across your entire conversational history to find relevant context from past meetings, review action items, or recall what was discussed with specific people or companies.

The plugin connects to Circleback's hosted MCP server using secure OAuth authentication. Access meeting transcripts, search through emails, look up calendar events, and find information about people and companies you've interacted with—all without leaving your development workflow.

**How to use:** Once connected, you can ask Claude natural questions about your meeting data. Try prompts like "What did we discuss in last week's product meeting?", "Find all meetings with the engineering team this month", "What action items came out of my call with [client name]?", or "Search my emails for discussions about the API integration project".

## What’s included

### Connectors

- **Circleback**: Connects to circleback.ai
  - Plugin URL: `https://circleback.ai/api/mcp`
  - Sign-in: Required
  - Tools: `SearchMeetings`, `SearchTranscripts`, `GetTranscriptsForMeetings`, `ReadMeetings`, `FindProfiles`, `FindDomains`, `SearchCalendarEvents`, `SearchEmails`, `SearchSupportArticles`
