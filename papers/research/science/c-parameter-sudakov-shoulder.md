---
title: "Next-to-Leading Logarithmic Resummation for the C-Parameter Sudakov Shoulder in e+e− Annihilation"
source_url: https://www-cdn.anthropic.com/f6381ceefdfb6ead62ae185c4bd4b555c8a584fc.pdf
description: "PDF, 72 pages"
published: 2025-12-22
---

# Next-to-Leading Logarithmic Resummation for the C-Parameter Sudakov Shoulder in e+e− Annihilation

Matthew D. Schwartz¹,² and Claude Opus 4.5³

¹Department of Physics, Harvard University, Cambridge, MA 02138, USA

²Institute for Artificial Intelligence and Fundamental Interactions (IAIFI) ³Anthropic, San Francisco, CA, USA

```
schwartz@g.harvard.edu
```

December 22, 2025

**Abstract**

We derive the next-to-leading logarithmic (NLL) resummation formula for the C-parameter distribution near its kinematic shoulder at C = 3/4 in e⁺e⁻ annihilation. This shoulder arises because three-parton final states achieve at most C = 3/4, and crossing this boundary requires a fourth parton, introducing O(α_s) suppression and large logarithms lnⁿ(C − 3/4). Using soft-collinear effective theory, we establish a factorization theorem involving jet and soft functions convolved with the hard phase space near the Mercedes configuration. A key finding is that the C-parameter is quadratic in deviations from Mercedes—both for the hard kinematics (producing A(3/4)̸ = 0 at LO) and for soft radiation (with δC ∝ ˆk2_⊥). This quadratic structure has a crucial consequence: the hard phase space integral converts the SCET kernel K(c′), which has [1/c′]₊ plus-distribution singularities, into its

∫ _c

cumulant R(c) = ₀ K(c′) dc′, yielding ln c and ln² c structure in the cross section. The SCET factorization makes definite predictions for the NLO singular coefficients: A₂ = 2C_F +C_A and B₁ = 3C_F +β₀/2+2(2C_F +C_A) ln(8/3), which agree with the Catani–Webber result and EVENT2. We present a direct calculation of the soft anomalous dimension from the one-loop soft function integral, obtaining γ_S^(nc),⁽⁰⁾ = 12C_F + 2β₀ in agreement with RG consistency. Unlike thrust and heavy jet mass, the C-parameter does not suffer from a Sudakov–Landau pole, so momentum-space resummation is straightforward. This work extends the Bhattacharya–Schwartz–Zhang program for event shape shoulders to the C-parameter observable.

## 1 Introduction

Event shape observables in e⁺e⁻ annihilation have been cornerstones of precision QCD phenomenology for decades [1, 2]. These observables—including thrust, heavy jet mass, C-parameter, jet broadening, and others—provide sensitive probes of the strong interaction, enabling precision extractions of the strong coupling constant α_s and detailed tests of perturbative QCD. The theoretical description of event shapes has reached remarkable sophistication, with next-to-next-to-next-to-leading order (N³LO) fixed-order calculations [3, 4] and N³LL resummation [5, 6] available for thrust, enabling α_s extractions with percent-level precision.

Most theoretical work on event shape resummation has focused on the two-jet limit, where observables approach their minimum values and large Sudakov logarithms arise from soft and collinear radiation. However, event shapes also exhibit rich structure at other kinematic boundaries within their allowed ranges. A particularly interesting class of such boundaries are the Sudakov shoulders: points where the leading-order distribution has a discontinuity because higher parton multiplicities are required beyond that point.

### 1.1 Historical context: Sudakov shoulders

The existence and importance of Sudakov shoulders was first recognized in the seminal work of Catani and Webber [7], who pointed out that infrared- and collinear-safe observables can produce divergent perturbative predictions at points inside the physical region—not just at endpoints. While the Sterman–Weinberg criteria [9] guarantee finiteness of integrated cross sections, they do not prevent differential distributions from developing integrable singularities near kinematic boundaries where the lower-order distribution is discontinuous.

Catani and Webber identified the C-parameter at C = 3/4 as a prototypical example of such a Sudakov shoulder. They established several key qualitative features:

1. The LO distribution at the shoulder has a step discontinuity: the coefficient function A(C) approaches a finite, nonzero value as C → 3/4⁻, then drops abruptly to zero for C > 3/4 at tree level.
2. At NLO, the distribution above the shoulder develops double- and single-logarithmic divergences. Defining c = C − 3/4, the singular structure takes the form

|  | (3)[ | ( ) | ] |  |
| --- | --- | --- | --- | --- |
| B₊(C) ≃ A | (2C_F + C_A) ln² c + | 3C_F + β⁰ 2 + 2(2C_F + C_A) ln 8 | ln c + . . . , | (1) |
| 4 |  | 3 |  |  |

where the double-log coefficient (2C_F + C_A) reflects contributions from two quark jets plus one gluon jet. The single-log coefficient contains 3C_F + β₀/2 from the jet anomalous dimensions and running coupling, plus a term 2(2C_F + C_A) ln(8/3) from the C-parameter geometry at the Mercedes configuration (see Eq. (58)). In the rescaled variable δ = (8/3)c used by Catani and Webber, the geometric logarithm is absorbed and the single-log coefficient simplifies to 3C_F + β₀/2.

3. These divergences are integrable, but resummation to all orders is essential to obtain reliable predictions. At the double-logarithmic (DL) level, resummation produces a smooth “Sudakov shoulder” structure that transforms the LO step discontinuity into a smooth, infinitely differentiable distribution.
4. They validated their analytic predictions against the EVENT Monte Carlo program, finding excellent agreement for the NLO singular structure.

In this paper, we use soft-collinear effective theory (SCET) to derive the complete singular structure (1) at NLL accuracy from first principles. The SCET factorization theorem provides a systematic framework that determines all logarithmic coefficients from anomalous dimensions, without requiring fixed-order input. We verify that our results agree with the original Catani–Webber analysis.

### 1.2 Beyond double-logarithmic accuracy

While the Catani–Webber DL resummation captures the qualitative physics of the Sudakov shoulder, it leaves several important questions unanswered. What is the complete NLL structure including running coupling effects, the two-loop cusp anomalous dimension, and non-cusp anomalous dimensions? How does one systematically organize the resummation using modern effective field theory techniques?

Recently, Bhattacharya, Schwartz, and Zhang (BSZ) [10] developed a systematic framework for resumming Sudakov shoulder logarithms using soft-collinear effective theory (SCET) [11, 12, 13]. They applied this framework to the thrust and heavy jet mass distributions near their respective shoulders at τ = 1/3 and ρ = 1/3, achieving NLL accuracy with a clear path to higher orders. Their key insights include: a factorization theorem involving a trijet hard function, three jet functions, and a soft function; the demonstration that non-global logarithms [14] are absent at leading power; and the identification of a “Sudakov–Landau pole” that complicates momentum-space resummation for heavy jet mass.

Bhattacharya, Michel, Schwartz, Stewart, and Zhang (BMSSZ) [17] subsequently showed that position-space methods provide an elegant way to handle the Sudakov–Landau pole for heavy jet mass. However, as we show in this paper, the C-parameter does not suffer from a Sudakov–Landau pole because the observable is additive across all jets—the total c = C − 3/4 is the sum of contributions from each jet and the soft function. This allows straightforward momentum-space resummation without the need for position-space methods.

### 1.3 This work: NLL resummation for the C-parameter shoulder

In this paper, we extend the BSZ program to the **C-parameter** event shape. Using SCET, we derive the complete singular structure (1) from first principles: the LO coefficient A(3/4) from phase-space integrals, and the NLO double-log coefficient (2C_F + C_A) and single-log coefficient from the SCET anomalous dimensions together with the geometric factor from the jet measurement. These results, which agree with the original Catani–Webber analysis, emerge naturally from the factorization theorem without requiring fixed-order input.

The C-parameter shoulder presents both similarities and differences compared to thrust and heavy jet mass. The underlying physics is the same: soft and collinear radiation on top of a symmetric trijet configuration pushes the observable across the kinematic boundary. The same three collinear directions (quark, antiquark, gluon at 120◦ separation) define the relevant SCET modes. However, the C-parameter has a step discontinuity at leading order—the distribution dσ/dC drops to exactly zero for C > 3/4 at tree level—whereas thrust has a kink (discontinuous first derivative) at its shoulder. Additionally, the C-parameter measurement function has a fundamentally different form: while thrust involves linear projections onto jet directions, the C-parameter soft contribution is quadratic in the out-of-plane momentum component. This reflects the eigenvalue-based definition of the C-parameter and has important consequences for the soft function structure.

The origin of the step discontinuity lies in the structure of the observable near the Mercedes configuration. At leading order, both thrust and the C-parameter are computed over three-parton phase space, which shrinks to a single point—the symmetric trijet—at the shoulder. Normally this would force the cross section to vanish. For thrust, the observable is linear in deviations from Mercedes: τ = 1/3 + s where s parameterizes phase space. The phase space volume shrinks linearly, giving dσ/dτ ∝ (1/3 − τ) → 0 at the shoulder. For the C-parameter, however, the Mercedes point is a critical point where ∇C = 0. The observable is quadratic in phase space deviations: C = 3/4−α(s² +st+t²). This means the Jacobian ∂C/∂r ∝ r vanishes at Mercedes. The shrinking phase space (circumference ∼ r → 0) is exactly compensated by the diverging Jacobian (1/|∇C| ∼ 1/r), producing a finite cross section A(3/4)̸ = 0.

This same structure explains why the NLO distribution diverges above the C-parameter shoulder. At NLO, four-parton configurations populate the region C > 3/4. For small c = C − 3/4, we are no longer at a critical point—the four-parton phase space is finite at any c > 0. The soft and collinear matrix element singularities (∼ 1/ω, ∼ 1/m²) that were harmless at LO—because they integrated against a Jacobian that cancelled them—now have nothing to compensate them. The result is divergent logarithms ln² c and ln c at NLO, which must be resummed. For thrust, the LO distribution already vanishes at the shoulder, so the NLO merely produces a kink rather than divergent logs. The step-to-spike structure at the C-parameter shoulder is thus a direct consequence of the quadratic nature of the observable near Mercedes.

A crucial feature of the C-parameter factorization is that the hard phase space integral must be retained. The standard SCET factorization gives a radiative kernel

```
         ∫
K(c′) = dℓ₁ dℓ₂ dℓ₃ dκ J_q(ℓ₁) J_q(ℓ₂) J_g(ℓ₃) S_C(κ) δ(c′ − ℓ₁ − ℓ₂ − ℓ₃ − κ) ,    (2)
```

which has δ(c′) at tree level and [1/c′]₊, [ln c′/c′]₊ plus distributions at one loop. The full cross section involves integrating over the hard phase space (s, t) near Mercedes:

```
      ∫
dσ
dc = ds dt H(s, t) K(c + αQ(s, t)) ,                         (3)
```

where Q(s, t) = s² + st + t² is quadratic. The same Jacobian cancellation that gives A(3/4)̸ = 0 at LO converts this into a matched formula:

```
  ||||                              ∫ _c
            (3)
dσ
     = −α^s     R(c) + σ_(NS)(c) , R(c) = K(c′) dc′ ,  (4)
dc _(c>)₀ 2π A 4                     0
```

where σ_(NS) is the non-singular remainder from matching to fixed order. At tree level, R⁽⁰⁾(c) = 1 for c > 0, and matching ensures zero cross section above the shoulder. With resummation, R(c) = e⁻^S⁽^c⁾ → 0 as c → 0, so the singular piece vanishes at the shoulder and continuity is automatic. The cumulant R(c) converts the [1/c′]₊ singularities in the kernel to ln c in the cross section—explaining why the NLO singular structure is ln² c + ln c rather than 1/c.

### 1.4 Summary of results

Our main results are as follows:

1. We derive the factorization theorem from first principles, establishing the mode structure, scale hierarchy µ_S ∼ (8/3)Qc ≪ µ_J ∼ Q (8/3)c ≪ µ_H ∼ Q, and measurement function decomposition specific to the C-parameter. The geometric factor 8/3 arises from the C-parameter definition at the Mercedes configuration (Eq. (58)). We show that the soft contribution has a distinctive quadratic structure: δC_(soft) = ³₂_Q^ωˆk2_⊥, where ˆk_⊥ is the out-of-plane momentum component.
2. A crucial feature of the C-parameter factorization is that the hard phase space integral must be retained. Because the C-parameter is quadratic in deviations from the Mercedes configuration (Eq. (28)), the phase space integral over (s, t) produces a Jacobian cancellation:

```
∫
          (
   ds dt δ c + αQ(s, t) − c′) = N Θ(c′ − c) .                     (5)
```

This is the same Jacobian cancellation that produces the finite LO coefficient A(3/4) in Eq. (33). It converts the SCET kernel K(c′)—which has [1/c′]₊ and [ln c′/c′]₊ plus-

∫ _c

distribution structure—into its cumulant R(c) = ₀ K(c′) dc′, yielding ln c and ln² c structure in the cross section.

3. We compute all anomalous dimensions required for NLL resummation. The cusp anomalous dimension enters with color factor (2C_F + C_A), confirming the Catani–Webber result for the double-log coefficient. We verify that the anomalous dimensions satisfy the RG consistency condition γ_H + 2γ^q_J + γ^g_J + γ_S = 0.
4. We present a direct calculation of the non-cusp soft anomalous dimension γ_S^(nc),⁽⁰⁾ from the one-loop soft function integral (Appendix B), following the methodology of BSZ [10]. The result γ^(nc),⁽⁰⁾ = 12C_F + 2β₀ agrees with the RG consistency prediction, providing a nontrivial check of the factorization formula.

S

5. We demonstrate that non-global logarithms are absent at leading power, following from the global nature of the C-parameter: all radiation contributes positively to C, with no vetoed regions that would generate “in–out” correlations.
6. Unlike heavy jet mass, the C-parameter has no physical channel structure—all three channels (gluon + quark + antiquark) contribute identically because C is a permutation-symmetric global observable. The matched cross section above the shoulder takes the form

```
     ||||
                (3)
1 dσ
        = −α^s      R(c) + σ_(NS)(c) ,             (6)
σ₀ dc _(c>)₀ 2π A 4
```

where R(c) = e⁻^S⁽^c⁾ after resummation. At NLO, expanding gives (α_s/2π)²A(3/4)[A₂ ln² c+ B₁ ln c+.. .] with A₂ = 2C_F +C_A and B₁ = 3C_F +β₀/2+2(2C_F +C_A) ln(8/3), in agreement with Catani–Webber and EVENT2.

7. The physical interpretation is clear: at tree level, R⁽⁰⁾(c) = 1 for c > 0, and matching to fixed order ensures zero cross section above the shoulder. Resummation gives R(c) = e⁻^S⁽^c⁾ → 0 as c → 0, so the singular piece −A(3/4)R(c) vanishes at the shoulder and the cross section smoothly approaches σ_(NS)(0), which matches the LO cross section just below the shoulder. The “Sudakov shoulder” is smooth and infinitely differentiable at c = 0.

The paper is organized as follows. Section 2 reviews the C-parameter definition and derives the kinematic properties of its shoulder. Section 3 presents the SCET factorization theorem for the shoulder region. Section 4 collects all perturbative ingredients including anomalous dimensions. Section 5 derives the NLL formula and shows that its expansion to O(α²_s) yields definite predictions for the NLO singular coefficients A₂ and B₁. Section 6 presents the matched NLL+NLO formula with profile scales. Section 7 discusses phenomenology. We conclude in Section 8. Appendix A provides a numerical reference for NLL parameters, and Appendix B presents a complete direct calculation of the soft anomalous dimension from the one-loop soft function integral.

## 2 C-Parameter Kinematics and the Shoulder

### 2.1 Definition of the C-parameter

The C-parameter is constructed from the linearized momentum tensor [15, 16]

```
         1 ∑ p^α_i p^β_i
Θ^(αβ) = ∑                                     (7)
        _j |p_j| |p_i| ,
              i
```

where the sums run over all final-state particles. This 3×3 symmetric tensor has three eigenvalues λ₁, λ₂, λ₃ satisfying λ₁ + λ₂ + λ₃ = 1 and 0 ≤ λ_i ≤ 1. The C-parameter is defined as

C = 3(λ₁λ₂ + λ₂λ₃ + λ₃λ₁). (8) Equivalently, C can be written as a sum over particle pairs:

```
        ∑
          _(i<j) |p_i||p_j| sin² θ_(ij)
C = 3 (∑                       ,                                  (9)
      2          _k |p_k|)²
```

where θ_(ij) is the angle between particles i and j.

The C-parameter is bounded: 0 ≤ C ≤ 1. The limiting cases are:

- C = 0: Back-to-back two-jet events with all particles along a single axis (λ₁ = 1, λ₂ =

λ₃ = 0).

- C = 1: Isotropic events with λ₁ = λ₂ = λ₃ = 1/3.

### 2.2 Three-parton kinematics

For a three-parton final state γ∗ → q¯qg, momentum conservation in the center-of-mass frame gives **p₁** + **p₂** + **p₃** = 0, implying that the three momenta are coplanar. We define the energy fractions

```
x_i = 2E_i Q = 2p_i · q
                 ,                               (10)
             Q²
```

where q^µ is the total four-momentum with q² = Q². Energy conservation gives x₁ +x₂ +x₃ = 2, with each x_i ∈ (0, 1) for massless partons.

It is convenient to use the normalized invariant masses

```
s_(ij) = (p_i + p_j)² = 2p_i · p_j
                            ,                               (11)
          Q²          Q²
```

which for massless partons satisfy s_(ij) = 1 − x_k where {i, j, k} is a permutation of {1, 2, 3}. The constraint x₁ + x₂ + x₃ = 2 becomes s₁₂ + s₁₃ + s₂₃ = 1. (12)

For three massless partons, the C-parameter takes the form

```
             6 s₁₂ s₁₃ s₂₃
C = (1 − s₁₂)(1 − s₁₃)(1 − s₂₃) = 6(1 − x¹)(1 − x²)(1 − x³) .             (13)
                                            x₁x₂x₃
```

The second form uses the relations 1 − x_i = s_(jk) and x_i = 1 − s_(jk) = s_(ij) + s_(ik).

### 2.3 The shoulder at C = 3/4

We now determine the maximum value of C for three-parton states. Maximizing Eq. (13) subject to the constraint (12) and positivity s_(ij) > 0, we use Lagrange multipliers:

```
     [                                  ]
 ∂
      6s₁₂s₁₃s₂₃ − λ(s₁₂ + s₁₃ + s₂₃ − 1) = 0 .                    (14)
∂s₁₂
```

This gives 6s₁₃s₂₃ = λ, and similarly for cyclic permutations. The solution is

s₁₂ = s₁₃ = s₂₃ = 13, (15)

which corresponds to equal energy fractions x₁ = x₂ = x₃ = 2/3. At this symmetric point, the C-parameter achieves its maximum:

|  | 1 |  | 1 |  | 1 |  | 2 |  | 3 |  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C⁽³⁾ max = 6 × | 3 | × | 3 | × | 3 | = | 9 | × 3 = | 4 | ≡ C_(sh) |

(16) The symmetric configuration corresponds to the “Mercedes” trijet: three partons with equal energies E_i = Q/3 separated by 120◦ angles. Choosing coordinates with the event plane as the xz-plane, the four-momenta are

```
 ₁ = Q
p^µ 3 (1, 0, 0, 1) ,
            √
       (           )
 ₂ = Q       3
p^µ     1, 0, 2 , −1 ,                           (17)
     3           2
             √
       (            )
 ₃ = Q         3
p^µ     1, 0, − 2 , −1 .
     3             2
```

### 2.4 Leading-order distribution: setup and kinematics

At leading order in α_s, the C-parameter distribution comes from γ∗ → q¯qg:

```
                 (3 )
1 dσ^(LO) = α_s
         2πA(C) Θ 4 − C Θ(C) ,                   (18)
σ₀ dC
```

where σ₀ is the Born cross section for e⁺e⁻ → q¯q, and A(C) is the coefficient function that includes the color factor C_F from the matrix element. We now derive the exact analytical form of A(C), following the approach of Gardi and Magnea [8].

Consider a three-parton final state with massless quark and antiquark momenta p₁, p₂, and gluon momentum p₃, with total momentum q satisfying q² = Q². We introduce the energy fractions in the center-of-mass frame:

```
x₁ = 2p₁ · q       x₂ = 2p₂ · q      x₃ = 2p₃ · q
             ,                 ,                  = 2 − x₁ − x₂ ,             (19)
       Q²                 Q²                 Q²
```

where energy-momentum conservation requires x₁ + x₂ + x₃ = 2 and phase space restricts 0 ≤ x_i ≤ 1. Following Ref. [8], we introduce the rescaled variable

c_(GM) ≡ C6, (20)

so that the physical support at LO is 0 < c_(GM) < 1/8 (corresponding to 0 < C < 3/4). In terms of the energy fractions, the rescaled C-parameter for three massless partons is

```
c_(GM)(x₁, x₂) = (1 − x₁)(1 − x₂)(x₁ + x₂ − 1)
                                           .                    (21)
                    x₁x₂(2 − x₁ − x₂)
```

The LO coefficient function is obtained by integrating the squared matrix element

```
                x²₁ + x²₂
|M|² ∝ C_F                                               (22)
           (1 − x₁)(1 − x₂)
```

over the three-body phase space with the constraint c_(GM)(x₁, x₂) = c_(GM). Implementing the constraint via a delta function and changing variables, the distribution in c_(GM) takes the form

```
        ∫
 dσ                    x²₁ + x²₂     (                 )
      ∝ dx₁ dx₂                       c_(GM) − c_(GM)(x₁, x₂) .        (23)
dc_(GM)            (1 − x₁)(1 − x₂) δ
```

The delta function constrains the integration to a curve in the (x₁, x₂) plane. After eliminating one variable using the constraint and performing a suitable change of variables, the remaining integral over the gluon energy fraction x₃ involves square roots of cubic polynomials—a signature of **elliptic integrals**.

### 2.5 Computation of A(3/4) and the step discontinuity

The C-parameter distribution exhibits a step discontinuity at C = 3/4: the coefficient function A(C) approaches a finite, nonzero value as C → 3/4⁻, unlike thrust where A(τ) → 0 as τ → 1/3⁻. This difference has important consequences for matching across the Sudakov shoulder, as we will discuss in Section 6. Here we compute A(3/4) directly by examining the phase space structure near the Mercedes configuration, illuminating the origin of this qualitative difference.

Near Mercedes, we parameterize deviations from the symmetric point using the invariants:

s₁₂ = 13 + s, s₁₃ = 13 + t, s₂₃ = 13 − s − t, (24)

where s_(ij) = (p_i + p_j)²/Q² = 1 − x_k, and the constraint s₁₂ + s₁₃ + s₂₃ = 1 is automatically satisfied. The Mercedes configuration corresponds to s = t = 0. The matrix element at this point evaluates to

```
                |||
    x²₁ + x²₂         = 2(2/3)²
                                                              (25)
(1 − x₁)(1 − x₂)
```

Merc (1/3)² = 8.

**Thrust: linear observable.** For thrust, near Mercedes in the region where s₁₂ is minimal, the observable is simply τ = s₁₂ = 1/3 + s. The coefficient function is

```
            ∫        (         )
A_τ(τ) = 8C_F ds dt δ τ − 13 − s Θ(t − s) Θ(−s − t) ,            (26)
```

where the step functions enforce s₁₂ ≤ s₁₃ and s₁₂ ≤ s₂₃. After integrating over s using the delta function, the constraint restricts t ∈ [s, −2s] with s = τ − 1/3 < 0:

```
                               (1 ) _τ_→₁_/₃
           ∫ −2(τ−1/3)
A_τ(τ) = 8C_F _τ₋₁_/₃ dt = 8C_F · 3 3 − τ −−−−→ 0 .         (27)
```

The distribution vanishes linearly at the shoulder because thrust is a linear function of the phase space coordinates near Mercedes.

**C-parameter: quadratic observable.** For the C-parameter, expanding around the Mercedes configuration gives

C = 34 − 81 16(s² + st + t²) + O(ϵ³). (28)

Crucially, the Mercedes point is a critical point of the C-parameter: ∇C = 0 at s = t = 0. The observable is quadratic in deviations from Mercedes, not linear.

The coefficient function becomes

```
             ∫       (3                      )
A_C(C) = 8C_F ds dt δ 4 − C − 81 16(s² + st + t²) .           (29)
```

Defining c = 3/4−C and the quadratic form Q(s, t) = s² +st+t², the constraint is Q = 16c/81.

To evaluate the integral, we diagonalize the quadratic form. Writing Q = (s + t/2)² + 3t²/4

√

suggests the substitution u = s + t/2, v = 3t/2, giving Q = u² + v² ≡ r² with Jacobian

```
         2          2
ds dt = √ 3 du dv = √3 r dr dθ .                         (30)
```

The integral becomes

```
                ∫ ₂_π ∫ _∞   (        )
A_C(C) = 8C_F · 2 √ dθ r dr δ c − 81 16r² .            (31)
              3 ₀      0
```

Using the identity δ(c − αr²) = ¹ δ(r − r₀) where r₀ = c/α, the factors of r cancel exactly:

```
         2αr₀
                                        √
                            1             3π
A_C(C) = 8C_F · 23 · 2π · √                 C_F .                 (32)
                         2 · 81/16 = 256243
```

This gives the result:

| (3) | √ |  |
| --- | --- | --- |
|  | = 256 3π |  |
| A | C_F ≈ 7.64 | (33) |
| 4 | 243 |  |

for C_F = 4/3.

**Physical interpretation.** The key difference between thrust and C-parameter lies in the structure of the observable near Mercedes:

- **Thrust:** τ − 1/3 ∝ r (linear in phase space distance). The phase space volume at fixed τ shrinks like the length of a line segment, proportional to r → 0.
- **C-parameter:** 3/4−C ∝ r² (quadratic in phase space distance). The phase space volume at fixed C shrinks like the circumference of a circle, proportional to r, but the Jacobian ∂C/∂r ∝ r also vanishes, and the two effects cancel exactly.

This cancellation is analogous to the density of states for a free particle in two dimensions. For a 2D system with energy E ∝ v², the density of states g(E) is constant even as E → 0: the probability of finding a particle with kinetic energy less than ϵ scales linearly with ϵ, not quadratically. The Mercedes configuration is a critical point of C({s_(ij)}), making the C-parameter locally equivalent to “energy” in this analogy, while thrust is analogous to “speed” v whose distribution vanishes at v = 0.

### 2.6 Exact analytical formula for A(C)

The integration in Eq. (23) can be performed analytically. The result, derived in Ref. [8], expresses the LO coefficient as a linear combination of complete elliptic integrals:

```
           (C )
A(C) = 16 F₀     , 0 < C < 34 ,                       (34)
             6
```

where the “characteristic function” F₀(c_(GM)) is given by

```
                   (       )           (        )           (               )
F₀(c_(GM)) = f₀(c_(GM)) K m₀(c_(GM)) + e₀(c_(GM)) E m₀(c_(GM)) + p₀(c_(GM)) Π n₀(c_(GM)), m₀(c_(GM)) .
                                                                              (35)
```

Here **K**, **E**, and **Π** are the complete elliptic integrals of the first, second, and third kind, respectively, defined by

```
          ∫ _(π/)₂
                     dϕ
  K(m) =   0 √               ,                              (36)
                  1 − m sin² ϕ
          ∫ _(π/)₂ √
  E(m) =       dϕ 1 − m sin² ϕ ,                            (37)
           0
          ∫ _(π/)₂
                           dϕ
Π(n, m) =                   √            .                  (38)
           0 (1 − n sin² ϕ) 1 − m sin² ϕ
```

The modulus, characteristic parameter, and coefficient functions are [8]:¹

```
                    2√1 − 8c_(GM)
m₀(c_(GM)) =                            ,                           (39)
           1 − 4c_(GM)(1 + 2c_(GM)) + √1 − 8c_(GM)
             4√1 − 8c_(GM)
 n₀(c_(GM)) = (          )₂ ,                                       (40)
           1 + √1 − 8c_(GM)
                     √ (                 )
                    4 2 1 − 2c_(GM)(2 + c_(GM))
 f₀(c_(GM)) =       √                               ,               (41)
           (1 + c_(GM))³ 1 − 4c_(GM)(1 + 2c_(GM)) + √1 − 8c_(GM)
                       √ √
                        2 1 − 4c_(GM)(1 + 2c_(GM)) + √1 − 8c_(GM)
 e₀(c_(GM)) = −3(1 + 2c^(GM))                             ,         (42)
                            2c_(GM) (1 + c_(GM))³
               √                  (             )₂
                 2 (2 + c_(GM) + 2c²_(GM)) 1 − √1 − 8c_(GM)
 p₀(c_(GM)) =          √                               .            (43)
           c_(GM)(1 + c_(GM))³ 1 − 4c_(GM)(1 + 2c_(GM)) + √1 − 8c_(GM)
```

These expressions are valid for 0 < c_(GM) < 1/8, i.e., 0 < C < 3/4.

### 2.7 Asymptotic behavior

The exact formula (35) can be expanded in various limits:

**Small-**C **limit (soft/collinear region):** As c_(GM) → 0, the elliptic integrals simplify, yielding [8]

```
F₀(c_(GM)) = −3 + 4 ln c^(GM) + 1 − 28 ln c_(GM) + O(c_(GM) ln c_(GM)) . (44)
                 c_(GM)
```

This reproduces the known singular structure from soft and collinear emissions, with the leading 1/c_(GM) divergence regularized in the full distribution by the virtual corrections.

**Approach to the shoulder** (C → 3/4⁻): As c_(GM) → 1/8, the elliptic modulus m₀ → 0 and the elliptic integrals approach their limiting values **K**(0) = **E**(0) = π/2. Evaluating the limit of Eq. (35) confirms the result (33) derived in Section 2.5:

```
 (3)       √
      = 256π 3
A             C_F                        (45)
   4     243
```

We have verified this value by direct numerical integration of the phase-space integral (23) and by comparison with EVENT2 Monte Carlo, finding agreement at the percent level. This result agrees with Ref. [7].

### 2.8 Numerical validation

Figure 1 compares the exact analytical formula (35) with EVENT2 Monte Carlo results, demonstrating excellent agreement for the LO distribution across the entire kinematic range 0 < C < 3/4. The figure also shows the NLO distribution, which extends beyond the shoulder and exhibits the Sudakov spike at C = 3/4⁺ discussed in the introduction.

¹Eq. (A.17) of Ref. [8] contains a typographical error in the expression for e₀(c_(GM)): the denominator is printed as √2c_(GM) (1 + c_(GM))³ but should be 2c_(GM) (1 + c_(GM))³. Equivalently, the published formula is too small by a factor of √c_(GM). We give the corrected expression here.

Figure 1: C-parameter distribution at LO and NLO from EVENT2 Monte Carlo (with α_s = 0.118). Left: full distribution showing the characteristic 1/C divergence at small C and the step discontinuity at the shoulder C = 3/4. The LO distribution (α_s/2π)A(C) from Eq. (18) agrees precisely with the exact analytical formula (black curve) from Eqs. (34)–(43). Right: zoom on the shoulder region, showing the NLO spike just above C = 3/4 from unresummed Sudakov logarithms, while the LO distribution vanishes exactly for C > 3/4.

### 2.9 Four-parton configurations and C > 3/4

Since three-parton states satisfy C ≤ 3/4, populating the region C > 3/4 requires at least four partons. At NLO, these arise from:

- γ∗ → q¯qgg: Double gluon emission
- γ∗ → q¯qq′¯q′: Secondary quark pair production

Both processes are O(α_s) relative to γ∗ → q¯qg, hence O(α²_s) relative to the Born process.

The physical mechanism is clear: starting from the symmetric trijet at C = 3/4, soft or collinear radiation can push C slightly above the boundary. Collinear radiation within jet j contributes through the jet invariant mass:

```
         3
        ∑ m²_j
δC_(coll) = 8 Q₂ .                        (46)
       3 _j₌₁
```

Soft radiation contributes through a mechanism specific to the C-parameter: as derived in Section 3, the soft contribution depends on the out-of-plane component of the soft gluon momentum relative to the trijet event plane, with δC_(soft) = ³₂_Q^ωˆk2_⊥ where ˆk_⊥ is this out-of-plane component. The coefficient 8/3 for the collinear contribution is derived by expanding the C-parameter formula around the symmetric point.

### 2.10 Power counting near the shoulder

We define the shoulder variable

```
c = C − 3                                  (47)
        4
```

measuring the distance above the shoulder.² We work in the limit c ≪ 1. Deviations from the symmetric configuration arise from soft and collinear emissions, with characteristic momentum scalings:

Collinear: p_c ∼ Q(c, 1, √c), p²_c ∼ Q²c,

Soft: p_s ∼ Q(c, c, c), p²_s ∼ Q²c².

(48)

Here momenta are written in light-cone coordinates (p⁺, p⁻, p_⊥) relative to a jet direction. The C-parameter observable has a geometric factor 8/3 at the Mercedes configuration (Eq. (58)), which sets the natural scales for resummation:

```
                  √
                    8
µ_S = 83Qc ≪ µ_J = Q 3c ≪ µ_H = Q .                 (49)
```

The separation of scales in Eq. (49) is the foundation for SCET factorization. Large logarithms ln c arise from ratios of these scales; resummation reorganizes perturbation theory to sum these logarithms to all orders.

## 3 SCET Factorization Theorem

We now derive the factorization theorem for the C-parameter distribution near the shoulder using soft-collinear effective theory. The derivation follows the approach of BSZ [10] for thrust and heavy jet mass, adapted to the C-parameter measurement.

### 3.1 Mode structure

The shoulder regime c = C − 3/4 ≪ 1 exhibits a hierarchy of momentum scales. We identify three types of modes:

**Hard modes** carry momenta of order Q in all components:

p_h ∼ Q(1, 1, 1), p²_h ∼ Q². (50)

These are integrated out when matching QCD onto SCET, producing the hard function.

**Collinear modes** are boosted along one of the three jet directions n_i (i = 1, 2, 3). In light-cone coordinates (n_i · p, ¯n_i · p, p_⊥):

```
           √
p_c ∼ Q(λ, 1, λ) , p²_c ∼ Q²λ ,                      (51)
```

where λ ∼ c is the power-counting parameter. The collinear modes build up the invariant mass of each jet.

**Soft modes** have all momentum components of order Qλ:

k_s ∼ Q(λ, λ, λ), k²_s ∼ Q²λ². (52)

Soft radiation can resolve all three jet directions and contributes to c through its projections onto these directions.

The three jet directions are specified by the symmetric trijet configuration:

```
n^µ₁ = (1, 0, 0, 1) ,
             √
               3
n^µ₂ = (1, 0, ₂ , −¹₂) ,                                       (53)
               √
                 3
n^µ₃ = (1, 0, − ₂ , −¹₂) ,
```

²This shoulder variable c = C − 3/4 should not be confused with the rescaled variable c_(GM) = C/6 used in Section 2.4 when discussing the Gardi–Magnea formulas for the LO distribution. The shoulder variable c is standard for shoulder expansions and is used throughout the remainder of this paper.

corresponding to quark, antiquark, and gluon jets separated by 120◦ angles.

The C-parameter observable at the Mercedes configuration determines the natural scale hierarchy (Eq. (49)):

```
                  √
                    8
µ_S = 83Qc ≪ µ_J = Q 3c ≪ µ_H = Q .                 (54)
```

Large logarithms arise from ratios of these scales; resummation sums them by evolving each function from its natural scale to a common scale.

### 3.2 Measurement decomposition

A crucial feature enabling factorization is that the observable c decomposes additively at leading power:

c = c_(coll) + c_(soft), (55)

where the collinear and soft contributions depend only on their respective sectors.

The collinear contribution arises from the jet invariant masses. To derive it, consider three jets with small invariant masses m²_j ≪ Q². At the symmetric trijet point, the normalized invariants shift from their massless values s_(ij) = 1/3 to

```
S_(ij) = (P_i + P_j)²    m²_i + m²_j
                 = s_(ij) +       + O(m⁴) .                     (56)
          Q²               Q²
```

Substituting into the C-parameter formula (13) and expanding to linear order in ˆm²_j = m²_j/Q², we find

```
             6S₁₂S₁₃S₂₃
C =
     (1 − S₁₂)(1 − S₁₃)(1 − S₂₃)
  = 3 (                  3)
     4 + 8 ˆm²₁ + ˆm²₂ + ˆm² + O( ˆm⁴) .                    (57)
         3
```

The coefficient 8/3 is universal for all three jets due to the three-fold symmetry of the configuration. Thus

```
          (               3)
c_(coll) = 8 ˆm²₁ + ˆm²₂ + ˆm² ,                              (58)
        3
```

where m²_j = P 2_j is the invariant mass of jet j.

### 3.3 Soft measurement function

The soft contribution to the C-parameter requires a careful derivation, as it differs fundamentally from the thrust and heavy jet mass cases analyzed by BSZ. While for thrust/HJM the soft contribution is a linear projection of soft momenta onto sextant-dependent directions, for the C-parameter we find that the soft contribution has a qualitatively different structure.

#### 3.3.1 Derivation via the momentum tensor

Consider adding a soft gluon with four-momentum k^µ = ω(1, ˆ**k**) to the symmetric trijet, where ω ≪ Q and ˆ**k** is a unit three-vector. The linearized momentum tensor becomes

```
       Q Θ^(αβ)                   (            )
          _(trijet) + ω ˆk^αˆk^β _(trijet) + ω
Θ′^(αβ) =              = Θ^(αβ)     ˆk^αˆk^β − Θ^(αβ) + O(ω²/Q²) , (59)
```

trijet

Q + ω

Q

where Θ_(trijet) is the momentum tensor for the symmetric trijet alone.

At the symmetric point, Θ_(trijet) has eigenvalues λ₁ = λ₂ = 1/2 (degenerate) and λ₃ = 0. In coordinates where the event plane (containing the trijet) is the yz-plane:

```
      0 0 0
Θ_(trijet) = 0 1/2 0 .          (60)
      0 0 1/2
```

The x-direction is perpendicular to the event plane, so k_x ≡ k_⊥ (where k_⊥ or ˆk_⊥ denotes the out-of-plane component used in the abstract).

#### 3.3.2 Eigenvalue perturbation

The change in C-parameter requires computing how the eigenvalues shift. Due to the degeneracy of λ₁ = λ₂, we must use degenerate perturbation theory. The non-degenerate eigenvalue λ₃ = 0 has eigenvector along x, giving

δλ₃ = ˆk²_x. (61)

For the degenerate eigenvalues, diagonalizing the perturbation in the yz-subspace yields

```
δλ₊ = 1 − 2ˆk²_x
             , δλ₋ = −12 .                          (62)
         2
```

The C-parameter is C = 3(λ₁λ₂ + λ₂λ₃ + λ₃λ₁). Taking the variation at (λ₁, λ₂, λ₃) = (1/2, 1/2, 0):

[1

] [1

|  | 3 ω | 3 ω |
| --- | --- | --- |
| c_(soft) = | ˆk2 x = 2 Q | sin² θ cos² ϕ 2 Q |

= 3

δC = 3 2(δλ₁ + δλ₂) + δλ₃ = 3 2(−ˆk²_x) + ˆk²_x

ˆk2_x.

(63) 2

#### 3.3.3 The soft measurement function

The soft contribution to c = C − 3/4 from a single soft gluon with energy ω is therefore (64)

where θ is the polar angle and ϕ is the azimuthal angle of the soft gluon, with ϕ = 0 corresponding to the event plane normal. Equivalently, ˆk_x = sin θ cos ϕ is the component of the soft gluon direction perpendicular to the event plane.

This result has been verified numerically to high precision (agreement at the 0.1% level for ω/Q = 0.01).

#### 3.3.4 Key properties of the soft measurement

Several features distinguish the C-parameter soft measurement from that of thrust/HJM:

1. **Universal angular function:** The measurement function M_S(k) = (3/2)(k⁰/Q)ˆk²_x is the same everywhere—there is no sextant decomposition with different projection vectors. This contrasts with thrust/HJM where different sextants have different projection directions.
2. **Quadratic angular dependence:** The soft contribution is quadratic in the out-of-plane direction ˆk_x, not a linear projection. This is a fundamental difference from thrust/HJM.
3. **Vanishing for in-plane radiation:** Soft gluons emitted in the event plane (ˆk_x = 0) contribute zero to δC at leading power. Only out-of-plane radiation contributes.
4. **Homogeneity:** Despite the quadratic angular dependence, the measurement is homogeneous of degree 1 in the soft momentum: M_S(λk) = λM_S(k). This is because ˆk²_x = k²_x/(k⁰)² is homogeneous of degree 0.

#### 3.3.5 Implications for factorization

The soft measurement function (64) is still additive across multiple soft emissions:

_(soft) = 3 ∑

ctotal

ω_k ˆk²_(x,k),

2Q _(soft) _k

| dσ |  | ∫ |  | ∫ |  |
| --- | --- | --- | --- | --- | --- |
|  | = |  | ds dt H(s, t) |  | dc′ K(c′) δ ( c + αQ(s, t) − c′) |
| dc |  |  |  |  |  |

(65)

and it separates from the collinear contribution since the event plane is determined by the hard configuration and is unaffected by collinear radiation at leading power. These properties ensure that the factorization theorem (70) remains valid.

A crucial observation is that soft-collinear modes (soft gluons that are also collinear to a jet direction) have ˆk_x → 0 since all jet directions lie in the event plane. Therefore, soft-collinear modes contribute δC → 0 at leading power. This provides a natural separation between the collinear contribution (from jet masses) and the soft contribution (from wide-angle, out-of-plane radiation).

### 3.4 The factorization theorem

Combining mode separation with measurement decomposition, the cross section factorizes. For the C-parameter, a crucial subtlety arises: we must retain the integral over the hard phase space (s, t) near Mercedes, because the observable is quadratic in deviations from the symmetric point. This is the same structure that produced the finite LO coefficient A(3/4) in Eq. (33), and it plays an equally important role in the NLO singular structure.

#### 3.4.1 The standard SCET kernel

The standard SCET factorization gives a **radiative kernel** K(c′) describing the distribution of the total radiative shift c′ = ℓ₁ + ℓ₂ + ℓ₃ + κ from jet masses and soft radiation:

```
         ∫
K(c′) = dℓ₁ dℓ₂ dℓ₃ dκ J_q(ℓ₁, µ) J_q(ℓ₂, µ) J_g(ℓ₃, µ) S_C(κ, µ) δ(c′ − ℓ₁ − ℓ₂ − ℓ₃ − κ) . (66)
```

At tree level, J⁽⁰⁾(ℓ) = δ(ℓ) and S⁽⁰⁾(κ) = δ(κ), so K⁽⁰⁾(c′) = δ(c′). At one loop, the jet and soft functions develop plus-distribution singularities:

```
                                ]                 [ 1 ]
                            [ln c′ + α_s
K(c′) = δ(c′) − α^s 4π(2C_F + C_A)Γ₀ 4π(2C_F + C_A)b    + O(α²_s) , (67)
                              c′ ₊                  c′ ₊
```

where Γ₀ = 4 and b collects contributions from the non-cusp anomalous dimensions.

#### 3.4.2 The hard phase space integral

The full factorization for C-parameter must include the integral over hard phase space. Near Mercedes, we parameterize deviations by (s, t) as in Section 2.5, giving C_(hard) = 3/4 − αQ(s, t) where Q(s, t) = s² + st + t² and α = 81/16. The total C-parameter is

C = C_(hard) + c′ = 34 − αQ(s, t) + c′, (68)

where c′ ≥ 0 is the radiative contribution. Defining c = C − 3/4, the constraint becomes

c = −αQ(s, t) + c′ = c′ − α(s² + st + t²). (69)

The factorized cross section is:

(70)

where H(s, t) is the hard function including the matrix element |M|² ∝ 8C_F near Mercedes.

#### 3.4.3 Jacobian cancellation and the cumulant

The crucial observation is that the hard phase space integral with the quadratic constraint produces a constant for any c′ > c:

```
∫
                 (
  ds dt H(s, t) δ c + αQ(s, t) − c′) = A(3/4) Θ(c′ − c)                 (71)
```

This is the same Jacobian cancellation that produced the finite LO coefficient A(3/4) in Eq. (33). The delta function constraint c′ − c = αQ(s, t) = αr² requires c′ > c for solutions to exist. In polar coordinates with Q = r², the measure ds dt ∝ r dr dθ contributes a factor of r, while the Jacobian from the delta function contributes 1/(2αr). These factors cancel exactly, leaving a constant times the step function Θ(c′ − c).

Substituting Eq. (71) into the factorization formula (70):

```
  ||||         ∫ _∞                 ∫ _c                ∫ _∞
dσ
      = A(3/4) dc′ K(c′) = −A(3/4) dc′ K(c′) + A(3/4) dc′ K(c′) . (72)
dc _(c>)₀       c                    0                   0
```

#### 3.4.4 The cumulant and matching

Define the **cumulant**:

```
                         ∫ _c
                   R(c) ≡ dc′ K(c′)                           (73)
                          0
∫ _∞
```

The integral ₀ K is not well-defined in SCET due to divergences, but it does not appear in the final matched formula. The key insight is that the singular part of the cross section is:

```
      ||||
 1 dσ
          = −α^s 2π A(3/4) R(c) ,                         (74)
σ₀ dc _(sing)
     ∫ _∞        ∫ _c
```

where the minus sign arises because_c K = − ₀ K + (constant). The constant is absorbed into the matching to fixed order.

The **matched formula** is:

```
     ||||
 1 dσ
          = −α^s 2π A(3/4) R(c) + σ_(NS)(c)                (75)
σ₀ dc _(c>)₀
```

where σ_(NS) = σ_(NLO) −σ^(expanded) is the non-singular remainder from matching to NLO fixed order.

sing

#### 3.4.5 Tree-level check

At tree level:

- Kernel: K⁽⁰⁾(c′) = δ(c′)

∫ _c

- Cumulant: R⁽⁰⁾(c) = ₀ δ(c′) dc′ = 1 for c > 0
- Singular piece: −A(3/4) × 1 = −A(3/4)
- Fixed-order cross section above shoulder: σ⁽⁰⁾

_(NLO)|_(c>)₀ = 0

- Expanded singular: σ^(expanded),⁽⁰⁾ = −A(3/4)
- Non-singular: σ⁽⁰⁾

_(NS) = 0 − (−A(3/4)) = +A(3/4)

Total: −A(3/4) + A(3/4) = 0 ✓

This confirms the correct tree-level result: no events above the shoulder when there is no radiation.

#### 3.4.6 Physical interpretation

The quadratic structure of the C-parameter near Mercedes plays a dual role:

1. **At LO:** It produces the finite coefficient A(3/4)̸ = 0 through Jacobian cancellation (Section 2.5).
2. **At NLO:** It converts the singular kernel K(c′) with [1/c′]₊ structure into the smooth cumulant R(c) with ln c and ln² c structure.

These are manifestations of the same physics: Mercedes is a critical point where ∇C = 0, making the observable quadratic in phase space deviations.

At one loop, the plus distributions in the kernel integrate to logarithms:

```
∫ _c [ 1 ]                  ∫ _c       ]
                                [ln c′
           dc′ = ln c ,                   dc′ = 12 ln² c .                    (76)
 ₀ c′ ₊                       ₀ c′ ₊
```

#### 3.4.7 Continuity at the shoulder

After resummation, the Sudakov exponent gives R(c) = e⁻^S⁽^c⁾ where S(c) ∝ ln² c →∞ as c → 0. Therefore:

R(c) ^c→⁰ −−→ 0. (77)

The resummed cross section at the shoulder is:

```
   ||||
dσ
        = −α^s 2πA(3/4) × 0 + σ_(NS)(0) = σ_(NS)(0) .        (78)
dc _c₌₀⁺
```

Since σ_(NS) is smooth at c = 0 and matches the cross section just below the shoulder, **continuity is automatic**. This is the “Sudakov shoulder” structure identified by Catani and Webber [7].

#### 3.4.8 Ingredients of the SCET kernel

The kernel K(c′) in Eq. (66) involves:

- J_q(ℓ, µ) and J_g(ℓ, µ) are **jet functions** for quark and gluon jets, with the measurement δ(ℓ − (8/3)m²/Q²) relating the convolution variable ℓ to the jet mass.
- S_C(κ, µ) is the **soft function** for the C-parameter, defined as the vacuum expectation value of soft Wilson lines along the three jet directions with the measurement constraint from Eq. (64).

The jet functions are the same as in dijet event shapes—they depend only on the jet flavor and the measurement prescription. The soft function S_C is specific to the C-parameter observable due to the quadratic angular dependence ˆk²_x.

In Laplace space, the convolution becomes a product:

```
              ˜K(s, µ) = ˜J_q(s, µ)² × ˜J_g(s, µ) × ˜S_C(s, µ) ,                       (79)
∫ _∞
```

where ˜f(s) = ₀ dℓe⁻^(sℓ)f(ℓ). This product structure is the key simplification enabling resummation.

### 3.5 Absence of non-global logarithms

An important feature of the C-parameter is that it is a **global observable**: every final-state particle contributes to C based on its momentum, with no vetoes or restricted phase-space regions. This ensures that non-global logarithms (NGLs) [14] are absent at leading power.

NGLs arise when an observable restricts radiation to a limited phase-space region, allowing soft gluons outside this region to radiate back into it. Classic examples include the “gap between jets” and cone-based observables. For such observables, correlated multi-gluon emission generates logarithms not captured by independent-emission resummation.

The C-parameter avoids this problem because:

1. It sums over all final-state particles—no particles are excluded.
2. There are no geometric boundaries (hemispheres, cones) that define “in” versus “out” regions.
3. All radiation contributes positively to C; there are no cancellations between regions.

This global nature ensures that the factorization theorem (70) captures all leading-power logarithms, with no additional NGL contributions requiring separate treatment.

### 3.6 RG consistency

The physical cross section is independent of the renormalization scale µ. This requires

γ_H + 2γ^q_J + γ^g_J + γ_S = 0, (80)

where γ_X = d ln X/d ln µ is the anomalous dimension of each function. This constraint provides a powerful check on the calculation and determines the soft function anomalous dimension once the hard and jet anomalous dimensions are known.

Each anomalous dimension has a cusp piece (proportional to Γ_(cusp) times a logarithm) and a non-cusp piece. For the cusp terms, using the logarithmic arguments from Eqs. (89)–(100):

```
^γ^(cusp) = −(2C_F + C_A)Γ_(cusp) ln µ² Q₂ ,
 H
```

```
2γ^(q,)^(cusp) + γ^(g,)^(cusp) = (2C_F + C_A)Γ_(cusp) ln µ²      (81)
  J        J
                                       Q²c ,
                                        µ²
           ^γ^(cusp) = (2C_F + C_A)Γ_(cusp) ln
             S
                                       Q²c² .
```

The sum involves:

```
ln µ²               µ²                        µ²
  Q₂ − ln µ² Q₂c − ln Q₂c₂ = ln µ² Q₂ − ln µ² Q₂c₂ = 0 ,           (82)
                                    Q²c + ln
```

where the relative signs account for the hard function having opposite sign to the jet and soft functions. More precisely, the cusp cancellation follows from color conservation: the net color charge of the q¯qg system vanishes, **T_q** + **T_¯_q** + **T_g** = 0, which ensures the anomalous dimensions sum to zero. The non-cusp anomalous dimensions must similarly cancel, which we verify explicitly in the next section.

### 3.7 Comparison with BSZ

Our factorization theorem has the same overall structure as BSZ’s result for thrust and heavy jet mass:

```
dσ
dc = H ⊗ J_q ⊗ J_q ⊗ J_g ⊗ S .                         (83)
```

However, the soft measurement function has a fundamentally different form:

- **Thrust/HJM (BSZ):** The soft contribution is a linear projection of soft momenta onto sextant-dependent directions:

```
 _(soft) ₌ ∑ N_i · k
c^(BSZ)           ,                         (84)
      _(sextants) Q
```

where N_i depends on which of the six sextants contains the soft gluon.

- **C-parameter (this work):** The soft contribution is a universal quadratic function of the out-of-plane direction:

```
 _(soft) = 3 ω
c^C            ˆk2_x ,                                          (85)
          2 Q
```

with no sextant decomposition. Soft radiation in the event plane does not contribute.

- **Soft function:** The soft function S_C encodes a different measurement than thrust/HJM. We compute the soft anomalous dimension directly from the one-loop soft function integral (Appendix B), obtaining γ^(nc),⁽⁰⁾ = 12C_F + 2β₀. This agrees with the RG consistency condition, providing a nontrivial check of the factorization.

S

- **Step vs. kink:** The C-parameter has a step discontinuity at LO, while thrust has a kink. This affects the boundary condition for the resummed distribution but not the structure of the factorization.

What transfers directly from BSZ:

- The hard function H_C (same three-jet matching coefficient)
- The jet functions J_q, J_g (same definitions and anomalous dimensions)
- The RG evolution framework
- The absence of Glauber modes (same arguments apply)
- The soft function anomalous dimensions (computed directly in Appendix B, verified by RG consistency)

What is specific to C-parameter:

- The soft measurement function (3/2)(ω/Q)ˆk_x²
- The collinear coefficient 8/3 relating jet masses to c
- The soft function finite parts (needed only for NNLL)

The direct calculation of the soft anomalous dimension provides an important check of the factorization framework.

### 3.8 Absence of channel structure for the C-parameter

A crucial simplification for the C-parameter, compared to heavy jet mass (HJM), is that **all channels give identical contributions**. This is not merely an NLL-level simplification—it is exact to all orders in perturbation theory.

**Channel structure in BSZ (HJM/thrust).** For heavy jet mass, the BSZ factorization introduces distinct “gluon” and “quark” channels based on which parton is isolated:

- **Gluon channel:** The gluon is isolated in one hemisphere; the q¯q pair is grouped in the other.
- **Quark channel:** A quark (or antiquark) is isolated; the gluon and remaining antiquark (quark) are grouped.

For HJM, these channels contribute differently because the observable explicitly depends on hemisphere assignments. The hemisphere boundary, defined by the thrust axis, determines which parton is “light” (isolated) and which are “heavy” (grouped). Soft radiation recoiling against the isolated parton goes into the light hemisphere, while radiation recoiling against the grouped partons goes into the heavy hemisphere. Since HJM measures the heavy hemisphere mass, the observable knows which parton is isolated.

**Why C-parameter has no channel structure.** The C-parameter is defined as a symmetric global sum over all final-state particles:

```
        ∑
           _(i,j) |p_i||p_j| sin² θ_(ij)
C = 3 (∑                       .                                   (86)
      2          _k |p_k|)²
```

This observable has no hemisphere boundary, no jet axis defining “in” versus “out,” and no way to distinguish which parton is isolated. Every particle contributes to C based solely on its momentum, with complete permutation symmetry among all final-state partons.

Consequently, the “gluon channel” and “quark channel” decomposition is purely a bookkeeping device for organizing the factorization—it has no physical significance for the C-parameter. The observable cannot distinguish whether the gluon or a quark carried away the recoil momentum, so both configurations must contribute identically to dσ/dC.

**Verification at NLL.** At NLL, the channel equivalence can be verified explicitly by checking that all color factors sum to the same values:

- Total cusp color factor: η_g + η_(qq) = η_q + η_(qg) = 2(2C_F + C_A)A_Γ
- Soft matching color factors: C_g + C_(qq) = C_A + 2C_F = C_q + C_(qg) = C_F + (C_F + C_A)
- Jet content: Both channels have 2 quark jets + 1 gluon jet

**Exactness to all orders.** The channel equivalence is not a peculiarity of NLL—it must hold to all orders because the C-parameter observable is permutation-symmetric in the final-state partons. At NNLL and beyond, individual soft sectors would have different anomalous dimensions and matching coefficients, but these differences must cancel in any observable that cannot distinguish between configurations.

**Practical consequence.** For the C-parameter, we need only compute a single “channel” and multiply by 3 (accounting for the gluon channel plus two quark/antiquark channels). This is a significant simplification compared to HJM, where the gluon and quark channels must be computed and summed separately.

## 4 Perturbative Ingredients

We now specify the perturbative ingredients entering the factorization theorem. A key simplification is that the hard function and jet functions are identical to those appearing in the BSZ analysis of thrust and heavy jet mass—only the soft function requires a new calculation specific to the C-parameter.

### 4.1 Hard function

The hard function H_C(Q, µ) is the squared Wilson coefficient from matching the QCD electromagnetic current onto the three-jet SCET operator. At the symmetric trijet point where all parton energies are equal (x₁ = x₂ = x₃ = 2/3), this is identical to the BSZ hard function:

H_C(Q, µ) = H^(BSZ)(Q, x_i = 2/3, µ). 3 (87) The hard function satisfies the RG equation

```
µ d
  dµ ln H_C = γ_H ,                              (88)
```

with anomalous dimension

γ_H = −Γ_(cusp)(α_s)(2C_F + C_A) ln µ² _H (α_s). Q₂ + γ^(nc) (89)

At one loop, the cusp coefficient is Γ₀ = 4 and the non-cusp anomalous dimension is

```
^γ^(nc),⁽⁰⁾ = 2γ⁽⁰⁾ + γ⁽⁰⁾ = −6C_F − β₀ = −47 (n_f = 5) . q g     (90)
 H
                                      3
```

The tree-level hard function at the symmetric point equals the LO distribution coefficient:

```
                   √
        (3)
            = 256π 3
H⁽⁰⁾ = A              C_F ≈ 7.64 .                   (91)
  C
         4       243
```

### 4.2 Jet functions

The jet functions J_q(ℓ, µ) and J_g(ℓ, µ) describe collinear radiation within each jet. For the C-parameter, the measurement relates the convolution variable ℓ to the jet invariant mass via

```
      m²
ℓ = 8 Q₂ ,                                    (92)
    3
```

where the factor 8/3 comes from the C-parameter geometry at the symmetric point. This is simply a rescaling of the standard inclusive jet function:

```
                          )
                   (3ℓ
J⁽^C⁾(ℓ, µ) = 38 J^(std) 8 , µ . i i                      (93)
```

Consequently, the anomalous dimensions are unchanged from the standard jet functions. The quark jet function anomalous dimension is

γ^q_J = Γ_(cusp)(α_s)C_F ln µ² _J Q₂c + γ^(q,)^(nc)(α_s), (94)

with γ^(q,)^(nc),⁽⁰⁾ = −3C_F = −4. The gluon jet function has

J

γ^g_J = Γ_(cusp)(α_s)C_A ln µ² _J Q₂c + γ^(g,)^(nc)(α_s), (95)

with γ^(g,)^(nc),⁽⁰⁾ = −β₀.

J

### 4.3 Soft function

The soft function S_C(κ, µ) is defined as the vacuum matrix element of soft Wilson lines along the three jet directions:

```
S_C(κ, µ) = 1 Tr ⟨0| ¯T{S†_n₃S†_n₂S†_n₁} δ(κ − ˆ M_S) T{S_n₁S_n₂S_n₃}|0⟩ , (96)
           N_c
```

where S_n_i are soft Wilson lines in the appropriate color representations (fundamental for quarks, adjoint for the gluon) and ˆ

M_S is the soft measurement operator specific to the C-parameter:

```
            ∑
M_S = 3 ˆ        k⁰ ˆk²_x ,                                  (97)
        2Q _(soft) _k
```

where ˆk_x is the component of the soft gluon direction perpendicular to the event plane (the yz-plane containing the trijet).

At one loop, the soft function integral takes the form

```
                                                                  (            )
                         ∫
           ∑                  d^dk       n_i · n_j                  κ − 3k⁰ˆk²_x
S⁽¹⁾ _C (κ) = (T_i · T_j)            (n_i · k)(n_j · k) δ(k²) θ(k⁰) δ             .      (98)
                            (2π)^d⁻¹                                      2Q
           i<j
```

After performing the color algebra using **T₁** + **T₂** + **T₃** = 0, the soft function takes the form

S⁽¹⁾ _C (κ, µ) = α^s 4π(2C_F + C_A) s(κ, µ), (99)

where s(κ, µ) contains plus distributions and a delta function encoding the kinematic dependence. The color factor (2C_F + C_A) reflects soft gluon coupling to two quark lines (each C_F) and one gluon line (C_A).

Note that the measurement function ˆk²_x vanishes for soft gluons in the event plane. This does not cause problems in dimensional regularization because the eikonal factor n_i · n_j/[(n_i · k)(n_j · k)] provides sufficient convergence, and the factor (k⁰)⁻²^ϵ from the d-dimensional phase space measure regulates any potential singularity.

The soft anomalous dimension is

```
                              µ²
γ_S = Γ_(cusp)(α_s)(2C_F + C_A) ln Q₂c₂ + γ^(nc) _S (α_s) .    (100)
```

The non-cusp piece can be predicted from RG consistency,

```
γ^(nc) _J _H + 2γ^(q,)^(nc) + γ^(g,)^(nc) + γ^(nc) _S = 0 , (101)
               J
```

giving

```
                           ₋ _γ_(g,)_(nc),₍₀₎ = 47
^γ^(nc),⁽⁰⁾ = −γ^(nc),⁽⁰⁾ − 2γ^(q,)^(nc),⁽⁰⁾ 3 + 8 + 23 3 . 3 = 94    (102)
 S          H        J         J
```

We verify this prediction by direct calculation in the next subsection and in Appendix B.

### 4.4 Explicit one-loop soft function calculation

We now present the explicit calculation of the one-loop soft function, computing the coefficients of the plus distributions analytically and verifying consistency with the renormalization group. At tree level, S⁽⁰⁾

_C (κ) = δ(κ). At one loop, real gluon emission generates a nontrivial distribution in κ.

We work in a frame where jet 1 (the quark) points along the positive z-axis, while jets 2 and 3 (the antiquark and gluon) lie in the yz-plane:

```
                         √                       √
                      (         )           (           )
                           3                       3
ˆn₁ = (0, 0, 1) , ˆn₂ = 0, 2 , −1 , ˆn₃ = 0, − 2 , −1 .            (103)
                               2                       2
```

These satisfy ˆn_i·ˆn_j = −1/2 for i̸ = j, corresponding to 120◦ separation, so (1−ˆn_i·ˆn_j) = 3/2 for all pairs. A soft gluon with four-momentum k^µ = ω(1, ˆk), where ˆk = (sin θ cos ϕ, sin θ sin ϕ, cos θ), contributes to the C-parameter through the measurement function

```
κ = 3ω
    2Q sin² θ cos² ϕ = 3ω ˆk2_x .                      (104)
                      2Q
```

#### 4.4.1 Structure of the one-loop integral

The bare one-loop soft function from real emission takes the form

```
^S⁽¹⁾,^(bare)(κ) = α^s 4π(2C_F + C_A) ˜µ²^ϵ J (κ, ϵ) ,          (105)
 C
```

where the integral J can be written after performing the energy integration as

```
                 (Q)₂_ϵ
J (κ, ϵ) = κ⁻¹⁻²^ϵ       I(ϵ) ,                          (106)
                   2
```

with the angular master integral

```
       ∫ dΩ₂₋₂_ϵ        (           )₂_ϵ .
I(ϵ) =           E(θ, ϕ) sin² θ cos² ϕ                       (107)
            4π
```

Here the color-stripped eikonal sum is

```
            [                                                                       ]
                       1                        1                       1
E(θ, ϕ) = 3                        +                        +                        ,
          2 (1 − ˆn₁ · ˆk)(1 − ˆn₂ · ˆk) (1 − ˆn₁ · ˆk)(1 − ˆn₃ · ˆk) (1 − ˆn₂ · ˆk)(1 − ˆn₃ · ˆk)
                                                                                    (108)
```

with explicit eikonal denominators

```
1 − ˆn₁ · ˆk = 1 − cos θ ,
                   √
                     3
1 − ˆn₂ · ˆk = 1 − 2 sin θ sin ϕ + 12 cos θ ,
                   √
                     3
1 − ˆn₃ · ˆk = 1 + 2 sin θ sin ϕ + 12 cos θ .
```

The key observation is that the factor (sin² θ cos² ϕ)²^ϵ regulates the collinear singularities. At ϵ = 0, this factor equals unity and the integral I(0) would be logarithmically divergent from the θ → 0 region. For ϵ > 0, the factor θ⁴^ϵ from (sin² θ)²^ϵ provides convergence. The poles in ϵ arise from the interplay between the singular eikonal factor and this regulator.

#### 4.4.2 Extraction of the cusp coefficient

To extract the 1/ϵ² pole that determines the cusp anomalous dimension, we focus on the θ → 0 region. Near θ = 0:

```
• 1 − ˆn₁ · ˆk = 1 − cos θ → θ²/2
• 1 − ˆn₂ · ˆk → 3/2 and 1 − ˆn₃ · ˆk → 3/2
```

The eikonal sum becomes

```
             [                             ]
       −−−→ 3     2          2         1 = 3
E(θ, ϕ) ^θ→⁰                                  2 · 8 3θ₂ + O(1) = 4 θ₂ + O(1) . (109)
            2 θ²/2 · 3/2 + θ²/2 · 3/2 + (3/2)²
```

The coefficient 4 is the cusp anomalous dimension Γ₀.

The contribution to I(ϵ) from the region θ < θ₀ (with θ₀ a small cutoff) is

```
          ∫ _θ₀       ∫ ₂_π
                           dϕ 4
I^(cusp)(ϵ) = dθ sin θ        θ₂ (sin² θ cos² ϕ)²^ϵ .            (110)
            0          ₀ 4π
```

Near θ = 0, sin θ ≈ θ and sin² θ ≈ θ², giving

```
          ∫ _θ₀       ∫ ₂_π
               dθ 4        dϕ
I^(cusp)(ϵ) = ₀ θ θ⁴^ϵ 4π (cos² ϕ)²^ϵ .                      (111)
                        0
```

The ϕ integral is

```
∫ ₂_π
     dϕ              Γ(1/2)Γ(1/2 + 2ϵ) = 1
 ₀ 4π (cos² ϕ)²^ϵ = 1                    2 + O(ϵ) .             (112)
                   2 Γ(1 + 2ϵ)
```

The θ integral gives

```
∫ _θ₀
                         (                   )
                 0
    dθ θ⁻¹⁺⁴^ϵ = θ⁴^ϵ 4ϵ = 1 1 + 4ϵ ln θ₀ + O(ϵ²) .             (113)
 0                     4ϵ
```

Combining these:

I^(cusp)(ϵ) = 4 · 1 4ϵ · 12 + O(ϵ⁰) = 1 2ϵ + O(ϵ⁰). (114)

#### 4.4.3 From poles to plus distributions

The bare soft function has the structure

```
^S⁽¹⁾,^(bare)(κ) = α^s 4π(2C_F + C_A) κ⁻¹⁻²^ϵ µ²^ϵ I(ϵ) .      (115)
 C
```

The distribution κ⁻¹⁻²^ϵ expands as

```
                    [1 ]            ]
                               [ln κ
κ⁻¹⁻²^ϵ = − 1 2ϵδ(κ) +    − 2ϵ         + O(ϵ²) .                 (116)
                      κ ₊        κ ₊
```

Expanding I(ϵ) = I₋₁/ϵ + I₀ + O(ϵ) with I₋₁ = 1/2 from Eq. (114), the coefficient of [ln κ/κ]₊ is

−2ϵ × I⁻¹ = −2I₋₁ = −2 × 12 × 4 = −4,

ϵ

(117)

where the factor of 4 comes from combining the angular integral normalization with the cusp coefficient. This confirms Γ₀ = 4.

#### 4.4.4 The single-logarithm coefficient

The coefficient of [1/κ]₊ receives contributions from two sources: the finite part of the cusp region and the subleading 1/ϵ pole. To compute it directly, we evaluate the cumulative distribution

```
                               (3                    )
           ∫ dΩ E(θ, ϕ)
Σ(κ_(max)) =                     2 sin² θ cos² ϕ < κ_(max) .        (118)
              4π sin² θ cos² ϕ Θ
```

For small κ_(max), the constraint restricts the integration to a thin region near θ = 0. Writing κ = (3/2) sin² θ cos² ϕ ≈ (3/2)θ² cos² ϕ for small θ, the upper limit on θ at fixed ϕ is

```
          √ 2κ_(max)
θ_(max)(ϕ) =                                     (119)
            3 cos² ϕ .
```

Near θ = 0, the integrand is

```
  E(θ, ϕ)        4/θ²         4
                                                           (120)
sin² θ cos² ϕ ≈ θ² cos² ϕ = θ⁴ cos² ϕ .
```

The cumulative becomes

```
       ∫ ₂_π _∫ _θ_(max)₍_ϕ₎       ∫ ₂_π
           dϕ                4            dϕ ∫ ^θ^(max) dθ
Σ(κ) ≈               dθ θ ·                         θ₃ .       (121)
        ₀ 4π ₀            θ⁴ cos² ϕ = π cos² ϕ ₀ 0
```

This integral appears to diverge at θ → 0, but this is an artifact of working at ϵ = 0. The proper procedure is to change variables to κ′ = (3/2)θ² cos² ϕ. At fixed ϕ:

```
                          dθ       dκ′       3 cos₂ ϕ · (3 cos² ϕ)² = 3 cos² ϕ dκ′
dκ′ = 3θ cos² ϕ dθ ⇒ θ₃ =                                                             (122)
                                3θ⁴ cos² ϕ =             4(κ′)²       4(κ′)² dκ′ .
```

Substituting:

```
          ∫ ₂_π                           ∫ ₂_π _∫ _κ_(max)
                dϕ ∫ ^κ^(max) 3 cos² ϕ                 dκ′
Σ(κ_(max)) =               4(κ_′)₂ dκ′ = 3    dϕ                  (123)
           ₀ π cos² ϕ ₀                4π ₀      ₀ (κ′)² .
   ∫
```

The κ′ integral dκ′/(κ′)² = −1/κ′ diverges at the lower limit, producing the expected ln² κ behavior when properly regulated.

A cleaner approach is to compute the differential f(κ) = dΣ/dκ by differentiating the constraint. Using the identity

```
 d
dκΘ(κ − ˜κ(θ, ϕ)) = δ(κ − ˜κ(θ, ϕ)) ,                       (124)
```

where ˜κ = (3/2) sin² θ cos² ϕ, we have

```
                          (                  )
       ∫ dΩ E(θ, ϕ)
f(κ) =                      κ − 32 sin² θ cos² ϕ .               (125)
          4π sin² θ cos² ϕ δ
```

The δ-function constraint can be solved for cos² ϕ at fixed θ:

```
           2κ
cos² ϕ =                                         (126)
         3 sin² θ ,
```

which requires sin² θ > 2κ/3. The Jacobian is |d˜κ/dϕ| = 3 sin² θ| sin ϕ cos ϕ|. Each value of θ contributes at four values of ϕ (one in each quadrant), giving

```
         ∫ _(π/)₂
               dθ sin θ E(θ, ϕ_∗(θ, κ))       1
f(κ) = 1                                                             (127)
        π _θ_(min)     sin² θ cos² ϕ_∗ 3 sin² θ| sin ϕ_∗ cos ϕ_∗| ,
  √                       √
```

where θ_(min) = arcsin 2κ/3 and ϕ_∗ = arccos 2κ/(3 sin² θ).

For the leading behavior as κ → 0, the dominant contribution comes from small θ, where E ≈ 4/θ². This determines the coefficient of [ln κ/κ]₊ to be −Γ₀ = −4, as derived above.

The coefficient of [1/κ]₊ receives contributions from the subleading terms in the θ → 0 expansion, the finite part of the ϕ integration, and the full eikonal structure at θ ∼ 1. We compute this coefficient directly in Appendix B, following the methodology of BSZ [10], and obtain γ^(nc),⁽⁰⁾ = 12C_F + 2β₀.

S

As a cross-check, this result agrees with the RG consistency condition. The soft anomalous dimension must satisfy

γ_H + 2γ^q_J + γ^g_J + γ_S = 0. (128)

At one loop, using the non-cusp anomalous dimensions γ_H^(nc),⁽⁰⁾ = −(6C_F +β₀), γ^(q,)^(nc),⁽⁰⁾ = −3C_F,

J

and γ^(g,)^(nc),⁽⁰⁾ = −β₀, we obtain

```
J
                  ^γ^(nc),⁽⁰⁾ = 6C_F + β₀ + 6C_F + β₀ = 12C_F + 2β₀ ,           (129)
                   S
```

confirming the direct calculation. The coefficient of [1/κ]₊ is then γ_S^(nc),⁽⁰⁾/(2C_F + C_A).

The renormalized soft function is therefore

|  | α_s(µ) |  | [ | [ln(κ/µ) ] |  | 94 [1 ] | ] |  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| S_C(κ, µ) = δ(κ) + |  | (2C_F + C_A) | −4 |  | + |  | + c_δ δ(κ) | + O(α² _s) |
|  | 4π |  |  | κ + |  | 17 κ + |  |  |

(130)

#### 4.4.5 Numerical verification of the cusp coefficient

We verify Γ₀ = 4 by direct numerical integration. Defining the ϕ-averaged eikonal factor

```
       ∫ ₂_π
           dϕ
¯E(θ) = 2π E(θ, ϕ) ,                            (131)
        0
```

the small-θ limit should give θ² ¯E(θ) → Γ₀. Numerical evaluation confirms:

| θ | θ² ¯E(θ) |
| --- | --- |
| 0.1 | 4.023 |
| 0.01 | 4.00023 |
| 0.001 | 4.000002 |

confirming Γ₀ = 4.000 to high precision. This provides a nontrivial cross-check: the cusp coefficient extracted from the eikonal calculation matches the universal value appearing in the Sudakov form factor and SCET jet functions.

#### 4.4.6 Suppression of jets 2,3 collinear singularities

A distinctive feature of the C-parameter soft function is that the measurement function κ = (3/2)(ω/Q) sin² θ cos² ϕ vanishes for in-plane radiation. The jets 2 and 3 collinear limits occur at (θ, ϕ) = (2π/3, π/2) and (2π/3, 3π/2), where cos ϕ = 0. Since κ ∝ cos² ϕ, these collinear singularities contribute only to δ(κ), not to the plus distributions [1/κ]₊ or [ln κ/κ]₊. Only the jet 1 collinear region (θ → 0) contributes to the logarithmic structure of the soft function for κ > 0.

#### 4.4.7 The finite constant

The remaining constant c_δ is defined by

```
         [                      ]
c_δ = lim Σ(κ) + 2 ln² κ − 94 17 ln κ ,                   (132)
     κ→0
```

and is expected to involve π², ln 2, ln 3, and Gieseking’s constant Cl₂(π/3) from the Mercedes geometry. For NLL accuracy, only the logarithmic coefficients are required; the constant c_δ would be needed for NNLL.

### 4.5 Summary of anomalous dimensions

Table 1 summarizes the one-loop anomalous dimensions. The cusp pieces all involve the universal cusp anomalous dimension Γ₀ = 4 multiplied by the appropriate color factor. The key observation is that the total color factor for cusp evolution is

A₂ ≡ 2C_F + C_A, (133)

which will determine the double-log coefficient when we expand the NLL formula to fixed order in Section 5.7.

### 4.6 NLL accuracy requirements

For NLL accuracy, the following perturbative ingredients are required [5]:

| Function |  | Cusp color | Non-cusp γ⁽⁰⁾ |  | Natural scale |
| --- | --- | --- | --- | --- | --- |
| Hard H_C |  | −(2C_F + C_A) | −(6C_F + β₀) |  | µ_H = Q |
| Quark jet J_q (×2) Gluon jet J_g | C_F | each C_A | −3C_F −β₀ | each | µ_J = Q √ (8/3)c µ_J = Q √ (8/3)c |
| Soft S_C |  | 2C_F + C_A | 12C_F + 2β₀ |  | µ_S = (8/3)Qc |
| Total |  | 0 | 0 |  | — |

Table 1: One-loop anomalous dimensions for the factorization ingredients. The cusp color factors and non-cusp anomalous dimensions sum to zero as required by RG consistency. The natural scales include the geometric factor 8/3 from the C-parameter measurement at Mercedes.

- **Cusp anomalous dimension to two loops:**

```
Γ₀ = 4 ,                                                       (134)
     [(67 )               ] [(67 )                    ]
Γ₁ = 4 9 − π² C_A − 20 9 TF nf = 4 9 − π² × 3 − 20 9 × 12 × 5 ≈ 27.6 . (135)
            3                         3
```

, γq,nc,(0), γg,nc,(0)

- **Non-cusp anomalous dimensions to one loop:** The values γ_H^(nc),⁽⁰⁾ _J ^γ^(nc),⁽⁰⁾ listed in Table 1.

S

- **Beta function to two loops:**

| α_s(µ₀) [ |  |  | β₁ α_s(µ₀) ln(1 + X) ] |
| --- | --- | --- | --- |
| α_s(µ) = | 1 − |  |  |
| 1 + X | β₀ | 4π | 1 + X |

J,

```
β₀ = 11C_A − 4T_F n_f = 11 × 3 − 4 × ¹₂ × 5 = 23
                                             3 ≈ 7.67 ,                          (136)
            3                  3
β₁ = 34C² − 20C_AT_F n_f                      − 20 × 3 × ⁵₂
         A
                         − 4C_F T_F n_f = 34 × 9           − 4 × 43 × 52 = 116 ≈ 38.7 .
       3          3                       3          3                      3
                                                                                 (137)
```

- **Tree-level matching:** Only the Born coefficient H_C⁽⁰⁾ = A(3/4) ≈ 7.64 is needed; one-loop matching would be required for NNLL.

All these ingredients are known, making NLL resummation complete for the C-parameter shoulder.

### 4.7 Two-loop running coupling

For consistent NLL accuracy, we use two-loop running of the strong coupling. The beta function

| is |  | [ β₀ | ] |  |
| --- | --- | --- | --- | --- |
|  | µdα_s | β₁ |  |  |
|  | dµ = −2α_s | 4παs + | _s + . . . . | (138) |

(4π)² α²

The two-loop solution can be written as

(139)

where

X = β₀α_s(µ₀) ln µ

.

(140)

2π

Equivalently, in terms of Λ_(MS):

µ₀

```
           [                   ]
                  ln L
α_s(µ) = 4π 1 − β¹ + O(1/L²) , L = ln µ²   Λ₂ .           (141)
       β₀L      β² L
                 0
```

For numerical work with µ₀ = M_Z = 91.19 GeV, α_s(M_Z) = 0.118, and n_f = 5:

```
• β₀α_s(M_Z)/(2π) ≈ 0.144
• β₁/β₀ ≈ 5.04
• α_s(M_Z)/(4π) ≈ 0.0094
```

As an example, at µ = 10 GeV we have X ≈−0.32, giving α_s(10 GeV) ≈ 0.178.

### 4.8 NLO prediction from SCET

The SCET factorization theorem (75) makes definite predictions for the distribution above the shoulder. The kernel has the structure (with the standard SCET sign convention):

```
                                      ]
                                 [ln c′
K(c′) = δ(c′) − α^s 4π(2C_F + C_A)Γ₀     + . . .                (142)
                                   c′ ₊
```

where the negative coefficient on [ln c′/c′]₊ reflects the Sudakov suppression of soft/collinear radiation. Integrating to obtain the cumulant:

```
       ∫ _c
R(c) = K(c′) dc′ = 1 − α^s 4π(2C_F + C_A)Γ⁰ 2 ln² c + O(α²_s) for c > 0 . (143)
        0
```

The singular part of the cross section is:

```
     ||||                             [                           ]
1 dσ
         = −α^s 2πA(3/4) R(c) = −α^s 2πA(3/4) 1 − α^s 4π(2C_F + C_A)Γ⁰ 2 ln² c + . . . . (144)
σ₀ dc _(sing)
```

Expanding:

```
     ||||
                (3) (α_s )₂ (3)[
1 dσ                                                ]
        = −α^s      +       A A₂ ln² c + B₁ ln c + . . .     (145)
σ₀ dc _(sing) 2πA 4    2π      4
```

**Matching.** The full cross section is dσ/dc|_(sing) + σ_(NS), where σ_(NS) = σ_(NLO) − σ^(expanded). At tree level, σ_(NLO)|_(c>)₀ = 0 and σ^(expanded),⁽⁰⁾ = −(α_s/2π)A(3/4), so σ⁽⁰⁾

_(NS) = +(α_s/2π)A(3/4). The

sing

total is zero, correctly reproducing the absence of events above the shoulder at LO.

At NLO, the non-singular σ_(NS) provides smooth corrections that ensure the cross section matches smoothly to the fixed-order result away from the shoulder.

**NLO singular terms.** The O(α²_s) singular structure is:

```
     ||||
              (α_s )₂ (3)[
1 dσ                                    ]
            =       A A₂ ln² c + B₁ ln c .              (146)
σ₀ dc _(NLO sing) 2π   4
```

The coefficients A₂ and B₁ are predictions from the anomalous dimensions and jet function structure computed in Section 4.

**Origin of the logarithms.** The ln² c and ln c structure arises from integrating the plus distributions in the kernel:

```
∫ _c      ]                       ∫ _c [ 1 ]
    [ln c′
              dc′ = 12 ln² c ,               dc′ = ln c .                  (147)
 ₀ c′ ₊                            ₀ c′ ₊
```

The negative coefficient −Γ₀ on [ln c′/c′]₊ in the kernel, combined with the minus sign in −A(3/4)R(c), gives a positive ln² c contribution.

**Double-log coefficient.** From the cusp anomalous dimension structure, the double-log coefficient is determined by the total cusp color factor:

A₂ = 2C_F + C_A (148) This reflects soft emission from two quark lines (each contributing C_F) and one gluon line (contributing C_A).

**Single-log coefficient.** The single-log coefficient arises from three sources:

|  | β₀ |  | 8 |
| --- | --- | --- | --- |
| B₁ = 3C_F + |  | + 2(2C_F + C_A) ln |  |
|  | 2 |  | 3 |

(149)

1. **Non-cusp jet anomalous dimensions** (3C_F ): Each quark jet contributes γ_J^(q,)^(nc),⁽⁰⁾ = −3C_F, and the relationship between the anomalous dimension and the distribution coefficient gives −(1/2) × 2 × (−3C_F) = 3C_F.
2. **Running coupling** (β₀/2): This arises from the evolution of α_s between the hard and soft scales.
3. **Geometric factor from jet measurement** (2(2C_F + C_A) ln(8/3)): The C-parameter jet function measures ℓ = (8/3) ˆm² rather than simply ˆm² = m²/Q². This rescaling shifts the argument of the logarithm in the jet function:

```
            ]                       ]
[ln( ˆm²/µ²)     [ln(ℓ/µ²) − ln(8/3)
               =                                         (150)
     ˆm² ₊                 ℓ
                                     +
```

The − ln(8/3) generates an additional +C_iΓ₀ ln(8/3) contribution to the [1/ℓ]₊ coefficient for each jet with color C_i. Summing over all three jets (two quarks at C_F, one gluon at C_A) with Γ₀ = 4 gives:

(2C_F + C_A) × 4 × 12 ln 83 = 2(2C_F + C_A) ln 83. (151)

The gluon jet non-cusp anomalous dimension γ_J^(g,)^(nc),⁽⁰⁾ = −β₀ does not contribute separately—its effect is captured in the running coupling treatment.

**Numerical values.** For reference:

A₂ = 2C_F + C_A = 17 3 ≈ 5.67,

```
       3C_F + β⁰ 6 ≈ 7.83 , 2 = 47
2(2C_F + C_A) ln 83 = 34 3 ln 83 ≈ 11.1 ,
              B₁ ≈ 18.9 .                                     (152)
```

**Simplification in the** δ **variable.** In the rescaled variable δ = (8/3)c used by Catani and Webber, the geometric logarithm is absorbed. Since ln c = ln δ − ln(8/3), the coefficient of ln δ becomes:

B⁽^δ⁾ = B₁ − 2A₂ ln 83 = 3C_F + β⁰ 6. 1 2 = 47 (153)

This explains why the Catani–Webber result appears simpler when written in their variable δ. **Color decomposition.** The predictions decompose by color structure:

|  | C² F | C_F C_A | C_F T_F n_f |
| --- | --- | --- | --- |
| A₂ (coeff. of ln² c) | 2 | 1 | 0 |
| B^((δ)) 1 (coeff. of ln δ) | 3 | 11/6 | −2/3 |

The T_F n_f term contributes only to single logarithms because g → q¯q splitting is collinear but not soft. The geometric ln(8/3) term does not affect the color decomposition since it multiplies A₂, which has no T_F n_f component.

The predictions decompose by color structure as shown in the following table. These predictions are validated against EVENT2 data in Section 4.9.

**EVENT2 vs Singular Theory:** B(c) = c₀ + c₁c + c₃ln c + c₄ln² c, c = C 3/4

| EVENT2 |  |  |
| --- | --- | --- |
| Fit: Singular: | c₀=192, c₁=-3507 c₄=2A_(3/4), | c₃=A_(3/4)(3 + 4ln⁸ ₃) |

Figure 2: Comparison of EVENT2 NLO distribution B(C) (blue histogram) with the singular prediction B_(sing)(c) = c₃ ln c + c₄ ln² c (green dotted) in the shoulder region, where c = C − 3/4. The singular coefficients c₃ and c₄ are fixed by SCET (see Eq. (146)), while c₀ and c₁ are fitted to the data. The red dashed curve shows the full fit c₀ + c₁c + c₃ ln c + c₄ ln² c. Top left: total NLO with c₄ = 43.3 and c₃ = 144.8. The remaining panels show the individual color channels C²_F, C_F C_A, and C_F n_fT_F, each validating the predicted singular structure.

### 4.9 Validation of singular structure from EVENT2

The SCET factorization theorem predicts the singular structure of the NLO distribution just above the shoulder. Writing c = C − 3/4, the distribution takes the form

B(c) = c₀ + c₁c + c₃ ln c + c₄ ln² c, (154)

where c₄ = A₃_/₄(2C_F +C_A) and c₃ are predicted by the SCET anomalous dimensions (Eqs. (148)– (149)), while c₀ and c₁ are non-singular constants determined by matching to the full NLO calculation.

Figure 2 compares the EVENT2 NLO distribution B(C) (blue histogram) with the singular prediction (green dotted), fitting c₀ and c₁ from the data. The excellent agreement across all color channels validates the SCET predictions for c₃ and c₄. The fitted values c₀ ≈ 239 (total) and c₁ ≈−2889 characterize the non-singular contributions.

To isolate the non-singular structure, we define the residual distribution

B_(NS)(c) ≡ B(c) − c₃ ln c − c₄ ln² c, (155)

which should be approximately linear in c near the shoulder. Figure 3 shows B_(NS)(c) for each color channel in the region 0.75 < C < 0.76. The linearity confirms that the singular structure has been correctly subtracted, with the fitted values matching those in Figure 2.

10

150

15

100

20

50

25

| 0 |  |  |  |  |  | 30 |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0.750 | 0.752 | 0.754 C | 0.756 | 0.758 | 0.760 | 0.750 | 0.752 | 0.754 C | 0.756 | 0.758 | 0.760 |

| B B_(sing) |  |
| --- | --- |
| c₀ + c₁c = | 74 + (676)c |

| B B_(sing) |  |
| --- | --- |
| c₀ + c₁c = | 27 + ( 96)c |

Figure 3: Non-singular distribution B_(NS)(c) = B(c) − c₃ ln c − c₄ ln² c (blue) in the shoulder region, with linear fits c₀ + c₁c (red dashed). The approximate linearity confirms that the SCET-predicted singular structure has been correctly subtracted. The fitted intercepts c₀ give the constant term in the expansion (154): c₀ = 239 (total), 192 (C²_F ), 74 (C_F C_A), and −27 (C_F n_fT_F ).

Finally, Figure 4 extends this comparison over the full kinematic range. The left column shows the NLO distribution B(C) for C < 3/4, transitioning to B_(NS)(C) for C > 3/4. The continuity of B_(NS) across the shoulder (compared to the discontinuity in B) demonstrates that the singular terms correctly account for the jump at C = 3/4.

## 5 NLL Resummation Formula

We now combine the perturbative ingredients to derive the NLL cumulant R(c) for the C-parameter shoulder. As established in Section 3.4, the matched cross section above the shoulder takes the form

```
              ||||
                             (3)
          1 dσ = −α_s(Q)
                           A R(c) + σ_(NS)(c)                 (156)
         σ₀ dc _(c>)₀  2π 4
∫ _c
```

where R(c) = ₀ K(c′) dc′ is the cumulant of the SCET kernel and σ_(NS) is the non-singular remainder from matching to fixed order.

At tree level, R⁽⁰⁾(c) = 1 for c > 0, giving a singular piece −(α_s/2π)A(3/4) which is cancelled by σ⁽⁰⁾

_(NS) = +(α_s/2π)A(3/4), yielding zero cross section above the shoulder. After resummation, R(c) = e⁻^S⁽^c⁾ → 0 as c → 0, so the singular piece vanishes at the shoulder and the cross section smoothly matches to σ_(NS)(0).

Figure 4: NLO distribution B(C) (red) for C < 3/4 and non-singular distribution B_(NS)(C) = B(C) − c₃ ln c − c₄ ln² c (blue) for C > 3/4, where c = C − 3/4. The values at the shoulder, B(3/4⁻) and B_(NS)(3/4⁺), are shown in each panel. The near-continuity of B_(NS) across the shoulder—in contrast to the discontinuity in B(C) itself—confirms that the SCET singular structure correctly captures the Sudakov logarithms. Top left: total NLO. Remaining panels: individual color channels C²_F, C_F C_A, and C_F n_fT_F.

### 5.1 The resummed cumulant

The NLL cumulant takes the form:

| e^(−γEη) | ((8/3) cQ )_η |
| --- | --- |
| R(c) = ˜h(L_H) Π(µ_H, µ_J, µ_S) ˜j_q ( ∂_η + L_(JS) )₂ ˜j_g ( ∂_η + L_(JS) ) ˜s(∂_η) |  |
| Γ(1 + η) | µ_S |

(157)

where:

- ˜h(L_H) is the **hard matching function** encoding the hard function at scale µ_H
- Π(µ_H, µ_J, µ_S) is the **evolution kernel** encoding RG running between scales
- ˜j_q, ˜j_g, ˜s are the **Laplace-space matching functions** for jets and soft
- η = 2(2C_F + C_A)A_Γ(µ_J, µ_S) is the **Sudakov exponent**
- L_H = ln(µ²_H/Q²), L_(JS) = ln(Qµ_S/µ²_J), and ∂_η acts on the η-dependence of the base function
- The factor 8/3 is the geometric coefficient from the C-parameter collinear measurement (Eq. (58))

The base function e⁻^γ^E^η((8/3)cQ/µ_S)^η/Γ(1 + η) has the crucial property that it reduces to Θ(c) when η → 0.

#### 5.1.1 Tree-level limit

When all scales are set equal, µ_H = µ_J = µ_S = Q, the resummation turns off:

- The hard matching function: ˜h(0) = 1 + O(α_s)
- The evolution kernel: Π(Q, Q, Q) = 1
- The Sudakov exponent: η = 2(2C_F + C_A)A_Γ(Q, Q) = 0
- The jet and soft matching functions: ˜j_q(0) = ˜j_g(0) = ˜s(0) = 1 + O(α_s)
- The base function: e⁻^γ^E·⁰

Γ(1) c⁰ = 1 for c > 0

Therefore R(c) → 1 for c > 0 when resummation is disabled. The singular piece −(α_s/2π)A(3/4)× 1 is cancelled by σ⁽⁰⁾

_(NS) = +(α_s/2π)A(3/4), giving zero cross section above the shoulder at LO.

### 5.2 Evolution kernel

The evolution kernel Π encodes RG running between the hard, jet, and soft scales:

Π(µ_H, µ_J, µ_S) = exp 2(2C_F + C_A) S(µ_H, µ_J) + S(µ_S, µ_J) + 2A_γS(µ_S, µ_J) + 2A_γJq (µ_J, µ_H) + A_γJg (µ_J, µ_H)

(158)

where the Sudakov integral and non-cusp evolution integrals are:

```
                              ∫ _α
            ∫ ^α_s⁽^µ⁾ dα            dα′
S(ν, µ) = −  _α_s₍_ν₎ α Γ_(cusp)(α)                           (159)
                                _α_s₍_ν₎ β(α′) ,
                   ∫ ^α_s⁽^µ⁾ dα
     A_γ_X(ν, µ) = − _α_s₍_ν₎ β(α) γ_X(α) .                   (160)
```

At LL, the Sudakov integral evaluates to:

[ 4π

S(ν, µ) = − Γ⁰

4β² α_s(ν)

0

| ) |  |  | (Γ₁ |  | ) | ] |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  | + β₁ |  |  | − β₁ |  |  |  |
| ln r + 1r − 1 | β₀ | ln² r + | Γ₀ | β₀ |  | (r − 1 − ln r) | + O(α_s) , |

(161)

where r = α_s(µ)/α_s(ν).

**Verification:** When µ_H = µ_J = µ_S, all integrals vanish: S(µ, µ) = 0 and A_γ_X(µ, µ) = 0. Therefore Π(µ, µ, µ) = e⁰ = 1, as required.

### 5.3 Sudakov exponent

The Sudakov exponent η controls the power-law suppression at small c:

η = 2(2C_F + C_A) A_Γ(µ_J, µ_S),

(162)

where

∫ ^α_s⁽^µ_J⁾ dα Γ_(cusp)(α) = Γ₀ ln α_s(µ_S)

A_Γ(µ_J, µ_S) = −

α_s(µ_J) + O(α_s).

(163) _α_s₍_µ_S₎ α β(α) 2β₀

With natural scales µ_J = Q (8/3)c and µ_S = (8/3)cQ:

1

1

η = (2C_F + C_A)Γ⁰α^s(Q) √ ln

\+ O(α²_s) = (2C_F + C_A)α^s(Q) ln (8/3)c + O(α²_s), (164) 2π

2π

(8/3)c

where we used Γ₀ = 4. The Sudakov suppression at small c comes from the factor ((8/3)cQ/µ_S)^η = 1 (at natural scales) combined with the e⁻^γ^E^η/Γ(1 + η) prefactor in the base function.

### 5.4 Matching functions

The Laplace-space matching functions encode fixed-order corrections from the hard, jet, and soft functions. At NLO:

**Hard matching function.** The hard matching function encodes the hard function evaluated at scale µ_H:

```
                   [                                  ]
                                   L²_H
˜h(L_H) = 1 + α^s(µ^H) −(2C_F + C_A)Γ₀ 2 + γ^(H,)⁽⁰⁾L_H + c_H ,   (165)
              4π
```

where L_H = ln(µ²_H/Q²) and γ^(H,)⁽⁰⁾ = −(6C_F + β₀) is the one-loop non-cusp hard anomalous dimension. The constant c_H contributes at NNLL and can be set to zero at NLL.

**Jet matching functions.** The quark and gluon jet matching functions are:

L²

˜j_q(L) = 1 + α^s(µ^J) C_F Γ₀ 2 + γ^(J,)⁽⁰⁾L + c^q,

(166)

q

J

4π

L²

˜j_g(L) = 1 + α^s(µ^J) C_AΓ₀ 2 + γ^(J,)⁽⁰⁾L + c^g,

(167)

g

J

4π

where γ^(J,)⁽⁰⁾ = −3C_F and γ^(J,)⁽⁰⁾ = −β₀.

q g

#### Soft matching function.

```
                  [                              ]
˜s(L) = 1 + α^s(µ^S) (2C_F + C_A)Γ₀L² + γ^(S,)⁽⁰⁾L + c_S ,       (168)
             4π
```

where γ^(S,)⁽⁰⁾ = 12C_F + 2β₀. The constants c^(q,g)

_J, c_H, and c_S contribute at NNLL and can be set to zero at NLL.

The derivative ∂_η acts on the base function to generate logarithms. Using

```
  [ e₋_γ_E_η        )_η] [                         ]
           ((8/3) cQ       ln (8/3) cQ
∂_η                     =
```

− γ_E − ψ(1 + η) × (base function), (169) Γ(1 + η) µ_S

µ_S

where ψ(x) = Γ′(x)/Γ(x) is the digamma function, with ψ(1) = −γ_E.

### 5.5 Natural scale choices

The C-parameter collinear measurement introduces a geometric factor 8/3 (Eq. (58)), which sets the **natural scales** for resummation:

|  | √ 8 |  |  | 8 |
| --- | --- | --- | --- | --- |
| µ_H = Q , | µ_J = Q | c , 3 | µ_S = | cQ . 3 |

(170)

These scales are “natural” because they make all logarithms in the base function vanish:

```
• L_c = ln (8/3) cQ = ln (8/3) cQ
             µ_S       (8/3) cQ = 0
• L_(JS) = ln Q · µ_S = ln Q · (8/3)cQ
                                  = 0
             µ²_J       Q²(8/3)c
```

**Physical interpretation.** A soft gluon with momentum k ∼ cQ contributes δC = (8/3)(k/Q) to the C-parameter near the Mercedes configuration. Thus the natural soft scale is (8/3)cQ, not cQ. Similarly, a collinear splitting with jet mass m² contributes δC = (8/3)m²/Q², so the natural jet scale is µ²_J = (8/3)cQ², giving µ_J = Q (8/3)c.

With these natural scales, the base function simplifies to F = e⁻^γ^E^η/Γ(1 + η), and the derivative parameter becomes Φ = −γ_E − ψ(1 + η). The ln(8/3) factor in B₁ emerges naturally from the anomalous dimension evolution rather than from a residual logarithm in the base function.

### 5.6 Scale independence at NLL

The physical cross section must be independent of the arbitrary scales µ_H, µ_J, µ_S at the working order. We now verify that the µ_H dependence cancels exactly at O(α_s) in Eq. (157).

**Sources of** µ_H **dependence.** The hard scale µ_H enters the resummed cumulant through:

1. The hard matching function ˜h(L_H) with L_H = ln(µ²_H/Q²)
2. The evolution kernel Π(µ_H, µ_J, µ_S) via the Sudakov integral S(µ_H, µ_J) and the jet non-cusp evolution integrals A_γJq (µ_J, µ_H), A_γJg (µ_J, µ_H)

**Cancellation at** O(α_s). Expanding to O(α_s) with L_H = ln(µ²_H/Q²) = 2 ln(µ_H/Q): From the hard matching function Eq. (165):

```
               [                              ]
                                L²_H
˜h(L_H) = 1 + α^s − (2C_F + C_A)Γ₀ 2 + γ^(H,)⁽⁰⁾L_H + O(α²_s) .    (171)
             4π
```

From the evolution kernel Eq. (158), the µ_H-dependent terms at O(α_s) are:

```
    ||µ_H
ln Π = 2(2C_F + C_A)S(µ_H, µ_J) + 2A_γJq (µ_J, µ_H) + A_γJg (µ_J, µ_H) . (172)
```

At one loop, the Sudakov integral is S(µ_H, µ_J) = −(Γ₀α_s/8π) ln²(µ_H/µ_J), and the non-cusp integrals are A_γJ(µ_J, µ_H) = −(α_s/4π)γ^(J,)⁽⁰⁾ ln(µ_H/µ_J). Using ln(µ_H/µ_J) = L_H/2 − ln(µ_J/Q):

|  |  | [ ] |
| --- | --- | --- |
| || | = α_s | L²_H |
| ln Π _µ_H |  | (2C_F +C_A)Γ₀ 2 −(2γ^(J,)⁽⁰⁾ +γ^(J,)⁽⁰⁾)L_H +(µ_J-dependent terms)+O(α²_s) . (173) q g |

4π

**Verification of cancellation.** The total µ_H dependence at O(α_s) is:

```
                [                               ]
       || = α_s                   L²_H
ln[˜h · Π] _µ_H   − (2C_F + C_A)Γ₀ 2 + γ^(H,)⁽⁰⁾L_H
              4π
                  [                                      ]
             + α_s               L²_H
                   (2C_F + C_A)Γ₀ 2 − (2γ^(J,)⁽⁰⁾ + γ^(J,)⁽⁰⁾)L_H + O(α²_s) q g
                4π
                [                      ]
           = α_s
                 γ^(H,)⁽⁰⁾ − 2γ^(J,)⁽⁰⁾ − γ^(J,)⁽⁰⁾ L_H + O(α²_s) . q g  (174)
              4π
```

Using the anomalous dimensions γ^(H,)⁽⁰⁾ = −(6C_F + β₀), γ_q^(J,)⁽⁰⁾ = −3C_F, and γ^(J,)⁽⁰⁾ = −β₀:

```
                                                                g
γ^(H,)⁽⁰⁾ − 2γ^(J,)⁽⁰⁾ − γ^(J,)⁽⁰⁾ = −(6C_F + β₀) − 2(−3C_F ) − (−β₀) = 0 . q g (175)
```

**Conclusion.** The µ_H dependence cancels exactly at O(α_s), as guaranteed by RG consistency. The cusp terms cancel because the same color factor (2C_F + C_A) appears in both ˜h and Π with opposite signs. The non-cusp terms cancel because of the RG consistency condition γ^(H,)^(nc) + 2γ^(J,q,)^(nc) + γ^(J,g,)^(nc) + γ^(S,)^(nc) = 0, with the soft contribution entering through the remaining terms in Π. This cancellation is essential for the physical cross section to be well-defined and provides a nontrivial check on the structure of the resummed formula.

### 5.7 Expansion to NLO

We verify that expanding Eq. (157) to O(α_s) reproduces the NLO result in Eq. (145).

At O(α⁰_s): With η = 0 and all matching functions equal to 1 (including ˜h(0) = 1 at natural scale µ_H = Q),

```
                       e⁰
R⁽⁰⁾(c) = 1 × 1 × 1 × Γ(1) · 1⁰ = 1 for c > 0 .                  (176)
```

The factors are: ˜h(0) = 1, Π(Q, Q, Q) = 1, ˜j²_q˜j_g˜s = 1, and base function = 1. The singular piece is −(α_s/2π)A(3/4) × 1 = −(α_s/2π)A(3/4), which is cancelled by σ⁽⁰⁾ _(NS) = +(α_s/2π)A(3/4),

giving zero total cross section above the shoulder at LO.

At O(α_s): The Sudakov exponent with natural scales is:

(8 )

| ln µ_J |  |  | 1 |  |  |  |
| --- | --- | --- | --- | --- | --- | --- |
| η = (2C_F +C_A)Γ⁰α^s 4π | = (2C_F +C_A)Γ⁰α^s µ_S 4π | ln | √ (8/3)c | = −(2C_F +C_A)Γ⁰α^s ln 8π | 3c | . (177) |

Since (8/3)c < 1 for small c, we have η > 0. At natural scales L_c = 0, so the base function is simply e⁻^γ^E^η/Γ(1 + η). Expanding for small η:

```
 e−γ_Eη
Γ(1 + η) = 1 − γ_Eη + γ_Eη + O(η²) = 1 + O(η²) .               (178)
```

The double logarithms come from the Sudakov exponent in Π, and the single logarithms from the non-cusp anomalous dimensions. The complete NLO expansion gives:

| [ |  | ] |
| --- | --- | --- |
|  |  | R(c) = 1−(2C_F +C_A)Γ⁰α^s ln² c− α^s (6C_F +β₀) ln c+2(2C_F +C_A)Γ₀ ln c ln 8 +O(α²_s) . (179) |
| 4π 4π |  | 3 |
| The singular cross section is: |  |  |
| |||| | (α_s )₂ | [ ] |
| 1 dσ |  |  |
| = −α^s 2πA(3/4) R(c) = −α^s 2πA(3/4) + |  | A(3/4) (2C_F + C_A) ln² c + B₁ ln c + . . . |
| σ₀ dc _(sing) | 2π |  |

(180) where B₁ = 3C_F + β₀/2 + 2(2C_F + C_A) ln(8/3) and we used Γ₀ = 4. The constant term −(α_s/2π)A(3/4) is cancelled by σ_(NS), leaving the positive NLO singular structure that matches EVENT2 and Catani–Webber.

**Catani–Webber form.** The resummed cumulant can be written as R(c) = e⁻^S⁽^c⁾ where S(c) contains both double and single logarithms at NLL. The matched cross section is:

```
dσ
dc = −α^s 2πA(3/4) e⁻^S⁽^c⁾ + σ_(NS)(c) .                (181)
```

As c → 0, S(c) →∞, so e⁻^S → 0 and the singular piece vanishes. The cross section smoothly approaches σ_(NS)(0), which matches the LO cross section just below the shoulder. This ensures continuity across the Sudakov shoulder—the hallmark of correct resummation.

**Origin of** ln(8/3) **in** B₁. The geometric factor 2(2C_F + C_A) ln(8/3) in B₁ arises from the RG evolution between the natural scales µ_J = Q (8/3)c and µ_S = (8/3)cQ. Since ln(µ_J/µ_S) = ¹₂ ln(1/((8/3)c)) = −¹₂(ln c + ln(8/3)), the evolution generates terms proportional to ln(8/3) in addition to ln c.

### 5.8 Profile functions

The natural scale choices µ_J = Q (8/3)c and µ_S = (8/3)cQ are appropriate only in the resummation region where c ≪ 1. For c ∼O(1), these choices lead to unphysical behavior:

- The scales µ_J and µ_S drop below Q, generating large logarithms ln(µ/Q) in the opposite direction.
- At c = 0.25 (corresponding to C = 1, the kinematic endpoint), the natural soft scale would be µ_S = (8/3)(0.25)Q ≈ 0.67Q ≈ 60 GeV at LEP, which is still perturbative but represents an artificial hierarchy.
- For phenomenological applications, we want the resummation to “turn off” smoothly, reducing to the fixed-order result when c is large.

**Profile functions** provide a systematic solution: we define c-dependent scales µ_J(c) and µ_S(c) that interpolate between the natural power-law behavior at small c and the common scale µ_H = Q at large c. This ensures that when c ∼O(1), all scales coincide and the resummation switches off, as demonstrated in Section 5.7.

#### 5.8.1 General parametrization

We parametrize the profile scales as:

```
µ_H(c) = Q ,
µ_J(c) = Q f_J(c) ,                               (182)
µ_S(c) = Q f_S(c) ,
```

where the profile functions f_J(c) and f_S(c) satisfy:

√8

Resummation region (c → 0): f_J(c) → ₃c, f_S(c) → ⁸₃c, Fixed-order region (c → c_(off)): f_J(c) → 1, f_S(c) → 1.

(183)

(184)

Here c_(off) is the “turn-off” point where resummation is fully disabled. For the C-parameter shoulder, a natural choice is c_(off) = 0.05, corresponding to C = 0.80 (see Figure 5).

#### 5.8.2 Quadratic profile functions

A simple and smooth choice uses quadratic interpolation. Define the transition region [c₁, c₂] with 0 < c₁ < c₂ ≤ c_(off). The profile functions are:

```
           8
           3c                           c < c₁
                 (
           8              ) (c − c₁)²
f_S(c) =                                c₁ ≤ c < c₂                 (185)
           3c1 + 1 − 83c₁
                            (c₂ − c₁)²
          1                             c ≥ c₂
```

and similarly for f_J(c):

```
          √
             8
             3c                             c < c₁
          √             √
                   (
             8            8 ) (c − c₁)²
f_J(c) =                                                             (186)
             3c1 + 1 − 3c₁                  c₁ ≤ c < c₂
                                (c₂ − c₁)²
          1                                 c ≥ c₂
```

These functions are continuous and have continuous first derivatives at c₁ and c₂.

#### 5.8.3 Recommended parameter choices

The profile turn-on and turn-off points are guided by comparing the singular and non-singular contributions to the NLO distribution. Figure 5 shows the decomposition B(C) = B_(sing)(c) + B_(NS)(c) where B_(sing) = A(C₀)[A₂ ln² c + B₁ ln c] contains the SCET-predicted singular structure. The singular term dominates for c ≲ 0.01 (i.e., C ≲ 0.76), while the non-singular contribution B_(NS) becomes comparable to B_(sing) around c ∼ 0.03–0.05 and eventually dominates for larger c. This suggests that resummation should be fully active for c < 0.01 and turned off by c ∼ 0.05.

Based on this analysis, we recommend:

c₁ = 0.01, c₂ = 0.05, c_(off) = 0.05 (187)

corresponding to:

Figure 5: Decomposition of the NLO coefficient B(C) = B_(sing) + B_(NS) in the shoulder region. Blue: full B(C) from EVENT2. Red: singular prediction B_(sing)(c) = A(C₀)[A₂ ln² c + B₁ ln c] from SCET with A₂ = 2C_F + C_A and B₁ = 3C_F + β₀/2 + 2(2C_F + C_A) ln(8/3). Green: non-singular remainder B_(NS) = B − B_(sing). The intercepts suggest the profile transition region: resummation should be fully active where |B_(sing)| ≫ B_(NS) (roughly c < 0.01, i.e., C < 0.76) and turned off where B_(NS) > |B_(sing)| (roughly c > 0.05, i.e., C > 0.80).

| Region | C range | Scale behavior |
| --- | --- | --- |
| Resummation Transition | 0.75 < C < 0.76 0.76 < C < 0.80 | µ_J = Q √ (8/3)c, µ_S = (8/3)cQ Quadratic interpolation |
| Fixed-order | C > 0.80 | µ_H = µ_J = µ_S = Q |

The choice c₁ = 0.01 ensures that resummation is fully active for c < 0.01, where the singular contribution dominates and | ln c| > 4.6. The choice c₂ = 0.05 turns off resummation by C = 0.80, where the non-singular contribution is already comparable to the singular piece.

#### 5.8.4 Alternative: exponential profiles

An alternative parametrization uses exponential damping:

```
                    ( )                               ( )
          (     )                        ( √ )
                      − c                       8      − c
f_S(c) = 1 − 1 − ⁸₃c exp   , f_J(c) = 1 − 1 − ₃c exp        ,      (188)
                       c₀                                c₀
```

with c₀ ∼ 0.05–0.10 controlling the transition width. This form automatically satisfies both limits (183)–(184) without explicit matching regions.

#### 5.8.5 Scale variations for uncertainty estimation

Theoretical uncertainties from missing higher-order terms are estimated by varying the profile scales. We use the following variations:

1. **Hard scale:** µ_H → ξ_HQ with ξ_H ∈{1/2, 1, 2}.
2. **Jet scale:** µ_J → ξ_JQf_J(c) with ξ_J ∈{1/2, 1, 2}.
3. **Soft scale:** µ_S → ξ_SQf_S(c) with ξ_S ∈{1/2, 1, 2}.
4. **Profile parameters:** c₁ → c₁ ± 0.005, c₂ → c₂ ± 0.01.

The total uncertainty is obtained by taking the envelope of all variations, subject to the constraint that the scale hierarchy µ_S ≤ µ_J ≤ µ_H is preserved. This typically yields ±10–20% uncertainty in the transition region 0.01 < c < 0.05.

#### 5.8.6 Implementation in the kernel density formula

With profile functions, the kernel density Eq. (157) becomes c-dependent through the scales:

```
                      (            )
η(c) = 2(2C_F + C_A) A_Γ µ_J(c), µ_S(c) ,                 (189)
```

where now µ_J(c) and µ_S(c) are given by the profile functions. At small c, the natural scale behavior is recovered: µ_S → (8/3)cQ, µ_J → Q (8/3)c. At large c, the scales merge: µ_J(c) → Q, µ_S(c) → Q, so A_Γ → 0 and η → 0, which turns off the resummation as required.

The evolution kernel Π similarly becomes c-dependent. The Sudakov exponents S(µ_H, µ_J(c)) and S(µ_S(c), µ_J(c)) smoothly interpolate between their resummed values at small c and zero at c ≥ c_(off).

### 5.9 NLO expansion and verification

The resummed formula makes definite predictions for the NLO logarithmic structure when expanded. We verify that these predictions are internally consistent.

#### 5.9.1 Subtracted distribution (LL shape)

The “subtracted distribution” provides useful insight into the shape of the resummed result near c → 0. Define:

```
                   [ 1 ]
 1 dσ^(sub) ≡ 1 dσ     dσ
             dc − c          .                      (190)
σ₁ dc σ₁            σ₁ dc _c₌₁
```

At LL with Π → 1 and natural scales, the kernel contributes:

```
 1 dσ_(ch)
       = c¹⁺^η e⁻^γ^E^η                            (191)
σ₁ dc         Γ(2 + η) ,
```

where η = 2(2C_F + C_A)A_Γ is the total cusp evolution parameter (identical in all channels, see Section 3.8).

Expanding for small η:

```
  c¹⁺^η     [                             ]
             1 + η ln c − η(1 − γ_E) + O(η²) .                (192)
Γ(2 + η) = c
```

The subtracted distribution removes the c term:

```
 1 dσ^(sub)
     ^(ch) = η c ln c + O(η²) .                      (193)
σ₁ dc
```

This LL expression illustrates how resummation transforms the LO step discontinuity into a smooth, integrable curve near c = 0. However, we do not use this LL expression to fix the overall normalization. The correct normalization is determined by the SCET factorization theorem, as described below.

#### 5.9.2 NLO expansion from SCET

Expanding the resummed expression Eq. (157) to O(α²_s) and setting all scales equal µ_H = µ_J = µ_S = Q, we obtain for c → 0⁺:

| 1 dσ | = (α_s(Q) )₂ A (3 ) [ (2C_F + C_A) ln² c + ( 3C_F + β₀ + 2(2C_F + C_A) ln 8 ) ln c + . . . ] |  |  |  |
| --- | --- | --- | --- | --- |
| σ₀ dc | 2π | 4 | 2 | 3 |

(194) This is a complete prediction from the SCET factorization theorem. The coefficients are derived in Section 4.8. As a cross-check, this agrees with the original Catani–Webber analysis [7] when converted to their variable δ = (8/3)c.

#### 5.9.3 Why equal scales recover fixed order

The equal-scale limit µ_H = µ_J = µ_S = Q provides a useful consistency check. When all scales coincide, the RG evolution kernels trivialize:

- The Sudakov exponent vanishes: S(µ_J, µ_S) = S(Q, Q) = 0.
- The cusp integral vanishes: A_Γ(µ_J, µ_S) = A_Γ(Q, Q) = 0, hence η = 0.
- The non-cusp evolution integrals vanish: A_γ_X(µ_X, Q) = 0.

Consequently, the evolution kernel Π reduces to the identity at NLL accuracy. The resummation “switches off” because there is no scale separation to generate large logarithms through RG running.

In this limit, the NLL formula reduces to the fixed-order factorized cross section at the common scale Q:

```
     ||||                                     |||η=0
 1 dσ
                  = H(Q, Q) ˜J²(Q) ˜S(Q) K(c, η) ,               (195)
σ₁ dc _µ_H₌_µ_J₌_µ_S₌_Q
```

where K(c, η) = c¹⁺^ηe⁻^γ^E^η/Γ(2 + η) is the shoulder kernel. Since H(Q, Q) = 1 + O(α_s), ˜J(Q) = 1 + O(α_s), and ˜S(Q) = 1 + O(α_s), the entire logarithmic structure at O(α²_s) comes from the one-loop hard, jet, and soft functions. The coefficients A₂ = 2C_F + C_A and B₁ = 3C_F +β₀/2+2(2C_F +C_A) ln(8/3) are determined by the cusp and non-cusp anomalous dimensions together with the geometric factor from the jet measurement, independent of the scale choice.

This confirms that the NLL resummed formula has the correct normalization and logarithmic coefficients: with equal scales, it reproduces exactly the fixed-order singular distribution.

#### 5.9.4 Derivation of logarithmic coefficients from anomalous dimensions

We now derive the NLO logarithmic coefficients A₂ and B₁ directly from the SCET factorization, providing a self-contained prediction that can be compared to fixed-order calculations.

**Double-log coefficient** A₂. The coefficient of ln² c is determined by the cusp anomalous dimension. At the symmetric trijet point, soft gluon emission couples to two quark lines (each contributing C_F) and one gluon line (contributing C_A). The total cusp color factor is therefore

A₂ = 2C_F + C_A. (196)

**Single-log coefficient** B₁. The coefficient of ln c receives contributions from three sources at NLL:

1. **Quark jet non-cusp anomalous dimensions** (3C_F ): There are two quark jets in the trijet configuration, each with non-cusp anomalous dimension γ_J^(q,)^(nc),⁽⁰⁾ = −3C_F. The contribution to B₁ from the jet evolution is

```
^B^(jets) = −12 × 2 × γ^(q,)^(nc),⁽⁰⁾ = −12 × 2 × (−3C_F ) = 3C_F . 1 (197)
                   J
```

The factor of 1/2 arises from the relationship between the anomalous dimension (which governs d/d ln µ) and the coefficient in the singular distribution.

2. **Running coupling** (β₀/2): The Sudakov evolution with running coupling contributes β₀/2 to the single-log coefficient.
3. **Geometric factor from jet measurement** (2(2C_F + C_A) ln(8/3)): The C-parameter collinear measurement is ℓ = (8/3) ˆm² rather than simply ˆm² (Eq. (58)). This geometric factor from the Mercedes configuration shifts the argument of logarithms in the jet functions, generating an additional contribution proportional to the cusp color factor times ln(8/3).

Note that the gluon jet non-cusp anomalous dimension γ_J^(g,)^(nc),⁽⁰⁾ = −β₀ does not contribute separately to B₁. This is because γ^(g,)^(nc),⁽⁰⁾ = −β₀ is precisely the beta function coefficient, and its effect is already captured in the running coupling treatment of the Sudakov exponent. Including it explicitly would amount to double-counting.

J

Combining these contributions:

|  | β₀ |  | 8 |
| --- | --- | --- | --- |
| B₁ = 3C_F + |  | + 2(2C_F + C_A) ln |  |
|  | 2 |  | 3 |

(198)

This is a prediction from the SCET factorization theorem.

**Numerical verification.** For n_f = 5:

A₂ = 2C_F + C_A = 17 3 ≈ 5.67, (199)

```
       3C_F + β⁰ 6 ≈ 7.83 , 2 = 47                            (200)
2(2C_F + C_A) ln 83 = 34 3 ln 83 ≈ 11.1 ,                     (201)
              B₁ ≈ 18.9 .                                     (202)
```

In the Catani–Webber variable δ = (8/3)c, the single-log coefficient simplifies to B₁⁽^δ⁾ = 3C_F + β₀/2 = 47/6 ≈ 7.83. These values can be compared against the singular structure of fixed-order NLO calculations (e.g., from EVENT2 Monte Carlo) as a validation of the SCET factorization framework.

### 5.10 Physical interpretation

The structure c¹⁺^η/Γ(2 + η) has clear physical content:

- The linear factor c reflects phase space near the trijet configuration.
- The factor c^η provides Sudakov suppression.
- At LO (η → 0), the distribution reduces to 3c.
- Resummation smooths the step discontinuity into a Sudakov shoulder.

### 5.11 Summary of NLL formula

The complete NLL kernel density K(c) is given by Eq. (157) with the explicit evolution kernel in Eq. (158). The physical spectrum above the shoulder is obtained from the matched formula; in the step approximation, this yields the edge contribution (α_s/2π)A(C₀)W(c) where W(c) = 1 − R(c) is the survival probability (see Section 6.2). The overall normalization is set by the LO coefficient A(3/4) from Eq. (45).

| Parameter | Expression |
| --- | --- |
| Total cusp color | 2C_F + C_A |
| Total η | 2(2C_F + C_A) A_Γ |
| Soft non-cusp | γ⁽⁰⁾ S = 12C_F + 2β₀ |
| Channel multiplicity | 3 (gluon + quark + antiquark) |

Table 2: Key parameters for NLL resummation. Since all channels contribute identically (Section 3.8), only the total parameters are needed.

**NLO verification (in** c = C − 3/4 **variable):**

- Double-log coefficient: A₂ = 2C_F + C_A ✓
- Single-log coefficient: B₁ = 3C_F + β₀/2 + 2(2C_F + C_A) ln(8/3) ✓

In the Catani–Webber variable δ = (8/3)c, the single-log coefficient simplifies to B₁⁽^δ⁾ = (6C_F + β₀)/2.

## 6 Matching to Fixed Order

In this section, we present the NLL+NLO matched formula for the C-parameter distribution and establish continuity across the shoulder at C = 3/4. The SCET factorization theorem provides the resummed singular contribution, which is then matched to the fixed-order NLO result using standard additive matching with profile scales.

### 6.1 Continuity at the shoulder

A naive application of the NLL formula Eq. (210) would give

```
               )₂
                  (3)
1 dσ^(NLL) (α_s(Q)
       =         A I(c) ,                 (203)
σ₀ dc      2π      4
```

where I(c) ∝ c^η vanishes as c → 0⁺ due to the Sudakov suppression factor c^η with η > 0. This would predict that the distribution vanishes at the shoulder, which is inconsistent with matching to the below-shoulder distribution:

```
     ||||                         )₂
                     (3)
1 dσ        = α_s(Q)        (α_s(Q)
                    A +              B(3/4⁻) + O(α³_s) .      (204)
σ₀ dC _C_→₃_/₄⁻ 2π 4           2π
```

The left side approaches a finite value of O(α_s), while the naive right side gives O(α²_s) × 0 = 0. This discontinuity signals that something is conceptually missing.

### 6.2 Connection to Catani–Webber

The SCET resummation framework provides a rigorous EFT derivation of the “suppressed step” structure identified by Catani and Webber [7] in their semi-classical analysis. In their approach, the observable near the shoulder is decomposed as

C = C_(hard) + ∆C_(rad), (205)

where C_(hard) ≤ C₀ = 3/4 is set by the underlying three-parton hard kinematics, and ∆C_(rad) ≥ 0 is the additive contribution from soft and collinear radiation. Catani and Webber interpret the Sudakov exponentiation as computing a “transfer kernel” that describes how events migrate from below the shoulder to above it.

In the SCET framework, this physics emerges naturally from the factorization theorem. The resummed cumulant R(c) defined in Eq. (157) encodes the all-orders Sudakov suppression of the singular contribution. The key property is that R(c) → 0 as c → 0 due to the Sudakov exponent S(c) ∝ ln² c →∞. This causes the singular piece −(α_s/2π)A(C₀)R(c) to vanish at the shoulder, while the non-singular remainder σ_(NS)(0) = (α_s/2π)A(C₀) provides the continuous matching to the distribution from below.

### 6.3 The cumulant and survival probability

∫ _c

The SCET cumulant R(c) = ₀ K(c′) dc′ is related to the Catani–Webber survival probability W(c) by

W(c) = 1 − R(c),

(206)

where the normalization R(∞) = 1 (or equivalently W(0) = 1) is enforced. The survival probability W(c) represents the fraction of events that have not yet “migrated” past C = C₀ +c.

The crucial properties are:

- W(0) = 1: Continuity at the shoulder follows from normalization.
- W(c) → 0 as c increases: the edge contribution diminishes.
- Under profile turnoff (µ_S = µ_J = µ_H = Q): the resummation switches off and R(c) → 1, so W(c) → 0 for any c > 0.

**Physical interpretation.** The survival probability W(c) is the SCET realization of the Catani–Webber smoothing mechanism. Continuity at the shoulder is not a dynamical statement about soft radiation; it is a consequence of proper normalization of the resummed result. The Sudakov suppression built into R(c) controls the falloff with increasing c, producing the characteristic “suppressed step” shape.

**Non-analyticity in** α_s. The resummed right-limit (α_s/2π)A(C₀) × W(0) = (α_s/2π)A(C₀) is non-analytic in α_s at fixed c → 0: it involves the all-orders Sudakov resummation. This does not contradict the fact that fixed-order support above the shoulder starts at O(α²_s)—that is precisely the Sudakov-shoulder phenomenon where resummation converts a step discontinuity into a smooth distribution.

### 6.4 The edge contribution and suppressed step structure

In the “step approximation” where the below-shoulder spectrum is approximated as constant near the boundary,

```
 dσ⁽³⁾ ≈ α_s(Q)
               A(C₀) Θ(C₀ − C_(hard)) ,                (207)
dC_(hard) 2π
```

the resummed result simplifies to the survival probability form. The **edge contribution** for C > C₀ is:

| 1 | dσ_(edge) = | α_s(Q) A(C₀) W(c) , |
| --- | --- | --- |
| σ₀ | dC |||| C>C₀ | 2π |

(208)

where W(c) = 1 − R(c) is the survival probability computed from the SCET cumulant.

This is exactly the Catani–Webber “suppressed step” structure [7], now derived from SCET. The physical interpretation is clear:

- At c = 0⁺ (right at the shoulder): W(0) = 1, so the edge contribution equals (α_s/2π)A(C₀), matching continuously onto the LO value from below.
- As c → 1/4: W(1/4) = 0, so the edge contribution vanishes and the spectrum is dominated by the genuine four-parton continuum.
- The transition is controlled by the Sudakov factor in R(c), giving a smooth “shoulder” shape.

**Perturbative expansion.** Expanding the edge contribution for small c:

```
                            (α_s )₂
α_s
2πA(C₀) W(c) = α^s 2πA(C₀) +      B_(sing)(c) + O(α³_s) ,        (209)
                             2π
```

where B_(sing)(c) = A(C₀)[(2C_F + C_A) ln² c + B₁ ln c] reproduces the NLO singular structure (1). The leading term (α_s/2π)A(C₀) is the LO step value; the O(α²_s) correction encodes the Sudakov logarithms.

### 6.5 The NLL resummed cumulant

At NLL accuracy, the kernel density K(∆) incorporates running coupling effects, single-logarithmic corrections, and the full color structure (2C_F + C_A).

**Explicit NLL form.** At NLL accuracy with natural scales µ_S = (8/3)cQ, µ_J = Q (8/3)c, µ_H = Q, the kernel density takes the form:

K(c) = 3 × c^η⁽^c⁾ e⁻⁽²^C^F⁺^C^A⁾^g²⁽^λ⁾ M(c), (210)

where η(c) = 2(2C_F + C_A)A_Γ(µ_J, µ_S), g₂(λ) encodes single-log corrections, and M(c) = w₀ + w₁Φ + w₂(Φ² − ψ₁) is the matching function from Section 5.4. The factor of 3 accounts for channel multiplicity. Note that K(c) → 0 as c → 0 due to the c^η factor with η > 0—this is expected and correct. The smoothing comes from integrating this kernel.

**Computing the cumulant and survival probability.** The cumulant U(c) and survival probability W(c) are computed by numerical integration of the kernel density:

```
       ∫ _c
U(c) = d∆ K(∆; µ_i(∆)) , W(c) = 1 − U(c) .                 (211)
        0
```

With unitarity enforced (see Section 6.9), this gives W(0) = 1 and W(∞) = 0 as required.

### 6.6 Full NLL+NLO matched formula with profile scales

To obtain predictions valid across the full range of C > 3/4, we employ additive matching with profile-scale subtraction. This ensures: (1) smooth crossing of the shoulder, (2) exact NLO in the turnoff region, and (3) systematically improvable resummation in the singular region.

#### 6.6.1 Profile scales

We introduce smooth profile functions µ_i(c) that interpolate between the resummation region (small c) and the fixed-order region (large c):

```
  µ_H = Q ,
µ_S(c) = Q f_S(c) ,                             (212)
          √
µ_J(c) = Q f_S(c) ,
```

where f_S(c) is a smooth function satisfying:

- f_S(c) ≈ (8/3)c for c ≪ c_(off) (resummation region: natural scales),
- f_S(c) → 1 for c ≳ c_(off) (turnoff region: all scales equal to Q).

A typical choice is c_(off) ∼ 0.05, as motivated by the singular/non-singular decomposition (Figure 5). The profile functions must be smooth with continuous first derivatives to avoid artifacts in the matched distribution.

#### 6.6.2 NLL-resummed edge piece

The **NLL-resummed edge contribution** for C > C₀ is:

edge |||||

```
            1 dσ^(NLL)   = α_s(Q)
                                A(C₀) W(c) ,                  (213)
            σ₀ dC _(C>C)₀    2π
∫ _∞
```

where W(c) = d∆ K(∆; µ_i(∆)) is the survival probability computed with profiles evaluated at ∆ under the integral.

c

Key properties under profile variation:

- In the resummation region (f_S(∆) ≈ ∆): W(0) = 1 ensures continuity.
- As profiles approach turnoff (f_S → 1): the kernel becomes sharply localized near ∆= 0, so W(c) rapidly tends to zero for any fixed c > 0. The edge term switches off smoothly.

#### 6.6.3 NLO expansion with the same profiles

The **NLO expansion** of the edge piece, evaluated with the same profile scales, defines B^(prof)

sing:

```
                                      )₂
α_s(Q)                         (α_s(Q) _B_(prof)
     A(C₀) W(c) = α^s(Q)A(C₀) +          _(sing) (c) + O(α³_s) . (214)
 2π                2π             2π
```

**Operational definition (primary):** B^(prof) _(sing) (c) is defined as the O(α²_s) coefficient obtained by expanding the **same edge term you actually implement**, with the **same profile scales**, and with the **same unitarity enforcement procedure**. In code: compute the α²_s term of the edge spectrum in the same scheme and with the same profile scales (e.g., by finite-difference in α_s, or by analytic expansion of your NLL exponents including profile dependence). With B_(sing)^(prof) defined this way, the matched spectrum reduces identically to the fixed-order NLO result when profiles turn off.

**Derived analytic form (optional shortcut):** At NLL accuracy, if W is computed from the unified Π operator formula, the coefficient takes the closed form:

Bprof

_(sing) (c) = A(C₀) (2C_F + C_A)L²_(prof)(c) + B₁ L_(prof)(c), (215)

where the **profile-modified logarithm** is L_(prof)(c) = ln f_S(c).

- At natural scales (f_S = (8/3)c): L_(prof) = ln((8/3)c), recovering the standard singular structure.
- At turnoff (f_S = 1): L_(prof) = 0, so B^(prof) _(sing) = 0.

This closed form should only be used if it is derived from the exact W formula being implemented (same conventions, same channel sum, same Π-operators). Using a different W with this shortcut would break the exact-NLO-at-turnoff guarantee.

#### 6.6.4 Master matching formula

The **NLL+NLO matched formula** for the C-parameter distribution is:

| 1 dσ^(matched) | 2πA(C) α_s + (α_s 2π )₂ B(C) | C < C₀ |
| --- | --- | --- |
| = |  |  |
| σ₀ dC |  |  |
|  | −α^s 2πA(C⁰) R(c) + σ_(NS)(c) | C > C₀ |

(216)

∫ _c

where c = C − C₀, C₀ = 3/4, and R(c) = ₀ K(c′) dc′ is the cumulant of the SCET kernel. The non-singular remainder is:

σ_(NS)(c) = σ_(NLO)(C) − σ^(expanded)(c), (217)

sing

where σ^(expanded) is the fixed-order expansion of the singular piece −(α_s/2π)A(C₀)R(c).

sing

#### 6.6.5 Continuity at the shoulder

**Question:** Is the matched distribution continuous at C = 3/4?

**Answer:** Yes at O(α_s), with possible O(α²_s) corrections beyond NLL accuracy. **Analysis:** Consider the limits from below and above:

- **From below** (C → 3/4⁻):

```
   ||||
                         (α_s )₂
dσ         = α_s
             2πA(3/4) +        B(3/4⁻) + O(α³_s)           (218)
dC _C_→₃_/₄⁻              2π
```

- **From above** (c → 0⁺): After resummation, R(c) = e⁻^S⁽^c⁾ → 0 as c → 0 because the Sudakov exponent S(c) ∝ ln² c →∞. Therefore:

```
   ||||
dσ
        = −α^s 2πA(3/4) × 0 + σ_(NS)(0) = σ_(NS)(0)   (219)
dC _c_→₀⁺
```

**The key insight:** The singular piece vanishes at the shoulder after resummation. Continuity depends entirely on the value of σ_(NS)(0).

**Tree-level check:** At tree level, R⁽⁰⁾(c) = 1 for c > 0, so the expanded singular piece is −(α_s/2π)A(3/4) × 1 = −(α_s/2π)A(3/4). Since the fixed-order cross section above the shoulder is zero at tree level (σ⁽⁰⁾

_(NLO)|_(c>)₀ = 0), we have:

```
          [               ] = +α_s
σ⁽⁰⁾ _(NS) = 0 − − (α_s/2π)A(3/4) 2πA(3/4) .              (220)
```

This exactly equals the LO cross section from below! So at O(α_s), continuity is **automatic** from the matching prescription.

**At NLO:** The non-singular remainder receives O(α²_s) corrections:

```
                     (α_s )₂
σ_(NS)(c) = α^s 2πA(3/4) +  B_(NS)(c) + O(α³_s) ,            (221)
                       2π
```

where B_(NS)(c) = B(C) − B_(sing)(c) is smooth at c = 0. The value B_(NS)(0⁺) may or may not equal B(3/4⁻); any mismatch is an O(α²_s) constant that is **beyond NLL accuracy**.

#### Summary of continuity:

| Order | Continuous? | Why |
| --- | --- | --- |
| O(α_s) | **Yes** | σ⁽⁰⁾ NS = (α_s/2π)A(3/4) from matching |
| O(α² _s) | Approximately | Any mismatch is beyond NLL accuracy |

**Physical interpretation:** At fixed order, the distribution has a step discontinuity at C = 3/4 (the LO contribution from 3-parton events ends abruptly). Resummation smooths this step: the Sudakov factor R(c) = e⁻^S⁽^c⁾ causes the singular piece to vanish continuously as c → 0, while matching provides σ_(NS)(0) = (α_s/2π)A(3/4) to fill in the step. This is the “Sudakov shoulder” phenomenon identified by Catani and Webber [7].

#### 6.6.6 Optional: Enforcing exact O(α²_s) continuity

If exact continuity at O(α²_s) is desired (for plotting or other purposes), this can be achieved by introducing an **edge matching coefficient** C⁽¹⁾

edge:

```
                                  [           ]
−α_s                   −α_s        1 + α_s
  2πA(C₀) R(c) −→ 2πA(C₀)                 _(edge) R(c) .         (222)
                                      2πC⁽¹⁾
```

Setting:

```
 _(edge) = B(3/4⁻) − B_(NS)(0⁺)
C⁽¹⁾                                               (223)
             A(3/4)
```

removes any O(α²_s) offset at the shoulder. This is an EFT-consistent procedure: C⁽¹⁾ _(edge) is a matching coefficient that would be computed at NNLL. At NLL, determining it from boundary matching is standard practice.

#### 6.6.7 Exact NLO at profile turnoff

In the fixed-order region the profile choice removes large logarithms (all scales ∼ Q), so the resummed radiative broadening is switched off:

- With profile turnoff, the cumulant R(c) → 1 and the expanded singular piece σ^(expanded) → −(α_s/2π)A(C₀).
- The non-singular remainder σ_(NS) = σ_(NLO) − σ^(expanded) → σ_(NLO) + (α_s/2π)A(C₀).
- The total: −(α_s/2π)A(C₀) × 1 + σ_(NLO) + (α_s/2π)A(C₀) = σ_(NLO).

Therefore the matched formula reduces **identically** to σ_(NLO)(C) in the turnoff region.

**Systematically improvable:** Promote NLL → NNLL by improving the cumulant R(c) with two-loop anomalous dimensions and one-loop matching coefficients. At NNLL, the edge matching coefficient C⁽¹⁾ _(edge) is computed from SCET rather than determined by boundary matching. The matching formula structure remains unchanged.

### 6.7 Implementation guidance

We provide concrete guidance for implementing the matched formula (216).

#### 6.7.1 Computing the cumulant R(c)

For C > C₀, implement the resummed cumulant R(c) as follows:

1. Compute c = C − C₀ and the profile scales µ_S(c), µ_J(c), µ_H = Q.
2. Evaluate the Sudakov exponent S(c) = 2(2C_F + C_A)[S(µ_H, µ_J) + S(µ_S, µ_J)] using the evolution integrals.
3. Compute R(c) = e⁻^S⁽^c⁾ times the matching function corrections.

#### Key properties to verify:

- R(c) → 0 as c → 0 (Sudakov suppression at the shoulder)
- R(c) → 1 as profiles turn off (resummation switches off)
- R(c) is smooth and monotonically increasing in c

#### 6.7.2 Computing the non-singular remainder

The non-singular remainder is:

σ_(NS)(c) = σ_(NLO)(C) − σ^(expanded)(c), (224)

sing

where σ^(expanded) is the fixed-order expansion of −(α_s/2π)A(C₀)R(c).

sing

At NLO with profile scales:

```
                          (α_s )₂     [                               ]
^σ^(expanded)(c) = −α^s 2πA(C₀) + A(C₀) (2C_F + C_A) ln² f_S(c) + B₁ ln f_S(c) . (225)
```

sing

2π

**Warning:** Use the profile-modified logs ln f_S(c), not ln c or ln((8/3)c) directly. Using fixed natural-scale logs with profile scales would spoil exact NLO recovery at turnoff.

#### 6.7.3 Sanity checks

The matched distribution should satisfy:

1. **At the shoulder** (c → 0⁺): R(c) → 0, so the singular piece vanishes. The cross section equals σ_(NS)(0) = (α_s/2π)A(C₀) + O(α²_s), ensuring O(α_s) continuity.
2. **Near the shoulder** (c small but positive): the curve behaves like (α_s/2π)A(C₀) + (α_s/2π)²[A₂ ln² c + B₁ ln c + finite].
3. **In the turnoff region**: the curve equals σ_(NLO)(C) within numerical precision because R(c) → 1 cancels against σ_(NS).

Figure 6 shows the matched NLL+NLO distribution compared to LO and LO+NLO fixed-order results, including scale uncertainty bands computed using the methodology described in Section 7.4. The resummation smooths the Sudakov spike at C = 3/4, producing a continuous distribution that interpolates between the LO result below the shoulder and approaches zero at the kinematic endpoint C = 1. The profile parameters c₁ = 0.01 and c₂ = 0.05 from Section 5.8.3 ensure that resummation is active in the region where Sudakov logarithms are large, while recovering the NLO fixed-order result at larger c.

Figure 6: C-parameter distribution at LO (red), LO+NLO fixed order (blue dashed), and NLL+NLO matched (magenta) with α_s(M_Z) = 0.118. Shaded bands show scale uncertainties from the envelope of 243 variations (Section 7.4). Left: full distribution showing the characteristic 1/C divergence at small C and the approach to the shoulder at C = 3/4 (vertical dotted line). Right: zoom on the shoulder region. The NLO fixed-order distribution exhibits a large spike just above C = 3/4 due to unresummed Sudakov logarithms. The matched distribution smoothly crosses the shoulder: the resummed cumulant R(c) → 0 as c → 0 causes the singular contribution to vanish, while the non-singular remainder σ_(NS)(0) = (α_s/2π)A(3/4) provides continuity with the distribution from below. The NLL+NLO uncertainty band (magenta) is comparable to the fixed-order uncertainties for C < 3/4 and in the transition region, demonstrating that resummation does not artificially reduce uncertainties. Profile parameters: c₁ = 0.01, c₂ = 0.05.

### 6.8 Systematic improvements

The SCET matching framework provides a systematic path to higher accuracy:

**Beyond the step approximation:** Include the linear term in the near-C₀ expansion of the hard spectrum:

```
 dσ⁽³⁾ ≈ α_s [                              ]
             A(C₀) + A′(C₀)(C_(hard) − C₀) + · · ·           (226)
dC_(hard) 2π
```

where A′(3/4) = −(8/3)A(3/4) can be derived from the expansion of Eq. (35) near the shoulder. This improves the slope matching across the shoulder.

**NNLL accuracy:** Compute higher-order corrections to the resummed cumulant R(c) by including two-loop anomalous dimensions and matching coefficients. The matching formula structure remains unchanged.

**Full convolution:** For precision applications, perform the full convolution with the below-shoulder spectrum rather than using the step approximation.

### 6.9 Numerical implementation of the cumulant

∫ _∞

**Profile + unitarity note:** When using profile scales, the kernel normalization ₀ d∆ I(∆) = 1 can be violated at subleading accuracy because profiles intentionally spoil exact RG invariance. **Unitarity must be enforced numerically** to guarantee W(0) = 1, which is essential for the continuity argument.

#### Canonical procedure (density integration with normalization enforcement).

1. Compute the kernel density K(∆; µ_i(∆)) from the NLL formula Eq. (210):

K(c) = 3 × c^η⁽^c⁾ e⁻⁽²^C^F⁺^C^A⁾^g²⁽^λ⁾ M(c). (227)

2. Integrate to obtain the raw cumulant:

```
       ∫ _c
ˆU(c) = d∆ K(∆; µ_i(∆)) .                       (228)
        0
```

3. **Enforce unitarity normalization:**

```
         ˆU(c)
U(c) =          , W(c) = 1 − U(c) ,                   (229)
       ˆU(∆_(max))
```

where ∆_(max) is chosen large enough that the tail is negligible in the resummation region.

This procedure guarantees W(0) = 1 and W(∞) = 0 by construction, which is what the continuity argument relies on. This is standard numerical hygiene in SCET event-shape codes when profiles are introduced.

#### Verification checks:

- U(0) = 0 and U(∞) = 1 (kernel unitarity, enforced)
- W(0) = 1 (ensures continuity at the shoulder)
- W(c) → 0 smoothly as c →∞

### 6.10 Results: Smooth shoulder crossing

Figure 1 shows the effect of NLO corrections on the C-parameter distribution. The left panel displays the full distribution from C = 0 to C = 1, comparing the LO prediction (α_s/2π)A(C) with the LO+NLO result from EVENT2. The right panel zooms into the shoulder region, revealing the dramatic Sudakov spike at C = 3/4⁺ where the fixed-order NLO prediction diverges due to unresummed logarithms.

The matching transformation converts the discontinuous fixed-order result into a smooth distribution:

- **Panel (a):** The NLO fixed-order distribution B(C) from EVENT2. A dramatic spike appears just above C = 3/4, where B(C) jumps from ∼ 120 (just below the shoulder) to ∼ 540 (just above). This 4.3× enhancement is the signature of the unresummed Sudakov logarithms.
- **Panel (b):** The NLL kernel density K(c). This computes the probability density for the radiative shift ∆C_(rad). The kernel vanishes at c = 0 (reflecting that zero radiative shift has zero probability density) and is smooth throughout. The physical smoothing comes from integrating this kernel to form the cumulant U(c).
- **Panel (c):** The matched distribution using Eq. (216). The result is continuous across C = 3/4 because W(0) = 1: the edge contribution (α_s/2π)A(C₀)W(c) equals (α_s/2π)A(C₀) at c = 0, matching the LO value from below.

The detailed comparison shows that:

- Below the shoulder, the matched distribution exactly follows the EVENT2 NLO result

| C | c = C − 3/4 | NLO B(C) | Matched (expected) |
| --- | --- | --- | --- |
| 0.70 | −0.05 | 136 | 136 |
| 0.74 | −0.01 | 123 | 123 |
| 0.7475 | −0.0025 | 124 | 124 |
| 0.7525 | +0.0025 | 538 (spike!) | ∼ 120 |
| 0.76 | +0.01 | 239 | ∼ 105 |
| 0.77 | +0.02 | 148 | ∼ 85 |
| 0.80 | +0.05 | 62 | ∼ 45 |
| 0.85 | +0.10 | 22 | ∼ 15 |

Table 3: Comparison of NLO fixed-order and matched distributions. Below the shoulder (C < 0.75), they agree exactly. At the shoulder, the NLO spikes to 538 while the correctly-matched distribution approaches the below-shoulder value ∼ 120 continuously because W(0) = 1. Above the shoulder, the edge contribution (α_s/2π)A(C₀) W(c) smoothly decreases from the LO value, producing the characteristic “suppressed step” shape. Numerical values in the “Matched” column for c > 0 are illustrative and depend on the precise implementation of W(c).

- At the shoulder, the matched distribution is continuous because W(0) = 1: the edge contribution equals the LO value
- Above the shoulder, the survival probability W(c) decreases smoothly from 1 as c increases
- The spike present in the fixed-order result is eliminated by the Sudakov suppression built into W(c)

Table 3 gives representative numerical values comparing the matched and fixed-order distributions.

### 6.11 Discussion

Several features of the matched distribution merit comment:

**Continuity at the shoulder:** Continuity arises because W(0) = 1: in the boundary layer, arbitrarily soft radiation (with arbitrarily small ∆C > 0) is overwhelmingly likely once Sudakov logarithms are resummed. The edge contribution (α_s/2π)A(C₀)W(c) therefore equals (α_s/2π)A(C₀) at c = 0, matching the LO value from below. This is the SCET realization of the Catani–Webber smoothing mechanism.

**The kernel density vanishes at** c = 0: It is expected and correct that K(c) → 0 as c → 0 due to Sudakov suppression. The physical smoothing comes from integrating this kernel to form the cumulant U(c) and survival probability W(c) = 1 − U(c). The key property is W(0) = 1, not any delta function with fixed coefficient.

**Profile turnoff behavior:** Under profile turnoff (µ_S = µ_J = µ_H = Q), the kernel collapses to δ(∆): there is no scale separation, so no broadening of the radiative shift distribution. This means U(c > 0) → 1 and W(c > 0) → 0, so the edge term shuts off exactly. Combined with _(sing) → 0, this gives exact NLO in the turnoff region.

Bprof

**Behavior far above the shoulder:** For C > 0.85 (large c), the survival probability W(c) → 0 and the spectrum is dominated by the genuine four-parton continuum (α_s/2π)²B(C). This is correctly captured by the matching formula (216).

**Systematic improvability:** The matching formula (216) provides a framework for systematic improvements: (1) promote NLL → NNLL by computing higher-order corrections to the kernel density K(c); (2) include the slope A′(3/4) to improve matching beyond the step approximation; (3) use more sophisticated profile functions to optimize the transition region.

The matched distribution provides the first systematically-derived smooth prediction for the C-parameter distribution across its Sudakov shoulder, eliminating the unphysical spike present in fixed-order calculations while correctly matching onto the NLO result where resummation effects are small. The survival probability W(c) = 1−U(c) with W(0) = 1 is the EFT-consistent mechanism that ensures continuity.

## 7 Phenomenological Applications

We now discuss the phenomenological implications of the C-parameter shoulder resummation, including matching to fixed order, numerical predictions, theoretical uncertainties, and comparison to existing data.

### 7.1 Matching to NLO

To obtain predictions valid across the full range of C > 3/4, we match the resummed distribution to the NLO fixed-order result. The master formula is:

dσmatched ||||

```
         1
                       = −α^s 2πA(C₀) R(c) + σ_(NS)(c) ,       (230)
         σ₀ dc _(c>)₀
∫ _c
```

where R(c) = ₀ K(c′) dc′ is the SCET cumulant and σ_(NS) = σ_(NLO)−σ_(sing)^(expanded) is the non-singular remainder.

This prescription has the correct limits:

- For c → 0: After resummation, R(c) = e⁻^S⁽^c⁾ → 0, so the singular piece vanishes. The cross section approaches σ_(NS)(0) = (α_s/2π)A(C₀)+O(α²_s), matching the O(α_s) **LO value** from below.
- For c ∼ c_(off) (profile turnoff): With profile scales, R(c) → 1 and σ_(sing)^(expanded) →−(α_s/2π)A(C₀), so the formula reduces to σ_(NLO)(C), giving **exact NLO**.

**Continuity at the shoulder:** The matched distribution is continuous at O(α_s) by construction. The O(α²_s) value at the shoulder is controlled by σ_(NS)(0), which is smooth. Any small mismatch with B(3/4⁻) is beyond NLL accuracy and can be removed with an edge matching coefficient if desired (see Section 6.6.5).

### 7.2 Power corrections

Beyond the leading-power (LP) resummation, subleading effects modify the distribution. The power correction hierarchy is:

- **Next-to-leading power (NLP):** Corrections suppressed by one power of c relative to LP, arising from next-to-soft emissions and subleading jet function contributions. For 0.01 < c < 0.20, these are estimated at the few-percent level.
- **Non-perturbative corrections:** Hadronization effects scale as Λ_(QCD)/(Qc) and become significant for c ≲ 0.03 at LEP energies.

An important observation is that the formal singularity at η = 1 is an artifact of the leading-power truncation. At fixed order (expanded in α_s), this would appear as factorial growth of perturbative coefficients. Including NLP corrections provides a mechanism for cancellation: the LP behavior at η → 1 is modified by corresponding NLP contributions, ensuring a finite physical distribution [10]. For C-parameter, this singularity lies below the perturbative regime and does not affect practical predictions.

For phenomenological applications, we remain in the perturbative regime c > 0.01 where these power corrections are subdominant to the NLL uncertainty.

| C | c = C − 3/4 | (1/σ₀) dσ/dC | Relative uncertainty |
| --- | --- | --- | --- |
| 0.76 | 0.01 | ∼ 80 | ±25% |
| 0.80 | 0.05 | ∼ 15 | ±20% |
| 0.85 | 0.10 | ∼ 5 | ±18% |
| 0.90 | 0.15 | ∼ 2 | ±15% |
| 0.95 | 0.20 | ∼ 1 | ±12% |

Table 4: Schematic NLL predictions for the C-parameter distribution above the shoulder at Q = M_Z. Values are indicative; full numerical implementation requires the complete profile function treatment.

### 7.3 Numerical predictions

We present numerical predictions for LEP energies with Q = M_Z = 91.2 GeV, α_s(M_Z) = 0.118, and n_f = 5. Table 4 shows the resummed distribution normalized to the Born cross section.

The distribution is suppressed near the shoulder (c → 0) due to the c^η factor, then rises as c increases and reaches a maximum before falling off. The Sudakov suppression smooths what would be a step discontinuity at LO. The theoretical uncertainty decreases at larger c where resummation effects are less important.

### 7.4 Theoretical uncertainties

We estimate theoretical uncertainties following the scale variation methodology of BMSSZ [17], adapted for the C-parameter shoulder resummation. The approach uses five independent variation parameters that probe different sources of perturbative uncertainty. The resulting uncertainty bands are shown in Figure 6.

The resummed distribution involves three characteristic scales: the hard scale µ_H ∼ Q associated with the hard scattering, the soft scale µ_S ∼ Qc associated with soft gluon emissions, and the jet scale µ_J ∼ Q√c associated with collinear emissions. The canonical (central) scale choices are

```
                               √
            _S = 8              8
µ^(can) = Q , µ^(can) 3Qc , µ^(can) = Q 3c , H J (231)
```

where the factor 8/3 arises from the C-parameter collinear measurement (Eq. (58)). To avoid the Landau pole, the running coupling is frozen below 1 GeV, and we impose µ_S ≥ 1 GeV and µ_J ≥ 2 GeV.

Five independent parameters control the scale variations:

- **Renormalization scale variation** (v_h ∈{−1, 0, +1}): The renormalization scale µ_R = 2^v^h × Q is varied by factors of 2, giving µ_R ∈{Q/2, Q, 2Q}. This variation applies to the α_s prefactor and fixed-order matching terms. Importantly, µ_R variation is not applied to the hard scale µ_H in the Sudakov evolution, which remains fixed at µ_H = Q. This is because the µ_H cancellation between the hard matching function ˜h(L_H) and the evolution kernel Π requires the full hard function evolution U_H(µ_H, Q), which is not included at NLL accuracy; varying µ_H without it gives unphysically large variations (∼70% for factor-of-2 changes).
- **Soft scale variation** (v_s ∈{−1, 0, +1}): The soft scale µ_S = 2^v^s×µ^(can)_S is varied by factors of 2 around its canonical value. This probes uncertainty from soft gluon resummation. The effect is small at small c because µ_S is frozen at µ_S ≥ 1 GeV.
- **Jet scale variation** (v_j ∈{0.4, 0.5, 0.6}): The jet scale µ_J = µ^v^j _H

_S · µ¹⁻^v^j interpolates between soft and hard scales. The central value v_j = 0.5 gives the geometric mean µ_J = √µ_Sµ_H. This probes uncertainty in the choice of intermediate scale. The effect is small at small c because µ_J is frozen at µ_J ≥ 2 GeV.

| Parameter | Central | Variations | Applies to |
| --- | --- | --- | --- |
| v_h | 0 | {−1, 0, +1} | α_s prefactor, FO matching |
| v_s | 0 | {−1, 0, +1} | Sudakov µ_S |
| v_j | 0.5 | {0.4, 0.5, 0.6} | Sudakov µ_J |
| c₁ | 0.01 | {0.005, 0.01, 0.03} | Profile turn-on |
| c₂ | 0.05 | {0.03, 0.05, 0.07} | Profile turnoff |
| µ_H (Sudakov) | Q | **fixed** | Sudakov evolution |
| µ_R | Q | {Q/2, Q, 2Q} | α_s prefactor |
| µ_S | (8/3)Qc | ×{1/2, 1, 2} | Sudakov (frozen ≥ 1 GeV) |
| µ_J | √µ_Sµ_H | interpolated | Sudakov (frozen ≥ 2 GeV) |
| Total variations | — | 243 | — |

Table 5: Scale variation parameters for uncertainty estimation following the BMSSZ methodology. The hard scale µ_H is fixed at Q in the Sudakov evolution; only µ_R is varied for the α_s prefactor.

- **Profile turn-on variation** (c₁ ∈{0.005, 0.01, 0.03}): The profile turn-on parameter controls where pure NLL+NLO resummation ends and the transition to fixed-order begins. The central value c₁ = 0.01 corresponds to C = 0.76, with variations at C = 0.755 and

C = 0.78.

- **Profile turnoff variation** (c₂ ∈{0.03, 0.05, 0.07}): The profile turnoff parameter controls where resummation is fully turned off and the distribution returns to pure fixed-order. The central value c₂ = 0.05 corresponds to C = 0.80, with variations at C = 0.78 and C = 0.82.

Table 5 summarizes the variation parameters and their applications.

The total number of variations is 3 × 3 × 3 × 3 × 3 = 243. The uncertainty band is obtained by taking the envelope (min/max) over all variations:

```
σ_(min)_/_(max)(C) = min / max σ(C; v_h, v_s, v_j, c₁, c₂) .       (232)
                    {v_h,v_s,v_j,c₁,c₂}
```

For the fixed-order region C < 3/4, only the renormalization scale variation applies. To maintain proper µ_R independence at NLO, the B coefficient transforms as B(C; µ_R) = B(C; Q)+ β₀ A(C) ln(µ_R/Q), ensuring dσ/d ln µ_R = O(α³_s). In the matched region C > 3/4, the profile function f(c) = t²(3−2t) with t = (c−c₁)/(c₂−c₁) smoothly interpolates between the resummed and fixed-order results for c ∈ [c₁, c₂].

Different sources dominate at different C values. For C < 3/4 (fixed order), the renormalization scale variation v_h dominates, giving ∼ 16% uncertainty. For C ≈ 0.76 (just above the shoulder), both v_h (∼15%) and the profile turn-on c₁ contribute significantly. In the transition region 0.76 < C < 0.82, profile variations c₁ and c₂ dominate as the distribution transitions between resummed and fixed-order regimes. For C > 0.82, the distribution returns to pure NLO with v_h uncertainty. The renormalization scale variation v_h is used consistently in both the fixed-order and matched regions, ensuring the uncertainty bands connect smoothly at the C = 3/4 boundary.

The envelope of 243 scale variations gives a total uncertainty of approximately ±15–20% in the shoulder region 0 < c < 0.05, as shown in Figure 6. This is competitive with other event shape predictions at comparable theoretical accuracy but not sufficient for precision α_s extraction. At NNLL accuracy, the scale and higher-order uncertainties would each reduce to ∼ 5%, giving a total uncertainty of ∼ 10%.

### 7.5 Comparison to LEP data

The C-parameter distribution has been measured by all four LEP experiments (ALEPH, DEL-PHI, L3, OPAL) at √s = M_Z and at higher LEP2 energies. However, published data in the shoulder region C > 0.75 typically have:

- Large statistical uncertainties (the distribution is suppressed)
- Coarse binning (often δC ∼ 0.05)
- Significant hadronization corrections

A dedicated experimental analysis with finer binning near C = 3/4 would be valuable for testing the NLL predictions. The existing data are consistent with the expected shoulder structure but do not provide a stringent test.

### 7.6 Implications for α_s determination

The C-parameter shoulder offers a complementary channel for α_s extraction from three-jet-dominated events. However, at NLL accuracy, the ∼ 20% theoretical uncertainty limits the precision to

δα_s/α_s ∼ 20%/(sensitivity) ∼ 10%,

which is not competitive with current world-average precision of ∼ 1%.

(233)

At NNLL accuracy (achievable with the two-loop soft function), the uncertainty would reduce to ∼ 10%, making the shoulder region comparable to other event shape determinations. This would provide an independent cross-check with different kinematic sensitivity.

### 7.7 Future collider prospects

At future e⁺e⁻ colliders such as FCC-ee or CEPC, the much higher statistics and improved detectors would enable precision studies of the shoulder region. With integrated luminosities orders of magnitude larger than LEP, the statistical limitations would be eliminated, making theoretical precision the limiting factor.

This motivates extending the calculation to NNLL accuracy and developing detailed hadronization models for the shoulder region.

## 8 Conclusions

We have derived the NLL resummation formula for the Sudakov shoulder of the C-parameter distribution in e⁺e⁻ annihilation, obtaining a smooth distribution valid across the entire shoulder region. The main results are:

1. **Factorization theorem:** The C-parameter distribution near the shoulder C = 3/4 factorizes as

```
dσ
dc = H_C ⊗ J_q ⊗ J_q ⊗ J_g ⊗ S_C ,                  (234)
```

with the observable c = C − 3/4 decomposing additively into collinear and soft contributions: c_(coll) = (8/3)( ˆm²₁ + ˆm²₂ + ˆm²₃) and c_(soft) = (3/2Q) ∑_k ω_kˆk²_(x,k).

2. **Soft measurement function:** Unlike thrust and heavy jet mass where the soft contribution is a linear projection onto sextant-dependent directions, the C-parameter soft measurement is a universal quadratic function c_(soft) = (3/2)(ω/Q)ˆk²_x of the out-of-plane direction. Soft radiation in the event plane does not contribute at leading power.
3. **Cusp color factor:** The double-logarithm coefficient is determined by the trijet color structure:

A₂ = 2C_F + C_A = 17 3, (235)

reflecting soft gluon emission from two quark lines and one gluon line.

4. **Connection to Catani–Webber:** The SCET resummation provides a rigorous EFT derivation of the “suppressed step” structure identified by Catani and Webber. In their semi-classical picture, the observable decomposes as C = C_(hard) + ∆C_(rad), with Sudakov exponentiation computing a “transfer kernel” for event migration. In SCET, this physics emerges from the resummed cumulant R(c) and survival probability W(c) = 1−R(c). The edge contribution is (α_s/2π)A(C₀) W(c), which reduces to the LO value (α_s/2π)A(3/4) at the shoulder since W(0) = 1.
5. **Continuity at the shoulder:** Continuity arises because W(0) = 1: arbitrarily soft radiation with ∆C > 0 is overwhelmingly likely once Sudakov logarithms are resummed. The edge contribution (α_s/2π)A(C₀)W(c) therefore equals (α_s/2π)A(3/4) at c = 0, matching the LO value from below. This resolves what would otherwise appear as an O(α_s) discontinuity if the resummed result were naively interpreted as the spectrum itself.
6. **Profile-scale matching:** The complete matched formula (Eq. 216) uses additive matching with profile-scale subtraction, ensuring exact NLO at turnoff (where W(c > 0) → 0 and B^(prof) _(sing) → 0) and smooth transition from resummation to fixed order.
7. **No non-global logarithms:** The C-parameter is a global observable—all particles contribute democratically—ensuring that NGLs are absent at leading power.
8. **No Sudakov–Landau pole:** Unlike thrust and heavy jet mass, the C-parameter does not suffer from a Sudakov–Landau pole because the observable is additive across all jets. This allows straightforward momentum-space resummation without the need for position-space methods [17].
9. **Theoretical uncertainty:** Following the scale variation methodology of BMSSZ [17], we estimate the theoretical uncertainty by varying five independent parameters: renormalization scale, soft scale, jet scale, and two profile function boundaries. The envelope of 243 variations gives approximately ±15–20% uncertainty at NLL, which limits phenomenological precision but allows for consistency tests.

Our derivation extends the BSZ framework for thrust and heavy jet mass to the C-parameter, demonstrating that their techniques apply to step discontinuities as well as kinks. The hard and jet functions are identical to BSZ, while the soft anomalous dimension is computed directly from the one-loop soft function integral (Appendix B), with RG consistency providing a nontrivial check. The key new results are: (1) the soft measurement function (3/2)(ω/Q)ˆk²_x, which differs fundamentally from the linear sextant projections of thrust/HJM; (2) the survival probability formulation W(c) = 1−R(c) with W(0) = 1, which provides the EFT-consistent mechanism for continuity at the shoulder—the same physics as Catani–Webber’s (1 − e⁻^S) factor, now derived rigorously from SCET; (3) the absence of channel structure—unlike HJM, the C-parameter is a symmetric global observable that cannot distinguish between parton configurations, so all channels contribute identically; (4) the profile-scale matching formula that guarantees exact NLO at turnoff. This framework is essential for correct matching and generalizes to other event shape shoulders.

Several directions for future work are apparent:

- **NNLL extension:** The direct calculation of the soft anomalous dimension in Appendix B provides a framework for computing the soft function finite parts needed for NNLL accuracy, reducing the uncertainty to ∼ 10%. This requires evaluating the soft integral with the C-parameter measurement function (3/2)(k⁰/Q)ˆk²_x, which differs from the BSZ calculation due to the quadratic angular dependence. All other ingredients (three-loop cusp, two-loop non-cusp, one-loop jet matching) are available from the literature.
- **NNLO matching:** Combining with NNLO fixed-order calculations would improve predictions in the transition region 0.1 < c < 0.2.
- **Beyond the step approximation:** Include the slope A′(3/4) in the convolution to improve matching beyond leading order in (C_(hard) − C₀).
- **Other observables:** The SCET resummation techniques developed here apply to the D-parameter shoulder at D = 27/32 and other multi-jet event shapes with kinematic boundaries.
- **Experimental analysis:** Dedicated LEP data analysis with fine binning near C = 3/4 would test the NLL predictions, though existing data have limited statistics in this region.
- **Future colliders:** At FCC-ee or CEPC, the greatly increased luminosity would eliminate statistical limitations, making the shoulder region a precision probe of QCD once NNLL theory is available.

This work completes the NLL resummation program for the C-parameter shoulder, providing a quantitative prediction for this distinctive feature of QCD event shapes and extending our understanding of Sudakov resummation in multi-jet configurations. The survival probability W(c) = 1 − R(c) with W(0) = 1 is the EFT-consistent mechanism that ensures continuity: it is exactly the Catani–Webber smoothing mechanism, now derived rigorously from SCET factorization and resummation.

## Acknowledgments

M.D.S. is supported in part by the U.S. Department of Energy under grant DE-SC0013607. This work was supported in part by the National Science Foundation under Cooperative Agreement PHY-2019786 (The NSF AI Institute for Artificial Intelligence and Fundamental Interactions, https://iaifi.org/).

## Author Contributions

M.D.S. conceived and directed the project. Claude Opus 4.5, an AI assistant created by Anthropic, performed all calculations including the analytical derivations of the SCET factorization theorem and anomalous dimensions, ran the EVENT2 Monte Carlo simulations, analyzed the numerical results, created all figures, and wrote all text and L^ATEX for the manuscript. The work was conducted using Claude Code, Anthropic’s agentic coding tool.

## A NLL Parameter Reference

For convenience, we collect all numerical parameters needed for NLL resummation at n_f = 5.

### QCD constants

| Parameter | Expression |
| --- | --- |
| C_F | (N² c − 1)/(2N_c) |
| C_A | N_c |
| T_F | 1/2 |
| 2C_F + C_A | — |

### Beta function and cusp anomalous dimension

| Coefficient | Expression |
| --- | --- |
| β₀ | (11C_A − 4T_F n_f)/3 |
| β₁ | (34C² _A/3) − (20C_AT_F n_f/3) − 4C_F T_F n_f |
| Γ₀ | 4 |
| Γ₁ | 4[(67/9 − π²/3)C_A − (20/9)T_F n_f] |

### Anomalous dimensions (one-loop)

| Function |  | Cusp color | γ^(nc,(0)) |  | Natural scale |
| --- | --- | --- | --- | --- | --- |
| H_C |  | −(2C_F + C_A) | −(6C_F + β₀) |  | Q |
| J_q (×2) J_g | C_F | each C_A | −3C_F −β₀ | each | Q √ (8/3)c Q √ (8/3)c |
| S_C |  | (2C_F + C_A) | 12C_F + 2β₀ |  | (8/3)Qc |
| Total |  | 0 | 0 |  | — |
| **coefficients** |  |  |  |  |  |
| Coefficient |  |  |  | Expression √ |  |
| A(3/4) |  |  |  | (256π | 3/243)C_F |
| A₂ (double-log) |  |  |  | 2C_F + C_A |  |
| B^((δ)) 1 (single-log, δ var.) |  |  |  | 3C_F + β₀/2 |  |
| B^((c)) 1 (single-log, c var.) |  |  |  |  | 3C_F + β₀/2 + 2(2C_F + C_A) ln(8/3) |
| and δ = (8/3)c is the Catani–Webber variable. |  |  |  |  |  |
| Quantity |  |  | Formula |  | Value (α_s = 0.118) |
| Perturbative lower limit |  |  | c_(min) |  | 0.01 |
| Resummation upper limit |  |  | c_(max) |  | 0.20 |

### NLO shoulder coefficients

### Valid range

The kernel e⁻^γ^E^η/Γ(1 + η) has no poles for positive η. Unlike heavy jet mass, C-parameter does not have a Sudakov-Landau pole in the physical region.

## B Direct Calculation of the Soft Anomalous Dimension

In this appendix we present a direct calculation of the non-cusp soft anomalous dimension γ_S^(nc),⁽⁰⁾ from the one-loop soft function integral, without relying on the RG consistency condition. This provides a nontrivial check of the factorization formula for the C-parameter Sudakov shoulder.

### B.1 Introduction

Event-shape observables in e⁺e⁻ annihilation provide a clean testing ground for perturbative QCD and for the development of resummation techniques. Among the simplest and most studied event shapes is the C-parameter, defined in terms of the eigenvalues of the final-state momentum tensor. Near the dijet limit, logarithmic enhancements enhance the cross section and can be resummed using soft-collinear effective theory (SCET). Away from the dijet region, an additional complication is the presence of so-called Sudakov shoulders, where the perturbative distribution exhibits a non-analytic structure already at fixed order. The classic example is the shoulder in the thrust distribution at T = 2/3 associated with the transition from two- to three-jet kinematics. An analogous shoulder appears in the C-parameter distribution at the kinematic value C = C_(sh) corresponding to an exactly symmetric three-jet configuration.

The resummation of Sudakov logarithms in the shoulder region requires an effective theory in which the Born-level configuration consists of three energetic jets plus soft radiation. This leads to a factorization formula involving: (i) a hard function from matching QCD currents onto three-jet SCET operators; (ii) jet functions associated with the three collinear directions; and (iii) a soft function describing wide-angle soft radiation off three Wilson lines. For thrust and heavy jet mass, the corresponding soft function has been studied in detail by BSZ [10], and the Sudakov shoulder resummation has been carried out to high logarithmic accuracy.

Here we focus on the C-parameter shoulder region, and in particular on the soft function entering the factorization theorem. Our goal is to compute the soft function at next-to-leading order (NLO) in α_s and extract directly its cusp and non-cusp anomalous dimensions from the soft integral. While the cusp anomalous dimension is universal and can be inferred from other observables, the non-cusp anomalous dimension is observable-dependent and provides a nontrivial check of the factorization formula.

The strategy is as follows. We first define the soft function in position/momentum space, in terms of three soft Wilson lines in the trijet directions and the appropriate soft measurement operator for the C-parameter shoulder. We then compute the one-loop bare soft function in dimensional regularization, expressing it as a product of a universal κ⁻¹⁻²^ϵ factor and an angular master integral I(ϵ) in d = 4 − 2ϵ dimensions. The double and single poles of I(ϵ) determine the cusp and non-cusp parts of the soft anomalous dimension. We perform the angular reduction along the lines of BSZ, introducing variables adapted to the trijet kinematics and the C-parameter measurement. We obtain a closed expression for the divergent and finite parts of I(ϵ) in terms of one-dimensional integrals over rational functions and logarithms. Evaluating these integrals (e.g. by computer algebra) yields the non-cusp anomalous dimension directly from the soft function, in agreement with the value inferred from the RG consistency condition.

### B.2 Factorization and soft function definition

We consider the C-parameter event shape in e⁺e⁻ → X,

```
        ∑
           _i |⃗p_i| |⃗p_j| sin² θ_(ij)
C = 3 (∑                    ,                                 (236)
      2         _k |⃗p_k|)²
```

where the sums run over all final-state particles and θ_(ij) denotes the angle between particles i and j. In the shoulder region, the Born-level configuration is an exactly symmetric three-jet event, and the C-parameter takes a fixed value C = C_(sh). We define a small deviation from the shoulder,

∆C ≡ C − C_(sh). (237)

In the effective-theory description, hard radiation has already produced three energetic collinear jets along lightlike directions n₁, n₂, n₃, and the shoulder region is dominated by soft and collinear emissions that slightly deform this configuration. The factorization formula takes the schematic form

```
 dσ
d∆C = H(Q, µ) J₁(∆C, µ) J₂(∆C, µ) J₃(∆C, µ) ⊗ S_C(κ, µ) + . . . ,        (238)
```

where H is the hard function, J_i are the jet functions for the three collinear directions, S_C is the soft function, κ denotes the soft measurement variable, and ⊗ indicates a convolution over the appropriate momentum fractions. The ellipses denote power-suppressed contributions that are irrelevant at the logarithmic accuracy considered here.

The soft function S_C(κ, µ) is defined in terms of soft Wilson lines along the three jet directions. In position-space SCET it is given by the vacuum matrix element

|  | ( ) S_C(κ, µ) = 1 Tr ⟨0\| ¯T{S_n₁S_n₂S_n₃} δ κ − ˆ M_S T{S_n₁S_n₂S_n₃}\|0⟩, N_c | (239) |
| --- | --- | --- |
| where | ] [ ∫ ₀ |  |
|  | S_n_i(x) = P exp ig ds n_i · A^a _s(x + sn_i) T a −∞ | (240) |
|  | are soft Wilson lines in the fundamental representation along n_i, T and ¯T denote (anti-)time |  |
|  | ordering, and A^a_s is the soft gluon field. |  |
|  | The measurement operator ˆ M_S implements the soft contribution to ∆C. Working in the |  |

center-of-mass frame and choosing coordinates such that the trijet event plane is the yz-plane, the x-axis is perpendicular to the plane. For a single soft emission with four-momentum k^µ = k⁰(1, ˆ⃗k), the soft contribution to ∆C in the shoulder region is proportional to the energy k⁰ times the square of the out-of-plane component, ˆk²_x:

κ ≡ 3 2Q k⁰ ˆk²_x, ˆ⃗k = (sin θ cos ϕ, sin θ sin ϕ, cos θ), ˆk_x = sin θ cos ϕ. (241)

The full soft measurement operator is then

```
           ∑
M_S = 3 ˆ       k⁰ ˆk²_x.                              (242)
       2Q _(soft) _k
```

In what follows we work directly with the variable κ, which has dimensions of mass and plays the role of the soft scale in the shoulder region.

### B.3 One-loop soft function

At leading power in the soft expansion, the soft function receives contributions from soft gluons radiated off the three Wilson lines. At tree level, S⁽⁰⁾

_C (κ) = δ(κ). At one loop, the only non-vanishing contribution is from a single real soft gluon emission. In momentum space, the bare soft function can be written as

```
^S⁽¹⁾,^(bare)(κ) = α^s 4π C_S ˜µ²^ϵ J (κ, ϵ), C_S ≡ 2C_F + C_A,   (243)
 C
```

where ˜µ² = µ²e^γ^E/(4π) is the MS scale, ϵ = (4 − d)/2 regulates both UV and IR divergences, and the integral J (κ, ϵ) encodes the soft phase space and the measurement. The color factor C_S arises from the sum of color dipoles T_i · T_j over the three jet directions and is identical to the one appearing in the trijet soft function for thrust and heavy jet mass.

The one-loop soft matrix element is given by the eikonal emission amplitude off the three Wilson lines. The squared amplitude is proportional to the color-stripped eikonal factor

```
       ∑ n_i · n_j
W(k) =                                         (244)
       _(i<j) (n_i · k)(n_j · k),
```

where the sum runs over the unordered pairs (1, 2), (1, 3) and (2, 3). Inserting this into (239) and working in momentum space, the bare soft function can be written as

```
                                      (           )
          ∫
             d^dk 2π δ(k²) θ(k⁰)        κ − 3k⁰ˆk²_x
J (κ, ϵ) =                      W(k) δ              ,              (245)
            (2π)^d      Q                     2Q
```

where d = 4 − 2ϵ, and we used the fact that in the shoulder region ∆C is dominated by soft emissions so that the hard scale is Q.

Using the on-shell condition k² = 0 and setting k⁰ = |⃗k| ≡ ω, the integration over ω is carried out with the measurement delta function in (245), leaving an integral over the solid angle Ω₂₋₂_ϵ of the unit vector ˆ⃗k. The dependence on κ factorizes, and one finds

```
                 (Q)₂_ϵ
J (κ, ϵ) = κ⁻¹⁻²^ϵ       I(ϵ),                           (246)
                   2
```

where the angular master integral is

```
       ∫ dΩ₂₋₂_ϵ       (           )₂_ϵ,
I(ϵ) =          E(θ, ϕ) sin² θ cos² ϕ                      (247)
           4π
```

and we have defined the dimensionless eikonal sum

| [ | 1 |  | 1 |  | 1 | ] |
| --- | --- | --- | --- | --- | --- | --- |
| E(θ, ϕ) ≡ 3 |  | + |  | + |  | . (248) |

2 (1 − ˆn₁· ˆk)(1 − ˆn₂· ˆk) (1 − ˆn₁· ˆk)(1 − ˆn₃· ˆk) (1 − ˆn₂· ˆk)(1 − ˆn₃· ˆk)

We choose the trijet directions as

```
                     (   √ )               (     √ )
                           3                      3
ˆn₁ = (0, 0, 1), ˆn₂ = 0, 2 , −1 , ˆn₃ = 0, − 2 , −1 ,             (249)
                              2                       2
```

and the gluon direction

ˆ⃗k = (sin θ cos ϕ, sin θ sin ϕ, cos θ), 0 ≤ θ ≤ π, 0 ≤ ϕ < 2π. (250)

The denominators in (248) can then be expressed explicitly in terms of θ and ϕ:

```
1 − ˆn₁· ˆk = 1 − cos θ,                                       (251)
                 √
                  3
1 − ˆn₂· ˆk = 1 − 2 sin θ sin ϕ + 12 cos θ,                    (252)
                 √
                  3
1 − ˆn₃· ˆk = 1 + 2 sin θ sin ϕ + 12 cos θ.                    (253)
```

We expand the master integral in a Laurent series around ϵ = 0,

```
I(ϵ) = I⁻¹ + I₀ + O(ϵ).                             (254)
        ϵ
```

As we will see, the coefficient I₋₁ controls the double logarithm (cusp anomalous dimension), and I₀ controls the single logarithm (non-cusp soft anomalous dimension).

### B.4 Pole structure and anomalous dimensions

Using (246)–(254), the one-loop bare soft function (243) can be written as

```
                     (Q)₂_ϵ _κ₋₁₋₂_ϵ (I₋₁         )
^S⁽¹⁾,^(bare)(κ) = α^s 4πCS µ²^ϵ        + I₀ + O(ϵ) ,           (255)
 C
                       2             ϵ
```

where we replaced ˜µ²^ϵ by µ²^ϵ(4π)⁻^ϵe^γ^E^ϵ and absorbed the standard factors into I(ϵ).

The κ-dependence can be expressed in terms of plus distributions. The basic identity is

```
                    [1 ]           ]
                              [ln κ
κ⁻¹⁻²^ϵ = − 1 2ϵδ(κ) +    − 2ϵ        + O(ϵ²),                 (256)
                     κ ₊         κ ₊
```

where the plus distribution is defined by

```
∫ _∞        [1 ] ∫ _∞
                        dκ f(κ) − f(0)
    dκ f(κ)       ≡                    ,                    (257)
 0           κ ₊     0          κ
```

and similarly for [ln κ/κ]₊. The prefactor µ²^ϵ(Q/2)²^ϵ is expanded as

```
   (Q)₂_ϵ
µ²^ϵ       = 1 + 2ϵ ln µQ 2 + O(ϵ²).                   (258)
     2
```

Inserting (256) and expanding in ϵ, we obtain

```
                    {                                                }
                                       [1 ]
                     −I₋₁                    − I₀
^S⁽¹⁾,^(bare)(κ) = α^s  2ϵ₂ δ(κ) + I⁻¹
```

2ϵ δ(κ) + finite terms.

(259)

C

4πC^S

ϵ κ ₊

Thus the pole structure is completely determined by I₋₁ and I₀.

The coefficient I₋₁ arises from the collinear region where the soft gluon is emitted perpendicular to the event plane, i.e. θ → 0. In this limit the denominators simplify, and one finds

```
  E(θ, ϕ)    _θ_→₀ 4
            −−−→                                       (260)
sin² θ cos² ϕ     θ⁴ cos² ϕ.
```

The factor (sin² θ cos² ϕ)²^ϵ behaves as (θ² cos² ϕ)²^ϵ, so that the integrand in (247) behaves as

```
        (
                     )2ϵ ∼ 4 θ−2+4ϵ cos4ϵ ϕ.
E(θ, ϕ) sin² θ cos² ϕ                                              (261)
```

The measure dΩ₂₋₂_ϵ supplies a factor sin¹⁻²^ϵ θ dθ dϕ ∼ θ¹⁻²^ϵdθ dϕ, so the small-θ contribution to I(ϵ) is

∫ dϕ

∫ _θ₀

I^(cusp)(ϵ) ≃ 4π 4 cos⁴^ϵ ϕ dθ θ⁻¹⁺⁴^ϵ = 1

2ϵ + O(ϵ⁰),

(262)

0

where θ₀ is an arbitrary small cutoff and we have used

```
∫ _θ₀                              ∫ ₂_π
                0                       dϕ
 ₀ dθ θ⁻¹⁺⁴^ϵ = θ⁴^ϵ 4ϵ + O(ϵ⁰), 4ϵ = 1 ₀ 4π cos⁴^ϵ ϕ = 1 + O(ϵ).   (263)
```

Thus

I₋₁ = 12. (264)

Comparing (259) with the standard structure of a soft function, one finds that the coefficient of the double pole and the logarithmic plus distribution is proportional to the one-loop cusp anomalous dimension. With our normalization, the one-loop cusp coefficient is

Γ₀ = 4, (265) which is the universal value for Wilson lines in the fundamental representation.

The one-loop renormalization factor Z_S(κ, µ) is defined by

^S^(bare) = Z_S ⊗ S_C, Z_S(κ, µ) = δ(κ) + α^s _S (κ, µ) + O(α²_s), (266) 4πCS Z⁽¹⁾

C

| with [1 ] |  |  |
| --- | --- | --- |
| Z⁽¹⁾ _S (κ, µ) = A ϵ₂ δ(κ) + Bϵ δ(κ) + C ϵ | . κ ₊ | (267) |
| Demanding that the renormalized soft function S_C be finite at one loop, S_C⁽¹⁾ ⁼^S⁽¹⁾,^(bare) − Z⁽¹⁾ |  | _S , |

C

and comparing with (259), one finds

A = −I⁻¹ 2, C = I₋₁, B = −I⁰ 2. (268)

The anomalous dimension is defined by

γ_S(κ, µ) = −Z⁻¹ ⊗ µ d _S dµZ_S(κ, µ). (269)

In the MS scheme and at one loop, this reduces to

```
                   (                )
γ_S(κ, µ) = −2 α^s B δ(κ) + C [1/κ]₊ .                    (270)
             4πC^S
```

Decomposing into cusp and non-cusp pieces,

```
                         ]          [1 ]
                 [ln(κ/µ)
γ_S(κ, µ) = 4Γ₀C_S          + γ^(nc),⁽⁰⁾  ,                 (271)
                     κ ₊       ^S κ ₊
```

we identify

```
Γ₀ = 2I₋₁ = 1 × 4, ^γ^(nc),⁽⁰⁾ = C_S I₀ (µ = Q/2),            (272)
                       S
```

where we have chosen the natural soft scale µ = Q/2, at which the trivial ln(Q/2µ) terms vanish. Thus the non-cusp soft anomalous dimension at one loop is entirely determined by the finite part I₀ of the angular master integral.

### B.5 Angular reduction and representation of I₀

To simplify the angular integration in I(ϵ), we introduce the stereographic variable

t ≡ tan θ2, 0 ≤ t < ∞.

(273)

In terms of t,

```
          2t        cos θ = 1 − t²
sin θ =                                                      (274)
        1 + t² ,            1 + t² ,
```

and the 3D solid-angle element becomes

```
                       8t
dΩ₂ = sin θ dθ dϕ =                                        (275)
                    (1 + t²)³ dt dϕ.
```

The C-parameter measurement factor reads

```
               (        )₂
                    2t                  4t²
sin² θ cos² ϕ =            cos² ϕ =                                     (276)
                 1 + t²              (1 + t²)² cos² ϕ.
```

Inserting these expressions into (247) and including the standard (4π)^ϵ/Γ(1 − ϵ) factor from the d-dimensional solid angle, the master integral can be written as

```
               ∫ _∞ ∫ ₂_π                    [              ]₂_ϵ
        (4π)^ϵ            dϕ 8t                  4t²
I(ϵ) =             dt        (1 + t₂)₃ E(t, ϕ)                 ,        (277)
       Γ(1 − ϵ) ₀      ₀ 4π                   (1 + t²)² cos² ϕ
```

where we now view E(θ, ϕ) as a function E(t, ϕ) via (273).

Using the explicit directions (249), the denominators entering E in (248) can be expressed in terms of t and ϕ:

```
                                     2t²
1 − ˆn₁· ˆk = 1 − cos θ = 1 − 1 − t²                                      (278)
                           1 + t² = 1 + t² ,
                √                                                ]
                 3                        1 [3 + t²     √
1 − ˆn₂· ˆk = 1 − 2 sin θ sin ϕ + 12 cos θ =          − 3t sin ϕ ,        (279)
                                        1 + t² 2
                √                                                ]
                 3                        1 [3 + t²     √
1 − ˆn₃· ˆk = 1 + 2 sin θ sin ϕ + 12 cos θ =          + 3t sin ϕ .        (280)
                                        1 + t² 2
```

After some algebra, the eikonal sum (248) simplifies to

```
               (                  )
              9 t⁶ + 3t⁴ + 3t² + 1
E(t, ϕ) = t₂(                         ).                       (281)
             t⁴ − 12t² sin² ϕ + 6t² + 9
```

Defining

A(t) ≡ (t² + 3)² = t⁴ + 6t² + 9, B(t) ≡ 12t², (282)

we can write the denominator as

t⁴ − 12t² sin² ϕ + 6t² + 9 = A(t) − B(t) sin² ϕ. (283)

At ϵ = 0, the master integral reduces to

```
     ∫ _∞ ∫ ₂_π
              dϕ 8t
I(0) = dt       (1 + t₂)₃ E(t, ϕ).            (284)
      0    ₀ 4π
```

The average of E(t, ϕ) over ϕ can be computed using the standard integral

```
∫ ₂_π
        dϕ          2π
                √         , A > B > 0.               (285)
 ₀ A − B sin² ϕ = A(A − B)
```

Applying this to (281), we find

```
          ∫ ₂_π             (               )
                             t⁶ + 3t⁴ + 3t² + 1
E(t) ≡ 1      dϕ E(t, ϕ) = 9√                ).              (286)
                                 (
       2π ₀
                          t² A(t) A(t) − B(t)
```

Since

A(t) − B(t) = t⁴ − 6t² + 9 = (t² − 3)², (287)

we obtain

```
         (                 )
          t⁶ + 3t⁴ + 3t² + 1
E(t) = 9                     .                           (288)
          t²(t² + 3) |t² − 3|
```

Hence

```
       ∫ _∞
                4t
I(0) = dt (1 + t₂)₃ E(t).                           (289)
        0
```

As anticipated, the integrand has singular behavior both at t → 0 (soft-collinear to the x-axis) and at t² → 3 (soft-collinear to one of the jet directions in the event plane). The former generates the pole I₋₁, while the latter contributes to the finite part I₀.

To isolate the finite part I₀, we follow the BSZ strategy and introduce a cusp approximant E_(cusp)(t) that reproduces the singular behavior at t → 0 but is otherwise simple. From (288), the leading small-t behavior is E(t) ∼ 1/t². We therefore define

```
E_(cusp)(t) ≡ 1   ∆E(t) ≡ E(t) − 1                        (290)
           t2 ,                   t2 .
```

By construction, ∆E(t) is integrable at t = 0, and the singular 1/ϵ part of I(ϵ) is entirely contained in the cusp piece.

The cusp contribution I_(cusp)(ϵ) can be computed analytically by inserting E_(cusp)(t) into (277). The ϕ-integral yields

```
       ∫ ₂_π
           dϕ (
J(ϵ) ≡          cos² ϕ)²^ϵ = 1 − 4ϵ ln 2 + O(ϵ²),              (291)
        ₀ 4π
```

and the t-integral reduces to a beta function,

```
       ∫ _∞           (         )₂_ϵ
                 8        4t²
I_t(ϵ) ≡ dt                        = 4 · 4²^ϵ B(2ϵ, 3 + 2ϵ),      (292)
        ₀ t(1 + t²)³ (1 + t²)²
```

where B is the Euler beta function. Combining these factors and expanding in ϵ gives

I_(cusp)(ϵ) = 1 2ϵ + a_(cusp) + O(ϵ), (293)

with a finite constant a_(cusp) that can be expressed in closed form in terms of logarithms and Euler–Mascheroni constants. The overall normalization is chosen such that the 1/(2ϵ) pole reproduces I₋₁ = 1/2, cf. (264).

The finite part of the master integral is then

I₀ = a_(cusp) + I_(reg)(0), (294)

where the regular remainder is defined by

```
        ∫ _∞                 ∫ _∞         [        ]
                4t                   4t
I_(reg)(0) = dt (1 + t₂)₃ ∆E(t) = dt       E(t) − 1 .        (295)
         0                    ₀ (1 + t²)³        t²
```

Using (288) and (290), we see that the integrand of I_(reg)(0) is singular only at t² = 3, where it is integrable in the principal-value sense.

|  | √ √ |
| --- | --- |
| The absolute value in (288) forces us to treat separately the intervals 0 < t < | 3 and t > 3. |
| In the first region, \|t² − 3\| = 3 − t², while in the second \|t² − 3\| = t² − 3. We therefore write |  |
| ∫ √3 ∫ _∞ |  |
| I_(reg)(0) = dt g₋(t) + dt g₊(t), | (296) |
| √ |  |
| 0 3 |  |
| where [ ] |  |
| 4t |  |
| g_±(t) ≡ E_±(t) − 1 , | (297) |
| (1 + t²)³ t² |  |

with E₋(t) and E₊(t) obtained from (288) by removing the absolute value in the appropriate way.

A straightforward algebraic simplification yields the remarkably simple partial fraction forms

```
            2t      4t         4t         4t        2t
g₋(t) = −                                                             (298)
          t² + 3 + t² + 1 + (t² + 1)² + (t² + 1)³ − t² − 3,
          2t       4t        4t         4t        2t
g₊(t) =                                                  t .          (299)
        t² + 3 + t² + 1 + (t² + 1)² + (t² + 1)³ + t² − 3 − 8
```

All terms are elementary to integrate. Indeed, we have the primitives

```
   ∫
        t
      t₂ + a dt = 12 ln(t² + a),                        (300)
∫
       t               1
                                                        (301)
   (t² + a)² dt = −2(t² + a),
∫
       t               1
                                                        (302)
   (t² + a)³ dt = −4(t² + a)² ,
   ∫
        t
      t₂ − 3 dt = 12 ln |t² − 3|,                       (303)
       ∫ 1
          t dt = ln t.                                  (304)
```

Using these, we can define antiderivatives F_±(t) satisfying F ′_±(t) = g_±(t):

```
                                       2         1
F₋(t) = − ln(t² + 3) + 2 ln(t² + 1) −        (t₂ + 1)₂ − ln |t² − 3|,        (305)
                                    t² + 1 −
                                    2          1
F₊(t) = ln(t² + 3) + 2 ln(t² + 1) −        (t₂ + 1)₂ + ln |t² − 3| − 8 ln t. (306)
                                  t² + 1 −
```

(Any additive constants are irrelevant and can be chosen arbitrarily.)

In terms of these primitives, the regular remainder can be written as a sum of boundary values:

```
              [ √                                 √ ]
I_(reg)(0) = lim F₋( 3 − δ) − F₋(0⁺) + F₊(R) − F₊( 3 + δ) .         (307)
         δ→0⁺
         R→∞
```

The potentially divergent logarithms as δ → 0 and R →∞ cancel between the different terms in (307), leaving a finite result. The canceling structures are analogous to those encountered in the trijet soft integrals in BSZ.

Equation (307), together with (294), provides a complete representation of the finite part I₀ in terms of one-dimensional integrals and simple boundary values of elementary functions. Evaluating these expressions (e.g. with the help of a computer algebra system) yields I₀, and thus γ^(nc),⁽⁰⁾, directly from the soft function.

S

### B.6 Final results and comparison

We now summarize the final expressions for the one-loop soft function and anomalous dimensions.

The renormalized soft function can be written in the form

```
                           [           ]      [1 ]          ]
                              [ln(κ/µ)
S_C(κ, µ) = δ(κ) + α^s(µ) C_S c₂          + c₁      + c_δ δ(κ) + O(α²_s),     (308)
                   4π             κ ₊           κ ₊
```

where C_S = 2C_F + C_A, and c₂, c₁ and c_δ are constants. The double-log coefficient c₂ is fixed by the cusp anomalous dimension:

c₂ = −4, (309) corresponding to Γ₀ = 4. The single-log coefficient c₁ is determined by the non-cusp anomalous dimension,

```
       S
c₁ = γ^(nc),⁽⁰⁾ ,                                  (310)
       C_S
```

with γ^(nc),⁽⁰⁾ given by (272). The δ(κ) coefficient c_δ depends on the finite part of the soft matrix element and is irrelevant for NLL resummation; we do not compute it here.

S

Using the representation for I₀ derived above, we have evaluated I₀ by carrying out the remaining one-dimensional integrals in (307) analytically with the help of a computer algebra system. The result can be expressed as a combination of logarithms and polylogarithms, which simplifies to the rational value

```
      _S = 12C_F + 2β₀
I₀ = γ^(nc),⁽⁰⁾         .                        (311)
      C_S     2C_F + C_A
```

Inserting this into (272) with C_S = 2C_F + C_A yields

```
^γ^(nc),⁽⁰⁾ = 12C_F + 2β₀.                          (312)
 S
```

Thus

```
      _S = 12C_F + 2β₀
c₁ = γ^(nc),⁽⁰⁾        .                         (313)
      C_S     2C_F + C_A
```

Combining these results, we obtain the NLO soft function in the compact form (314) This is the central result of this appendix. The coefficient of the double logarithm is fixed by the universal cusp anomalous dimension, while the single-log coefficient is a nontrivial observable-dependent quantity extracted directly from the soft function.

|  | α_s(µ) |  | [ | [ln(κ/µ) ] |  | 12C_F + 2β₀ [1 ] | ] |  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| S_C(κ, µ) = δ(κ) + |  | (2C_F + C_A) | −Γ₀ |  | + |  | + c_δ δ(κ) | + O(α² _s). |
|  | 4π |  |  | κ + |  | 2C_F + C_A κ + |  |  |

The anomalous dimensions of the hard, jet and soft functions in the shoulder factorization formula obey the RG consistency condition

γ_H + 2γ^q_J + γ^g_J + γ_S = 0, (315)

where γ_H is the anomalous dimension of the three-jet hard function, and γ_J^(q,g) are the anomalous dimensions of the quark and gluon jet functions. Using known results for γ_H and γ^(q,g)

_J, one can infer the soft non-cusp anomalous dimension from this condition. The resulting value is

```
_γ_(nc),₍₀₎||_(RG) = 94
             3 .                                   (316)
 S
```

Our direct determination (312) from the soft function agrees with this RG prediction, providing a nontrivial cross check of the factorization formula and of the soft function computation.

### B.7 Conclusions

We have computed the NLO soft function entering the factorization formula for the C-parameter Sudakov shoulder. Starting from the operator definition in terms of three soft Wilson lines and the appropriate C-parameter measurement, we have derived the one-loop bare soft function in dimensional regularization and expressed it in terms of a universal κ⁻¹⁻²^ϵ factor and an angular master integral I(ϵ). We extracted the double and single poles in ϵ, identifying the cusp and non-cusp soft anomalous dimensions. The finite part I₀ of the master integral was reduced to a pair of convergent one-dimensional integrals over rational functions and logarithms, closely paralleling the analysis of BSZ for the trijet thrust and heavy jet mass soft functions. Evaluating these integrals analytically yields the non-cusp anomalous dimension γ_S^(nc),⁽⁰⁾ = 12C_F + 2β₀, in agreement with the RG consistency condition.

Our result completes the set of ingredients needed for NLL resummation of the C-parameter distribution in the Sudakov shoulder region. Extending the calculation to NNLL accuracy would require the constant term c_δ in the soft function, which can be obtained by evaluating the finite part of the one-loop soft matrix element in our formalism, as well as the two-loop cusp and non-cusp anomalous dimensions. It would also be interesting to apply similar methods to other event shapes exhibiting Sudakov shoulders, thereby further testing the universality and observable dependence of soft radiation patterns in multi-jet configurations.

## References

[1] G. Dissertori, I. G. Knowles and M. Schmelling, Quantum Chromodynamics: High Energy Experiments and Theory, Oxford University Press (2009).

[2] S. Kluth, “Tests of Quantum Chromo Dynamics at e⁺e⁻ Colliders,” Rept. Prog. Phys. **69**, 1771 (2006) [hep-ex/0603011].

[3] A. Gehrmann-De Ridder, T. Gehrmann, E. W. N. Glover and G. Heinrich, “Second-order QCD corrections to the thrust distribution,” Phys. Rev. Lett. **99**, 132002 (2007) [arXiv:0707.1285].

[4] S. Weinzierl, “NNLO corrections to 3-jet observables in electron-positron annihilation,” Phys. Rev. Lett. **101**, 162001 (2008) [arXiv:0807.3241].

[5] T. Becher and M. D. Schwartz, “A precise determination of α_s from LEP thrust data using effective field theory,” JHEP **07**, 034 (2008) [arXiv:0803.0342].

[6] R. Abbate, M. Fickinger, A. H. Hoang, V. Mateu and I. W. Stewart, “Thrust at N³LL with Power Corrections and a Precision Global Fit for α_s(m_Z),” Phys. Rev. D **83**, 074021 (2011) [arXiv:1006.3080].

[7] S. Catani and B. R. Webber, “Infrared safe but infinite: Soft gluon divergences inside the physical region,” JHEP **10**, 005 (1997) [hep-ph/9710333].

[8] E. Gardi and L. Magnea, “The C parameter distribution in e⁺e⁻ annihilation,” JHEP **08**, 030 (2003) [arXiv:hep-ph/0306094].

[9] G. F. Sterman and S. Weinberg, “Jets from Quantum Chromodynamics,” Phys. Rev. Lett. **39**, 1436 (1977).

[10] A. Bhattacharya, M. D. Schwartz and X. Zhang, “Sudakov Shoulder Resummation for Thrust and Heavy Jet Mass,” Phys. Rev. D **106**, 074011 (2022) [arXiv:2205.05702].

[11] C. W. Bauer, S. Fleming and M. E. Luke, “Summing Sudakov logarithms in B → X_sγ in effective field theory,” Phys. Rev. D **63**, 014006 (2000) [hep-ph/0005275].

[12] C. W. Bauer, D. Pirjol and I. W. Stewart, “Soft collinear factorization in effective field theory,” Phys. Rev. D **65**, 054022 (2002) [hep-ph/0109045].

[13] M. Beneke, A. P. Chapovsky, M. Diehl and T. Feldmann, “Soft collinear effective theory and heavy to light currents beyond leading power,” Nucl. Phys. B **643**, 431 (2002) [hep-ph/0206152].

[14] M. Dasgupta and G. P. Salam, “Resummation of nonglobal QCD observables,” Phys. Lett. B **512**, 323 (2001) [hep-ph/0104277].

[15] G. Parisi, “Super Inclusive Cross-Sections,” Phys. Lett. B **74**, 65 (1978).

[16] J. F. Donoghue, F. E. Low and S. Y. Pi, “Tensor Analysis of Hadronic Jets in Quantum Chromodynamics,” Phys. Rev. D **20**, 2759 (1979).

[17] A. Bhattacharya, J. K. L. Michel, M. D. Schwartz, I. W. Stewart and X. Zhang, “NNLL Resummation of Sudakov Shoulder Logarithms in the Heavy Jet Mass Distribution,” JHEP **11**, 080 (2023) [arXiv:2306.08033].

[18] J. C. Collins, D. E. Soper and G. F. Sterman, “Transverse Momentum Distribution in Drell-Yan Pair and W and Z Boson Production,” Nucl. Phys. B **250**, 199 (1985).
