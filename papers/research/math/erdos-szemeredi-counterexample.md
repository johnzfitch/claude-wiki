---
title: "A Counterexample to the Erdős–Szemerédi n^(2−ε) Sum–Product Bound over R"
source_url: https://www-cdn.anthropic.com/files/4zrzovbb/website/598c5c858faf42137f623ccf5106493bacc9317d.pdf
description: "PDF, 8 pages"
---

# A Counterexample to the Erdős–Szemerédi n^(2−ε) Sum–Product Bound over R

**A COUNTEREXAMPLE TO THE ERD˝OS–SZEMER´EDI** n²⁻^ε **SUM–PRODUCT BOUND OVER** R

Abstract. We show that the Erd˝os–Szemer´edi sum–product conjecture over R — asserting that for every ε > 0 all sufficiently large finite sets A ⊂ R satisfy max(|A + A|, |A · A|) ≥|A|²⁻^ε — is false for a fixed absolute ε. Concretely, taking ε₀ = 10⁻⁵ we exhibit an infinite family of finite sets A ⊂ R with max(|A + A|, |A · A|) < |A|²⁻^ε⁰. The sets are orbits of units acting on a fixed box of algebraic integers inside totally real number fields of growing degree and bounded root discriminant, drawn from an infinite unramified 2-class-field tower. All inputs are classical and unconditional: geometry of numbers, Dirichlet’s unit theorem, the analytic class number formula, Louboutin’s residue bound, genus theory, and the Golod–Shafarevich criterion. The examples are consistent with the known lower bounds max(|A+A|, |A·A|) ≫|A|⁴/³⁺^c; the degree of the number field must grow like log |A|, so the mechanism is invisible in the bounded-degree regime.

1. Introduction

For a finite set A ⊂ R write A + A = {a + b: a, b ∈ A} and A · A = {ab: a, b ∈ A}. The sum–product phenomenon asserts that at least one of these two sets must be substantially larger than A itself. Erd˝os and Szemer´edi conjectured that max(|A + A|, |A · A|) ≥|A|²⁻^o⁽¹⁾; equivalently:

For every ε > 0 there exists n₀ such that every finite A ⊂ R with |A| = n ≥ n₀ satisfies max(|A + A|, |A · A|) ≥ n²⁻^ε.

We disprove this conjecture: the statement fails already for a single fixed value of ε.

**Theorem 1.1** (Main Theorem). There is an absolute constant ε₀ > 0 (one may take ε₀ = 10⁻⁵) and an infinite set N ⊂ N such that for every n ∈N there is a finite set A ⊂ R with |A| = n and max |A + A|, |A · A| < n²⁻^ε⁰.

In particular, for ε = ε₀ there is no n₀ as in the displayed statement.

**Strategy.** Fix a totally real number field K of degree d with ring of integers O_K and real embeddings σ₁,..., σ_d. We build a set A = σ₁(U · X), where U is a set of units all of whose conjugates lie in a fixed band [e⁻^Θ, e^Θ], and X is a fixed box of algebraic integers. Three elementary mechanisms operate.

- (1) Sums are controlled by a box. All elements have conjugates bounded by a fixed H = H(Θ), independent of |A|. Distinct algebraic integers are 1-separated in the Minkowski sup-norm, so a box of radius M contains at most (2M + 1)^d integers. Hence |A + A| ≤ (4H + 1)^d, a bound independent of how many points A packs into its box.
- (2) Products are controlled by the unit group. Since A = U·X, we have A·A ⊆ (U·U)·(X·X), and U · U is again a band of units; a covering argument shows passing from U to U · U costs at most a factor 5^d. Thus |A · A| ≤ 5^d|U||X|², while |A|² = |U|²|X|²: the product set is smaller than |A|² by a factor ≍|U|5⁻^d.
- (3) Unique factorisation fixes the size. Choosing X ⊂ 1 + mO_K with m larger than the house of any ratio of two units of U forces the representation a = ux to be unique, so |A| = |U||X| exactly.

To beat the exponent 2 we need |U| ≥ e^(cd) for units of constant height bound Θ, while all losses (5^d, box-count discrepancies, |∆_K|) are e^O⁽^d⁾. The decisive input is a regulator bound Reg_K ≤ e^(Cd) with an absolute constant C; then the rank-(d − 1) unit lattice, of covolume ≍ Reg_K, has at least Θ^d⁻¹/(3d Reg_K) ≥ e^((log Θ)⁻^C⁻^o⁽¹⁾⁾^d points in the cube of side 2Θ. Choosing log Θ > C +log 5 makes the product-set saving a genuine power of n = |A|. The regulator bound follows for any field of bounded root discriminant from the analytic class number formula, Louboutin’s residue bound, and h_K ≥ 1; infinitely many totally real fields of bounded root discriminant with d →∞ arise from the Golod–Shafarevich infinite class field tower.

Throughout, A = σ₁(S) for a finite S ⊂ K, and since σ₁ is an injective field homomorphism we have |A| = |S|, |A + A| = |S + S|, |A · A| = |S · S|, with the latter computed inside K. We therefore do all counting inside K without further comment.

2. Number-theoretic preliminaries

2.1. **Boxes of algebraic integers.** Let K be a totally real number field of degree d ≥ 2 with real embeddings σ₁,..., σ_d: K → R, ring of integers O_K and discriminant ∆_K. Let

ι: K → R^d, ι(x) = (σ₁(x),..., σ_d(x)),

be the Minkowski embedding, and for M > 0 put

```
B_M := {x ∈O_K : |σ_i(x)| ≤ M for i = 1, . . . , d}.
                                  √
```

**Fact 2.1.** ι(O_K) is a full-rank lattice in R^d of covolume |∆_K|.

See e.g. Neukirch, Algebraic Number Theory, Prop. I.5.2; for a totally real field all embeddings are real, so no factor 2⁻^r² appears.

**Lemma 2.2** (packing bound). For every M ≥ 0, |B_M| ≤ (2M + 1)^d.

Proof. If x̸ = y in O_K, then x − y is a nonzero algebraic integer, so its norm N(x − y) = _i σ_i(x − y) is a nonzero rational integer; hence ∏_i |σ_i(x − y)| ≥ 1 and max_i |σ_i(x − y)| ≥ 1.

Thus the points ι(x), x ∈ B_M, lie in [−M, M]^d and are pairwise at sup-distance ≥ 1. The open axis-parallel unit cubes centred at these points are pairwise disjoint and lie in [−M − ¹₂, M + ¹₂]^d, of volume (2M + 1)^d; each has volume 1, so there are at most (2M + 1)^d points.

□

**Theorem 2.3** (van der Corput). Let Λ ⊂ Rⁿ be a full-rank lattice and S ⊂ Rⁿ a bounded convex body symmetric about the origin. If vol(S) > m · 2ⁿ det Λ for a positive integer m, then S contains at least 2m nonzero points of Λ.

See van der Corput, Acta Arith. 2 (1936), 145–146, or Cassels, An Introduction to the Geometry of Numbers, Ch. III, Thm. II. For m = 1 this is Minkowski’s first theorem.

**Corollary 2.4.** In the setting of Theorem 2.3, if vol(S) ≥ 2ⁿ⁺¹ det Λ then

vol(S)

```
#(S ∩ Λ) ≥
             2ⁿ det Λ.
```

Proof. Put q := vol(S)/(2ⁿ det Λ) ≥ 2 and m := ⌈q⌉− 1 ≥ 1. Then m < q, so Theorem 2.3 gives at least 2m nonzero lattice points in S; adding the origin, #(S ∩ Λ) ≥ 2m + 1 ≥ 2(q − 1) + 1 ≥

q.

□

**Lemma 2.5** (box lower bound). If M^d ≥ 2 |∆_K|, then |B_M| ≥ M^d/ |∆_K|.

Proof. Apply Corollary 2.4 to Λ = ι(O_K) (covolume |∆_K| by Fact 2.1) and S = [−M, M]^d, of volume (2M)^d = 2^dM^d ≥ 2^d⁺¹√|∆_K|. This gives #(S∩Λ) ≥ (2M)^d/(2^d√|∆_K|) = M^d/ |∆_K|, and every lattice point of S is ι(x) for some x ∈ B_M.

□

2.2. **Units: a counting lower bound and a doubling upper bound.** Let O×

_K be the unit group and

```
                         (                         )
ℓ : O× _K → R^d, ℓ(u) = log |σ₁(u)|, . . . , log |σ_d(u)| .
```

Since |N(u)| = 1, the image lies in the hyperplane H := {v ∈ R^d: v₁ + · · · + v_d = 0}.

**Fact 2.6** (Dirichlet’s unit theorem). For a totally real field of degree d we have ker(ℓ) = {±1} and Λ_U := ℓ(O×

_K) is a full-rank lattice in the (d − 1)-dimensional space H. For a fundamental system u₁,..., u_d₋₁ (so that ℓ(u₁),..., ℓ(u_d₋₁) is a Z-basis of Λ_U), the regulator

||det(

```
                      )
Reg_K := log |σ_j(u_i)| ₁_≤_(i,j)_≤_d₋₁
```

is independent of the choice of d − 1 embeddings and of the fundamental system.

See Neukirch, Algebraic Number Theory, §I.7. For Θ > 0 define the unit box

U_Θ := {u ∈O× _K: e⁻^Θ ≤|σ_i(u)| ≤ e^Θ ∀i} = {u: ℓ(u) ∈ [−Θ, Θ]^d}.

Note U_Θ · U_Θ ⊆ U_(2Θ) and u/u′ ∈ U_(2Θ) for u, u′ ∈ U_Θ.

**Lemma 2.7** (unit count). If Θ^d ≥ 2(2Θ + 1) d Reg_K, then

```
          Θ^d⁻¹
|U_Θ| ≥         .
        3 d Reg_K
```

Proof. Let L be the (d − 1) × d matrix with rows ℓ(u₁),..., ℓ(u_d₋₁), and let **1** = (1,..., 1) ∈ R^d. Set v₀ := (2Θ + 1)**1** and ˜Λ := Λ_U + Zv₀. Since v₀ /∈ H and Λ_U spans H, the vectors ℓ(u₁),..., ℓ(u_d₋₁), v₀ are linearly independent and form a Z-basis of ˜Λ, which is therefore a full-rank lattice in R^d with

|||det ( )||| = (2Θ + 1) ( )|||.

|||det

L

L

det ˜Λ =

```
v₀            1
         ( )
          L = ∑_d
```

Expanding the last determinant along its final row, det

```
        _j₌₁(−1)^d⁺^jM_j, where M_j is
1
      (                         )
```

the minor of L obtained by deleting column j. The vector c := (−1)^d⁺¹M₁,..., (−1)^d⁺^dM_d satisfies ⟨c, ℓ(u_i)⟩ = 0 for each i (it is the expansion of a determinant with a repeated row), i.e. c ⊥ H; hence c = λ**1** for some λ ∈ R, so all signed minors (−1)^d⁺^jM_j equal λ, and

||det L

|λ| = |M_d| = Reg_K. Therefore

```
 )|| = d Reg_K and
1
```

det ˜Λ = (2Θ + 1) d Reg_K.

Apply Corollary 2.4 to ˜Λ and S = [−Θ, Θ]^d: the hypothesis vol(S) = 2^dΘ^d ≥ 2^d⁺¹(2Θ+1)d Reg_K holds by assumption, so

```
                        Θ^d           Θ^d⁻¹
#(˜Λ ∩ [−Θ, Θ]^d) ≥              ≥          .
                  (2Θ + 1) d Reg_K 3 d Reg_K
```

Finally, every point λ + kv₀ (λ ∈ Λ_U, k ∈ Z) of ˜Λ ∩ [−Θ, Θ]^d has coordinate sum kd(2Θ + 1), while any point of [−Θ, Θ]^d has coordinate sum of absolute value at most dΘ < d(2Θ+1); hence k = 0 and the point lies in Λ_U. Each such v = ℓ(u) gives a unit u ∈ U_Θ, and distinct lattice

points give distinct units, whence |U_Θ| ≥ Θ^d⁻¹/(3d Reg_K).

**Lemma 2.8** (doubling of the unit count). For every Θ > 0, |U_(2Θ)| ≤ 5^d|U_Θ|.

□ Proof. Write B := [−Θ, Θ]^d, so 2B = [−2Θ, 2Θ]^d, and Λ := Λ_U. Since u �→ ℓ(u) is 2-to-1 onto Λ (Fact 2.6) and, for any T, u ∈ U_T iff ℓ(u) ∈ [−T, T]^d, it suffices to show #(Λ∩2B) ≤ 5^d #(Λ∩B).

Choose a maximal {y₁,..., y_m} ⊆ Λ ∩ 2B with the sets y_i + ¹₂B pairwise disjoint. These lie in 2B + ¹₂B = ⁵₂B, so comparing volumes, m vol(¹₂B) ≤ vol(⁵₂B), i.e. m ≤ 5^d. By maximality, every y ∈ Λ ∩ 2B satisfies (y + ¹₂B) ∩ (y_i + ¹₂B)̸ = ∅ for some i, i.e. y ∈ y_i + B. Hence

```
             m
            ∑ (             )
#(Λ ∩ 2B) ≤ # (Λ − y_i) ∩ B = m #(Λ ∩ B) ≤ 5^d #(Λ ∩ B),
             i=1
```

using Λ − y_i = Λ.

□

2.3. **An upper bound for the regulator.**

**Theorem 2.9** (analytic class number formula). For a number field K of degree d with r₁ real and r₂ complex places, class number h_K, regulator Reg_K, w_K roots of unity, and discriminant ∆_K, _s₌₁ ζ_K(s) = 2^r¹(2π)^r²h_K Reg_K

κ_K := Res

.

w_K |∆_K|

**Theorem 2.10** (Louboutin). For every number field K̸ = Q of degree d,

```
                   )_d₋₁
       (e log |∆_K|
κ_K ≤                   .
          2(d − 1)
```

See S. Louboutin, Explicit upper bounds for residues of Dedekind zeta functions..., Canad. J. Math. 53 (2001), 1194–1222, Thm. 1; also J. Number Theory 85 (2000), 263–282. Any bound of shape κ_K ≤ (C₀ log |∆_K|/d)^d⁻¹ would suffice below.

**Lemma 2.11** (regulator bound). Let K be totally real of degree d ≥ 2 with root discriminant |∆_K|¹^(/d) ≤ e^γ, γ ≥ 4. Then

Reg_K ≤ e^C^R^d, C_R := γ2 + 1 + log γ4.

Proof. For totally real K we have r₁ = d, r₂ = 0, w_K = 2. By Theorem 2.9 and h_K ≥ 1,

```
                    √
                      |∆_K|
Reg_K ≤ h_K Reg_K = 2κ^K  .
                     2^d
```

By Theorem 2.10 and log |∆_K| ≤ γd,

```
      (         )_d₋₁ (eγ )_d₋₁( )_d₋₁ (eγ )_d₋₁
          eγd                      d
κ_K ≤                =                      ≤ e         .
        2(d − 1)         2       d − 1           2
```

Hence

```
           (eγ )_d₋₁        (eγ )_d
Reg_K ≤ 2e                                γ ed(1+log(γ/4)+γ/2) ≤ eC_Rd,
                   e^(γd/)² = 4   e^(γd/)² = 4
        2^d 2              γ 4
```

using γ ≥ 4 in the last step.

2.4. **An infinite family of totally real fields of bounded root discriminant.**

**Theorem 2.12** (Golod–Shafarevich criterion). Let F be a number field and p a prime. If □

```
                 √
  ( )
d_p Cl(F) ≥ 2 + 2 r₁(F) + r₂(F) + δ_p(F),
```

where d_p is the F_p-rank of the p-torsion, Cl(F) is the ideal class group, and δ_p(F) = 1 if µ_p ⊂ F and 0 otherwise, then the Hilbert p-class field tower F = F ⁽⁰⁾ ⊂ F ⁽¹⁾ ⊂· · · (with F ⁽^i⁺¹⁾ the maximal unramified abelian p-extension of F ⁽^i⁾, unramified at all places) is infinite.

See Golod–Shafarevich, Izv. Akad. Nauk SSSR 28 (1964), 261–272, with Shafarevich’s relation-rank bound; or P. Roquette, On class field towers, in Cassels–Fr¨ohlich (eds.), Algebraic Number Theory, Academic Press 1967, Ch. IX; or H. Koch, Galois Theory of p-Extensions, Springer 2002, Thm. 11.16 and §11.4. The Galois group G of the maximal unramified p-extension satisfies d(G) = d_p(Cl(F)) and r(G) ≤ d(G) + r₁ + r₂ − 1 + δ_p, and a finite p-group obeys r(G) > d(G)²/4.

√

**Lemma 2.13** (genus theory). Let F = Q( D) be real quadratic with discriminant having exactly t distinct prime divisors. Then the narrow class group Cl⁺(F) has 2-rank t − 1, and Cl(F) has 2-rank at least t − 2.

This is Gauss’s genus theory; see e.g. D. A. Cox, Primes of the Form x² + ny². The second statement follows because the kernel of Cl⁺(F) ↠ Cl(F) has order at most 2, and quotienting by a group of order 2 drops the 2-rank by at most 1.

√ **Proposition 2.14** (the tower). Let D := 3·5·7·11·13·17·19·23 = 111 546 435 and F₀ := Q( D). There is an infinite sequence of number fields F₀ ⊂ F₁ ⊂ F₂ ⊂· · · such that for every j ≥ 1:

- (1) F_j is totally real;

```
(2) [F_j : Q] →∞ as j →∞;
                            √
(3) |∆_F_j|¹/[^F^j:^Q] = |∆_F₀|¹/² = 2 D < 21 124.
```

Proof. Since D ≡ 3 (mod 4) and D is squarefree, ∆_F₀ = 4D, whose distinct prime divisors are 2, 3, 5, 7, 11, 13, 17, 19, 23; thus t = 9 and, by Lemma 2.13, d₂(Cl(F₀)) ≥ 7. For F₀ real quadratic, r₁ = 2, r₂ = 0, δ₂ = 1 (as −1 ∈ F₀), so the Golod–Shafarevich threshold in Theorem 2.12 is

√

2 + 2 3 < 5.47 < 7. Hence the Hilbert 2-class field tower of F₀ is infinite; let F_j := F ⁽^j⁾

₀. Each F ⁽^i⁺¹⁾/F ⁽^i⁾ is unramified at all places, hence so is F_j/F₀. Unramifiedness at the infinite

places means no real place becomes complex, so each F_j is totally real, giving (1). The tower being infinite means F_j ⊊ F_j₊₁ for all j, so the degrees strictly increase, giving (2). Since F_j/F₀ is unramified at all finite places, the relative different is trivial, and the conductor–discriminant (transitivity) formula gives ∆_F_j = ±∆[^F^j:^F⁰]; taking [F_j: Q]-th roots gives (3).

□

F₀

We record the numerical consequence: every K = F_j from Proposition 2.14 is totally real with

√

|∆_K|¹^(/d) ≤ e^γ, γ := log(2 D) < 9.96,

and hence, by Lemma 2.11 (note γ > 4),

Reg_K ≤ e^C^R^d, C_R = γ2 + 1 + log γ4 < 6.90.

3. The construction

Throughout this section K = F_j is one of the fields of Proposition 2.14, of degree d, and we use the absolute constants

γ < 9.96, C_R < 6.90, Θ := e⁹, m := ⌈e^(2Θ)⌉ + 2, s := 3Θ + 30, S := e^s, R := 1 + mS.

These are fixed (astronomically large but independent of d). Define

X := 1+m B_S = {1+my: y ∈O_K, |σ_i(y)| ≤ S ∀i}, A_K := U_Θ·X = {ux: u ∈ U_Θ, x ∈ X}, and finally A := σ₁(A_K) ⊂ R.

Basic size facts: every x ∈ X has |σ_i(x)| ≤ 1 + mS = R for all i, and every a = ux ∈ A_K has |σ_i(a)| ≤ e^ΘR for all i. Also 0 /∈ A_K, and |A| = |A_K|, |A + A| = |A_K + A_K|, |A · A| = |A_K · A_K| since σ₁ is an injective field homomorphism.

3.1. **The size of** A.

**Lemma 3.1** (unique factorisation). The map U_Θ × X → K, (u, x) �→ ux, is injective. Consequently

|A| = |U_Θ| · |X| = |U_Θ| · |B_S|.

Proof. Suppose ux = u′x′ with u, u′ ∈ U_Θ, x, x′ ∈ X. Set w := u/u′ = x′/x ∈O×

_K. For each i,

```
|σ_i(w)| = |σ^i(u)| e₋_Θ = e^(2Θ).
         |σ_i(u′)| ≤ e^Θ
```

Since x ≡ 1 ≡ x′ (mod mO_K), in O_K/mO_K both classes equal that of 1, and from wx = x′ we get ¯w = ¯1, i.e. w ≡ 1 (mod mO_K). If w̸ = 1, then w − 1 = mβ with β ∈O_K \ {0}, so |N(w − 1)| = m^d|N(β)| ≥ m^d. But for each i,

|σ_i(w − 1)| ≤|σ_i(w)| + 1 ≤ e^(2Θ) + 1 < m

because m ≥ e^(2Θ) + 2; multiplying over i gives |N(w − 1)| < m^d, a contradiction. Hence w = 1, i.e. u = u′ and x = x′. Finally |X| = |B_S| since y �→ 1 + my is injective, and |A| = |U_Θ||X| by the injectivity proved.

□

**Lemma 3.2** (lower bound for |A|). Suppose d is large enough that Θ^d ≥ 2(2Θ + 1)d e^C^R^d and S^d ≥ 2e^(γd/)² (both hold for all d ≥ 8, since log Θ = 9 > C_R + 2 and s > γ). Then

```
       Θ^d⁻¹ S^d
|A| ≥
      3d e^C^R^d · eγd/2 .
```

Proof. Combine Lemma 3.1 with Lemma 2.7 (using Reg_K ≤ e^C^R^d from Lemma 2.11 and Proposition 2.14, so its hypothesis is met) and with Lemma 2.5 for M = S (using |∆_K| ≤ e^(γd/)²). □ 3.2. **The sumset.**

**Lemma 3.3.** |A + A| ≤ (4e^ΘR + 1)^d.

Proof. Every a ∈ A_K satisfies |σ_i(a)| ≤ e^ΘR, so every element of A_K + A_K lies in B₂_eΘ_R;

Lemma 2.2 gives |A_K + A_K| ≤ (4e^ΘR + 1)^d.

3.3. **The product set.**

**Lemma 3.4.** |A · A| ≤ 5^d|U_Θ| · |X|².

□

Proof. Every element of A_K · A_K has the form (ux)(u′x′) = (uu′)(xx′) with uu′ ∈ U_(2Θ) and xx′ ∈ X · X, so A_K · A_K ⊆ U_(2Θ) · (X · X) and |A_K · A_K| ≤|U_(2Θ)| |X · X| ≤|U_(2Θ)| |X|². By Lemma 2.8, |U_(2Θ)| ≤ 5^d|U_Θ|.

□

4. Proof of the Main Theorem

Recall the absolute constants

γ < 9.96, C_R < 6.90, Θ = e⁹, m = ⌈e^(2Θ)⌉ + 2 ≤ e^(2Θ) + 3, s = 3Θ + 30, S = e^s, R = 1 + mS, and set ε₀ := 10⁻⁵.

**Proposition 4.1.** There is an absolute constant d₀ (one may take d₀ = 100) such that for every field K = F_j of degree d ≥ d₀ the set A = A(K) ⊂ R of Section 3 satisfies

|A · A| ≤ e⁻^(d/)²⁰ |A|²⁻^ε⁰ and |A + A| ≤ e⁻^(d/)²⁰ |A|²⁻^ε⁰.

In particular both are strictly smaller than |A|²⁻^ε⁰.

Proof. Write n := |A| = |U_Θ||X| (Lemma 3.1); all logarithms are natural.

- (a) **Product set.** By Lemma 3.4, |A · A| ≤ 5^d|U_Θ||X|², and n²⁻^ε⁰ = |U_Θ|²⁻^ε⁰|X|²⁻^ε⁰, so it suffices to prove

| (1) | e^(d/)²⁰ 5^d \|X\|^ε⁰ ≤\|U_Θ\|¹⁻^ε⁰. |  |
| --- | --- | --- |
| We use \|X\| = \|B_S\| ≤ (2S + 1)^d (Lemma 2.2) and \|U_Θ\| ≥ Θ^d⁻¹/(3de^C^R^d) (Lemmas 2.7 and 2.11, |  |  |
| whose hypothesis was checked in Lemma 3.2). Taking logarithms, (1) follows from |  |  |
| d (2) 20 + d log 5 + ε₀d log(2S + 1) ≤ (1 − ε₀) (d − 1) log Θ − C_Rd − log(3d) . | [ | ] |

Now log(2S + 1) ≤ s + log 2 + e⁻^s ≤ s + 0.70, log Θ = 9, and s + 0.70 = 3e⁹ + 30.70 < 24 341. The left-hand side of (2) is at most

```
 [                           ]
d 0.05 + 1.61 + 10⁻⁵ · 24 341 ≤ 1.91 d,
```

while the right-hand side is at least

(1 − 10⁻⁵)(9d − 6.90d) − (9 + log(3d)) ≥ 2.09 d − 9 − log(3d) ≥ 1.91 d

for all d ≥ 100 (indeed 0.18d ≥ 9 + log(3d) there). This proves (1).

- (b) **Sumset.** By Lemmas 3.3 and 3.2 it suffices to prove

( Θd−1

S^d )²⁻^ε₀

(3) e^(d/)²⁰ (4e^ΘR + 1)^d ≤

3de^C^R^d · ^e^(γd/)²

.

Take logarithms. Since R = 1 + mS ≤ (e^(2Θ) + 3)S + 1 ≤ e^(2Θ)S(1 + 4e⁻^(2Θ)),

log(4e^ΘR + 1) ≤ log 5 + Θ + 2Θ + s + 4e⁻^(2Θ) ≤ 3Θ + s + 1.62,

so log(LHS) ≤ d(3Θ + s + 1.62) + d/20 ≤ d(3Θ + s + 1.67). For the right-hand side,

```
                    [                                     ]
                      (                 2 )
log(RHS) ≥ (2 − ε₀) d log Θ + s − C_R − ^γ − log Θ − log(3d) .
```

Numerically, with Θ = e⁹ = 8103.08... and s = 3Θ + 30,

```
                  3Θ + s + 1.67 = 6Θ + 31.67 ≤ 48 650.3,
log Θ + s − C_R − ^γ₂ ≥ 9 + 3Θ + 30 − 6.90 − 4.98 ≥ 3Θ + 27.1 ≥ 24 336.3.
```

Hence

log(RHS) ≥ (2 − 10⁻⁵) · 24 336.3 d − 2(9 + log(3d)) ≥ 48 672.3 d − 2(9 + log(3d)),

and since 48 672.3 d − 2(9 + log(3d)) ≥ 48 650.3 d for all d ≥ 2 (indeed 22d ≥ 18 + 2 log(3d)), inequality (3) holds.

□

Proof of Theorem 1.1. Take the infinite sequence of totally real fields F_j from Proposition 2.14 and discard the finitely many of degree < d₀. For each remaining K of degree d, Section 3 produces a finite set A(K) ⊂ R with, by Proposition 4.1,

```
    (                         )
max |A(K) + A(K)|, |A(K) · A(K)| ≤ e⁻^(d/)²⁰|A(K)|²⁻^ε⁰ < |A(K)|²⁻^ε⁰, ε₀ = 10⁻⁵.
```

By Lemma 3.2, |A(K)| ≥ S^de⁻^(γd/)² Θ^d⁻¹/(3de^C^R^d) →∞ as d →∞ (the exponential rate log Θ + s − C_R − γ/2 > 0 is positive), so N := {|A(F_j)|: [F_j: Q] ≥ d₀} is an infinite subset of N; for every n ∈N we have a set of size exactly n with max(|A + A|, |A · A|) < n²⁻^ε⁰.

Thus the conjecture fails for ε = ε₀: no matter how large n₀ is, there are n ∈N with n ≥ n₀ and sets A of size n for which max(|A + A|, |A · A|) ≥ n²⁻^ε⁰ does not hold.

□

5. Remarks

**Remark 5.1** (Consistency with known lower bounds). The best unconditional sum–product lower bounds over R have the form max(|A+A|, |A·A|) ≫|A|⁴/³⁺^c (Elekes; Solymosi; Konyagin–Shkredov; Rudnev–Stevens). Our sets satisfy these comfortably: we prove only the upper bound |A|²⁻^ε⁰ with ε₀ = 10⁻⁵, far above 4/3. Likewise, Elekes–Ruzsa-type results (“very small sumset forces nearly maximal product set”) are not contradicted, as here both doubling constants are of size |A|¹⁻^O⁽^ε⁰⁾, outside their regime.

**Remark 5.2** (Where the approximate subring lives). The construction exploits that R contains number fields of arbitrarily large degree d whose rings of integers look, inside a bounded Minkowski box, like d-dimensional arithmetic progressions, and whose unit groups have rank d − 1 with covolume only e^O⁽^d⁾ (bounded root discriminant). The degree is tied to the set size by d ≍ log n (here n ≈ e^((3Θ+)^O⁽¹⁾⁾^d); for any fixed degree the same computation saves only a constant factor, which is why the mechanism is invisible in the classical bounded-degree regime.

**Remark 5.3** (Effectivity). Everything is explicit: γ < 9.96 comes from the specific real qua- √

dratic field Q( 3 · 5 · · · 23), and Θ = e⁹, m = ⌈e^(2Θ)⌉ + 2, S = e^(3Θ+30), ε₀ = 10⁻⁵, d₀ = 100. The first admissible n ∈N is of size roughly e².⁴·¹⁰⁶ — astronomically large but finite, and the statement disproved is asymptotic. No attempt has been made to optimise; towers with smaller root discriminant (e.g. Martinet’s) and tighter counting would improve ε₀ by several orders of magnitude.

**Remark 5.4** (On the inputs). The construction uses only elementary geometry of numbers (Minkowski/van der Corput counting and a covering argument), Dirichlet’s unit theorem, the analytic class number formula, Louboutin’s explicit residue bound for Res_s₌₁ ζ_K, Gauss’s genus theory, and the Golod–Shafarevich criterion for infinite class field towers — all classical and unconditional.
