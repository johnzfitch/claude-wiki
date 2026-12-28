---
title: "Enterprise Frontier Safeguards on Google Cloud's Agent Platform"
source_url: https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/setup-google-cloud-agent-platform
description: "Get access to Enterprise Frontier Safeguards on Google Cloud's Agent Platform, and find the API that sets a project's keys and buckets."
updated: 2026-12-18
---

# Enterprise Frontier Safeguards on Google Cloud's Agent Platform

With [Enterprise Frontier Safeguards](overview.md) (EFS), Cloud Storage buckets in your Google Cloud project hold encrypted copies of the prompts and responses that EFS covers. EFS is in beta. For supported models and enrollment steps, see [Google’s EFS documentation](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/claude/enterprise-frontier-safeguards).

To offer EFS to your own customers, follow the [Google Cloud setup steps for platforms](platforms-claude-on-google-cloud.md) instead.

Access Transparency doesn’t cover your requests to Claude Models on Google Cloud (Google managed).

Do not use EFS for traffic that includes protected health information (PHI), even if you have a Business Associate Agreement (BAA) with your cloud provider. If your company has a BAA with Anthropic, EFS is not currently available for your organization on this platform.

To set up EFS, contact your Anthropic account team for access and for the setup guide. If you don’t have an account team, contact the [Anthropic sales team](../../../product/contact-sales.md). Tell them first if data retention or data sharing is on for any Claude model in your projects. EFS covers only the endpoints and models that the setup guide lists, and it doesn’t cover batch prediction.

Ask your account team about storage, keys, Transcripts, and Safety Cases too, because the other EFS pages describe the Claude Console.

To use the Cyber Verification Program, check [what the program needs on this platform](cyber-verification-program.md#if-you-use-claude-models-on-google-cloud-google-managed).

## Set a project’s keys and buckets

Use the [data controls API](../../../api-reference/beta/organization/providers/google/projects/data-controls.md), which is in beta, to set your project’s Cloud Storage buckets and optional Cloud KMS keys. You call it on the Claude API, not on Agent Platform. You need:

* A Claude Console organization that isn’t managed through a cloud provider
* Proof that you own each project that sends requests or holds a key or bucket
* Anthropic’s approval to set keys and buckets

The setup guide from your account team has the full steps, including how to meet these requirements. After you set a bucket, EFS doesn’t use it until you opt your project in, as the guide describes.

### Keep an old key or bucket working

> [!WARNING]
> After you replace, remove, or turn off a key or bucket setting, keep that key or bucket working in Google Cloud, with the access that you granted. Anthropic still needs it for the data already stored.

To see how long to keep it, [retrieve the project’s data controls](../../../api-reference/beta/organization/providers/google/projects/data-controls/retrieve.md). The key or bucket moves to `retired_keys` (java, php: `retiredKeys`; csharp, go: `RetiredKeys`) or `retired_buckets` (java, php: `retiredBuckets`; csharp, go: `RetiredBuckets`) only after EFS stops using it for new data. Keep it until the `expires_at` (java, php: `expiresAt`; csharp, go: `ExpiresAt`) time listed there.
