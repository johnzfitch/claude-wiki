---
title: "Use the Cyber Verification Program with Enterprise Frontier Safeguards"
source_url: https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/cyber-verification-program
description: "Find where you can use the Cyber Verification Program with Enterprise Frontier Safeguards, and what it needs on your platform or with Legacy ZDR."
updated: 2026-12-23
---

# Use the Cyber Verification Program with Enterprise Frontier Safeguards

> [!WARNING]
> Enterprise Frontier Safeguards is in beta. It’s available under your agreement with Anthropic, such as the Internal use only terms, the [Commercial Terms of Service](../../../company/legal/commercial-terms.md), and the [Service Specific Terms](../../../company/legal/service-specific-terms.md).

The [Cyber Verification Program](../../../help/safeguards/cyber-verification-program.md) helps your security team use Claude for work that standard cyber safeguards block. [Enterprise Frontier Safeguards](overview.md) (EFS) keeps stored prompts and responses in your organization’s own cloud account. You can use the program and EFS together on [some platforms](#where-the-program-works-with-efs).

## Where the program works with EFS

The program works with EFS on these platforms:

* Claude Platform
* Claude Platform on AWS
* Claude Models on Google Cloud (Anthropic managed)
* Claude Models on Google Cloud (Google managed), after you [opt your project in to EFS](#if-you-use-claude-models-on-google-cloud-google-managed)

EFS doesn’t enroll you in the program, so apply for it separately. The program has its own [data retention rules](../../../help/safeguards/cyber-verification-program.md#data-retention).

## If you use Legacy ZDR

A data retention exemption is Anthropic’s authorization to use [Claude Fable or Claude Mythos models](../api-and-data-retention.md#model-specific-data-retention-requirements) under [Legacy ZDR](faq.md#glossary). If Anthropic made one available to your organization before December 15, 2026, you can use the program with Legacy ZDR for internal use. Ask your Anthropic account team for more information, including whether your exemption covers the program.

At this time, for the program, your exemption doesn’t cover requests that a third-party product sends from its vendor’s account. This holds even when your staff use the product, such as a coding tool.

Without an exemption that covers the program, a workspace on Legacy ZDR gets no program access, even if you moved it there from EFS. Its requests get standard cyber safeguards, and the Claude Mythos models that come with the program aren’t available.

Instead, send requests that need the program from a workspace that has it turned on and uses EFS or [Anthropic-managed storage](faq.md#glossary).

If you don’t have an exemption that covers the program, contact your Anthropic account team to discuss your options. If you don’t have an account team, contact the [Anthropic sales team](../../../product/contact-sales.md).

## If you use Amazon Bedrock

To use the program, your organization needs a [data retention exemption](#if-you-use-legacy-zdr) that covers it. [Enterprise Frontier Safeguards on Amazon Bedrock](setup-amazon-bedrock.md) doesn’t make the program available by itself.

## If you use Claude Models on Google Cloud (Google managed)

To use the program with [Enterprise Frontier Safeguards on Google Cloud’s Agent Platform](setup-google-cloud-agent-platform.md), complete these steps with the setup guide from your Anthropic account team:

1. Set up your buckets.
2. Opt the project in to EFS. Google’s enrollment steps and your bucket setup don’t opt it in.

The program must also be on for the project. Requests that EFS covers then get program access once encrypted copies of their prompts and responses go to your buckets.

If your organization has a [data retention exemption](#if-you-use-legacy-zdr) that covers the program, the project doesn’t need to opt in.
