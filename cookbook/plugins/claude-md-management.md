---
title: "CLAUDE.md Management Plugin"
source_url: https://github.com/anthropics/claude-plugins-official/blob/main/plugins/claude-md-management/README.md
description: "Tools to maintain and improve CLAUDE.md files - audit quality, capture session learnings, and keep project memory current."
---

# CLAUDE.md Management Plugin

Tools to maintain and improve CLAUDE.md files - audit quality, capture session learnings, and keep project memory current.

## What It Does

Two complementary tools for different purposes:

| | claude-md-improver (skill) | /revise-claude-md (command) |
|---|---|---|
| **Purpose** | Keep CLAUDE.md aligned with codebase | Capture session learnings |
| **Triggered by** | Codebase changes | End of session |
| **Use when** | Periodic maintenance | Session revealed missing context |

## Usage

### Skill: claude-md-improver

Audits CLAUDE.md files against current codebase state:

```
"audit my CLAUDE.md files"
"check if my CLAUDE.md is up to date"
```

*[Image: CLAUDE.md improver showing quality scores and recommended updates]*

### Command: /revise-claude-md

Captures learnings from the current session:

```
/revise-claude-md
```

*[Image: Revise command capturing session learnings into CLAUDE.md]*

## Author

Isabella He (isabella@anthropic.com)
