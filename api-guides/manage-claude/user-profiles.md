---
title: "User profiles"
source_url: https://platform.claude.com/docs/en/manage-claude/user-profiles
description: "User profiles let Anthropic tell your customers' traffic apart without requiring you to disclose identifying information. Then, a restriction or ban can apply to one user profile, not your whole organization."
updated: 2026-12-23
---

# User profiles

When you call the Claude API, Anthropic ties each request to your organization. If your customers (“end customers”) use Claude through your product or platform, even without seeing the name Claude, their requests arrive under your organization too. For example, you might run a support chatbot that your app’s users talk to or resell API access to developers, such as through a gateway. Without user profiles, one end customer’s usage can lead to a restriction or a ban on your whole organization.

User profiles let Anthropic tell each end customer’s API traffic apart from your own usage and from your other end customers’ traffic. Then, a restriction or a ban can apply to one user profile instead of your whole organization. You don’t need to share identifying information about your end customers to create or use user profiles. If only your own company uses Claude, you don’t need user profiles.

When you create a user profile for an end customer, Anthropic gives it an opaque ID that holds none of the details you provide. You send that ID with every request you make for that end customer.

Whether you need user profiles [depends on who the requests are for](user-profiles/how-user-profiles-work.md#when-to-use-it).

To set up user profiles, you need to do the following:

1. [Create a user profile for each end customer](user-profiles/attribute-requests.md), and send the user profile’s ID on every request you make for them.
2. [Check that your end customers’ requests carry a user profile ID](user-profiles/attribute-requests.md#check-that-your-end-customers-requests-carry-a-user-profile-id).
3. If you offer your end customers zero data retention (ZDR) in [promptable offerings](user-profiles/promptable-offerings.md) on [certain models](api-and-data-retention.md#model-specific-data-retention-requirements), accept terms that cover their traffic. Then, check which end customers are eligible and split your traffic into workspaces. You can start this step before you finish the others. See [Offer zero data retention to your end customers](user-profiles/offer-zero-data-retention.md).

If you use Claude through a cloud platform, start with [Use user profiles on a cloud platform](user-profiles/platforms.md). If you plan to offer ZDR, first ask your account team whether you can.

## Choose your path

* [How user profiles work](user-profiles/how-user-profiles-work.md): if you’re new to user profiles or aren’t sure you need them.
* [Create user profiles and attribute requests](user-profiles/attribute-requests.md): if you write the code that creates user profiles and sends a user profile’s ID on each request.
* [Check which end customers are eligible](user-profiles/check-eligibility.md): if you offer zero data retention (ZDR) to your end customers and have to check which ones are eligible.
* [Let end customers apply for zero data retention](user-profiles/end-customer-applications.md): if Anthropic told you that your end customers apply to Anthropic for ZDR, so you don’t check them yourself.
* [Offer zero data retention to your end customers](user-profiles/offer-zero-data-retention.md): if you offer ZDR to your end customers and have to accept terms that cover their traffic.
* [Use user profiles on a cloud platform](user-profiles/platforms.md): if you use Claude through a cloud platform.
* [Manage user profiles](user-profiles/manage-profiles.md): if an end customer’s details change or Anthropic restricts or bans one of your user profiles.
* [Send an end customer a link to the Verification Portal](user-profiles-verification-portal.md): if an end customer wants to use an Anthropic program, such as the Cyber Verification Program, through your platform.
* [Offer Enterprise Frontier Safeguards to your customers](enterprise-frontier-safeguards/platforms.md): if you accept the Enterprise Frontier Safeguards (EFS) terms and offer EFS to your end customers.
