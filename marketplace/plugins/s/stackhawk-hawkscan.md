---
title: "StackHawk HawkScan"
source_url: https://claude.com/marketplace/plugins/stackhawk-hawkscan
description: "Configure, run, and interpret HawkScan DAST results inside Claude Code. Generates stackhawk.yml configs, runs scans via CLI or Docker, and transforms security findings into prioritized fix tasks for your coding agent."
updated: 2026-12-28
---

# StackHawk HawkScan

Configure, run, and interpret HawkScan DAST results inside Claude Code. Generates stackhawk.yml configs, runs scans via CLI or Docker, and transforms security findings into prioritized fix tasks for your coding agent.

[Add to Claude](https://claude.ai/plugins/id/0616c175-f0b8-45b6-90a9-87220d51efb1%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install stackhawk-hawkscan@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, APIs, Code, Logs and errors
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/stackhawk/agent-skills/tree/HEAD/plugins/hawkscan)
- **Listed:** July 2026
- **More info:** [Developer website](https://docs.stackhawk.com/), [Documentation](https://docs.stackhawk.com/ai-security/agent-skills/), [Support](https://docs.stackhawk.com/support/), [Privacy policy](https://www.stackhawk.com/privacy-policy/), [Terms of service](https://www.stackhawk.com/terms-of-service/)

Configure, run, and interpret HawkScan DAST results inside Claude Code. Generates stackhawk.yml configs, runs scans via CLI or Docker, and transforms security findings into prioritized fix tasks for your coding agent.

## What’s included

### Skills

- **hawkscan**: Runs the HawkScan DAST security loop — configure, scan, fix all reported vulnerabilities (not just your changes), rescan to verify. Performs code-first discovery to configure high-value scans, and qua…

### Hooks

- **PostToolUse**: Runs after a tool call
- **SessionStart**: Runs when a session starts
- **Stop**: Runs when Claude finishes responding
