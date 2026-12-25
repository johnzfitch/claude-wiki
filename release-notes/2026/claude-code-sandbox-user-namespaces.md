---
title: "Chromium can now run inside Claude Code's sandbox on Linux"
source_url: https://claude.com/changelog/claude-code-sandbox-user-namespaces
description: "A new setting lets sandboxed commands on Linux create user namespaces, which Chromium needs."
published: 2026-10-20
---

# Chromium can now run inside Claude Code's sandbox on Linux

A new setting lets sandboxed commands on Linux create user namespaces, which Chromium needs.

Sandboxed commands on Linux can now create user namespaces when you set `sandbox.allowNestedUserNamespaces` to `true`. Tools like Chromium need them to run, so developers who test in a browser can keep the sandbox on.

There's a real tradeoff: code from a sandboxed command can end up running outside the sandbox, so don't rely on any of the sandbox's restrictions while it's on. Turn it on only where you need it.

- **Launch stage:** Generally available
- **Product:** Claude Code
- **Feature:** Code execution
- **Surface:** CLI
- **Department:** Engineering
- **Account type:** Individual, Team, Enterprise, API
- **Related links:** [Docs](../../claude-code/sandboxing.md)
