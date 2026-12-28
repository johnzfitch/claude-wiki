---
title: "elena-barna-2026-Q1"
source_url: https://assets.claude.ai/brand/artifacts/product/overview/overview-films__eng-performance-reviews__0.html
description: "Demo shown on “Claude”"
updated: 2026-12-28
---

# elena-barna-2026-Q1

## Elena Barna — Q1 2026 review draft

Drafted from Q1 work (GitHub, Linear, Slack, on-call log) and the growth areas in her Q4 review · Framework: eng-career-framework.pdf · Saved to Reviews / 2026-Q1 / drafts · The rating is left blank; two calls are flagged for you at the end

### Summary

Strongest quarter of her last three. Shipped the Ledger v2 read path on schedule, carried the payments on-call through the 4 Feb incident, and became the de facto reviewer for ledger-service. Every claim below links its evidence; nothing here is drawn from memory or sentiment.

### Technical execution competency 1 of 4

Delivered the Ledger v2 read path behind a flag and migrated 34M rows with zero data incidents #1688 · Linear ledger-service #612 · GitHub. The cutover cut p99 read latency 41% Grafana · ledger-p99 · 12 Mar.

### Design and architecture competency 2 of 4

Wrote RFC-031 (dual-read cutover); adopted with two amendments after design review RFC-031 Slack · #eng-design · 18 Feb. The rollback plan in that RFC is why the March cutover was uneventful. Whether this counts as cross-service ownership is your call — see Needs your judgment.

### Operational excellence competency 3 of 4

Paged for the duplicate-postings incident on 4 Feb, wrote the postmortem the same week, and the fix removed the retry path that caused it #1761 Slack · #incidents · 4 Feb; no repeat of the incident since. Two on-call weeks this quarter, both handoffs written on time Linear · Payments on-call.

### Collaboration and code review competency 4 of 4

41 reviews given this quarter (team median 24); 58% of ledger-service reviews had Elena as sole approver GitHub · reviews by ebarna. Unblocked the payouts-api contract-test failure for Marcus Nguyen within the day #1712 Slack · #payments-platform · 20 Jan.

### Progress on last cycle’s growth areas

1. *Own a cross-service design end to end*: RFC-031 and the migration are direct evidence; see Needs your judgment.
2. *Spread review ownership in ledger-service*: review count rose from 36 to 41 and sole-approver share moved from 64% to 58%; partial.

### Suggested growth areas for Q2

- Hand primary review of two ledger-service areas to Kira O’Brien and Omar Johansson; stay as second reviewer.
- Write the payouts-api side of the next cross-service change herself rather than pairing it out.

### Rating

**Rating:** Left for you. The framework’s rating definitions are on p. 9 of eng-career-framework.pdf; this draft does not propose one.

### Needs your judgment 2

1. Whether Ledger v2 counts as “owns a cross-service design end to end” (L5) or a large single-service change with a clean interface (L4). The RFC spans ledger and payouts, but the payouts side was implemented by Nathan Wilson. Your call changes growth area 1 from met to partial — the draft language reads either way.
2. The sole-approver number fell, but two of the five new ledger-service reviewers were only added in March. Whether the trend is real by review time is a judgment, not a metric; the raw review list is linked so you can read the March slice yourself GitHub · reviews by ebarna · Mar.

### Not included, deliberately

Peer-feedback quotes (collection closes Friday; slot reserved under each competency), and anything from #eng-social. If you want customer-impact framing for the latency win, the support-ticket delta is in Zendesk · ledger tag · Q1 but I have not claimed causation.

---

Drafts for your other four reports follow the same structure and are in the same folder: marcus-nguyen-2026-Q1, kira-obrien-2026-Q1, omar-johansson-2026-Q1, fatima-davis-2026-Q1. Each flags its own judgment calls; none proposes a rating.
