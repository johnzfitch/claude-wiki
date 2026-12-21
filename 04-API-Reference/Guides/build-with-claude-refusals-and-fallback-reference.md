---
title: "Refusals and fallback reference - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-21T06:27:15Z"
tags: ["api"]
---

# Refusals and fallback reference

Look up the fields, rules, and limits of refusals, fallback, and fallback credit.

For what refusals and fallback are and how to handle them, see [Refusals and fallback](build-with-claude-refusals-and-fallback.md).



[Refusal responses](build-with-claude-refusals-and-fallback-reference-responses.md)

The fields of a refusal, when it arrives, and how it shows in batches, threads, compaction, and Managed Agents.



[Refusal categories](build-with-claude-refusals-and-fallback-reference-categories.md)

What each value of the refusal category covers, which models return it, and how to handle it.



[Fallback models](build-with-claude-refusals-and-fallback-reference-fallback-models.md)

Which models can take over a refused request, and what to change in the request when they do.



[Fallback with fast mode](build-with-claude-refusals-and-fallback-reference-fast-mode.md)

Which speed a fallback attempt runs at, and what to set for each way of falling back.



[Server-side fallback requests](build-with-claude-refusals-and-fallback-server-side-fallback-requests.md)

The rules for the fallbacks field, how each attempt’s settings resolve, and how it works with other features.



[Server-side fallback responses](build-with-claude-refusals-and-fallback-server-side-fallback-responses.md)

What a response holds after a fallback, with and without streaming, and what to send back on the next turn.



[Client-side fallback reference](build-with-claude-refusals-and-fallback-client-side-fallback-reference.md)

The middleware’s names and options in each SDK, its retry rules, and how it differs by language.



[Fallback credit redemption](build-with-claude-fallback-credit-redemption.md)

When a refusal has a credit token, what a retry must match, and how each mode and platform handles it.

[PreviousExtended thinking reference](build-with-claude-extended-thinking-reference.md)[NextResponses](build-with-claude-refusals-and-fallback-reference-responses.md)
