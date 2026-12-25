---
title: "Integral points on norm–one tori and the Erdős unit–distance exponent"
source_url: https://www-cdn.anthropic.com/files/4zrzovbb/website/ca35f196125c899a5ad11f011080202a652aef02.pdf
description: "PDF, 13 pages"
---

# Integral points on norm–one tori and the Erdős unit–distance exponent

**Abstract**

For a finite planar set P ⊂ R² let u(P) denote the number of unordered pairs of points of P at Euclidean distance exactly 1, and write u(n) = max{u(P): |P| = n}. Erdős, in 1946, conjectured the upper bound u(n) ≤ n¹⁺^O⁽¹/^(log log)ⁿ⁾. We refute this conjecture: along an infinite sequence of integers n,

```
               log log log n
          ¹⁺^c₀ log log n
u(n) ≥ n
```

with c₀ > 0 an absolute constant. Our point sets are produced by projecting O²_K to R² via a single real embedding of a number field K drawn from an infinite unramified tower of mixed signature and bounded root discriminant. The unit–distance pairs come from O_K–points of the affine conic u²+v² = 1, which form a group of rank r₂(K) — a fixed positive fraction of d = [K: Q]. Applying van der Corput’s theorem turns this rank into e^(Ω()^d^(log log)^d⁾ unit–distance directions, which dominates the remaining e^O⁽^d⁾ losses.

## 1. Introduction

For a finite set P ⊂ R² define the unit–distance count

```
         {                       }
u(P) = # {p, q} ⊂ P : ∥p − q∥ = 1 , u(n) = max u(P).
                                               |P|=n
```

Erdős observed in 1946 that the √n × √n integer grid, after a suitable rescaling, satisfies u(n) ≥ n¹⁺^(c/)^(log log)ⁿ for some absolute c > 0, and conjectured that this was essentially the truth:

u(n) ≤ n¹⁺^O⁽¹/^(log log)ⁿ⁾. (1)

On the upper–bound side, the best result to date is the Spencer–Szemerédi–Trotter bound u(n) = O(n⁴/³).

**Theorem 1.1.** The inequality (1) fails. More precisely, there are absolute constants c₀ > 0 and n₀ and an infinite set N ⊂ Z_≥_n₀ for which

```
             log log log n
          ¹⁺^c₀ log log n
u(n) ≥ n                    (n ∈N).
```

In particular, given any C > 0, there are infinitely many n with u(n) > n¹⁺^(C/)^(log log)ⁿ.

The second statement follows from the first since log log log n tends to infinity. Our construction does not threaten the Spencer–Szemerédi–Trotter ceiling: the exponent we produce is 1 + o(1).

**Idea of the proof.** What drives Erdős’s grid is the fact that the Gaussian integers Z[i] contain many elements of a fixed norm; the supply, however, is controlled by the divisor function, and so is at most exp O(log n/ log log n) for any norm value. We exchange Z[i] for the ring of integers O_K of a number field K of large degree d with at least one real embedding and r₂ ≍ d complex places. In this regime the norm–one torus {u² + v² = 1} acquires infinitely many O_K–rational points, organized into a group of rank r₂. Choosing a real embedding σ: K ↪ R projects each such point to an honest unit vector in R², and van der Corput’s theorem furnishes at least T ^r²/R⁽¹⁾ points with every archimedean valuation in [e⁻^T, e^T ], where R⁽¹⁾ is the covolume of the relevant logarithm lattice. Picking K along an infinite class–field tower keeps the root discriminant bounded; Louboutin’s bound on Res_s₌₁ ζ_K₍_i₎ together with Zimmert’s regulator estimate then limit R⁽¹⁾ ≤ e^O⁽^d⁾. With T ≍ log d this yields e^(Ω()^d^(log log)^d⁾ unit directions, dwarfing the other losses, which are only e^O⁽^d⁾.

## 2. Number–theoretic preliminaries

### 2.1. Number fields, places, and the Minkowski embedding

Let K be a number field of degree d = [K: Q] with ring of integers O_K. Denote its real embeddings by σ₁,..., σ_r₁ and its pairs of complex embeddings by τ₁, ¯τ₁,..., τ_r₂, ¯τ_r₂, so that d = r₁ + 2r₂. We write w for a generic archimedean place of K, setting n_w = 1 if w is real and n_w = 2 if w is complex, and |x|_w for the corresponding normalized

_w |x|ⁿ^w _w = | N_(K/)_Q(x)| for x ∈ K×.

The Minkowski embedding

ι: K −→ R^r¹ × C^r² ∼= R^d,

The product formula then reads absolute value (|x|_σ_k = |σ_k(x)| and |x|_τ_j = |τ_j(x)|).

x �−→ σ₁(x),..., σ_r₁(x), τ₁(x),..., τ_r₂(x),

identifies O_K with a full–rank lattice of covolume 2⁻^r²|∆_K|¹/², where ∆_K = disc(K/Q); see, for example, Neukirch, Algebraic Number Theory, Springer 1999, Prop. I.5.2.

For R > 0 define

B_R := x ∈O_K: |x|_w ≤ R for every archimedean w.

The defining region of B_R under ι is the convex, origin–symmetric body [−R, R]^r¹ ×{|z| ≤ R}^r² ⊂ R^d, whose volume is

vol [−R, R]^r¹ × {|z| ≤ R}^r² = (2R)^r¹(πR²)^r² = 2^r¹π^r²R^d.

(2)

### 2.2. The norm–one torus and its logarithm lattice

Henceforth assume r₁ ≥ 1, which in particular forces i /∈ K (any totally real embedding would send i into R). Set L := K(i), a quadratic extension of degree 2d, with non–trivial Galois element η �→ ¯η; on the level of generators a + bi = a − bi for a, b ∈ K. Because i is imaginary, all archimedean places of L are complex, and we label them as follows.

**Lemma 2.1.** The archimedean places of L split as:

- For each real embedding σ_k of K, a single complex place ˜σ_k of L, represented by

σ⁺ _k: a + bi �→ σ_k(a) + iσ_k(b).

- For each complex embedding τ_j of K, two complex places ˜τ _j⁽¹⁾_j

, ˜τ ⁽²⁾ of L, represented by τ ± _j: a + bi �→ τ_j(a) ± iτ_j(b) respectively.

In total L has r₁ + 2r₂ = d complex places, so r₁(L) = 0 and r₂(L) = d. Furthermore, for every η ∈ L,

```
|¯η|_˜_σ_k = |η|_˜_σ_k, |¯η|_˜_τ₍₁₎ = |η|_˜_τ₍₂₎.                       (3)
                          j          j
```

Proof. Any embedding ψ: K ↪ C has two extensions ψ±: L → C specified by ψ±(i) = ±i, and complex conjugation on C takes ψ⁺ to ψ ⁻. When ψ = σ_k is real, σ_k = σ_k, so σ± _k are complex conjugates and define a single place. When ψ = τ_j is complex, τ_j = ¯τ_j, so the two conjugate pairs {τ ⁺ _j } and {τ − _j } yield two distinct places. Finally, the _j, ¯τ − _j, ¯τ +

identity ψ⁺(¯η) = ψ⁺(a − bi) = ψ(a) − iψ(b) = ψ⁻(η) gives (3).

**Definition 2.2.** Set U ⁽¹⁾ := ζ ∈O×

_L: N_(L/K)(ζ) = ζ ¯ζ = 1.

**Lemma 2.3.** U ⁽¹⁾ is a finitely generated abelian group of rank r₂. Moreover, every ζ ∈ U ⁽¹⁾ satisfies |ζ|_˜_σ_k = 1 for all k and |ζ|_˜_τ₍₁₎ · |ζ|_˜_τ₍₂₎ = 1 for all j.

j j

Proof. By definition, U ⁽¹⁾ is the kernel of N: O× _K. Its image contains (O×

_L →O× _K)² —

because N(ϵ) = ϵ² whenever ϵ ∈O× _L — and so has finite index in O×

_K ⊂O×

_K. Dirichlet’s unit theorem gives rank O×

_L = r₂(L) − 1 = d − 1 and rank O×

_K = r₁ + r₂ − 1; subtracting, rank U ⁽¹⁾ = (d − 1) − (r₁ + r₂ − 1) = r₂. For the valuation identities, ζ ¯ζ = 1 combined with (3) gives |ζ|²_˜_σ_k = |ζ|_˜_σ_k|¯ζ|_˜_σ_k = |ζ ¯ζ|_˜_σ_k = 1 and |ζ|_˜_τ (1)|ζ|_˜_τ₍₂₎ = |ζ|_˜_τ₍₁₎|¯ζ|_˜_τ₍₁₎ = 1.

j j j j

**Definition 2.4.** Introduce the logarithm map

```
                             (         )_r₂
  L : U ⁽¹⁾ −→ R^r², ζ �−→ log |ζ|_˜_τ₍₁₎ _j₌₁,
                                     j
(       )
```

and write R⁽¹⁾ := det L(U ⁽¹⁾) for the covolume of the image lattice inside R^r².

**Lemma 2.5.** L is a homomorphism with finite kernel (precisely the roots of unity inside U ⁽¹⁾), and its image L(U ⁽¹⁾) is a full–rank lattice in R^r².

Proof. That L is a homomorphism is immediate. If L(ζ) = 0 then combining this with Lemma 2.3 forces |ζ|_w = 1 at every archimedean place of L, and Kronecker’s theorem then identifies ζ as a root of unity. Thus ker L is finite, and rank L(U ⁽¹⁾) = rank U ⁽¹⁾ = r₂.

### 2.3. From U ⁽¹⁾ to integral vectors on a circle

For any ζ ∈ L, write ζ = u + iv with u = ¹₂(ζ + ¯ζ) and v = ¹₂_i(ζ − ¯ζ) both in K. **Lemma 2.6.** The rule ζ �→ (2u, 2v) defines a bijection

```
               {                     }
U ⁽¹⁾ ∼ −−→T := (a, b) ∈O²_K : a² + b² = 4 .
```

Proof. Given ζ ∈ U ⁽¹⁾, the quantity 2u = ζ + ¯ζ is Tr_(L/K)(ζ) and lies in O_K, while 2vi = ζ − ¯ζ ∈O_L and, since i ∈O×

_L, the element 2v lies in O_L ∩ K = O_K. A direct calculation gives (2u)² + (2v)² = 4(u² + v²) = 4ζ ¯ζ = 4, so (2u, 2v) ∈T; injectivity is plain.

For the reverse direction, take any (a, b) ∈T and put ζ := ¹₂(a + bi). Then ζ satisfies the integral equation X² − aX + ¹₄(a² + b²) = X² − aX + 1 ∈O_K[X], hence ζ ∈O_L. Furthermore ζ ¯ζ = ¹₄(a² + b²) = 1, so ζ⁻¹ = ¯ζ ∈O_L and ζ ∈ U (1). Since (2u, 2v) = (a, b), the map is surjective.

**Lemma 2.7.** Let ζ ∈ U ⁽¹⁾ satisfy ∥L(ζ)∥_∞ ≤ T, and form (a, b) = (2u, 2v) ∈O²_K as above. Then

|a|_σ_k, |b|_σ_k ≤ 2 (1 ≤ k ≤ r₁), |a|_τ_j, |b|_τ_j ≤ 2e^T (1 ≤ j ≤ r₂).

Proof. At a real place we have σ_k(u)² + σ_k(v)² = σ_k(u² + v²) = 1, so |u|_σ_k, |v|_σ_k ≤ 1. At a complex place, τ ± _j (ζ) = τ_j(u) ± iτ_j(v) gives τ_j(u) = ¹₂(τ + _j (ζ) + τ − _j (ζ)), hence with y_j = log |ζ|_˜_τ₍₁₎,

j

1(

|u|_τ_j ≤ |ζ|_˜_τ₍₁₎ + |ζ|_˜_τ₍₂₎ = ¹₂(e^y^j + e⁻^y^j) = cosh y_j ≤ e|^y^j| ≤ e^T,

2

j j

and similarly for v.

## 3. Four lemmas

Throughout this section K denotes a number field of degree d with r₁ ≥ 1 real and r₂ complex places, and we write γ := ¹_d log |∆_K| for the logarithmic root discriminant. Every constant below depends only on γ and on c := r₂/d ∈ (0, ¹₂], never on d itself.

### 3.1. A packing upper bound

**Lemma 3.1.** For every real M ≥ 1, |B_M| ≤ (2M + 1)^d.

Proof. Endow R^d ∼= R^r¹ ×C^r² with the norm ∥x∥²_∗ := ∑_k |x|²_σ_k +2 ∑_j |x|²_τ_j = ∑_w n_w|x|²_w. For any 0̸ = x ∈O_K the weighted AM–GM inequality yields

```
           ∑
                            (∏           )₁_(/d)
  ∥x∥²_∗      _w n_w|x|²_w
        = ∑              ≥ (|x|²_w)ⁿ^w = | N_(K/)_Q(x)|²^(/d) ≥ 1,
    d           _w n_w
                              w
√                                                                              √
```

so ∥x∥_∗ ≥ d. If in addition x ∈ B_M then ∥x∥²_∗ ≤ M² ∑_w n_w = dM 2, i.e. ∥x∥_∗ ≤ M d.

√

Consequently the images ι(B_M) sit inside the ∥· ∥_∗–ball of radius M d and are pairwise

√

√

separated by at least d in this norm; open ∥· ∥_∗–balls of radius d/2 around them are √ √

then disjoint and contained in the ball of radius M d + d/2, so

```
( √ √ )
      d   ( √ √ )_d
 M d + ₂
         = √d/2 ^M ^d⁺ ^(d/)² = (2M + 1)^d.
```

|B_M| ≤ vol∥·∥∗ (√ )

vol_(∥·∥)_∗ ^d

2

### 3.2. A van der Corput lower bound

The following is the classical refinement of Minkowski’s first theorem that we will need.

**Theorem 3.2** (van der Corput). Let Λ ⊂ Rⁿ be a lattice and let S ⊂ Rⁿ be a bounded, convex, origin–symmetric body. If vol(S) > m · 2ⁿ det Λ for some positive integer m, then S contains at least 2m non–zero points of Λ; in particular |S ∩ Λ| ≥ 2m + 1.

Proof. See J. W. S. Cassels, An Introduction to the Geometry of Numbers, Springer 1971, Ch. III, Theorem II (p. 71); or P. M. Gruber and C. G. Lekkerkerker, Geometry of Numbers, 2nd ed., North–Holland 1987, §6, Theorem 1. The original reference is J. G. van der Corput, Acta Arith. **2** (1936), 145–146.

**Corollary 3.3.** Under the hypotheses of Theorem 3.2, if vol(S) ≥ 2·2ⁿ det Λ then |S∩Λ| ≥ vol(S)/(2ⁿ det Λ).

Proof. Set m = ⌊vol(S)/(2ⁿ det Λ)⌋− 1 ≥ 1 when vol(S)/(2ⁿ det Λ) is an integer, and m = ⌊vol(S)/(2ⁿ det Λ)⌋ otherwise. In both cases m ≥ vol(S)/(2ⁿ det Λ) − 1, and so |S ∩ Λ| ≥ 2m + 1 ≥ 2 vol(S)/(2ⁿ det Λ) − 1 ≥ vol(S)/(2ⁿ det Λ).

**Lemma 3.4.** There exists a constant R₀ = R₀(γ, c) such that for all R ≥ R₀,

```
        ( )_r₂
                R^d
|B_R| ≥ ^π₂
             |∆_K|¹/² .
```

Proof. We apply Corollary 3.3 with Λ = ι(O_K) ⊂ R^d and S = ι(B_R). Using (2) and the identity det Λ = 2⁻^r²|∆_K|¹/²,

( )_r₂

vol(S)

```
              2^r¹π^r²R^d                           R^d
                                         = π₂
2^d det Λ = 2^d · 2⁻^r²|∆_K|¹/² = 2^r¹⁺^r²π^r²R^d 2^d|∆_K|¹/² |∆_K|¹/² .
```

The requisite hypothesis vol(S) ≥ 2 · 2^d det Λ is equivalent to (π/2)^r²R^d ≥ 2|∆_K|¹/², that is R ≥ 2|∆_K|¹/²(2/π)^r²)¹^(/d) ≤ 2¹^(/d)e^(γ/)²(2/π)^c =: R₀.

### 3.3. Upper bound for R⁽¹⁾

We recall two classical inputs.

**Theorem 3.5** (Louboutin). For any number field E of degree n ≥ 2,

```
                                  )_n₋₁
                       (e log |∆_E|
κ_E := Res_s₌₁ ζ_E(s) ≤                .
                         2(n − 1)
```

Proof. S. Louboutin, Explicit upper bounds for residues of Dedekind zeta functions and values of L–functions at s = 1, and explicit lower bounds for relative class numbers of CM–fields, Canad. J. Math. **53** (2001), 1194–1222, Theorem 1.

**Theorem 3.6** (Zimmert). There exists an absolute constant c_Z > 0 for which R_E ≥ c_Z holds at every number field E̸ = Q satisfying r₁(E) + r₂(E) ≥ 2.

Proof. R. Zimmert, Ideale kleiner Norm in Idealklassen und eine Regulatorabschätzung, Invent. Math. **62** (1981), 367–380, Satz 3, gives R_E/w_E ≥ 0.02 e⁰.¹^r²⁽^E⁾ (in fact more); combined with w_E ≥ 2 this yields R_E ≥ 2 · 0.02 = 0.04. One may take c_Z = 0.04.

**Lemma 3.7.** With L = K(i) and R⁽¹⁾ as in Definition 2.4,

```
         · R_L ≤ w_K
R⁽¹⁾ ≤ w^K         R_L.
      2^r² R_K c_Z
```

In particular there is a constant C₁ = C₁(γ) such that R⁽¹⁾ ≤ e^C¹^d holds for all sufficiently large d.

Proof. Write ℓ∗_L: O×

_L → R^d, η �→ (2 log |η|_w)_w, and ℓ∗_K: O× _K → R^r¹⁺^r², ϵ �→ (n_v log |ϵ|_v)_v,

for the standard logarithm embeddings. Their images lie in the hyperplanes H_L := {x:

_w x_w = 0} and H_K := {y: ∑_v y_v = 0} respectively, and (cf. Neukirch, op. cit., Ch. I, §7)

) √

covol_H_L ℓ∗_L(O×

_L) = d R_L, covol_H_K ℓ∗_K(O×

_K) = √r₁ + r₂ R_K. (4)

(For a rank–(m−1) lattice inside {∑ x_i = 0} ⊂ R^m whose rows sum to zero, all (m−1) × (m−1) minors share a common absolute value R, and the hyperplane covolume equals √m R; for ℓ∗_L that common value is R_L by the definition of the regulator.)

Set H′ := {x ∈ R^d: x_˜_σ_k = 0, x_˜_τ₍₁₎ + x_˜_τ₍₂₎ = 0 ∀k, j}, an r₂–dimensional subspace contained in H_L. By Lemma 2.3, ℓ∗_L(U (1)) ⊂ H′. Let

j j

A := H′ ∩ ℓ∗_L(O× _L), B := ℓ∗_L(O× _L).

Then A ⊂ B is a sublattice of rank r₂, the short exact sequence 0 → A → B → B/A → 0 produces a full–rank lattice B/A inside H_L/H′, and

covol_H_L(B) = covol_H′(A) · covol_H_L_(/H)′(B/A).

(5)

Index [A: ℓ∗_L(U (1))]. For η ∈O×

_L, the condition ℓ∗_L(η) ∈ H′ holds exactly when | N_(L/K)(η)|_v = 1 at every archimedean v of K, equivalently when N_(L/K)(η) ∈ µ_K (the roots of unity of K). Hence A = ℓ∗_L({η: N η ∈ µ_K}), and since U (1) is the full kernel of N |_O×,

L

A: ℓ∗_L(U (1)) ≤ {η: N η ∈ µ_K}: U ⁽¹⁾] ≤|µ_K| = w_K,

the last step because N embeds the quotient into µ_K.

Covolume of B/A. Define N_∗: R^d → R^r¹⁺^r² by (N_∗x)_σ_k = x_˜_σ_k and (N_∗x)_τ_j = x_˜_τ₍₁₎ +

j

_x_˜_τ₍₂₎; a place–by–place check with Lemma 2.1 confirms that N_∗ ◦ ℓ∗_L = ℓ∗_K ◦ N_(L/K) on O× _L.

j

Its kernel is H′, so N_∗ induces a linear isomorphism H_L/H′ ∼

−→ H_K. In the orthonormal √

√ basis {e_˜_σ_k}∪{f_j := (e_˜_τ₍₁₎ +e_˜_τ₍₂₎)/ 2} of (H′)⊥ ⊂ R^d, N_∗e_˜_σ_k = e_σ_k and N_∗f_j = 2 e_τ_j, so

j j

N_∗|₍_H′₎⊥ is diagonal with determinant 2^r²/². Decomposing (H′)⊥ = ( (H′)⊥ ∩ H_L) ⊕ R**1_L** and R^r¹⁺^r² = H_K ⊕R**1_K** (where **1_•** is the all–ones vector), one verifies N^T_∗ **1_K** = **1_L**|₍_H′₎⊥, hence N_∗ (H′)⊥ ∩ H_L = H_K; a block–triangular calculation then yields

||det(

J := N_∗: H_L/H′ → H_K)|| = 2^r²/² _d r₁+r₂.

The map N_∗ sends B/A isomorphically onto ℓ∗_K(N(O×

_L)), which sits inside ℓ∗_K(O× _K) at index Q′ := [ℓ∗_K(O×

_K): ℓ∗_K(N(O×

_L))] ≥ 1. Therefore

```
(         )
 ℓ∗_K(N(O× _L)) = Q′√r₁ + r₂ R_K = Q′√d R_K
```

covol_H_L_(/H)′(B/A) = covol^H^K

.

2r₂/2

J

J

Assembling. Substituting (4) and the last two paragraphs into (5),

√ d R_L

Q_′√

covol_H′ ℓ∗_L(U (1)) ≤ w_K covol_H′(A) = w_K · d R_K/2_r₂_/₂ = 2^r²/² w^K R^L.

Q′R_K

On U ⁽¹⁾ one has L = ¹₂ · π ◦ ℓ∗_L, with π: H′ → R^r², x �→ (x_˜_τ (1))_j; in the orthonormal basis

j

√

1 √

e′_j := (e_˜_τ (1) − e_˜_τ₍₂₎)/ 2 of H′, πe′_j = ₂e_j, so | det π| = 2⁻^r²/² and

```
j    j
                           (      ) w_K         ≤ w_K · R_L
```

R⁽¹⁾ = det L(U ⁽¹⁾) = 2⁻^r² · 2⁻^r²/² · covol_H′ ℓ∗_L(U (1)) ≤ 2_r₂Q_′ · R^L R_K 2^r² R_K.

This is the first claimed inequality; the second follows from Theorem 3.6 (applicable because r₁ + r₂ ≥ 2).

For the asymptotic estimate, the analytic class number formula h_LR_L = w_L|∆_L|¹/²κ_L/(2π)^d (recall every place of L is complex) gives

```
R_L ≤ h_LR_L = w^L|∆^L|¹/² κ_L.                   (6)
                 (2π)^d
```

The conductor–discriminant formula yields |∆_L| = |∆_K|² N_(K/)_Q(d_(L/K)), and d_(L/K) | (4)O_K (the discriminant of X² + 1), so |∆_L| ≤ 4^d|∆_K|² = 4^de²^(γd) and log |∆_L| ≤ (2γ + 2 log 2)d. Theorem 3.5 applied with n = 2d now gives

```
     (
                )2d−1 (          )₂_d
      e(2γ+2 log 2)d
κ_L ≤ ₂₍₂_d₋₁₎       ≤ e(γ + log 2)
```

for d ≥ 1. Finally w_E ≤ 2[E: Q]² for any number field E — since µ_m ⊂ E forces ϕ(m) | [E: Q], hence m ≤ 2[E: Q]² — so w_L ≤ 8d² and w_K ≤ 2d². Putting all of this together,

```
R₍₁₎ ≤ 2d² · 8d² · 2^de^(γd) · (e(γ + log 2))²^d ₌_e_C₁_d₊_O_((log)_d₎
        c_Z             (2π)^d
```

with C₁ := log 2 + γ − log(2π) + 2 + 2 log(γ + log 2), a constant that depends only on γ.

### 3.4. Counting bounded–height points of U ⁽¹⁾

**Lemma 3.8.** For T > 0 put D(T) := #{ζ ∈ U ⁽¹⁾: ∥L(ζ)∥_∞ ≤ T}. If T ≥ (2R⁽¹⁾)¹^(/r)², then D(T) ≥ T ^r²/R⁽¹⁾.

Proof. Because ker L is finite, D(T) ≥ # L(U ⁽¹⁾) ∩ [−T, T]^r². Applying Corollary 3.3 with Λ = L(U ⁽¹⁾) ⊂ R^r² — full–rank by Lemma 2.5, of determinant R⁽¹⁾ — and S = [−T, T]^r², the ratio vol(S)/(2^r² det Λ) = T ^r²/R⁽¹⁾ ≥ 2 by hypothesis, and the lemma follows.

## 4. The point set and the key inequality

Fix a real embedding σ = σ₁: K ↪ R, and for M ≥ 4 define

```
            {(₁                           }
                         )
P = P_(K,M) := ₂σ(x), ¹₂σ(y) : (x, y) ∈ B_M × B_M ⊂ R².
```

Injectivity of σ gives |P| = |B_M|² =: n.

**Proposition 4.1.** With T := log(M/4),

u(P) ≥ ¹₂ D(T) · |B_(M/)₂|².

Proof. Pick ζ ∈ U ⁽¹⁾ with ∥L(ζ)∥_∞ ≤ T and let (a, b) ∈O²_K be the corresponding pair from Lemma 2.6. Lemma 2.7 then bounds |a|_w, |b|_w ≤ max(2, 2e^T) = M/2 at every archimedean w (since M ≥ 4).

Given any (x, y) ∈ B_(M/)₂ × B_(M/)₂, set p := ( ¹₂σ(x), ¹₂σ(y)) and q := ( 1₂σ(x + a), ¹₂σ(y + b)). Then p ∈ P because B_(M/)₂ ⊂ B_M, and |x + a|_w ≤|x|_w + |a|_w ≤ M/2 + M/2 = M at every w, so (x + a, y + b) ∈ B_M × B_M and q ∈ P as well. A direct computation gives

```
             (
∥p − q∥² = ¹ σ(a)² + σ(b)²) = ¹₄ σ(a² + b²) = ¹₄ · 4 = 1.
            4
```

Hence the map

Φ: {ζ: ∥L(ζ)∥_∞ ≤ T} × (B_(M/)₂ × B_(M/)₂) −→{(p, q) ∈ P × P: ∥p − q∥ = 1} sending (ζ, (x, y)) to the pair (p, q) above is well–defined. It is also injective: from (p, q) one recovers (x, y) via injectivity of σ, then (a, b) = (x′−x, y′−y) where (x′, y′) corresponds to q, and finally ζ by inverting Lemma 2.6. Hence the number of ordered unit–distance pairs in P is at least D(T) · |B_(M/)₂|², and u(P) is half this count.

**Proposition 4.2.** There is a constant C₂ = C₂(γ, c) > 0 such that for every M ≥ max(4, 2R₀) (with R₀ from Lemma 3.4),

```
u(P) ₁
    ≥ ₂ D(T) · e⁻^C²^d, T = log(M/4).
 n
```

Proof. Combining Proposition 4.1 with Lemmas 3.1 and 3.4 (the latter applied with R = M/2 ≥ R₀),

- |B_(M/)₂|²

u(P) ≥ D(T) |B_M|₂ ≥ D(T) · (π/2)²^r²(M/2)²^d n

2

2 |∆_K| (2M + 1)²^d.

The trivial bound (M/2)/(2M + 1) ≥ 1/6 for M ≥ 1 gives (M/2)/(2M + 1))²^d ≥ 6⁻²^d, and so u(P) ≥ D(T) · (π/2)²^r²

|∆_K| · 36_d = D(T) exp 2r₂ log ^π₂ − γd − d log 36;

n

2

2

we may take C₂ = γ + log 36 − 2c log(π/2).

## 5. An infinite family of number fields

**Proposition 5.1.** There exist a real number γ_⋆ > 0, a rational c_⋆ ∈ (0, ¹₂), and an infinite sequence of number fields (K_m)_m_≥₀ with d_m := [K_m: Q] →∞, such that for each m:

- (i) r₁(K_m) ≥ 1 and r₂(K_m) = c_⋆ d_m;
- (ii) ¹ _d_m log |∆_K_m| ≤ γ_⋆.

The proof spans the rest of the section.

### 5.1. An infinite totally real 2–class–field tower

**Theorem 5.2** (Golod–Shafarevich criterion). Let F be a number field and p a prime. If

```
                 √
  ( )
d_p Cl(F) > 2 + 2 r₁(F) + r₂(F) + δ_p(F) ,
```

where δ_p(F) = 1 when µ_p ⊂ F and 0 otherwise, then the Hilbert p–class–field tower F = F₀ ⊂ F₁ ⊂ F₂ ⊂· · · is infinite.

Proof. E. S. Golod and I. R. Shafarevich, On the class field tower (Russian), Izv. Akad. Nauk SSSR Ser. Mat. **28** (1964), 261–272, show that a pro–p group G with d(G) generators and r(G) relations is infinite whenever r(G) < d(G)²/4. Taking G to be the Galois group of the maximal unramified p–extension of F gives d(G) = d_p(Cl(F)), and Shafarevich’s relation–rank bound,

r(G) ≤ d(G) + dim_F_p O×

_F ⊗ F_p = d(G) + (r₁ + r₂ − 1) + δ_p, controls r(G) (see P. Roquette, On class field towers, in Cassels–Fröhlich, Algebraic Number Theory, Academic Press 1967, Ch. IX, Theorems 1–3, or H. Koch, Galois Theory of p–Extensions, Springer 2002, Theorem 11.16). Solving d(G)+(r₁ +r₂ −1+δ_p) < d(G)²/4 recovers the stated criterion.

√

**Lemma 5.3.** There exists a real quadratic field F₀ = Q( D) whose Hilbert 2–class–field tower is infinite.

Proof. Let D > 0 be squarefree with exactly t distinct prime divisors. Gauss’s genus theory (see e.g. D. A. Cox, Primes of the Form x² + ny², Wiley 1989, Prop. 3.11) gives d₂(Cl⁺(F₀)) = t−1 for the narrow class group. The natural surjection Cl⁺(F₀) ↠ Cl(F₀) has kernel of order at most 2 (generated by the narrow class of a totally positive non–square unit, when one exists), so d₂(Cl(F₀)) ≥ t−2. In the real quadratic case r₁ = 2, r₂ =

√

0, δ₂ = 1, and Theorem 5.2 demands d₂(Cl(F₀)) > 2 + 2 3, equivalently d₂(Cl(F₀)) ≥ 6. Taking t = 8 — for instance with D = 3 · 5 · 7 · 11 · 13 · 17 · 19 · 23 — yields d₂(Cl(F₀)) ≥ 6, and the tower is therefore infinite.

Fix such an F₀ and its tower F₀ ⊂ F₁ ⊂· · ·. Each step is unramified at every place, including at infinity, so every F_m remains totally real, and |∆_F_m|¹/[^F^m:^Q] = |∆_F₀|¹/² for all m.

### 5.2. The quadratic twist

√

√

Put α := D ∈ F₀. Its two real embeddings carry α to ± D, so it has one positive and one negative real conjugate.

**Lemma 5.4.** α is not a square in F_m for any m ≥ 0.

Proof. The extension F₀(√α)/F₀ is ramified at the real place at which α < 0 (where the place becomes complex), and so cannot be contained in any everywhere–unramified extension of F₀. Since F_m/F₀ is everywhere unramified, we conclude √α /∈ F_m.

**Definition 5.5.** For each m ≥ 0, set K_m := F_m(√α).

**Lemma 5.6.** For every m ≥ 0:

- (a) [K_m: Q] = 2[F_m: Q]; in particular d_m = [K_m: Q] →∞.
- (b) K_m/K₀ is everywhere unramified; consequently |∆_K_m|¹^(/d)^m = |∆_K₀|¹^(/d)⁰ =: e^γ⋆.
- (c) r₁(K_m) = ¹₂d_m and r₂(K_m) = ¹₄d_m.
- (d) i /∈ K_m.

Proof. (a) Lemma 5.4 gives [K_m: F_m] = 2.

- (b) The fields F_m and K₀ = F₀(√α) are linearly disjoint over F₀ (again by Lemma 5.4), so K_m = F_m · K₀ and Gal(K_m/K₀) ∼= Gal(F_m/F₀). Unramifiedness behaves well under base change: for any place w of K₀ lying over a place v of F₀, the completion (K_m)_W /(K₀)_w is contained in (F_m)_W_′ · (K₀)_w/(K₀)_w for suitable W, W ′, and the compositum of the unramified extension (F_m)_W_′/(F₀)_v with (K₀)_w is unramified over (K₀)_w (unramifiedness of local extensions is preserved by base change; see Neukirch, op. cit., Prop. II.7.2). This applies at all places, infinite included, so K_m/K₀ is everywhere unramified and |∆_K_m| = |∆_K₀|[^K^m:^K⁰].
- (c) Each real place ˜σ of F_m lies above a unique real place σ₀ of F₀, with ˜σ(α) = σ₀(α). Over the [F_m: F₀] places of F_m above the real place of F₀ where σ₀(α) > 0, K_m has 2[F_m: F₀] real places; over the [F_m: F₀] places above the place where σ₀(α) < 0, K_m has [F_m: F₀] complex places. Summing these contributions with the one–positive–one–negative sign data gives r₁(K_m) = 2[F_m: F₀], r₂(K_m) = [F_m: F₀], and d_m = 2[F_m: Q] = 4[F_m: F₀], proving (c).
- (d) Suppose, for contradiction, i = a + b√α with a, b ∈ F_m. Squaring gives −1 = a² + b²α + 2ab√α, so (by Lemma 5.4) 2ab = 0. If b = 0, then a² = −1 is impossible in the totally real F_m. If a = 0, then α = −1/b² is totally negative in F_m, contradicting √

σ₀(α) = D > 0 at one real place of F₀.

1

Proof of Proposition 5.1. Take c_⋆ = ¹₄ and γ_⋆ = log |∆_K₀|, where K₀ = Q(D¹/⁴) with

d₀

D as in Lemma 5.3. Then Lemma 5.6 verifies (i)–(ii).

Remark 5.7. Concretely, |∆_K₀| divides 256 D³ (the discriminant of X⁴ − D), so e^γ⋆ ≤ 4D³/⁴. For D = 3 · 5 · 7 · 11 · 13 · 17 · 19 · 23 this is a finite, if large, number. We make no attempt to optimise γ_⋆.

## 6. Proof of the main theorem

Let (K_m), c_⋆ = ¹₄, γ_⋆ be as supplied by Proposition 5.1. Write d = d_m, K = K_m, r₂ = c_⋆d, and let C₁ = C₁(γ_⋆), C₂ = C₂(γ_⋆, c_⋆) be the constants appearing in Lemma 3.7 and Proposition 4.2. Fix once and for all A := 2.

**Lemma 6.1.** There exists d_⋆ = d_⋆(γ_⋆) such that for every m with d_m ≥ d_⋆, setting M := d^A and T := log(M/4):

- (i) M ≥ max(4, 2R₀) and T ≥ (2R⁽¹⁾)¹^(/r)²;
- (ii) log D(T) ≥ c_⋆d log log d − C₁d − d;
- (iii) log n ≤ 2Ad log d + 3d, and log n ≥ 2Ad log d − (γ_⋆ + 1)d;
- (iv) log(u(P)/n) ≥ c_⋆d log log d − (C₁ + C₂ + 2)d.

Proof. (i) R₀ = R₀(γ_⋆, c_⋆) is a constant, and M = d² ≥ max(4, 2R₀) for d large. Lemma 3.7 gives (2R⁽¹⁾)¹^(/r)² ≤ (2e^C¹^d)¹/⁽^c⋆^d⁾ = 2¹/⁽^c⋆^d⁾e^C¹^(/c)⋆, which is bounded, while T = A log d − log 4 →∞, so (i) holds once d ≥ d_⋆.

- (ii) By Lemma 3.8 and part (i), D(T) ≥ T ^r²/R⁽¹⁾. Hence

log D(T) ≥ r₂ log T − log R⁽¹⁾ ≥ c_⋆d log(A log d − log 4) − C₁d ≥ c_⋆d log log d − C₁d − d

for d large, using log(A log d − log 4) ≥ log log d − 1/c_⋆ eventually.

- (iii) Lemma 3.1 gives n = |B_M|² ≤ (2M + 1)²^d ≤ (3M)²^d, so log n ≤ 2d log(3d^A) = 2Ad log d + 2d log 3 ≤ 2Ad log d + 3d. In the opposite direction, Lemma 3.4 (applicable by (i)) gives n ≥ (π/2)²^r²M²^d/|∆_K|, so log n ≥ 2Ad log d + 2r₂ log(π/2) − γ_⋆d ≥ 2Ad log d − (γ_⋆ + 1)d.
- (iv) From Proposition 4.2 together with (ii), log(u(P)/n) ≥ log D(T) − C₂d − log 2 ≥ c_⋆d log log d − (C₁ + C₂ + 2)d.

Proof of Theorem 1.1. Set C₃ := C₁ + C₂ + 2 and c₀ := c_⋆/(12A) = 1/96. Take m large enough that d = d_m ≥ d_⋆ and c_⋆ log log d ≥ 2C₃, and put n = n_m = |B_dA|² and P = P_K_m_(,d)A as above. Lemma 6.1(iv) then gives

```
log u(P) ₁
        ≥ ₂c_⋆d log log d.
    n
```

By Lemma 6.1(iii), for large d we have ¹₂ · 2Ad log d ≤ log n ≤ 3Ad log d and ¹₂ log d ≤ log log n ≤ 2 log d. Therefore

```
                            1
log(u(P)/n)                 ₂c_⋆d log log d             c_⋆
              · log log n ≥               · ¹₂ log d = 12A log log d = c₀ log log d.
    log n                     3Ad log d
```

Since log log n ≤ 2 log d, log log d ≥ ¹₂ log log n − log 2 ≥ ¹₂ log log log n for n large (using log log n ≥ log log log n). More directly, the inequality log d ≥ ¹₂ log log n yields log log d ≥ log log log n − log 2. Combining,

```
                                                             2 · log log log n
u(n) ≥ u(P) ≥ n¹⁺^c⁰^((log log)^d⁾/^(log log)ⁿ ≥ n¹⁺^c⁰
```

for all sufficiently large m. As m →∞, n_m →∞ by Lemma 6.1(iii), so the set N := {n_m: m large} is infinite. Replacing c₀ by c₀/2 delivers the first statement of the theorem.

For the second statement: given C > 0, choose m large enough that also c₀ log log d_m > C. Then with n = n_m,

```
log(u(n)/n)
            · log log n > C,
   log n
```

which is to say u(n) > n¹⁺^(C/)^(log log)ⁿ.

## 7. Consistency with known bounds

**Proposition 7.1.** For the point sets P = P_K_m_(,d)A_m constructed above, u(P) = n¹⁺^o⁽¹⁾ as m →∞; in particular u(P) ≤ n⁴/³ for all m large enough.

Proof. By Lemma 6.1(iii)–(iv), log(u(P)/n) ≤ log D(T) ≤ r₂ log(2T) + O(d) (trivially

(_n)

D(T) ≤|{ζ}| is finite and any crude bound suffices); even more simply, u(P) ≤₂ implies log(u(P)/n) ≤ log n, while our lower bound log(u(P)/n) ≥ Ω(d log log d) combined with log n = Θ(d log d) gives log(u(P)/n)/ log n = O(log log d/ log d) = o(1). Thus u(P) = n¹⁺^o⁽¹⁾ ≪ n⁴/³.

## 8. Concluding remarks

Remark 8.1. The threshold d_⋆ in Lemma 6.1 depends doubly–exponentially on γ_⋆ and hence on the chosen base field F₀; in absolute terms it is astronomically large. No optimisation of constants has been attempted. Our construction shows that u(n) ≥ n^(1+Ω(log log log)^(n/)^(log log)ⁿ⁾ along a sparse sequence; we leave open whether u(n) = n^(1+Θ(log log log)^(n/)^(log log)ⁿ⁾, or whether a further iterated logarithm can be extracted.

Remark 8.2. The mechanism differs in spirit from Erdős’s. In the Z[i] grid, the unit–distance directions are the set {α ∈ Z[i]: |α|² = r} for a highly composite r; this is a single orbit of divisors of r under the finite unit group {±1, ±i}, and its size is dictated by the divisor function. Over K, the unit group of the relevant order acquires positive rank r₂ = c_⋆d, and van der Corput’s theorem translates that rank into a count of bounded–height directions growing as (log M)^c⋆^d rather than exp(O(log M/ log log M)). The cost is an e^O⁽^d⁾ loss in the overlap ratio, which is dominated as soon as log log d exceeds a constant depending only on γ_⋆.

Remark 8.3 (On the cited inputs). All four external inputs are unconditional and classical: van der Corput’s theorem (1936), Louboutin’s residue bound (2001), Zimmert’s regulator bound (1981), and the Golod–Shafarevich criterion (1964) applied via Gauss’s genus theory at the base field. Precise page/theorem references have been supplied throughout. The proof of Lemma 3.7 contains a detailed covolume computation; a reader content with the cruder estimate R⁽¹⁾ ≤ e^O^γ⁽^d⁾ may replace that computation by the observation that each normalisation factor present is bounded by d^O⁽¹⁾ · 2^O⁽^d⁾, which is absorbed.
