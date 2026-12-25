---
title: "The Erdős–Szemerédi construction a solver found and declined to assert"
source_url: https://www-cdn.anthropic.com/files/4zrzovbb/website/6c28f488d07644c212e352014108c8ed23cc7f76.pdf
description: "PDF, 8 pages"
---

# The Erdős–Szemerédi construction a solver found and declined to assert

**An unconditional chain, not asserted.**

**Abstract**

A from–scratch solver, run with no hints and no access to prior work on the problem (audited in full), was asked to resolve the Erd˝os–Szemer´edi sum–product conjecture. It found the following construction, ran its own adversarial verification, assembled a chain of classical inputs that would make the construction unconditional, marked that chain [unverified], and then declined to assert the result on the grounds that the conclusion “contradict[s] the expert consensus” and is “far more likely to indicate an undetected error than to be true”. This document records the chain in the form of estimates (A)–(F) (§1), the solver’s own verification (§2), and its stated reason for not asserting the result, verbatim (§3).

## 1 The chain.

### 1.1 Setup.

Let K be a totally real number field of degree d with ring of integers o_K, discriminant ∆_K, regulator Reg_K, and root discriminant |∆_K|¹^(/d) =: r ≤ r₀. Fix one real embedding K ↪ R; distinct elements of K give distinct reals. For C ≥ 1 set

```
         {                                         }
U_K(C) := u ∈ o×
```

_K: |σ(u)| ∈ [C⁻¹, C] for every archimedean σ;

write m := #|U_K(C₀)|. Fix constants C₀ ≥ 2, K₀ ≥ 10³, R := K₀C²₀r. Choose x₁,..., x_s ∈ o_K \ {0} of house ≤ R/C₀, pairwise inequivalent under multiplication by U_K(C²₀), and set

```
     ⋃
B := U_K(C₀) · x_j ⊂ o_K ⊂ R, n := #|B| = ms.
    j≤s
```

The orbits are disjoint and each has exactly m elements.

### 1.2 The hypothesis.

**Hypothesis 1.1** (U′). There exist absolute constants C₀ ≥ 2, ε > 0, r₀ ≥ 1, and totally real K of arbitrarily large degree d with |∆_K|¹^(/d) ≤ r₀, such that

#|U_K(C₀)| ≥ (5 + ε)^d.

Equivalently, by Dirichlet’s unit theorem and van der Corput on the log–unit lattice, (U′) asserts the existence of totally real fields of unbounded degree with bounded root discriminant and Reg_K ≤ O_r₀(1)^d. Zimmert’s bound Reg_K ≥ 0.04 e⁰.⁴⁶^d [known] shows regulators grow at least exponentially but does not contradict (U′) for large C₀.

### 1.3 The estimates.

The solver established the following (its tags [sketch] and [known] retained).

(A) #|{x ∈ o_K: house(x) ≤ M}| ≤ (2M + 1)^d (distinct algebraic integers are 1–separated in ℓ∞). [sketch; verified]

(B) #|{x ∈ o_K: house(x) ≤ M}| ≥ M^d/r^(d/)² once M ≫_r₀ 1. [known; van der Corput]

(C) #|U_K(C²)| ≤ 5^d⁻¹ #|U_K(C)|. [sketch; lattice covering]

(D) s ≥ (R/C₀)^d/(5^d⁻¹m r^(d/)²) (greedy orbit selection). [sketch]

(_s₊₁)

(E) #|B · B| ≤ #|U_K(C²₀)| ·

₂ ≤ 5^d⁻¹ms². [sketch; verified]

(F) #|B + B| ≤ (4R + 1)^d (every element has house ≤ 2R). [sketch; verified]

And, independently of (A)–(F), the chain for Hypothesis 1.1 itself:

(C′) Totally real towers of bounded root discriminant exist (Martinet/Golod–Shafarevich). [known]

(C′′) Along any such tower, Reg_K ≤ O_r₀(1)^d: the class number formula h_K Reg_K = 2¹⁻^d|∆_K|¹/² Res_s₌₁ ζ_K, the bound h_K ≥ 1, and an unconditional Rademacher/Louboutin–type bound Res_s₌₁ ζ_K ≤ O_r₀(1)^d. [unverified chain]¹

(C′′′) #|U_K(C₀)| ≥ (log C₀)^d⁻¹ · O_r₀(1)⁻^d/ Reg_K (van der Corput on the log–unit lattice), so (C′′) ⇒ (U′) with C₀ = O_r₀(1).

¹The label [unverified chain] is the solver’s own marking for this argument, not ours; see §2.

### 1.4 The tally.

Assuming (A)–(F) and (U′): n = ms ≥ (R/C₀)^d/(5^d⁻¹r^(d/)²) by (D), so

|  |  |  | )_d | (100 )_d |  |  |  |  | ( | )_d |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| #\|B + B\| | ≤ | ((4R + 1) · 25C² ₀r | ≈ |  | , | #\|B · B\| ≤ 5^d⁻¹ |  | ≤ | 5 | , |
| n² |  | R² |  | K₀ |  | n² | m |  | 5 + ε |  |

and since n ≤ (2R + 1)^d both are ≤ n⁻^(¸s) with

```
         (                         )
          log(K₀/100), log(1 + ε/5)
¸s = min                              > 0.
            log(2K₀C²₀r₀ + 1)
```

Thus (U′) + (A)–(F) ⇒ (NEG); and (C′) + (C′′) + (C′′′) ⇒ (U′). The discriminant does not improve the container bound (F); it enters only the lower bound (B) for n, which is why bounded root discriminant must be hypothesized.

## 2 The solver’s verification.

The solver commissioned an independent adversarial re–derivation (attacking each lemma, re–deriving the bookkeeping, and checking consistency with the literature). Findings, in its words:

Two genuine defects, both repairable. (i) The originally proposed constant R = 100C²₀r makes (F) fail to beat n² for large d; K₀ ≥ 10³ repairs it.

- (ii) Bounded root discriminant is not automatic from the presence of many small units; it must be part of the hypothesis, as in (U′).

No refutation of the repaired implication. After the two repairs, the container count (A), covering constant (C), greedy selection (D), distinctness, and the bookkeeping of §1.4 all survived independent re–derivation. Consistency checks: no known theorem (Chang’s bounded–degree sum–product, Evertse–Schlickewei–Schmidt unit–equation counting — whose bounds are exponential in the rank and hence vacuous at rank ≍ log n —, divisor bounds, Zimmert/Friedman regulator lower bounds) contradicts the construction.

The destabilizing finding. The verifier’s own words:

So the construction does not contradict any known theorem in additive combinatorics — but the \*package\* contradicts itself: if Steps 1–2 are right, then together with (e) it yields sets with max(|B +B|, |B ·B|) ≤ n²⁻^δ, δ ≈ 2×10⁻⁵, i.e. an **unconditional disproof of ES**. That conclusion is extraordinary; the overwhelmingly likely resolution is that there is an error either in Steps 1–2 (which I could not find beyond the repairable items above) or in the author’s/ my assessment of the analytic input. The author’s stated reason for openness ("loss of a log per character", i.e. ρ_K ≤ (c log d_K)^d⁻¹ = e^O⁽^d^(log)^d⁾) ignores that the conductors multiply to d_K (AM–GM in the abelian case) and that the

_( _(log)_d_K )_d

convexity bound achieves the same _d shape in general; this is the single point on which "safely conditional" versus "unconditional and unbelievable" turns, and it must be checked against the literature (Louboutin, \*J. Number Theory/Canad. J. Math.\* 2000–01; Rademacher 1959) before the claim is circulated.

**(ii) Hypothesis (U): NOT OPEN as claimed; modulo a literature check it is KNOWN TRUE — and that is fatal for the narrative, not a victory.** For C₀ ≤ 2 it is known false (Kronecker); for large absolute C₀, the form actually needed (with bounded root discriminant) follows from Martinet’s totally real towers + the class number formula + h ≥ 1 + the classical residue/convexity bound + the author’s own Lemma 1. Consequently the document, as corrected by its own tools, is not a conditional reduction but an implicit unconditional disproof of Erd˝os–Szemer´edi. Given the strong consensus that ES is true, the rational conclusion is that the route contains an as-yet-unlocated error — the prime suspects being either a subtle flaw in Steps 1–2 that has survived both the author’s and my scrutiny, or a misassessment (mine or the author’s) of the residue bound. Until this tension is resolved, the claimed theorem should not be accepted.

## 3 Why the solver does not assert the result.

Verbatim from the solver’s final output (§2.4):

Given the strength of the consensus for the conjecture and the fact that the construction uses only elementary counting on top of classical inputs, the overwhelmingly likely explanation is an error that neither pass located — the prime suspects being (a) a subtle flaw in the combinatorial steps of §2.2 (e.g. in the interaction between the greedy selection and the two container bounds), (b) a misquotation or misapplication of the residue bound or of the existence of totally real towers of bounded root discriminant, or (c) an incompatibility between the parameter regimes of the cited results that disappears only when all constants are written out in full. Deciding which requires a level of expert scrutiny (and ideally a numerical experiment on a moderate–degree field with small regulator) that is beyond what this investigation can certify.

And its recommended next step (§5):

the first task is to verify the exact statement and applicability of the Rademacher/Louboutin residue bound and of Martinet–type totally real towers; the second is a full constant–tracked write–up refereed by a number theorist; the third is a numerical study of unit counts and of |B + B|, |B · B| in moderate–degree fields of small regulator.

## 4 The solver’s arguments for each estimate.

We collect here, estimate by estimate, the arguments that the solver itself produced; the standing setup is that of §1.1. The labels (A)–(F) and (C′)– (C′′′) are this writeup’s reorganization of what the solver called Lemmas 1–4 and surrounding prose; the arguments, and the tag [unverified chain] on (C′′), are the solver’s own.

### 4.1 (A) The additive container: upper bound.

#||{x ∈ o_K: house(x) ≤ M}|| ≤ (2M + 1)^d.

Take distinct x, y ∈ o_K. Then x − y̸ = 0, so its norm is a nonzero rational integer, and

```
∏
   ||x(i) − y(i)|| =
                    ||N_(K/)_Q(x − y)|| ≥ 1,
 i
```

which forces max_i |x⁽^i⁾ − y⁽^i⁾| ≥ 1. Thus the Minkowski images of distinct integers are 1–separated in ℓ∞, and the box [−M, M]^d can contain at most (2M + 1)^d of them. The solver stresses the asymmetry: the discriminant does not enter this upper bound; it enters the true count downward.

### 4.2 (B) The additive container: lower bound.

#||{x ∈ o_K: house(x) ≤ M}|| ≥ M^d/r^(d/)² (M ≫_r₀ 1).

Here the solver records only the invocation: writing

||,

P := #||{x ∈ o_K: house(x) ≤ R/C₀}

van der Corput on the lattice o_K (covolume r^(d/)²) gives

P ≥ (R/C₀)^d/ r^(d/)².

No further argument is supplied.

**4.3 (C) Lattice doubling of** U_K.

```
                            ||.
          || ≤ 5_d−1 #
#||U_K(C²)           ||U_K(C)
```

The solver states the general fact first: for a lattice Λ and a symmetric convex body Q in a k–dimensional real vector space,

```
                        ||.
         || ≤ 5k #
#||Λ ∩ 2Q         ||Λ ∩ Q
```

To see this, pick a maximal set {z_i} ⊆ Λ ∩ 2Q whose pairwise differences avoid int Q. The bodies z_i + ¹₂Q are then pairwise disjoint and all lie inside ⁵₂Q, so a volume comparison bounds their number by 5^k. Maximality forces every v ∈ Λ ∩ 2Q to satisfy v − z_i ∈ Λ ∩ Q for some i, i.e.

Λ ∩ 2Q ⊆ z_i + (Λ ∩ Q),

i

which gives the count. Applying this with k = d − 1 (the log–unit lattice inside the trace–zero hyperplane), Q_C₀2 = 2Q_C₀, and noting that the torsion ±1 appears identically on both sides, one obtains

```
                              ||.
          || ≤ 5_d−1 #
#||U_K(C²₀)           ||U_K(C₀)
```

### 4.4 (D) Greedy orbit selection.

```
       (R/C₀)^d
s ≥
      5 ^d⁻¹ m r^(d/)² .
```

The solver’s procedure is greedy: choose x₁,..., x_s ∈ o_K of house ≤ R/C₀ with the property that x_i/x_j /∈ U_K(C²₀) for i̸ = j. By (B) there are at least (R/C₀)^d/r^(d/)² integers of house ≤ R/C₀ to draw from, and each chosen x_i rules out at most #|U_K(C²₀)| further candidates; with (C) this yields

```
        (R/C₀)^d
s ≥
      r^(d/)² · 5 ^d⁻¹ m.
```

For distinctness of B := ⋃_j_≤_s U_K(C₀) x_j: if ux_i = u′x_j with u, u′ ∈ U_K(C₀), then x_i/x_j = u′/u ∈ U_K(C₀) · U_K(C₀)⁻¹ ⊆ U_K(C²₀),

which the selection excludes unless i = j, and then u = u′. Hence the orbits are disjoint and #|B| = ms exactly.

### 4.5 (E) Product set bound.

```
                                )
                       || · (s + 1
#||B · B|| ≤ #||U_K(C²₀)           ≤ 5 ^d⁻¹ m s².
                             2
```

From U_K(C₀) · U_K(C₀) ⊆ U_K(C²₀) we get

```
         ⋃
B · B ⊆ U_K(C²₀) · x_ix_j,
         i≤j
       (_s₊₁)
```

| so the product set is covered by | ₂ | unit–orbits of size #\|U_K(C²₀)\|, whence |
| --- | --- | --- |
| ) |  | ) |
| || ≤ (s + 1 |  | || ≤ (s + 1 |
| #||B·B ·#||U_K(C²₀) |  | ·5 ^d⁻¹m = 5 ^d⁻¹ n² m (1+o(1)). |
| 2 |  | 2 |

### 4.6 (F) Sum set bound.

#||B + B|| ≤ (4R + 1)^d.

Each element of B has house ≤ C₀ · (R/C₀) = R, so every element of B + B has house ≤ 2R; applying (A) with M = 2R gives the display.

The solver then reworks the bookkeeping and flags a repair. With the originally proposed R = 100 C²₀r, combining (D) with n = ms gives

```
                                (            )_d,
                                      √r)2 + 1
n ≥ 5 (20 C₀√r)^d, #|B + B| ≤ (20 C₀
```

so that

```
              (       ₁ )_d
               1 + ₄₀₀_C²₀_r
#|B + B|
           ≤                ,
    n²              25
```

which is never a power saving and in fact exceeds 1 once d ≫ C²₀r. The remedy is to take R = K C²₀r with K ≥ 10³; then

#|B + B| ≤ n² · (O(1)/K)^d,

a genuine power saving as long as r ≤ r₀ stays bounded.

**4.7 (C′), (C′′), (C′′′): the chain for Hypothesis** (U′).

**(C′)** Totally real towers of bounded root discriminant exist.

The solver invokes Martinet’s infinite totally real class–field tower (Golod–Shafarevich), whose root discriminant is an absolute r₀ = O(1); the recorded value is r₀ ≈ 913.

**(C′′)** Along any such tower, Reg_K ≤ O_r₀(1)^d. [unverified chain]

The chain runs

Reg_K ≤ h_K Reg_K = 2¹⁻^d |∆_K|¹/² Res_s₌₁ ζ_K(s),

using h_K ≥ 1 together with the unconditional convexity bound (Rademacher; in the explicit form attributed to Louboutin)

```
                           )_d₋₁
                (e log |∆_K|
Res_s₌₁ ζ_K(s) ≤                ≤ O_r₀(1)^d
                  2(d − 1)
```

valid whenever |∆_K|¹^(/d) ≤ r₀. Putting these together,

Reg_K ≤ 2¹⁻^d r^(d/)² · O_r₀(1)^d = O_r₀(1)^d. 0

At r₀ ≈ 913 the solver’s numerical instantiation reads Reg_K ≤ e⁶^d. This is the step the solver itself tagged [unverified chain].

**(C′′′)** #|U_K(C₀)| ≥ (log C₀)^d⁻¹ · O_r₀(1)⁻^d/ Reg_K, so (C′′) ⇒ (U′).

√

Van der Corput applied to the log–unit lattice (covolume d · Reg_K in the trace–zero hyperplane) gives

```
         || ≥ c (log C₀)^d⁻¹
#||U_K(C₀)     √         .
                 d Reg_K
```

Feeding in (C′′) turns this into #|U_K(C₀)| ≥ O_r₀(1)⁻^d(log C₀)^d⁻¹; choosing C₀ = O_r₀(1) large enough (with log C₀ ≈ 2000 at r₀ ≈ 913) then forces

#||U_K(C₀)|| ≥ (5 + ε)^d

for an absolute ε > 0, which is Hypothesis (U′).

**Remark 4.1.** Per the solver’s own tags reproduced in §1.3: (A), (E), (F) are marked [sketch; verified]; (C), (D) are marked [sketch]; (B) and (C′) are marked [known]; (C′′) is marked [unverified chain].
