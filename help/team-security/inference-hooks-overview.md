---
title: "Inference hooks overview"
source_url: https://support.claude.com/en/articles/16059458-inference-hooks-overview
description: "Inference hooks lets your compliance team inspect and enforce policy on every prompt, tool call response, and uploaded file text before it reaches Claude."
updated: 2026-12-19
---

# Inference hooks overview

Inference hooks lets your compliance team inspect and enforce policy on every prompt, tool call response, and uploaded file text before it reaches Claude.

> Inference hooks are generally available to Enterprise plans and cover Claude, Claude Code, Cowork, and all other Claude Enterprise products. They can be turned on and managed by Owners and Primary Owners. Hooks also run in Claude Duet. Test your policy there before you rely on it to block requests.

When you turn on inference hooks, Claude sends every prompt to a server you host before it starts generating a response. With the "Validate tool calls" setting on, it also sends tool calls to that server before they run. Your server checks the prompt against your policy, then answers **allow** or **deny**. Claude waits for that answer before it continues. If your server can't be reached, returns an error, or doesn't answer in time, your **["Failure handling" setting](../../api-guides/manage-claude/inference-hooks-configuration.md)** decides what happens. By default, the request goes ahead without a check. To block it instead, set "Mode" to "Block the request" under "Failure handling."

Because this check happens inside Claude’s infrastructure rather than on someone's device, it doesn't rely on anything installed on employees' devices. One setup covers your whole organization: Claude, Claude Code, Cowork, and more, including tool calls made through skills, plugins, and connected tools.

Common uses include data loss prevention, real-time transcript archival, and enforcing your own organization’s policies.

## Check files when they're uploaded

On Enterprise plans, your server can also check files that users upload to Claude before the files are stored. File checks are off by default.

For setup steps and limits, see the **[File checks](../../api-guides/manage-claude/inference-hooks-file-checks.md)** docs.

## Technical documentation

For the full technical documentation, including configuring and monitoring the hook, implementing an endpoint, verifying request signatures, and the API reference, see **[Inference hooks](../../api-guides/manage-claude/inference-hooks.md)**.
