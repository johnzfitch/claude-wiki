---
title: "design-system-review-sprint-42"
source_url: https://assets.claude.ai/brand/artifacts/product/overview/overview-films__design-police__0.html
description: "Demo shown on “Claude”"
updated: 2026-12-28
---

# design-system-review-sprint-42

## Design system review — Sprint 42

Monday 1 September 2026 · Scope: 9 shipped screens in Design QA / Sprint 42 and 4 open PRs labeled `ui` · Reference: tokens.json (Tide 4.2), component library v3.1, spacing scale, interaction patterns

**9 findings** against the system: 2 high 4 medium 3 low. Severity reflects user-visible impact and how far the drift spreads. 6 screens and 2 PRs already match the system — they are listed at the end and not annotated.

### Where the drift is

| # | Finding | Where | Severity |
| --- | --- | --- | --- |
| 1 | Hardcoded hex and px in the plan card | PR #4821 · `PlanCard.module.css` | Medium |
| 2 | Primary button is a custom purple | Checkout / Payment | High |
| 3 | Modal built from scratch, not Tide Dialog | PR #4796 · `RenameModal.tsx` | High |
| 4 | Off-scale spacing (20 / 28 px) | Billing panel | Medium |
| 5 | Table rows have no hover or focus state | Members list | Medium |
| 6 | Non-token shadow on the filter dropdown | PR #4833 · `FilterMenu.tsx` | Medium |
| 7 | 13 px custom body size | Settings / Notifications | Low |
| 8 | Drawer opens with linear easing | Orders drawer | Low |
| 9 | Icon set mixes Tide and Lucide | Empty states (3 screens) | Low |

#### 1 · Plan card hardcodes a border color and a gap Medium

**Where:** PR #4821 `feat/billing-compact-plan-card`, `src/features/billing/PlanCard.module.css`, lines 7 and 9.

**Drift:** `border: 1px solid #E4E4E7` bypasses the token — the hex is Tide’s retired gray-200, so the card renders wrong in dark mode — and `gap: 20px` sits between space-4 (16) and space-5 (24). The rest of the file is clean: padding, radius, surface and type all use tokens.

**Fix:** `border: 1px solid var(--tide-border-subtle)`; `gap: var(--tide-space-5)` to match the card’s own padding rhythm. Left as a line comment on the PR.

#### 2 · Checkout primary button is a custom purple High

**Where:** Checkout / Payment screen, `PayButton.tsx`, lines 18–31.

**Drift:** background `#6D28D9` with a hand-rolled hover darken instead of `--tide-action-primary`. It is the only non-system primary in the product, and its disabled state fails contrast at 2.6:1.

**Fix:** Tide `<Button variant="primary">`; delete the custom hover — the compliant disabled state comes with the component.

#### 3 · Rename modal re-implements Dialog High

**Where:** PR #4796 `feat/rename-saved-views`, `RenameModal.tsx` (whole file).

**Drift:** a fixed-position div with its own backdrop and Escape handler; no focus trap, no `aria-modal`, and the close button is a 24 px hit target against the 40 px pattern.

**Fix:** Tide `<Dialog>` with `DialogHeader` / `DialogFooter` — trap, dismiss and hit targets are built in. Roughly 90 fewer lines.

#### 4 · Billing panel spacing is off the scale Medium

**Where:** Billing panel, `PlanGrid.module.css`, lines 12 and 26. **Drift:** 20 px and 28 px margins; the scale is 4 / 8 / 16 / 24 / 32 and the neighboring rules use space-5, so both read as accidental. **Fix:** round 20 → `var(--tide-space-5)`, 28 → `var(--tide-space-6)`; visual diff attached to the PR comment.

#### Findings 5–9

| # | Drift | System-compliant fix |
| --- | --- | --- |
| 5 | Members list rows have no hover or `focus-visible` state (interaction pattern §4) | Row state from the Table recipe: `--tide-surface-hover` + standard focus ring |
| 6 | `FilterMenu.tsx` line 41: `box-shadow: 0 4px 24px rgba(0,0,0,.18)` | `var(--tide-shadow-2)` |
| 7 | Settings / Notifications body text set at 13 px | `var(--tide-type-body-sm)` (14 px) |
| 8 | Orders drawer opens with linear easing at 150 ms | `var(--tide-ease-out)` at 200 ms per the motion spec |
| 9 | Empty states import two Lucide icons alongside Tide’s set | Swap to the `tide-icons` equivalents; mapping listed in the issue |

### Already matches — skipped

Dashboard home, Saved views list, Onboarding (all three screens), Export flow, PR #4810 (token bump only), PR #4788 (copy only). Nothing annotated on these.

Every PR finding names its file and line and is also left as a review comment on the PR; screen findings name the route. Filed as DES-214 with one issue per high.
