---
title: "Legal and compliance"
source_url: https://claude.com/docs/third-party/claude-desktop/legal
description: "Legal agreements, compliance, and security information for Claude Desktop on 3P"
updated: 2027-01-02
---

# Legal and compliance

## Legal agreements

### License

Your use of the Claude Desktop application, including in Claude Desktop on third-party (3P) mode, is subject to Anthropic's [Commercial Terms of Service](../../../company/legal/commercial-terms.md).

### Commercial agreements

Claude Desktop on 3P routes model inference through the provider you configure (Google Cloud's Agent Platform, Amazon Bedrock, Microsoft Foundry, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed), a compatible gateway, or the Anthropic API directly). Inference usage is billed by, and subject to your agreement with, that provider. When you configure the Anthropic API as your provider, inference billing and data terms fall under your Anthropic agreement. When you configure Claude Platform on AWS, AWS bills the usage, and Anthropic's Commercial Terms of Service govern the conversations. When you configure Claude Models on Google Cloud (Anthropic managed), Google Cloud bills the usage, and Anthropic's Commercial Terms of Service govern the conversations. Your existing commercial agreement with Anthropic continues to apply to your use of the Claude Desktop application, unless we've mutually agreed otherwise.

### Enterprise Admin Console for Desktop 3P

If your organization manages Claude Desktop on 3P from the [Enterprise Admin Console for Desktop 3P](admin-console.md) (**Organization settings** on claude.ai), rather than authoring the configuration in MDM or hosting your own bootstrap server, Anthropic hosts that console. Your use of the Enterprise Admin Console for Desktop 3P is subject to Anthropic's [Commercial Terms of Service](../../../company/legal/commercial-terms.md). When you access Claude through a third-party provider (Google Cloud's Agent Platform, Amazon Bedrock, Microsoft Foundry, or a compatible gateway), the Commercial Terms apply only to your use of the Enterprise Admin Console, unless we've mutually agreed otherwise. When you use Claude Platform on AWS or Claude Models on Google Cloud (Anthropic managed), the Commercial Terms also govern your users' conversations.

## Compliance

When using Google Cloud's Agent Platform or Amazon Bedrock, the app sends conversation content only to your configured inference endpoint and stores it on the local device. Data handling at the endpoint is governed by [Google Cloud](https://cloud.google.com/vertex-ai/generative-ai/docs/data-governance) and [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/data-protection.html) respectively, and the compliance posture of your deployment is determined by your inference provider and the device environment you control.

When using Microsoft Foundry, the app also sends conversation content only to your configured inference endpoint and stores it on the local device.

Microsoft Foundry offers Claude models in two hosting options, Hosted on Azure and Hosted on Anthropic, and you choose one when you configure the model deployment in Microsoft Foundry. Under both options, Anthropic operates the Claude models and handles conversation data as an independent processor for Microsoft. Your use of Claude through Microsoft Foundry is subject to Anthropic's data use terms.

* Deployments hosted on Azure run inference in an Anthropic-operated service on Azure infrastructure, not in your Azure tenant. For deployments hosted on Azure, Anthropic processes prompts and completions on Azure infrastructure and stores retained content there. Retained content includes content flagged by Anthropic's safety systems for Anthropic to review. Operational data that contains no prompts or completions is stored on Anthropic's systems outside Azure. Examples include safety classifier scores, identifiers, and usage and billing data.
* Deployments hosted on Anthropic send prompts and completions to Anthropic's own infrastructure for inference.

See [hosting options for Claude in Microsoft Foundry](../../../api-guides/build-with-claude/claude-in-microsoft-foundry.md#hosting-options) for details.

When using Claude Platform on AWS or Claude Models on Google Cloud (Anthropic managed), conversations are sent to Anthropic and governed by Anthropic's [Commercial Terms of Service](../../../company/legal/commercial-terms.md).

When using the [Claude API](claude-api.md), Anthropic processes conversation data under your Anthropic agreement.

See the [Overview](overview.md) for the architecture and [Data handling by provider](overview.md#data-handling-by-provider) for each provider's data path.

For Anthropic's certifications and compliance reports, see the [Anthropic Trust Center](https://trust.anthropic.com).

For HIPAA, see [HIPAA](overview.md#hipaa) on the Overview page.

## Usage policy

Use of Claude models, including via Claude Desktop on 3P, is subject to the [Anthropic Usage Policy](../../../company/legal/usage-policy.md).

## Privacy and telemetry

The Claude Desktop application sends operational telemetry (crash reports and product analytics) to Anthropic by default. This telemetry contains no prompt or response content. You can fully disable it through managed configuration, or from the console for an organization managed from the [Enterprise Admin Console](admin-console.md). See [Telemetry and connections to Anthropic](telemetry.md) for what each category contains and how to disable it.

An organization managed from the Enterprise Admin Console can also turn on usage analytics. Users' apps then report session, token, and estimated-cost counts to Anthropic, and the organization's administrators can see each user's sessions, tokens, and estimated cost. The reports contain no prompt, response, or file content. While usage analytics is on, Anthropic also records settings downloads by Claude Code outside Claude Desktop. A record includes the user's Claude account ID, the time, and the Claude Code version. [Usage analytics](admin-console-analytics.md#usage-analytics) lists who can see the counts, exactly what each report contains, and what each download record contains.

Anthropic's [Privacy Policy](../../../company/legal/privacy.md) describes how Anthropic handles data it receives.

## Security and trust

Security architecture, threat-model, and data-flow documentation for Claude Desktop and Claude Desktop on 3P is available on the [Anthropic Trust Center](https://trust.anthropic.com).

### Security vulnerability reporting

Anthropic manages its security program through HackerOne. [Use this form to report vulnerabilities](https://hackerone.com/4f1f16ba-10d3-4d09-9ecc-c721aad90f24/embedded_submissions/new).

***

© Anthropic PBC. All rights reserved. Use is subject to applicable Anthropic Terms of Service.
