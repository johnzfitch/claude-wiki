---
title: "Updates to our Usage Policy and cyber safeguards for cryptanalysis"
source_url: https://claude.com/changelog/cyber-safeguards-cryptanalysis
description: "We're expanding our cyber safeguards and updating our Usage Policy to prevent new or improved ways to break widely used cryptography."
published: 2026-12-08
---

# Updates to our Usage Policy and cyber safeguards for cryptanalysis

We're expanding our cyber safeguards and updating our Usage Policy to prevent new or improved ways to break widely used cryptography.

We have expanded our cyber safeguards and are updating our Usage Policy to address the [accelerating mathematical capabilities](../../news/2026/joint-statement-cryptography.md) of advanced models. Both changes focus on preventing the advancement of methods to break widely used cryptography deployed in real-world systems.

Starting today, our [Usage Policy](../../company/legal/usage-policy.md) will prohibit using Claude to develop novel or improved methods to break widely used cryptography, or to solve the mathematical problems its security relies on.

The expanded safeguards are live on Claude Opus 5.5, Fable 5.2, and Mythos 5.2, and are expected to affect less than 0.006% of sessions on Opus.

These new safeguards cover research aimed at finding new ways to break widely used cryptography, such as attacks on today's standard algorithms, their post-quantum replacements, or the design of secure communication protocols. User requests impacted by these safeguards will soon show under a "cryptanalysis" category, and the safeguards apply to all customers, including those in the [Cyber Verification Program](../../help/safeguards/cyber-verification-program.md).

The changes aren't intended to restrict adding encryption to an app, developing non-cryptographic quantum algorithms, or finding bugs in cryptography code. Customers should still be able to fix flaws such as outdated cipher suites or weak random seeds, and update code to follow current best practices. The safeguards may block some non-violative work, including the design of new cryptography and math research that overlaps with it, like number theory and computational complexity theory. They may also flag permitted work by mistake, and we'll keep refining our safeguards to reduce these false positives. To report one, use `/feedback` in Claude Code.

- **Product:** Claude, Claude Platform, Claude Code
- **Feature:** Safeguards
- **Model:** Claude Fable, Claude Mythos, Claude Opus
