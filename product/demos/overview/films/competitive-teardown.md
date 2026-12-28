---
title: "Competitive teardown: the result"
source_url: https://assets.claude.ai/brand/artifacts/product/overview/overview-films__competitive-teardown__0.html
description: "Demo shown on “Claude”"
updated: 2026-12-28
---

# Competitive teardown: the result

## Teardown: Acme and Northwind

Browsed 28–31 Aug 2026: both products on trial accounts, docs, changelogs, pricing pages, 40 recent reviews (G2, Capterra) · Cross-checked against our shipped flows in Figma and the Q3 roadmap in Linear

### Feature and positioning matrix

Acme sells breadth — "everything your team runs, one plan". Northwind sells control: approvals, audit, enterprise IT. We sell time-to-live; the matrix backs it.

|  | Us | Acme | Northwind |
| --- | --- | --- | --- |
| **SSO + SCIM** | Every paid plan | Gated to Business† | Gated to Enterprise |
| **Audit log** | 18 months | 90 days | 12 months |
| **API rate limit** | 600 req/min | 120 | 300 |
| **Templates** | 14 | 52 | 31 |
| **Free plan seats** | 1 | 3 | 2 |
| **Usage-based pricing** | No | Flex, since 12 Aug | No |
| **Time-to-launch reporting** | Yes | No | No |

† Acme's docs still list SAML as closed beta.

### Where we clearly win

- **Enterprise admin.** SSO and SCIM on every paid plan and an 18-month audit log; Acme gates SSO to Business (and its docs say SAML is still in closed beta), Northwind to Enterprise.
- **API headroom** at 600 requests a minute is two to five times theirs.
- **Time-to-launch reporting** exists only in our product.

### Where we're exposed

- **Templates:** 14 against 52 and 31.
- **Free plan seats:** one against three and two; 9 of 40 reviews name it as the reason for choosing Acme.
- **No usage-based option** for seasonal firms since Acme shipped Flex on 12 August.

### What the reviews say

The split shows up verbatim: admins praise our provisioning ("cleanest SCIM sync we've run" — G2, July) while small agencies cite Acme's free seats and template library as the reason they never trialed us. Northwind's reviews barely mention features; they mention procurement.

### Shipped since 1 June, unanswered

| Competitor | Shipped | Date | On our roadmap? |
| --- | --- | --- | --- |
| Northwind | NetSuite integration | 5 Jun | No |
| Northwind | Kickoff assistant | 19 Jun | Backlog, unscheduled |
| Acme | Free plan expanded to three seats | 2 Jul | No |
| Northwind | Approvals v2, conditional steps | 24 Jul | In flight — PL-214, Q3 |
| Acme | Flex usage-based pricing | 12 Aug | No |

#### For the roadmap conversation

Of the four not scheduled, the reviews point at two: free-plan seats (nine mentions) and the kickoff assistant (six mentions, all from agencies under 20 people). Flex pricing has no review signal yet; NetSuite matters only for the enterprise segment we win on admin.
