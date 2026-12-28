---
title: "Saved-views PRD: the result"
source_url: https://assets.claude.ai/brand/artifacts/product/overview/overview-films__prd-from-a-one-pager__0.html
description: "Demo shown on “Claude”"
updated: 2026-12-28
---

# Saved-views PRD: the result

## Saved views — PRD

Draft 0.9 · 28 Aug 2026 · From your interview answers, in prd-template.docx's nine sections · Depth: PRD-bulk-export.docx · Open questions flagged ⚑ for Thursday's design review

### 1 Problem

Support leads run morning triage from filtered queues, and the filters reset on every navigation. In the interview you counted five rebuilt filters before 9:30 and called losing the escalations queue "the one that actually costs us money."

Leads average 11.4 filter changes per session (July), and 62 of the last 200 `workflow` tickets ask to keep a filter.

### 2 Goals and non-goals

**Goals**

- **G1** Save the current filters as a named view in two clicks.
- **G2** A view shares to the team space; teammates duplicate it.
- **G3** Up to ten views per user: rename, reorder, delete.
- **G4** Views respect the October permissions model; a view never shows a ticket the user cannot open.

**Non-goals**

- Any change to the filter-service backend this quarter.
- Scheduled exports of a view — split to its own one-pager.
- Admin-curated default views — ⚑ design review, not scoped.

### 3 Users

**Primary.** Support leads — about 140 across 60 accounts — who run morning triage and own escalations end to end. **Secondary.** Senior agents working from a lead's shared view. Admins touch views only through the permissions model (G4); we are not building for them this quarter.

### 4 Requirements

Nine, grouped Create, Manage, Apply; each carries behavior, acceptance criteria and edge cases at the depth of PRD-bulk-export.docx.

| Group | IDs | Covers |
| --- | --- | --- |
| **Create** | R1–R3 | Save filters as a view; naming; share to team on save |
| **Manage** | R4–R6 | Rename, reorder, delete; ten-view cap; duplicate a shared view |
| **Apply** | R7–R9 | One-click apply; survives navigation; stale-filter warning |

Sample edge (R1): a view referencing a since-deleted tag still saves, and shows a warning chip on apply. ⚑ Chip placement is a design-review question. The other eight edge cases follow the same table format in the template.

### 5 Success metrics

| Metric | Baseline | Target | Measured |
| --- | --- | --- | --- |
| Filter changes per session, leads | 11.4 (Jul) | Under 4 by 30 Nov | `filter_apply`, weekly |
| Weekly active leads with a saved view | 0 | 60% by 30 Nov | `saved_views` job |
| Tickets asking to keep a filter | 62 of 200 | Under 10 / quarter | Zendesk tag report |

**6 Constraints.** The October permissions model is a hard dependency (G4); the filter service is read-only for us this quarter, so views store filter state client-side. **7 Rollout.** Behind the `saved_views` flag; two design partners in week one; GA in November. **8 Risks.** The ten-view cap may be low for the two largest accounts; shared views multiply the G4 edge cases.

### 9 Open questions (design review)

- ⚑ Where "Save as view" lives when the toolbar collapses at narrow widths.
- ⚑ Warning-chip treatment for deleted-tag views (R1).
- ⚑ Does a shared view carry sort order, or only filters?
- ⚑ Empty state for a lead's first visit.
