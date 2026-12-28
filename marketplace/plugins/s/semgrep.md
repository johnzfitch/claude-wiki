---
title: "Semgrep"
source_url: https://claude.com/marketplace/plugins/semgrep
description: "Semgrep catches security vulnerabilities in real-time and guides Claude to write secure code from the start."
updated: 2026-12-28
---

# Semgrep

Semgrep catches security vulnerabilities in real-time and guides Claude to write secure code from the start.

Claude Code:

```
claude plugin install semgrep@claude-plugins-official
```

- **Install in:** Claude Code
- **Made by:** [Semgrep](https://semgrep.dev)
- **Source:** [GitHub](https://github.com/semgrep/mcp-marketplace.git)

Semgrep catches security vulnerabilities in real-time as Claude writes code. The plugin integrates Semgrep's static analysis engine directly into your Claude Code workflow, automatically scanning files after every edit for issues like injection flaws, hardcoded secrets, and insecure patterns — then guiding Claude to produce secure code from the start.

At session start and with each prompt, Semgrep injects secure coding defaults so Claude follows security best practices by default. After every file write or edit, a post-tool hook automatically runs a Semgrep scan on the changed code, catching vulnerabilities before they make it into your codebase. This provides a continuous security feedback loop without any manual intervention.

The plugin connects to Semgrep's MCP server, giving Claude access to Semgrep's full analysis capabilities including SAST (static application security testing), SCA (software composition analysis), and secrets detection — all powered by Semgrep's extensive rule library with minimal false positives.

**How to use:** After installing, run `/semgrep-plugin:setup_semgrep_plugin` to configure Semgrep and authenticate your account. Once set up, the plugin works automatically — security scans run in the background on every code change, and Claude receives secure coding guidance with each prompt. No additional commands needed for day-to-day use.
