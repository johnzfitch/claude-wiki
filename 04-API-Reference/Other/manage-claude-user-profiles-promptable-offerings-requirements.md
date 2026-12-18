---
title: "Requirements for promptable and non-promptable offerings - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/user-profiles/promptable-offerings/requirements"
category: "04-API-Reference/Other"
fetched_at: "2026-12-18T06:27:16Z"
tags: ["api", "prompting"]
---

2.  [User profiles](manage-claude-user-profiles.md)

# Requirements for promptable and non-promptable offerings

Which end customers each kind of offering can serve, how many user profiles each kind needs, and the organization rule that applies to both.

These requirements apply when you offer [Enterprise Frontier Safeguards (EFS)](manage-claude-enterprise-frontier-safeguards-overview.md) to your own customers (“end customers”). Most depend on whether an offering is promptable, as [Promptable and non-promptable offerings](manage-claude-user-profiles-promptable-offerings.md) explains. For zero data retention (ZDR), start with [Check which end customers are eligible](manage-claude-user-profiles-check-eligibility.md) instead.

For a non-promptable offering on a [cloud platform](manage-claude-user-profiles-platforms.md), including Claude Platform on AWS, ask your account team which requirements apply before you create any user profiles. [EFS availability](manage-claude-enterprise-frontier-safeguards-platforms.md#availability) says where to start on your platform.

## End customers you can serve

For each offering, the classification sets which end customers you can serve with EFS:

- **Promptable:** You can serve only [eligible end customers](manage-claude-enterprise-frontier-safeguards-platforms.md#confirm-eligibility). They have to be eligible when you first serve them.
- **Non-promptable:** On Claude Platform, you can serve all of the offering’s end customers. Only those who [store their own safety data](manage-claude-enterprise-frontier-safeguards-platforms-customer-bucket.md) and [review their own Safety Cases](manage-claude-enterprise-frontier-safeguards-flagged-cases.md) must be eligible.

You can still serve a promptable offering’s [other end customers](manage-claude-enterprise-frontier-safeguards-platforms.md#other-customers) with standard data retention and human review, as described in [Covered models](../../15-Claude-AI-Features/covered-models.md).

## User profiles

For each offering, the classification sets how many [user profiles](manage-claude-user-profiles.md) you need:

- **Promptable:** Use a single user profile for each end customer, or [two if they serve Claude to their own customers](manage-claude-enterprise-frontier-safeguards-platforms-eligibility-rules.md#customers-who-serve-claude).
- **Non-promptable:** On Claude Platform, [one user profile](manage-claude-enterprise-frontier-safeguards-platforms-whole-application.md) marked as non-promptable can cover all of the offering’s end customers except those who [must be eligible](#end-customers). Create a separate user profile for each of those.

A [restriction or ban](manage-claude-user-profiles-how-user-profiles-work.md) on a shared user profile affects every end customer it covers. Don’t send a promptable offering’s traffic under a shared user profile, even if one product has both kinds of offering.

An end customer’s user profile shouldn’t change. If you need to change it, don’t change it more than once in any 30-day period.

[Create user profiles and attribute requests](manage-claude-user-profiles-attribute-requests.md) shows how to send a user profile’s ID on each request.

## Organization

Use an external organization to serve all of your end customers. Keep it separate from the organization that you use internally. Promptable and non-promptable offerings can share the external organization.

In these cases, serve your end customers from a separate project or account instead. Both kinds of offering can share it:

- **Claude Models on Google Cloud (Google managed):** A separate project
- **Amazon Bedrock:** A separate account

[Use user profiles on a cloud platform](manage-claude-user-profiles-platforms.md) covers where to create user profiles in these cases.

## Reference



[Examples of promptable and non-promptable offerings](manage-claude-user-profiles-promptable-offerings-examples.md)

Typical offerings of each kind.



[Guardrails that make an offering non-promptable](manage-claude-user-profiles-promptable-offerings-guardrails.md)

Enforce the limits of a non-promptable offering.

[PreviousPromptable offerings](manage-claude-user-profiles-promptable-offerings.md)[NextCreate and use user profiles](manage-claude-user-profiles-attribute-requests.md)
