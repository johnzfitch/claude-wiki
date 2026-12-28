---
title: "Orla"
source_url: https://claude.com/marketplace/plugins/orla
description: "Your books, open to Claude: accounts and balances, transactions, budgets, net worth, who owes whom. It records and sorts. It cannot move money."
updated: 2026-12-28
---

# Orla

Your books, open to Claude: accounts and balances, transactions, budgets, net worth, who owes whom. It records and sorts. It cannot move money.

[Add to Claude](https://claude.ai/directory/549ba9ff-5387-4240-8248-8a4f8c358d22)

- **Developer tier:** Verified
- **Categories:** Data & analytics, Financial services, Productivity
- **Made by:** [Digital Flow PTE Ltd.](https://orla.finance/)
- **Sign-in:** Required
- **Plugin URL:** `https://app.orla.finance/api/mcp/personal`
- **Listed:** September 2026
- **More info:** [Documentation](https://orla.finance/mcp), [Support](mailto:support@orla.finance), [Privacy policy](https://orla.finance/privacy)

Orla keeps the books for people and small businesses whose money lives in more than one place: banks, cards, cash, crypto wallets and exchanges, invoices out and bills in.

This connector opens those books for reading and light bookkeeping, and nothing else.

It reads what you can read. Accounts and balances across every rail, transactions with dates and payees, your categories, budgets with what has been spent against them, what the space is worth right now, shared expenses and who owes whom, the queue of payments waiting for a human signature, and, for business spaces with counterparty monitoring, open fraud findings on the people you pay.

It writes four things. It records a transaction, corrects the category, payee or note on one, sets a budget's limit, and records a shared expense. Every write takes an idempotency key, so a retried call cannot become a second transaction. An amount, a date and an account are never editable, by anyone: an amount is what actually moved.

It cannot move money. Payments, transfers, card details and fraud verdicts are not offered on this address at all, so there is nothing for it to be refused. Orla has those tools, behind a separate door, with a human signature in front of them.

Requisites are masked by default. Card numbers, IBANs and wallet addresses come back as a short tail like 4417, in the field and inside free text, because everything an agent reads is passed to a model somebody else runs. The owner can turn full detail on for one grant, and is told on that screen exactly what it means.

You choose the reach. On the consent screen you tick which spaces the connection may see, and the screen shows the two hosts that were actually verified: where the request came from and where your browser will be sent. A connection takes no agent seat in your plan and can be revoked at any moment from the Agents screen in Orla.

Orla is at orla.finance. A free account is enough to connect.

## Tools

`orla_add_shared_expense`, `orla_amend_transaction`, `orla_book_transaction`, `orla_list_accounts`, `orla_list_budgets`, `orla_list_categories`, `orla_list_payments`, `orla_list_shared_expenses`, `orla_list_transactions`, `orla_net_worth`, `orla_risk_alerts`, `orla_risk_case`, `orla_risk_check`, `orla_risk_counterparties`, `orla_risk_trace`, `orla_set_budget`, `orla_split_balances`, `orla_whoami`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
