---
title: "Auto mode for custom tools in Claude Managed Agents"
source_url: https://claude.com/changelog/auto-mode-for-custom-tools
description: "Custom tools on Claude Managed Agents can now take any permission policy, auto included, in beta."
published: 2026-12-09
---

# Auto mode for custom tools in Claude Managed Agents

Custom tools on Claude Managed Agents can now take any permission policy, auto included, in beta.

Custom tools in Claude Managed Agents now support the [`auto` permission policy](../../api-guides/managed-agents/permission-policies.md#custom-tools). In auto mode, the server checks each tool call: it allows calls it judges safe, denies ones it judges high-risk, and asks you when it can't tell. To turn it on, set `permission_policy` to `{"type": "auto"}` in the tool's definition.

Your app still runs the tool, so check `evaluated_permission` on each `agent.custom_tool_use` event first. Run the call on `allow`, ask for approval on `ask`, and skip it on `deny`. The latest SDKs' tool runners and environment workers check this for you. Older ones can run denied calls, so update first.

Auto mode for custom tools is in beta for Claude Managed Agents on the Claude API, Claude Platform on AWS, and Claude Models on Google Cloud (Anthropic managed). Custom tools default to `always_allow`.

- **Launch stage:** Beta
- **Product:** Claude Platform, Claude Managed Agents
- **Feature:** Security and compliance
- **Department:** Engineering, Security
- **Account type:** API
- **Related links:** [Docs](../../api-guides/managed-agents/permission-policies.md#custom-tools)
