---
title: "Claude Tag"
source_url: https://assets.claude.ai/brand/artifacts/claude-code-for-enterprise/claude-tag.html
description: "Demo shown on “Claude Code for Enterprise”"
updated: 2026-12-28
---

# Claude Tag

## Thread

**Marcus Nguyen** 12:30

the “want to connect to WidgetHub?” message appears every time I open the app. It’s a bit annoying, tbh!

**Nathan Wilson** 4:22

My bad! @Claude could you please make it so that popup only appears once a year?

**Claude** 4:22

Claude routed this message to **Claude Code** in the **acme/widgets** repo. For other repos, or Claude.ai chat, change it:

acme/widgets

---

✓ Found where `MainViewController` presents the upsell  
✓ Stored the last dismissal in `UserDefaults`  
✓ Updated the check and `WidgetHubUpsellView`

✓ Running the tests…

To-dos as of 4:22 (Now)  
Open session in Claude

Done! I’ve added logic to prevent the WidgetHub connection upsell from appearing more than once a year. Here’s what I did:

- Added a new value to `UserDefaults` to store the last time the upsell was dismissed, as a Unix timestamp
- Updated `MainViewController` to check this flag before presenting the upsell
- Updated the `WidgetHubUpsellView` to write the last-seen value when dismissed

Create PR View session
