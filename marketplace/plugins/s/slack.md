---
title: "Slack"
source_url: https://claude.com/marketplace/plugins/slack
description: "Slack AI tools for users and developers: interact with your workspace via the Slack MCP server and use skills to develop Slack apps."
updated: 2026-12-29
---

# Slack

Slack AI tools for users and developers: interact with your workspace via the Slack MCP server and use skills to develop Slack apps.

[Add to Claude](https://claude.ai/plugins/id/e79a19e5-515f-41dd-b522-50bbe7af1759%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install slack@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** [Claude](https://claude.ai/desktop/customize/plugins/new?marketplace=anthropics/knowledge-work-plugins&plugin=slack)
- **Categories:** Engineering, Code, Email and messages, Files and documents
- **Source:** [GitHub](https://github.com/slackapi/slack-mcp-plugin)
- **Listed:** February 2026
- **More info:** [Developer website](https://docs.slack.dev/ai/slack-skills-plugin)

The Slack plugin connects Claude Cowork directly to your Slack workspace through the official Slack MCP server. Surface insights from live conversations, synthesize channel activity, and draft structured updates directly within your team's collaboration environment. Analyze discussions, identify key themes, and turn Slack context into shared, actionable communication without leaving your workflow.

Key capabilities include generating channel summaries and digests, surfacing discussions, drafting announcements and standups, and composing and editing messages to be sent to Slack. By embedding Slack-native search and messaging intelligence, the plugin transforms Slack into the interactive layer where agent insights become team-visible work.

**How to use:**  
After connecting your Slack workspace, interact naturally with your channels and conversations. Try prompts like "Summarize the latest activity in #product", "Find discussions about Q3 planning", "Draft an announcement about the new release", "Generate my standup update from yesterday's activity", or "Create a digest of #eng and #sales this week". The plugin handles authentication, permissions, and Slack formatting automatically.

## What’s included

### Connectors

- **Slack** (Auto-connect): Connects to mcp.slack.com
  - Plugin URL: `https://mcp.slack.com/mcp`
  - Sign-in: Required
  - Tools: `slack_send_message`, `slack_search_public_and_private`, `slack_search_users`, `slack_search_channels`, `slack_search_public`, `slack_read_channel`, `slack_read_thread`, `slack_create_canvas`, `slack_update_canvas`, `slack_read_canvas`, `slack_read_user_profile`

### Skills

- **block-kit**: Use when a developer wants to build or validate Block Kit layouts for Slack messages, modals, or Home tabs: message layouts, modals/forms/dialogs, Home tab interfaces, interactive buttons or menus, or…
- **create-slack-app**: Use when a developer wants to create, scaffold, or bootstrap a new Slack app or agent from scratch with the Slack CLI, or scaffold the project for a new app just created in App Settings (\`--app\`, \`--t…
- **deploy-slack-app**: Use when a developer wants to deploy, host, or run a Slack app somewhere it keeps working after the local process stops, or mentions Railway, Heroku, \`railway up\`, \`git push heroku\`, \`slack deploy\`, a…
- **slack-api**: Use when a developer asks which Slack Web API method does something, needs a method's OAuth scopes or token type, wants to call or test a family.method endpoint (chat.postMessage, conversations.histor…
- **slack-cli**: Use when a developer works with the Slack CLI (slack command) to create, run, or manage a Slack app from the terminal: logging in or authenticating (slack login), adding a team or switching workspaces…
- **slack-docs**: Use when answering a conceptual or how-to question about Slack platform features, or when asked to look up, fetch, or summarize a docs.slack.dev page, including a pasted docs.slack.dev link. Web API m…
- **slack-messaging**: Use when writing, drafting, scheduling, or improving a Slack message, announcement, or reply sent via the Slack MCP tools (slack_send_message, slack_send_message_draft, slack_schedule_message). Covers…
- **slack-search**: Use when locating messages, files, channels, or people across Slack, or gathering context before answering, with the search MCP tools (slack_search_public, slack_search_public_and_private, slack_searc…
- **test-slack-app**: Use when a developer wants to test, try out, smoke-test, verify, or confirm that a Slack app built with the Slack CLI (or a plain Bolt app) actually works, by running it in a developer sandbox or a Fr…

### Commands

- **/channel-digest**: Get a digest of recent activity across multiple Slack channels
- **/draft-announcement**: Draft a well-formatted Slack announcement and save it as a draft
- **/find-discussions**: Find discussions about a specific topic across Slack channels
- **/standup**: Generate a standup update based on your recent Slack activity
- **/summarize-channel**: Summarize recent activity in a Slack channel
