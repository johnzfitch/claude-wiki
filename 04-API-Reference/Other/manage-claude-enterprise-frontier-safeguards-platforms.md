---
title: "Offer Enterprise Frontier Safeguards to your customers - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms"
category: "04-API-Reference/Other"
fetched_at: "2026-12-18T06:26:52Z"
tags: ["api", "enterprise"]
---

2.  [Enterprise Frontier Safeguards](manage-claude-enterprise-frontier-safeguards-overview.md)

# Offer Enterprise Frontier Safeguards to your customers

If you serve Claude to your own customers, choose how to set up Enterprise Frontier Safeguards for them.

Feature of  
- [Enterprise Frontier Safeguards](manage-claude-enterprise-frontier-safeguards-overview.md)

Status  
Beta

Models  
- Claude Fable 5.2
- Claude Opus 5.5
- Claude Sonnet 5.5
- Claude Haiku 5.5
- [Some other models](#feature-availability)

APIs  
- Messages API

Platforms  
- Claude API
- Amazon Bedrockbedrock-runtime
- Claude Platform on AWS
- Google Cloud

[Availability details](#feature-availability)[Details](#feature-availability)

Imagine that a customer wants [Claude’s most capable models](manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements) in your product, but their security team asks where safety data is stored and who reviews it. [Enterprise Frontier Safeguards (EFS)](manage-claude-enterprise-frontier-safeguards-overview.md) lets your eligible customers use [supported models](#feature-availability), with their safety data in a bucket that you or they hold. These pages add to the EFS guide and cover what’s different for your customers’ traffic.



Offering Enterprise Frontier Safeguards to your customers is in beta. It’s available under your agreement with Anthropic, such as the [Commercial Terms of Service](https://www.anthropic.com/legal/commercial-terms) and the [Service Specific Terms](https://www.anthropic.com/legal/service-specific-terms).

## When to use EFS for your customers

Use EFS for your customers when you:

- Serve Claude to customers who want models that [require 30-day data retention](manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements)
- Serve customers who want to choose who holds their safety data
- Serve customers who want your team or theirs, not Anthropic’s, to review what safety monitoring finds

To use EFS for your own team’s work, [get EFS for your internal organization](manage-claude-enterprise-frontier-safeguards-platforms-internal-organization.md). If you accepted only the zero data retention (ZDR) terms, not the EFS terms, follow [User profiles](manage-claude-user-profiles.md) instead.

### Who can offer EFS

Your company needs Anthropic’s approval to offer EFS. To ask about approval, contact your Anthropic account team or, if you don’t have one, the [Anthropic sales team](https://claude.com/contact-sales). If your company isn’t approved to use EFS itself, [apply for EFS](manage-claude-enterprise-frontier-safeguards-apply.md) first.

On Amazon Bedrock, follow [Offer Enterprise Frontier Safeguards on Amazon Bedrock](manage-claude-enterprise-frontier-safeguards-platforms-amazon-bedrock.md) to apply and set up EFS.

On Claude Models on Google Cloud (Google managed), follow the [Google Cloud setup steps for platforms](manage-claude-enterprise-frontier-safeguards-platforms-claude-on-google-cloud.md) instead of this guide’s other setup steps.

On Claude Platform, accepting the terms gives access to EFS only to organizations that [don’t process protected health information (PHI)](manage-claude-enterprise-frontier-safeguards-setup-console.md#phi). A Business Associate Agreement (BAA) with Anthropic doesn’t change that. With one, EFS is not currently available on Claude Models on Google Cloud (Google managed) or Amazon Bedrock.

If your company has both a Business Associate Agreement (BAA) with Anthropic and Legacy Zero Data Retention (ZDR), [use EFS in a new organization](manage-claude-enterprise-frontier-safeguards-setup-console.md#baa). Don’t confirm that your current organization is free of PHI, either in the Verification Portal or through your account team.

## How EFS for your customers works

With EFS, a customer’s [Sealed Safety Data](manage-claude-enterprise-frontier-safeguards-customer-owned-storage.md#what-is-stored) (encrypted copies of prompts and responses) and related metadata go to a bucket that you or the customer holds. Whoever holds the bucket reviews [Safety Cases](manage-claude-enterprise-frontier-safeguards-flagged-cases.md), which Anthropic may open when automated safety monitoring finds a potential Usage Policy violation.

EFS applies to [every request in a workspace](manage-claude-enterprise-frontier-safeguards-overview.md#workspace-scope) that has it on, and an optional [customer-managed key](manage-claude-enterprise-frontier-safeguards-customer-managed-keys.md) encrypts that workspace’s data. One workspace can carry many customers’ requests, so each request carries the ID of a user profile. A user profile is an API record that lets Anthropic tell one customer’s or application’s requests apart from yours and your other customers’.

[Set up your organization](manage-claude-enterprise-frontier-safeguards-platforms-set-up.md)

Accept the terms, connect your bucket, and create your workspaces. You do this once.

## Choose your path

Every path starts with that one-time setup, and two questions set the rest.

### Can end users send open-ended prompts and get open-ended output?

The answer affects which customers must be eligible for EFS. To answer, use the test in [Promptable and non-promptable offerings](manage-claude-user-profiles-promptable-offerings.md#classify-an-offering). Yes means that your offering is promptable.

### Who holds the key and bucket?

Anthropic recommends you hold them unless a customer needs [their own bucket and key](manage-claude-enterprise-frontier-safeguards-platforms-customer-bucket.md). The choice also sets [whom a key or bucket failure affects](manage-claude-enterprise-frontier-safeguards-platforms-customer-bucket.md#how-it-works) and whether a customer might [see parts of your prompts](manage-claude-enterprise-frontier-safeguards-platforms-customer-bucket.md#what-your-customer-can-see).

When you hold the bucket, your team reviews Safety Cases as the EFS terms describe. If your team doesn’t respond to a customer’s Safety Cases, Anthropic may suspend that customer’s access or yours.

### Which customers can get EFS

Where customers must be eligible, you [check each customer’s eligibility](manage-claude-enterprise-frontier-safeguards-platforms-onboard.md#check-eligibility) on your own systems and mark their user profile as eligible. Anthropic then approves or declines it. The [customer eligibility rules](manage-claude-enterprise-frontier-safeguards-platforms-eligibility-rules.md) cover the special cases.

If Anthropic told you that your customers apply directly, you don’t check or mark them. Each customer holds their own bucket and key. For the steps, see [Onboard a customer who applies to Anthropic](manage-claude-enterprise-frontier-safeguards-platforms-onboard.md#customers-who-apply).

Customers who aren’t eligible don’t get EFS through you. Their requests go through a [separate workspace](manage-claude-enterprise-frontier-safeguards-platforms-eligibility-rules.md#customers-without-efs) with EFS off. If your customers serve Claude to customers of their own, those customers can’t get EFS through you.

### Your path

[TABLE]

## More on EFS for your customers



[Set up your organization](manage-claude-enterprise-frontier-safeguards-platforms-set-up.md)

Terms, bucket, and workspaces, once.



[Troubleshooting](manage-claude-enterprise-frontier-safeguards-platforms-troubleshooting.md)

Refused changes, missing controls, and error codes.

## Reference

[Workspace and platform rules](manage-claude-enterprise-frontier-safeguards-platforms-workspace-rules.md)

Credentials, Access Transparency, and other platforms.



[Status fields and events](manage-claude-enterprise-frontier-safeguards-platforms-status-fields-and-events.md)

Status values, features, and the change event.

## Related topics



[Onboard a customer](manage-claude-enterprise-frontier-safeguards-platforms-onboard.md)

Get a customer’s user profile approved.



[Customer eligibility rules](manage-claude-enterprise-frontier-safeguards-platforms-eligibility-rules.md)

Approved criteria, marks, and customers without EFS.

[Use one user profile for your whole application](manage-claude-enterprise-frontier-safeguards-platforms-whole-application.md)

For a path with no eligibility check.



[Manage customers](manage-claude-enterprise-frontier-safeguards-platforms-manage-customers.md)

Approvals, Safety Cases, and failures.



[End EFS for a customer](manage-claude-enterprise-frontier-safeguards-platforms-offboard.md)

Move traffic, remove the mark, or delete the user profile.



[Use a customer’s own bucket and key](manage-claude-enterprise-frontier-safeguards-platforms-customer-bucket.md)

When it fits, and what your customer can see.

## Availability

The main setup steps in this guide are for Claude Platform. On Amazon Bedrock, follow [Offer Enterprise Frontier Safeguards on Amazon Bedrock](manage-claude-enterprise-frontier-safeguards-platforms-amazon-bedrock.md). On Claude Models on Google Cloud (Anthropic managed) and Claude Platform on AWS, follow [Setup on other platforms](manage-claude-enterprise-frontier-safeguards-platforms-workspace-rules.md#other-surfaces). On Claude Models on Google Cloud (Google managed), follow the [Google Cloud setup steps for platforms](manage-claude-enterprise-frontier-safeguards-platforms-claude-on-google-cloud.md). On any other platform where you can offer EFS, contact your cloud provider’s account team.

Cloud platform  
Cloud platform: Claude API

Claude API

Status  
Beta

API  
- Messages API

Latest models  
- Claude Fable 5.2
- Claude Opus 5.5
- Claude Sonnet 5.5
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Opus 5, Opus 4.8, Opus 4.7, Opus 4.6, Opus 4.5
- Claude Sonnet 5, Sonnet 4.6
- Claude Haiku 4.5

Amazon Bedrock (bedrock-runtime)

Status  
Beta

API  
- Messages API

Latest models  
- Claude Fable 5.2

Additional models  
- Claude Fable 5.1, Fable 5

Note  
To start, follow the [setup steps for Amazon Bedrock](manage-claude-enterprise-frontier-safeguards-platforms-amazon-bedrock.md).

Claude Platform on AWS

Status  
Beta

API  
- Messages API

Models  
- All models

Claude Models on Google Cloud (Anthropic managed)

Status  
Beta

API  
- Messages API

Latest models  
- Claude Fable 5.2
- Claude Opus 5.5
- Claude Sonnet 5.5
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Opus 5, Opus 4.8, Opus 4.7, Opus 4.6, Opus 4.5
- Claude Sonnet 5, Sonnet 4.6
- Claude Haiku 4.5

Claude Models on Google Cloud (Google managed)

Status  
Beta

API  
- Messages API

Latest models  
- Claude Fable 5.2

Additional models  
- Claude Fable 5.1, Fable 5

Note  
To start, follow the [setup steps for this platform](manage-claude-enterprise-frontier-safeguards-platforms-claude-on-google-cloud.md).

[PreviousManage](manage-claude-enterprise-frontier-safeguards-external-storage-manage.md)[NextSet up your organization](manage-claude-enterprise-frontier-safeguards-platforms-set-up.md)
