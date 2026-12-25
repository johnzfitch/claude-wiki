---
title: "Human Review and Access Transparency"
source_url: https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/human-review-and-access-transparency
description: "Turn off Anthropic Human Review and check your record of Anthropic's access to your data."
updated: 2026-12-18
---

# Human Review and Access Transparency

> [!WARNING]
> Enterprise Data Controls is in beta on Claude Platform. It’s available under your agreement with Anthropic, such as the Internal use only terms, the [Commercial Terms of Service](../../../company/legal/commercial-terms.md), and the [Service Specific Terms](../../../company/legal/service-specific-terms.md).

Anthropic’s automated safety monitoring checks your prompts and responses, and a small, specialized team at Anthropic can review what it finds. This is called Anthropic Human Review, and it’s on by default for new workspaces that use Anthropic-managed storage.

On Claude Platform, Enterprise Data Controls allows you to [turn off Anthropic Human Review](#turn-off-anthropic-human-review) on Anthropic-managed storage. [Enterprise Frontier Safeguards (EFS)](overview.md) allows you to [bring your own storage](customer-owned-storage.md) and [do your own review](flagged-cases.md). Eligible enterprise organizations on Claude Platform can get both by accepting the terms from the [Programs](https://platform.claude.com/settings/programs) page in the Claude Console. Before you accept, read [What getting access changes](setup-console.md#what-getting-access-changes).

[Access Transparency](#check-access-transparency) gives you a record each time someone at Anthropic views your data. Access Transparency does not cover every piece of data in your organization. See [what Access Transparency doesn’t cover](../access-transparency.md#what-access-transparency-does-not-cover).

## When does automated safety monitoring access your data?

The following table shows how and when automated safety monitoring and Anthropic Human Review can access your data:

| Who | When | What record you get |
| --- | --- | --- |
| Automated safety monitoring systems | Every workspace with Anthropic-managed storage or Enterprise Frontier Safeguards. Not on workspaces on **Legacy ZDR**. These systems check your prompts and responses for misuse. This check is fully automated, so no person sees your content at this step. | No [`anthropic_access` event](#check-access-transparency). |
| A small, specialized team of approved reviewers at Anthropic | Only while Anthropic Human Review is on. Only this team reviews what automated safety monitoring finds. See [reason codes](../access-transparency.md#reason-codes) for the types of reasons Anthropic would access content. | An `anthropic_access` event each time someone views your data, where [Access Transparency covers](../access-transparency.md#what-access-transparency-covers) the access. |

With [customer-owned storage](customer-owned-storage.md), Anthropic’s systems write your Sealed Safety Data to your bucket and read it back to run automated safety monitoring. For an Amazon S3 bucket, see [Anthropic’s calls in AWS CloudTrail](external-storage-manage.md#anthropics-calls-in-aws-cloudtrail).

## Turn off Anthropic Human Review

If you have configured Enterprise Frontier Safeguards for a workspace, your own team gets a [Safety Case](flagged-cases.md) to review instead of Anthropic’s team. Ensure you have read [Review Safety Cases](flagged-cases.md#get-safety-cases) before turning off Anthropic Human Review.

Anthropic’s Claude Managed Agents service doesn’t run sessions or [dreams](../../managed-agents/dreams.md) in a workspace with Anthropic Human Review off. That workspace’s existing sessions stop accepting new messages. The [Batch API](../../build-with-claude/batch-processing.md) refuses new batches in that workspace too. To run sessions, dreams, or batches, create them in a workspace that has Anthropic Human Review on.

To configure Anthropic Human Review for a workspace, go to the [Data retention](https://platform.claude.com/data-controls/retention) page as an Organization Admin. A change can take up to 2 hours to apply. Workspaces that use Enterprise Frontier Safeguards always have Anthropic Human Review off. On Claude Models on Google Cloud (Anthropic managed) and Claude Platform on AWS, using Enterprise Frontier Safeguards is the only way to turn it off.

You can enforce Anthropic Human Review settings across your new workspaces by [setting a workspace policy](setup-console.md#4-set-a-policy-for-new-workspaces) on your organization’s [Data retention](https://platform.claude.com/data-controls/retention) page.

For more, see [Set up Enterprise Frontier Safeguards on Claude Platform](setup-console.md), [Turn on EFS on Claude Platform on AWS](setup-claude-platform-on-aws.md#2-turn-on-efs-for-a-workspace), or [Turn on EFS on Claude Models on Google Cloud (Anthropic managed)](setup-google-cloud-anthropic-managed.md#2-turn-on-efs-for-a-workspace).

## Check Access Transparency

Access Transparency gives you a record whenever someone at Anthropic views your data. These records come through as `anthropic_access` events in your Compliance API Activity Feed. For the boundaries of what’s recorded, see [what Access Transparency covers](../access-transparency.md#what-access-transparency-covers).

With Enterprise Frontier Safeguards or Enterprise Data Controls, Access Transparency turns on automatically on these platforms, and you can’t turn it off:

* **Claude Platform or Claude Models on Google Cloud (Anthropic managed):** It turns on for one workspace at a time, when you turn on EFS, attach a customer-managed key, or turn off Anthropic Human Review for that workspace.
* **Claude Platform on AWS:** It turns on for one workspace at a time, when you turn on EFS for the workspace or attach a customer-managed key to it.
* **Any of these, if you offer EFS to your customers:** [Different Access Transparency rules](platforms-workspace-rules.md#when-and-where-access-transparency-turns-on) apply only in the organization that carries your customers’ traffic.

Your other workspaces get no records unless Access Transparency is on for your entire organization.

After it turns on, it starts recording within 2 hours.

The Compliance API must be on for you to read these events.

If you turn the Compliance API off, Anthropic keeps recording Access Transparency events, and you can read them once you turn it back on. Your organization’s other activity isn’t recorded while it’s off and can’t be recovered later.

To read your Access Transparency events, you need a key that can read the Activity Feed. If you use Claude Platform on AWS, skip to [On Claude Platform on AWS](#on-claude-platform-on-aws).

**1. Create a key**

[Set up the Compliance API](../compliance-api-access.md) and create a Compliance Access Key or an Admin API key that can read the Activity Feed.

**2. Read anthropic_access events**

Read `anthropic_access` events from your [Activity Feed](../compliance-activity-feed.md).

On Claude Platform, an empty result says nothing about data in customer-owned storage, because there’s currently no Access Transparency record for that data. For what AWS CloudTrail in your AWS account records about your bucket, see [Anthropic’s calls in AWS CloudTrail](external-storage-manage.md#anthropics-calls-in-aws-cloudtrail).

Here’s how to read the result:

* **No `anthropic_access` events:** Your Activity Feed shows no access to your data by Anthropic personnel, for everything [Access Transparency covers](../access-transparency.md#what-access-transparency-covers). An event can arrive up to 2 business days after the access it records.
* **An `anthropic_access` event:** Someone at Anthropic viewed your data. Look up its reason in the [reason codes](../access-transparency.md#reason-codes).

To verify the events themselves, see [Verify Access Transparency events with the transparency log](../access-transparency-log.md).

### On Claude Platform on AWS

On Claude Platform on AWS, you [sign each request with your AWS credentials](../../build-with-claude/claude-platform-on-aws.md#sigv4-authentication) instead of using a Compliance API key. To read your Activity Feed, send a `GET` request over HTTPS with these parts:

* **Host:** `aws-external-anthropic.{region}.api.aws`, where `{region}` is the region of one of your workspaces.
* **Path:** `/v1/compliance/activities`.
* **Header:** `anthropic-version: 2023-06-01`.
* **Filter (optional):** `activity_types%5B%5D=anthropic_access` in the query string, to get only Access Transparency events. Keep the brackets encoded, or the signature won’t match.

Your IAM principal needs the `aws-external-anthropic:ListComplianceActivities` action.

Here’s how to read the response:

* **A list, even an empty one:** The Compliance API is on. An event can take up to 2 business days to appear.
* **An `anthropic_access` event:** Someone at Anthropic viewed your data. The [reason codes](../access-transparency.md#reason-codes) explain why.
* **A 400 error, `Compliance API is not enabled for this organization`:** The Compliance API is off. Turn it on with the **Compliance API** toggle, wait about 1 minute, then send the Activity Feed request again.

To turn on the Compliance API, use the **Compliance API** toggle on the [Compliance](https://platform.claude.com/data-controls/compliance) page in the Claude Console. Your IAM principal needs the `aws-external-anthropic:UpdateComplianceSettings` action on `Resource: "*"`. The `AnthropicFullAccess` policy includes this action.

## Next steps

- [Review Safety Cases](flagged-cases.md): Review what automated safety monitoring finds, with your own team.
- [Check your setup](setup-console.md#5-check-your-setup): On Claude Platform, check that Sealed Safety Data reaches your bucket before you start production use.
