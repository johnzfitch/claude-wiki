---
title: "Bracket trade study"
source_url: https://assets.claude.ai/brand/artifacts/solutions/manufacturing/5-trade-study_presentation.html
description: "Demo shown on “Manufacturing”"
updated: 2026-12-28
---

# Bracket trade study

Bracket wall thickness trade study · PN-4471-B

## The 5 mm wall leads by 4.12 points

Recommendation for design review, not an approved engineering decision.  
CAD, cost, CAM and FEA sources not yet checked.

Option C · 5 mm  
93.96  
Option B · 4 mm  
89.84  
Option A · 3 mm  
Disqualified

---

Comparison

### Two options clear the 1.5 safety factor

OPTION C · LEADS, 93.96  
5 mm wall  
Safety factor **2.4**  
Unit cost **$34.25**  
Mass **480 g**  
Deflection **0.18 mm**  
Machining **11 min**

Costs $2.85 (9.1%) more per part than the 4 mm standard and weighs 85 g more.

OPTION B · SECOND, 89.84  
4 mm wall  
Safety factor **1.9**  
Unit cost **$31.40**  
Mass **395 g**  
Deflection **0.26 mm**  
Machining **12 min**

Current ERP standard. Cheapest and lightest compliant option.

OPTION A · DISQUALIFIED  
3 mm wall  
Safety factor **1.3 < 1.5 min**  
Unit cost **$29.10**  
Mass **310 g**  
Deflection **0.42 mm**  
Machining **14 min**

Excluded from scoring entirely, not scored low.

---

Scored matrix

### C gains 10.2 points where B gains 6.0

| Option | Mass20% · lower | Unit cost30% · lower | Safety factor30% · higher | Machining10% · lower | Deflection10% · lower | Total |
| --- | --- | --- | --- | --- | --- | --- |
| **Option C** 5 mm wall | 480 gnorm 0.823 → 16.46 pts | $34.25norm 0.917 → 27.50 pts | 2.4norm 1.000 → 30.00 pts | 11 minnorm 1.000 → 10.00 pts | 0.18 mmnorm 1.000 → 10.00 pts | **93.96** |
| **Option B** 4 mm wall | 395 gnorm 1.000 → 20.00 pts | $31.40norm 1.000 → 30.00 pts | 1.9norm 0.792 → 23.75 pts | 12 minnorm 0.917 → 9.17 pts | 0.26 mmnorm 0.692 → 6.92 pts | **89.84** |

Ratio normalization against the best eligible option. Shaded cells are the best value for that criterion. Option A is removed before normalizing, so its out-of-spec values cannot set the scale.

---

Sensitivity

### Only safety factor weight plausibly flips it

Decision rests on**Safety factor weight**Below 12.7% (stated 30%), B wins.

Random weights, ±10 pts each**95**%Share of 20,000 draws where C wins.

Wider random spread**86**%C wins share, Dirichlet draws, concentration 20. At concentration 50: 96%.

**Mass** · stated 20%

Winner flips at 35.1%.

**Unit cost** · stated 30%

Winner flips at 53.2%.

**Safety factor** · stated 30%

Winner flips at 12.7%.

**Machining time** · stated 10%

No flip anywhere from 0% to 100%.

**Deflection** · stated 10%

No flip anywhere from 0% to 100%.

---

Before release

### Four inputs sit inside the ±20% line

- Short bars mean the result depends on that number being right.
- All five source labels are **not verified**: the values were taken as given.
- Cost and CAM figures are supplied estimates with no stated formula.
- Next: check the cost and safety factor sources, then bring C to design review.
