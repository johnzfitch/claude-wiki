---
title: "Project Artifact"
source_url: https://claude.com/marketplace/plugins/project-artifact
description: "Generate and publish a project status artifact — an opinionated, tabbed status page (overview & success criteria, the workstream sequence, next steps, plus background / plan / risks & open questions / decisions-FAQ when they earn a tab) published via the built-in Artifact tool to a default-private claude.ai page the user can share with teammates. Each artifact is backed by a per-project config…"
updated: 2026-12-28
---

# Project Artifact

Generate and publish a project status artifact — an opinionated, tabbed status page (overview & success criteria, the workstream sequence, next steps, plus background / plan / risks & open questions / decisions-FAQ when they earn a tab) published via the built-in Artifact tool to a default-private claude.ai page the user can share with teammates. Each artifact is backed by a per-project config, so 'refresh the artifact' re-gathers live state, redeploys the same URL, and reports only the delta.

[Add to Claude](https://claude.ai/plugins/id/6a541d65-90df-4440-8da1-c4be0cdb0219%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install project-artifact@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Operations, Claude history, Tickets and tasks
- **Source:** [GitHub](https://github.com/anthropics/claude-plugins-official/tree/HEAD/plugins/project-artifact)
- **Listed:** June 2026

Generate a polished, tabbed project status page and publish it as a shareable claude.ai artifact. Designed for migrations, launches, research efforts, and any initiative with multiple workstreams tracked over time. The artifact includes an overview with success criteria, a workstream sequence view, a persistent "next steps" strip, and optional tabs for background, plan, risks, and decisions — each included only when substantive.

Each artifact is backed by a per-project config stored on your machine. When you refresh, the plugin re-gathers live state, redeploys to the same URL, and reports only what changed since the last render. Your team always sees the latest status at a single stable link. Pages default to private and can be shared from the claude.ai viewer.

For PR-driven software projects, the plugin automatically sequences pull requests to show dependency order and pulls live PR status, CI check results, and unresolved review threads via the `gh` CLI. Status pills (`done`, `now`, `next`, `warn`) give an at-a-glance view of progress. The page supports light and dark mode, is fully responsive, and embeds all styles inline — no external dependencies.

**How to use:** Run `/project-artifact my-project` and point it at your project sources (repos, docs, trackers). The plugin gathers context, generates a self-contained HTML page, and publishes it as a private artifact. To update it later, just say "refresh the artifact" — it redeploys to the same URL with a delta summary of what changed. Requires the built-in Artifact tool (claude.ai login). The `gh` CLI is optional but recommended for GitHub-based projects.

## What’s included

### Skills

- **project-artifact**: Generate and publish a project status artifact — an opinionated, tabbed status page for a project too big for one update (overview & success criteria, the workstream sequence, next steps, plus backgro…
