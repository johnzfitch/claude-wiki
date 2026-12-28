---
title: "PostHog"
source_url: https://claude.com/marketplace/plugins/posthog
description: "Access PostHog analytics, feature flags, experiments, error tracking, and insights directly from your AI coding tool. Optionally capture Claude Code sessions to PostHog LLM Analytics."
updated: 2026-12-28
---

# PostHog

Access PostHog analytics, feature flags, experiments, error tracking, and insights directly from your AI coding tool. Optionally capture Claude Code sessions to PostHog LLM Analytics.

[Add to Claude](https://claude.ai/plugins/id/0d5e4efa-bd29-4a82-8efe-1e3f053e048f%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install posthog@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Software and SaaS, AI models and agents, Logs and errors
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/posthog/ai-plugin)
- **Listed:** March 2026
- **More info:** [Developer website](https://posthog.com/docs/model-context-protocol), [Privacy policy](https://posthog.com/privacy)

Connect Claude Code directly to your PostHog analytics platform. This plugin gives you access to 27+ PostHog tools for querying insights, managing feature flags, running A/B experiments, tracking errors, and analyzing LLM costs—all through natural language. Ask questions like "What are my top errors this week?" or "Create a feature flag for 50% of users" and Claude handles the API calls for you.

The plugin includes 12 slash commands for streamlined workflows: `/posthog:flags` for feature flag management, `/posthog:insights` for analytics queries, `/posthog:experiments` for A/B testing, `/posthog:errors` for debugging, `/posthog:dashboards` for dashboard administration, `/posthog:surveys` for user surveys, `/posthog:llm-analytics` for AI usage tracking, and more.

**How to use:** Install with `claude plugin install posthog`, then authenticate via OAuth using the `/mcp` command. Try prompts like "Show me my feature flags", "Create an experiment to test the new checkout flow", "What errors happened in the last 24 hours?", or "Query page views by country". EU Cloud users can append `?region=eu` to the MCP URL, and self-hosted instances are supported via the `POSTHOG_BASE_URL` environment variable.

## What’s included

### Connectors

- **PostHog** (Auto-connect): Sends data to another service
  - Plugin URL: `https://mcp.posthog.com/mcp`
  - Sign-in: Required
  - Tools: `query-run`, `query-generate-hogql-from-question`, `insight-create-from-query`, `insight-get`, `insights-get-all`, `insight-update`, `insight-delete`, `insight-query`, `dashboard-create`, `dashboard-get`, `dashboards-get-all`, `dashboard-update`, `dashboard-delete`, `dashboard-reorder-tiles`, `add-insight-to-dashboard`, `create-feature-flag`, `feature-flag-get-definition`, `feature-flag-get-all`, `update-feature-flag`, `delete-feature-flag`, `experiment-create`, `experiment-get`, `experiment-get-all`, `experiment-results-get`, `experiment-update`, `experiment-delete`, `survey-create`, `survey-get`, `surveys-get-all`, `survey-update`, `survey-delete`, `survey-stats`, `surveys-global-stats`, `action-create`, `action-get`, `actions-get-all`, `action-update`, `action-delete`, `list-errors`, `error-details`, `logs-query`, `logs-list-attributes`, `logs-list-attribute-values`, `event-definitions-list`, `event-definition-update`, `properties-list`, `get-llm-total-costs-for-project`, `execute-sql`, `read-data-schema`, `read-data-warehouse-schema`, `organizations-get`, `organization-details-get`, `switch-organization`, `projects-get`, `switch-project`, `entity-search`, `docs-search`

### Commands

- **/llma-cc-ingest**: Manually send a Claude Code session log to PostHog LLM Analytics
- **/llma-cc-setup**: Set up PostHog LLM Analytics to capture Claude Code sessions
- **/llma-cc-status**: Check if Claude Code sessions are being sent to PostHog LLM Analytics

### Agents

- **error-analyzer**: Analyze multiple PostHog errors in parallel to identify patterns, root causes, and prioritize fixes based on user impact.

### Hooks

- **PreToolUse**: Runs before a tool call
- **SessionEnd**: Runs when a session ends
