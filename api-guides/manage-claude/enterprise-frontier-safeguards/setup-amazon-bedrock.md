---
title: "Enterprise Frontier Safeguards on Amazon Bedrock"
source_url: https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/setup-amazon-bedrock
description: "Find AWS's setup guide for Enterprise Frontier Safeguards on Amazon Bedrock."
updated: 2026-12-18
---

# Enterprise Frontier Safeguards on Amazon Bedrock

To use [Enterprise Frontier Safeguards](overview.md) (EFS) on Amazon Bedrock, you get access and set it up through AWS, not in the Claude Console. EFS on Bedrock is in beta.

To offer EFS to your own customers, follow [Offer Enterprise Frontier Safeguards on Amazon Bedrock](platforms-amazon-bedrock.md) instead of this page.

Do not use EFS for traffic that includes protected health information (PHI), even if you have a Business Associate Agreement (BAA) with your cloud provider. If your company has a BAA with Anthropic, EFS is not currently available for your organization on this platform.

> [!WARNING]
> EFS is only live once you connect your own Amazon S3 bucket, even if Bedrock already shows EFS as `enabled`. Until then, Bedrock stores copies of your prompts and responses in storage that AWS manages, and that setup isn’t EFS.

Before you set up EFS for Claude Opus 5.6, check [how data retention works for that model on Bedrock](../../build-with-claude/claude-on-amazon-bedrock-legacy.md#data-retention). If AWS confirms that zero data retention is on for that model, you don’t need a bucket for it. Don’t assume that this applies to other models. Ask AWS before you use them without a bucket.

To set up EFS, follow [AWS’s setup guide](https://docs.aws.amazon.com/bedrock/latest/userguide/anthropic-efs-enterprise-data-controls.html). Use it for storage, keys, and Safety Cases too, because the other pages in this guide describe the Claude Console.

To use the Cyber Verification Program, check [what the program needs on this platform](cyber-verification-program.md#if-you-use-amazon-bedrock).

During the beta, some controls and data retention on Bedrock can differ from what this guide describes. Ask AWS for details.
