---
title: "Claude API adds ramp limits"
source_url: https://claude.com/changelog/claude-api-adds-ramp-limits
description: "Ramp limits cap how fast your organization's token usage on a model can grow, and they're rolling out to Claude API organizations."
published: 2026-11-10
---

# Claude API adds ramp limits

Ramp limits cap how fast your organization's token usage on a model can grow, and they're rolling out to Claude API organizations.

The Claude API now enforces ramp limits, which cap how fast your usage of a model can grow. They're separate from your rate limits and rolling out to organizations. Cache reads don't count, and the Message Batches API isn't subject to ramp limits.

After a sharp jump in traffic, a request can return a 429 `rate_limit_error` even under your rate limits, with `ramp_limit_exceeded` in `error.details.error_code` on the Messages API. Wait the seconds in `retry-after`, keep traffic steady at the level where requests succeed, then raise traffic gradually.

- **Launch stage:** Generally available
- **Product:** Claude Platform
- **Feature:** Usage and billing
- **Department:** Engineering
- **Account type:** API
- **Related links:** [Docs](../../api-reference/rate-limits.md#ramp-limits)
