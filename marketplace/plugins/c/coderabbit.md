---
title: "CodeRabbit"
source_url: https://claude.com/marketplace/plugins/coderabbit
description: "CodeRabbit is the governance and control layer for agentic software development helping developers trust AI written code."
updated: 2026-12-28
---

# CodeRabbit

CodeRabbit is the governance and control layer for agentic software development helping developers trust AI written code.

[Add to Claude](https://claude.ai/plugins/id/c620fdf0-c238-4d52-aad4-ccd00412b015%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install coderabbit@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code, Pull requests
- **Source:** [GitHub](https://github.com/coderabbitai/skills)
- **Listed:** May 2026
- **More info:** [Developer website](https://github.com/coderabbitai/skills/blob/main/docs/mcp.md), [Documentation](https://docs.coderabbit.ai/api/platform-api), [Support](https://www.coderabbit.ai/contact-us/support), [Privacy policy](https://www.coderabbit.ai/privacy-policy), [Terms of service](https://www.coderabbit.ai/terms-of-service)

CodeRabbit brings AI-powered code review directly into Claude Code. It provides external validation using a specialized AI architecture and 40+ integrated static analyzers, offering a different perspective that catches bugs, security vulnerabilities, logic errors, and edge cases. The plugin performs context-aware analysis via AST parsing and codegraph relationships, and automatically incorporates your CLAUDE.md and project coding guidelines into reviews.

Reviews are organized by severity level: Critical findings (security issues and bugs), Suggestions (code improvements), and Positive feedback (code strengths). The plugin can automatically apply recommended fixes when code generation instructions are available.

**How to use:** Run `/coderabbit:review` to review your code changes. You can also ask naturally: "Review my code", "Check for security issues", or "What's wrong with my changes?" The review command supports different scopes—review all changes, only committed changes, only uncommitted changes, or compare against a specific branch like main.

**Prerequisites:** Requires installing and authenticating the CodeRabbit CLI before use. The plugin is free to use and works within any Git repository.

## What’s included

### Connectors

- **Coderabbit**: Connects to mcp.coderabbit.ai

### Skills

- **coderabbit-autofix**: Apply fixes from existing CodeRabbit PR feedback or saved review findings. Use when the user asks to autofix or address CodeRabbit findings; use coderabbit-review for a new review or a review-and-fix…
- **coderabbit-config**: Set up or reconnect CodeRabbit, check account and local review readiness, and create, update or validate repository settings. Use for onboarding, authentication diagnosis, repository-informed review s…
- **coderabbit-review**: Review code changes with CodeRabbit, inspect existing PR feedback or saved findings, and apply independently validated fixes when requested. Use for local code reviews, CodeRabbit PR comments, and rev…
- **coderabbit-secure**: Triage CodeRabbit Deep Scan findings and secrets, prioritize fixes, draft tickets, and manage scans, schedules, exports and Security learnings through hosted MCP.

### Agents

- **coderabbit-autofix**: Validates and applies authorized fixes from existing CodeRabbit findings, runs relevant checks and returns changes and remaining findings to the caller. Does not start a new review.
- **coderabbit-config**: Checks CodeRabbit readiness and inspects, validates or changes configuration within the caller's authorized scope. Returns sign-in, consent and user decisions to the caller.
- **coderabbit-review**: Runs CodeRabbit reviews or checks existing PR feedback and returns findings and proposed fixes to the caller. Does not edit code or publish changes; the caller presents findings in chat.
- **coderabbit-secure**: Investigates and prioritizes CodeRabbit Deep Scan findings and performs explicitly authorized follow-up. Returns scan, finding and fix-task status to the caller without exposing secrets.
