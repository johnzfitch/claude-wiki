---
title: "Messages API requests can now be up to 128 MB"
source_url: https://claude.com/changelog/messages-128mb
description: "The limit for the Messages API and Token Counting API rose from 32 MB on the native Claude API."
published: 2026-10-28
---

# Messages API requests can now be up to 128 MB

The limit for the Messages API and Token Counting API rose from 32 MB on the native Claude API.

Requests to the Messages API and the Token Counting API can now be up to 128 MB on the native Claude API, up from 32 MB. Long agent conversations and requests with many images or documents are less likely to need trimming first. Past the limit you get a 413 `request_too_large` error.

Other platforms keep their original limits, from 20 MB on Amazon Bedrock to 32 MB on Microsoft Foundry.

- **Launch stage:** Generally available
- **Product:** Claude Platform
- **Department:** Engineering
- **Account type:** API
- **Related links:** [Docs](../../api-reference/overview.md#request-size-limits), [Release notes](../../api-guides/release-notes/overview.md#october-28-2026)
