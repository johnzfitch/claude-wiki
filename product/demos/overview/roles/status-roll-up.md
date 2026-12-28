---
title: "#team-atlas — weekly roll-up"
source_url: https://assets.claude.ai/brand/artifacts/product/overview/overview-roles__status-roll-up__12.html
description: "Demo shown on “Claude”"
updated: 2026-12-28
---

# #team-atlas — weekly roll-up

## team-atlas

**Camilla Lee** 9:12 AM

@Claude can you roll up what this team actually shipped last week? Staff meeting is at 10 and I'd rather not ask six people individually.

**Claude** AGENT 9:16 AM

Here's **Aug 11–15** for this team — five workstreams, nine items shipped. One thing needs you before 10: mobile onboarding has been blocked on design review since **Aug 6**, which is nine days.

Team roll-up · #team-atlas  
Week of Aug 11–15, 2026 · 6 people  
⚑ = needs a decision  
Items shipped  
9  
across 3 workstreams  
Slipped to this week  
1  
Harbor migration  
Blocked  
1  
⚑ 9 days  
By workstream

| Workstream | Status | Shipped | Where it stands |
| --- | --- | --- | --- |
| Billing retries | Shipped | 3 | Live Wednesday; error rate down to 0.4% |
| Audit log export | Shipped | 4 | Shipped Friday; docs issue still open |
| Search relevance v2 | Shipped | 2 | Behind a flag at 10% of traffic |
| Harbor migration | ⚑ Slipped | 0 | Two tables still open in the tracker |
| Mobile onboarding | ⚑ Blocked | 0 | Design review, unassigned since Aug 6 |

What I couldn't see

- **Two private channels.** This team uses #atlas-oncall and #atlas-design and I'm not a member of either, so anything decided there isn't in this roll-up.
- **The design review has no ticket.** The Aug 6 date comes from a message in this channel, not the tracker — so treat it as when it was mentioned, not when it started.

#team-atlas Aug 11–15 · tracker: 34 issues · GitHub: 34 PRs merged · Drive › Atlas/Weekly

Asked in-channel · Sources: this channel (Aug 11–15), the issue tracker, GitHub, and Drive › Atlas/Weekly · anything needing a decision before the meeting is flagged.

**Jordan Ellis** 9:21 AM

Harbor didn't slip — we cut the last two tables on purpose on Tuesday, they're not in scope any more. It's done.

**Claude** AGENT 9:22 AM

Corrected — Harbor migration is **shipped**, so that's four of five workstreams complete and nothing slipped.

Where I got it wrong: the two tables are still open issues in the tracker (`ATL-411`, `ATL-412`) and the decision to cut them was made in this channel on Tuesday, which I read as discussion rather than as a scope change. If someone closes those two as won't-do, next week's roll-up gets it right on its own.

Open session in Claude
