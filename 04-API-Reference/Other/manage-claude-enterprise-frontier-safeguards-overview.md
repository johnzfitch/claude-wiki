---
title: "Enterprise Frontier Safeguards - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/overview"
category: "04-API-Reference/Other"
fetched_at: "2026-12-10T06:25:51Z"
tags: ["api", "enterprise"]
---

# Enterprise Frontier Safeguards

Copy page



Zero Data Retention (ZDR) for eligible organizations that use Claude’s most capable models, with Sealed Safety Data in your own cloud account.

Copy page





Enterprise Frontier Safeguards is in beta. It’s available under your agreement with Anthropic, such as the Internal use only terms, [Commercial Terms of Service](https://www.anthropic.com/legal/commercial-terms) and the [Service Specific Terms](https://www.anthropic.com/legal/service-specific-terms). Settings and behavior can change during the beta.

Enterprise Frontier Safeguards (EFS) is [Zero Data Retention (ZDR)](manage-claude-api-and-data-retention.md) for eligible organizations that use [Claude’s most capable models](manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements), such as Claude Fable 5.1. Anthropic doesn’t retain your prompts and responses. Sealed Safety Data is written to storage that you own. EFS requires your own bucket. A workspace on [Anthropic-managed storage](manage-claude-enterprise-frontier-safeguards-faq.md#glossary) isn’t on EFS, because Anthropic stores encrypted copies of that workspace’s prompts and responses.

Use EFS when you want Claude’s most capable models but need to keep your Sealed Safety Data in your own cloud account. With EFS, people at your organization, not reviewers at Anthropic, review [Safety Cases](manage-claude-enterprise-frontier-safeguards-flagged-cases.md). EFS includes both:

- [Customer-owned storage](manage-claude-enterprise-frontier-safeguards-customer-owned-storage.md): A bucket that receives your Sealed Safety Data (prompts, responses, and model reasoning, encrypted in Anthropic’s format). Your team can’t read Sealed Safety Data, even in your own bucket.
- [Your team reviews Safety Cases](manage-claude-enterprise-frontier-safeguards-flagged-cases.md): Anthropic Human Review is always off, so your own team reviews flagged cases that automated safety monitoring finds.

Anthropic doesn’t charge for EFS, and EFS doesn’t change model behavior, API pricing, or rate limits. Your cloud provider bills you for that storage as usual, including reads, writes, and data egress.

EFS covers requests to the Messages API in a workspace configured for EFS regardless of model. It does not cover data that is stored by Claude Platform features for their own use, even within a Messages API request, such as code execution containers, Files API uploads, Batch API results, and Claude Managed Agents sessions. See [Data and retention](manage-claude-enterprise-frontier-safeguards-faq.md#data-and-retention) in the FAQ.



EFS is not a [HIPAA-eligible service](manage-claude-api-and-data-retention.md#hipaa-readiness) and is not covered under your Business Associate Agreement (BAA). Do not send protected health information (PHI) to a workspace that uses EFS.

## Get access

If your company has a Business Associate Agreement (BAA) with Anthropic, EFS is not currently available for your organization.

To get EFS, follow these steps:

1.  If the [Programs](https://platform.claude.com/settings/programs) page in the Claude Console already shows **Enterprise Frontier Safeguards**, skip to step 2. Otherwise, contact your Anthropic account team to request access. If you don’t have an account team, complete the [Enterprise Frontier Safeguards request form](https://claude.com/form/enterprise-frontier-safeguards).
2.  Once Anthropic confirms that your organization is eligible, an Organization Admin accepts the terms from the [Programs](https://platform.claude.com/settings/programs) page in the Claude Console.
3.  To set up EFS, follow the [EFS setup guide for your platform](manage-claude-enterprise-frontier-safeguards-setup-console.md).

On Amazon Bedrock, you get access through AWS. See [Enterprise Frontier Safeguards on Amazon Bedrock](manage-claude-enterprise-frontier-safeguards-setup-amazon-bedrock.md).

## On Claude Platform, EFS applies to a whole workspace

Once EFS takes effect for a workspace, it applies to every request to every model in that workspace, including models that don’t require data retention.

To use EFS for only some traffic, use separate workspaces. The [API key](manage-claude-workspaces.md#api-keys-and-resource-scoping) or workspace ID that you send determines which card a request uses. A new workspace leaves your existing workspaces and their API keys as they are.

## Enterprise Data Controls

On Claude Platform, accepting the [EFS and Enterprise Data Controls terms](manage-claude-enterprise-frontier-safeguards-setup-console.md#get-access) gives you both. With Enterprise Data Controls, you can [use a customer-managed key](manage-claude-enterprise-frontier-safeguards-customer-managed-keys.md) or [turn off Anthropic Human Review](manage-claude-enterprise-frontier-safeguards-human-review-and-access-transparency.md#turn-off-anthropic-human-review) on Anthropic-managed storage. With either one, [Access Transparency](manage-claude-enterprise-frontier-safeguards-human-review-and-access-transparency.md#check-access-transparency) is on for your organization.

## See also



[Set up customer-owned storage](manage-claude-enterprise-frontier-safeguards-external-storage.md)

Keep your Sealed Safety Data in storage in your own cloud account.



[Review Safety Cases](manage-claude-enterprise-frontier-safeguards-flagged-cases.md)

Receive, investigate, and respond to the Safety Cases that Anthropic sends.



[Use a customer-managed key](manage-claude-enterprise-frontier-safeguards-customer-managed-keys.md)

Encrypt your data using a key you hold in your own key management service, with EFS or with Anthropic-managed storage.

## Next steps



[Setup guide](manage-claude-enterprise-frontier-safeguards-setup-console.md)

Get access and set up EFS on the platform you use.



[Enterprise Frontier Safeguards FAQ](manage-claude-enterprise-frontier-safeguards-faq.md)

Answers to common questions about EFS.
