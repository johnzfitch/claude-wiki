---
title: "Ory Agent Plugin"
source_url: https://claude.com/marketplace/plugins/ory-agent-plugin
description: "Ory plugin for Claude Code: scaffolding skills, a local Ory instance, and authentication, authorization, and audit for every tool call"
updated: 2026-12-28
---

# Ory Agent Plugin

Ory plugin for Claude Code: scaffolding skills, a local Ory instance, and authentication, authorization, and audit for every tool call

[Add to Claude](https://claude.ai/plugins/id/eb4f77ac-5146-46db-9e44-2e3ae1bcc206%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Engineering, APIs, Claude history, Code, Servers and cloud
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/ory/claude-plugins/tree/HEAD/plugins/ory-agent-plugin)
- **Listed:** June 2026
- **More info:** [Developer website](https://www.npmjs.com/package/@ory/claude-code)

## What’s included

### Connectors

- **Ory Claude MCP**: Runs on your computer

### Skills

- **ory-auth-setup**: Set up a complete authentication system using Ory Network with Ory Elements as the UI layer. Use whenever the user wants to add login, registration, account recovery, email verification, account setti…
- **ory-build-agent**: Build your own AI agent that authenticates the user, authorizes every tool call against Ory Permissions, and records structured activity — by dropping \`@ory/argus\` directly into the Claude Agent SDK,…
- **ory-build-integration**: Wire an Ory Network integration into your own application using the ory/integrates template patterns. Use when the user wants to add an Ory integration to their app — an Action webhook handler that fi…
- **ory-contribute-integration**: Author a new Ory Network integration as a contribution to the public ory/integrates repository. Use when the user wants to contribute an integration back to Ory, add an entry to the Ory integrations r…
- **ory-e2b-sandbox**: Scaffold an E2B (e2b.dev) sandbox template that boots with @ory/claude-code preinstalled, so every Claude/Codex/Gemini/OpenClaw/OpenCode session running inside the sandbox is gated by Ory auth and per…
- **ory-local-dev**: Run a local Ory stack (Kratos identity, Keto permissions, Hydra OAuth2, gateway on :4000) for building and testing an authentication application without an Ory Network project. Use whenever the user w…
- **ory-login-flow**: Build login, registration, account recovery, email verification, and account settings pages using Ory Elements. Use whenever the user asks for a login page, sign-in UI, sign-up form, "forgot password"…
- **ory-permissions-onboarding**: Onboard native agent-tool authorization with default allow and explicit deny overrides. Covers connecting the plugin, reviewing allowed and blocked tools, writing blocks in the Ory Console, and promot…
- **ory-social-login**: Configure social login (OAuth2/OIDC) providers — Google, GitHub, Apple, Microsoft, Discord, Slack, GitLab, Facebook — for an Ory-powered app. Use whenever the user wants "Sign in with Google", social…
- **ory-temporal-worker**: Scaffold a \[Temporal\](https://temporal.io) TypeScript worker where every Activity execution is gated by Ory — the user is authenticated, the worker's agent identity is resolved via DCR, each Activity…

### Commands

- **/local-down**
- **/local-up**
- **/temporal-up**

### Hooks

- **PermissionRequest**: Runs when Claude asks for permission
- **PostToolUse**: Runs after a tool call
- **PostToolUseFailure**: Runs after a tool call fails
- **PreToolUse**: Runs before a tool call
- **SessionEnd**: Runs when a session ends
- **SessionStart**: Runs when a session starts
- **SubagentStart**: Runs when a subagent starts
- **SubagentStop**: Runs when a subagent finishes
- **UserPromptSubmit**: Runs when a prompt is submitted
