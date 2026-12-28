---
title: "checkout-redesign-spec-v1"
source_url: https://assets.claude.ai/brand/artifacts/product/overview/overview-films__design-spec-from-threads__0.html
description: "Demo shown on “Claude”"
updated: 2026-12-28
---

# checkout-redesign-spec-v1

## Mobile checkout redesign — design spec v1

Assembled 1 September 2026 from Checkout redesign / — kickoff-notes.docx, the PRD draft, the #checkout-redesign export (212 messages), the funnel-dashboard export, 6 annotated screenshots · Every decided item quotes its source; conflicts are flagged, not resolved

### Problem

Mobile checkout is a five-screen flow converting at 32% cart-to-order against 41% on desktop. The funnel shows two losses: 37% of mobile carts abandon at the address step — hand-typing, validation only on submit (funnel dashboard, 30-day window to 15 Apr) — and sign-in takes the second loss at 29% (same export; see Open question 1).

### Goals

- Raise mobile cart-to-order from 32% to 40% by end of Q3 (PRD draft, Goals).
- Raise address-step completion from 63% to 80%; no increase in payment-step errors (PRD draft, Goals).
- Measured on the existing checkout funnel dashboard, 30-day window (kickoff-notes.docx, Metrics).

### Constraints

- Card fields remain in the provider’s hosted fields; their validation comes from SDK events (Edward Martinez, #checkout-redesign, 23 Apr).
- No order-API changes this quarter (kickoff notes, Decisions). US, CA and UK address formats (PRD draft). WCAG 2.2 AA.
- Ships behind a flag at 10%, then 50% (kickoff notes, Rollout).

### Proposed solution

**Direction B:** a single checkout page with address lookup on the first address line, inline validation on every field we own, express wallet buttons at the top, and a persistent order summary, collapsed by default on phones narrower than 380 pt with the total visible. Screens: Figma “Checkout B” frames 1–7.

Direction B was chosen over the two-step variant at the 21 Apr review (#checkout-redesign, 21 Apr, Camilla Lee: “B, with the summary collapsed — ship the lookup first.”). Address lookup reuses the provider already approved for the store locator (kickoff notes, Decisions).

### Open questions

**1 · Guest checkout — sources conflict; not treated as decided (per your answer).**

“Account stays required at checkout — fraud screening and order lookup depend on it (Nathan).”  
(kickoff-notes.docx, 14 Apr, Decisions)

“Reopening one thing: guest checkout. 29% of carts die at sign-in…”  
(#checkout-redesign, 24 Apr, Astrid Harris)

“Roughly two sprints including order lookup by email. Fine by me if Risk is OK.”  
(Edward Martinez, same thread)

Nathan Wilson has not replied; the thread is not closed. **Needs:** Nathan and Camilla, at or before review. If adopted, Goals and Out of scope change.

1. **Express wallet placement:** the screenshot annotation asks “wallets above the fold?” but I found no discussion of it anywhere in the folder. Flagged as unconfirmed. **Needs:** Kira O’Brien.
2. **Funnel figures run to 15 Apr.** **Needs:** Omar Johansson to refresh before Thursday’s review.

### Out of scope

Desktop checkout. Promo-code entry (Camilla Lee, 22 Apr: “a separate project”). Saved cards and wallet management. Post-purchase pages.

### Contradictions log

| # | Where sources disagree | Sources | Status |
| --- | --- | --- | --- |
| 1 | Guest checkout: required vs reopened | kickoff Decisions, 14 Apr vs thread, 24 Apr | Open — question 1 |
| 2 | Address-step target: 80% vs “parity with desktop (83%)” | PRD Goals vs GTM one-pager | PRD wins per kickoff; one-pager needs an edit |

---

Everything above traces to a document, message or export in this folder; nothing is drawn from outside it. Quotes are verbatim, trimmed with ellipses only.
