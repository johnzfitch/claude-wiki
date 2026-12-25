---
title: "Promptable and non-promptable offerings"
source_url: https://platform.claude.com/docs/en/manage-claude/user-profiles/promptable-offerings
description: "Classify an offering as promptable or non-promptable before you serve end customers with Enterprise Frontier Safeguards or zero data retention."
updated: 2026-12-18
---

# Promptable and non-promptable offerings

A promptable offering lets your own customers (“end customers”) give Claude open-ended instructions and get open-ended output. A non-promptable offering reliably limits the instructions, the output, or both. If you offered [Enterprise Frontier Safeguards (EFS)](../enterprise-frontier-safeguards/overview.md) on Claude Platform through a coding assistant and a fraud check, the difference would set who each one could serve. With EFS, the promptable coding assistant could serve only [eligible end customers](../enterprise-frontier-safeguards/platforms.md#which-customers-can-get-efs), and the non-promptable fraud check could serve others too.

## When promptable offerings affect you

The difference between promptable and non-promptable offerings matters when you offer your own customers EFS or, on [certain models](../api-and-data-retention.md#model-specific-data-retention-requirements), zero data retention (ZDR). It matters most if you:

* Want to serve end customers who aren’t eligible
* Have a product that uses Claude in more than one way, such as a recap and a chat
* Plan to change what end customers can enter or see

## How promptable offerings work

In a promptable offering, end customers have something close to general API access to Claude and decide what it’s used for. That’s why each of them has to be [eligible for EFS](../enterprise-frontier-safeguards/platforms.md#which-customers-can-get-efs) when you first serve them with EFS. The same rule applies to [eligibility for ZDR](check-eligibility.md). You can still serve other end customers with standard data retention and human review, as described in [Covered models](../../../help/privacy-legal/covered-models.md).

In a non-promptable offering, your product determines what Claude can be used for. Who has to be eligible depends on what you offer and where:

* **EFS on Claude Platform:** You can serve all of the offering’s end customers. Only those who [store their own safety data](../enterprise-frontier-safeguards/platforms-customer-bucket.md) and [review their own Safety Cases](../enterprise-frontier-safeguards/flagged-cases.md) have to be eligible.
* **EFS on a cloud platform, including Claude Platform on AWS:** Start with the [requirements for each kind of offering](promptable-offerings/requirements.md).
* **ZDR:** Ask your account team [how the eligibility check applies](check-eligibility.md#if-your-end-users-cant-direct-or-prompt-the-model).

*[Image: Four offerings, and whether each one limits the instructions to Claude, the output from Claude, or both]*

In each offering, instructions go to Claude and output comes back. A coding assistant is promptable: people ask for anything and get the code Claude writes. Three offerings are non-promptable. A meeting recap limits the instructions: you write them, and people get a summary. A shopping assistant limits the output: people ask in their own words and get only your listings. A fraud check limits both: people make a purchase and see “approved” or “declined.”

An offering’s classification sets which end customers you can serve and how many [user profiles](../user-profiles.md) you need. [Requirements for promptable and non-promptable offerings](promptable-offerings/requirements.md) has the rules for EFS.

## Classify an offering

Classify each offering in a product separately. If a product has a fixed recap and an open chat, the chat is promptable even though the recap isn’t.

To find out whether an offering is promptable, ask two questions about what an end customer can do in the offering:

**1. Can they tell Claude what to do in their own words?**

* **Yes, instructions are open-ended:** They can type their own requests, even if your product adds a system prompt.
* **No, instructions are limited:** They click a button, pick an option, or supply content, and only you write the instructions.

**2. Can they get back whatever they ask for?**

* **Yes, output is open-ended:** They can get Claude to produce almost anything, such as code, essays, or a video of any scene.
* **No, output is limited:** They get only what your product allows, such as listings from your catalog or answers about their own bookings.

The two answers give the offering’s classification:

* **Yes to both:** The offering is promptable.
* **No to one or both:** The offering is non-promptable. A “no” counts only if your product enforces it.

A system prompt alone isn’t enough. Your product needs [guardrails that make an offering non-promptable](promptable-offerings/guardrails.md).

An assistant that covers only one field, such as legal research, is still promptable if end customers can ask in their own words and get Claude’s answers as written.

If you aren’t sure, contact your Anthropic account team before you go live. Describe what end customers can enter, what they see, and how you enforce the limit. Until you have an answer, treat the offering as promptable.

## Considerations

* **Product changes:** Classify an offering again before you make any of these changes:

  * Add a chat box, a custom instructions field, or an API
  * Show Claude’s output where you used to show only your own data
  * Let people edit or extend a result by prompting
  * Accept a new kind of content, such as links or file uploads

* **Usage Policy:** The [Usage Policy](../../../company/legal/usage-policy.md) applies to every offering, promptable or not.

## Reference

- [Examples of promptable and non-promptable offerings](promptable-offerings/examples.md): Typical offerings of each kind.
- [Guardrails that make an offering non-promptable](promptable-offerings/guardrails.md): Enforce the limits of a non-promptable offering.

## Related topics

- [Requirements for promptable and non-promptable offerings](promptable-offerings/requirements.md): What each classification requires.
