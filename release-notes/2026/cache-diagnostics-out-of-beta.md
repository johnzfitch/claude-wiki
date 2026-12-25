---
title: "Cache diagnostics is now out of beta"
source_url: https://claude.com/changelog/cache-diagnostics-out-of-beta
description: "See why a prompt cache missed, now out of beta on the Claude API."
published: 2026-09-23
---

# Cache diagnostics is now out of beta

See why a prompt cache missed, now out of beta on the Claude API.

Cache diagnostics is now out of beta on the Claude API. It compares consecutive requests and finds where the prompt prefix diverged, so you can see why a cache missed instead of guessing what changed in a long prompt.

Include the `diagnostics` object on a Messages request to opt in, and send it on every turn, with `previous_message_id` set to `null` on the first, since a fingerprint is stored only for requests that include it.

**Note**

The old beta header is still accepted, but it no longer turns diagnostics on, so use the `diagnostics` object instead.

Those responses always include the field, `null` when the request didn't include the object.

- **Launch stage:** Generally available
- **Product:** Claude Platform
- **Department:** Engineering
- **Account type:** API
- **Related links:** [Docs](../../api-guides/build-with-claude/cache-diagnostics.md), [Prompt caching docs](../../api-guides/build-with-claude/prompt-caching.md), [Release notes](../../api-guides/release-notes/overview.md#september-23-2026)
