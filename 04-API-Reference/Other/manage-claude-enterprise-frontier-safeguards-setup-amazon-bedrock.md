---
title: "Enterprise Frontier Safeguards on Amazon Bedrock - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/setup-amazon-bedrock"
category: "04-API-Reference/Other"
fetched_at: "2026-12-18T06:26:59Z"
tags: ["api", "bedrock", "enterprise"]
---

2.  [Enterprise Frontier Safeguards](manage-claude-enterprise-frontier-safeguards-overview.md)

# Enterprise Frontier Safeguards on Amazon Bedrock

Find AWS’s setup guide for Enterprise Frontier Safeguards on Amazon Bedrock.

Cloud platform

Cloud platform: Amazon BedrockAmazon Bedrock

To use [Enterprise Frontier Safeguards](manage-claude-enterprise-frontier-safeguards-overview.md) (EFS) on Amazon Bedrock, you get access and set it up through AWS, not in the Claude Console. EFS on Bedrock is in beta.

To offer EFS to your own customers, follow [Offer Enterprise Frontier Safeguards on Amazon Bedrock](manage-claude-enterprise-frontier-safeguards-platforms-amazon-bedrock.md) instead of this page.

Do not use EFS for traffic that includes protected health information (PHI), even if you have a Business Associate Agreement (BAA) with your cloud provider. If your company has a BAA with Anthropic, EFS is not currently available for your organization on this platform.



EFS is only live once you connect your own Amazon S3 bucket, even if Bedrock already shows EFS as `enabled`. Until then, Bedrock stores copies of your prompts and responses in storage that AWS manages, and that setup isn’t EFS.

To set up EFS, follow [AWS’s setup guide](https://docs.aws.amazon.com/bedrock/latest/userguide/anthropic-efs-enterprise-data-controls.html). Use it for storage, keys, and Safety Cases too, because the other pages in this guide describe the Claude Console.

To use the Cyber Verification Program, check [what the program needs on this platform](manage-claude-enterprise-frontier-safeguards-cyber-verification-program.md#amazon-bedrock).

During the beta, some controls and data retention on Bedrock can differ from what this guide describes. Ask AWS for details.

[PreviousApply from a vendor's link](manage-claude-enterprise-frontier-safeguards-apply-from-a-link.md)[NextCyber Verification Program](manage-claude-enterprise-frontier-safeguards-cyber-verification-program.md)
