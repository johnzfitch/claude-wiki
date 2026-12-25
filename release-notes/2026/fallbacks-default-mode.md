---
title: "Let the API pick the fallback model after a refusal"
source_url: https://claude.com/changelog/fallbacks-default-mode
description: "The fallbacks parameter gains a default mode that applies our recommended fallback models by refusal category."
published: 2026-07-24
---

# Let the API pick the fallback model after a refusal

The fallbacks parameter gains a default mode that applies our recommended fallback models by refusal category.

Set `fallbacks` to `"default"` and the API retries a declined request on the fallback model we recommend for its refusal category, so you don't have to choose models or write retry logic. For categories with no recommended fallback, the refusal stands.

Server-side fallback is in beta, and this mode needs the `server-side-fallback-2026-07-01` header.

- **Launch stage:** Beta
- **Product:** Claude Platform
- **Feature:** Safeguards
- **Department:** Engineering
- **Account type:** API
- **Related links:** [Docs](../../api-guides/build-with-claude/refusals-and-fallback.md), [Fallback credit docs](../../api-guides/build-with-claude/fallback-credit.md), [Release notes](../../api-guides/release-notes/overview.md#july-24-2026)
