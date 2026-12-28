---
title: "GitHub CLI Health Check"
source_url: https://claude.com/marketplace/plugins/github-cli-health-check
description: "Dual-path daily GitHub CLI health check. Runs as both a Claude Code cloud Routine (native gh access) and a Cowork scheduled task via Desktop Commander (Mac host gh) — redundant on purpose so either path catches a failure in the other. Works around Cowork sandbox api.github.com block (claude-code#37970)."
updated: 2026-12-28
---

# GitHub CLI Health Check

Dual-path daily GitHub CLI health check. Runs as both a Claude Code cloud Routine (native gh access) and a Cowork scheduled task via Desktop Commander (Mac host gh) — redundant on purpose so either path catches a failure in the other. Works around Cowork sandbox api.github.com block (claude-code#37970).

[Add to Claude](https://claude.ai/plugins/id/5ac442f6-6850-4b4f-87b5-0a5d2641e0dc%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Engineering, APIs, Logs and errors
- **Source:** [GitHub](https://github.com/msapps-mobile/claude-plugins/tree/HEAD/plugins/github-cli-health-check)
- **Listed:** April 2026
- **More info:** [Privacy policy](https://opsagents.agency/privacy), [Terms of service](https://opsagents.agency/terms)

## What’s included

### Skills

- **github-cli-health-check**: Run a GitHub CLI (gh) health check — verify installation, authentication, list repos, and check API rate limit. Runtime-aware: on the cloud Routine path it uses native \`gh\`; in Cowork it routes throug…
