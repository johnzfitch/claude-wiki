---
title: "Advancing Claude for Microsoft 365"
source_url: https://claude.com/resources/articles/claude-for-microsoft-365-enterprise
description: "Claude for Outlook is now generally available on all paid plans, joining Claude for Excel, PowerPoint, and Word."
published: 2026-12-16
---

# Advancing Claude for Microsoft 365

[Claude for Outlook](https://marketplace.microsoft.com/en-us/product/WA200010724?tab=Overview) is now generally available on all paid plans, joining [Claude for Excel, PowerPoint, and Word](https://marketplace.microsoft.com/en-us/product/WA200010725).

We've also redesigned redlining in Word and improved how Claude builds decks in PowerPoint.

## New in Outlook, Word, and PowerPoint

**Email and meetings in Outlook.** Claude helps you catch up on unread email and draft replies. With this update, you can tell it when a draft doesn't match your writing style, for example, if it's too formal or too long, and save that feedback for future email drafts. We've added support for recurring meetings as well.

**Redlining in Word.** We wanted to make Claude's edits easier to follow, especially for legal teams working on contracts. Its tracked changes are now listed in one place for you to accept or reject. There's also an expanded sidebar that shows the edits next to your chat, in case you have questions about any of them.

*[Image: A screenshot showing tracked changes]*

*Claude now lists all tracked changes in one place and shows edits in an expanded sidebar next to your chat. This screenshot was generated with demo information, for illustrative purposes only.*

**Deck building in PowerPoint.** Claude is now better at following your company's templates and choosing charts that make sense for your data. It can also work on several slides at the same time, using the first one it builds as a style guide for the rest of the deck.

*[Image: A screenshot showing Claude working in PowerPoint]*

*An illustrative screenshot shows Claude working on a PowerPoint deck.*

> “In internal evals, the improvement of Claude for PowerPoint has been clear, with gains in visual craft as well as basic formatting. Our consultants see it too, reporting a notable improvement in understanding layout and slides that are closer to production-ready.”
>
> — Abhirath Sharma, Manager, TSG Product Management, Bain & Company

> “At PwC, our teams are using Claude for PowerPoint within the Microsoft 365 tools they already rely on every day, raising the bar on how we turn complex analysis into clear, compelling stories for clients. Our people focus their effort where clients see significant value: testing the thinking, sharpening the insight and shaping the recommendation. Every deliverable still gets human review before it reaches a client. That’s how we scale AI with trust.”
>
> — Sanjay Subramanian, Anthropic Alliance Leader and Principal, PwC US

## Controls for your security team

On Enterprise plans, your security team can review add-in sessions through the [Compliance API](../../help/team-security/access-the-compliance-api.md) or stream activity to your own [OpenTelemetry collector](../../help/team-analytics/configure-custom-opentelemetry-collector.md). They can also encrypt add-in data with customer-managed keys. If you use [Microsoft Purview,](microsoft-purview-sensitivity-labels.md) you can choose which sensitivity labels are off limits.

## Getting started

Admins can install the add-ins from the Microsoft 365 admin center. There's one listing for [Excel, PowerPoint, and Word](https://marketplace.microsoft.com/en-us/product/WA200010725) and another for [Outlook](https://marketplace.microsoft.com/en-us/product/WA200010724?tab=Overview). For help planning a rollout, [talk to sales](https://claude.com/contact-sales).

Customers who run Claude through Amazon Bedrock, Google Cloud Vertex AI, Microsoft Foundry, or their own gateway can now manage the add-ins from the [Enterprise Admin Console](../../claude-apps/office-agents/admin-console.md) (beta).
