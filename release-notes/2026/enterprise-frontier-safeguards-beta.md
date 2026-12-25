---
title: "Enterprise Frontier Safeguards (EFS) is now in public beta"
source_url: https://claude.com/changelog/enterprise-frontier-safeguards-is-now-available-in-beta
description: "EFS provides detection of sophisticated misuse, while remaining compatible with zero data retention (ZDR): neither Anthropic nor any cloud providers retain enterprises' data."
published: 2026-11-23
---

# Enterprise Frontier Safeguards (EFS) is now in public beta

EFS provides detection of sophisticated misuse, while remaining compatible with zero data retention (ZDR): neither Anthropic nor any cloud providers retain enterprises' data.

Customers who rely on legacy ZDR are protected by Claude's classifiers: our real-time safeguards that screen individual requests to assess whether they might cause harm. But sophisticated attacks generally occur across multiple queries—and any single request might, in isolation, look harmless.

To catch attacks like these, we use a second defensive layer, known as automated safety monitoring. This layer looks for patterns of misuse across many requests. Through EFS, Anthropic can provide automated safety monitoring without storing any customer data. Instead, our automated safety monitoring system analyzes data stored entirely on infrastructure controlled by our customers.

When automated safety monitoring finds a risk, it creates a Safety Case for you to review. These cases can be read from your cloud storage or through an API, and can be integrated with security information and event management systems. They do not include inputs and outputs.

With EFS, you bring your own storage for storing inputs and outputs. Neither Anthropic nor your cloud provider keeps a copy of your data once it is delivered to storage you control. This provides you the following guarantees:

- Zero data retention. Neither Anthropic nor your cloud provider retains your data. You bring your own storage and store your own data. Inputs and outputs are deleted promptly after they're written to your own storage. You configure your own access policies and audit logging, and encrypt safety data with your own keys.
- No operator human review. Neither Anthropic nor your cloud provider personnel access your inputs and outputs. Only automated safety monitoring can access this data.
- We never train on your data. Inputs and outputs are used only for automated safety monitoring, never for model or classifier training.

These apply once EFS is live with your own bucket. On the Claude Platform, a new bucket usually takes effect within 10 minutes, but it can take longer, and until then data might go to Anthropic-managed storage. On [Amazon Bedrock](../../api-guides/manage-claude/enterprise-frontier-safeguards/setup-amazon-bedrock.md), EFS is only live once you connect your own Amazon S3 bucket. Until then, Bedrock stores copies of your prompts and responses in storage AWS manages.

On the Claude Platform, EFS covers Messages API requests, and doesn't cover data other features store, such as code execution containers and Files API uploads. The Batch API and Claude Managed Agents aren't supported.

EFS is in public beta for eligible enterprise customers, for your organization's internal use only, on the Claude Platform, Claude Platform on AWS, Amazon Bedrock, and Claude on Google Cloud. Support for EFS in Microsoft Foundry is coming soon. Organizations with HIPAA readiness turned on can't get EFS.

You can use Amazon S3 or Google Cloud Storage in your own account for your storage, depending on where you use Claude. Your cloud provider bills you for that storage as usual, including reads, writes, and key operations (plus any applicable network transfer).

- **Launch stage:** Beta
- **Product:** Claude Platform
- **Feature:** Safeguards, Security and compliance
- **Department:** Security
- **Account type:** API
- **Related links:** [Blog](../../blog/2026/zero-data-retention-frontier-safeguards.md), [Docs](../../api-guides/manage-claude/enterprise-frontier-safeguards/overview.md)
