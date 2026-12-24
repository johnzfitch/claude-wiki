---
title: "Get Enterprise Frontier Safeguards for your internal organization - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms-internal-organization"
category: "04-API-Reference/Other"
fetched_at: "2026-12-18T06:26:57Z"
tags: ["api", "enterprise"]
---

2.  [Enterprise Frontier Safeguards](manage-claude-enterprise-frontier-safeguards-overview.md)
3.  [For your customers (beta)](manage-claude-enterprise-frontier-safeguards-platforms.md)

# Get Enterprise Frontier Safeguards for your internal organization

If you serve Claude to your own customers, get Enterprise Frontier Safeguards for your own internal use of Claude.

What if your engineers and analysts use Claude daily, and your security lead wants their prompts under the same safeguards as your customers’? If you [offer Enterprise Frontier Safeguards (EFS) to your customers](manage-claude-enterprise-frontier-safeguards-platforms.md), your internal organization is the separate organization for your staff’s use of Claude. It can get EFS under the same EFS terms.

If you don’t serve Claude to customers, follow [Set up Enterprise Frontier Safeguards on Claude Platform](manage-claude-enterprise-frontier-safeguards-setup-console.md) instead. If your customers’ traffic runs on another platform, start from [EFS availability](manage-claude-enterprise-frontier-safeguards-platforms.md#availability).



Enterprise Frontier Safeguards is in beta. It’s available under your agreement with Anthropic, such as the Internal use only terms, the [Commercial Terms of Service](https://www.anthropic.com/legal/commercial-terms), and the [Service Specific Terms](https://www.anthropic.com/legal/service-specific-terms).

## Prerequisites

You must be an admin of the organization that carries your customers’ traffic and of every organization you link to it. If you’re an admin of only your internal organization, ask someone who is an admin of both organizations to link it, even if your customers already have EFS. Then, you can set up EFS yourself in the Claude Console.

## What can block EFS for your internal organization

On Claude Platform, accepting the terms gives access to EFS only to organizations that [don’t process protected health information (PHI)](manage-claude-enterprise-frontier-safeguards-setup-console.md#phi). A Business Associate Agreement (BAA) with Anthropic doesn’t change that. With one, EFS is not currently available on Claude Models on Google Cloud (Google managed) or Amazon Bedrock.

If your company has both a Business Associate Agreement (BAA) with Anthropic and Legacy Zero Data Retention (ZDR), [use EFS in a new organization](manage-claude-enterprise-frontier-safeguards-setup-console.md#baa). Don’t confirm that your current organization is free of PHI, either in the Verification Portal or through your account team.

Follow these rules to avoid blocking EFS or the link:

- **HIPAA readiness:** Keep [HIPAA readiness](manage-claude-api-and-data-retention.md#hipaa-readiness) off for your internal organization. Once it’s on, you can’t turn it off, and the organization can’t get EFS.
- **Portal, terms, and ZDR:** Until your internal organization is linked, don’t use it to open the [Verification Portal](https://portal.anthropic.com) or accept terms, and don’t request zero data retention (ZDR) for it. Each can block the link.
- **Cyber Verification Program:** Linking can also rule out some [Cyber Verification Program](../../21-Account-Support/cyber-verification-program-claude-help-center.md) access levels. If you plan to apply for one, ask your Anthropic account team first.

## 1. Create or link your internal organization



Whether you create your internal organization or link one, the link between the two organizations can’t be undone.

After you link them, only a person who is an admin of all the linked organizations can make changes in the portal.

The organization that carries your customers’ traffic might have [Legacy zero data retention (Legacy ZDR)](manage-claude-enterprise-frontier-safeguards-faq.md#glossary) for the whole organization. If so, it’s copied to a new internal organization only if you accept the EFS terms before you create that organization.

Read [what getting access to EFS changes](manage-claude-enterprise-frontier-safeguards-setup-console.md#what-getting-access-changes) and [Keep PHI out of EFS](manage-claude-enterprise-frontier-safeguards-setup-console.md#phi). Then, in the portal, select the organization that carries your customers’ traffic, and follow the setup steps on the **Enterprise Frontier Safeguards** card under **Programs**.

## 2. Wait for any copy of Legacy ZDR

If the portal says it copies ZDR to the organization you create, wait until Legacy ZDR is on there. Requests that you send from it before then are retained. Your other organizations aren’t affected.

Until Legacy ZDR is on, don’t set up EFS or a [customer-managed key](manage-claude-enterprise-frontier-safeguards-customer-managed-keys.md) there, or [turn off Anthropic Human Review](manage-claude-enterprise-frontier-safeguards-human-review-and-access-transparency.md#turn-off-anthropic-human-review). Any of these stops the copy.

To check whether Legacy ZDR is on, switch to your internal organization in the Console and reload its [Data retention](platform-claude-com-playground.md) page. Under **Policy for new workspaces**, **Legacy ZDR** replaces **Anthropic managed** once it’s on. If it doesn’t turn on, ask your Anthropic account team.

## 3. Set up EFS in your internal organization

[Set up EFS](manage-claude-enterprise-frontier-safeguards-setup-console.md#plan-your-setup) in a new workspace in your internal organization. If the organization has no access to EFS, find your case under [Accept the terms](manage-claude-enterprise-frontier-safeguards-setup-console.md#accept-the-terms-steps).

If you created your internal organization in the portal, it needs its own credits or a contract before it can send requests. If you also use [US-only inference](manage-claude-data-residency.md#workspace-level-restrictions), check that each of its workspaces has that setting before you send requests.

## Verify

Follow [Check your setup](manage-claude-enterprise-frontier-safeguards-setup-console.md#check-your-setup) in the EFS setup guide.

## Related topics



[Set up your organization](manage-claude-enterprise-frontier-safeguards-platforms-set-up.md)

Terms, bucket, and workspaces, once.



[Troubleshooting](manage-claude-enterprise-frontier-safeguards-platforms-troubleshooting.md)

Refused changes, missing controls, and error codes.

[PreviousCustomer-held bucket setup](manage-claude-enterprise-frontier-safeguards-platforms-customer-bucket-set-up.md)[NextOn Amazon Bedrock](manage-claude-enterprise-frontier-safeguards-platforms-amazon-bedrock.md)
