---
title: "Claude Opus 5.6 and data retention"
source_url: https://claude.com/changelog/claude-opus-5-6-data-retention
description: "How data retention works with Opus 5.6 for businesses. Consumer plans don't change."
published: 2026-12-21
---

# Claude Opus 5.6 and data retention

How data retention works with Opus 5.6 for businesses. Consumer plans don't change.

There are no changes to data retention for Claude Free, Pro, Max, or Ultra plans, including on Claude Code. [Learn more](https://privacy.claude.com/en/collections/10672565-data-handling-retention).

Opus 5.6 is available with Zero Data Retention (ZDR) for enterprise customers on the Claude Platform or through cloud platforms that have a relationship with Anthropic or our partners.

Data retention is important for safety because it allows us to identify and interrupt sophisticated attacks that are often spread across multiple sessions. (In such cases, each request might look harmless on its own.) We [don't train Claude](../../claude-code/data-usage.md) on commercial customers' data without their explicit permission, but we understand many customers have additional legal, contractual, or internal requirements that restrict outside vendors like Anthropic from storing their data. To make sure we can continue to combat abuse while honoring those requirements, we developed [Enterprise Frontier Safeguards](../../blog/2026/zero-data-retention-frontier-safeguards.md) (EFS). With EFS, customers encrypt and store their own data, and our automated systems monitor it for abuse. Neither Anthropic personnel nor your cloud provider's personnel can access your inputs and outputs. We recommend that customers begin the process to implement EFS, though it is not required for Opus 5.6.

For self-serve Claude Platform customers, Opus 5.6 is available with data retention. Data is stored for 30 days by Anthropic or your cloud provider. It is then deleted, except in [limited cases](../../help/team-security/data-retention-practices-covered-models.md). Companies that do not currently have an account team can apply for ZDR through our [Verification Portal](https://portal.anthropic.com/programs/efs-application).

Updated December 22: clarified who this affects and expanded details.

- **Product:** Claude Platform
- **Model:** Claude Opus
- **Department:** Engineering
- **Account type:** API
- **Related links:** [Manage data retention](https://platform.claude.com/data-controls/retention), [Docs](../../api-guides/manage-claude/api-and-data-retention.md#model-specific-data-retention-requirements)
