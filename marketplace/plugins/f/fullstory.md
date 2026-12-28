---
title: "Fullstory"
source_url: https://claude.com/marketplace/plugins/fullstory
description: "Connect Claude to Fullstory to query behavioral analytics, session replays, and customer experience insights."
updated: 2026-12-28
---

# Fullstory

Connect Claude to Fullstory to query behavioral analytics, session replays, and customer experience insights.

[Add to Claude](https://claude.ai/plugins/id/fc2dd62f-1fae-4bd1-bcc6-dfa8a5f8ae63%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install fullstory@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Product, Logs and errors, Websites
- **Source:** [GitHub](https://github.com/fullstorydev/fullstory-skills)
- **Listed:** April 2026
- **More info:** [Developer website](https://www.fullstory.com/), [Documentation](https://developer.fullstory.com/mcp/introduction/), [Support](https://help.fullstory.com/), [Privacy policy](https://www.fullstory.com/legal/privacy-policy/), [Terms of service](https://www.fullstory.com/legal/terms-and-conditions/)

Connect Claude to Fullstory to query behavioral analytics, session replays, and customer experience insights.

## What’s included

### Connectors

- **Fullstory**: Connects to api.fullstory.com
  - Plugin URL: `https://api.fullstory.com/mcp/fullstory`
  - Sign-in: Required
  - Tools: `build_dashboard`, `build_funnel`, `build_journey`, `build_metric`, `build_multi_metric`, `build_segment`, `compute_dashboard`, `compute_funnel`, `compute_journey`, `compute_metric`, `discover_groups`, `discover_org_context`, `get_dashboard`, `get_funnel`, `get_funnel_sessions`, `get_journey`, `get_managed_funnels`, `get_metric`, `get_multi_metric_sessions`, `get_opportunities`, `get_opportunity`, `get_opportunity_stats`, `get_pages`, `get_segment`, `get_session_events`, `get_sessions`, `get_sessions_for_journey`, `get_sessions_for_opportunity`, `get_view_counts`, `list_orgs`, `review-close`, `review-open`, `review-snapshot`, `review-summary`, `review-zoom`, `session_close`, `session_diff`, `session_get_a11y_tree`, `session_open`, `session_screenshot`, `session_view`, `update_dashboard`, `update_funnel`, `update_journey`, `update_metric`, `update_segment`

### Skills

- **comparisons**: How to structure A vs B comparisons in Fullstory — when to use dimensionality (event/session properties) vs separate segments (user-level properties), and why the distinction matters for correctness.
- **friction-analysis**: Finds where users struggle on a page or flow and whether a suspected problem is real. Ranks Fullstory's frustration and error signals, separates real problems from buttons people are meant to click ma…
- **general-analysis**: Fullstory analytics workflow — the default way to answer any question about user behavior. Use whenever someone asks how many, what percentage, which pages, whether something is trending, where users…
- **idea-generation**: Finds product improvement ideas a team has not already considered. Searches the metrics, segments and funnels the team already built, builds the ones that are missing, measures how many users each ide…
- **session-review**: Use when diagnosing user-reported issues, investigating bugs, analyzing user behavior, or validating UI correctness using Fullstory session recordings.

### Agents

- **session-context**: Reviews a single FullStory session in an isolated context window and answers a specific task about it. Use this agent whenever you review or read a session, so session data stays out of the main conte…
