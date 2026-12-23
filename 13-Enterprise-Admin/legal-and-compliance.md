---
title: "Legal and compliance - Claude Code Docs"
source_url: "https://code.claude.com/docs/en/legal-and-compliance"
category: "13-Enterprise-Admin"
fetched_at: "2026-12-15T06:24:45Z"
last_modified: "Tue, 15 Dec 2026 01:01:16 GMT"
tags: ["claude-code", "enterprise", "security"]
---

## On this page

Back to top

- [Legal agreements](#legal-agreements)
  - [License](#license)
  - [Commercial agreements](#commercial-agreements)
  - [Can customers offer Claude Code in their products?](#can-customers-offer-claude-code-in-their-products)
- [Compliance](#compliance)
  - [Healthcare compliance (BAA)](#healthcare-compliance-baa)
- [Usage policy](#usage-policy)
  - [Acceptable use](#acceptable-use)
  - [Authentication and credential use](#authentication-and-credential-use)
- [Security and trust](#security-and-trust)
  - [Trust and safety](#trust-and-safety)
  - [Security vulnerability reporting](#security-vulnerability-reporting)

Resources

# Legal and compliance

Copy pageCopy page

Legal agreements, compliance certifications, and security information for Claude Code.

Copy pageCopy page

## [](#legal-agreements)Legal agreements

### [](#license)License

Your use of Claude Code is subject to:

- [Commercial Terms of Service](https://www.anthropic.com/legal/commercial-terms) - for Team, Enterprise, and Claude API users
- [Consumer Terms of Service](https://www.anthropic.com/legal/consumer-terms) - for Free, Pro, Max, and Ultra users

### [](#commercial-agreements)Commercial agreements

Whether you’re using the Claude API directly (1P) or accessing it through Amazon Bedrock or Google Cloud’s Agent Platform (3P), your existing commercial agreement will apply to Claude Code usage, unless we’ve mutually agreed otherwise.

### [](#can-customers-offer-claude-code-in-their-products)Can customers offer Claude Code in their products?

Unless we’ve mutually agreed otherwise, preinstalling or running Claude Code in your products or services (e.g. in hosted sandboxes or other agent infrastructure) requires agreeing to our [Commercial Terms of Service](https://www.anthropic.com/legal/commercial-terms) and complying with the conditions below:

- **The Claude Code binary must not be modified.** Claude Code must be installed and run as published by Anthropic, and customers may not remove, disable, or restrict any authentication method built into it (including methods that permit signing in with a Claude account or the user’s own API key).
- **Customers may not pay for, resell, or intermediate Claude usage on their end users’ behalf.** Each end user must authenticate with their own Anthropic API key, Claude subscription plan credentials, or 3P inference provider credential (Amazon Bedrock, Google Cloud’s Agent Platform, Microsoft Foundry). That usage is billed directly to the end user under their own agreement with Anthropic or, for third-party inference providers, with the applicable provider.

**Using the Claude Code name and logo.** You can accurately say, in plain text, that your product has Claude Code preinstalled or that it runs Claude Code. But you can’t use the Claude Code or Anthropic names or logos as part of your own product, feature, or company name, in your own logo, or in a way that suggests Anthropic built, endorses, or is partnered with your product. Any other use of Anthropic’s names or logos is governed by our [Trademark Guidelines](https://www.anthropic.com/legal/trademark-guidelines) and requires our written permission. Claude Code remains governed by Anthropic’s standard terms (see the License and Commercial agreements sections above) regardless of the platform through which it is accessed.

## [](#compliance)Compliance

### [](#healthcare-compliance-baa)Healthcare compliance (BAA)

If a customer has executed a Business Associate Agreement (BAA) with Anthropic, that BAA extends to Claude Code in two configurations, depending on what is available for your organization:

- **HIPAA configuration**: local sessions in the Claude Code CLI or the Code tab in Claude Desktop, used with a Claude for Enterprise account. The organization must have HIPAA enabled and the unified HIPAA configuration applied, or the earlier configuration for Claude Code (local mode) and Cowork (local mode). See [Set up Claude Code for a HIPAA-ready organization](../02-Claude-Code-CLI/hipaa-setup.md).
- **Zero Data Retention**: Claude Code with [Zero Data Retention (ZDR)](../02-Claude-Code-CLI/zero-data-retention.md) enabled for the relevant organization. ZDR isn’t available for all organizations.

The BAA covers cloud sessions and Remote Control only after the unified HIPAA configuration is applied and an Owner has the feature turned on. Under the HIPAA configuration, Claude Code in the Claude mobile app and Claude Code routed through a third-party cloud provider or a gateway aren’t covered. Review the [Implementation Guide](https://trust.anthropic.com/resources?s=l1wrssd9hsbi4gak0tp5a6&name=%5Banthropic%5D-hipaa-ready-offering-implementation-guide) for a full list of Eligible Services.

## [](#usage-policy)Usage policy

### [](#acceptable-use)Acceptable use

Claude Code usage is subject to the [Anthropic Usage Policy](https://www.anthropic.com/legal/aup). Advertised usage limits for Pro, Max, and Ultra plans assume ordinary, individual usage of Claude Code and the Agent SDK.

### [](#authentication-and-credential-use)Authentication and credential use

Claude Code authenticates with Anthropic’s servers using OAuth tokens or API keys. These authentication methods serve different purposes:

- **OAuth authentication** is intended exclusively for purchasers of Claude Free, Pro, Max, Ultra, Team, and Enterprise subscription plans and is designed to support ordinary use of Claude Code and other native Anthropic applications. For the sign-in steps, see [Logging in to your Claude account](https://support.claude.com/en/articles/13189465-logging-in-to-your-claude-account); for how Claude Code performs OAuth authentication, see [Authentication](../02-Claude-Code-CLI/authentication.md).
- **Developers** building products or services that interact with Claude’s capabilities, including those using the [Agent SDK](../05-Agent-SDK/agent-sdk-overview.md), should use API key authentication through [Claude Console](../04-API-Reference/Other/platform-claude-com-playground.md) or a supported cloud provider. Anthropic does not permit third-party developers to offer Claude.ai login into their own applications, or to route requests through Free, Pro, Max, or Ultra plan credentials on behalf of their users. Moreover, developers may not collect, store, or intermediate Claude.ai credentials or session tokens — sign-in to a Claude account must complete through Anthropic’s own flow.

This does not restrict how customers provision and manage their own API keys or third-party inference provider credentials — for example, configuring an API key in a development environment, secrets manager, or machine image for use by the customer’s own authorized users — provided the resulting usage is billed to the key owner under their agreement with Anthropic (or the applicable provider) and is not resold or intermediated as described above. Nor does it prevent an end user from signing in to the unmodified Claude Code binary with their own Claude subscription, including where a platform hosts Claude Code as described under *Can customers offer Claude Code in their products?* above. Anthropic reserves the right to take measures to enforce these restrictions and may do so without prior notice. For questions about permitted authentication methods for your use case, please [contact sales](https://www.anthropic.com/contact-sales?utm_source=claude_code&utm_medium=docs&utm_content=legal_compliance_contact_sales).

## [](#security-and-trust)Security and trust

### [](#trust-and-safety)Trust and safety

You can find more information in the [Anthropic Trust Center](https://trust.anthropic.com) and [Transparency Hub](https://www.anthropic.com/transparency).

### [](#security-vulnerability-reporting)Security vulnerability reporting

Anthropic manages our security program through HackerOne. [Use this form to report vulnerabilities](https://hackerone.com/4f1f16ba-10d3-4d09-9ecc-c721aad90f24/embedded_submissions/new).

------------------------------------------------------------------------

© Anthropic PBC. All rights reserved. Use is subject to applicable Anthropic Terms of Service.
