---
title: "Auto mode changes on February 16, 2027"
source_url: https://claude.com/changelog/auto-mode-changes-february-16
description: "Update your Claude products and check any gateway you use before February 16, 2027, to keep using auto mode."
published: 2026-12-18
---

# Auto mode changes on February 16, 2027

Update your Claude products and check any gateway you use before February 16, 2027, to keep using auto mode.

Starting February 16, 2027, auto mode will require server-side safety checks, and client-side checks will stop working. To keep using auto mode:

- **Claude products:** Update to Claude Code 2.1.345 or later and Claude Desktop 19.9903.1 or later.
- **Gateways:** If you use an LLM gateway or proxy, make sure it passes requests and responses through unchanged and routes them to a Claude model. See the [gateway guide](../../claude-code/llm-gateway-protocol.md#debug-auto-mode-checks).
- **Scripts and CI:** Update Claude Code anywhere you run `claude -p`. Use Agent SDK 0.3.345 or later for TypeScript, or 0.2.192 or later for Python. For GitHub Actions, use `@v1`, or v1.0.298 or later.
- **Self-hosted runners:** Update to Claude Code 2.1.345 or later, and remove `CLAUDE_CODE_AUTO_MODE_SERVER=0` so that actions aren't blocked. See the [runner guide](../../claude-code/self-hosted-environments-deploy.md#update-runners-for-auto-mode).

Otherwise, you may lose access to auto mode, and scripts, CI jobs, and runners may fail, in some cases without a clear error.

From February 16, settings that turn off server-side checks, such as `CLAUDE_CODE_AUTO_MODE_SERVER=0`, will no longer apply in Claude Code 2.1.345 or later. On self-hosted runners, you still need to remove them.

- **Launch stage:** Deprecated
- **Product:** Claude Code
- **Department:** Engineering, IT and admins
- **Related links:** [Gateway guide](../../claude-code/llm-gateway-protocol.md#debug-auto-mode-checks), [Runner guide](../../claude-code/self-hosted-environments-deploy.md#update-runners-for-auto-mode)
