---
title: "Claude status page uptime now measured by successful requests"
source_url: https://claude.com/changelog/status-page-uptime-from-requests
description: "Uptime on the Claude status page is now calculated from the share of requests that succeed, reported separately for each Claude API model class, claude.ai, and Claude Code."
published: 2026-12-11
---

# Claude status page uptime now measured by successful requests

Uptime on the Claude status page is now calculated from the share of requests that succeed, reported separately for each Claude API model class, claude.ai, and Claude Code.

We're rolling out a new way to display how uptime is measured on the [Claude status page](https://status.claude.com). Uptime is now calculated from the share of requests that succeed in each five-minute window, instead of from posted incidents.

It's reported separately for each Claude API model class, claude.ai, and Claude Code. Server errors count as failures, including `529`. Client errors (`4xx`) are excluded, including `429`.

Incident-based uptime is still available on the page, and you can download the [daily ranges and monthly numbers](https://assets.claude.ai/statuspage/availability.json). Customer service level agreements (SLAs) don't change.

- **Product:** Claude, Claude Platform, Claude Code
- **Account type:** Individual, Team, Enterprise, API
- **Related links:** [Status page](https://status.claude.com)
