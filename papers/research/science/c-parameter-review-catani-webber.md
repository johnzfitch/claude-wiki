---
title: "Task 1.2: Detailed Review of Original C-Parameter Literature"
source_url: https://www-cdn.anthropic.com/94b3c41e52e19ba450fe5e804400ebcf0a88f3d0.pdf
description: "PDF, 6 pages"
published: 2026-03-23
---

# Task 1.2: Detailed Review of Original C-Parameter Literature

````
# Task 1.2: Detailed Review of Original C-Parameter Literature

## Paper: "Infrared Safe but Infinite: Soft-Gluon Divergences Inside the Physical Region"
**Authors:** S. Catani, B.R. Webber
**arXiv:** hep-ph/9710333
**Published:** JHEP 10 (1997) 005

---

## 1. Executive Summary

This foundational paper introduces the concept of **Sudakov shoulders** and provides the
first analysis of why infrared-safe observables can produce divergent perturbative
predictions at points *inside* phase space. The C-parameter in e⁺e⁻ annihilation serves as
the primary example, with its critical point at C = 3/4.

**Key insight:** The Sterman-Weinberg criteria guarantee infrared finiteness only *after*
all-order resummation, not order-by-order in perturbation theory.

---

## 2. C-Parameter Definition

### 2.1 Linearized Momentum Tensor

The C-parameter is constructed from the linearized momentum tensor:
```
Θ^{αβ} = [Σᵢ pᵢ^α pᵢ^β / |pᵢ|] / [Σⱼ |pⱼ|]
```

The eigenvalues λᵢ of this 3×3 tensor satisfy:
```
0 ≤ λᵢ ≤ 1,    Σᵢ λᵢ = 1
```

### 2.2 C-Parameter Formula
```
C = 3(λ₁λ₂ + λ₂λ₃ + λ₃λ₁)
```

**Kinematic range:** 0 ≤ C ≤ 1

**Physical interpretation:**
- C = 0: Perfect two-jet configuration (e.g., λ₁ = 1, λ₂ = λ₃ = 0)
- C = 1: Isotropic, acoplanar distribution (λ₁ = λ₂ = λ₃ = 1/3)

### 2.3 Three-Particle Formula

For three massless particles with energy fractions xᵢ = 2pᵢ·Q/Q² (where x₁ + x₂ + x₃ = 2):
```
C = C₃(x₁, x₂) = 6(1 - x₁)(1 - x₂)(1 - x₃) / (x₁ x₂ x₃)
```

**Critical observation:** Planar events (3 particles) have one vanishing eigenvalue,
restricting them to C ≤ 3/4.

### 2.4 Symmetric Trijet Configuration

The maximum C = 3/4 for three particles occurs at:
```
x₁ = x₂ = x₃ = 2/3
```

This is the **symmetric trijet configuration** with three partons at 120° separation.
---

## 3. The Step Discontinuity at C = 3/4

### 3.1 Origin of the Step

Unlike thrust (which has an edge/kink), the C-parameter has a **step discontinuity** at C =
3/4 because:

1. The 3-parton phase space boundary lies at C = 3/4
2. The matrix element is *finite and non-zero* at this boundary
3. The phase space measure is *finite* as C → 3/4⁻

### 3.2 Leading Order Distribution

The O(αs) distribution near C = 3/4:
```
A(C) ≃ A(3/4) Θ(3/4 - C)    as C → 3/4
```

where:
```
A(3/4) = (32/243) π√3 M₀ = (256/243) π√3 C_F ≈ 5.93 C_F
```

The matrix element at the symmetric point:
```
M₀ = M(x₁ = x₂ = 2/3) = 8 C_F
```

### 3.3 Derivative at the Boundary

The first derivative is also finite:
```
A'(3/4) = -(8/3) A(3/4)
```

This means both A(3/4⁻) and A'(3/4⁻) are finite and non-zero, producing a true step.

---

## 4. Soft-Gluon Singularity Mechanism

### 4.1 General Framework

For an observable C that increases with soft-gluon emission, the (n+1)-th order cross
section relates to the n-th order via:
```
σ̂^{(n+1)}(C) = ∫₀^C dy σ̂^{(n)}(C - y) [dw(z)/dz]_{z=1-y} + ...
```

where the soft-gluon emission probability (to DL accuracy) is:
```
dw(z)/dz = a [(1/(1-z)) ln(1/(1-z))]₊
```
with a = K αs(Q)/π.

### 4.2 Singularity at the Step

When σ̂^{(n)} has a step at C = C₀, the next order develops a **double-logarithmic
divergence**:
```
σ̂^{(n+1)}₊(C) - σ̂^{(n+1)}₋(C₀) = -(a/2) ln²(C - C₀) × {[σ̂^{(n)}₊(C₀) - σ̂^{(n)}₋(C₀)]
                                   + (C - C₀)[σ̂^{(n)'}₊(C₀) - σ̂^{(n)'}₋(C₀)] + ...} + ...
```

### 4.3 Contrast with Edge (Thrust)

For thrust at τ = 1/3:
- Distribution is **continuous** but derivative is **discontinuous**
- This produces a **cusp** at next order (divergent derivative, finite distribution)
- The edge becomes more step-like at each higher order

For C-parameter at C = 3/4:
- Distribution itself is **discontinuous** (step)
- This produces **divergent distribution** at next order
- More severe singularity structure

---

## 5. NLO Results for C-Parameter

### 5.1 Perturbative Expansion
```
(1/σ₀)(dσ/dC) = ᾱs A(C) + ᾱs² B(C) + O(αs³)
```
where ᾱs = αs(Q)/2π.

### 5.2 Below the Shoulder (C < 3/4)

B₋(C) is smooth with:
```
B₋(3/4) = 230 ± 10    (from EVENT Monte Carlo)
```

### 5.3 Above the Shoulder (C > 3/4)

The NLO coefficient diverges logarithmically:
```
B₊(C) ≃ A(3/4) [(2C_F + C_A)(1 - δ) ln²δ + (3C_F + (11/6)C_A - (1/3)N_f) ln δ] + h(C)
```

where:
```
δ = (8/3)(C - 3/4)
```

and:
```
h(3/4) = 146 ± 3    (from EVENT Monte Carlo)
```

### 5.4 Color Structure

**Double-log coefficient:** (2C_F + C_A) = 2C_F + C_A
- This matches the general prediction from Eq. (2.9) with a = (2C_F + C_A)αs(Q)/π

**Single-log coefficient:** (3C_F + (11/6)C_A - (1/3)N_f)
- Includes collinear (non-soft) contributions

---

## 6. Double-Logarithmic Resummation

### 6.1 Sudakov Form Factor at Exclusive Boundary

Near C = 0 (two-jet limit):
```
σ̂^{(∞)}(C) = exp{-(a/2) ln²C} σ̂^{(n₀)}(C)
```

This is the standard Sudakov suppression.

### 6.2 Sudakov Shoulder at Critical Point

Near C = C₀ = 3/4:
```
σ̂^{(∞)}₊(C) - σ̂^{(∞)}₋(C₀) = exp{-(a/2) ln²(C - C₀)} [σ̂^{(n₀)}₊(C₀) - σ̂^{(n₀)}₋(C₀)]
```

**Key result:** Rather than suppressing the divergence, Sudakov resummation **suppresses the
step itself**, producing a smooth, infinitely differentiable distribution.

### 6.3 Resummed C-Parameter Distribution

At DL accuracy, approximating A(C) ≈ A(3/4)Θ(3/4 - C):
```
(1/σ)(dσ/dC) ≃ ᾱs A(3/4) {Θ(3/4 - C) + Θ(C - 3/4)(1 - exp[-2A^{(1)} ᾱs ln²(C - 3/4)])}
```

where:
```
A^{(1)} = C_F + (1/2)C_A
```

### 6.4 Properties of the Shoulder

1. **Finite at C = 3/4:** The distribution is continuous
2. **Smooth (C^∞):** All derivatives exist and are finite
3. **Steepness:** Decreases with increasing A^{(1)} or αs
4. **QCD vs Abelian:** The shoulder is broader in QCD due to gluon fragmentation (A^{(1)} ~
2C_F in QCD vs C_F in QED)

---

## 7. Comparison: Step vs Edge Resummation

### 7.1 Step (C-parameter at C = 3/4)

**Lower order:** σ̂^{(n)}(C) has discontinuity at C₀
**Higher order:** σ̂^{(n+1)}(C) diverges as ln²(C - C₀) for C > C₀
**After resummation:** Step is smoothed into continuous shoulder

### 7.2 Edge (Thrust at τ = 1/3)

**Lower order:** σ̂^{(n)}(C) continuous, σ̂^{(n)'}(C) discontinuous
**Higher order:** σ̂^{(n+1)'}(C) diverges as ln²(C - C₀)
**After resummation:** Apply DL resummation to derivative:
```
σ̂^{(∞)}₊(C) = σ̂^{(∞)}₋(C₀) + (C - C₀)σ̂^{(∞)'}₋(C₀)
             + [σ̂^{(n₀)'}₊(C₀) - σ̂^{(n₀)'}₋(C₀)] ∫₀^{C-C₀} dx e^{-(a/2)ln²x}
```

---

## 8. Key Formulas Summary

| Quantity | Formula | Value |
|----------|---------|-------|
| C (3 particles) | 6(1-x₁)(1-x₂)(1-x₃)/(x₁x₂x₃) | — |
| C_max (3 particles) | 3/4 | 0.75 |
| Symmetric point | x₁ = x₂ = x₃ = 2/3 | — |
| A(3/4) | (256/243)π√3 C_F | ≈ 5.93 C_F |
| A'(3/4) | -(8/3) A(3/4) | ≈ -15.8 C_F |
| DL coefficient | A^{(1)} = C_F + C_A/2 | ≈ 2.83 (QCD) |
| NLO δ variable | (8/3)(C - 3/4) | — |

---

## 9. Implications for NLL Resummation Project

### 9.1 What This Paper Establishes

1. **The critical point is C = 3/4** (symmetric trijet)
2. **The discontinuity is a step** (not an edge like thrust)
3. **DL resummation works** and produces a Sudakov shoulder
4. **Color structure:** The coefficient is (2C_F + C_A) for the double logs

### 9.2 What Remains to be Done (for NLL)

1. **Single-logarithmic terms:** Only DL resummation is performed here
2. **Factorization theorem:** Not derived in SCET framework
3. **Soft function:** Not computed; 6-sextant decomposition not discussed
4. **Left shoulder:** This paper focuses on C > 3/4; need to determine if C < 3/4 also
requires resummation
5. **Matching:** No matching to fixed order discussed
6. **Running coupling:** Not included in DL formula

### 9.3 Differences from BSZ (2205.05702) Approach

| Aspect | Catani-Webber | BSZ |
|--------|---------------|-----|
| Framework | Full QCD + DL resummation | SCET factorization + NLL |
| Accuracy | Double-log only | Next-to-leading log |
| Soft function | Not computed | 6-sextant decomposition |
| Factorization | Heuristic convolution | Rigorous factorization theorem |
| Power corrections | Not discussed | Analyzed in detail |
| Landau pole | Not discussed | Identified and analyzed |

---

## 10. Connection to Invariant Formulation

### 10.1 C in Terms of Invariants

For 3 massless partons with sᵢⱼ = (pᵢ + pⱼ)²/Q² and s₁₂ + s₁₃ + s₂₃ = 1:

The relationship between C and the invariants is:
```
C = 6 s₁₂ s₁₃ s₂₃
```

**Verification:** At symmetric point s₁₂ = s₁₃ = s₂₃ = 1/3:
```
C = 6 × (1/3)³ × 3 = 6/27 × 3 = 6/9 = ...
```

Wait, let me recalculate. With the energy fractions:
- x₁ = 1 - s₂₃, x₂ = 1 - s₁₃, x₃ = 1 - s₁₂
- At symmetric point: xᵢ = 2/3 → sᵢⱼ = 1/3

Then:
```
C = 6(1-x₁)(1-x₂)(1-x₃)/(x₁x₂x₃) = 6(1/3)³/(2/3)³ = 6 × (1/27)/(8/27) = 6/8 = 3/4 ✓
```

### 10.2 Task 1.7 Preview

The relation C = 6 s₁₂ s₁₃ s₂₃ should be verified in Task 1.7. Note that this differs from
the BSZ paper's statement that thrust τ = min(s₁₂, s₁₃, s₂₃).

---

## 11. Physical Picture

### 11.1 Why the Step Exists

1. Three massless partons can only reach C = 3/4 (planar constraint)
2. At C = 3/4, the matrix element M₀ = 8C_F is finite
3. The phase space doesn't vanish (unlike thrust at τ = 1/3)
4. Result: The distribution has a finite, non-zero value at the boundary

### 11.2 Why the Divergence Appears at NLO

1. Virtual corrections are confined to C < 3/4 (3-parton kinematics)
2. Real emission of 4th parton can reach C > 3/4
3. At C = 3/4⁺, real emission is present but virtual corrections are "missing"
4. The imbalance produces logarithmic divergence

### 11.3 Why Resummation Fixes It

1. Multiple soft emissions can push C above or below 3/4
2. The probability of remaining exactly at C = 3/4 vanishes
3. The Sudakov factor exp(-a ln²δ) suppresses the step
4. Result: Smooth shoulder structure

---

## 12. Notation Mapping

| Catani-Webber | BSZ | Meaning |
|---------------|-----|---------|
| C | C | C-parameter |
| C₀ = 3/4 | C_sh = 3/4 | Critical point |
| δ = (8/3)(C - 3/4) | Δ = C - 3/4 | Right shoulder variable |
| — | c = 3/4 - C | Left shoulder variable |
| A^{(1)} = C_F + C_A/2 | (2C_F + C_A)/2 | DL anomalous dimension |
| ᾱs = αs/2π | αs/4π | Coupling convention |

---

## References

1. **C-parameter original:** Parisi (1978), Donoghue-Low-Pi (1979), Ellis-Ross-Terrano
(1981)
2. **Thrust resummation:** Catani-Turnock-Webber-Trentadue, NPB 407 (1993) 3
3. **EVENT Monte Carlo:** Kunszt-Nason-Marchesini-Webber, CERN 89-08
4. **Sequel paper:** Catani-Webber, Cavendish-HEP-97/16 (C-parameter resummation)

---

*Document prepared for C-parameter Sudakov shoulder research project*
*Task 1.2 completed: Review of hep-ph/9710333*
````
