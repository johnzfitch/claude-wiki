---
title: "Security posture in the Compliance API - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/compliance-security-posture/overview"
category: "04-API-Reference/Other"
fetched_at: "2026-12-13T06:21:24Z"
tags: ["api", "security"]
---

# Security posture in the Compliance API

Copy page



Understand what the Compliance API exposes about the Security posture page (Security Center) in claude.ai and where to start.

Copy page





To enable the Compliance API, see [Set up the Compliance API](manage-claude-compliance-api-access.md).

The **Security posture** page in claude.ai **Organization settings** compares your organization’s Claude settings with Anthropic’s recommended security controls. Through the Compliance API, your security tools can read the changes that the page records. They can also read current results. Security posture reports on your settings and does not change them. The sidebar item is **Security posture**, and the page it opens is headed **Security Center**.

## Choose your path

To get changes on the page into your security information and event management (SIEM) system, start with [Send Security posture events to your SIEM](manage-claude-compliance-security-posture-send-events.md). If you already ingest the whole Activity Feed, you have them; check two things in the [If you already ingest the full feed](manage-claude-compliance-security-posture-send-events.md#if-you-already-ingest-the-full-feed) section.

- To alert on risky changes, see [Detect changes in Security posture](manage-claude-compliance-security-posture-detect-changes.md).
- To normalize to the Open Cybersecurity Schema Framework (OCSF), see [Map Security posture events to OCSF](manage-claude-compliance-security-posture-ocsf-mapping.md).
- To find who accepted which risk, when, and until when, see [Security posture events reference](manage-claude-compliance-security-posture-events-reference.md); for risks in effect, see [Current results](#current-results).

To work with current results from the endpoint, use these pages:

- For dashboards, see [Security posture results reference](manage-claude-compliance-security-posture-results-reference.md).
- To verify stored events, see [Check stored Security posture events against current results](manage-claude-compliance-security-posture-check-events-against-results.md).
- If the endpoint and the page disagree, see [How an attestation shows in the response](manage-claude-compliance-security-posture-results-reference.md#how-an-attestation-shows-in-the-response).

To learn who can see the Security posture page, attest on it, or turn it off and on, see [Roles for the Security posture page](manage-claude-compliance-security-posture-roles.md).

If the Security posture page refuses to save an attestation because of its comment, see [Refused saves on the Security posture page](manage-claude-compliance-security-posture-refused-saves.md).

To understand the data, read on.

## What Security posture evaluates

Security posture evaluates a list of controls and gives each one a result.

### Controls

A control is one recommended setting or practice, such as single sign-on. Each control has a display name and an identifier. The identifier is the same for every organization. A control can also have a current value (`current_value`) and a recommended value (`desired_state`). Controls come in three kinds:

| Kind | What decides its result | Example |
|:---|:---|:---|
| Automatic control | An automatic check of the current value against the recommended value, unless an attestation is in effect. | `sso_enabled` |
| Manual control | A person, because Anthropic cannot read the setting, for example when it lives in another vendor’s console. | `oauth_conditional_access` |
| Information-only control | Nothing: there is no recommended value, so the control is reported and not rated. | `allowed_invite_domains` |

### Attestations

An attestation is a person’s recorded statement of how the organization stands on a control; it is not the result of a check. Most controls can carry an attestation, automatic ones included, whatever their check’s result. An attestation has one of three values:

- Completed (`completed`): the control is in place.
- Accepted risk (`accepted_risk`): the control is not in place, and the organization accepts the risk.
- Failed (`control_failed`): the control is not in place.

Someone who can attest does so on the page. The API reads attestations and cannot make them. The page can ask a question when someone attests and sometimes requires an answer. It stores the answer with the attestation as its comment, up to 2,000 characters (see [What Anthropic stores when someone attests](#what-anthropic-stores-when-someone-attests)). An Activity Feed activity never includes the comment or shows that one exists. The endpoint returns no comments either.

To learn who can attest, see [Roles for the Security posture page](manage-claude-compliance-security-posture-roles.md).

When someone saves an attestation, Security posture gives the attestation an end date that falls 90 days after the save. If that person chooses to save the attestation without an end date, the attestation gets none.

### Results

Each control has one of four results.

| Result | Meaning |
|:---|:---|
| Passed (`passed`) | Meets the recommended value, or an attestation of Completed or Accepted risk is in effect. |
| Failed (`failed`) | Does not meet the recommended value or is attested as Failed (`control_failed`). |
| Not attested (`not_attested`) | A manual control with no attestation in effect. |
| Descriptive (`descriptive`) | Not rated, even when attested; it covers information-only controls and controls that do not apply or could not be read. |

An accepted risk in effect counts as Passed on an automatic or manual control, though the control is not in place. In the response, an automatic control [attested as Completed while its check fails](manage-claude-compliance-security-posture-results-reference.md#how-an-attestation-shows-in-the-response) is `failed`.

### What ends an attestation

An attestation stays in effect until one of three things happens:

- Someone clears or changes it.
- Its end date (`review_date`) arrives.
- On an automatic or information-only control, the current value changes, or, for an accepted risk on some automatic controls, the check passes.

Without an attestation in effect, an automatic control’s result follows its check, and a manual control is Not attested.

## Changes over time: the Activity Feed

The Activity Feed answers what changed, when, and who changed it. It records an activity when someone attests to a control, changes an attestation, or clears one, and sometimes when one ends automatically.

These pages’ titles call the activities events. Reading them takes the `read:compliance_activities` or `read:org_audit` scope. [Security posture events reference](manage-claude-compliance-security-posture-events-reference.md) lists their fields. To collect them, see [Send Security posture events to your SIEM](manage-claude-compliance-security-posture-send-events.md).

## Current results: the endpoint

The endpoint answers what a control’s result is at the time of the request. Use it to report across the organizations under your [parent organization](manage-claude-compliance-api.md#how-the-compliance-api-works). Each call reads one organization and returns no history. For each control it lists, the response gives its `id`, `display_name`, and result in `rating`, using the identifiers in the [results table](#results).

Calling it takes the `read:compliance_org_data` or `read:org_audit` scope.

The page, the endpoint, and the feed do not always show the same thing, because the response leaves out some controls and some attestations. See [How an attestation shows in the response](manage-claude-compliance-security-posture-results-reference.md#how-an-attestation-shows-in-the-response) and [Check stored Security posture events against current results](manage-claude-compliance-security-posture-check-events-against-results.md).

## Availability

**If your organization is on Claude Enterprise, Security posture is available to it, and its parent organization has the Compliance API enabled,** the Activity Feed records attestation activities for it, and the endpoint returns your organization’s results.

You also need a Compliance Access Key with the matching scope. These pages assume you have read [Set up the Compliance API](manage-claude-compliance-api-access.md) and [Query the Activity Feed](manage-claude-compliance-activity-feed.md).

**If your organization is on another plan or is a Claude Console organization,** the Activity Feed records no Security posture activities for it, and the endpoint returns 404.

**If the Security posture page has been turned off for your organization,** the endpoint returns 404 for your organization until the page is turned on. Even a key for the parent organization gets that 404.

To learn who can turn the Security posture page on, see [Roles for the Security posture page](manage-claude-compliance-security-posture-roles.md).

For some organizations, the endpoint returns 404 even when all three conditions hold and the page has not been turned off.

## Who can see who attested

Each attestation activity that a person caused records their user ID, their email address at the time, and the request’s IP address and user agent. Any key that covers the organization and holds `read:compliance_activities` or `read:org_audit` can read them, even after they leave the organization or their account is deleted. Deleting the organization does not remove these activities from the Activity Feed, which retains activities for 6 years. The organization’s own keys stop working when it is deleted.

Any key with both `read:compliance_org_data` and `read:compliance_user_data`, or `read:org_audit`, can read, in the endpoint’s `attested_by`, the user ID of the person who attested, where the endpoint returns it, even for attestations made before you had access.

These values are personal data; your copies outlive the person’s membership. Before you collect this data, tell the people who attest.

## What Anthropic stores when someone attests

Anthropic stores one attestation for each control, including the value, when it was made, any end date, and the account of the person who attested. Attesting again replaces it unless the save is refused (see [Refused saves on the Security posture page](manage-claude-compliance-security-posture-refused-saves.md)).

Anthropic keeps storing an attestation after its end date arrives or it [ends automatically](#what-ends-an-attestation), until someone clears it or Anthropic deletes it with the organization. If the account of the person who attested is deleted, Anthropic keeps storing the attestation, which no longer says who attested. Any Activity Feed activities that this person caused still name them. Clearing or replacing the attestation removes nothing from the Activity Feed (see [Who can see who attested](#who-can-see-who-attested)).

[Customer-managed encryption keys (CMEK)](manage-claude-cmek.md), [zero data retention (ZDR) for Claude Code](../../02-Claude-Code-CLI/zero-data-retention.md), and a [HIPAA-ready Enterprise plan](../../17-Billing-Plans/hipaa-ready-enterprise-plans.md) do not change what Anthropic stores of an attestation’s control, value, dates, and account. None of the three shortens how long Anthropic stores them. CMEK does not encrypt these fields.

An attestation’s comment is the answer to the question that the Security posture page can ask when someone attests. Anthropic stores an attestation’s comment until someone clears the attestation or Anthropic deletes the comment with the organization. Attesting again can replace or remove the comment. A custom conversation retention period does not shorten how long Anthropic stores the attestation or the comment. Activity Feed activities never include the comment (see [What the feed does not record](manage-claude-compliance-security-posture-events-reference.md#what-the-feed-does-not-record)).

Some organizations cannot save a comment with an attestation because of their data-handling settings, such as CMEK or ZDR. For those organizations, the Security posture page shows no comment box and asks for no answer when someone attests.

If an organization saved a comment before those settings applied to it, the comment stays stored with its attestation. The Security posture page does not show that comment, and saving that attestation again can be refused or can delete the comment without showing it. See [If your organization cannot see the comment](manage-claude-compliance-security-posture-refused-saves.md#if-your-organization-cannot-see-the-comment).

While Security posture is not available to an organization, Anthropic keeps storing its attestations and comments. In that time, nobody can see or clear them on the Security posture page.
