---
title: "Guardrails that make an offering non-promptable - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/user-profiles/promptable-offerings/guardrails"
category: "04-API-Reference/Other"
fetched_at: "2026-12-18T06:26:58Z"
tags: ["api", "prompting"]
---

2.  [User profiles](manage-claude-user-profiles.md)
3.  [Promptable offerings](manage-claude-user-profiles-promptable-offerings.md)

# Guardrails that make an offering non-promptable

Guardrails that limit instructions or output and keep those limits working, so that an offering stays non-promptable.

To count as non-promptable, as defined in [Promptable and non-promptable offerings](manage-claude-user-profiles-promptable-offerings.md), an offering needs limits that your product enforces. A system prompt helps, but a prompt alone isn’t enough. Your product also has to restrict what end customers can send, what they can see, or both.

## Guardrails that limit output

- **Return your own data, not free text:** Use [structured outputs](../Guides/build-with-claude-structured-outputs.md) to have Claude return values that your code looks up, such as product IDs. An open text field in the schema isn’t a limit. If you use a customer-managed key, check [what it turns off or changes](manage-claude-cmek-coverage-claude-platform.md#turned-off-or-changed), because that includes structured outputs with some models.
- **Use sources you control:** If the product replies in sentences, have Claude answer only from your own content. Check each reply against it with [citations](../Guides/build-with-claude-citations.md) before you display it. You can’t combine citations with structured outputs in one request.

## Guardrails that limit instructions

- **Write every instruction yourself:** Don’t let end customers change the system prompt, choose Claude’s tools, or add “custom instructions,” even as an option.
- **Protect against hidden instructions:** Files, transcripts, and web pages can carry them. Follow the guidance on [indirect prompt injection](../Test-Evaluate/test-and-evaluate-strengthen-guardrails-mitigate-jailbreaks.md#indirect-prompt-injection) and connect only the tools and data the task needs.

## Guardrails that keep limits working

- **Screen requests and replies:** Use a lightweight model to check what end customers send and what Claude returns. Decline anything outside the task. [Mitigate jailbreaks and prompt injections](../Test-Evaluate/test-and-evaluate-strengthen-guardrails-mitigate-jailbreaks.md) shows how to check what end customers send.
- **Check for workarounds:** Look for other ways to reach Claude that skip the limit. For example, if your web app has a limit but your API doesn’t, the offering might still be promptable.
- **Test the limit:** Try to break the limit before launch and again when the model, the prompt, or a feature changes. Keep a record of the results.
- **Monitor the limit:** Watch for replies that go past the limit. Throttle or block people who repeatedly try to get around it.
- **Fix gaps in the limit:** If you can’t fix a gap promptly, treat the offering as promptable. [Requirements for promptable and non-promptable offerings](manage-claude-user-profiles-promptable-offerings-requirements.md) lists what a promptable offering requires.

## More reference



[Examples of promptable and non-promptable offerings](manage-claude-user-profiles-promptable-offerings-examples.md)

Typical offerings of each kind.

## Related topics



[Requirements for promptable and non-promptable offerings](manage-claude-user-profiles-promptable-offerings-requirements.md)

What each classification requires.



[Customer support agent](../About/about-claude-use-case-guides-customer-support-chat.md)

Build a support assistant that stays on topic.
