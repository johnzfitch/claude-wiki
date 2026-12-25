---
title: "Move Claude Code CLI users"
source_url: https://support.claude.com/en/articles/18466061-move-claude-code-cli-users
description: "If your developers use the Claude Code CLI, set it up separately from the desktop app."
updated: 2026-11-16
---

# Move Claude Code CLI users

If your developers use the Claude Code CLI, set it up separately from the desktop app. The desktop app takes its provider settings from its Claude Desktop on 3P configuration, **[not from `ANTHROPIC_BASE_URL` or `settings.json`](../../claude-code/llm-gateway-connect.md)**, and **[passes them to the Code sessions it starts](../../claude-apps/third-party/claude-desktop/code.md)**. The CLI reads environment variables, settings files, and **[Claude Code managed settings](../../claude-code/managed-settings.md)**, which use **[a separate policy key](../../claude-code/admin-setup.md)**.

> This guide is for admins of organizations on Claude Enterprise plans.

This article is part of **[Move from Claude Enterprise to Claude Desktop on a cloud provider](move-enterprise-desktop-cloud-provider.md)**, which defines the terms wave, overlap period, and cutoff date.

**[The CLI and everything that runs locally work on every provider](../../claude-code/feature-availability.md)**. After the move, developers sign in differently, your policies reach their computers differently, and some features aren't available.

## Connect the CLI to your provider

Set the provider variables for **[Amazon Bedrock](../../claude-code/amazon-bedrock.md)**, **[Google Cloud](../../claude-code/google-vertex-ai.md)**, **[Microsoft Foundry](../../claude-code/microsoft-foundry.md)**, or an **[LLM gateway](../../claude-code/llm-gateway-connect.md)**. Developers **[don't need a claude.ai browser login](../../claude-code/authentication.md)**. With a gateway, set both the base URL and a gateway credential. With only the base URL, **[a saved claude.ai login stays the active credential](../../claude-code/llm-gateway.md)**, so its limits and billing still apply. Before a team rollout, **[pin your model versions](../../claude-code/third-party-integrations.md)**.

## Deliver policy to each device

**[Server-managed settings don't apply](../../claude-code/server-managed-settings.md)** when a third-party provider or a custom base URL is set. Move those policies to **[managed settings on the device](../../claude-code/managed-settings.md)**. You can deliver them as a `managed-settings.json` file, the `com.anthropic.claudecode` macOS profile, or the `HKLM\SOFTWARE\Policies\ClaudeCode` registry key. They take priority over user and project settings, apart from a few security-sensitive keys where a stricter value from a lower level still counts.

- **Limit which providers a computer can use:** Set **[`allowedProviders`](../../claude-code/third-party-integrations.md)** (Claude Code v2.1.285 or later). During the overlap period, **[a list such as `["anthropic", "bedrock"]`](../../claude-code/authentication.md)** lets developers use either one. After the move, list only the new provider. Keep "anthropic" on computers where users stay signed in to claude.ai in Claude Desktop, because their Cowork sessions are refused without it. For a gateway reached through `ANTHROPIC_BASE_URL`, list `"customEndpoint"` and put the gateway URL in the `env` block of the same managed source.
- **Remove old login settings:** With gateway credentials, **[remove `forceLoginMethod` and `forceLoginOrgUUID`](../../claude-code/llm-gateway-rollout.md)**, because either key blocks gateway credentials at startup. On a cloud provider, those keys **[block a session only while certain credentials are still on the computer](../../claude-code/authentication.md)**: `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, an `apiKeyHelper` credential, or an API key saved by an earlier Claude Console login.

Developers can run `/status` to see the active provider and where their settings come from. For telemetry, network hosts, and updates, see **[Data usage](../../claude-code/data-usage.md)**, **[Enterprise network configuration](../../claude-code/network-config.md)**, and **[Advanced setup](../../claude-code/setup.md)**.

## Track cost and usage

On Bedrock, Google Cloud, and Foundry, usage is **[billed per token to your cloud account](../../claude-code/costs.md)**, and cost controls are in your cloud billing console. Through a gateway, usage is **[billed per token to whoever owns the credential the gateway forwards](../../claude-code/llm-gateway.md)**. The claude.ai analytics dashboards and the Claude Code Analytics API don't cover this usage. For reporting by user, use **[OpenTelemetry](../../claude-code/monitoring-usage.md)** or an LLM gateway.

## What carries over for developers

| Item | After the move | What to do |
| --- | --- | --- |
| Settings, `CLAUDE.md`, auto memory, skills, subagents, commands, hooks, plugins, and MCP servers | They stay. They live in **[`~/.claude`, `~/.claude.json`, and the project folder](../../claude-code/claude-directory.md)**. | Nothing, unless you log out (see below). Leave these folders in place during any cleanup. |
| Local session transcripts | They stay in `~/.claude/projects/` until **[`cleanupPeriodDays`](../../claude-code/claude-directory.md)** removes them. The default is 30 days. **[`claude --continue` and `claude --resume`](../../claude-code/sessions.md)** reopen them. | Test resuming a session in your pilot. On Bedrock, Google Cloud, and Foundry, **[the session's earlier model isn't restored](../../claude-code/model-config.md)**. If a gateway's upstream rejects an earlier thinking signature, Claude Code **[drops the earlier thinking blocks and retries](../../claude-code/llm-gateway-protocol.md)**. |
| Cloud sessions | Anthropic stores them under the Claude account. **[`--cloud` isn't available](../../claude-code/claude-code-on-the-web.md)** when Claude Code is configured for a third-party provider, and `--resume` doesn't list cloud sessions. | Before the move, pull each session you need into the terminal with `--teleport`. It makes a local copy. It needs a claude.ai sign-in, a clean working tree, a checkout of the same repository, and the session's branch pushed to the remote. |
| Connectors from claude.ai | **[Not loaded](../../claude-code/mcp.md)** when a third-party provider is active. | Add them as MCP servers at user or project scope, or deploy them through managed MCP configuration. Some Anthropic-hosted connectors, such as Microsoft 365, Gmail, and Google Calendar, **[don't support sign-in from a server you add yourself](../../claude-code/mcp.md)**, so plan a different server for those. |
| Skills synced from claude.ai | **[Skill sync doesn't run](../../claude-code/skills.md)** in sessions on Bedrock, Google Cloud, or Foundry, or when a gateway credential replaces the claude.ai sign-in. Skills synced earlier stay on disk in `~/.claude/skills/synced/`. | Copy any skill you rely on from `~/.claude/skills/synced/` into `~/.claude/skills/`. |
| Plugins synced from claude.ai | **[Neither downloaded nor loaded](../../claude-code/plugins/loading.md)** in sessions on Bedrock, Google Cloud, or Foundry, because those sessions **[don't fetch feature flags from Anthropic](../../claude-code/env-vars.md)**. The same is true when `ANTHROPIC_AUTH_TOKEN` or `apiKeyHelper` supplies the credential. | Reinstall them from a marketplace, if one carries them. |
| Features that need a claude.ai sign-in | **[Not reachable from a provider](../../claude-code/feature-availability.md)**. These include cloud sessions, Routines, managed Code Review, Ultrareview, Remote Control, the Chrome extension, and voice dictation. Channels and the analytics dashboard are also unavailable on Bedrock, Google Cloud, and Foundry. So are the Advisor and Code Mode. The CLI's web search is unavailable on Bedrock. Fast mode is unavailable on Bedrock and Foundry, and on Google Cloud it's limited to Claude Fable 5.2. | Use `/loop` for scheduling, GitHub Actions or GitLab CI/CD for cloud runs (GitHub Actions only on Foundry), and **[local `/code-review`](../../claude-code/code-review.md)**. **[Decide whether developers still need Team or Enterprise seats](../../claude-code/admin-setup.md)**. |

## What to watch for during the overlap period

- **Server-managed settings take priority in sessions that still authenticate with claude.ai.** By default, Claude Code **[uses them and skips the managed settings on the device](../../claude-code/server-managed-settings.md)**, with a few exceptions such as the `env` block and `allowedProviders`. If some developers stay on claude.ai, **[use server-managed settings for them and a file or OS policy for everyone else](../../claude-code/admin-setup.md)**.
- **A saved claude.ai login stays on the computer.** Cloud provider credentials **[take precedence](../../claude-code/authentication.md)** over it, and `/logout` **[is unavailable](../../claude-code/amazon-bedrock.md)** once a cloud provider is active. If you want the login removed, have developers log out before you deploy the provider settings. Logging out also **[removes saved MCP server logins and plugin secrets](../../claude-code/troubleshoot-install.md)**, so they'll need to authorize those again. With a gateway credential, `/logout` stays available, and you can **[run it to clear the saved login](../../claude-code/llm-gateway-connect.md)**.
- **CLI policy can override part of your desktop policy.** By default, if a computer has Claude Code managed settings, a desktop Code session **[ignores the managed policy values that the desktop app supplies](../../claude-apps/third-party/claude-desktop/code.md)**. To use both, see `parentSettingsBehavior` in **[Deploy managed settings](../../claude-code/managed-settings.md)**.

## Checklist for developers

**Before the move**

- Update Claude Code to the version your admins specify.
- Pull any cloud sessions you need into the terminal with `claude --teleport`. First make sure the session's branch is pushed to the remote, and clean your working tree.
- List the claude.ai connectors you use, so they can be added as MCP servers.
- Copy any skill you rely on out of `~/.claude/skills/synced/`, and list the synced plugins you'll need to reinstall.

**On the day you move**

1. Sign in to your cloud provider the way your admins describe, for example with `aws sso login`, `gcloud auth application-default login`, or `az login`.
2. Start `claude` and run `/status`. Check the provider, the model, and the settings source.
3. Reopen a recent session with `claude --resume` and confirm that it responds.
4. Tell your admins about any tool or connector that's missing.
