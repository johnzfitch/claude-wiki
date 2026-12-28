---
title: "SpecSheriff"
source_url: https://claude.com/marketplace/plugins/specsheriff
description: "Spec-anchored development: the skills, the SpecSheriff guidelines and the SpecSheriff tools that hold a specification, its tests and its code to one another."
updated: 2026-12-28
---

# SpecSheriff

Spec-anchored development: the skills, the SpecSheriff guidelines and the SpecSheriff tools that hold a specification, its tests and its code to one another.

[Add to Claude](https://claude.ai/plugins/id/dd22ba01-f111-46f3-9155-1d4b3b296730%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** non4me
- **Categories:** Engineering, Code, Reference docs
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/non4me/specsheriff/tree/HEAD/skills/claude-code)
- **Listed:** December 2026
- **More info:** [Developer website](https://specsheriff.com/), [Privacy policy](https://github.com/non4me/SpecSheriff/blob/release/skills/claude-code/README.md)

## What’s included

### Connectors

- **Specsheriff**: Runs on your computer

### Skills

- **spec**: The guidelines that say how this project's specification is kept and implemented. Load this skill before writing or changing a node of the specification, before writing or changing code or a test that…
- **spec-adopt**: Turning a project's existing documents — a specification, requirements, design notes — into nodes of the specification, and binding its existing code and tests to the rules with SpecTags. Use when a p…
- **spec-doctor**: Checking a repository's setup for SpecSheriff and going over its instruction files for agents with the user. Use when the user suspects that the SpecSheriff tools no longer check the repository, or wh…
- **spec-init**: Setting a repository up for SpecSheriff — its git hooks, the plugin declared for every clone, its settings and its own guidelines naming the owner. Use when a project takes up the method, before anyth…
- **spec-remove**: Taking SpecSheriff out of a repository, the reverse of spec-init — its git hooks, the plugin declared for every clone and its settings — leaving its specification as it is. Use when a project is to st…
- **spec-review**: How to work on the specification with its owners — drafting a node, showing it and getting it approved, one node at a time. Use whenever a node is drafted or changed, whenever a node is shown to an ow…
- **spec-settings**: Showing and changing the settings that only an owner of the specification changes — its approval status, its strict flag and the extensions of the guidelines that the project has chosen. Use when an o…

### Hooks

- **PostToolUse**: Runs after a tool call
- **PreToolUse**: Runs before a tool call
- **SessionStart**: Runs when a session starts
