---
title: "Sana from Workday"
source_url: https://claude.com/marketplace/plugins/sana-from-workday
description: "Use Sana in Claude to get answers and take action in Workday without switching tools. Sana uses only the Workday information each person is allowed to see. The same permissions, approval chains, and business rules apply to every answer and action. Use is subject to your Workday Universal Main Subscription Agreement (UMSA) and the End-User License Agreement…"
updated: 2026-12-28
---

# Sana from Workday

Use Sana in Claude to get answers and take action in Workday without switching tools. Sana uses only the Workday information each person is allowed to see. The same permissions, approval chains, and business rules apply to every answer and action. Use is subject to your Workday Universal Main Subscription Agreement (UMSA) and the End-User License Agreement (https://www.workday.com/en-us/legal/end-user-agreement.html). Capabilities depend on your organization’s entitlements and configuration.

[Add to Claude](https://claude.ai/plugins/id/4b80ba1c-a069-4887-90a1-c110b2297063%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** Workday
- **Categories:** HR, Contacts and leads, Files and documents, Tickets and tasks
- **Source:** [GitHub](https://github.com/workday/everywhere/tree/HEAD/plugins/sana)
- **Listed:** October 2026
- **More info:** [Developer website](https://github.com/Workday/everywhere), [Documentation](https://collaborate.workday.com/t5/Workday-for-Teams-Slack-Copilot/Announcement-Sana-for-Claude-is-now-GA/ta-p/2333395), [Support](https://www.workday.com/en-ca/services/support.html), [Privacy policy](https://www.workday.com/en-us/privacy.html), [Terms of service](https://www.workday.com/en-us/legal/end-user-agreement.html)

## What’s included

### Connectors

- **Sana from Workday**: Sends data to another service
  - Sign-in: Required
  - Tools: `get_workday_plugin_run_status`, `send_a2ui_action_to_workday_plugin`, `send_action_to_workday_plugin`, `send_query_to_workday_plugin`

### Skills

- **using-workday-design**: The shared look-and-feel for rendering Workday data as a page. Load this whenever a Sana skill produces a visual artifact — a snapshot page, card, or chart — so the result reads as Workday's own produ…
- **workday**: Workday HR assistant for any question about the user's employer, workforce, or HR. Before the first Workday call, read the live workday-agent-routing skill and the skill for that call when the host ca…
- **workday-agent-dialogue**: Use after Workday routing has already selected an agent, before you send the agent message. Batch related parts into one message and confirm an agent write with the user. Do not use for a catalog tool…
- **workday-onboard**: Build the personal Workday onboard card. Invoke only when the user runs workday-onboard or asks for their Workday onboard card. One agent query for the signed-in worker's name, job title, and work loc…
- **workday-tools-only**: Use when a Workday session has tools but cannot read MCP resources (no ListMcpResourcesTool or ReadMcpResourceTool). Prefer list_workday_plugin_skills and get_workday_plugin_skill as the substitute fo…
