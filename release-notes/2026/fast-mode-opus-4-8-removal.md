---
title: "Fast mode for Claude Opus 4.8 ends on November 30"
source_url: https://claude.com/changelog/fast-mode-opus-4-8-removal
description: "After removal, fast requests to Claude Opus 4.8 return an error. Migrate to Opus 5.5 to keep using fast mode."
published: 2026-10-30
---

# Fast mode for Claude Opus 4.8 ends on November 30

After removal, fast requests to Claude Opus 4.8 return an error. Migrate to Opus 5.5 to keep using fast mode.

Fast mode for Claude Opus 4.8 ends on November 30, 2026. After that, requests to `claude-opus-4-8` with `speed: "fast"` return an error, so any app sending them will start failing unless it changes.

To keep using fast mode, change the model to `claude-opus-5-5` and leave `speed: "fast"` as it is.

- **Launch stage:** Deprecated
- **Product:** Claude Platform
- **Feature:** Fast mode
- **Model:** Claude Opus
- **Department:** Engineering
- **Related links:** [API docs](../../api-guides/build-with-claude/fast-mode.md#availability), [Claude Code docs](../../claude-code/fast-mode.md), [Release notes](../../api-guides/release-notes/overview.md#october-30-2026)
