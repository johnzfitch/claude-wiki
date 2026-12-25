---
title: "Linked billing is now available in beta"
source_url: https://claude.com/changelog/linked-billing-beta
description: "In beta, products built on the Claude API can now bill a customer's usage to that customer's Claude Platform organization, if both organizations pay Anthropic directly and the customer's admin approves."
published: 2026-11-17
---

# Linked billing is now available in beta

In beta, products built on the Claude API can now bill a customer's usage to that customer's Claude Platform organization, if both organizations pay Anthropic directly and the customer's admin approves.

Products built on the Claude API can now bill a customer's usage to that customer's Claude Platform organization, with no API key to paste. Linked billing is in beta for requests to `/v1/messages` and `/v1/chat/completions`, when both the customer's organization and the product's organization pay Anthropic directly.

Message Batches and billable code execution can't bill the customer. Someone with the Admin or Billing role in the customer's organization approves the link on an Anthropic-hosted page.

Linked requests run in the product's organization, so its rate limits, data retention, and encryption keys apply, and the customer's own arrangements, like IP allowlists and zero data retention, don't.

Customers who need HIPAA, FERPA, or customer-managed key coverage shouldn't link. Under the linked billing terms, Anthropic may share the customer's name, email, organization name, and similar information with the product.

The product chooses on each request who pays, though it may bill a customer only for requests that customer directs. If a customer-paid request can't be billed to that customer, Anthropic refuses the request instead of billing the product.

Some promotional credits can't pay for these requests. Customers can set a monthly spend limit, which isn't exact, for each product and unlink at any time. Anthropic uses list prices to measure progress toward a limit.

To start, builders create an OAuth app in the Claude Console and add `billing_policy` to the requests the customer pays for. Some other things aren't supported in beta.

- **Launch stage:** Beta
- **Product:** Claude Platform
- **Feature:** Usage and billing
- **Surface:** Claude Console
- **Department:** Engineering, Finance
- **Account type:** API
- **Related links:** [Blog](../../blog/2026/linked-billing-on-claude-platform.md), [Docs](../../api-guides/manage-claude/oauth-apps/linked-billing.md), [Linked billing terms](../../company/legal/linked-billing-terms.md)
