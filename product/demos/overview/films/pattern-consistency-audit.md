---
title: "Pattern audit: the result"
source_url: https://assets.claude.ai/brand/artifacts/product/overview/overview-films__pattern-consistency-audit__0.html
description: "Demo shown on “Claude”"
updated: 2026-12-28
---

# Pattern audit: the result

## Inline filter audit

Before the search-results inline-filter proposal · Saved to Design-system / Audits · 28 Aug 2026  
Sources: component-inventory.md, Orchard / Product UI in Figma, `orchard/web@main`, filter-usage-90d.csv (1 Jun–29 Aug 2026)

Five surfaces filter inline today, on four patterns owned by four teams; only Saved items' `FilterChip / Group` is multi-select, in the library, and measured. Recommendation and migrations: page 3.

### Side by side

| Surface | Pattern, component and code | Owner | Used |
| --- | --- | --- | --- |
| Saved items | `FilterChip / Group`<br>`packages/ui/FilterChipGroup` | Personalisation | 31% |
| Browse | `FacetPanel`<br>`packages/ui/FacetPanel` | Discovery | 22% |
| Orders | `SegmentedControl`<br>`packages/ui/SegmentedControl` | Orders | 44% |
| Reports | `DropdownFilterBar` (deprecated)<br>`apps/reports/FilterBar` | Analytics | 9% |
| Supplier directory | Hand-built, not in `@orchard/ui`<br>`apps/suppliers/chips.css` | Supply | 12% |

Used = sessions touching the control on that surface, last 90 days. Owners to loop in first: Personalisation (Camilla Lee), Discovery (Marcus Nguyen).

### Screenshots and links

Screenshot — chips: In stock × · Under £50 × · Supplier: 3 ×

Saved items · Figma › Product UI › FilterChipGroup  
Screenshot — facet panel: Category, counts, clear-all  
Browse · Figma › Product UI › FacetPanel  
Screenshot — segmented: All 218 · Fulfilled · Cancelled  
Orders · Figma › Product UI › SegmentedControl  
Screenshot — two dropdowns, apply button  
Reports · no Figma node — deprecated Q1, code only  
Screenshot — chips: In stock × · Approved × · Region: UK ×

Supplier directory · hand-built — visually ≈90% of FilterChip

Screenshot — search results today: no inline filters  
Search results · the surface your proposal targets

#### How they performed

Chips on Saved items are touched in 31% of sessions — second only to Orders' segmented control at 44%, which switches a single status and is not a filter. Sessions that touch the chips go on to save an item at 1.8× the surface baseline (filter-usage-90d.csv). Reports' deprecated bar sits at 9% and falling; the Supplier directory's hand-built chips do 12% with no instrumentation beyond pageviews.

### Recommendation

Reuse `FilterChip / Group` for search results. It is the only one of the five that is multi-select, which search facets need; it already ships in `@orchard/ui` v5.2 and in Figma with selected, count and clear states; and 31% of Saved-items sessions use it, second only to Orders' segmented control, which switches a single status and is not a filter. Extend it with one thing: a "More filters" chip that opens `FacetPanel`'s facet list as a sheet past five facets. Talk to Personalisation (component owner) and Discovery (facet schema).

### If we reuse it, who else should move

Supplier directory's hand-built chips and Reports' deprecated `DropdownFilterBar` both move to `FilterChip / Group`: one inline-filter pattern on four surfaces, `FacetPanel` kept for Browse. Not a fit: `SegmentedControl`, single choice among statuses.

#### Next steps

- 30 minutes with Camilla Lee before the proposal review — the "More filters" chip touches her API.
- File the two migration tickets: Supplier directory (ORCH-2311) and Reports (ORCH-2312).
- Add search facets to filter-usage instrumentation before launch.
