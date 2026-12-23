---
title: "Attestation retention and encryption - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/compliance-security-posture/attestation-retention"
category: "04-API-Reference/Other"
fetched_at: "2026-12-23T06:25:40Z"
tags: ["api"]
---

2.  [Compliance API](manage-claude-compliance-api.md)

# Attestation retention and encryption

Look up what Anthropic stores when someone attests on the Security posture page, for how long, and how your data-handling settings apply.

This page lists the storage rules for [Security posture attestations](manage-claude-compliance-security-posture-overview.md#attestations), which record how your organization stands on a security control.

## What Anthropic stores

Anthropic stores a control’s latest attestation in two parts: its fields and its comment.

The **fields** include:

- The control
- The attestation’s value: Completed, Accepted risk, or Failed
- When the attestation was made, and any end date
- The account of the person who attested
- In some cases, a copy of the current value of an [automatic or information-only control](manage-claude-compliance-security-posture-overview.md#controls), taken when the person attested

The Security posture page in claude.ai can ask a question when someone attests. The **comment** is the written answer saved with the attestation.

## How long Anthropic stores an attestation

Anthropic stores the fields and the comment until someone clears the attestation or Anthropic deletes them along with your organization. Other events have these effects:

| Event | Fields | Comment |
|----|----|----|
| Someone attests again, unless the [save is refused](manage-claude-compliance-security-posture-refused-saves.md) | Replaced | Kept, replaced, or deleted |
| The attestation [reaches its end date or ends automatically](manage-claude-compliance-security-posture-overview.md#what-ends-an-attestation) | Kept | Kept |
| Your organization’s custom conversation retention period passes | Kept | Kept |
| The account of the person who attested is deleted | Kept without the person’s account | Kept |
| Security posture is [turned off or not available to your organization](manage-claude-compliance-security-posture-overview.md#availability) | Kept | Kept |

While Security posture is turned off or not available, nobody can see or clear attestations or comments on the Security posture page.

If an error occurs while someone clears or replaces an attestation, its comment might stay stored.

The [Activity Feed](manage-claude-compliance-activity-feed.md) can hold a separate record of who attested, which [never includes the comment](manage-claude-compliance-security-posture-events-reference.md#what-the-feed-does-not-record). Clearing or replacing the attestation does not delete that record, and neither does deleting the account or your organization. For how long the feed keeps it, see [Who can see who attested](manage-claude-compliance-security-posture-overview.md#who-can-see-who-attested).

## How data-handling settings apply

Anthropic stores attestations under each of the following data-handling settings. None of these settings shortens how long Anthropic stores the fields or a saved comment.

| Setting | Fields | Comment |
|----|----|----|
| [Customer-managed encryption keys](manage-claude-cmek.md) (CMEK) | Stored, not encrypted with your key | Stored, encrypted with your key |
| [Zero data retention](../../02-Claude-Code-CLI/zero-data-retention.md) (ZDR) for Claude Code | Stored | Stored |
| [HIPAA-ready Enterprise plan](https://support.claude.com/en/articles/13296973-hipaa-ready-enterprise-plans) | Stored | Usually [cannot be saved](#if-your-organization-cannot-save-comments). Any saved comment is stored. |

With CMEK, your key might not take effect as soon as you set it up. A comment saved before [your key takes effect](manage-claude-cmek-how-it-works.md#when-your-key-takes-effect) stays under Anthropic’s key.

## If your organization cannot save comments

If your organization cannot save comments, the Security posture page displays no comment box and asks for no answer when someone attests. Some data-handling settings, such as those of a HIPAA-ready Enterprise plan, can have this effect. If you have such a setting, it applies even when you also use CMEK or ZDR for Claude Code.

A comment saved before those settings applied stays stored, but the page hides it. To protect a hidden comment, the page [usually refuses to save](manage-claude-compliance-security-posture-refused-saves.md#if-your-organization-cannot-see-the-comment) when someone attests to that control again.



An attestation made before those settings applied might have a hidden comment. Clearing the attestation deletes that comment, and attesting again can delete it if the save is not refused. If you might need the comment, contact your Anthropic account team first.

[PreviousResults reference](manage-claude-compliance-security-posture-results-reference.md)[NextHandle Compliance API errors](manage-claude-compliance-errors.md)
