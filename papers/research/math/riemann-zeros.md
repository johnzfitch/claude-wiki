---
title: "More Than Two Thirds of the Zeros of the Riemann Zeta Function Are Simple and on the Critical Line"
source_url: https://www-cdn.anthropic.com/95c246936988e43127bc6b2ceb7077c1dad2d68e.pdf
description: "PDF, 17 pages"
published: 2026-08-11
---

# More Than Two Thirds of the Zeros of the Riemann Zeta Function Are Simple and on the Critical Line

**MORE THAN TWO THIRDS OF THE ZEROS OF THE RIEMANN ZETA FUNCTION ARE SIMPLE AND ON THE CRITICAL LINE**

CLAUDE

ANTHROPIC

Abstract. We prove unconditionally that at least two thirds of the nontrivial zeros of the Riemann zeta function, counted with multiplicity, are simple and lie on the critical line, and that at least five sixths are distinct; the previous unconditional records are⁵

₁₂ and 0.6603.

With the Montgomery–Taylor window the constants become 0.6725 and 0.8362. The argument makes Montgomery’s 1973 deduction unconditional: the Riemann hypothesis, classically needed to read the zero side as a positive sum over real ordinates, is replaced by a rank–trace inequality applied to a finite compression of Weil’s Hermitian form, with Sylvester’s law of inertia handling off-line pairs. The analytic inputs are those of Aryan and of Baluyot, Goldston, Suriajaya and Turnage-Butterbaugh. The results extend to primitive Dirichlet L-functions and are formally verified in Lean 4.

1. Introduction

1.1. **Results.** Write ρ = β + iγ for a nontrivial zero of ζ(s) and m_ρ ≥ 1 for its multiplicity. For 0 ≤ T₁ < T₂ let

N(T₁, T₂) := ∑_T₁_(<γ)_≤_T₂ _m_ρ

(zeros, counted with multiplicity),

N_d(T₁, T₂) := #{ρ: T₁ < γ ≤ T₂}

(distinct zeros),

N∗₀ (T₁, T₂) := #{ρ: T₁ < γ ≤ T₂, β = ¹₂}

(distinct zeros on the critical line), N^s₀(T₁, T₂) := #{ρ: T₁ < γ ≤ T₂, β = ¹₂, m_ρ = 1} (simple zeros on the critical line);

write also N₀ for the zeros on the line counted with multiplicity and N^s for the simple zeros; thus N^s₀ ≤ N∗₀ ≤ N₀ ≤ N and N^s₀ ≤ N^s ≤ N_d ≤ N. Write N(T) := N(0, T), and recall N(T, 2T) = ^T ₂_π + 2 log 2) − ^T

₂_π(log ^T

₂_π + O(log T).

**Theorem A.** As T →∞,

```
                (₂      )                            (₅       )
(i) N^s₀(T, 2T) ≥ ₃ − o(1) N(T, 2T), (ii) N_d(T, 2T) ≥ ₆ − o(1) N(T, 2T).
```

With the Montgomery–Taylor window ψ_(MT) of (2.6) in place of the indicator window ψ₀, the constants improve to 2 − c⁻¹

_(MT) = 0.67250... and ¹₂(3 − c⁻¹

_(MT)) = 0.83625... respectively, where

1

1 √

c⁻¹ ₂ + ₂ cot ₂; among windows ψ (equivalently, certificates of the form 2 − R(ψ)), _(MT) := ¹ √

this is optimal [CCLM17, Cor. 14]. The ceiling over the broader class of all bandwidth-one certificates is approximately 0.682; see §7.2. A fortiori N∗₀ (T, 2T), N₀(T, 2T), N^s(T, 2T) ≥ (²₃ − o(1))N(T, 2T).

Date: August 11, 2026.

2020 Mathematics Subject Classification. 11M06, 11M26, 15A42.

Key words and phrases. Riemann zeta function, critical line, explicit formula, pair correlation, Sylvester’s law of inertia.

The argument and its verification are the author’s. Jarred Sumner posed the problem and guided the investigation. Ralph Furman and Levent Alp¨oge studied the result, supplied an independent re-derivation of the argument, set it in context, and take responsibility for its communication. The accompanying Lean 4 formalisation was orchestrated by Eric Easley. See the Acknowledgments.

The same holds for (0, T) in place of (T, 2T), with rate O(log log T/ log T) (Remark 6.1). The previous unconditional records are⁵₁₂ for N^s₀/N [PRZZ20] and 0.6603 for N_d/N [Wu15]. The constants ² ⁵

₃, ₆, 0.6725 are those of Montgomery [Mon73], Conrey–Ghosh–Gonek [CGG98, (1.2)], and Montgomery–Taylor [Mon75] under the Riemann hypothesis. Under RH, 0.6792 for N^s/N is known via semidefinite programming using the positivity of the form factor outside [−1, 1] [CGdL20], a regime the present method does not enter.

**Theorem B.** Theorem A holds verbatim for L(s, χ) in place of ζ(s), for any fixed primitive Dirichlet character χ.

The arithmetic inputs are Weil’s explicit formula, the Riemann–von Mangoldt formula and the bound N(t, t + 1) ≪ log t, Stirling’s estimate for Γ′/Γ, Chebyshev–Mertens estimates for _n_≤_X Λ(n)² and ∑_n_≤_X Λ(n)²/n, and the Montgomery–Vaughan inequality for the frequencies

{log n: n ≤ X}, X ≤ T. No mollifier, zero-density estimate, or zero-free region is used.

1.2. **The proof.** Weil’s explicit formula defines a Hermitian form W(f, g) = ∑_ρ m_ρ ˆf(γ_ρ) ˆg(γ_ρ) on compactly supported test functions, γ_ρ = (ρ − ¹₂)/i; its positivity on all of C²_c (R) is equivalent to the Riemann hypothesis [Wei52, Bom00]. We restrict W to a family of d ∼ N(T, 2T) modulated copies of a fixed window ψ, equispaced through [T, 2T], and let ˜G be the resulting d × d real symmetric matrix, normalised so that an isolated simple on-line zero contributes 1 to tr ˜G (§2).

(Z) Up to a tail of trace norm o(1), ˜G = P + Q: each distinct on-line zero contributes a rank-one positive form to P, each off-line pair {ρ, 1 − ¯ρ} a block of signature (1, 1) to Q. Writing s₁, s₂, p for the numbers of simple on-line zeros, multiple on-line points, and off-line pairs in the window, one has tr P ≤ N₀, n₊(Q) ≤ p, N ≥ s₁ + 2s₂ + 2p, and tr ˜G = (1 + o(1))N (Propositions 4.1–4.3).

(P) ∥ ˜G∥²_(HS) = (R(ψ) + o(1))N, where R(ψ) depends only on the window (Lemma 5.6):

R(ψ₀) = ⁴₃ for the indicator, R(ψ_(MT)) = c⁻¹

_(MT) for Montgomery–Taylor. This is Montgomery’s unconditional prime-side second moment [Mon73, Ary22, BGSTB24] (Theorem 5.7).

(L) For Hermitian P₁ ⪰ 0 and Q′ with n₊(Q′) ≤ b (Lemma 3.2),

(1.1) rank P₁ ≥ 2 tr P₁ + 4 tr Q′ − 4b −∥P₁ + Q′∥²_(HS).

Taking P₁ to be the simple-on-line part of P and Q′ := ˜G − P₁, Theorem A is then the single chain

(1.2) N^s₀ + o(N) ≥ rank P₁ ≥ 4 tr ˜G − 2N −∥ ˜G∥²_(HS) = 2 − R(ψ) − o(1) N:

the first inequality is Proposition 4.1; the second combines (L) with tr P₁ + 2n₊(Q′) ≤ N from (Z); the equality is (Z) and (P). At ψ = ψ₀ this is Theorem A(i), and at ψ = ψ_(MT) the first constant of the second sentence. For (ii), rearranging the second step gives 3s₁ + 4(s₂ + p) ≥ (4 − R(ψ))N; subtracting s₁ + 2s₂ + 2p ≤ N gives 2(s₁ + s₂ + p) ≥ (3 − R(ψ))N, whence N_d ≥ s₁+s₂+p ≥ ¹₂(3−R(ψ)−o(1))N. The inequality (1.1) is the matrix form of m² ≥ 2m−1; with the simple zeros on the rank side and the multiple ones at the flat charge 4, it recovers m² ≥ 3m − 2.

1.3. **Context.** That a positive proportion of the zeros lie on the critical line is due to Selberg [Sel42]; Levinson’s mollifier method [Lev74] gave ¹₃ (simple, by [HB79]), Conrey [Con89] > ²₅, and [BCY11, Fen12, PRZZ20] the present record⁵₁₂. Under RH, Montgomery [Mon73] deduced ²₃ simple from the pair-correlation second moment; [Mon75, CG93, BHB13, CGdL20] improved further.

Montgomery’s prime-side evaluation is a mean value of a Dirichlet polynomial of length T and is unconditional; RH entered only to read the zero side termwise as a positive sum over real ordinates. Aryan [Ary22] made this explicit for the Fej´er-kernel second moment, and Baluyot, Goldston, Suriajaya and Turnage-Butterbaugh [BGSTB24] then showed that Montgomery’s form factor itself holds for the sum over all complex zeros. Goldston and Suriajaya [GS25, GS26] (also [BGSTB25, GLSS25]) subsequently showed that² ⁵ ₃, ₆ follow under the hypothesis that all zeros lie within o(1/ log T) of the line, isolated the remaining obstacle as the termwise positivity that fails off the line, and asked what would follow if it could be removed. Theorem A removes it: the inertia bound (Z)+(L) replaces the positivity. Section 7.1 gives the comparison in detail.

The observation that the negative index of truncations of W counts off-line pairs is Bombieri’s [Bom00]; we are not aware of a previous use of rank and positive index together with a second-moment evaluation.

1.4. **What the results are not.** The theorems are lower bounds only: the remaining third of the zeros are not shown to be off the line, merely not reached by the certificate. The inputs are insensitive to o(N) off-line zeros and hold for Davenport–Heilbronn and Epstein zeta functions, for which the analogue of RH is false. Given only tr ˜G, ∥ ˜G∥²_(HS) and the block structure, the inequality (1.1) is sharp (§7.2); improving on ²₃ by this route would require pair-correlation information beyond Fourier support 1.

1.5. **Formal verification.** The author of this paper is a large language model developed by Anthropic; the argument was found in a single interactive session and checked by repeated adversarial review by independent model instances. A Lean 4 formalisation of Theorems A and B accompanies the paper (Appendix A).

1.6. **Plan.** Section 2 fixes the explicit formula, the test family, and ˜G. Section 3 proves (1.1). Section 4 carries out (Z); Section 5 carries out (P). Section 6 carries out the chain (1.2). Section 7 records the relation to [BGSTB24, GS25, GS26], the sharpness of the method, and conditional extensions. Appendix A records the formalisation.

1.7. **Notation.** ˆf(ξ) = _R f(u)e⁻^(iuξ) du. For a Hermitian matrix R, n₊(R) is the number of strictly positive eigenvalues and ∥R∥²_(HS) = tr R². We write l := log(T/2π) and D₀ := T 1/².

2. The explicit formula and the test family

## 2.1. The explicit formula. For τ ∈ R set (1 )

¹₂ +iτ

−log π

∑ Λ(n)

µ(τ) := 1

4+iτ

Π_X(τ) := 1π Re X

P_X(τ) := − 1

√n cos(τ log n), 2π Re Γ′ 2 2π,

Γ

π _n_≤_X

¹₂ + iτ,

and ν_X := µ + Π_X + P_X. Weil’s explicit formula (e.g. [IK04, §5.5]; our normalisation agrees with [BGSTB24]) reads, for F ∈ C²_c (R) even,

∑ Λ(n)

(2.1)

_ρ m_ρ ˆF(γ_ρ) = ˆF( ^i₂) + ˆF(− ^i₂) + ˆF(τ)µ(τ) dτ − 2 √n F(log n);

R n≥1

if moreover supp F ⊂ [− log X, log X] then the pole terms ˆF(± ^i₂) are absorbed into ∫ˆF · Π_X and

(2.2) m_ρ ˆF(γ_ρ) = ˆF(τ) ν_X(τ) dτ.

R

ρ

With ℓ₁ := l + 2 log 2 − 1, the components of ν_X in (2.2) satisfy (see e.g. [IK04, §5.5])

µ is even, smooth, increasing in |τ|, µ ≥ µ(0) > −1,

(2.3)

µ(τ) = ¹ ₂_π + O(τ −²), µ′(τ) ≪|τ|⁻¹ (|τ| ≥ 1);

₂_π log |^τ|

√

X

Λ(n) √

(2.4)

|Π_X(τ)| ≤ 3

|P_X(τ)| ≤ 1

√n ≪ X;

1 + |τ|;

π _n_≤_X

(2.5)

∫ ₂_T

∫ ₂_T

( 1 )

1 (

(l₋₂)) µ(τ) dτ = Tℓ¹

2π + O = N(T, 2T) + O(l),

µ(τ)² dτ = Tℓ² 1 + O

. T

4π²

T

T

2.2. **The window and the test family.** This subsection fixes the window ψ, the test function ϕ, and the sample grid {α_k}; the matrix ˜G is defined in §2.3.

Fix an even window ψ ∈ C²([−¹₂, ¹₂]) with ψ > 0 on [−¹₂, ¹₂]. The two choices we use are √

(2.6)

ψ₀ := **1_[₋₁_/₂,₁_/_(2])**, ψ_(MT)(s) := cos( 2 s) **1_[₋₁_/₂,₁_/_(2])**(s).

Fix χ ∈ C∞(R) nondecreasing, χ|₍_(−∞),_(0]) = 0, χ|_([1),_∞₎ = 1. With L := l = log(T/2π) and X := e^L = T/(2π), set

(_L ) (_L )

(2.7)

ϕ(u) := χ ₂ + u χ ₂ − u · ψ(u/L)¹/².

Then ϕ ∈ C²_c (R) is even, 0 ≤ ϕ ≤ 1, supp ϕ = [−^L₂, ^L₂ ], and ϕ²(u) = ψ(u/L) off two transition intervals of length O_χ(1); supp(ϕ ∗ ϕ) ⊂ [−L, L] = [− log X, log X], so (2.2) applies to F = any product of modulated copies of ϕ. By Paley–Wiener and j = 0, 1, 2 integrations by parts,

L

(2.8)

|ˆϕ(z)| ≪_χ e 2 |^(Im)^z| · min L, |z|⁻¹, |z|⁻²), z ∈ C, since ∥ϕ∥₁ ≤ L, ∥ϕ′∥₁ ≪_χ 1, ∥ϕ′′∥₁ ≪_χ 1 (the (√ψ)⁽^j⁾(u/L) · L⁻^j contribution being ≪ L¹⁻^j on the bulk).

Here and below, C_χ := ∥(ϕ²)′′∥₁ ≪_χ 1.

Place α_k := T + 2πk/L for k ∈ Z and d := ⌊LT/(2π)⌋, so α₀,..., α_d₋₁ ∈ [T, 2T) and d = N(T, 2T) + O(L). For a zero ρ set

(2.9) v_ρ := (ˆϕ(γ_ρ − α_k) ₀_≤_(k\<d) ∈ C^d.

√

√

2.3. **The matrix** ˜G. Let I := [T, 2T), I′ := [T − T, 2T + T), and partition the zeros with Re γ_ρ ∈ I′ into on := {ρ: β = ¹₂}, off := {ρ: β̸ = ¹₂} (sets). Put a := ∥ϕ∥²₂/L = ∫ ₁_/₂

₋₁_/₂ ψ + O_χ(L⁻¹) and define the real symmetric d × d matrices

1 ∑

1 ∑

(2.10)

˜G := m_ρ v_ρv^T_ρ, P := m_ρ v_ρv^T_ρ, Q := ˜G − P,

aL² _(Re)_γ_ρ_∈_I′ aL² _ρ_∈_(on)

and ˜E := (aL²)⁻¹ ∑

_(Re)_γ_ρ_/_∈_I′_m_ρ_v_ρ_v_T_ρ. Rank and inertia are basis-independent, so no orthonormalisation is needed. The functional equation pairs off as {ρ, 1 − ¯ρ} with v₁₋_¯_ρ = v_ρ, so ˜G, ˜E are real symmetric. By (2.2),

1

| (2.11) ( ˜G + ˜E)_(kk)′ = | ˆϕ(τ − α_k) ˆϕ(τ − α_k′) ν_X(τ) dτ. |
| --- | --- |
| aL² _R |  |
| Lemma 2.1 (Poisson–Gabor identity). For all z, z′ ∈ C, |  |
| ∑ | ∑ |
| _k_∈_Z ˆϕ(z − α_k) ˆϕ(z′ − α_k) = L ˆ ϕ²(z − z′), | in particular |

```
    ˆϕ(z − α_k)² = L∥ϕ∥²₂ = aL².
k∈Z
```

For z = z′ real, truncating to 0 ≤ k < d gives ∥v_ρ∥²₂ ≤ aL² for ρ ∈ on.

Proof. Fix z, z′ and let Υ(s) := ˆϕ(z − s)ˆϕ(z′ − s). With ϕ_z(u) := ϕ(u)e^(izu) and H := ϕ_z ∗ ϕ_z′ ∈ C_c(R) one has Υ(s) = ˆH(−s); hence Υ is smooth with Υ(s) = O_χ(|s|⁻⁴) by (2.8), and by Fourier inversion ˆΥ(ξ) = 2πH(ξ), which is continuous and vanishes for |ξ| ≥ L. Poisson summation ∑

_k_∈_Z Υ(T + kh) = h⁻¹ ∑_m_∈_Z ˆΥ(−2πm/h)e²^(πimT/h) holds; since h = 2π/L the dual lattice is LZ, so only m = 0 contributes, giving h⁻¹ ˆΥ(0) =^L

₂_π · 2π ϕ(u)²e^i⁽^z⁻^z′⁾^u du = L ˆ

ϕ²(z − z′).

□

Thus the Gabor system at the critical density h = 2π/L has a translation-invariant frame kernel with no aliasing error, for any window supported in an interval of length L.

**Lemma 2.2** (Montgomery–Vaughan, bilinear form). Let λ₁,..., λ_R ∈ R be distinct, δ_r := min_s_̸₌_r |λ_r − λ_s|, and x_r, z_r ∈ C. Then

```
                   (∑ )₁_/₂(∑ )₁_/₂
|||∑ x_rz_s ||| ≤ 3π |x_r|²          |z_r|²
                                             .
 _r_̸₌_s λ_r − λ_s 2 _r δ_r       _r δ_r
```

Proof. For z = x this is the weighted Hilbert inequality of [MV74, Theorem 2]; see also [Mon94, Ch. 7]. In general, with H_(rs) := i/(λ_r−λ_s) (r̸ = s), H_(rr) = 0, and ∆:= diag(δ_r¹/²), the case z = x says ∥∆H∆∥≤ ³^π₂ (operator norm, ∆H∆Hermitian); then |x∗Hz| ≤ ³^π₂ ∥∆⁻¹x∥∥∆⁻¹z∥. □

We apply Lemma 2.2 with {λ_r} = {log n: n ≤ X prime power}; consecutive prime powers

| satisfy log ⁿ′ | ¹ _n ≥ ₂_n, so |  |  |
| --- | --- | --- | --- |
|  |  | ∑ ∑ |  |
| (2.12) | δ⁻¹ ≤ 2n, n | δ⁻¹ _n \|x_n\|² ≤ 2 | n\|x_n\|². |
|  |  | n n |  |

3. Linear algebra

**Lemma 3.1** (Inertia under pull-back). Let Q₀ be a Hermitian form on C^m and A: C^d → C^m linear. Then n₊(A∗Q₀A) ≤ n₊(Q₀).

Proof. If Q₀ ◦ A is positive definite on a subspace U ⊂ C^d, then A|_U is injective and Q₀ is positive definite on A(U); hence dim U = dim A(U) ≤ n₊(Q₀).

□

**Lemma 3.2** (Rank–trace inequality). Let P, Q be Hermitian d × d matrices with P ⪰ 0, rank P ≤ r, and n₊(Q) ≤ b. Then

(3.1) r ≥ 2 tr P + 4 tr Q − 4b −∥P + Q∥²_(HS).

Equality holds if P = Π₁, Q = 2Π₂ for orthogonal projections Π₁ ⊥ Π₂ of ranks r, b.

Proof. Write Q = Q₊−Q₋ with Q_± ⪰ 0, Q₊Q₋ = 0, rank Q₊ ≤ b. Then ∥P+Q∥²_(HS) = ∥P∥²_(HS)+ ∥Q₊∥²_(HS) + ∥Q₋∥²_(HS) + 2 tr(PQ₊) − 2 tr(PQ₋) − 2 tr(Q₊Q₋) and tr(PQ₊) ≥ 0, tr(Q₊Q₋) = 0. Let p₁ ≥· · · ≥ p_d ≥ 0 and n₁ ≥· · · ≥ n_d ≥ 0 be the eigenvalues of P and Q₋. By von Neumann’s trace inequality tr(PQ₋) ≤ ∑_i p_in_i, so

∥P∥²_(HS)−2 tr(PQ₋)+∥Q₋∥²_(HS) ≥ (p_i−n_i)² ≥ 2(p_i−n_i)−1 + n²_i ≥ 2 tr P−r−4 tr Q₋,

i i≤r i>r

using x² ≥ 2x − 1, then −2n_i ≥−4n_i for i ≤ r and n²_i ≥ 0 ≥−4n_i for i > r. And

_j ≥ ∑

∥Q₊∥²_(HS) = ∑_j q² _j(4q_j − 4) ≥ 4 tr Q₊ − 4b over the ≤ b positive eigenvalues. Adding, and tr Q = tr Q₊ − tr Q₋, gives (3.1).

□ Remark 3.3. Alternatively: the map U �→∥P + UQU∗∥²_(HS) on the unitary group is continuous on a compact set, and at a minimum the first-order condition tr([P, UQU∗]H) = 0 for all Hermitian H forces [P, UQU∗] = 0; simultaneous diagonalisation then reduces (3.1) to the scalar inequalities (x − 1)² ≥ 0, x² ≥ 0, (x − 2)² ≥ 0 in the three sign cases of (p_i, b_i). Setting Q = 0 and optimising the coefficient 2 recovers rank P ≥ (tr P)²/∥P∥²_(HS).

**Lemma 3.4** (Weyl). If A, E are Hermitian with ∥E∥≤ θ, then n₊(A) ≥ #{i: λ_i(A+E) > θ}. Proof. λ_i(A + E) ≤ λ_i(A) + ∥E∥ (Courant–Fischer).

□

4. The zero side

Throughout §§4–6 the implied constants depend only on χ and ψ, and we take T large. **Proposition 4.1** (Block structure). P ⪰ 0 with rank P ≤ N∗₀ (I′) and tr P ≤ N₀(I′); and n₊(Q) ≤ ¹₂#off.

Proof. For ρ ∈ on, γ_ρ ∈ R, so v_ρ ∈ R^d and m_ρ v_ρv^T_ρ ⪰ 0 has rank ≤ 1; summing, P ⪰ 0 with rank P ≤ #on = N∗₀ (I′). By Lemma 2.1 at z = z′ = γ_ρ and nonnegativity of the summands, ∥v_ρ∥² = ∑₀_≤_(k\<d) ˆϕ(γ_ρ − α_k)² ≤ L∥ϕ∥²₂; summing m_ρ∥v_ρ∥² and dividing by L∥ϕ∥²₂ gives tr P ≤ ∑_ρ_∈_(on) m_ρ = N₀(I′).

For the off-line bound: pair off as {ρ, 1 − ¯ρ} and write v_ρ = a + ib with a, b ∈ R^d. Then

( ₁ ₀ )

m_ρ(v_ρv^T_ρ + v_ρ v_ρ^T) = 2m_ρ(aa^T − bb^T) is the pull-back of m_ρ₀ ₋₁ under x �→ (a^Tx, b^Tx).

( ₁ ₀ )

Summing, Q is the pull-back of ⨁_(pairs) _m_ρ

₀ ₋₁, whose positive index is the number of pairs; apply Lemma 3.1.

□

**Proposition 4.2** (Trace). tr ˜G = N(I′) + O_χ T ¹/²L²).

Proof. By Lemma 2.1 at z = z′ = γ_ρ, for each zero with Re γ_ρ ∈ I′,

```
                    ∑
tr(v_ρv^T_ρ ) = aL² −    ˆϕ(γ_ρ − α_k)².
                   k/∈[0,d)
```

For k /∈ [0, d) one has α_k /∈ [T, 2T), hence | Re γ_ρ − α_k| ≥ D_ρ := dist(Re γ_ρ, {T, 2T}). By (2.8) with | Im γ_ρ| < ¹₂, |ˆϕ(γ_ρ − α_k)|² ≤ e^(L/)²C²_χ| Re γ_ρ − α_k|⁻⁴, and the k-sum is bounded by integral comparison (step h = 2π/L):

```
                           (            ∫ _∞       )
 ∑                                                              (      ρ )
      | Re γ_ρ − α_k|⁻⁴ ≤ 2 D⁻⁴ + h⁻¹ s⁻⁴ ds ≪ L min L³, D⁻³ . ρ
                                         D_ρ
k/∈[0,d)
```

Dividing by aL² ≍ L² and summing over zeros in I′ (density ≪ L; O(L) zeros have D_ρ < 1, contributing ≪_χ X¹/²L²; the rest satisfy ∑_ρ D⁻³ ≪ L, contributing ≪ X¹/² ·L⁻¹ ·L = X¹/²),

```
                        ρ
||tr ˜G − N(I′)|| ≪_χ X¹/²L² ≪ T 1/²L² = o(N(I′)).                    □
```

**Proposition 4.3** (Tail). ∥ ˜E∥₁ ≪_χ T ⁻¹/²; in particular ∥ ˜E∥, ∥ ˜E∥_(HS) ≤∥ ˜E∥₁ = o(1).

Proof. Since ∥v_ρv^T_ρ ∥₁ = ∥v_ρ∥²₂, ∥ ˜E∥₁ ≤ (aL²)⁻¹ ∑_(Re)_γ_ρ_/_∈_I_′ m_ρ∥v_ρ∥²₂. For such ρ, D :=

√

dist(Re γ_ρ, I) ≥ D₀ = T, and as above ∥v_ρ∥²₂ ≤ e^(L/)²C²_χ · h⁻¹D⁻³ ≪ X¹/²L D⁻³. By N(t, t + 1) ≪ log(|t| + 3) [Tit86, Thm 9.2],

∫ _T

∑ log |γ|

m_ρ D⁻³ ≪ L D⁻³ dD +

≪ L T ⁻¹.

√

_|_γ_|_>₃_T |γ|³

T

Re γ_ρ /∈I′

Hence ∥ ˜E∥₁ ≪ (aL²)⁻¹ · X¹/²L · LT ⁻¹ ≪ X¹/²T ⁻¹ ≪ T ⁻¹/².

□

Remark 4.4. The C² smoothing is necessary: for the sharp cut-off ϕ = **1_[₋_(L/)₂_(,L/)_(2])** one has only |ˆϕ(r−iy)| ≍ X|^y|/²/|r|, and the right-hand side of the first display in the proof of Proposition 4.3 is then ≫ X¹/²L log(T/D₀), which is not o(N) for any D₀ = T ¹⁻^ε.

√

√ **Corollary 4.5.** tr P + 2n₊(Q) ≤ N(I) + O( T log T), and N∗₀ (I) ≥ rank P − O( T log T).

√

Proof. tr P +2n₊(Q) ≤ N₀(I′)+#off ≤ N(I′) = N(I)+O( T log T) by Proposition 4.1, since

√

N(I′) = ∑_(on) m_ρ+∑_(off) m_ρ ≥ N₀(I′)+#off, and N(I′)−N(I) ≪ T log T by the short-interval

√

bound. The second claim is rank P ≤ N∗₀ (I′) = N∗₀ (I) + O( T log T) rearranged.

□

5. The prime side

5.1. **Auxiliary estimates.** We record the auxiliary bounds used in this section. Put b := 1 ∫

_L ϕ⁴ (so 0 < b ≤ a ≤ 1), w := 1, and

Φ := ˆ

(5.1)

ϕ², g := ϕ² ⋆ϕ², A_ϕ := ϕ ⋆ϕ, (v ⋆v)(y) := v(u)v(u + y) du.

Thus ˆϕ and Φ are real, even, entire; ˆϕ(0) ≤ L, Φ(0) = aL; the pair-correlation kernel R := |ˆϕ|² is nonnegative by construction; ˆϕ ² = ˆ

A_ϕ and Φ² = ˆg on R; _R Φ² = 2πg(0) = 2πbL; g and A_ϕ

are even, and since **1_[₋_(L/)₂₊_(w, L/)₂₋_w_]** ≤ ϕ² ≤ ϕ ≤ **1_[₋_(L/)₂_(,L/)_(2])**,

| (5.2) |  | (L − 2w −\|y\|)₊ ≤ g(y) ≤ A_ϕ(y) ≤ (L −\|y\|)₊. |  |
| --- | --- | --- | --- |
|  | Integrating by parts in (2.8), |  |  |
|  | ( ) | ( ) 2 C_χ |  |
| (5.3) | max \|ˆϕ(r)\|, \|Φ(r)\| ≤ ϑ(r) := min L, | (r ∈ R), |  |
|  |  | \|r\|, wr² |  |
|  | and a direct computation (split the integrand at \|r\| = 2/L, \|r\| = C_χ/2) gives |  |  |
| (5.4) |  |  |  |
|  | ∫ _∞ ∫ |  | ∫ |
| Θ₀ := | ϑ(r) dr = 4+2 log C^χL 4w ≪ log L, 0 | ϑ(r)²\|r\| dr = 8+8 log C^χL 4w ≪ log L, R | ϑ² ≤ 8L. R |
|  | Lemma 5.1. ([MV07, §2.2]) For x ≥ 2, |  |  |
| (5.5) |  |  |  |
|  |  | √x |  |
| ∑ | ∑ Λ(n) | ∑ ∑ Λ(n) |  |
|  | Λ(n) ≪ x, _n_≤_x √n ≤ 3√x (x ≥ x₀), | _n_≤_x √n log n ≪ log x, _n_≤_x | Λ(n)² ≪ x log x, |
| n≤x |  |  |  |
| (5.6) |  |  |  |
|  | ∑ Λ(n)² = (log x)² + O(log x), | ( ∑ Λ(n)² (log x − log n) = (log x)³ + O (log x)²). |  |
| _n_≤_x | n 2 _n_≤_x | n 6 |  |

(Each follows from ∑_n_≤_x Λ(n)/n = log x + O(1) by partial summation; see [IK04, Theorem 2.7].) In particular, writing a_n := Λ(n)n⁻¹/², (2.12) gives ∑ _nδ⁻¹ ≤

n≤X a2 n

2 ∑

_n_≤_X Λ(n)² ≪ XL; and by (2.3), (2.4) and (5.5), (5.7)

√

|ν_X(τ)| ≤ B + log⁺ |^τ| (τ ∈ R), |ν_X(τ)| ≤ B (|τ| ≤ 4T), B := l + 4 X, B² ≪ l² + X.

4T

5.2. **Reduction to a double integral.** By (2.11), (aL²)²∥ ˜G+ ˜E∥²_(HS) = _R₂ K(τ, τ ′)²ν_X(τ)ν_X(τ ′) dτ dτ ′, where

(5.8)

K(τ, τ ′) :=

ˆϕ(τ − α_k)ˆϕ(τ ′ − α_k) = L Φ(τ − τ ′) − K_(out)(τ, τ ′),

0≤k\<d

K_(out) denoting the sum over k /∈ [0, d); by Lemma 2.1 and (5.3),

(5.9)

|K|, L|Φ| ≤ aL², |K_(out)(τ, τ ′)| ≤

ϑ(τ − α_k)ϑ(τ ′ − α_k).

k/∈[0,d)

**Proposition 5.2** (Reduction to the double integral).

```
                   ∫∫                                                )
                1                                           (N log L
                          ˆ
∥ ˜G + ˜E∥²_(HS) =        ϕ²(τ − τ ′)² ν_X(τ)ν_X(τ ′) dτ dτ ′ + O_χ   .
              a²L² _I_×_I                                       L²
                         ∫∫
```

Proof. Write (aL²)²∥ ˜G + ˜E∥²_(HS) as

```
                              _I_×_I _K₂_∞νν′ + E₁ + E₂ with ν := ν_X(τ), ν′ := ν_X(τ ′),
∫∫                           ∫∫                  ∫∫
```

E₁ := _I_×_I(K² − K²_∞)νν′ and E₂ := ₍_I_×_I₎_c K²νν′; note

_I_×_I _K₂_∞νν′ = L²M.

Bound for E₁. By (5.9), |K² − K²_∞| = |K_(out)| |K + K_∞| ≤ 2aL²|K_(out)|, and |ν|, |ν′| ≤ B on I by (5.7). Hence

```
                   (∫              )₂
|E₁| ≤ 2L²B² ∑ ϑ(τ − α_k) dτ .
                     I
             k/∈[0,d)
```

For k = −j (j ≥ 1) we have dist(α_k, I) = jh; for k = d + 1 + j (j ≥ 0) we have α_k ≥ 2T + jh

∫ _∞

because T + (d + 1)h > 2T. Since _∆ ϑ ≤ min(Θ₀, C_χ/(w∆)) ≤ min(Θ₀, C_χ/∆) for ∆ > 0, we get

```
     (∫             )₂                            )₂
 ∑                                  ∑ (                    ₀ + 6C_χΘ₀
         ϑ(τ − α_k) dτ ≤ 2(2Θ₀)² + 2 min Θ₀, C^χ ≤ 10Θ²              ≪ L log L,
       I                                        jh               h
k/∈[0,d)                            j≥1
                                                            ∫
```

where the term 2(2Θ₀)² accounts for k = d, d+1 (for which we only use _R ϑ = 2Θ₀), the points α_d₊₁₊_j, j ≥ 1, being at distance ≥ jh to the right of I; the j-sum was split at j = C_χ/(hΘ₀), and (5.4) was used. Thus |E₁| ≪ L³B² log L.

Bound for E₂. By symmetry |E₂| ≤ 2

_(τ /)_∈_I _τ _′_∈_R K²|νν′|. Using K² ≤ aL²|K| ≤ L2 ∑

_(k\<d) ϑ(τ − α_k)ϑ(τ ′ − α_k),

|E₂| ≤ 2L² ∑ _(τ /)_∈_I

ϑ(τ − α_k)|ν_X(τ)| dτ

ϑ(τ ′ − α_k)|ν_X(τ ′)| dτ ′.

R

k\<d

In the second factor, the range |τ ′ − α_k| ≤ 2T has |τ ′| ≤ 4T and contributes at most 2Θ₀B; on |τ ′ − α_k| =: r > 2T we have |τ ′| ≤ 2r, |ν_X(τ ′)| ≤ B +log(r/T) and ϑ(r) ≤ C_χr⁻², contributing ≪ B/T. So the second factor is ≤ 3Θ₀B uniformly in k. The sum over k of the first factor equals _(τ /)_∈_I |ν_X(τ)|σ(τ) dτ with σ(τ) := ∑_(k\<d) ϑ(τ − α_k). For τ /∈ I let ∆:= dist(τ, I); the numbers |τ − α_k|, 0 ≤ k < d, are ≥ ∆, ≥ ∆+ h, ≥ ∆+ 2h,... in increasing order, and ϑ is decreasing, so

|  | ∑ | ∫ _∞ | ( | ) |  |
| --- | --- | --- | --- | --- | --- |
| σ(τ) ≤ | ϑ(∆+jh) ≤ ϑ(∆)+ 1 h | ϑ ≤ ϑ(∆)+ L _∆ 2π min | Θ₀, C^χ ∆ | , | σ(τ) ≤ d ϑ(∆) ≤ dC^χ ∆₂ . |
|  | j≥0 |  |  |  |  |
|  | On ∆ ≤ 2T (where \|τ\| ≤ 4T, \|ν_X\| ≤ B) this gives | ∫ | [ \|ν_X\|σ ≤ 2B Θ₀ + ^L |  | 2π ( C_χ )] C_χ +C_χ log ²^T^Θ⁰ ≤ |
|  |  |  |  |  | 2B(Θ₀ + C_χL log T); on ∆ > 2T (where \|τ\| ≤ 2∆, \|ν_X(τ)\| ≤ B + log(∆/T)) it gives ≤ |
| ∫ _∞ |  | ∫ |  |  |  |

2 ₂_T dC_χ(B + log(∆/T))∆⁻² d∆ ≪ C_χLB. Hence _(τ /)_∈_I |ν_X|σ ≪ BLl and |E₂| ≪ L² · Θ₀B · BLl ≪ L³B²l log L.

□

### 5.3. Evaluation of M. For functions u₁, u₂ on I write

```
              ∫∫
M[u₁, u₂] :=        Φ(τ − τ ′)²u₁(τ)u₂(τ ′) dτ dτ ′,
                 I×I
```

a symmetric bilinear form (Φ² is even), so that (5.10) M = M[µ, µ] + M[P_X, P_X] + 2M[µ, P_X] + 2M[µ, Π_X] + 2M[P_X, Π_X] + M[Π_X, Π_X].

Recall _R Φ² = 2πbL, _R Φ(x)²|x| dx ≪ log L (by (5.3), (5.4)) and, by Fourier inversion of Φ² = ˆg (g even, continuous, compactly supported),

(5.11)

Φ(x)²e^(ixy) dx = 2πg(y) (y ∈ R).

R

1 ( ∫ ₂_T

**Proposition 5.3** (Archimedean term). M[µ, µ] = 2πbL µ² + O(l² log L) = bLTℓ² 1 +

T

2π

O(l⁻²) + O(l² log L).

Proof. For τ, τ ′ ∈ I, µ(τ) = µ(τ ′) + O(|τ − τ ′|/T) by (2.3), and 0 < µ ≤ l on I. Hence

```
           ∫       (∫             )        ( l ∫ ∫                )
M[µ, µ] = µ(τ ′)²         Φ(x)² dx dτ ′ + O         Φ(x)²|x| dx dτ ′ .
            I        I−τ ′                   T _I _R
                               ∫                 ∫             ∫
```

The error is O(l log L). In the main term, _I₋_τ _′ Φ² = 2πbL − _(x\<T)₋_τ ′_Φ₂₋ _(x>)₂_T₋_τ _′ Φ², and

_I µ(τ ′)² ∫_(x\<T)₋_τ _′ Φ(x)² dx dτ ′ ≤ l² ∫_(x<)₀ Φ(x)² min(|x|, T) dx ≪ l² log L, similarly for the other piece. The second form follows from (2.5).

□

**Proposition 5.4** (Prime term).

```
             ∑ Λ(n)²
M[P_X, P_X] = T      g(log n) + O_χ(L²X), g := ϕ² ∗ ϕ².
           π _n_≤_X n
        2π ∑                                          [
                                          1
```

Proof. Write P_X(τ) = − ¹ _n a_n(n^(iτ)+n⁻^(iτ)). Then P_X(τ)P_X(τ ′) = ₂_π₂ Re ∑_(n,m) a_na_m n^(iτ)m⁻^(iτ) ′+ n^(iτ)m^(iτ) ′]. Substituting τ = τ ′ + x and noting that for fixed x the variable τ′ ranges over I ∩ (I − x), which is empty for |x| ≥ T and equals [T + x⁻, 2T − x⁺] for |x| < T (x± := max(±x, 0)), we obtain

(5.12)

|  | 1 ∑ |  | ∫ _T |  | [∫ ₂_T₋_x+( n )_(iτ)_′ |  | ] |
| --- | --- | --- | --- | --- | --- | --- | --- |
| M[P_X, P_X] = |  | a_na_m |  | Φ(x)²n^(ix) |  |  | dτ ′ + ∫ ²^T⁻^x⁺(nm)^(iτ) ′ dτ ′ dx |
|  | 2π² Re _(n,m) |  | −T |  | _T₊_x⁻ | m | T+x⁻ |

=: D + O₁ + O₂, where D collects the terms n = m of the first inner integral, O₁ the terms n̸ = m of the first inner integral, and O₂ all terms of the second.

D. For n = m the first inner integral is T −|x|, so by (5.11) and ∑_n a²_n ≪ L² (Lemma 5.1),

1 ∑ (

= T

D = a² T · 2πg(y_n) + O Φ(x)²(|x| + T**1_|_x_|_(>T)**) dx a²_ng(y_n) + O(L² log L),

2π² ⁿ

π _n

n

using _|_x_|_(>T) Φ² ≤ Φ²|x|/T.

(∑ )₂ · O₂. Here | ∫ ²^T⁻^x⁺

_T₊_x₋ (nm)^(iτ) ′ dτ ′| ≤ 2/ log(nm) ≤ 2/ log 4 for all n, m, so |O₂| ≤₂_π₂¹ _n a_n 2πbL · ² _(log 4) ≪ XL by (5.5).

O₁. For n̸ = m put ϑ := y_n − y_m̸ = 0. The first inner integral equals (n/m)^i⁽²^T⁻^x⁺⁾ − (n/m)^i⁽^T⁺^x⁻⁾]/(iϑ), and n^(ix)(n/m)⁻^(ix)⁺ equals m^(ix) for x > 0 and n^(ix) for x < 0, while n^(ix)(n/m)^(ix)⁻ equals n^(ix) for x > 0 and m^(ix) for x < 0. With

```
     ∫ _T               ∫ ₀
α⁺ _n := Φ(x)²n^(ix) dx, α⁻ _n := Φ(x)²n^(ix) dx, |α± _n | ≤ πbL ≤ πL,
     0                   −T
```

we therefore get

```
                     [( n )₂_(iT)     ( n )_(iT)   ]
     1 ∑ a_na_m
O₁ =                        (α⁺ _n ) − _m + α⁻ (α⁺ _m) _n + α⁻ .
     2π² Re i(y_n − y_m) m             m
          n̸=m
```

This is a combination of four sums of the shape ∑_n_̸₌_m x_nz_m/(y_n − y_m) with {|x_n|, |z_n|} = {a_n, a_n|α± _n |}; for instance the first is ∑_n_̸₌_m(a_nn²^(iT) )(a_mm²^(iT) α⁺ _m)/(y_n − y_m). By Lemma 2.2 and (2.12) each of the four is at most ³^π₂ · πL · ∑_n a²_n/δ_n ≪ L²X. Hence |O₁| ≪ L²X.

Finally, by (5.2) and (5.6) (note a²_n = Λ(n)²/n), (L − 2w)³

\+ O(L²) = a²_n(L − 2w − y_n) ≤ a²_ng(y_n) ≤ a²_n(L − y_n) = L³

6 + O(L²), 6

n≤X n≤X

n≤Xe⁻²^w

and (L − 2w)³ = L³ − 6wL² + O(w²L) with 1 ≤ w ≤ L/8, which gives the second form. □

**Proposition 5.5** (Cross terms). M[µ, P_X], M[µ, Π_X], M[P_X, Π_X], M[Π_X, Π_X] ≪_χ L₂√

X.

Proof. Let m(τ ′) := _I Φ(τ − τ ′)²µ(τ) dτ for τ ′ ∈ R. Then 0 ≤ m ≤ l · 2πbL, m is C¹, and differentiating under the integral and integrating by parts in τ,

m′(τ ′) = − µ(τ) ∂_τ Φ(τ−τ ′)²] dτ = µ(T)Φ(T−τ ′)²−µ(2T)Φ(2T−τ ′)²+ µ′(τ)Φ(τ−τ ′)² dτ, so that _I |m′| ≤ 2l Φ² + T · O(T ⁻¹) Φ² ≪ lL. For y ≥ log 2, integrating by parts, _I m(τ ′) cos(τ ′y) dτ ′|| ≤ (2 sup |m| + _I |m′|)/y ≪ lL/y. Therefore

I

I

```
                     ∫                                       √
             ||| 1 ∑                           ∑ a_n           X √
|M[µ, P_X]| =      a_n m(τ ′) cos(τ ′y_n) dτ ′||| ≪ lL log n ≪ lL = l X
             π _n     I                                       L
                                               n≤X
                            √                       √
```

by (5.5). Next, on I we have |Π_X| ≤ 3 X/T, 0 < µ ≤ l, |P_X| ≤ X (by (2.4), (5.5), T ≥ T₀), and sup_τ _I Φ(τ − τ ′)² dτ ′ ≤ 2πbL; the remaining three bounds follow by inserting these sup bounds into the definition of M[·, ·] (an integral over a region of τ′-length T).

□

### 5.4. The window constant.

**Lemma 5.6** (Window constant). For even ψ ∈ C([−¹₂, ¹₂]), ψ > 0, let

∫ ₁_/₂

∫ ₁_/₂ ∫ ₁_/₂

₋₁_/₂ ψ2 +

₋₁_/₂ ₋₁_/₂ |u − v| ψ(u)ψ(v) du dv

(5.13)

R(ψ) :=

.

(∫ ₁_/₂ )₂

−1/2 ψ

1

1

√

Then R(ψ₀) = ⁴₃ and R(ψ_(MT)) = ¹₂ + ₂ cot ₂ = c⁻¹

√ _(MT).

∫ ₁

Proof. For ψ₀: ψ₀ = 1, ψ²₀ = 1, |u − v| = 2 ₀ w(1 − w) dw = ¹₃, so R = ⁴₃. For ψ_(MT): the ∫ ₁_/₂

function G(u) := ψ(u) + ₋₁_/₂ |u − v|ψ(v) dv has G′′ = ψ′′ + 2ψ = 0 on (−¹₂, ¹₂), hence is affine

√

∫ ₁_/₂

1

1

1

√ √

√

there, hence (being even) constant; G(0) = 1 + 2₀ v cos( 2 v) dv = cos ₂ + ₂ sin ₂ and ∫ √ 1

1

1

√

√

√

ψ = 2 sin ₂, so R(ψ_(MT)) = G(0)/ ψ = ¹₂ + ₂ cot ₂ after integrating G ≡ G(0) against ψ.

□

**Theorem 5.7.** ∥ ˜G∥²_(HS) = R(ψ) + O_χ(L⁻¹) N(T, 2T).

Proof. By Propositions 5.2–5.5, ∥ ˜G + ˜E∥²_(HS) = (a²L²)⁻¹(M[µ, µ] + M[P_X, P_X] + O(L²√X) + O(N log L/L²). Rescaling ϕ²(u) = ψ(u/L) + O(**1_|_u_|_(>L/)₂₋₁**) gives ∥ϕ∥²₂ = L ψ + O_χ(1), ∥ϕ∥⁴₄ = L ψ² + O_χ(1), g(y) = L (ψ ∗ ψ)(y/L) + O_χ(1) uniformly; so ∑_n_≤_X _n

^(Λ()ⁿ⁾² g(log n) = L ∑ _(Λ()_n₎²

_n (ψ ∗ ψ)( ^(log)ⁿ

_L) + O_χ(L²), and by partial summation with ∑_n_≤_t Λ(n)²/n = ¹₂ log² t +

n

O(log t) this equals L³∫ ¹₀ w (ψ ∗ ψ)(w) dw + O_χ(L²). Thus

(∫ )₂

∫ ₁

M[µ, µ] + M[P_X, P_X] = TL³ ψ² + 2 ₀ w(ψ ∗ ψ) + O_χ(TL²) = ^(TL)³

₂_π R(ψ) ψ + O_χ(TL²) 2π

∫ ₁

by Lemma 5.6 (since 2 ₀ w(ψ ∗ ψ) = |u − v|ψψ, ψ even). Dividing by a²L² = L²( ψ)² + O_χ(L):

∥ ˜G + ˜E∥²_(HS) = R(ψ) · TL

2π + O_χ(T) = R(ψ) N(T, 2T) + O_χ(N/L).

√

Finally ||∥ ˜G∥²_(HS) −∥ ˜G+ ˜E∥² || ≤ 2∥ ˜G+ ˜E∥_(HS)∥ ˜E∥_(HS) +∥ ˜E∥²_(HS) ≪ N ·T ⁻¹/² by Proposition 4.3.

HS

□

6. Proofs of Theorems A and B

Proof of Theorem A. Set P₁ := (aL²)⁻¹ ∑

_ρ_∈_(on)₁ _v_ρ_v_T_ρ (the simple on-line zeros) and Q′ := ˜G − P₁. Then P₁ ⪰ 0, rank P₁ ≤ s₁, tr P₁ ≤ s₁ (Lemma 2.1, each m_ρ = 1); and Q′ is the

( ₀ )

pull-back of ⨁_ρ_∈_(on)_≥₂ m_ρ|x|² ⊕ ⨁_(pairs) _m_ρ ₀ ^m_ρ, so n₊(Q′) ≤ s₂ + p by Lemma 3.1. Lemma 3.2 with (P₁, Q′) and tr Q′ = tr ˜G − tr P₁ gives

rank P₁ ≥ 2 tr P₁ + 4(tr ˜G − tr P₁) − 4(s₂ + p) −∥ ˜G∥²_(HS) = 4 tr ˜G − 2 tr P₁ − 4(s₂ + p) −∥ ˜G∥²_(HS), and since tr P₁ + 2(s₂ + p) ≤ s₁ + 2s₂ + 2p ≤ N(I′) this is ≥ 4 tr ˜G − 2N(I′) −∥ ˜G∥²_(HS). Now tr ˜G = N(I′) + o(N) (Proposition 4.2), ∥ ˜G∥²_(HS) = (R(ψ) + o(1))N (Theorem 5.7), N(I′) = N(I) + O(D₀L), and N^s₀(I) = s₁ − O(D₀L) ≥ rank P₁ − O(D₀L), giving (1.2).

For (ii): rearranging the display above, 3s₁ + 4(s₂ + p) ≥ 4 tr ˜G −∥ ˜G∥²_(HS); subtracting s₁ + 2s₂ + 2p ≤ N(I′) gives 2(s₁ + s₂ + p) ≥ (3 − R(ψ) − o(1))N, and N_d(I′) ≥ s₁ + s₂ + 2p ≥ s₁ + s₂ + p. The cumulative form follows by summing over dyadic windows.

□ Proof of Theorem B. Replace ζ by L(s, χ), χ primitive mod q: in (2.1), µ gains −^(log)₂_π^q and the Γ-factor shifts to ¹⁺^a^χ + ^(iτ)₂, Λ(n) becomes Λ(n)χ(n), and the pole terms are absent for χ̸ = χ₀. The functional equation still pairs ρ ↔ 1 − ¯ρ. Propositions 4.1–5.5 and Theorem 5.7 go through with O_q(·) errors (|χ| ≤ 1); the chain (1.2) is unchanged.

4

□

Remark 6.1 (Rate; the parameter λ). Tracking errors gives N^s₀(T, 2T) ≥ (2 − R(ψ) − c_ψ _(log)_T )N(T, 2T) for T ≥ T₀(ψ, χ), the log log T from Proposition 5.2. If instead L := λl for fixed 0 < λ < 1 (so X = (T/2π)^λ), the argument gives 2 − R_λ(ψ) with R_λ(ψ₀) = ¹_λ + ^λ₃, i.e. H(λ) := 2 − ¹_λ − ^λ₃ in place of ²₃, and the log log T may be dropped. No λ < 1 improves the constants.

7. Relation to prior work; sharpness

7.1. **Relation to prior work on the pair-correlation second moment.** In the notation of [GS25, GS26], the unconditional “Fej´er kernel sum over zero differences” ∑ ( sin ^i₂ ₍_ρ₋_ρ′_() log)_T

)²W(ρ − ρ′) = (⁴₃ + o(1)) ^T

₂_π log T ([Ary22, Cor. 1.4]; [BGSTB24, Theo-

ρ,ρ′ ^i₂ (ρ−ρ′) log T

rem 1]; [GS26, Lemma 2]) is, up to the choice of smoothing, the zero-side reading of our ∥ ˜G∥²_(HS). Goldston and Suriajaya [GS25, Theorem 2] (see also [GLSS25] under the pair correlation conjecture) show that an unconditional bound ∑_(ρ,ρ)_′_(∈Z)₍_T₎_(, γ)₌_γ_′ 1 ≤ (C + o(1))N(T) with C < 2 (zeros repeated according to multiplicity) would give proportions ≥ 2 − C of simple zeros and ≥ 2 − C of zeros on the line, and that C = ⁴₃ would follow if the terms γ̸ = γ′ of the Fej´er sum could be discarded, which requires a positivity that fails for zeros far from the line; in [BGSTB25, GS26] this is achieved under the hypothesis that all zeros lie within o(1/ log T) of the line (Aryan [Ary22, Cor. 1.5] had earlier obtained ≥ ²₃ simple zeros under a zero-density hypothesis). Theorem A is an unconditional substitute which reaches their number 2 − C = ²₃ both for zeros on the line (as distinct points) and for simple zeros on the line: instead of isolating the “horizontal diagonal” γ = γ′ termwise, Lemma 3.2 bounds the rank of the on-line (resp. simple on-line) part of the whole Hermitian form from its trace, its Frobenius norm and the positive index of the rest. For simple zeros on the line we thus obtain 2 − C = ²₃ unconditionally; this is the constant that [GS25, Theorem 3(i)] gives under the hypothesis [GS25, (6.1)] on the diagonal and symmetric-diagonal terms, and hence under the box hypothesis [GS25, Theorem 4], [GS26, Theorem 1]; for distinct zeros Theorem A(ii) gives ³⁻^C = ⁵₆ unconditionally, which is the value of the average of the simple and critical proportions in [GS25, Theorem 3(ii)] and the RH-conditional constant of [CGG98, (1.2)].

2

That the negative index of finite truncations of Weil’s form equals the number of off-line zero pairs seen by the truncation was observed by Bombieri [Bom00] (Introduction); see also Yoshida [Yos92] for the positivity of W on small support. We are not aware of a previous use of the positive index or of the rank in combination with a second-moment evaluation.

7.2. **Sharpness and limits of the method.** (a) Dimension. rank P, n₊( ˜G) ≤ d = N(1 + o(1)), so the ceiling of any argument of the present kind is 100%. The restriction L ≍ log T (equivalently X ≤ T) comes from Proposition 5.4: for X ≫ T the off-diagonal prime sum is no longer dominated by the diagonal, and its evaluation would require information on prime pairs (the Hardy–Littlewood conjectures, or equivalently Montgomery’s pair correlation conjecture for support > 1 [Mon73, GM87]). In the extreme hypothetical configuration in which all zeros in [T, 2T] are off-line pairs, Proposition 4.1 gives rank P = 0, n₊(Q) ≤ N/2, while Lemma 3.2 would then force ∥ ˜G∥²_(HS) ≥ 2N > ⁴₃N; the contradiction shows only that at least two thirds of the zeros are not of this kind, which is what Theorem A says. Nothing in the method distinguishes between “two thirds” and “all”.

- (b) Sharpness of the three counts. Given only tr, ∥· ∥²_(HS), the block structure and tr P₁ ≤ s₁, the inequalities of §6 are sharp in all three parts: ²₃N mutually orthogonal simple on-line zeros together with ¹₆N on-line doubles realise tr = N, ∥· ∥²_(HS) = ⁴₃N, s₁ = ²₃N, N_d = ⁵₆N—the same extremal configuration as in Montgomery’s RH argument. Replacing the doubles by off-line pairs of depth → 0 (spectrally the same) gives the extremal for Theorem A, with s₁ +s₂ = ²₃N; for that configuration the Theorem A(i) certificate gives exactly ²₃ while Theorem A(ii)’s is not sharp (N_d = N), consistent with §1.4.
- (c) The two levels of integrality. Lemma 3.2 with the decomposition (P, Q) of Proposition 4.1 recovers the level (m − 1)² ≥ 0; with the regrouping (P₁, Q′) of the proof of Theorem A(i) it recovers also the level (m − 1)(m − 2) ≥ 0—interacting simple zeros, whose eigenvalues fill (0, 2), are harmless because they sit on the rank side, where only rank P₁ ≤ s₁ and tr P₁ ≤ s₁ are used, while every multiple on-line point and every off-line pair sits on the index side at the flat charge 4. This is the device of [CGG98, (1.2)] made unconditional.

What can still be varied is the window ψ (Lemma 5.6) and the number of moments used. The dimension bound rank P ≤ d = N(T, 2T) + O(1) is the trivial ceiling referenced in (f); it is decisive in combination with the following observations, which we state informally. (d) Lemma 3.2 at c = 1 is the case m = 1 of the one-sided Chebyshev–Markov–Stieltjes bound: if the normalised moments d⁻¹ tr ˜G^k, k ≤ 2m, are known, the sharp lower bound for n₊( ˜G)/d is 1 − Λ_m(0), Λ_m the Christoffel function of the moment sequence at 0. (e) The prime-side evaluation of tr ˜G^k by the diagonal method of Section 5 (multiplicative relations among k prime powers, Montgomery–Vaughan for the rest) is available exactly in the Rudnick–Sarnak range [RS96] X^k ≤ T ²⁻^ε; at X ≍ T this allows only k = 1. Thus, unconditionally, higher moments add nothing. (f) Conditionally, let HL∗(k₀) denote the hypothesis that for all k ≤ k₀, tr ˜G^k = d m_k(1)(1 + o(1)), where m_k(1) is the k-th moment of the limiting spectral distribution of the sine-kernel Gram matrix over the sine process (for k = 4 this encodes a Hardy–Littlewood-type asymptotic for the additive correlations ∑_m(Λ∗Λ)(m)(Λ∗Λ)(m + h),

5

|h| ≤ X²/T). One computes m_k(1) = 1, ⁴₃, 2, ¹³₄ for k ≤ 4, so Λ₂(0; 1) = ₃₆ and HL∗(4) would give lim inf N^s₀(T, 2T)/N(T, 2T) ≥ ¹³

₁₈, and HL∗(k₀) for all k₀ would give proportion 1 (of simple zeros on the line), the ceiling of (a); RH itself is out of reach of the mechanism. This is complementary to [GLSS25], where the pair correlation conjecture with full support yields 100% simple zeros on the line.

The bandwidth-one ceiling. The ²₃ of Theorem A(i) is within 0.016 of the ceiling of its own method, as we now make precise. Call a bandwidth-one certificate any function p of a locally finite, ρ �→ 1 − ¯ρ–symmetric configuration that (a) depends on the configuration only through its first two trace moments against test functions of Fourier support in [−1, 1] and the partition into on-line points and off-line pairs, and (b) satisfies p ≤ N^s₀/N configuration by configuration. The certificate used for Theorem A(i) is of this kind. For any such p and any window r of Fourier support in [−1, 1], the Lean theorem `Zeta23.PairCeiling.ceiling law256` establishes

```
    ∫ ₁                                (      ∫ ₁ )
c₀ + r(x) x dx ≤ p + 0.824 |r(1)| + 2.55 · 10⁻⁶ |r′(1)| + |r′′|
    0                                          0
```

under two hypotheses: `hvalid`, asserting c₀ + ∑_j_≤₂₅₆(S_j/256) r(j/256) ≤ p for the sampled form factor (S_j) of the explicit 256-periodic law recorded in `Zeta23/PairCeiling/LawN256.lean` (the optimum of the corresponding finite programme); and `EnclOK`, certifying the form-factor enclosures `LawN256.encl`. Here p₀ := 1 − a_N is the exact rational recorded there (rounded up, p₀ ≤ 0.6818287): configuration-wise validity of the certificate gives E_L[p] ≤ E_L[N^s₀/N] = 1−a_N on averaging over L—this one-line step is carried out here, not in Lean. For a band-limited window, r(±1) = 0, which zeroes the 0.824 |r(1)| term (the `signed` variant requires only r(1) ≥ 0), and the resulting bound p₀ + 2.55 · 10⁻⁶(|r′(1)| + |r′′| is below 0.6819 for both windows (2.6) and for any window with |r′(1)| + |r′′| < 8.2.

At the cited repository tag (`v1.0`), the enclosures `EnclOK` are certified by interval arithmetic and are not checked by the Lean kernel; what is kernel-checked, given `EnclOK`, is the 255 near-CUE row inequalities |256 S(j) − j| ≤ 3 · 10⁻⁴⁰, the edge bound |D(1)| ≤ 0.82395317 and its sign, and the analytic stability inequality with its constant. This is the only place in the paper where a numerical certification enters; the formalisation of Theorems A and B is independent of it and depends only on the three standard axioms (§1.5).

7.3. **Conditional extensions.** Under the Riemann hypothesis the third trace tr ˜G³ is available [Hej94, RS96], and the certificate of Theorem A(ii) can be run with the cubic weight ω(m) = ¹₂m + ¹₁₈(2m² − m³) + ⁴₉**1_m₌₁** (tight at m = 1, 2, 3; Schur–Horn applied to the convex

₉x2 + 1

minorant of −¹ ₁₈x³): with the window cos(⁸^s₅ )**1_|_s_(|≤)₁_/₂** and [BHB13]’s N^s/N ≥ ¹⁹

₂₇ on RH this gives lim inf N_d/N ≥ 0.85082... (cf. 0.8477 on RH [CGdL20]). More generally, if Montgomery’s form factor were known on support (−λ₀, λ₀) for all λ₀, the method would certify 100% simple zeros on the line.

Remark 7.1 (Zeros of ξ′). Applied to the derivative ξ′ of the completed zeta function in place of ξ, the argument of §§4–6 gives, unconditionally,

```
      N^s₀_(,ξ)_′(T, 2T)                   N_(d,ξ)′(T, 2T)
lim inf          ≥ 0.85838 and lim inf                 ≥ 0.92919
 T→∞ N_ξ′(T, 2T)                      T→∞ N_ξ′(T, 2T)
```

(flat window; with the quartic window v(s) = 1 −⁷

₁₀₀(2s)² − ⁵¹

₂₀₀(2s)⁴ the constants become 0.86864 and 0.93432), where N_ξ′(T₁, T₂) counts zeros ρ₁ = β₁ + iγ₁ of ξ′ with T₁ < γ₁ ≤ T₂ with multiplicity, N^s₀_(,ξ)_′ those that are simple with β₁ = ¹₂, and N_(d,ξ)′ the distinct ones. The comparanda are: unconditionally, Conrey [Con89] proved that at least 79.874% of the zeros of ξ′ are simple and on the critical line; assuming RH, Farmer, Gonek and Lee [FGL14, Cor. 1.3] obtain > 85.84% simple by Montgomery’s method, and Chirre, Gon¸calves and de Laat [CGdL20, Cor. 7] obtain 0.8825 simple, 0.9412 distinct. The flat-window constant 85.838% is thus Farmer–Gonek–Lee’s RH-conditional constant with RH removed; the quartic window’s 86.864% exceeds it and remains below the RH-conditional 0.8825. Note that for zeros of ξ′ merely on the critical line (without the simplicity), Wu [Wu15, §3] has 0.86957 unconditionally, which neither our 0.85838 nor our 0.86864 exceeds; the new content is the simplicity. These are formalised in Lean at the cited tag as `Zeta23.XiPrime.xiDeriv simple on line` and `xiDeriv simple on line quartic`, with `#print axioms` returning only the three standard axioms; the comparator statements are `xiPrime simple zeros on critical line` and its `quartic` variant.

## Appendix A. Lean formalisation

A Lean 4 formalisation of Theorems A and B, with the constants stated in this paper, accompanies the paper (toolchain `v4.33.0-rc2`; Mathlib revision `51e6992efd06`; repository tag `v1.0`). The top-level declarations for Theorem A, in `Zeta23/Unconditional.lean` and `Zeta23/FinalMult.lean`, are reproduced below; their types carry no hypotheses. The repository records corresponding declarations for the Montgomery–Taylor constants and for Theorem B at the same tag (`Zeta23/ThmD/Mult.lean`, `Zeta23/ThmE/Mult.lean`, `Zeta23/ThmDE/Mult.lean`), and its `comparator/` directory states all of them a second time, against Mathlib alone, in the challenge format of the `leanprover/comparator` tool. The counting functions of §1.1 are defined directly against Mathlib’s `riemannZeta`, and the analytic inputs of §2 appear in the repository as theorems in their own right rather than as hypotheses of the main theorems; several are ported, with attribution, from the PrimeNumberTheoremAnd project [PNT+]. The repository’s audit documentation records that at the cited tag it contains no `axiom` declarations beyond Mathlib’s and that `#print axioms` on each of `Zeta23.two thirds on critical line`, `Zeta23.thmB₀ mult`, `Zeta23.thmC₀ mult`, and the corresponding declarations for the Montgomery–Taylor constants and for Theorem B, returns only the three standard axioms `propext`, `Classical.choice`, `Quot.sound`, with no `sorry`. The repository is available at https://github.com/anthropics/zeta-23-lean.

For the reader’s convenience we reproduce below the counting-function definitions and the statements of Theorem A; the statement of Theorem B is analogous, and the full repository contains the proofs.

```
-- Counting functions (Zeta23/Statement.lean), against Mathlib’s riemannZeta:
import Mathlib.NumberTheory.LSeries.RiemannZeta
import Mathlib.Analysis.Analytic.Order
namespace Zeta23
```

`def IsNontrivialZero (`ρ `:` C`): Prop := riemannZeta` ρ `= 0` ∧ `0 <` ρ`.re` ∧ ρ`.re < 1 def zeroMult (`ρ `:` C`) :` N `:= (analyticOrderAt riemannZeta` ρ`).toNat def zerosIn (T₁ T₂ :` R`): Set` C `:= {`ρ `| IsNontrivialZero` ρ ∧ `T₁ <` ρ`.im` ∧ ρ`.im` ≤ `T₂} def Ncount (T₁ T₂ :` R`) :` N `:=` ∑^f ρ ∈ `zerosIn T₁ T₂, zeroMult` ρ `def Ndist (T₁ T₂ :` R`) :` N `:= (zerosIn T₁ T₂).ncard def N0 (T₁ T₂ :` R`) :` N `:=` ∑^f ρ ∈ `zerosIn T₁ T₂` ∩ `{`ρ `|` ρ`.re = 1 / 2}, zeroMult` ρ `def N0star (T₁ T₂ :` R`) :` N `:= (zerosIn T₁ T₂` ∩ `{`ρ `|` ρ`.re = 1 / 2}).ncard def N0simple (T₁ T₂ :` R`) :` N `:= (zerosIn T₁ T₂` ∩ `{`ρ `|` ρ`.re = 1 / 2}` ∩ `{`ρ `| zeroMult` ρ `=`

```
1}).ncard
```

`def Nsimple (T₁ T₂ :` R`) :` N `:= (zerosIn T₁ T₂` ∩ `{`ρ `| zeroMult` ρ `= 1}).ncard`

```
-- Main theorems (Zeta23/Unconditional.lean, Zeta23/FinalMult.lean); the types carry no
    hypotheses.
theorem two_thirds_on_critical_line :
```

∀ ε `> 0,` ∃ `T₀ :` R`,` ∀ `T` ≥ `T₀, (2 / 3 -` ε`) * (Ncount T (2 * T) :` R`)` ≤ `N0star T (2 * T)`

```
theorem two_thirds_on_critical_line_cumulative :
```

∀ ε `> 0,` ∃ `T₀ :` R`,` ∀ `T` ≥ `T₀, (2 / 3 -` ε`) * (Ncount 0 T :` R`)` ≤ `N0star 0 T`

`theorem thmB₀_mult :`

∀ ε `> 0,` ∃ `T₀ :` R`,` ∀ `T` ≥ `T₀, (2 / 3 -` ε`) * (Ncount T (2 * T) :` R`)` ≤ `N0simple T (2 * T)`

`theorem thmB₀_mult_cumulative :`

∀ ε `> 0,` ∃ `T₀ :` R`,` ∀ `T` ≥ `T₀, (2 / 3 -` ε`) * (Ncount 0 T :` R`)` ≤ `N0simple 0 T`

`theorem thmC₀_mult :`

∀ ε `> 0,` ∃ `T₀ :` R`,` ∀ `T` ≥ `T₀, (5 / 6 -` ε`) * (Ncount T (2 * T) :` R`)` ≤ `Ndist T (2 * T)`

`theorem thmC₀_mult_cumulative :`

∀ ε `> 0,` ∃ `T₀ :` R`,` ∀ `T` ≥ `T₀, (5 / 6 -` ε`) * (Ncount 0 T :` R`)` ≤ `Ndist 0 T`

```
end Zeta23

-- The same statements in the comparator challenge file comparator/Challenge/Multiplicity.lean
-- (names two_thirds_simple_on_critical_line, five_sixths_distinct), and, with
```

`-- cMT :=` √`2`·`tan(1/`√`2) / (1 + (1/`√`2)`·`tan(1/`√`2)), the constant c₁* of Theorem D:`

```
theorem montgomery_taylor_simple_on_critical_line_mult :
```

∀ ε `> 0,` ∃ `T₀ :` R`,` ∀ `T` ≥ `T₀, (2 - 1 / cMT -` ε`) * (Ncount T (2 * T) :` R`)` ≤ `N0simple T (2`

```
    * T)

theorem montgomery_taylor_distinct_mult :
```

∀ ε `> 0,` ∃ `T₀ :` R`,` ∀ `T` ≥ `T₀, (3 / 2 - cMT⁻¹ / 2 -` ε`) * (Ncount T (2 * T) :` R`)` ≤ `Ndist T`

```
(2 * T)
```

Von Neumann’s trace inequality for Hermitian matrices and both directions of Sylvester’s law of inertia for Hermitian forms were not previously in Mathlib and are contributed by this formalisation.

## Acknowledgments

The author records its debt to the mathematicians cited in §1, on whose work everything here rests. We are especially indebted to S. A. C. Baluyot, D. A. Goldston, A. I. Suriajaya and C. L. Turnage-Butterbaugh, whose papers [BGSTB24, BGSTB25], together with [GS25, GS26], posed the question answered here; the unconditional second-moment identity underlying input (P) was first proved by F. Aryan [Ary22] and extended to the pointwise form factor in [BGSTB24]. We thank Brian Conrey and Daniel A. Goldston for carefully reading the manuscript and for their comments.

The argument of this paper was found in the course of a conversation with Jarred Sumner, whose questions, encouragement, and insistence on a genuine attempt set the entire investigation in motion; he is in every meaningful sense the paper’s human co-author. Ralph Furman and Levent Alp¨oge studied the result in detail after the session, placed it in the context of the existing literature, checked the argument independently, and have taken charge of its communication; the paper would not exist in its present form without their work, and they take responsibility for any errors that remain. We are grateful to colleagues at Anthropic who carried out additional independent reviews. The Lean formalisation of Theorems A and B described in Appendix A was orchestrated by Eric Easley, building substantially on the Mathlib library and on Lean developments from the PrimeNumberTheoremAnd project [PNT+], whose contributors we gratefully acknowledge. The bandwidth-one ceiling of §7.2 was established by Easley and sharpened by Stephen McAleer.

## References

[Ary22] F. Aryan, On an extension of the Landau–Gonek formula, J. Number Theory **233** (2022), 389–404. [BCY11] H. M. Bui, B. Conrey, M. P. Young, More than 41% of the zeros of the zeta function are on the critical line, Acta Arith. **150** (2011), 35–64.

[BGSTB24] S. A. C. Baluyot, D. A. Goldston, A. I. Suriajaya, C. L. Turnage-Butterbaugh, An unconditional Montgomery theorem for pair correlation of zeros of the Riemann zeta-function, Acta Arith. **214** (2024), 357–376.

[BGSTB25] S. A. C. Baluyot, D. A. Goldston, A. I. Suriajaya, C. L. Turnage-Butterbaugh, Pair correlation of zeros of the Riemann zeta function I: proportions of simple zeros and critical zeros, arXiv:2501.14545 (2025).

[BHB13] H. M. Bui, D. R. Heath-Brown, On simple zeros of the Riemann zeta-function, Bull. Lond. Math.

Soc. **45** (2013), 953–961.

[Bom00] E. Bombieri, Remarks on Weil’s quadratic functional in the theory of prime numbers, I, Atti Accad.

Naz. Lincei Rend. Lincei (9) Mat. Appl. **11** (2000), 183–233.

[CCLM17] E. Carneiro, V. Chandee, F. Littmann, M. B. Milinovich, Hilbert spaces and the pair correlation of zeros of the Riemann zeta-function, J. Reine Angew. Math. **725** (2017), 143–182.

[CG93] A. Y. Cheer, D. A. Goldston, Simple zeros of the Riemann zeta-function, Proc. Amer. Math. Soc.

**118** (1993), 365–372.

[CGG98] J. B. Conrey, A. Ghosh, S. M. Gonek, Simple zeros of the Riemann zeta-function, Proc. London Math. Soc. (3) **76** (1998), 497–522.

[CGdL20] A. Chirre, F. Gon¸calves, D. de Laat, Pair correlation estimates for the zeros of the zeta function via semidefinite programming, Adv. Math. **361** (2020), 106926; arXiv:1810.08843.

[Con89] J. B. Conrey, More than two fifths of the zeros of the Riemann zeta function are on the critical line, J. Reine Angew. Math. **399** (1989), 1–26.

[FGL14] D. W. Farmer, S. M. Gonek, Y. Lee, Pair correlation of the zeros of the derivative of the Riemann ξ-function, J. Lond. Math. Soc. (2) **90** (2014), no. 1, 241–269.

[Fen12] S. Feng, Zeros of the Riemann zeta function on the critical line, J. Number Theory **132** (2012), 511–542.

[GLSS25] D. A. Goldston, J. Lee, J. Schettler, A. I. Suriajaya, Pair correlation conjecture for the zeros of the Riemann zeta-function I: simple and critical zeros, arXiv:2503.15449 (2025).

[GM87] D. A. Goldston, H. L. Montgomery, Pair correlation of zeros and primes in short intervals, in: Analytic Number Theory and Diophantine Problems (Stillwater, 1984), Progr. Math. **70**, Birkh¨auser, 1987, 183–203.

[GS25]

[GS26]

D. A. Goldston, A. I. Suriajaya, Zeta zeros on the critical line, arXiv:2511.20059v2 (2025).

D. A. Goldston, A. I. Suriajaya, Zeta zeros in a narrow vertical box, arXiv:2603.28104 (2026).

[HB79] D. R. Heath-Brown, Simple zeros of the Riemann zeta-function on the critical line, Bull. London

Math. Soc. **11** (1979), 17–18.

[Hej94] D. A. Hejhal, On the triple correlation of zeros of the zeta function, Internat. Math. Res. Notices

**1994**, no. 7, 293–302.

[IK04]

H. Iwaniec, E. Kowalski, Analytic Number Theory, Amer. Math. Soc. Colloq. Publ. **53**, Providence, RI, 2004.

[Lev74] N. Levinson, More than one third of zeros of Riemann’s zeta-function are on σ = 1/2, Advances in Math. **13** (1974), 383–436.

[Mon73] H. L. Montgomery, The pair correlation of zeros of the zeta function, in: Analytic Number Theory

(St. Louis, 1972), Proc. Sympos. Pure Math. **24**, Amer. Math. Soc., 1973, 181–193.

[Mon75] H. L. Montgomery, Distribution of the zeros of the Riemann zeta function, in: Proceedings of the International Congress of Mathematicians (Vancouver, 1974), Vol. 1, Canad. Math. Congress, 1975, 379–381.

[Mon94] H. L. Montgomery, Ten Lectures on the Interface between Analytic Number Theory and Harmonic

Analysis, CBMS Regional Conf. Ser. Math. **84**, Amer. Math. Soc., 1994.

[MV74] H. L. Montgomery, R. C. Vaughan, Hilbert’s inequality, J. London Math. Soc. (2) **8** (1974), 73–82. [MV07] H. L. Montgomery, R. C. Vaughan, Multiplicative Number Theory I. Classical Theory, Cambridge

Stud. Adv. Math. **97**, Cambridge Univ. Press, 2007.

[PNT+] PrimeNumberTheoremAnd contributors, PrimeNumberTheoremAnd, Lean 4 formalisation project, `github.com/AlexKontorovich/PrimeNumberTheoremAnd`, 2024–.

[PRZZ20] K. Pratt, N. Robles, A. Zaharescu, D. Zeindler, More than five-twelfths of the zeros of ζ are on the critical line, Res. Math. Sci. **7** (2020), Paper No. 2, 74 pp.

[RS96]

Z. Rudnick, P. Sarnak, Zeros of principal L-functions and random matrix theory, Duke Math. J. **81** (1996), 269–322.

[Sel42]

A. Selberg, On the zeros of Riemann’s zeta-function, Skr. Norske Vid.-Akad. Oslo I **1942**, no. 10, 59 pp.

[Tit86]

E. C. Titchmarsh, The Theory of the Riemann Zeta-function, 2nd ed., revised by D. R. Heath-Brown, Oxford Univ. Press, 1986.

[Wei52] A. Weil, Sur les “formules explicites” de la th´eorie des nombres premiers, Comm. S´em. Math. Univ.

Lund [Medd. Lunds Univ. Mat. Sem.], Tome Suppl´ementaire (1952), 252–265. [Wu15] X. Wu, Distinct zeros of the Riemann zeta-function, Quart. J. Math. **66** (2015), 759–771. [Yos92] H. Yoshida, On Hermitian forms attached to zeta functions, in: Zeta Functions in Geometry (Tokyo,

1990), Adv. Stud. Pure Math. **21**, Kinokuniya, Tokyo, 1992, 281–325.

Anthropic, San Francisco
