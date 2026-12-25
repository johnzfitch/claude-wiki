---
title: "Memory controls for Claude Desktop on third-party (3P)"
source_url: https://claude.com/changelog/desktop-turn-off-memory
description: "If your organization sends Claude Desktop's inference through a provider it configures, admins can now turn off Claude's memory outside Code."
published: 2026-12-10
---

# Memory controls for Claude Desktop on third-party (3P)

If your organization sends Claude Desktop's inference through a provider it configures, admins can now turn off Claude's memory outside Code.

Admins can now turn off Claude's memory outside Code by adding `mcp__memory` to `disabledBuiltinTools`.

If you already have `mcp__memory` in `disabledBuiltinTools` to block an MCP server named `memory`, that entry now turns off Claude's memory outside Code too.

The `mcp__memory` entry works in version 19.9903.0 and later of [Claude Desktop on third-party (3P)](../../claude-apps/third-party/claude-desktop/overview.md).

- **Product:** Claude
- **Feature:** Admin controls
- **Surface:** Desktop
- **Department:** IT and admins
- **Related links:** [Docs](../../claude-apps/third-party/claude-desktop/data-storage.md#memory), [Release notes docs](../../claude-apps/cowork/changelog.md)
