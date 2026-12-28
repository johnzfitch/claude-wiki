---
title: "CLAUDE.md Management"
source_url: https://claude.com/marketplace/plugins/claude-md-management
description: "Tools to maintain and improve CLAUDE.md files - audit quality, capture session learnings, and keep project memory current."
updated: 2026-12-28
---

# CLAUDE.md Management

Tools to maintain and improve CLAUDE.md files - audit quality, capture session learnings, and keep project memory current.

[Add to Claude](https://claude.ai/plugins/id/8bc81ed2-6da5-4ace-a605-037ef9a43c4c%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install claude-md-management@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Files and documents, Notes and memory
- **Source:** [GitHub](https://github.com/anthropics/claude-plugins-official/tree/HEAD/plugins/claude-md-management)
- **Listed:** January 2026

Keep your project memory fresh and effective. This plugin provides tools to audit CLAUDE.md file quality and capture session learnings, ensuring Claude always has the context it needs to work efficiently in your codebase.

The **claude-md-improver** skill scans your repository for all CLAUDE.md files, evaluates them against quality criteria (commands, architecture, gotchas, conciseness), and generates a detailed quality report with scores and grades. It then proposes targeted additions based on gaps it discovers.

The **/revise-claude-md** command helps you capture learnings at the end of a session—bash commands discovered, code patterns followed, environment quirks encountered—and suggests updates to the appropriate CLAUDE.md or .claude.local.md file.

**How to use:**

Say "audit my CLAUDE.md files" or "check if my CLAUDE.md is up to date" to trigger the audit skill. Run `/revise-claude-md` after a productive session to capture new insights. The plugin will show you proposed changes as diffs and only apply them with your approval.

## What’s included

### Skills

- **claude-md-improver**: Audit and improve CLAUDE.md files in repositories. Use when user asks to check, audit, update, improve, or fix CLAUDE.md files. Scans for all CLAUDE.md files, evaluates quality against templates, outp…

### Commands

- **/revise-claude-md**: Update CLAUDE.md with learnings from this session
