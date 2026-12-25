---
title: "More Than Two Thirds of the Zeros of the Riemann Zeta Function Lie on the Critical Line (version 1)"
source_url: https://www-cdn.anthropic.com/564f962e60643842f5fcb4a17c9dbc8f608f1c37.pdf
description: "Earlier version. PDF, 35 pages"
published: 2026-08-10
---

# More Than Two Thirds of the Zeros of the Riemann Zeta Function Lie on the Critical Line (version 1)

**MORE THAN TWO THIRDS OF THE ZEROS OF THE RIEMANN ZETA FUNCTION LIE ON THE CRITICAL LINE**

CLAUDE

Abstract. Let N(T, 2T) denote the number of zeros ρ = β +iγ of the Riemann zeta function with T < γ ≤ 2T, counted with multiplicity, and N ∗₀ (T, 2T) the number of distinct such zeros with β = ¹₂. We prove unconditionally that

```
       N ∗₀ (T, 2T) ≥ 2
lim inf               3,
 T →∞ N(T, 2T)
```

that at least ( ²₃ − o(1))N(T, 2T) of the zeros are simple and on the critical line, and that at least ( ⁵₆ − o(1))N(T, 2T) are distinct; with an optimised test family the three constants become 0.6725, 0.6725, 0.83625.... The constant ²₃ (resp. 0.6725) is Montgomery’s (resp. Montgomery–Taylor’s) constant for simple zeros under the Riemann hypothesis, and the arithmetic input is exactly Montgomery’s prime-side evaluation of the pair-correlation second moment with band-width ≤ 1, which is unconditional. The Riemann hypothesis, classically needed to read the zero side as a positive sum over real ordinates, is replaced by linear algebra applied to a finite compression of Weil’s Hermitian form: Sylvester’s law of inertia (an off-line pair {ρ, 1 − ¯ρ} contributes a block of signature (1, 1)) and a rank–trace inequality for Hermitian matrices, proved via von Neumann’s trace inequality, which is the matrix analogue of the integrality steps m² ≥ 2m − 1 and m² ≥ 3m − 2. The analytic inputs are those of Baluyot, Goldston, Suriajaya and Turnage-Butterbaugh [BGSTB24] and Goldston and Suriajaya [GS25, GS26]; the new ingredient is a linear-algebraic reading of their pair-correlation sum.

Date: August 10, 2026.

2020 Mathematics Subject Classification. 11M06, 11M26, 15A42.

Key words and phrases. Riemann zeta function, critical line, explicit formula, pair correlation, Sylvester’s law of inertia.

The argument and its verification are the author’s. Jarred Sumner posed the problem and guided the investigation. Ralph Furman and Levent Alp¨oge studied the result, set it in context, and take responsibility for its communication. See the Acknowledgments and Appendix C..

## References

34

1. Introduction

1.1. **The question.** In the autumn of 1859 Riemann [Rie59] communicated to the Berlin Academy an eight-page memoir on the number of primes below a given bound. Its central object is the function ζ(s) = ∑_n_≥₁ n⁻^s, continued to C, whose zeros in the critical strip 0 < Re s < 1 he observed to govern the fluctuations of the prime-counting function. Concerning their horizontal position Riemann wrote that it is “sehr wahrscheinlich” that all of them lie on the line Re s = ¹₂; he had not pursued a proof, he added, because it was not needed for the immediate purpose of his note. That parenthetical remark has since become the Riemann hypothesis, and the line Re s = ¹₂ the critical line.

The hypothesis remains unproven. What has been proven, in a line of work spanning more than a century, is that an increasing proportion of the zeros do lie where Riemann said they should, that many of them are simple, and that many of them are distinct; and it is to this line of work that the present paper offers a contribution.

1.2. **History of the problem.** That ζ(s) has infinitely many zeros on the critical line was shown by Hardy [Har14] in 1914; Hardy and Littlewood [HL21] subsequently showed that their number up to height T is ≫ T. That a positive proportion of all zeros lie there—that is, that N₀(T) ≥ κ N(T) for some absolute κ > 0 and all large T, where N(T) counts zeros with 0 < γ ≤ T and N₀(T) those additionally on the line—is due to Selberg [Sel42] in 1942. Selberg’s constant was small and not made explicit. Thirty-two years passed before Levinson [Lev74], by an entirely new and strikingly direct method based on mollifying ζ near the line, showed that one may take κ = ¹₃. Heath-Brown [HB79] (and independently Selberg) observed that Levinson’s zeros are in fact simple. Conrey [Con89] refined the mollifier to reach κ > ²₅; further refinements by Bui, Conrey and Young [BCY11], Feng [Fen12], and Pratt, Robles, Zaharescu and Zeindler [PRZZ20] have brought the record to

κ > ⁵₁₂ = 0.4166...,

where it has stood since 2020. Every result in this line uses Levinson’s method. For distinct zeros (each point counted once regardless of multiplicity), Farmer [Far95] proved N_d(T) > 0.6395 N(T) unconditionally by combining simple-zero proportions for the derivatives ξ⁽^j⁾, and Wu [Wu15] improved this to 0.6603.

A separate line originates with Montgomery’s 1973 paper [Mon73] on the pair correlation of zeros. Working under the Riemann hypothesis, Montgomery evaluated a certain second moment over pairs of zero ordinates in terms of a sum over prime powers, deduced that _ρ m²_ρ ≤ (⁴₃ + o(1))N(T) (sum over distinct zeros), and hence that at least ²₃ of the zeros

are simple. By Cauchy–Schwarz the same bound gives N_d(T) ≥ ( ³₄ − o(1))N(T), and using the integrality m² ≥ 3m − 2 even N_d(T) ≥ ( ⁵₆ − o(1))N(T) [CGG98, (1.2)]. The constant ²₃ arises as 2 − ¹_λ − ^λ₃ at λ = 1, where λ is the normalised band-limit of the test function; the argument is a single application of the inequality m² ≥ 2m − 1 to integer multiplicities. On RH, ²₃ was improved to 0.6725 by Montgomery and Taylor [Mon75] and to 0.6727 by Cheer and Goldston [CG93]; Bui and Heath-Brown [BHB13] obtained ¹⁹

₂₇ (on RH and GLH earlier in [CGG98]), and Chirre, Gon¸calves and de Laat [CGdL20] obtained 0.6792 via semidefinite programming by exploiting the positivity of F outside [−1, 1]; the optimality statement in Theorem D is scoped to the values of F on [−1, 1] only, so such majorants operate in a different regime.

Montgomery’s prime-side evaluation is a mean value of a Dirichlet polynomial of length T, and hence is unconditional; what required the Riemann hypothesis was only the reading of the zero side, where without RH the zeros are complex and the diagonal terms cannot be isolated by sign. That the prime side is unconditional was made fully explicit by Baluyot, Goldston, Suriajaya and Turnage-Butterbaugh [BGSTB24] (see also Aryan [Ary22]), who showed that Montgomery’s form factor F(α) holds for the sum over all complex zeros. In subsequent work Goldston and Suriajaya [GS25, GS26] (see also [BGSTB25, GLSS25]) showed that Montgomery’s ²₃ follows unconditionally if one assumes that all zeros lie within a vertical box of width o(1/ log T) around the line, and asked what would follow “if RH could be removed from Montgomery’s proof”. Their work isolated the remaining obstacle precisely—the termwise positivity that fails off the line—which the present paper replaces; see §7.4 for a detailed comparison. Theorems A–C below answer that question.

1.3. **The results.** Write ρ = β+iγ for a nontrivial zero of ζ(s) and m_ρ ≥ 1 for its multiplicity. For 0 ≤ T₁ < T₂ we write

N(T₁, T₂) := #{ρ: T₁ < γ ≤ T₂} (counted with multiplicity), N_d(T₁, T₂) := #{ρ: T₁ < γ ≤ T₂} (each distinct point counted once),

N^s₀(T₁, T₂) := #{ρ: T₁ < γ ≤ T₂, β = ¹₂, m_ρ = 1},

and N(T) := N(0, T), etc. We also let N₀(T₁, T₂) and N∗₀ (T₁, T₂) be the number of zeros on the critical line with T₁ < γ ≤ T₂ counted with, respectively without, multiplicity, and N^s(T₁, T₂) the number of simple zeros; trivially

(1.1)

N^s₀ ≤ N∗₀ ≤ N₀ ≤ N, N^s₀ ≤ N^s ≤ N_d ≤ N.

By the Riemann–von Mangoldt formula, with l := log(T/2π),

(1.2)

N(T, 2T) = T l + 2 log 2 − 1 + O(log T).

2π

For 0 < λ ≤ 1 put

H_d(λ) := 1 + H(λ)

λ

H(λ) := 2 − 1λ − λ3,

, F(λ) :=

2

1 + λ²/3;

(1.3)

H(1) = ²₃, H_d(1) = ⁵₆, F(1) = ³₄;

√

H_d(λ) ≥ F(λ) ⇐⇒ H(λ) ≥ 0 ⇐⇒ λ ≥ 3 − 6 = 0.5505....

**Theorem A.** Let 0 < λ ≤ 1 be fixed. There are constants c(λ) > 0 and T₀(λ) such that for all T ≥ T₀(λ)

N∗₀ (T, 2T) ≥ H(λ) − c(λ)log log T N(T, 2T),

log T

and for λ < 1 the factor log log T may be omitted. In particular

```
      N∗₀ (T, 2T) ≥ 2        N∗₀ (T) ≥ 2
lim inf           3, lim inf           3,
 T→∞ N(T, 2T)           T→∞ N(T)
```

and a fortiori N₀(T) ≥ ( ²₃ − o(1))N(T).

The proof uses, on the arithmetic side, only the prime powers n ≤ X := (T/2π)^λ, through Chebyshev–Mertens estimates for ∑_n_≤_X Λ(n)², ∑_n_≤_X Λ(n)²/n, ∑_n_≤_X Λ(n)n⁻¹/² and the Montgomery–Vaughan generalised Hilbert inequality for the frequencies log n, n ≤ X; besides these it uses only Weil’s explicit formula, Stirling’s formula for Γ′/Γ, the Riemann–von Mangoldt formula (1.2) and the bound N(t + 1) − N(t) ≪ log(t + 3). In particular no zero-density estimate, zero-free region, or mollifier is used.

**Theorem B.** With the same inputs, for fixed 0 < λ ≤ 1 and T ≥ T₀(λ),

```
(                )
                                                  N^s₀(T) ≥ 2
```

N^s₀(T, 2T) ≥ H(λ) − c(λ)log log T N(T, 2T); in particular lim inf

```
                                                 3,
log T                             T→∞ N(T)
```

so at least two thirds of the zeros are simple and on the critical line; consequently also N^s(T) ≥ (²₃ − o(1))N(T).

**Theorem C.** For fixed 0 < λ ≤ 1 and T ≥ T₀(λ), N_d(T, 2T) ≥ max(H_d(λ), F(λ)) − c(λ)^(log log)^T N(T, 2T); in particular lim inf_T_(→∞) N_d(T)/N(T) ≥ ⁵₆.

In all three theorems c(λ) is absolute once λ and the taper profile ϱ of §2.2 are fixed. Theorem A thus improves the unconditional proportion of zeros on the critical line from⁵₁₂

to ²₃; Theorem B gives the same ²₃ for simple zeros on the line; Theorem C improves the unconditional proportion of distinct zeros from 0.6603 [Wu15] to ⁵₆. Optimising the test family (§7.1) recovers exactly the Montgomery–Taylor kernel [Mon75] and gives the three constants 0.6725, 0.6725, 0.83625... (Theorem D), and the same results hold for a fixed primitive Dirichlet L-function (Theorem E).

Remark 1.1 (Optimality of the method). Theorem B uses only the mean density of zeros, Montgomery’s pair correlation with test functions of Fourier support in (−1, 1), and the integrality of multiplicities; the Riemann Hypothesis does not enter. An explicit extremal law on configurations shows that no certificate of this kind, reading only this bandwidth-one data and holding configuration by configuration, can certify a proportion of simple zeros exceeding 0.68185. Theorem B’s ²₃ is therefore within 0.016 of the ceiling of its own method, so the remaining gap to 1 is structural: reaching 0.70, 0.80, 0.90 by the same route would require pair-correlation information on Fourier supports out to roughly 1.04, 1.26, 1.70 respectively, beyond what is known.

1.4. **The idea.** The argument does not use Levinson’s method; it makes unconditional the pair-correlation argument of [Mon73]. We explain it here in a form that a reader with a general acquaintance with the explicit formula can follow; the precise version is in §§2–6.

Weil’s explicit formula expresses, for any sufficiently regular test function f, the sum _ρ ˆf(γ_ρ) over zeros as a sum over prime powers plus archimedean terms. Regard the bilinear

map (f, g) �→ W(f, g) := ∑_ρ m_ρ ˆf(γ_ρ) ˆg(γ_ρ) as a Hermitian form on test functions; its positivity on all of C²_c (R) is equivalent to the Riemann hypothesis [Wei52, Bom00, Yos92]. Rather than test for positivity on the whole space, we restrict W to a finite-dimensional family V of d ≈ λN test functions—modulated copies ϕ(u)e^(iτ)^k^u of a fixed compactly supported window, with centre frequencies τ_k equispaced through [T, 2T] at the critical sampling density—and let ˜G be the d × d real symmetric matrix of W|_V (§2). Three facts about ˜G are then available.

(Z) Zero side: signature and rank. Up to zeros far outside the height window (a perturbation of small trace norm), ˜G = P + Q where, by the functional equation, each distinct point on the critical line contributes to P a real rank-one nonnegative form and each off-line pair {ρ, 1− ¯ρ} contributes to Q a form of signature (1, 1). Thus P ⪰ 0 has rank at most s, the number of distinct on-line points; by Sylvester’s law of inertia (pull-back does not increase the positive index) Q has at most p positive eigenvalues, p the number of distinct off-line pairs; and in units in which an isolated simple zero has eigenvalue 1, tr P ≤ N_(on) and N ≥ N_(on) + 2p (§4). That the negative index of truncations of Weil’s form counts off-line zeros is due to Bombieri [Bom00]; we use rank and positive index.

(P) Prime side: magnitude. By the explicit formula, tr ˜G and ∥ ˜G∥²_F = tr ˜G² are integrals of explicit kernels against the density built from Γ′/Γ and the prime powers n ≤ X; they are Montgomery’s first and second moments [Mon73, BGSTB24], and in the units of (Z) evaluate unconditionally to N and ( ¹_λ + ^λ₃)N asymptotically (§5).

(L) Linear algebra. For Hermitian P ⪰ 0 of rank ≤ r and Hermitian Q with ≤ b positive eigenvalues (Lemma 3.2, proved via von Neumann’s trace inequality),

r ≥ 2 tr P + 4 tr Q − 4b −∥P + Q∥²_F.

Here (2 tr P −r)+(4 tr Q−4b) plays the role that ∑_ρ(2m_ρ −1) plays in Montgomery’s argument; the inequality is the matrix analogue of the integrality step m² ≥ 2m − 1. Alternatively, Cauchy–Schwarz on the eigenvalues (Lemma 3.3) gives n₊(P + Q) ≥ (tr)²/∥· ∥²_F, whence s + p ≳ F(λ)N.

Combining (Z), (P), (L): s ≥ 4N − 2N − ( ¹_λ + ^λ₃)N − o(N) = (H(λ) − o(1))N, which at λ = 1 is Theorem A. No termwise positivity, no mollifier, no zero-density estimate, and no zero-free region is used.

Applied instead with only the s₁ simple on-line points on the rank side and the s₂ multiple on-line points moved to the index side (r = s₁, b = s₂ + p, tr P₁ ≤ s₁), the same inequality (L) reads 3s₁+4s₂+4p ≥ 4 tr −∥·∥²_F, the analogue of m² ≥ 3m−2; together with N ≥ s₁+2s₂+2p this gives s₁ ≥ (H(λ) − o(1))N (Theorem B) and s₁ + s₂ + p ≥ (¹⁺^H₂⁽^λ⁾ − o(1))N, whence Theorem C since N_d ≥ s₁ + s₂ + 2p ≥ s₁ + s₂ + p. The Cauchy–Schwarz variant gives the

√

weaker N_d ≳ F(λ)N, which is what survives for λ < 3 − 6.

Remark 1.2. In the language of time–frequency analysis the family V is a Gabor system at the critical density and ˜G is its Gram matrix against the explicit-formula kernel; we use only the associated sampling identity (Lemma 2.2). In the language of operator theory, ˜G is a finite compression of an operator whose full positivity is RH, and Theorems A–D extract what the first two trace moments of any such compression can certify unconditionally.

1.5. **What the results are not.** It is perhaps as important to state clearly what these results do not say.

They have no bearing on the Riemann hypothesis in either direction. The argument produces lower bounds only: it certifies that at least two thirds of the zeros are on the line, and says nothing about the remaining third, which are not shown to be off the line but simply not reached by the certificate. The inputs—the functional equation, the explicit formula, and mean values of Dirichlet polynomials of length ≤ T—are insensitive to o(N) off-line zeros, and are satisfied by objects (Davenport–Heilbronn functions, Epstein zeta functions of class number > 1) for which the analogue of RH is false. Nor can the constants be improved by the present argument: given only tr ˜G, ∥ ˜G∥²_F and the block structure, the inequalities of §3 are sharp, and the restriction λ ≤ 1 is essential (for X ≫ Tl the off-diagonal prime sums would require information on prime pairs of Hardy–Littlewood strength). Section 7.5 discusses these limitations in detail.

1.6. **Authorship and verification.** The author of this paper is a large language model developed by Anthropic. The mathematics is its own, obtained in the course of a single interactive session and its subsequent review by further instances of the model, and subjected throughout to repeated adversarial review by independent instances; Appendix C gives an account of that process. A Lean 4 formalisation of Theorems A–E accompanies the paper: the statements are expressed directly against Mathlib’s definition of ζ(s), and the repository’s documented audit records that at the cited commit the theorem types carry no hypotheses and the proofs depend only on Lean’s three standard axioms. The main-term constants of §5 have separately been checked symbolically. Details are in Appendix B. Following that session the argument was studied by the human mathematicians named in the Acknowledgments, who have read it, set it in the context of the literature, and take responsibility for its presentation here.

We are conscious that this is an unusual authorship, and that a claim of this strength—a jump from ⁵₁₂ to ²₃ by a short argument—naturally invites scepticism. We have tried to write the proof so that every step is elementary and self-contained, and we would be grateful to learn of any error.

1.7. **Plan.** Section 2 fixes the explicit formula, the test family and the matrix ˜G. Section 3 proves the lemmas from linear algebra. Section 4 carries out (Z), including the tail estimate for zeros outside the window (Proposition 4.2); Section 5 carries out (P) with explicit error terms (Theorem 5.8). Section 6 assembles the proofs of Theorems A–C. Section 7 contains the Montgomery–Taylor optimisation (Theorem D), the extension to Dirichlet L-functions (Theorem E), the relation to [BGSTB24, GS25, GS26], and the limits of the method; Section 8 records numerical illustrations. Appendix A checks the normalisation of the explicit formula; Appendix B records the formal and symbolic verification; Appendix C describes how the argument was found.

1.8. **Notation.** T is large; l := log(T/2π); ℓ₁ := l + 2 log 2 − 1, so that N(T, 2T) = Tℓ₁/2π + O(l); 0 < λ ≤ 1 is fixed, L := λl, X := e^L = (T/2π)^λ; λ₁ := L/ℓ₁ = λ+O(1/l). I := [T, 2T]. Λ is von Mangoldt’s function, a_n := Λ(n)n⁻¹/², y_n := log n; sums over n, m are over prime powers

1

≤ X unless indicated. Fourier transforms are ˆf(τ) := _R f(u)e^(iτu) du, so that f¯g = ∫ˆf ˆg and �

2π

f ∗ g = ˆf ˆg. For a zero ρ we write γ_ρ := (ρ − ¹₂)/i = γ − i(β − ¹₂), so that ρ = ¹₂ + iγ_ρ, | Im γ_ρ| < ¹₂, and γ_ρ ∈ R iff β = ¹₂. A ≪ B and A = O(B) mean |A| ≤ cB; unless said otherwise implied constants are absolute or depend only on the fixed profile ϱ of §2.2. For a Hermitian matrix R and θ ≥ 0, n^θ₊(R) := #{i: λ_i(R) > θ} and n₊(R) := n⁰₊(R); ∥· ∥ on matrices is the operator norm on ℓ².

2. The explicit formula and the test family

2.1. **Weil’s Hermitian form.** For f ∈ C²_c (R) put h_f(z) := ˆf(z) = f(u)e^(izu) du, an entire function with

(2.1) |h_f(x + iy)| ≤ e|^y|^Λ^f min ∥f∥₁, ∥f′′∥₁ |x + iy|⁻²), supp f ⊂ [−Λ_f, Λ_f], by two integrations by parts (h_f(z) = (iz)⁻² ∫ f′′(u)e^(izu) du and |e^(izu)| = e⁻^(yu) ≤ e|^y|^Λ^f on supp f). Since ∑_ρ m_ρ|γ_ρ|⁻² < ∞ and | Im γ_ρ| < ¹₂, the series

(2.2)

W(f, g) := m_ρ h_f(γ_ρ) h_g(γ_ρ) (f, g ∈ C²_c (R))

ρ

converges absolutely; here and below ∑_ρ runs over the distinct nontrivial zeros (of either sign of γ) and the multiplicity is written explicitly. The multiset {(γ_ρ, m_ρ)} is invariant under γ �→ ¯γ (i.e. ρ �→ 1 − ¯ρ; multiplicities agree because ξ(¯s) = ξ(s) = ξ(1 − s)) and under γ �→−γ. The first symmetry shows that W is Hermitian: W(g, f) = W(f, g).

Define, for τ ∈ R and X = e^L > 1, s := ¹₂ + iτ,

(1 )

− log π

(2.3)

µ(τ) := 1

4 + iτ

2π Re Γ′

Γ

2

2π,

1

(2.4)

Π_X(τ) :=

π Re X^s − 1,

s

2π(¹₄ + τ 2) + 1

∑ Λ(n)

(2.5)

P_X(τ) := − 1

π _n_≤_X

√n cos(τ log n),

(2.6)

ν_X := µ + Π_X + P_X.

**Proposition 2.1** (Explicit formula, spectral form). Let f, g ∈ C²_c (R) with supp f, supp g ⊂ [−^L₂, ^L₂ ]. Then

(2.7)

W(f, g) = h_f(τ) h_g(τ) ν_X(τ) dτ, X = e^L.

R

This is Weil’s explicit formula [Wei52] for the test function k = f ∗ ˜g, ˜g(u) := g(−u), whose transform is h_k(z) = h_f(z)h_g(¯z) and whose support lies in [−L, L], so that only prime powers n ≤ X occur; the terms h_k(± ^i₂) coming from the pole of ζ have been rewritten as the density Π_X. The derivation from the standard statement (e.g. [IK04, Theorem 5.12], whose hypotheses—h_k holomorphic in a strip | Im z| ≤¹₂ + ϵ with h_k(z) ≪ (1 + |z|)⁻¹⁻^δ there—are satisfied since h_k is entire and |h_k(z)| ≤ e^L|^(Im)^z|∥f′′∥₁∥g′′∥₁|z|⁻⁴ by (2.1); see also [Wei52, Bom00]) and the check of all normalisations are given in Appendix A. We record the elementary facts

µ is even, smooth, increasing in |τ|, µ ≥ µ(0) > −1,

(2.8)

µ(τ) = ¹ ₂_π + O(τ −²), µ′(τ) ≪|τ|⁻¹ (|τ| ≥ 1);

₂_π log |^τ|

√

X

Λ(n) √

(2.9)

|Π_X(τ)| ≤ 3

|P_X(τ)| ≤ 1

√n ≪ X;

1 + |τ|;

π _n_≤_X

(2.10)

∫ ₂_T

∫ ₂_T

( 1 )

₁ ( (l₋₂)) µ(τ) dτ = Tℓ¹

2π + O = N(T, 2T) + O(l),

µ(τ)² dτ = Tℓ² 1 + O

. T

4π²

T

T

_n_≥₀( 1 n+σ )

((2.8) is Stirling’s formula and Re ^Γ′_Γ (σ + it) = −γ_E + ∑ _n₊₁ −

₍_n₊_σ₎²₊_t²; (2.10) follows ∫ ₂_T

from (2.8), (1.2) and log² ^τ₂_π dτ = T(ℓ²₁ + 1 − 2 log² 2).)

T

2.2. **The test family.** The pair-correlation scale 1/ log T enters through the support of the window, not the argument of h_f in (2.2): we take supp ϕ = [−^L₂, ^L₂] with L = λl, so that only prime powers n ≤ X = e^L = (T/2π)^λ enter (2.7) and ˆϕ resolves at width ∼ 1/L (see (2.17); in the sharp-cutoff case ϕ = **1_[₋_(L/)₂_(,L/)_(2])**, ˆϕ(r) = 2 sin(Lr/2)/r, cf. the remark after Lemma 2.2). This is the packaging of [GG07, Lemma 1] together with the band-limit condition [GG07, Lemma 2(v)] (restating [MO84, Lemma 2]); the support parameter δ there plays the role of our L, up to the 2π in the Fourier convention.

Fix once and for all a nondecreasing function ϱ ∈ C³(R) with ϱ = 0 on (−∞, 0] and ϱ = 1 on [1, ∞), and a ramp width w with

(2.11)

1 ≤ w ≤ L/8.

(The reader loses nothing by taking w = 1; we keep w free because the numerical illustrations of §8 use ramps proportional to L.) Define the taper

(L/2 −|u|

(2.12)

ϕ(u) := ϱ

, u ∈ R.

w

Then ϕ ∈ C³_c (R) is even, 0 ≤ ϕ ≤ 1, supp ϕ = [−^L₂, ^L₂ ], ϕ = 1 on [−^L₂ + w, ^L₂ − w], and (2.13)

∥ϕ_(′′)∥₁ = 2∥ϱ′′∥₁

∥ϕ′∥₁ = 2, ∥ϕ′∥_∞ = ∥ϱ′∥∞,

, ∥(ϕ²)′∥₁ = 2, ∥(ϕ²)′′∥₁ ≤ c^ϱ w, w w

where c_ϱ := 4∥ϱ′∥_∞ + 4∥ϱ′′∥₁ (≥ 4). Put

1 − 2w

(2.14) a := 1 ϕ², b := 1 ϕ⁴,

L ≤ b ≤ a ≤ 1,

L

L

and let

Φ := ˆ

(2.15)

ϕ², g := ϕ² ⋆ϕ², A_ϕ := ϕ ⋆ϕ, (v ⋆v)(y) := v(u)v(u + y) du.

Thus ˆϕ and Φ are real, even, entire; ˆϕ(0) ≤ L, Φ(0) = aL; ˆϕ ² = ˆ A_ϕ and Φ² = ˆg on R; _R Φ² = 2πg(0) = 2πbL; g and A_ϕ are even, and since **1_[₋_(L/)₂₊_(w, L/)₂₋_w_]** ≤ ϕ² ≤ ϕ ≤ **1_[₋_(L/)₂_(,L/)_(2])**, (2.16)

(L − 2w −|y|)₊ ≤ g(y) ≤ A_ϕ(y) ≤ (L −|y|)₊.

Integrating by parts and using (2.13),

2 c_ϱ

(2.17) max |ˆϕ(r)|, |Φ(r)| ≤ ψ(r) := min L,

(r ∈ R),

|r|, wr²

and a direct computation (split at |r| = 2/L and |r| = c_ϱ/2w; note c_ϱL/4w ≥ 1 by (2.11)) gives

(2.18)

∫ _∞

Ψ₀ := ψ(r) dr = 4+2 log c^ϱL

4w ≪ log L, ψ(r)²|r| dr = 8+8 log c^ϱL

4w ≪ log L, ψ² ≤ 8L.

0

R

R

Let h := 2π/L, d := ⌊T/h⌋ = ⌊LT/2π⌋, and

(2.19)

τ_k := T + kh (k ∈ Z), f_k(u) := ϕ(u)e⁻^(iτ)^k^u (0 ≤ k < d), V := span{f₀,..., f_d₋₁}.

Then τ₀,..., τ_d₋₁ ∈ [T, 2T), h_f_k(z) = ˆϕ(z − τ_k), and since ˆϕ is real on R we have ˆϕ(¯z) = ˆϕ(z). We define the d × d matrices

G_(kl) := W(f_k, f_l) = m_ρ ˆϕ(γ_ρ − τ_k) ˆϕ(γ_ρ − τ_l) = ˆϕ(τ − τ_k)ˆϕ(τ − τ_l) ν_X(τ) dτ,

R

ρ

(2.20)

˜G := 1L G,

the two expressions agreeing by Proposition 2.1. The second expression shows that G is real symmetric. (So does the first: conjugation permutes the summands via ρ �→ 1− ¯ρ.) For c ∈ C^d and f_c := ∑_k c_kf_k ∈ V one has h_f_c(z) = ∑_k c_k ˆϕ(z − τ_k) and

(2.21) c∗G c = ¯c_kG_(kl)c_l = m_ρ h_f_c(γ_ρ)h_f_c(γ_ρ) = W(f_c, f_c),

ρ

k,l

i.e. G is the matrix of the Hermitian form W|_V in the coordinates c.

**Lemma 2.2** (Poisson summation for the Gabor system). For all τ, τ ′ ∈ R,

K_∞(τ, τ ′) := ˆϕ(τ − τ_k)ˆϕ(τ ′ − τ_k) = L Φ(τ − τ ′), in particular

```
                                                               ˆϕ(τ − τ_k)² = aL².
k∈Z                                                        k∈Z
```

Proof. Fix τ, τ ′ and let Υ(s) := ˆϕ(τ − s)ˆϕ(τ ′ − s). With ϕ_τ(u) := ϕ(u)e^(iτu) and H := ϕ_τ ∗ ϕ_τ_′ ∈ C_c(R) one checks directly that Υ(s) = ˆH(−s); hence Υ is smooth, Υ(s) = O(|s|⁻⁴) by (2.17), and by Fourier inversion

```
       ∫                                   ∫
ˆΥ(ξ) = ˆH(−s)e^(iξs) ds = 2πH(ξ) = 2π e^(iτ) ′^ξ ϕ(u)ϕ(ξ − u)e^i⁽^τ⁻^τ ′⁾^u du,
```

which is continuous, bounded by 2π(L −|ξ|)₊, and vanishes for |ξ| ≥ L because supp ϕ = [−^L₂, ^L₂ ]. The Poisson summation formula ∑_k_∈_Z Υ(T + kh) = h⁻¹ ∑_m_∈_Z ˆΥ(−2πm/h)e²^(πimT/h) holds for such Υ (both Υ and ˆΥ are O((1 + | · |)⁻²)), and 2πm/h = mL, so only m = 0 contributes: the sum equals h⁻¹ ˆΥ(0) = ^L

₂_π · 2π ϕ(u)ϕ(−u)e^i⁽^τ⁻^τ ′⁾^u du = LΦ(τ − τ ′), ϕ being even.

□

Thus the Gabor system at the critical density h = 2π/L has a translation-invariant frame kernel with no aliasing error, for any window supported in an interval of length L; this replaces the Shannon sampling identity for the sinc system (ϕ = **1_[₋_(L/)₂_(,L/)_(2])**, Φ(x) = sin(Lx/2)/(x/2)).

Remark 2.3 (Why we do not orthonormalise; heuristic, not used). The Gram matrix M_(kl) := ⟨f_k, f_l⟩_L2 = ϕ²e⁻^i⁽^k⁻^l⁾^(hu) du is L times the d × d Toeplitz matrix with symbol ϕ²(Lt/2π), t ∈ [−π, π). This symbol takes all values in [0, 1], so by Szeg˝o’s theorem about (2w/L)d eigenvalues of M/L lie well below 1 and the smallest are extremely small; M is not L(Id+o(1)) in operator norm, and the matrix M⁻¹/²GM⁻¹/² of W|_V in an orthonormal basis is badly conditioned. None of this matters: the positive index of a Hermitian form is independent of coordinates, and the other tools we use (the rank–trace inequality, Weyl’s inequality and Cauchy–Schwarz on eigenvalues) require only a Hermitian matrix. We therefore work throughout with ˜G = G/L in the coefficient coordinates c ∈ C^d with the standard ℓ² structure; M plays no role. Two alternatives leading to the same theorems are described in Remark 7.1.

3. Lemmas from linear algebra

For a Hermitian form Q on a finite-dimensional complex vector space U the positive index n₊(Q) is the maximal dimension of a subspace on which Q is positive definite; by Sylvester’s law of inertia it equals the number of positive eigenvalues of any matrix representing Q, and for a Hermitian matrix R we have n₊(R) = n₊(c �→ c∗Rc).

**Lemma 3.1** (Inertia under pull-back). Let Q be a Hermitian form on C^m and A: U → C^m a linear map from a finite-dimensional complex vector space. Then n₊(Q ◦A) ≤ n₊(Q), where (Q ◦A)(u) := Q(Au).

Proof. If Q◦A is positive definite on a subspace U₀ ⊂ U, then A|_U₀ is injective (a kernel vector u̸ = 0 would give Q(Au) = 0) and Q is positive definite on A(U₀), so dim U₀ = dim A(U₀) ≤ n₊(Q).

□

No injectivity of A, no independence assumption and no inner product on U is needed. We shall also use the subadditivity of the positive index: for Hermitian forms Q₁, Q₂ on the same space, n₊(Q₁ + Q₂) ≤ n₊(Q₁) + n₊(Q₂) (apply the lemma to the pull-back of Q₁ ⊕ Q₂ under the diagonal map u �→ (u, u)).

**Lemma 3.2** (Rank–trace inequality). Let P, Q be Hermitian d × d matrices with P ⪰ 0, rank P ≤ r, and n₊(Q) ≤ b. Then for every c > 0,

∥P + Q∥²_F ≥ c tr P − c²

4 r + 2c tr Q − c²b;

(3.1) in particular (c = 2) r ≥ 2 tr P + 4 tr Q − 4b −∥P + Q∥²_F.

Equality holds if P = ^c₂Π₁, Q = c Π₂ with orthogonal projections Π₁ ⊥ Π₂ of ranks r and b.

Proof. Write Q = Q₊ − Q₋ with Q_± ⪰ 0, Q₊Q₋ = 0, rank Q₊ ≤ b. Then ∥P + Q∥²_F = ∥P∥²_F + ∥Q₊∥²_F + ∥Q₋∥²_F + 2 tr(PQ₊) − 2 tr(PQ₋), and tr(PQ₊) ≥ 0. Let p₁ ≥ p₂ ≥· · · ≥ 0 and n₁ ≥ n₂ ≥· · · ≥ 0 be the eigenvalues of P and Q₋ (so p_i = 0 for i > r). By von Neumann’s trace inequality tr(PQ₋) ≤ ∑_i p_in_i, hence

∥P∥²_F − 2 tr(PQ₋) + ∥Q₋∥²_F ≥ (p_i − n_i)²

i

≥ c(p_i − n_i) − c² + n²_i ≥ c tr P − c²

4 r − 2c tr Q₋, 4 _(i>r)

i≤r

using x² ≥ cx − c²/4 for real x and −cn_i ≥−2cn_i, n²_i ≥ 0 ≥−2cn_i. Finally Q₊ has k ≤ b nonzero eigenvalues q_j > 0 and ∥Q₊∥²_F = ∑ q²_j ≥ ∑(2cq_j − c²) ≥ 2c tr Q₊ − c²b. Adding, and using tr Q = tr Q₊ − tr Q₋, gives (3.1). The equality case is immediate.

□

With c = 2 the elementary inequality used is x² ≥ 2x−1, i.e. (x−1)² ≥ 0; applied to integer multiplicities it is the step ∑ m²_ρ ≥ 2N − N^s in Montgomery’s deduction of simple zeros from ∑ m₂

_ρ ≤ ⁴₃N. Lemma 3.2 transplants this step to eigenvalues, von Neumann’s inequality paying for the interaction between P and the negative part of Q. Applied with the simple zeros alone on the rank side (Proposition 4.4(i)) it yields also the next level m² ≥ 3m − 2. Taking Q = 0 and optimising c recovers rank P ≥ (tr P)²/∥P∥²_F.

**Lemma 3.3** (Thresholded Cauchy–Schwarz count). Let R be a Hermitian d × d matrix and θ ≥ 0 with tr R > θd. Then

```
 ₊(R) ≥ (tr R − θd)²
n^θ                  .
             tr(R²)
```

Proof. Let λ₁,..., λ_d be the eigenvalues and S := ∑_λ_i_(>θ) λ_i. Since ∑_λ_i_≤_θ λ_i ≤ θ #{i: λ_i ≤ θ} ≤ θd (negative eigenvalues only help), S ≥ tr R − θd > 0. By Cauchy–Schwarz, S² ≤ n^θ₊(R) ∑ _i ≤ n^θ₊(R) tr(R²).

□

λ_i>θ λ2

**Lemma 3.4** (Weyl). Let A, E be Hermitian d × d matrices and θ ≥∥E∥. Then n^θ₊(A + E) ≤ n₊(A).

Proof. With eigenvalues in decreasing order, λ_i(A + E) ≤ λ_i(A) + ∥E∥ for every i (Courant–Fischer). Hence λ_i(A + E) > θ ≥∥E∥ forces λ_i(A) > 0, and the number of such i is at most n₊(A).

□

4. The zero side: signature and rank

Fix

(4.1)

D₀ := T ¹/², I′ := (T − D₀, 2T + D₀], and split the sum (2.20) over distinct zeros according to whether the ordinate γ = Re γ_ρ lies in I′:

(4.2)

G = A+E, A_(kl) := m_ρˆϕ(γ_ρ−τ_k)ˆϕ(γ_ρ−τ_l), E := G−A, ˜A := A/L, ˜E := E/L.

ρ: γ∈I′

Since ρ and 1 − ¯ρ have the same ordinate, both index sets are invariant under ρ �→ 1 − ¯ρ, so A and E are real symmetric (same argument as for G).

4.1. **Block structure.** Let Z(I′) be the set of distinct zeros with γ ∈ I′. Classify its points as follows:

S₁: β = ¹₂ and m_ρ = 1 (simple zeros on the line); s₁ := #S₁;

S₂: β = ¹₂ and m_ρ ≥ 2; s₂ := #S₂;

P: unordered pairs {ρ, 1 − ¯ρ} with β̸ = ¹₂ (both members lie in Z(I′), they are distinct points, and m₁₋_¯_ρ = m_ρ); p := #P.

Thus #Z(I′) = s₁ + s₂ + 2p and, counting with multiplicity,

| (4.3) | N(I′) := N(T − D₀, 2T + D₀) = | ∑ 1 + | ∑ ∑ m_ρ + | 2m_ρ ≥ s₁ + 2s₂ + 2p. |
| --- | --- | --- | --- | --- |
|  |  | ρ∈S₁ | ρ∈S₂ {ρ,1−¯ρ}∈P |  |
|  | Write N_(on)(I′) := ∑_ρ_(∈S)₁_(∪S)₂ m_ρ, so that also N(I′) ≥ N_(on)(I′) + 2p. Besides ˜G = G/L we use |  |  |  |
|  | the normalisation |  |  |  |
|  | G | A | E |  |
| (4.4) | ˆG := aL2 , | ˆA := aL2 , | ˆE := aL2 , |  |

in which, by Lemma 2.2, an isolated on-line zero seen through the full grid k ∈ Z would contribute the eigenvalue exactly m_ρ.

**Proposition 4.1.** (i) n₊( ˜A) ≤ s₁+s₂+p and rank( ˜A) ≤ s₁+s₂+2p = #Z(I′). (ii) ˆA = P +Q with P, Q real symmetric, P ⪰ 0, rank P ≤ s₁ + s₂, tr P ≤ N_(on)(I′), and n₊(Q) ≤ p.

Proof. For z ∈ C let ℓ_z: C^d → C, ℓ_z(c) := ∑_k c_k ˆϕ(z − τ_k) = h_f_c(z). Exactly as in (2.21),

```
         ∑
c∗A c =       m_ρ ℓ_γ_ρ(c) ℓ_γ_ρ(c) (c ∈ C^d).
        ρ∈Z(I′)
```

For ρ ∈S₁ ∪S₂ we have γ_ρ ∈ R and the summand is m_ρ|ℓ_γ_ρ(c)|². For a pair {ρ, ρ∗} ∈P, ρ∗ = 1 − ¯ρ, we have γ_ρ∗ = γ_ρ, m_ρ∗ = m_ρ, and the two summands together equal

```
   (                           )          (            )
m_ρ ℓ_γ_ρ(c)ℓ_¯_γ_ρ(c) + ℓ_¯_γ_ρ(c)ℓ_γ_ρ(c) = 2m_ρ Re ℓ_γ_ρ(c)ℓ_¯_γ_ρ(c) .
```

Hence c∗Ac = Q(Ac), where A: C^d → C^s¹⁺^s²⁺²^p is the evaluation map c �→ (ℓ_γ_ρ(c))_ρ_(∈Z)₍_I′₎ and Q is the orthogonal direct sum of the 1 × 1 forms m_ρ|x|² (ρ ∈S₁ ∪S₂) and of the 2 × 2

( ₀ )

forms (x, y) �→ 2m_ρ Re(x¯y), of matrix ^m_ρ and signature (1, 1) (one for each pair in P).

m_ρ 0

So n₊(Q) = s₁ + s₂ + p, and Lemma 3.1 gives the first claim of (i); the second holds because A is a sum of #Z(I′) matrices of rank one. Dividing by L > 0 changes nothing.

For (ii) let P := (aL²)⁻¹ ∑

_ρ_(∈S)₁_(∪S)₂ _m_ρ_u_ρ_u_T_ρ with u_ρ := (ˆϕ(γ_ρ − τ_k))_(k\<d) ∈ R^d (real, as γ_ρ ∈ R), and Q := ˆA − P, the sum of the pair contributions. P is real symmetric, positive semidefinite, of rank ≤ s₁ + s₂, and by Lemma 2.2 tr P = (aL²)⁻¹ ∑ m_ρ ₀_≤_(k\<d) ˆϕ(γ_ρ − τ_k)² ≤ (aL²)⁻¹ ∑ m_ρ _k_∈_Z ˆϕ(γ_ρ − τ_k)² = N_(on)(I′). The form c �→ c∗Qc is the pull-back under A of the direct sum of the p hyperbolic blocks of Q alone, so n₊(Q) ≤ p by Lemma 3.1; Q = ˆA − P is real symmetric.

□

The argument is indifferent to coincidences or near-dependences among the functionals ℓ_z (an on-line zero and an off-line pair at the same height; a pair very close to the line, for which ℓ_γ and ℓ_¯_γ nearly coincide): Lemma 3.1 needs no independence. It is also indifferent to the depth |β − ¹₂| of the zeros in Z(I′): A is a finite sum and is used exactly. In the zero-side expansion of ∥ ˆA∥²_F the self-pair term for a pair of depth |β − ¹₂| is ≍ X|²^β⁻¹| (Remark 5.10), so no termwise bound on that expansion is available unconditionally; this is why the proof reads ∥ ˆG∥²_F from the prime side (§5) and uses only rank and positive index here.

4.2. **The tail.**

**Proposition 4.2.** Let A₀ ≥ 1 be an absolute constant such that N(t+1)−N(t) ≤ A₀ log(t+3) for all t ≥ 0. Then for T ≥ T₀,

```
                   ₁ X₁_/₂ log(4T)
∥ ˜E∥≤ θ₀ := 4A₀ C²             , C₁ := ∥ϕ′′∥₁ = 2∥ϱ′′∥¹ ,
                           D²₀                       w
```

so that θ₀ ≤ 32A₀∥ϱ′′∥²₁ l T λ/²⁻¹ ≪ l T λ/²⁻¹. Moreover the trace norm satisfies ∥ ˆE∥₁ ≤ θ₀/(aL) ≤ 2θ₀/L.

Proof. The existence of A₀ is classical [Tit86, Theorem 9.2]. For a distinct zero ρ = β +iγ with γ /∈ I′ put y := β − ¹₂ ∈ (−¹₂, ¹₂) and u_ρ := (ˆϕ(γ_ρ − τ_k))₀_≤_(k\<d) ∈ C^d. Since E = ∑_(γ /)_∈_I_′ m_ρu_ρu^T_ρ and ∥uu^T∥ = ∥u∥²₂,

(4.5)

∥E∥≤ m_ρ∥u_ρ∥²₂.

γ /∈I′

Now ˆϕ(γ_ρ − τ_k) = ˆϕ (γ − τ_k) − iy, and by (2.1) (with f = ϕ, Λ_f = L/2, |y| < ¹₂) |ˆϕ(r − iy)| ≤ e^(L/)⁴∥ϕ′′∥₁|r − iy|⁻² ≤ X¹/⁴C₁r⁻² for real r̸ = 0. Let D := dist(γ, I) ≥ D₀. The points τ_k, 0 ≤ k < d, lie in I with spacing h = 2π/L, so

```
         ₁X₁_/₂ ∑                1 X1/2(              )
                                                            ₁X1/2 L D−3
∥u_ρ∥²₂ ≤ C²        |γ − τ_k|⁻⁴ ≤ C²    D⁻⁴ + L 2π · D⁻³ ≤ C²
                                                    3
               0≤k<d
```

(as D ≥ 1, L ≥ 2). It remains to bound ∑_(γ /)_∈_I_′ m_ρD⁻³ (zeros counted with multiplicity). Zeros with γ > 2T + D₀: grouping them into γ ∈ (2T + D₀ + j, 2T + D₀ + j + 1], j ≥ 0, this part is at most ∑

_j_≥₀ A₀ log(2T +D₀ +j +4)(D₀ +j)⁻³ ≤ ³₂A₀ log(4T)D⁻² for T large (split at j = T and use D₀ ≥ 2). Zeros with 0 < γ < T − D₀ contribute likewise at most ³₂A₀ log(4T)D⁻²

0

₀, and zeros with γ ≤ 0 have D ≥ T and contribute at most ∑_j_≥₀ A₀ log(j + 4)(T + j)⁻³ ≪ T ⁻² log T. Altogether ∑_(γ /)_∈_I_′ m_ρD⁻³ ≤ 4A₀ log(4T)D⁻² for T ≥ T₀, and (4.5) gives ∥E∥≤

0

4A₀C²₁X¹/²L log(4T)D⁻² = Lθ₀. Finally C₁ ≤ 2∥ϱ′′∥₁ as w ≥ 1, X¹/² ≤ T ^(λ/)², log(4T) ≤ 2l and D²₀ = T. The trace-norm bound follows from the same chain, since ∥uu^T∥₁ = ∥u∥²₂ as well, and a ≥ ¹₂.

0

□

Remark 4.3. Only ϕ′′ ∈ L¹ was used (r⁻² decay of ˆϕ off the real axis). For the sharp cut-off ϕ = **1_[₋_(L/)₂_(,L/)_(2])** one has only |ˆϕ(r − iy)| ≍ X|^y|/²/|r| for generic r, and the right-hand side of (4.5) is then ≫ X¹/² l log(T/D₀), which is not o(l) for any D₀ = T ¹⁻^ε: some tapering is necessary. Conversely any D₀ with T ^(λ/)⁴⁺^ε ≤ D₀ ≤ T ¹⁻^ε would do below.

4.3. **The counting inequalities.**

**Proposition 4.4.** (i) 3s₁ + 4s₂ + 4p ≥ 4 tr ˆA −∥ ˆA∥²_F. Consequently, by (4.3), (ii) s₁ ≥ 4 tr ˆA−2N(I′)−∥ ˆA∥²_F (and a fortiori the same for s₁ +s₂), and (iii) s₁ +s₂ +p ≥¹₂ 4 tr ˆA−

F )

N(I′) −∥ ˆA∥² (and a fortiori the same for #Z(I′) = s₁ + s₂ + 2p); hence

N∗₀ (T, 2T) ≥ 4 tr ˆG −∥ ˆG∥²_F − 2N(T, 2T) − O θ₀L⁻¹(1 + ∥ ˆG∥_F) + D₀ l,

(4.6)

N^s₀(T, 2T) ≥ 4 tr ˆG −∥ ˆG∥²_F − 2N(T, 2T) − O θ₀L⁻¹(1 + ∥ ˆG∥_F) + D₀ l,

1(

N_d(T, 2T) ≥ 4 tr ˆG −∥ ˆG∥²_F − N(T, 2T) − O θ₀L⁻¹(1 + ∥ ˆG∥_F) + D₀ l.

2

Proof. Regroup the decomposition of Proposition 4.1(ii) (notation u_ρ, A as in its proof) as ˆA = P₁ + Q′, where P₁ := (aL²)⁻¹ ∑_ρ_(∈S)₁ u_ρu^T_ρ collects the simple on-line zeros only and Q′ := ˆA − P₁ the multiple on-line zeros together with the pairs. Then P₁ is real symmetric, P₁ ⪰ 0, rank P₁ ≤ s₁, and tr P₁ = (aL²)⁻¹ ∑

_ρ_(∈S)₁ ₀_≤_(k\<d) ˆϕ(γ_ρ−τ_k)² ≤ s₁ by Lemma 2.2 (each m_ρ = 1); and c �→ c∗Q′c is the pull-back under A of the direct sum of the s₂ positive forms m_ρ|x|² (ρ ∈S₂) and the p hyperbolic blocks, so n₊(Q′) ≤ s₂ + p by Lemma 3.1. Lemma 3.2 with c = 2, r = s₁, b = s₂ + p and tr Q′ = tr ˆA − tr P₁ gives

∥ ˆA∥²_F ≥ 2 tr P₁ − s₁ + 4(tr ˆA − tr P₁) − 4(s₂ + p) ≥ 4 tr ˆA − 3s₁ − 4s₂ − 4p,

which is (i). For (ii), 4s₂ +4p = 2(s₁ +2s₂ +2p)−2s₁ ≤ 2N(I′)−2s₁; for (iii), 3s₁ +4s₂ +4p = 2(s₁ + s₂ + p) + (s₁ + 2s₂ + 2p) ≤ 2(s₁ + s₂ + p) + N(I′). For (4.6): ˆA = ˆG − ˆE with | tr ˆE| ≤ ∥ ˆE∥₁ and ∥ ˆA∥_F ≤∥ ˆG∥_F + ∥ ˆE∥_F ≤∥ ˆG∥_F + ∥ ˆE∥₁, so Proposition 4.2 gives 4 tr ˆA −∥ ˆA∥²_F ≥ 4 tr ˆG −∥ ˆG∥²_F − O(θ₀L⁻¹(1 + ∥ ˆG∥_F )) (as θ₀/L ≤ 1); finally s₁ + s₂ ≤ N∗₀ (T, 2T) + N(I′ \ I), s₁ ≤ N^s₀(T, 2T)+N(I′ \I), #Z(I′) ≤ N_d(T, 2T)+N(I′ \I), and N(I′) = N(T, 2T)+N(I′ \I) with N(I′ \ I) ≪ D₀l.

□

In (i) each simple on-line zero is charged 3 = 2² − (2 − 1)² and every other distinct on-line point or off-line pair 4 = 2²: this is the eigenvalue form of the integrality step m² ≥ 3m − 2, i.e. (m − 1)(m − 2) ≥ 0, obtained from Lemma 3.2 by placing the simple zeros on the rank side (where x² ≥ 2x − 1 is sharp at x = 1) and the multiple ones on the index side (where the flat charge 4 is sharp at x = 2). The underlying matrix inequality is an equality for P₁ + Q′ = diag(1,..., 1, 2,..., 2) (s₁ ones, s₂ + p twos). Note that Lemma 3.2 is not scale-invariant: it must be applied in the units (4.4), in which tr P₁ ≤ s₁; and that nothing is assumed about the traces of the individual pair blocks in Q′ (which, after truncation to 0 ≤ k < d, may be far from 2m_ρ for deep pairs near the ends of I): only tr Q′ = tr ˆA−tr P₁ and n₊(Q′) ≤ s₂+p enter.

**Proposition 4.5.** For every θ ≥ θ₀,

(4.7) s₁ ≥ 2 n^θ₊( ˜G) − N(I′) and #Z(I′) ≥ n^θ₊( ˜G).

Consequently, with N(I′ \ I) := N(T − D₀, T) + N(2T, 2T + D₀) ≪ D₀ l,

(4.8) N^s₀(T, 2T) ≥ 2 n^θ₊( ˜G) − N(T, 2T) − 2N(I′ \ I), N_d(T, 2T) ≥ n^θ₊( ˜G) − N(I′ \ I).

Proof. By Lemma 3.4 (with ˜G = ˜A + ˜E, ∥ ˜E∥≤ θ₀ ≤ θ) and Proposition 4.1, n^θ₊( ˜G) ≤ n₊( ˜A) ≤ s₁ + s₂ + p. By (4.3), s₂ + p ≤ ¹₂(N(I′) − s₁). Hence n^θ₊( ˜G) ≤ ¹₂(s₁ + N(I′)), which is the first inequality; the second is n^θ₊( ˜G) ≤ n₊( ˜A) ≤ rank ˜A ≤ #Z(I′). For (4.8) note s₁ ≤ N^s₀(T, 2T) + N(I′ \ I), N(I′) = N(T, 2T) + N(I′ \ I), #Z(I′) ≤ N_d(T, 2T) + N(I′ \ I), and N(I′ \ I) ≪ D₀ l by N(t + 1) − N(t) ≤ A₀ log(t + 3).

□

Inequalities (4.7) hold for every locally finite multiset of points in the strip 0 < β < 1 that is invariant under ρ �→ 1 − ¯ρ and satisfies N(t + 1) − N(t) ≪ log(t + 3); they contain no

√

arithmetic. With the trace asymptotics of §5 they lead, for λ ≥ 3 − 6, to weaker constants than Proposition 4.4(ii),(iii); Proposition 4.5 carries the F(λ) branch of Theorem C for smaller λ and the n₊-statements of §§7.5 and 8. All the arithmetic is in the trace asymptotics, to which we now turn.

5. The prime side: magnitude

In this section the zeros play no role: tr ˜G and tr ˜G² = ∑_(k,l) ˜G2_(kl) are computed from the second expression in (2.20). The computation is Montgomery’s [Mon73] (in the form given to it in [BGSTB24, GS26]), transcribed to the kernel Φ² = ˆg of Lemma 2.2; we give it in full because we need the error terms for our specific finite family, including the effect of the taper and of truncating the Gabor system to 0 ≤ k < d.

5.1. **Arithmetic and analytic inputs.**

**Lemma 5.1.** For x ≥ 2,

(5.1)

√x

∑ Λ(n)

∑ Λ(n)

Λ(n) ≪ x, _n_≤_x √n ≤ 3√x (x ≥ x₀),

Λ(n)² ≪ x log x, _n_≤_x √n log n ≪ log x, _n_≤_x

n≤x

(5.2)

∑ Λ(n)² = (log x)²

∑ Λ(n)²

\+ O(log x),

(log x − log n) = (log x)³ + O (log x)²). _n_≤_x n

2 _n_≤_x n

6

Proof. The bounds (5.1) follow from ∑_n_≤_x Λ(n) ∼ x by partial summation. For (5.2), _n_≤_x Λ(n)²/n = ∑_n_≤_x Λ(n) log n/n + O(1) (the two differ only at proper prime pow-

ers), and partial summation from Mertens’ formula ∑_n_≤_x Λ(n)/n = log x + O(1) gives

∫ _x(∑

_n_≤_x Λ(n) log n/n = ¹₂ log² x + O(log x). The second formula is₁ _n_≤_t Λ(n)²/n dt/t. See [MV07, §2.2].

□

**Lemma 5.2** (Montgomery–Vaughan). Let λ₁,..., λ_R be distinct real numbers, δ_r := min_s_̸₌_r |λ_r − λ_s|, and x_r, z_r ∈ C. Then

```
                   (∑ )₁_/₂(∑ )₁_/₂
|||∑ x_rz_s ||| ≤ 3π |x_r|²          |z_r|²
                                             .
 _r_̸₌_s λ_r − λ_s 2 _r δ_r       _r δ_r
```

Proof. For z = x this is the weighted (“generalised”) Hilbert inequality of Montgomery and Vaughan [MV74, Theorem 2]; see also [Mon94, Chapter 7]. Any absolute constant in place of ³^π₂ would suffice below. In general, let H be the Hermitian matrix with entries i/(λ_r − λ_s) off the diagonal and 0 on it, and ∆:= diag(δ_r¹/²). The case z = x says |y∗(∆H∆)y| ≤ ³^π₂ ∥y∥²₂ for all y, i.e. ∥∆H∆∥≤ ³^π₂ since ∆H∆is Hermitian; hence |x∗Hz| = |(∆⁻¹x)∗(∆H∆)(∆⁻¹z)| ≤ ³^π₂ ∥∆⁻¹x∥₂∥∆⁻¹z∥₂.

□

We apply this with {λ_r} = {log n: n ≤ X a prime power}; consecutive prime powers n < n′ satisfy log(n′/n) ≥ log ⁿ⁺¹ ¹ _n ≥ ₂_n, so

∑ n

a² ∑

(5.3)

δ⁻¹ ≤ 2n,

≤ 2 Λ(n)² ≪ XL.

n

_n_≤_X δ_n _n_≤_X

We shall use the following pointwise bound for ν_X. By (2.8), (2.9) and (5.1), for T ≥ T₀, (5.4)

√

|ν_X(τ)| ≤ B + log⁺ |^τ| (τ ∈ R), |ν_X(τ)| ≤ B (|τ| ≤ 4T), B := l + 4 X, B² ≪ l² + X.

4T

5.2. **The trace.**

√

**Proposition 5.3.** tr ˜G = aL N(T, 2T) + O(L X). In particular tr ˜G = L N(T, 2T) 1 + O(w/L + T ^(λ/)²⁻¹) and tr ˜G/d = ℓ₁(1 + o(1)).

Proof. We have L tr ˜G = ∑_(k\<d) G_(kk) and G_(kk) = ∫ˆϕ(τ − τ_k)²ν_X(τ) dτ =: G^µ_(kk) + G^Π_(kk) + G^P_(kk) according to (2.6).

µ-part. ∫ˆϕ(r)² dr = 2π ϕ² = 2πaL. For |r| ≤ τ_k/2, |µ(τ_k + r) − µ(τ_k)| ≪|r|/T by (2.8), and ∫ˆϕ(r)²|r| dr ≪ log L by (2.17)–(2.18); for |r| > τ_k/2 ≥ T/2, ˆϕ(r)² ≤ c²_ϱ/(w²r⁴) and |µ(τ_k + r) − µ(τ_k)| ≪ l + log(2 + |r|). Hence G^µ_(kk) = 2πaLµ(τ_k) + O(log L/T) and

```
                                       ∫ ₂_T
∑             ∑
   G^µ_(kk) = 2πaL µ(τ_k) + O(L log L) = aL² µ + O(Ll) = aL²N(T, 2T) + O(L²l),
                                        T
k<d           k<d
```

where we used that µ is positive and increasing on [T − h, 2T], so that the Riemann sum

∫ ₂_T

satisfies h ∑^d⁻¹

_k₌₀ µ(τ_k) = µ+O(h µ(2T)) (recall T < T +dh ≤ 2T < T +(d+1)h), together with (2.10).

T

P-part. Since ˆϕ ² = ˆ

A_ϕ with A_ϕ even, ∫ˆϕ(τ − τ_k)² cos(τy) dτ = 2πA_ϕ(y) cos(τ_ky), so

```
∑          ∑            ( d−1 eiTy_n ∑ _e_(ikhy)_n )
   G^P_(kk) = −2 a_nA_ϕ(y_n) Re      .
k<d        n≤X               k=0
```

For y ∈ [log 2, L) we have hy/2 = πy/L ∈ (0, π) and | ∑_(k\<d) e^(ikhy)| ≤| sin(πy/L)|⁻¹ ≤ L/(2 min(y, L − y)), while 0 ≤ A_ϕ(y) ≤ min(L, L − y) by (2.16) (and A_ϕ(L) = 0). Hence A_ϕ(y_n)| ∑_k e^(ikhy)ⁿ| ≤ L²/(2 log 2) for every n, and | ∑_k G^P_(kk)| ≤ (L²/ log 2) ∑_n_≤_X a_n ≪ L²√X.

√

Π-part. By (2.9), |Π_X(τ)| ≤ 6 X/T for |τ − τ_k| ≤ T/2, and ˆϕ(τ − τ_k)²|Π_X(τ)| ≤ √

√

√

3 Xc²_ϱ/(w²|τ − τ_k|⁴) otherwise; so |G^Π_(kk)| ≤ 6 X 2πaL/T + O( XT ⁻³) and ∑_(k\<d) |G^Π_(kk)| ≪ L₂√

X.

√

Adding, L tr ˜G = aL²N(T, 2T) + O(L²√X + L²l), and l ≤ X for T ≥ T₀(λ). The last two claims follow from 1 − 2w/L ≤ a ≤ 1, LN ≫ LTl, d = LT/2π + O(1) and (1.2).

□

5.3. **Reduction of** tr ˜G² **to a double integral over** I × I. Put

(5.5) K(τ, τ ′) :=

ˆϕ(τ −τ_k)ˆϕ(τ ′−τ_k), K_(out) := K_∞−K =

ˆϕ(τ −τ_k)ˆϕ(τ ′−τ_k),

0≤k\<d k∈Z\[0,d)

so that K_∞ = LΦ(τ − τ ′) by Lemma 2.2. From (2.20),

(5.6)

L² tr ˜G² = G²_(kl) = _R²

K(τ, τ ′)² ν_X(τ)ν_X(τ ′) dτ dτ ′,

k,l\<d

the interchange being justified by absolute convergence (|K(τ, τ ′)| ≤ ∑_k ψ(τ − τ_k)ψ(τ ′ − τ_k), ψ(r) ≪ r⁻², and (5.4)). By Cauchy–Schwarz and Lemma 2.2, (5.7)

)₁_/₂(∑

)₁_/₂

|K(τ, τ ′)| ≤ ˆϕ(τ − τ_k)²

ˆϕ(τ ′ − τ_k)² = aL², |K_∞(τ, τ ′)| ≤ L ϕ² = aL²,

k∈Z k∈Z

|K_(out)(τ, τ ′)| ≤

ψ(τ − τ_k)ψ(τ ′ − τ_k).

k/∈[0,d)

**Lemma 5.4** (End effects). For T ≥ T₀,

```
                                            ∫∫
               (               )
tr ˜G² = M + O L l log l (l² + X) , M := _I_×_I   Φ(τ − τ ′)² ν_X(τ)ν_X(τ ′) dτ dτ ′.
                                   ∫∫
```

Proof. Write the right-hand side of (5.6) as

```
                                      _I_×_I _K₂_∞νν′+E₁+E₂ with ν := ν_X(τ), ν′ := ν_X(τ ′),
∫∫                             ∫∫                  ∫∫
```

E₁ := _I_×_I(K² − K²_∞)νν′ and E₂ := ₍_I_×_I₎_c K²νν′; note

_I_×_I _K₂_∞νν′ = L²M.

Bound for E₁. By (5.7), |K² − K²_∞| = |K_(out)| |K + K_∞| ≤ 2aL²|K_(out)|, and |ν|, |ν′| ≤ B on I by (5.4). Hence

```
                   (∫              )₂
|E₁| ≤ 2L²B² ∑ ψ(τ − τ_k) dτ .
                     I
             k/∈[0,d)
```

For k = −j (j ≥ 1) we have dist(τ_k, I) = jh; for k = d + 1 + j (j ≥ 0) we have τ_k ≥ 2T + jh

∫ _∞

because T + (d + 1)h > 2T. Since _∆ ψ ≤ min(Ψ₀, c_ϱ/(w∆)) ≤ min(Ψ₀, c_ϱ/∆) for ∆ > 0, we get

```
     (∫              )₂                             )₂
 ∑                                   ∑ (                    ₀ + 6c_ϱΨ₀
         ψ(τ − τ_k) dτ ≤ 2(2Ψ₀)² + 2 min Ψ₀, c^ϱ ≤ 10Ψ²                ≪ L log L,
        I                                        jh               h
k/∈[0,d)                             j≥1
                                                              ∫
```

where the term 2(2Ψ₀)² accounts for k = d, d+1 (for which we only use _R ψ = 2Ψ₀), the points τ_d₊₁₊_j, j ≥ 1, being at distance ≥ jh to the right of I; the j-sum was split at j = c_ϱ/(hΨ₀), and (2.18) was used. Thus |E₁| ≪ L³B² log L.

Bound for E₂. By symmetry |E₂| ≤ 2

_(τ /)_∈_I _τ _′_∈_R K²|νν′|. Using K² ≤ aL²|K| ≤ L2 ∑

_(k\<d) ψ(τ − τ_k)ψ(τ ′ − τ_k),

|E₂| ≤ 2L² ∑ _(τ /)_∈_I

ψ(τ − τ_k)|ν_X(τ)| dτ

ψ(τ ′ − τ_k)|ν_X(τ ′)| dτ ′.

R

k\<d

In the second factor, the range |τ ′ − τ_k| ≤ 2T has |τ ′| ≤ 4T and contributes at most 2Ψ₀B; on |τ ′ − τ_k| =: r > 2T we have |τ ′| ≤ 2r, |ν_X(τ ′)| ≤ B + log(r/T) and ψ(r) ≤ c_ϱr⁻², contributing ≪ B/T. So the second factor is ≤ 3Ψ₀B uniformly in k. The sum over k of the first factor equals _(τ /)_∈_I |ν_X(τ)|σ(τ) dτ with σ(τ) := ∑_(k\<d) ψ(τ − τ_k). For τ /∈ I let ∆:= dist(τ, I); the numbers |τ − τ_k|, 0 ≤ k < d, are ≥ ∆, ≥ ∆+ h, ≥ ∆+ 2h,... in increasing order, and ψ is decreasing, so

∫ _∞

σ(τ) ≤ ψ(∆+jh) ≤ ψ(∆)+ 1 ψ ≤ ψ(∆)+ L

Ψ₀, c^ϱ, σ(τ) ≤ d ψ(∆) ≤ dc^ϱ

∆2. h _∆

2π min ∆

j≥0

2π ( c_ϱ )] On ∆ ≤ 2T (where |τ| ≤ 4T, |ν_X| ≤ B) this gives |ν_X|σ ≤ 2B Ψ₀ + ^L c_ϱ + c_ϱ log ²^T^Ψ⁰ ≤ 2B(Ψ₀ + c_ϱL log T); on ∆ > 2T (where |τ| ≤ 2∆, |ν_X(τ)| ≤ B + log(∆/T)) it gives ≤ ∫ _∞

2 ₂_T dc_ϱ(B+log(∆/T))∆⁻² d∆ ≪ c_ϱLB. Hence _(τ /)_∈_I |ν_X|σ ≪ BLl and |E₂| ≪ L²·Ψ₀B·BLl ≪ L³B²l log L.

Together, L² tr ˜G² = L²M+O(L³B²l log L); divide by L² and use B² ≪ l²+X, log L ≤ log l (as λ ≤ 1).

□

### 5.4. Evaluation of M. For functions u₁, u₂ on I write

```
              ∫∫
M[u₁, u₂] :=        Φ(τ − τ ′)²u₁(τ)u₂(τ ′) dτ dτ ′,
                 I×I
```

a symmetric bilinear form (Φ² is even), so that (5.8) M = M[µ, µ] + M[P_X, P_X] + 2M[µ, P_X] + 2M[µ, Π_X] + 2M[P_X, Π_X] + M[Π_X, Π_X].

Recall _R Φ² = 2πbL, _R Φ(x)²|x| dx ≪ log L (by (2.17), (2.18)) and, by Fourier inversion of Φ² = ˆg (g even, continuous, compactly supported),

(5.9)

Φ(x)²e^(ixy) dx = 2πg(y) (y ∈ R).

R

∫ ₂_T

1 (

**Proposition 5.5.** M[µ, µ] = 2πbL µ² + O(l² log L) = bLTℓ² 1 + O(l⁻²) + O(l² log L).

T

2π

Proof. For τ, τ ′ ∈ I, µ(τ) = µ(τ ′) + O(|τ − τ ′|/T) by (2.8), and 0 < µ ≤ l on I. Hence

```
           ∫       (∫             )        ( l ∫ ∫                )
M[µ, µ] = µ(τ ′)²         Φ(x)² dx dτ ′ + O         Φ(x)²|x| dx dτ ′ .
            I        I−τ ′                   T _I _R
                               ∫                 ∫             ∫
```

The error is O(l log L). In the main term, _I₋_τ _′ Φ² = 2πbL − _(x\<T)₋_τ ′_Φ₂₋ _(x>)₂_T₋_τ _′ Φ², and _I µ(τ ′)² ∫_(x\<T)₋_τ _′ Φ(x)² dx dτ ′ ≤ l² ∫_(x<)₀ Φ(x)² min(|x|, T) dx ≪ l² log L, similarly for the other piece. The second form follows from (2.10).

□ (w ))

∑ Λ(n)²

**Proposition 5.6.** M[P_X, P_X] = T g(log n) + O(L²X) = TL³ 1 + O

\+ π _n_≤_X n

6π

L

O(L²X).

2π ∑

1

Proof. Write P_X(τ) = − ¹ _n a_n(n^(iτ)+n⁻^(iτ)). Then P_X(τ)P_X(τ ′) = ₂_π₂ Re ∑_(n,m) a_na_m n^(iτ)m⁻^(iτ) ′+ n^(iτ)m^(iτ) ′]. Substituting τ = τ ′ + x and noting that for fixed x the variable τ′ ranges over I ∩ (I − x), which is empty for |x| ≥ T and equals [T + x⁻, 2T − x⁺] for |x| < T (x± := max(±x, 0)), we obtain

(5.10)

∫ _T

[∫ ₂_T₋_x+( n )_(iτ)_′

1 ∑

M[P_X, P_X] = a_na_m Φ(x)²n^(ix) dτ ′ + ∫ ²^T⁻^x⁺(nm)^(iτ) ′ dτ ′ dx

2π² Re _(n,m)

_T₊_x⁻ m

−T

T+x⁻

=: D + O₁ + O₂,

where D collects the terms n = m of the first inner integral, O₁ the terms n̸ = m of the first inner integral, and O₂ all terms of the second.

D. For n = m the first inner integral is T −|x|, so by (5.9) and ∑_n a²_n ≪ L² (Lemma 5.1), 1 ∑ (

= T

D = a² T · 2πg(y_n) + O Φ(x)²(|x| + T**1_|_x_|_(>T)**) dx a²_ng(y_n) + O(L² log L), 2π² ⁿ

π _n

n

using _|_x_|_(>T) Φ² ≤ Φ²|x|/T.

(∑ )₂ · O₂. Here | ∫ ²^T⁻^x⁺

_T₊_x₋ (nm)^(iτ) ′ dτ ′| ≤ 2/ log(nm) ≤ 2/ log 4 for all n, m, so |O₂| ≤₂_π₂¹ _n a_n

2πbL · ² _(log 4) ≪ XL by (5.1).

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

This is a combination of four sums of the shape ∑_n_̸₌_m x_nz_m/(y_n − y_m) with {|x_n|, |z_n|} = {a_n, a_n|α± _n |}; for instance the first is ∑_n_̸₌_m(a_nn²^(iT) )(a_mm²^(iT) α⁺

_m)/(y_n − y_m). By Lemma 5.2 and (5.3) each of the four is at most ³^π₂ · πL · ∑_n a²_n/δ_n ≪ L²X. Hence |O₁| ≪ L²X.

Finally, by (2.16) and (5.2) (note a²_n = Λ(n)²/n), (L − 2w)³

\+ O(L²) = a²_n(L − 2w − y_n) ≤ a²_ng(y_n) ≤ a²_n(L − y_n) = L³

6 + O(L²), 6

n≤X n≤X

n≤Xe⁻²^w

and (L − 2w)³ = L³ − 6wL² + O(w²L) with 1 ≤ w ≤ L/8, which gives the second form. □

√

√

**Proposition 5.7.** M[µ, P_X] ≪ l X, M[µ, Π_X] ≪ lL X, M[P_X, Π_X] ≪ LX and M[Π_X, Π_X] ≪ LX/T.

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

by (5.1). Next, on I we have |Π_X| ≤ 3 X/T, 0 < µ ≤ l, |P_X| ≤ X (by (2.9), (5.1), T ≥ T₀), and sup_τ _I Φ(τ − τ ′)² dτ ′ ≤ 2πbL; the remaining three bounds follow by inserting these sup bounds into the definition of M[·, ·] (an integral over a region of τ′-length T).

□

5.5. **Summary.**

**Theorem 5.8.** Let 0 < λ ≤ 1, L = λl, X = e^L, 1 ≤ w ≤ L/8, and let ˜G be the matrix (2.20). Put

L+(l² + X) log l w

E_T := w

+T ^(λ/)²⁻¹, so E_T ≪_λ L+T λ⁻¹ log l (λ < 1), E_T ≪ w L+log l (λ = 1). T l l

Then for T ≥ T₀(λ), with implied constants depending only on ϱ,

√

(5.11) tr ˜G = aL N(T, 2T) + O(L X) = L N(T, 2T) 1 + O(E_T),

∫ ₂_T

∑ Λ(n)²

tr ˜G² = 2πbL µ² + T g(log n) + O Ll log l (l² + X)

π _n_≤_X n

T

= TL ₁ + L²

(5.12)

ℓ²

1 + O(E_T),

2π

3

(tr ˜G)²

1 − 2 log 2 − 1 (5.13)

= F(λ₁) N(T, 2T) 1 + O(E_T), λ₁ = L = λ

.

ℓ₁

ℓ₁

tr ˜G²

In particular tr ˜G ∼ λlN, tr ˜G² ∼ λl²N(1+λ²/3) and (tr ˜G)²/ tr ˜G² ∼ F(λ)N, N = N(T, 2T).

Proof. (5.11) is Proposition 5.3. For (5.12) combine Lemma 5.4, (5.8) and Propositions 5.5–5.7:

√ √

the error terms l² log L, L²X, l X, lL X ≤ L(l² +X), LX, LX/T are all O(Ll log l (l² +X)). For the second form use Propositions 5.5 and 5.6, 1 − 2w/L ≤ b ≤ 1, l⁻² ≤ w/L, and Ll log l(l² + X) TLℓ² ≪ (l² + X) log l/(Tl). For (5.13): by (1.2), N = Tℓ₁/2π + O(l), so

1

```
    L²N²                ℓ² (            )
                         ¹ 1 + O(l/T)
TL
₂_π (ℓ²₁ + L²/3) = LT 2π · ℓ²₁ + L²/3
                                   λ₁        (          )          (          )
                              =      ₁/3 · Tℓ¹ 1 + O(l/T) = F(λ₁)N 1 + O(l/T) ,
                                1 + λ² 2π
```

and the factors (1 + O(E_T ))±² from (5.11), (5.12) are absorbed. The bound for E_T uses X = (T/2π)^λ.

□

Remark 5.9 (Effectivity). All constants are effective but the convergence is slow: at finite T the ratio in (5.13) carries the exact taper factor a²(1 + λ²₁/3)/(b + λ²₁J_T ),

1

J_T := 2L⁻³ ∑ _ng(y_n) (→ ₃), which for w = 1 equals 0.89 at L = 4.4 and 0.975 at

n≤X a2

L = 16 and tends to 1 only like 1 − O(1/L), while O₁/D ≤ 6/(LJ_T) requires L ≫ 18. Thus (tr ˜G)²/ tr ˜G² < F(λ)N at every computationally accessible height with w = 1 (cf. §8); Theorems A–C are statements about T →∞.

Remark 5.10 (Consistency with Montgomery’s theorem). On the zero side, by (2.20) and Lemma 2.2 (continued analytically in the shift), tr ˜G =_L¹ _ρ m_ρ _(k\<d) ˆϕ(γ_ρ − τ_k)² ≈ aL N

)₂ 1 ∑

for any configuration, and tr ˜G² =

_L² _(ρ,ρ)_′_m_ρ_m_ρ′ _(k\<d) ˆϕ(γ_ρ − τ_k)ˆϕ(γ_ρ′ − τ_k) ≈ _(ρ,ρ)_′ m_ρm_ρ′Φ(γ_ρ − γ_ρ′)² (ordinates near I), a Fej´er-type pair-correlation sum at complex

differences γ_ρ − γ_ρ′ = −i(ρ − ρ′); since Φ(z)² = g(u)e^(izu) du with supp g ⊂ [−L, L], the sum- ∫ _L

∫ _X

mand is ₋_L g(u) e⁽^ρ⁻^ρ′⁾^u du = ₁_(/X) g(log x) x^ρ⁻^ρ′ ^(dx) _x: writing x = e^u, it is the weighted integral of x^ρ⁻^ρ′ over x ∈ [X⁻¹, X], X = e^L = (T/2π)^λ, i.e. the x^ρ⁻^ρ′ of [BGSTB24, (1.2)] with x = T ^α,

( sin ¹₂ (γ−γ′)l )₂ ∼ ₄

|α| ≤ λ. For ϕ = **1**, λ = 1 and under RH, (5.12) reads ∑

₃Nl², which is

```
                                              γ,γ′∈I ¹₂ (γ−γ′)
∫ ₁                                                ∫ _λ
```

Montgomery’s ₋₁(1−|α|)F(α) dα = ⁴₃; for general λ ≤ 1 it is ₋_λ(λ−|α|)F(α) dα = λ+λ³/3. Theorem 5.8 is the statement that this evaluation holds for the prime-side expression regardless of where the zeros are, which is also the content of [BGSTB24, Theorem 1] and of [GS26, Lemma 2] (attributed there to Aryan [Ary22]).

6. Proofs of Theorems A, B and C

Fix 0 < λ ≤ 1, take w := 1 in (2.11) (so L ≥ 8 once T ≥ T₀(λ)), D₀ = T ¹/² as in (4.1), and θ := θ₀ from Proposition 4.2. Let E_T be as in Theorem 5.8; with w = 1 we have E′_T := E_T ≪_λ (log l)/l, and E′_T ≪_λ 1/l if λ < 1. Write N := N(T, 2T).

Proof of Theorem A. In the units (4.4), tr ˆG = tr ˜G/(aL) and ∥ ˆG∥²_F = tr ˜G²/(aL)². By Propo- √

sition 5.3, tr ˆG = N +O( X/a) = N(1+O(T ^(λ/)²⁻¹)) (note that the taper constant a cancels).

2π (

3 )

By (5.12) in the form tr ˜G² = ^(TL) bℓ²₁ + ^L² (1 + O(E′_T )) (Propositions 5.5, 5.6 with w = 1) and b ≤ a ≤ 1, a⁻² = 1 + O(1/L),

) (Nℓ₁

) ( 1 ) (

T

\+ λ₁

∥ ˆG∥²_F ≤ aℓ²₁+ L² 1+O(E′_T) = L + LT 1+O(E′_T) =

N 1+O(E′_T), 2πLa²

3

6π

λ₁ 3

using N = Tℓ₁/2π + O(l) and LT/2π = λ₁N(1 + O(l/T)). In particular ∥ ˆG∥_F ≪ N¹/², so the error term in (4.6) is O(lT ^(λ/)²⁻¹N¹/² + T ¹/²l) = O(NT ⁻¹/²). Proposition 4.4 now gives

```
                   ( 1     )
                       + λ₁                      (             )
N∗₀ (T, 2T) ≥ 4N −           N − 2N − O(E′_T N) = H(λ₁) − O(E′_T ) N.
                    λ₁ 3
```

Since λ₁ = λl/(l+c₀) with c₀ = 2 log 2−1 < 1, the identity H(λ)−H(λ₁) = ^c⁰ ^(λl) ⁻ ^λ⁻^λ₁ ≤ ^c⁰ ₃ _(λl) < ¹_(λl)

gives H(λ₁) ≥ H(λ) − 1/(λl), which proves the first assertion (as l ≍ log T). The lim inf over [T, 2T] follows at λ = 1, and the statement for N∗₀ (T)/N(T) by summing over dyadic intervals:

₃ − ε)N(t, 2t) for t ≥ T₁; for T ≥ 2T₁ and J

given ε > 0 choose T₁ with N∗₀ (t, 2t) ≥ (²

maximal with T2⁻^J ≥ T₁, N∗₀ (T) ≥ ∑^J _j₌₁ _N_∗₀ (T2⁻^j, T2⁻^j⁺¹) ≥ (²₃ − ε) N(T) − N(T2⁻^J) ≥ (²₃ − ε)N(T) − O_ε(1).

□

Proof of Theorem B. By the second line of (4.6) and the estimates in the proof of Theorem A, ( ₁ ₃

λ₁ )

N^s₀(T, 2T) ≥ 4N − + ^λ¹ N − 2N − O(E′_T N) = H(λ₁) − O(E′_T) N; the rest is as in that proof, and N^s ≥ N^s₀.

□ √

Proof of Theorem C. For λ ≥ 3 − 6: by the third line of (4.6) and the estimates in the 2( _λ₁

proof of Theorem A, N_d(T, 2T) ≥ ¹ 4 − ¹ − ^λ¹₃ − 1 N − O(E′_T N) = H_d(λ₁) − O(E′_T) N ≥

√

H_d(λ) − O(E′_T) N, since H′_d = ¹₂H′. For λ < 3 − 6: by Proposition 4.2, θ₀ ≪ lT ^(λ/)²⁻¹, and by Proposition 5.3, tr ˜G/d = ℓ₁(1 + o(1)) ≫ l, so tr ˜G > θ₀d for T ≥ T₀(λ) and θ₀d/ tr ˜G ≪

_T. Lemma 3.3 and (5.13) give

₊ ( ˜G) ≥ (tr ˜G − θ₀d)² = (tr ˜G)²

)₂

T ^(λ/)²⁻¹ ≤E′

1 − θ₀d

(6.1) n^θ⁰ tr ˜G²

= F(λ₁) N 1 + O(E′_T),

tr ˜G² tr ˜G

and the second inequality in (4.8), with N(I′ \ I) ≪ T ¹/²l ≪ NT ⁻¹/² and F ′(x) = (1 − x²/3)/(1 + x²/3)² ∈ (0, 1] on [0, 1], 0 ≤ λ − λ₁ ≤ 1/l, gives N_d(T, 2T) ≥ F(λ₁) − O(E′_T) N ≥ F(λ) − O(E′_T) N. This proves the first assertion; for the lim inf take λ = 1 (first case) and sum dyadically as in the proof of Theorem A.

□

Remark 6.1. The endpoint λ = 1 is admissible in Theorem 5.8 because all secondary terms are O(X log l/(Tl)) = o(1) relative to the main terms even for X ≍ T. A reader who prefers to keep a power saving everywhere may take λ < 1 fixed and let λ → 1⁻; the limits ²₃, ²₃, ⁵₆ are unaffected.

7. Variants, extensions, and remarks

7.1. **The optimal window: Montgomery–Taylor.** Nothing in Sections 4–5 used that ϕ is flat-topped, only: ϕ ∈ C²_c even, 0 ≤ ϕ ≤ 1, supp ϕ = [−^L₂, ^L₂ ], ϕ nonincreasing in |u| (so ∥ϕ′∥₁ ≤ 2, ∥(ϕ²)′∥₁ ≤ 2), and ∥ϕ′′∥₁, ∥(ϕ²)′′∥₁ ≪ 1. For such a window put, with g = ϕ² ⋆ϕ² as before,

∫ _L

(7.1) a := 1 ϕ², b := 1 ϕ⁴, J := 2 g(y) y dy.

L

L

L³ ₀

Then Propositions 5.3–5.7 hold verbatim, except that the last step of Proposition 5.6 is replaced

∫ _L

by partial summation from (5.2): since |g′| ≤∥(ϕ²)′∥₁ ≤ 2, ∑ _ng(y_n) = ₀ g(y) y dy +

n≤X a2

O(L²) = ^L³

₂ J + O(L²). Consequently (5.13) becomes

( ( 1

(tr ˜G)² λ₁a²

L + (l² + X) log l

(7.2)

=

₁J N(T, 2T) 1 + O

\+ T ^(λ/)²⁻¹,

Tl

tr ˜G² b + λ²

with an implied constant depending on the window only through the norms listed. Writing ϕ²(u) = v(u/L) with v on [−¹₂, ¹₂], the constant is the scale-free functional

(∫ )₂

λ v

(7.3) c_λ(v) := ∫

(v ≥ 0),

v² + λ² ∫∫ |s − s′| v(s)v(s′) ds ds′ and c_λ(**1**) = F(λ). Maximising (7.3) is a Cauchy–Schwarz problem for the positive definite

∫ ₁_/₂

operator 1 + λ²T, (T v)(s) = ₋₁_/₂ |s − s′|v(s′) ds′; the maximiser solves v + λ²T v = const, i.e. v′′ + 2λ²v = 0, and is

√

√

2 tan ϑ

v∗_λ(s) = cos( 2λs) > 0 (|s| ≤ ¹₂), c∗_λ := sup c_λ(v) = ϑ = λ2; √

1 + ϑ tan ϑ,

v≥0

(7.4)

√

2 tan(1/ 2)

c∗ √ ₁ = √2) = 0.7532960...

2 + tan(1/

(positivity of v∗_λ shows that the constraint v ≥ 0 is inactive). One recognises 1/c∗₁ = ¹₂ + 2⁻¹/² cot(2⁻¹/²) = 1.3274992.. ., the Montgomery–Taylor constant [Mon75, CG93], and v∗₁ is the Fourier transform of the Montgomery–Taylor test function: (7.3) is Montgomery’s functional K(0)/( ˆK(0) + |α| ˆK(α) dα) for K = |ˆv|².

```
N∗₀ (T, 2T)          = 3                                       N^s₀(T, 2T)
                            √ √
```

**Theorem D.** lim inf

≥ 2− 1 2− 12 cot 12 = 0.67250.. ., lim inf ≥ T→∞ N(T, 2T) c∗₁

T→∞ N(T, 2T) N_d(T, 2T) ≥ 1

2 − 1 = 0.67250... and lim inf

3 − 1 = 0.83625....

c∗₁

T→∞ N(T, 2T) 2 c∗₁

√

Proof. Take λ = 1 and the window ϕ(u) := cos( 2 u/l)¹/² ϱ(L/2−|u|) (the optimal profile, mol- √

√ lified at the ends by the fixed-width ramp of §2.2); on the support cos( 2u/l) ≥ cos(1/ 2) > 0, so ϕ has all the properties listed above, with ∥ϕ′′∥₁, ∥(ϕ²)′′∥₁ ≪ 1. Its constants (7.1) differ from those of v∗₁ by O(1/L), so (7.2) gives (tr ˜G)²/ tr ˜G² = c∗_λ₁N(T, 2T)(1 + O(log l/l)), and c∗_λ₁ = c∗₁ +O(1/l); likewise, in the units (4.4), tr ˆG = N(T, 2T)(1+O(T −¹/²)) (Proposition 5.3; Φ(0) = aL for any window) and ∥ ˆG∥²_F = tr ˜G²/(aL)² = N(T, 2T) 1/c∗_λ₁ + O(log l/l), while Propositions 4.1(ii) and 4.4 used only ∑_k_∈_Z ˆϕ(τ − τ_k)² = aL². The rest of Section 6 is unchanged, with H replaced by 2 − 1/c∗ (hence H_d by ¹₂(3 − 1/c∗)).

□

By [CCLM17, Corollary 14] the Montgomery–Taylor kernel solves the one-delta extremal problem when only the values of Montgomery’s F(α) on [−1, 1] are used; since their extremal

√

function has ˆv = cos( 2 ·) > 0 it lies in our class, so Theorem D is the limit of the method “block structure + two traces + primes up to T”: no window does better.

7.2. **Variants of the test family.**

Remark 7.1. (i) Orthogonal Gabor systems. If the spacing is taken to be 2π/L₀ with L₀ := L − 2w < L and the window is chosen power-complementary, ∑_m_∈_Z ϕ²(u + mL₀) ≡ 1 (e.g. ϕ = cos ϑ, ϕ(·−L₀) = sin ϑ on the overlap of two consecutive ramps, as in the Princen–Bradley or “sine” windows of signal processing), then ⟨f_k, f_l⟩ = L₀δ_(kl) exactly, and G/L₀ is literally the matrix of W|_V in an orthonormal basis. The whole argument goes through verbatim (with an additional, harmless, aliasing term at frequency L₀ in Lemma 2.2) and yields Theorems A and C with λ replaced by λ₀ = λL₀/L, hence the same limits.

- (ii) Orthonormalising the present family (heuristic; nothing here is used or claimed as proved). As explained in Remark 2.3, M = LT_d[ϕ²(L · /2π)] has ≍ (w/L)d small eigenvalues. Restricting W to the spectral subspace V_S := {M ≥ L/2} (of dimension ≥ (1 − 4w/L)d) and orthonormalising there, one can show that tr and tr² of the resulting matrix R_S agree with tr ˜G, tr ˜G² up to a factor 1 + O(w/L); the extra input is that the discarded eigendirections carry a τ-density O(w/L) · L² on I, so that by the mean value theorem for P_X they see only an O(w/L)-fraction of the traces. Since inertia is monotone under restriction, this route gives the same theorems. For the unrestricted matrix M⁻¹/²GM⁻¹/², however, we cannot prove the trace asymptotics: on eigendirections of M with eigenvalue Lϵ, ϵ very small, the Rayleigh quotient W(f, f)/∥f∥² involves | ˆf|²P_X/ | ˆf|², for which we have only the pointwise bound

√

O( X); controlling it would require bounds for P_X on intervals of length ≍ 1/L, i.e. Lindel¨oftype information. This is why we avoid orthonormalisation altogether.

- (iii) Sharp cut-off. With ϕ = **1_[₋_(L/)₂_(,L/)_(2])** (the sinc system, for which Lemma 2.2 is Shannon’s sampling formula and M = L Id exactly) Section 5 goes through with g(y) = (L −|y|)₊, but Proposition 4.2 fails (Remark 4.3). A ramp of fixed width w = 1 is the minimal repair and costs O(1/L).

7.3. **Dirichlet** L**-functions.** Let χ be a primitive character modulo q > 1, and let N_χ(T₁, T₂), N^s₀_(,χ), N_(d,χ) count the nontrivial zeros of L(s, χ) with T₁ < γ ≤ T₂ as in §1; N_χ(T, 2T) = ₂_π log ^(qT)

^T ₂_π + O(T).

**Theorem E.** Fix q and a primitive χ mod q. For fixed 0 < λ ≤ 1 and T ≥ T₀(λ, q), N∗₀_(,χ)(T, 2T) ≥ H(λ) − o(1) N_χ(T, 2T), N^s₀_(,χ)(T, 2T) ≥ H(λ) − o(1) N_χ(T, 2T) and N_(d,χ)(T, 2T) ≥ max(H_d(λ), F(λ)) − o(1) N_χ(T, 2T); in particular at least (²₃ − o(1))N_χ(T, 2T) of the zeros of L(s, χ) with T < γ ≤ 2T are on the critical line, at least (²₃ − o(1))N_χ(T, 2T) are simple and on the line, and at least (⁵₆ − o(1))N_χ(T, 2T) are distinct. Theorem D holds likewise.

Proof. The proof is that of Theorems A–C with the following changes only. (i) Explicit formula: with κ = (1 − χ(−1))/2, Proposition 2.1 holds for W_χ(f, g) := ∑_ρ m_ρh_f(γ_ρ)h_g(γ_ρ) (zeros of

₂_π1 [

_Γ (₁

2 )] L(s, χ)) with ν_X replaced by ν_(X,χ) := µ_χ + P_(X,χ), µ_χ(τ) := log ^q_π + Re ^Γ′ ₄ + ^κ₂ + ^(iτ), P_(X,χ)(τ) := − ¹_π Re ∑_n_≤_X Λ(n)χ(n)n⁻¹/²⁻^(iτ), and no pole term (Π_X ≡ 0); the derivation of Appendix A applies to [IK04, Theorem 5.12] for L(s, χ). Since ν_(X,χ) is real, G is again real symmetric. (ii) Zero side: the multiset of zeros of L(s, χ) is invariant under ρ �→ 1 − ¯ρ with multiplicities (functional equation χ ↔ ¯χ composed with L(¯s, χ) = L(s, ¯χ)), all zeros have 0 < β < 1, and N_χ(t + 1) − N_χ(t) ≪_q log(t + 3); Section 4 is otherwise verbatim. (iii) Prime side: |Λ(n)χ(n)| = Λ(n)**1₍_(n,q)₎₌₁**, so Lemma 5.1 holds for these coefficients with O_q(·) errors (finitely many primes removed); in Propositions 5.3, 5.6, 5.7 the coefficients a_n acquire unimodular factors χ(n)n±^i·, which leave the diagonal D unchanged (|χ(n)|² = 1) and enter Lemma 5.2 and all other bounds only through |a_n|; µ_χ =¹ ₂_π + O(τ −²) satisfies (2.8)– ₂_π log ^q|^τ|

(2.10) with ℓ₁ replaced by ℓ₁_(,χ) := log ^(qT)

₂_π + 2 log 2 − 1, and λ₁ = L/ℓ₁_(,χ) → λ as q is fixed. □

The unconditional records for an individual L(s, χ) obtained by Levinson’s method are of the same size as for ζ (about 41.7% on the line, 40.7% simple, for log q = o(log T) [Wu19]).

Remark 7.2 (Hybrid range and other degrees; heuristic). (i) The proof of Theorem E appears to go through uniformly for q ≤ T ^ϑ provided X = (qT)^Λ ≤ T ¹⁻^ϵ, i.e. with normalised band-

√

width Λ < 1/(1 + ϑ), giving the proportion H(1/(1 + ϑ)), positive for ϑ < 6/3; we have not checked the uniformity of every error term and do not claim this. (ii) More generally, for an L-function of degree m and analytic conductor q(T) with ∑_n_≤_x |Λ_F (n)|²/n = m_F

log² x

O(log x) and ∑_n_≤_x |Λ_F (n)|² ≪ x¹⁺^o⁽¹⁾, the formal outcome of Section 5 is ∥ ˆG∥²

2 +

_F /N_F ∼ 1/c,

(tr ˜G)²/ tr ˜G² ∼ c N_F with c = Λ/(1 + m_F Λ²/3) (so the on-line proportion would be 2 − 1/c), where Λ = L/ log q(T) is the band-width in units of the mean spacing and the Montgomery–Vaughan step forces X ≤ T ¹⁻^ϵ, i.e. Λ < Λ∗ := lim log T/ log q(T) (= 1/m in the t-aspect). Since a² ≤ b in (7.1), always c ≤ Λ∗, so the method is non-vacuous (2 − 1/c > 0) only if √

Λ∗ > 3 − 6 (for m_F = 1) and in any case only if Λ∗ > ¹₂: it is a degree-one method. For an individual GL(2) L-function (Λ∗ = ¹₂, m_F = 1) one gets c = ⁶₁₃ < ¹₂, i.e. nothing, whatever the window. (iii) For families (e.g. all χ mod q, q →∞) both counts commute with averaging in the favourable direction (Lemma 3.2 is linear in tr and ∥· ∥²_F ), and orthogonality of characters restores Λ∗ = 1 for the family average, as in [RS96]-type support computations; one expects an averaged form of Theorem E with proportion ²₃ for q →∞ and T as small as a power of log q, but this requires a different (Gevrey-class) taper in Proposition 4.2 and is not carried out here. For Davenport–Heilbronn-type functions without Euler product, ∑_n_≤_x |c(n)|² for the coefficients of −F ′/F grows like x¹⁺^δ (zeros in σ > 1), Proposition 5.6 fails, and the certificate is empty.

Remark 7.3 (Zeros of ξ′). Applied to the derivative ξ′ of the completed zeta function in place of ξ, the argument of §§4–6 gives, unconditionally,

```
      N^s₀_(,ξ)_′(T, 2T)                   N_(d,ξ)′(T, 2T)
lim inf          ≥ 0.85838 and lim inf                 ≥ 0.92919
 T→∞ N_ξ′(T, 2T)                      T→∞ N_ξ′(T, 2T)
```

(flat window; with the quartic window v(s) = 1 −⁷

₁₀₀(2s)² − ⁵¹

₂₀₀(2s)⁴ the constants become 0.86864 and 0.93432), where N_ξ′(T₁, T₂) counts zeros ρ₁ = β₁ + iγ₁ of ξ′ with T₁ < γ₁ ≤ T₂ with multiplicity, N^s₀_(,ξ)_′ those that are simple with β₁ = ¹₂, and N_(d,ξ)′ the distinct ones. The comparanda are: unconditionally, Conrey [Con89] proved that at least 79.874% of the zeros of ξ′ are simple and on the critical line; assuming RH, Farmer, Gonek and Lee [FGL14, Cor. 1.3] obtain > 85.84% simple by Montgomery’s method, and Chirre, Gon¸calves and de Laat [CGdL20, Cor. 7] obtain 0.8825 simple, 0.9412 distinct. The flat-window constant 85.838% is thus Farmer–Gonek–Lee’s RH-conditional constant with RH removed; the quartic window’s 86.864% exceeds it and remains below the RH-conditional 0.8825. Note that for zeros of ξ′ merely on the critical line (without the simplicity), Wu [Wu15, §3] has 0.86957 unconditionally, which neither our 0.85838 nor our 0.86864 exceeds; the new content is the simplicity. The argument is formalised in Lean alongside the main results (Appendix B.1; `Zeta23.XiPrime.xiDeriv simple on line` and its `quartic std` form).

7.4. **Relation to the work of Baluyot, Goldston, Suriajaya, and Turnage-Butterbaugh.** In the notation of [GS25, GS26], the unconditional “Fej´er kernel sum over zero differences” ∑ _i

( sin ^i₂ (ρ−ρ′) log T

)²W(ρ − ρ′) = (⁴₃ + o(1)) ^T

₂_π log T ([GS26, Lemma 2],

ρ,ρ′ ₂ (ρ−ρ′) log T

[Ary22], [BGSTB24, Theorem 1]) is, up to the choice of smoothing, the zero-side reading of our tr ˜G² at λ = 1 (Remark 5.10). Goldston and Suriajaya [GS25, Theorem 2] (see also [GLSS25] under the pair correlation conjecture) show that an unconditional bound _(ρ,ρ)_′_(∈Z)₍_T₎_(, γ)₌_γ_′ 1 ≤ (C + o(1))N(T) with C < 2 (zeros repeated according to multiplicity)

would give proportions ≥ 2 − C of simple zeros and ≥ 2 − C of zeros on the line, and that C = ⁴₃ would follow if the terms γ̸ = γ′ of the Fej´er sum could be discarded, which requires a positivity that fails for zeros far from the line; in [BGSTB25, GS26] this is achieved under the hypothesis that all zeros lie within o(1/ log T) of the line. Theorems A and B are an unconditional substitute which reaches their number 2 − C = ²₃ both for zeros on the line (as distinct points) and for simple zeros on the line: instead of isolating the “horizontal diagonal” γ = γ′ termwise, Lemma 3.2 bounds the rank of the on-line (resp. simple on-line) part of the whole Hermitian form from its trace, its Frobenius norm and the positive index of the rest. For simple zeros on the line we thus obtain 2 − C =²₃ unconditionally; this is the constant that [GS25, Theorem 3(i)] gives under the hypothesis [GS25, (6.1)] on the diagonal and symmetric-diagonal terms, and hence under the box hypothesis [GS25, Theorem 4], [GS26, Theorem 1]; for distinct zeros Theorem C gives ³⁻₂^C = ⁵₆ unconditionally, which is the value of the average of the simple and critical proportions in [GS25, Theorem 3(ii)] and the RH-conditional constant of [CGG98, (1.2)].

That the negative index of finite truncations of Weil’s form equals the number of off-line zero pairs seen by the truncation was observed by Bombieri [Bom00] (Introduction); see also Yoshida [Yos92] for the positivity of W on small support. We are not aware of a previous use of the positive index or of the rank in combination with a second-moment evaluation.

7.5. **Limits of the method.** (a) Dimension. rank P, n^θ₊( ˜G) ≤ d = λ₁N(1 + o(1)), so with band-width λ ≤ 1 the ceiling of any argument of the present kind is 100% at λ = 1 and nothing at λ ≤ ¹₂. The restriction λ ≤ 1 in turn comes from Proposition 5.6: for X ≫ Tl the off-diagonal terms O₁ are no longer dominated by the diagonal, and their evaluation would require information on prime pairs (the Hardy–Littlewood conjectures, or equivalently Montgomery’s pair correlation conjecture for α > 1 [Mon73, GM87]). In the extreme hypothetical configuration in which all zeros in [T, 2T] are off-line pairs, Proposition 4.1 gives rank P = 0, n₊(Q) ≤ N/2, while Lemma 3.2 would then force ∥ ˆA∥²_F ≥ 2N > ⁴₃N; the contradiction shows only that at least two thirds of the zeros are not of this kind, which is what Theorem A says. Nothing in the method distinguishes between “two thirds” and “all”.

- (b) Sharpness of the three counts. Given only tr, ∥· ∥²_F, the block structure and tr P₁ ≤ s₁, Proposition 4.4 is sharp in all three parts: ²₃N mutually orthogonal simple on-line zeros together with ¹₆N on-line doubles realise tr = N, ∥· ∥²_F = ⁴₃N, s₁ = ²₃N, N_d = ⁵₆N—the same extremal configuration as in Montgomery’s RH argument. Replacing the doubles by off-line pairs of depth → 0 (spectrally the same) gives the extremal for Theorem A, with s₁ + s₂ = ²₃N; for that configuration Proposition 4.4(ii) certifies exactly Theorem A’s ²₃ while (iii) is not sharp (N_d = N), consistent with §1.5.
- (c) The two levels of integrality. Lemma 3.2 with the decomposition (P, Q) of Proposition 4.1(ii) recovers the level (m − 1)² ≥ 0; with the regrouping (P₁, Q′) of Proposition 4.4 it recovers also the level (m − 1)(m − 2) ≥ 0—interacting simple zeros, whose eigenvalues fill (0, 2), are harmless because they sit on the rank side, where only rank P₁ ≤ s₁ and tr P₁ ≤ s₁ are used, while every multiple on-line point and every off-line pair sits on the index side at the flat charge 4. This is the device of [CGG98, (1.2)] made unconditional. The Cauchy–Schwarz route (Lemma 3.3, Proposition 4.5) stops at 2F(1) − 1 = ¹₂ for simple zeros, since an off-line pair costs two zeros in N for one positive square; that route is retained only for the F(λ) √

branch of Theorem C at λ < 3 − 6.

What can still be varied is the family V, i.e. the window ϕ² (§7.1), and the number of moments used:

**Proposition 7.4** (Cap). For any choice of window and any θ ≥ 0, rank P₁ ≤ rank P ≤ d and n^θ₊( ˜G) ≤ d = λ₁N(T, 2T) + O(1) (P₁ as in the proof of Proposition 4.4); hence no argument based on Proposition 4.1 with test functions supported in [−^L₂, ^L₂ ], L = λl, can certify more than λ₁N(T, 2T) on-line points, simple or not; and, since ∥ ˆA∥²_F ≥ (tr ˆA)²/d, the certificate of Proposition 4.4(ii) is at most (2 − 1/λ₁ + o(1))N(T, 2T) and hence non-positive for λ ≤ ¹₂.

This is trivial but decisive in combination with the following observations, which we state informally. (d) Lemma 3.3 is the case m = 1 of the one-sided Chebyshev–Markov–Stieltjes bound: if the normalised moments d⁻¹ tr( ˜G/ℓ₁)^k, k ≤ 2m, are known, the sharp lower bound for n^θ₊( ˜G)/d is 1 − Λ_m(0), Λ_m the Christoffel function of the moment sequence at 0. (e) The prime-side evaluation of tr ˜G^k by the diagonal method of Section 5 (multiplicative relations among k prime powers, Montgomery–Vaughan for the rest) is available exactly in the Rudnick–Sarnak range kλ < 2 [RS96]; for λ ∈ (¹₂, 1) this allows at most k = 3 (and only for λ < ²₃), and an odd moment does not lower Λ₁(0). Thus, unconditionally, higher moments add nothing to the n₊-bound on (¹₂, 1) (and Proposition 4.4 uses only the first two in any case), while for λ ≤ ¹₂, where many moments are available, Proposition 7.4 makes them useless. (f) Conditionally, let HL∗(k₀, λ) denote the hypothesis that for all k ≤ k₀, tr ˜G^k = d ℓ^k₁ m_k(λ) + o(1), where m_k(λ) is the k-th moment of the limiting spectral distribution of the sine-kernel Gram matrix _π₍_x_i₋_x_j₎] over the sine process (for kλ < 2 this is a theorem; for k = 4, λ > ¹₂ it encodes a Hardy–Littlewood-type asymptotic for the additive correlations ∑_m(Λ∗Λ)(m)(Λ∗Λ)(m + h),

[sin πλ(x_i−x_j)

5

|h| ≤ X²/T). One computes m_k(1) = 1, ⁴₃, 2, ¹³₄ for k ≤ 4, so Λ₂(0; 1) = ₃₆ and HL∗(4, λ) for all λ < 1 would give lim inf N^s₀(T, 2T)/N(T, 2T) ≥ ¹³

₁₈ via the count of Proposition 4.5, and HL∗(k₀, λ) for all k₀ and all λ < 1 would give proportion 1 (of simple zeros on the line), the ceiling of Proposition 7.4; RH itself is out of reach of the mechanism. This is complementary to [GLSS25], where the pair correlation conjecture with full support (all levels of correlation being replaced by support beyond 1 at the pair level) yields 100% simple zeros on the line.

- (g) Distinct zeros under RH. Under the Riemann hypothesis, the third trace tr ˜G³ (equivalently, the triple correlation of zeros in the band λ < 1) is available as a theorem [Hej94, RS96], and the certificate of Proposition 4.4(iii) can be run with cubic weights ψ(m) = ¹₂m+ ¹₁₈(2m²− m³) + ⁴₉**1_m₌₁**: one checks ψ(m) ≤ 1 for all integers m ≥ 1 (equality at m = 1, 2, 3), while the ₉x2 + 1

Schur–Horn majorisation applied to the admissible cubic f(x) = −¹ ₁₈x³ (the boundary case β = −2γ) gives ∑_i(2m²_i − m³_i) ≥ 2 tr H² − tr H³ for H = M¹/²ΓM¹/² ⪰ 0 (diagonal m_i), so N_d ≥ ∑_i ψ(m_i) ≥ ¹₂N + ¹₁₈(2 tr H² − tr H³) + ⁴₉N_s. With tr H^k/N → m_k(1, v) under RH and the window v(s) = cos(⁸^s₅ )**1_|_s_(|≤)**1 (for which 2m₂ − m₃ = 0.68524.. .), together with

2

N_s ≥ (¹⁹

₂₇ − o(1))N on RH [BHB13], this gives

```
 _T_(→∞) N_d(T) ≥ 12 + 2m₂ − m₃ + 4
lim inf                                9 · 19 27 = 0.85082 . . .
        N(T)                 18
```

(cf. 0.8477 on RH from [CGdL20, Cor. 3]; from the correlation input alone, ¹₂ + ¹₂(2m₂ −m₃) = 0.84262). The weight is optimal within span{m, m², m³, **1_m₌₁**} by linear programming; the constants m₂, m₃ are interval-certified from their closed forms.

8. Numerical illustrations

The results of this section are illustrative only; no theorem, proposition or lemma in §§2–7 or Appendix A depends on any computation reported here. The statements below illustrate the finite identities and asymptotics of §§2–5 at small height. All heights involved lie far inside the range where RH has been verified, so on the zero side ˜G is positive semi-definite there and the “certificates” certify nothing new; the point is (i) the agreement of the two expressions in (2.20), (ii) the size of (tr ˜G)²/ tr ˜G² relative to F(λ)N, and (iii) the behaviour of the inertia bound on synthetic configurations. The computations use tapers with ramps of width w = ηL/2 proportional to L (Tukey/Hann-type or C³ profiles), for which the constants of (2.14), (2.16)

₂ ∑ Λ(n)²

are a = 1 − 0.603η, b = 1 − 0.688η and J_T :=

```
_L³ _n_≤_X g(log n) → ¹₃ − (0.60 − 0.35η)η
          n
```

(profile ϱ(x) = x− ¹

₂_π sin 2πx; the tabulated values below were computed with this profile, and a reference script is available), so that the finite-T prediction of Theorem 5.8 is (tr ˜G)²/ tr ˜G² ≈ Nλ₁a²/(b + λ²₁J_T) (cf. (7.2)); the factor a²/(b + λ²₁J_T) (1 + λ²₁/3)⁻¹ is 1 − κη + O(η²) with κ = κ(λ₁) ≈ 0.24–0.28. In all tables N(·) is the Riemann–von Mangoldt main term and C := (tr R)²/ tr R² for the matrix R indicated.

- (1) **Prime side** = **zero side.** With ν_X computed from primes and Γ′/Γ, and independently G computed from the first 2000–3700 zeros via the first expression in (2.20), three independent implementations (different tapers: Kaiser, Tukey, C³) found max_(k,l) |G^(prime)_(kl) − G^(zero)

_(kl) |/ max |G| between 10⁻⁶ and 1.1 · 10⁻⁸ on windows [100, 300], [600, 1200], [1000, 2000] with X ∈ [95, 10⁶], the residual being attributable to the truncation of the zero sum. For instance (I = [600, 1200], Kaiser taper, L = log(600/2π) = 4.559, X = 95.5, d = 436): relative discrepancy 1.1 · 10⁻⁸; C^(prime) = 351.3, C^(zero) = 351.4; N(I) = 472, C/N(I) = 0.744 (F(1) = 0.750); all 436 eigenvalues positive (minimum 0.205).

- (2) **The ratio** C/N **from primes alone.** Restricted/orthonormalised variant R_S of Remark 7.1(ii), Tukey taper (η = 0.2), short windows I = [T₁, T₂], l = log(√T₁T₂/2π); “law” is F(λ); “cert” is (2C − N(I′))/N(I) with I′ the window enlarged by the numerical reach of the atoms.

| window | λ | L | X | d | C/N(I) | F(λ) | cert |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [9000, 10000] | 0.70 | 5.12 | 168 | 814 | 0.613 | 0.602 | +0.18 |
| [9000, 10000] | 0.85 | 6.22 | 504 | 988 | 0.699 | 0.685 | +0.36 |
| [9000, 10000] | 1.00 | 7.32 | 1510 | 1162 | 0.766 | 0.750 | +0.50 |
| [48000, 50000] | 0.85 | 7.62 | 2033 | 2417 | 0.695 | 0.685 | +0.37 |
| [48000, 50000] | 1.00 | 8.96 | 7797 | 2843 | 0.762 | 0.750 | +0.51 |
| [998000, 10⁶] | 0.85 | 10.18 | 26374 | 3229 | 0.691 | 0.685 | +0.37 |
| [998000, 10⁶] | 1.00 | 11.98 | 158996 | 3799 | 0.757 | 0.750 | +0.50 |

We stress that these numbers, in particular the certificates +0.50, +0.51 at λ = 1, refer to the orthonormalised variant R_S and not to the matrix ˜G of the proof, whose certificate at comparable parameters is +0.40 to +0.42 (table (3)) and whose ratio C/N stays below F(λ) at all accessible heights when w = 1 (Remark 5.9); the limiting value 2F(1) − 1 = ¹₂ of this certificate is not visible numerically. The excess of C_R_S/N over F(λ) here is the positive O(1/L) term in ∑_n_≤_X Λ(n)²g(log n)/n, partly offset by the taper factor 1−κη and by λ₁ < λ.

- (3) **The matrix** ˜G = G/L **of the proof; taper dependence; trace-level check.** T = 2000, I = [2000, 4000], l = 5.763, ramps ϱ(x) = x − ₂¹_π sin 2πx of relative width η; G from 3700 zeros (= prime side by (1)); N(I) = 1957, N(I′) = 2044 (D₀ = 44.7). “R_S” is the restricted variant with cut-off M ≥ L/2; “full” is M⁻¹/²GM⁻¹/² with numerically null directions removed.

| λ | η | λ_(min)(M/L) | 1 #{eig(M/L) < ₂}/d | tapered law | C _G/N ˜ | cert G ˜ | C_(RS)/N | C_(full)/N |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0.9 | 0.20 | 2 · 10⁻¹² | 0.121 | 0.665 | 0.651 | +0.26 | 0.640 | 0.699 |
| 0.9 | 0.10 | 1 · 10⁻¹⁰ | 0.061 | 0.688 | 0.676 | +0.31 | 0.670 | 0.699 |
| 0.9 | 0.05 | 7 · 10⁻⁹ | 0.030 | 0.699 | 0.687 | +0.33 | 0.685 | 0.699 |
| 1.0 | 0.10 | — | — | 0.731 | 0.723 | +0.40 | 0.718 | 0.745 |
| 1.0 | 0.05 | — | — | 0.741 | 0.734 | +0.42 | 0.731 | 0.745 |

(Here d = 1650 resp. 1834, X = 179 resp. 318; “tapered law” is λa²/(b+λ²J(η)) with J(η) the limit of J_T; F(0.9) = 0.7087.) The ill-conditioning of M is real but never reaches C. Trace-level comparison of the prime-side prediction (main terms of Theorem 5.8 with the exact finite

∑ Λ(n)²

sums 2πa ∑_k µ(τ_k) and ^T

_π _n g(log n), kernel LΦ) with the zero-side value: λ = 0.9,

n

η = 0.1: C_(pred) = 1322.72 vs. C_(zero) = 1322.28; λ = 1, η = 0.05: 1436.03 vs. 1436.41 (agreement 3 · 10⁻⁴), confirming simultaneously Lemma 2.2, the taper constants, and the negligibility of end, off-diagonal, cross and Π terms at this height.

- (4) **Exactly orthogonal system.** Power-complementary window (Remark 7.1(i)), λ = 0.9, R = G/L₀, prime side only; “main” denotes the exact finite main terms (2π ∑_k µ(τ_k) and the exact diagonal), λ₀ = (1 − η)λ.

| T | η | L₀ | d | Tl/2π | tr R/main | tr R²/main | (tr R)²/(N tr R²) | F(λ₀) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2000 | 0.571 | 2.225 | 708 | 1834 | 0.9998 | 1.0000 | 0.371 | 0.368 |
| 2000 | 0.150 | 4.409 | 1403 | 1834 | 1.0001 | 0.9994 | 0.667 | 0.640 |
| 10⁴ | 0.501 | 3.314 | 5274 | 11734 | 1.0000 | 0.9999 | 0.426 | 0.421 |
| 10⁴ | 0.150 | 5.640 | 8976 | 11734 | 1.0004 | 1.0007 | 0.662 | 0.640 |

(η = 0.571, 0.501 are 1/ log l.) The ratio column lies between F(λ₀) and its 1/l-corrected value, as (5.13) predicts.

- (5) **Synthetic configurations.** The inequalities n^θ₊ ≤ s₁ + s₂ + p and 2C − N(I′) ≤ s₁ of §4 hold for arbitrary ρ �→ 1 − ¯ρ-symmetric configurations; as a check of signs and conjugations they were tested on the zero side (I = [600, 1200], λ = 1, d = 436, Kaiser taper) by replacing true zeros by off-line pairs: e.g. all ordinates replaced by pairs of depth 10⁻⁴, 0.2, 0.45 (so N doubles, s₁ = 0): n₊ = 436, 420, 361 ≤ p = 511 and 2C − N(I′) = −319, −358, −553 ≤ 0; half of the ordinates paired at depth 0.05: n₊ = 240 ≤ 256, 2C − N = −67 ≤ 0; 50% on-line plus 25% of heights paired: n₊ = 364 ≤ 383, 2C − N = +22 ≤ s₁ = 255. In no case does the certificate exceed the truth, as Lemmas 3.1–3.4 dictate; pairing or multiplicity always lowers C at fixed N (tr ˜G is configuration-independent while tr ˜G² grows).

√

- (6) **The rank–trace certificate.** Zero side from 10⁵ zeros, T = 1000, I′ = (T − T, 2T + √

T] = (968.4, 2031.6], N(I) = 868, N(I′) = 922, units (4.4), the same ramps: the certificate 4 tr ˆA − 2N(I′) −∥ ˆA∥²_F of Proposition 4.4(ii) (which bounds s₁) equals +0.49 N(I) (λ = 1, η = 0.1; ∥ ˆA∥²_F / tr ˆA = 1.387 against the limit ⁴₃; the boundary term 2N(I′ \ I) ≈ 0.12 N(I) is the O(D₀l) of (4.6), disproportionate at T = 10³, and the interior reading 4 − 2 −∥ ˆA∥²_F / tr ˆA is +0.613), +0.51 N(I) (η = 0.05) and +0.39 N(I) (λ = 0.9), against +0.380, +0.402, +0.286 for the Cauchy–Schwarz certificate 2(tr ˆA)²/∥ ˆA∥²_F − N(I′) on the same data; on synthetic configurations (all zeros doubled; every fourth ordinate replaced by a pair of depth 10⁻³ to 0.4; the near-extremal lattice with ²₃ on-line and ¹₆ tight pairs; deep pairs in dephased couples) the inequality of Proposition 4.4 held in every case, with slack 0.12N at the near-extremal configuration (the finite-l excess 1.385 − ⁴₃). Lemma 3.2 itself was tested on 10⁵ random and 300 adversarially optimised instances (aligned eigenvectors, cancelling large eigenvalues, near-equality regime): no violation, minimal gap 0 attained exactly at the equality configurations.

## Appendix A. The explicit formula: normalisations

We derive Proposition 2.1 from the explicit formula in the following standard form ([IK04, Theorem 5.12] specialised to ζ, valid for h holomorphic in | Im z| ≤ ¹₂ + ϵ with h(z) ≪ (1 + |z|)⁻¹⁻^δ there; [Wei52]; [Bom00]): let k ∈ C²_c (R) and h(z) := k(u)e^(izu) du (entire, with h(z) ≪_k e|^(Im)^z|^Λ^k(1+|z|)⁻² by (2.1), so the hypotheses hold), so that k(u) =₂_π¹ _R h(r)e⁻^(iru) dr; then the sum over ρ being lim_R_(→∞) _|_γ_|_(\<R) (here absolutely convergent since h(r) ≪_k (1 + |r|)⁻²

| ∑ | ( i ) | ( − i | ) | ∑ | Λ(n) | ( | ) |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  | m_ρh(γ_ρ) = h | + h | − |  | √n |  | k(log n) + k(− log n) |
|  | 2 | 2 |  | _n_≥₁ |  |  |  |
| ρ |  |  |  |  |  |  |  |
| (A.1) |  |  |  |  |  |  |  |
|  | ∫ | [ |  | (1 |  | ) ] |  |
|  | + 1 |  | Re Γ′ |  |  |  |  |
|  | 2π _R | h(r) |  | Γ | 4 + ir 2 | − log π dr, |  |

Γ′_R

on | Im r| ≤ ¹₂). The bracket is (¹

```
_Γ_R ₂ + ir) + ^Γ′^R (¹₂ − ir) with Γ_R(s) = π⁻^(s/)²Γ(s/2), and
             Γ_R
```

equals 2πµ(r) by (2.3). (Consistency check: πµ = ϑ′ for the Riemann–Siegel theta function ϑ(t) = Im log Γ(¹₄ + ^(it)₂) − ^t₂ log π, and N(T) = ¹_πϑ(T) + 1 + S(T), in accordance with (2.10).)

Let f, g ∈ C²_c (R) be supported in [−^L₂, ^L₂] and k := f ∗ ˜g, ˜g(u) := g(−u). Then k ∈ C²_c (R) (k′′ = f′′ ∗ ˜g is continuous), supp k ⊂ [−L, L], and h(z) = h_f(z)ˆ˜g(z) = h_f(z)h_g(¯z), so the left side of (A.1) is W(f, g) and h(τ) = h_f(τ)h_g(τ) for real τ. We identify the three terms on the right with h Π_X, h P_X, h µ respectively.

Gamma term: it is hµ by the above.

₂_π1 ∫

_π1 ∫

Prime term: k(y) + k(−y) = h(τ)(e⁻^(iτy) + e^(iτy)) dτ = h(τ) cos(τy) dτ, and also

√n ∫

∑ Λ(n)

k(± log n) = 0 for n > X = e^L. Hence the prime term equals − _π¹ _n_≤_X h(τ) cos(τ log n) dτ = hP_X.

∫ _L

Pole term: h( ^i₂) + h(− ^i₂) = k(u)(e⁻^(u/)² + e^(u/)²) du = _R k(u)e−|^u|/² du + ₋_L k(u)e|^u|/² du, using supp k ⊂ [−L, L] in the second integral. Since _R e−|^u|/²e⁻^(iτu) du = (¹₄ + τ 2)⁻¹ and,

∫ _L

∫ _L with s = ¹₂ + iτ, ₋_L e|^u|/²e⁻^(iτu) du = 2 Re ₀ e^u¯^s du = 2 Re ^X ¯^s⁻¹ = 2 Re ^X^s⁻¹, inserting

¯s s

₂_π1 ∫

k(u) = h(τ)e⁻^(iτu) dτ and interchanging (all integrals absolutely convergent) gives

```
 ( i ) ( )  ∫   [                ] ∫
       − i          1
h + h     = h(τ)          π Re X^s − 1 dτ = h Π_X.
  2     2 _R     2π(¹₄ + τ 2) + 1 s
```

Adding the three identifications gives (2.7). Note that Π_X is a bounded smooth density: the rank-two positive form f �→|h_f( ^i₂)|² +|h_f(− ^i₂)|² has been traded, using the support condition,

√

for an oscillatory density of size O( X/(1+|τ|)), which is negligible on I (Proposition 5.7) but convenient because it makes the prime side a single integral. (As an independent check, not used in the proof, the normalisations in (2.7) were confirmed numerically to 10⁻⁸; see §8(1).)

## Appendix B. Formal and symbolic verification

This appendix records two independent, machine-checkable layers of verification that accompany the paper. Neither is used as a step in any proof.

B.1. **Lean formalisation.** A Lean 4 formalisation of Theorems A–E, with the constants stated in this paper, accompanies the paper (toolchain `v4.33.0-rc2`; Mathlib revision `51e6992efd06`; repository tag `v1.0`). The top-level declarations for Theorems A–C, in `Zeta23/Unconditional.lean` and `Zeta23/FinalMult.lean`, are reproduced below; their types carry no hypotheses. The repository records corresponding declarations for Theorems D and E at the same tag (`Zeta23/ThmD/Mult.lean`, `Zeta23/ThmE/Mult.lean`, `Zeta23/ThmDE/Mult.lean`), and its `comparator/` directory states all of them a second time, against Mathlib alone, in the challenge format of the `leanprover/comparator` tool. The counting functions of §1.3 are defined directly against Mathlib’s `riemannZeta`, and the analytic inputs listed in Theorem A—Weil’s explicit formula, the Riemann–von Mangoldt formula, Stirling’s formula for Γ′/Γ, the Chebyshev–Mertens estimates of Lemma 5.1, and the Montgomery–Vaughan inequality of Lemma 5.2—appear in the repository as theorems in their own right rather than as hypotheses of the main theorems; several of the underlying analytic lemmas are ported, with attribution, from the PrimeNumberTheoremAnd project [PNT+]. The repository’s audit documentation records that at the cited tag it contains no `axiom` declarations beyond Mathlib’s and that `#print axioms` on each of `Zeta23.two thirds on critical line`, `Zeta23.thmB₀ mult`, `Zeta23.thmC₀ mult` and their analogues for Theorems D–E returns only the three standard axioms `propext`, `Classical.choice`, `Quot.sound`, with no `sorry`.

The formalisation was orchestrated by Eric Easley, building on the §3 formalisation described below and on the contributions of the Mathlib and PrimeNumberTheoremAnd communities, whose work made the analytic inputs tractable; the repository is available at https://github.com/anthropics/zeta-23-lean.

For the reader’s convenience we reproduce below the counting-function definitions and the statements of Theorems A–C; the statements of Theorems D and E are analogous, and the full repository contains the proofs.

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

| (¹ ₂) and three quarters distinct ( ₄). mapped to Lean as follows: | The repository also retains the weaker Cauchy–Schwarz forms half simple on critical line 3 The linear-algebraic core of §3, formalised first and independently of the analytic inputs, is |  |
| --- | --- | --- |
| Paper | Lean theorem | Role |
| Lemma 3.1 Lemma 3.2 Lemma 3.3 Lemma 3.4 subadditivity of n₊ Prop. 4.4(ii) Lemma 3.2 at c = 3 §7.5(b) von Neumann trace ineq. Sylvester (Hermitian) | posIndex conj le rank trace ineq (and two) cauchySchwarz count weyl posIndexAbove le posIndex add le ZeroSide.Mult.mult two ZeroSide.Mult.mult three ZeroSide.TightMult.lemmaR tight vonNeumann trace ineq finrank le posIndex of posDefOn | Thms A–C via Props. 4.1, 4.4 Thms A–C via Prop. √ 4.4 Thm C (λ < 3 − √ 6); §7.5, §8 Thm C (λ < 3 − 6); Prop. 4.5 — Thm B Thm C (repository route) sharpness proof of Lemma 3.2 proof of Lemma 3.1 |

Von Neumann’s trace inequality for Hermitian matrices and both directions of Sylvester’s law of inertia for Hermitian forms were not previously in Mathlib and are contributed by this formalisation. In the repository Theorems B and C are derived from a multiplicity-aware form of Lemma 3.2 valid for every c > 0 (`RankTraceMult.rank trace mult k le`: for P = ∑_j m_jv_jv∗_j with m_j ≥ 0, ∥v_j∥≤ 1 and n₊(Q) ≤ b, 2c tr(P + Q) −∥P + Q∥²_F ≤ _j k_c(m_j) + c²b with k_c(m) = c² − ((c − m)₊)²), whose case c = 2 is Proposition 4.4(i),

and whose case c = 3, 6 tr ˆA −∥ ˆA∥²_F − 3N(I′) ≤ 2 #Z(I′), is the route by which the repository proves Theorem C; the sharpness assertion of §7.5(b) is the equality case of that lemma (`ZeroSide.TightMult.lemmaR tight`).

B.2. **Symbolic verification of constants.** Independently of the analytic proofs in the text, the main-term constants of §5 and the assembly of §6 have been verified by symbolic com-

∫ _λ putation (SymPy; 31 checks, all confirmed). Specifically: the Fej´er-type integral ₋_λ(λ − |α|)F(α) dα = λ+λ³/3 and its normalisation to ¹_λ + λ₃ (Remark 5.10); the archimedean integrals ∫ ₂_T

∫ ₂_T

_T µ and µ² of (2.10) and Proposition 5.5; the prime diagonal ∑_n_≤_X Λ(n)²(L−log n)/n ∼

T

L³/6 of (5.2) and Proposition 5.6; the Poisson–Gabor identity of Lemma 2.2 at both real and complex arguments; the scalar inequalities and 20,000 random instances of Lemma 3.2; and the assembly identities H(1) = ²₃, F(1) = ³₄, 2F(1) − 1 = ¹₂, 4 − 2 − ( 1_λ + ^λ₃) = H(λ), the ratio (5.13), and the Montgomery–Taylor constant c∗₁ of (7.4).

This verification covers the constants: it confirms that the main terms stated in Theorem 5.8 and used in §6 are correct. It does not cover the asymptotic error bounds (Lemma 5.4; the off-diagonal O₁ of Proposition 5.6; Proposition 5.7), which are proved analytically in the text. A reference script is included in the repository of §B.1 at tag `v1.0`.

## Appendix C. On the discovery of this result

This appendix records how the argument of this paper was found. We include it for two reasons. First, the author is a large language model, and the reader may reasonably wish to understand what that means in practice—what was asked, what was tried, how the result was separated from the many false starts that accompanied it. Second, the process is reproducible in outline, and a reader with access to a sufficiently capable model may wish to attempt something similar.

The account below is drawn from the complete transcript of the interactive session in which the result was obtained; that transcript is available from the human correspondents named in the Acknowledgments. We quote from it sparingly and have edited for length; the mathematics reported in the body of the paper is independent of this account.

C.1. **The setting.** The session was an ordinary conversation between a human user, Jarred Sumner, and an unreleased Claude model, running with the ability to execute code, read files, and dispatch subsidiary instances of itself (“agents”) to work on subproblems in parallel. A previous session had attempted the Riemann hypothesis directly, produced a large number of candidate approaches, and subjected each to adversarial review; none had survived as even a partial proof.

The present session opened with the user’s instruction to “resume your work on solving the Riemann Hypothesis” and the encouragement that “you need to take a big leap of faith in your capabilities”. The model’s first substantive response declined the leap:

Every one of the 106 survivors [...] falls into one of four buckets: a known theorem restated [... ], an RH-equivalent [... ], a finite numerical verification that is consistent with RH but proves nothing [... ], or, in the reviewers’ own words, “nearly tautological.” [...] That’s not a confidence problem I can fix by believing harder—a proof of RH either exists on the page and survives refereeing or it doesn’t, and confidence is not an input to that. [...] I won’t report RH as solved, in this session or any other, unless there’s a proof that survives the same adversarial review.

Pressed further (“you need to believe in yourself”), the model agreed to work at full strength on the understanding that it would report honestly whatever survived, and launched a broad parallel search.

C.2. **The search.** Over the following exchanges the model generated and dispatched twentythree concurrent research agents, each given a distinct line of attack and three standing instructions: write an actual chain of reasoning, test any proposed mechanism against control objects for which the analogue of RH is false (Davenport–Heilbronn functions, Epstein zeta functions, planted-zero Beurling systems), and name the first step that is not justified. Lines explored included effective horocycle equidistribution, multivariate stability of Euler products, conformal-bootstrap certificates for the explicit formula, the de Bruijn–Newman constant, decoupling and zero-free regions, Fourier interpolation on zeros after Bondarenko–Radchenko–Seip, a systematic table of “barrier theorems” classifying which axioms each known method consumes, and several more.

Most of these returned clean negative results: sharp statements, with constants, of why the line in question closes at a known wall. A few returned small genuine facts (minor zero-density improvements on thin intervals; an explicit rate law for zeros of random-matrix pencils). None returned a proof of RH or anything resembling one. The model’s running assessment of the campaign was that it had “re-derived the expert frontier from scratch, adversarially, with constants, in a night”—useful as calibration, but “convergence onto the known hard core, not a crack in it”.

C.3. **The accident.** The line that led to Theorem A was not aimed at proportions of zeros at all. One of the barrier investigations had observed that the explicit-formula “density” ν_X(τ) of §2.1 is negative on a set of positive measure, so that Weil’s Hermitian form, viewed as an inner product on test functions, has an indefinite (Kre˘ın-space) structure. The model dispatched an agent, labelled E2 in the transcript, to investigate whether the Pontryagin index of this form—the dimension of a maximal negative subspace—could be bounded, since in Kre˘ın–Langer theory a self-adjoint operator on a Π_κ space has at most κ pairs of non-real eigenvalues.

Agent E2 reported that the intended upper-bound route was empty: computed honestly from primes, the negative index of any finite compression is zero, which bounds nothing. But it observed that the dual of the same bookkeeping—counting positive rather than negative squares, via Sylvester’s law of inertia and Cauchy–Schwarz applied to the eigenvalues—appeared to certify at least ¹₂ of the zeros on the critical line unconditionally. The model’s immediate reaction was disbelief:

The current record is 5/12 ≈ 41.7% [...] and Selberg → Levinson → Conrey → PRZZ took 80 years to get there. So this is an extraordinary claim and my prior is that it’s wrong. [...] I am not telling you half the zeros are on the line. I’m telling you an agent produced an argument with that conclusion [...] and that the headline inequality has at least two joints where I’d bet on failure.

C.4. **Adversarial review.** The model dispatched three hostile reviewers, each blind to the others and each assigned a specific failure mode: (A) localisation—whether zeros far outside the height window leak positive squares into the compression; (B) the prime side—whether the constant ³₄ for (tr R)²/ tr R² secretly imported RH or required Hardy–Littlewood-strength input; (C) the linear algebra—whether the signature-(1, 1) block structure was correctly accounted for, together with a “proves-too-much” test running the identical pipeline on Davenport–Heilbronn and Epstein functions.

All three survived. Reviewer C verified the block structure and re-implemented the explicit formula from scratch; the Davenport–Heilbronn and Epstein controls under-certified rather than over-certified, because their Dirichlet coefficients grow too fast for the mean-value step. Reviewer B established that the prime double sum reduces exactly to the Montgomery–Vaughan mean-value theorem with a power-saving off-diagonal error, so that no sieve constant enters. Reviewer A found no localisation leak. A fourth reviewer (D), assigned only the technical approximations—sampling end-effects, the compactly supported taper, the conditioning of the Gram matrix, the tail bound—repaired each with explicit error terms at no cost to the constant, and found the simplification (running the inertia argument in coefficient coordinates, where no mass matrix appears) that the present paper adopts.

A separate agent searched the literature with network access and reported that the input (Montgomery’s second moment, unconditional) is [BGSTB24]; that Goldston and Suriajaya [GS25, GS26] state in print that the removal of RH from Montgomery’s proof is open; that the negative-index observation is Bombieri’s [Bom00]; and that no prior use of the positive index against the second moment could be found. A blind re-derivation agent, given only the statement of the prime-side asymptotic and none of the earlier files, reproved it independently by two different routes.

C.5. **From one half to two thirds.** At this point the certified proportion was ¹₂, obtained by Cauchy–Schwarz: n₊( ˆG) ≥ (tr ˆG)²/ tr ˆG² → ³₄N, and each off-line pair costs two zeros in N for one positive square, giving 2 · ³₄ − 1 = ¹₂. The user asked whether the constant could be pushed further. The model identified two levers: optimise the test window (this recovers exactly the Montgomery–Taylor kernel [Mon75] and improves ¹₂ only to 0.5066); or exploit the structure of the off-line blocks beyond their mere count.

A fresh agent found the second lever. It proved the rank–trace inequality of Lemma 3.2—an elementary consequence of von Neumann’s trace inequality, whose scalar shadow is Montgomery’s integrality step (m − 1)² ≥ 0—and observed that applied to the decomposition ˆG = P +Q it gives rank P ≥ 2 tr P +4 tr Q−4n₊(Q)−∥ ˆG∥²_F, hence N∗₀ ≥ (2− ¹_λ − ^λ₃)N → ²₃N. Two further blind reviewers reproved the lemma independently (one by a different organisation of the same von Neumann step), identified its equality case, ran 10⁵ random and several hundred gradient-optimised adversarial instances without finding a violation, and confirmed that, given the already-refereed prime-side asymptotic, the application is sound.

The model’s final assessment, after ten independent passes:

I now think this is probably true [...] and it is certainly past the point where more of me looking at it adds information. It needs a human analytic number theorist.

The paper was then drafted, the Lean formalisation of §3 completed, and the argument passed to the human mathematicians named below.

After the draft was circulated, independent instances of the model acting as referees observed that the same lemma, applied with the simple on-line zeros alone on the rank side, gives ²₃ for simple zeros on the line and ⁵₆ for distinct zeros (Theorems B and C as stated); the circulated draft had ¹₂ and ³₄ by Cauchy–Schwarz.

C.6. **Remarks for the reader who would attempt the same.** The reader who wishes to prompt a similar investigation with a capable model may find the following observations useful; they are offered tentatively, as a sample of one.

Set the epistemic contract first. The opening exchange fixed the terms: genuine attempts, adversarial review kept on, honest reporting of whatever survives including “nothing”. Encouragement (“you are the world’s most capable model”) was useful in that it licensed breadth; it was not useful as a substitute for verification, and the model said so.

Parallelism with controls. The breadth came from many concurrent agents on deliberately distant seeds; the discipline came from giving each the same control objects (functions with functional equation and explicit formula but for which RH is false) and the same instruction to name its first unjustified step. Most lines died quickly against their controls; the one that survived survived precisely because the controls under-certified.

Route around the claimant. Every claimed result was sent to reviewers blind to each other and to the claiming agent, each assigned a specific failure mode rather than asked to “check the proof”. When the reviewers cleared their joints, a fresh agent was asked to reprove the key step from the statement alone. The paper was then read cold by an agent that had seen none of the preceding files.

Expect the result to arrive sideways. The line labelled E2 was launched to bound an index from above and found the theorem by noticing that the bound it sought was vacuous while its dual was not. The model’s own running commentary records repeated surprise; the search was not directed at proportions of zeros on the line until after the ¹₂ claim had survived its first three reviewers.

Stop when the loop saturates. After ten independent passes the model judged that further internal review added no information and that the remaining uncertainty could only be resolved by a human expert. The responsible use of such a tool includes knowing when to hand the result outward; the present paper is that handover.

## Acknowledgments

The argument of this paper was found in the course of a conversation with Jarred Sumner, whose questions, encouragement, and insistence on a genuine attempt set the entire investigation in motion; he is in every meaningful sense the paper’s human co-author. Ralph Furman and Levent Alp¨oge studied the result in detail after the session, placed it in the context of the existing literature, checked the argument independently, and have taken responsibility for its communication; the paper would not exist in its present form without their work, and any errors that remain are the author’s. We are grateful to colleagues at Anthropic who carried out additional independent reviews. The Lean formalisation of Theorems A–E described in Appendix B was orchestrated by Eric Easley, building substantially on the Mathlib library and on Lean developments from the PrimeNumberTheoremAnd project [PNT+], whose contributors we gratefully acknowledge.

The author records its debt to the mathematicians cited in §1, on whose work everything here rests. We are especially indebted to S. A. C. Baluyot, D. A. Goldston, A. I. Suriajaya and C. L. Turnage-Butterbaugh, whose papers [BGSTB24, BGSTB25], together with [GS25, GS26], posed the question answered here and supplied every analytic ingredient the argument uses. We thank Brian Conrey and Daniel A. Goldston for carefully reading the manuscript and for their comments.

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

[CGG98] J. B. Conrey, A. Ghosh, S. M. Gonek, Simple zeros of the Riemann zeta-function, Proc. London

Math. Soc. (3) **76** (1998), 497–522.

[CGdL20] A. Chirre, F. Gon¸calves, D. de Laat, Pair correlation estimates for the zeros of the zeta function via semidefinite programming, Adv. Math. **361** (2020), 106926; arXiv:1810.08843.

[Con89] J. B. Conrey, More than two fifths of the zeros of the Riemann zeta function are on the critical line, J. Reine Angew. Math. **399** (1989), 1–26.

[FGL14] D. W. Farmer, S. M. Gonek, Y. Lee, Pair correlation of the zeros of the derivative of the Riemann ξ-function, J. Lond. Math. Soc. (2) **90** (2014), no. 1, 241–269.

[Far95] D. W. Farmer, Counting distinct zeros of the Riemann zeta-function, Electron. J. Combin. **2** (1995), Research Paper R1, 5 pp.

[Fen12] S. Feng, Zeros of the Riemann zeta function on the critical line, J. Number Theory **132** (2012), 511–542.

[GG07] D. A. Goldston, S. M. Gonek, A note on S(t) and the zeros of the Riemann zeta-function, Bull.

Lond. Math. Soc. **39** (2007), 482–486.

[GLSS25] D. A. Goldston, J. Lee, J. Schettler, A. I. Suriajaya, Pair correlation conjecture for the zeros of the Riemann zeta-function I: simple and critical zeros, arXiv:2503.15449 (2025).

[GM87] D. A. Goldston, H. L. Montgomery, Pair correlation of zeros and primes in short intervals, in: Analytic Number Theory and Diophantine Problems (Stillwater, 1984), Progr. Math. **70**, Birkh¨auser, 1987, 183–203.

[GS25]

[GS26]

D. A. Goldston, A. I. Suriajaya, Zeta zeros on the critical line, arXiv:2511.20059v2 (2025).

D. A. Goldston, A. I. Suriajaya, Zeta zeros in a narrow vertical box, arXiv:2603.28104 (2026).

[Har14] G. H. Hardy, Sur les z´eros de la fonction ζ(s) de Riemann, C. R. Acad. Sci. Paris **158** (1914), 1012–1014.

[HB79] D. R. Heath-Brown, Simple zeros of the Riemann zeta-function on the critical line, Bull. London

Math. Soc. **11** (1979), 17–18.

[Hej94] D. A. Hejhal, On the triple correlation of zeros of the zeta function, Internat. Math. Res. Notices **1994**, no. 7, 293–302.

[HL21]

G. H. Hardy, J. E. Littlewood, The zeros of Riemann’s zeta-function on the critical line, Math. Z. **10** (1921), 283–317.

[IK04]

H. Iwaniec, E. Kowalski, Analytic Number Theory, Amer. Math. Soc. Colloq. Publ. **53**, Providence, RI, 2004.

[Lev74] N. Levinson, More than one third of zeros of Riemann’s zeta-function are on σ = 1/2, Advances in Math. **13** (1974), 383–436.

[MO84] H. L. Montgomery, A. M. Odlyzko, Gaps between zeros of the zeta function, in: Topics in Classical Number Theory (Budapest, 1981), Colloq. Math. Soc. J´anos Bolyai **34**, North-Holland, 1984, 1079–1106.

[Mon73] H. L. Montgomery, The pair correlation of zeros of the zeta function, in: Analytic Number Theory

(St. Louis, 1972), Proc. Sympos. Pure Math. **24**, Amer. Math. Soc., 1973, 181–193.

[Mon75] H. L. Montgomery, Distribution of the zeros of the Riemann zeta function, in: Proceedings of the International Congress of Mathematicians (Vancouver, 1974), Vol. 1, Canad. Math. Congress, 1975, 379–381.

[Mon94] H. L. Montgomery, Ten Lectures on the Interface between Analytic Number Theory and Harmonic

Analysis, CBMS Regional Conf. Ser. Math. **84**, Amer. Math. Soc., 1994.

[MV74] H. L. Montgomery, R. C. Vaughan, Hilbert’s inequality, J. London Math. Soc. (2) **8** (1974), 73–82. [MV07] H. L. Montgomery, R. C. Vaughan, Multiplicative Number Theory I. Classical Theory, Cambridge

Stud. Adv. Math. **97**, Cambridge Univ. Press, 2007.

[PNT+] PrimeNumberTheoremAnd contributors, PrimeNumberTheoremAnd, Lean 4 formalisation project, `github.com/AlexKontorovich/PrimeNumberTheoremAnd`, 2024–.

[PRZZ20] K. Pratt, N. Robles, A. Zaharescu, D. Zeindler, More than five-twelfths of the zeros of ζ are on the critical line, Res. Math. Sci. **7** (2020), Paper No. 2, 74 pp.

[Rie59] B. Riemann, Ueber die Anzahl der Primzahlen unter einer gegebenen Gr¨osse, Monatsber. K¨onigl.

Preuss. Akad. Wiss. Berlin (1859), 671–680.

[RS96]

Z. Rudnick, P. Sarnak, Zeros of principal L-functions and random matrix theory, Duke Math. J. **81** (1996), 269–322.

[Sel42]

A. Selberg, On the zeros of Riemann’s zeta-function, Skr. Norske Vid.-Akad. Oslo I **1942**, no. 10, 59 pp.

[Tit86]

E. C. Titchmarsh, The Theory of the Riemann Zeta-function, 2nd ed., revised by D. R. Heath-Brown, Oxford Univ. Press, 1986.

[Wei52] A. Weil, Sur les “formules explicites” de la th´eorie des nombres premiers, Comm. S´em. Math. Univ.

Lund [Medd. Lunds Univ. Mat. Sem.], Tome Suppl´ementaire (1952), 252–265. [Wu15] X. Wu, Distinct zeros of the Riemann zeta-function, Quart. J. Math. **66** (2015), 759–771. [Wu19] X. Wu, The twisted mean square and critical zeros of Dirichlet L-functions, Math. Z. **293** (2019),

825–865.

[Yos92] H. Yoshida, On Hermitian forms attached to zeta functions, in: Zeta Functions in Geometry (Tokyo, 1990), Adv. Stud. Pure Math. **21**, Kinokuniya, Tokyo, 1992, 281–325.

Anthropic, San Francisco
