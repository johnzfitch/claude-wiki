---
title: "Claude Code's native downloads are smaller, and it uses less memory"
source_url: https://claude.com/changelog/claude-code-smaller-install
description: "The native binary is now zstd compressed, so native install and auto-update downloads drop from about 340 MB to about 75 MB on Linux x64."
published: 2026-08-25
---

# Claude Code's native downloads are smaller, and it uses less memory

The native binary is now zstd compressed, so native install and auto-update downloads drop from about 340 MB to about 75 MB on Linux x64.

Claude Code's native install and auto-update downloads drop from about 340 MB to about 75 MB on Linux x64, because the native binary is zstd compressed. Code loads on demand instead of the whole bundle staying in memory, which saves roughly 40 to 70 MB per session.

Startup is faster too: sandbox and MCP setup no longer hold up the first frame.

- **Launch stage:** Generally available
- **Product:** Claude Code
- **Surface:** CLI
- **Department:** Engineering
- **Account type:** Individual, Team, Enterprise, API
- **Related links:** [Docs](../../claude-code/setup.md)
