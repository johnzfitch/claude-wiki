---
title: "on-brand-skill-spec"
source_url: https://assets.claude.ai/brand/artifacts/product/overview/overview-films__brand-guidelines-skill__0.html
description: "Demo shown on “Claude”"
updated: 2026-12-28
---

# on-brand-skill-spec

## `/on-brand` — shared skill

Saved to Brand / System-Source / on-brand · built from the brand docs in this folder · v1.0, 1 September 2026

### What it does

Enforces Marlow's color tokens, typography, spacing and voice rules on anything it generates, and refuses off-brand patterns with a short reason and the closest compliant option.

### Sources of truth, in order

tokens.json v3.2 (20 Apr 2026) → Figma "Marlow / Brand 2026" variables → brand-guidelines-2026.pdf → voice-and-tone.docx. Where the PDF and the tokens disagree, the tokens win (confirmed by Brand design, 28 Aug 2026).

### Color — 11 tokens, nothing else

| Token | Hex | Use |
| --- | --- | --- |
| `ember-600` | #D94A27 | Primary action; one per view |
| `ink-900` | #1A1714 | Text |
| `linen-50` | #FAF6EF | Page |
| `clay-200` | #E8DCCF | Surfaces |
| `moss-500` | #4A7A48 | Success states only |
| `sun-300` | #F2C14E | Highlight; never text |
| `stone-100` – `stone-500` | 5 neutrals | Borders, dividers, muted text |

Name the token in output, never a raw hex. Text and background pairs meet 4.5:1 (guidelines p. 18).

### Type

Fraunces for H1–H2 only; Inter for everything else. Scale 40/44 · 28/34 · 20/28 · 16/24 body · 13/18 caption. Sentence case for headlines and buttons. Two weights per view at most.

### Spacing and radius

4-px grid: 4 8 12 16 24 32 48 64. Radius 6 on controls, 12 on cards, 0 on imagery. Round off-grid requests to the nearest step and say so.

### Voice

Warm, plain, second person (voice-and-tone.docx §1–4). Say the specific thing — thread count, delivery day — not the adjective. No exclamation marks in UI or ads. Never: luxury, elevate, seamless, curated, must-have, "don't miss out". Prices "£50", dates "Sunday 3 May".

### Refuse, with a reason

If a request breaks a rule above, do not produce that part. Say which rule and where it is written (file, page or section), then give the closest on-brand version. One sentence per refusal.

### Exceptions

Marlow Trade (B2B) uses `slate-700` for primary actions; all else applies. Seasonal palettes need a token added to tokens.json first — flag it, do not improvise one.

### Worked example

An off-brand request comes back corrected, with the rule named:

Request "Banner for the spring sale — make it pop. Bright red background, LUXURY SALE in caps, and add 'Don't miss out!!'"

/on-brand

Three rules apply, so here is the corrected banner instead:

1\. Bright red is not a token — the nearest is `ember-600` #D94A27, used once as the primary action (tokens.json v3.2).  
2\. All-caps headlines break sentence case (Type, guidelines p. 21).  
3\. "Luxury" and "don't miss out" are on the never list, and exclamation marks are excluded from ads (voice-and-tone.docx §3).

On `linen-50`, headline in Fraunces 28/34: "Spring sale — 20% off until Sunday 3 May." One `ember-600` button: "Shop the sale".

### Keeping it current

The skill re-reads tokens.json on every run, so a token change lands without editing this spec. When Brand design ships a new token version, bump the version line on page 1; nothing else needs to move.

Questions and change requests: #brand-system. The skill is shared workspace-wide; anyone can invoke it with `/on-brand`.
