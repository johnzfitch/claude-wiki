---
title: "Features"
source_url: https://claude.com/docs/third-party/claude-desktop/feature-matrix
description: "Feature comparison between Claude Enterprise and Claude Desktop on third-party (3P)"
updated: 2026-12-31
---

# Features

Claude Desktop on third-party (3P) is a deployment mode of Claude Desktop that routes all model inference through [a provider you configure](overview.md). Pricing is token-based consumption billed by your cloud provider, with no seat licensing.

## Key differences from Claude Enterprise

The Claude Enterprise features in this table are enduring differences between Claude Enterprise and Claude Desktop on 3P. Anthropic doesn't have the technical ability to bring these features to Claude Desktop on 3P based on its local and third-party [architecture](overview.md#architecture).

| Feature | Claude Enterprise | Claude Desktop on 3P |
| --- | :---: | :---: |
| [Connect to your cloud provider for inference](configuration.md#connection) | No | **Yes** |
| [Data residency in multiple regions](overview.md#data-residency-and-international-deployment) | No | **Yes** |
| [Conversation history stored on device](data-storage.md#where-data-lives) | No | **Yes** |
| Mobile and claude.ai web-based access | **Yes** | No |
| Sessions in Anthropic's cloud | **Yes** | No |
| Sharing between users | **Yes** | No |
| Voice mode | **Yes** | No |
| [Claude Tag](../../claude-tag/overview.md) | **Yes** | No |
| Claude Security | **Yes** | Only as a [plugin](../../../claude-code/claude-security.md) in the Code tab |

## Features in Claude Desktop on 3P

Some features have limits or need setup, described in [Good to know about Claude Desktop on 3P](#good-to-know-about-claude-desktop-on-3p).

Claude Desktop on 3P is administered from the web-based [admin console](admin-console.md), and can also be configured through [MDM](mdm.md) or a [bootstrap server](bootstrap.md).

- **Everyday work**

  * [Chat](chat.md)
  * [Claude tab](unified-claude.md)
  * Projects
  * Artifacts
  * [Design and Slides](design-and-slides.md)
  * [Memory](data-storage.md#memory)
  * [Scheduled tasks](scheduled-tasks.md)
  * [Code execution for analysis](chat.md#advanced-file-analysis)
  * [File access, upload, and export](local-access.md)
  * Global languages
  * [Auto mode in the Claude tab](configuration.md#automodeenabled)
- **Web and browser**

  * [Built-in browser](browser.md#built-in-browser)
  * [Web search](web-tools.md#web-search)
  * [Claude in Chrome](browser.md#claude-in-chrome)
- **Connectors and extensions**

  * [Microsoft 365](connectors-m365.md) and [GitHub](connectors-github.md) connectors
  * [Local MCP](extensions.md#user-extensions)
  * [Remote MCP](managed-mcp-servers.md)
  * [Skills, plugins, and hooks](extensions.md)
  * [Plugin marketplaces](plugin-marketplaces.md)
- **Code**

  * [Code](code.md)
  * [Auto mode in Code](configuration.md#automodeenabled)
  * [Fast mode in Code](models.md#offer-fast-mode-in-code)
  * [SSH remote Code sessions](ssh-remote-sessions.md)
  * [iOS Simulator](code.md#ios-simulator)
- **Administration**

  * [Admin console](admin-console.md)
  * [Endpoint or gateway configuration](configuration.md#connection)
  * [Skills, hooks, and plugins distribution](extensions.md#provide-connectors-and-plugins)
  * [Skill scanning](extensions.md#skill-scanning)
  * [Status line](status-line.md)
  * [Organization announcement](configuration.md#organizationannouncement)
  * [MCP server allowlist](extensions.md#controlling-user-extensions)
  * [Feature toggles](configuration.md#capabilities)
  * [Ready-made projects for users](unified-claude.md#give-users-ready-made-projects)
  * [Incognito chats for users](unified-claude.md#let-users-start-incognito-chats)
  * [Auto-updates](updates.md)
  * [Per-user usage caps](configuration.md#inferencemaxtokensperwindow)
  * [User management via UI](admin-console.md#set-up-the-admin-console)
  * [RBAC](admin-console.md#per-group-permission-policies)
- **Monitoring and retention**

  * [OpenTelemetry export](telemetry-export.md)
  * [Turning off telemetry](telemetry.md#telemetry-categories)
  * [Data retention policies](data-storage.md#automatic-deletion-of-idle-sessions)

## Good to know about Claude Desktop on 3P

**Notes on setup, limits, monitoring, and data handling**

| Topic | What to know |
| --- | --- |
| Sessions and scheduled tasks | Sessions are local, except [Code sessions over SSH](ssh-remote-sessions.md), and the device must be awake to run long processes and scheduled tasks. If a [scheduled task](scheduled-tasks.md) is missed because the device is asleep, it runs when the device wakes up. |
| Memory | [Memory](data-storage.md#memory) in Claude Desktop on 3P is stored on the device, not on Anthropic infrastructure. Nightly summary generation is not available in Chat on 3P. In Claude Desktop 19.56994.0 or later, Claude can [search the user's earlier chats and tasks](data-storage.md#access-between-chats-and-tasks) on the device. What Claude reads becomes part of the conversation, which goes to your inference provider. See [Data handling by provider](overview.md#data-handling-by-provider). |
| Web search | Amazon Bedrock deployments and gateways that do not forward Anthropic server tools need a [web search provider](web-tools.md#web-search-options) configured first. |
| Claude in Chrome | Claude in Chrome works with Claude Desktop on 3P only in organizations managed from the [Enterprise Admin Console](admin-console.md). |
| Auto mode in the Claude tab | A task in the Claude tab offers the **Auto** mode, which needs a [model that supports it](../../../claude-code/permission-modes.md#eliminate-permission-prompts-with-auto-mode), when an administrator sets [`autoModeEnabled`](configuration.md#automodeenabled) to `true`. A new task then starts in the mode that the user last picked on the device, or in **Manual** if the user hasn't picked one. Scheduled tasks have [their own permission mode](scheduled-tasks.md#permission-mode-of-a-scheduled-task-in-the-claude-tab). |
| Skip all approvals in the Claude tab | In Claude Desktop 20.3155.0 or later, a task in the Claude tab offers the **Skip all approvals** mode when an administrator sets [`skipApprovalsEnabled`](configuration.md#tasks-that-skip-all-approvals) to `true`. |
| User management via UI and RBAC | With the [Enterprise Admin Console](admin-console.md), administrators add users and groups, connect single sign-on and SCIM, assign administrator roles, and set per-group permission policies from **Organization settings** on claude.ai. Deployments configured through MDM or a bootstrap server manage access through those channels. |
| Monitoring | Many capabilities of the Compliance API and Analytics API can be achieved via [OpenTelemetry export](telemetry-export.md) to your own collector. In organizations managed from the [Enterprise Admin Console](admin-console.md), you can turn on the Compliance API and [read administrator activity](admin-console-analytics.md#audit-administrator-changes) from its Activity Feed. |
| Telemetry | Claude Desktop on 3P sends [crash reports and product analytics](telemetry.md#telemetry-categories) to Anthropic by default. This telemetry contains no prompt or response content, and you can fully disable it via managed configuration. |
| Data handling | [Data handling](overview.md#data-handling-by-provider) at the inference endpoint depends on the provider you configure. |
