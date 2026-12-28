---
title: "iMessage"
source_url: https://claude.com/marketplace/plugins/imessage
description: "iMessage channel for Claude Code — reads chat.db directly, sends via AppleScript. Built-in access control; manage pairing, allowlists, and policy via /imessage:access."
updated: 2026-12-28
---

# iMessage

iMessage channel for Claude Code — reads chat.db directly, sends via AppleScript. Built-in access control; manage pairing, allowlists, and policy via /imessage:access.

[Add to Claude](https://claude.ai/plugins/id/9bfc8a64-b6aa-47b4-a6cf-5ee3ab1f29a0%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install imessage@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Social media, Email and messages
- **Source:** [GitHub](https://github.com/anthropics/claude-plugins-official/tree/HEAD/external_plugins/imessage)
- **Listed:** March 2026

Bridge Claude Code to iMessage on macOS. This plugin reads your local `chat.db` directly and sends replies through AppleScript — no external servers, no tokens, fully local. With built-in access control, you decide exactly who can reach your assistant: allowlist specific contacts by phone number or Apple ID, use code-based pairing for approval, or restrict to self-chat only. Group chats are supported with configurable mention patterns so Claude only responds when addressed.

Security is a core design principle. Access control mutations can only happen through direct terminal invocation, never from incoming messages, preventing prompt-injection attacks. File sending blocks config directory paths, pairing codes expire after one hour, and a static mode locks down access at boot for unattended operation.

**How to use:** After installing, grant your terminal Full Disk Access in macOS System Settings, then run `/imessage:configure` for guided setup. Use `/imessage:access` to manage who can message your assistant — for example, `/imessage:access allow +15551234567` to allowlist a contact, or `/imessage:access policy allowlist` to set the access mode. Once configured, send yourself an iMessage to start chatting with Claude through Messages.app.

## What’s included

### Connectors

- **iMessage**: Runs on your computer

### Skills

- **access**: Manage iMessage channel access — approve pairings, edit allowlists, set DM/group policy. Use when the user asks to pair, approve someone, check who's allowed, or change policy for the iMessage channel…
- **configure**: Check iMessage channel setup and review access policy. Use when the user asks to configure iMessage, asks "how do I set this up" or "who can reach me," or wants to know why texts aren't reaching the a…
