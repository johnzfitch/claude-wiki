---
title: "Use a customer's own bucket and key"
source_url: https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms-customer-bucket
description: "When a customer should hold their own bucket and key for Enterprise Frontier Safeguards, and what their team can read in that bucket."
updated: 2026-12-18
---

# Use a customer's own bucket and key

With [Enterprise Frontier Safeguards (EFS)](platforms.md), a customer can hold their own bucket in Amazon S3 or Google Cloud Storage. A key of their own is optional.

## When to use a customer’s own bucket and key

Use a customer’s own bucket and key when you:

* Serve a customer who needs to keep safety data in their cloud account
* Serve a customer who needs to be able to revoke their key

## How a customer’s own bucket works

You send the customer’s traffic through a workspace that you link to them alone, and their team reviews their [Safety Cases](flagged-cases.md).

Whoever holds the key can revoke it for the traffic that uses it. A failure of your key or bucket affects every customer whose traffic uses them. A failure of a customer’s key or bucket usually affects only that customer.

After a workspace uses the bucket, you can’t delete its storage destination. The customer should plan to [keep the bucket](external-storage-manage.md#change-or-stop-using-your-bucket), any key, and Anthropic’s access to both.

## What your customer can see

Your prompts and instructions in their traffic are stored, encrypted, in their bucket as [Sealed Safety Data](customer-owned-storage.md#whats-stored-and-where), which their team can’t read. Their team can read the bucket’s Transcripts (readable copies of prompts and responses) and Safety Cases, which show part of that text.

> [!WARNING]
> A customer who holds the bucket and sends requests might infer text that you add to those requests, even with no Safety Case. That includes your system prompt, tool definitions, and tool results. Keep secrets out of that text.

Three rules apply to Transcripts:

* Their bucket receives Transcripts only for requests that lead to a Safety Case.
* Transcripts show Claude’s responses, tool calls with their results, and user messages, including text that you add to them.
* On Claude Platform, Transcripts leave out your system prompt, tool definitions, MCP server definitions, and output schemas.

To keep your prompts from a customer, hold the bucket yourself.

- [Set up a customer’s own bucket and key](platforms-customer-bucket-set-up.md): A workspace linked to your customer, with their bucket and any key attached.

## Reference

- [Bucket lookup and setup files](platforms-customer-bucket-setup-files.md): Find buckets, reuse a linked workspace, and review the files.
- [Workspace and platform rules](platforms-workspace-rules.md): Credentials, Access Transparency, and other platforms.

## Related topics

- [Onboard a customer](platforms-onboard.md): Get a customer’s user profile approved.
- [Manage customers](platforms-manage-customers.md): Approvals, Safety Cases, and failures.
