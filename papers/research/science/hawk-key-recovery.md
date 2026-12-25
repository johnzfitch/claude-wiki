---
title: "HAWK-n Key Recovery Reduces to SVP in Dimension n/2 + 1"
source_url: https://www.anthropic.com/document/hawk_key_recovery.pdf
description: "PDF, 29 pages"
---

# HAWK-n Key Recovery Reduces to SVP in Dimension n/2 + 1

Zygimantas Straznickas and Stephen A. Weis

Anthropic

```
{zygi,sweis}@anthropic.com
```

**Abstract.** HAWK is a lattice signature scheme that is currently a third-round candidate in NIST’s post-quantum signature competition. We give an unconditional, deterministic polynomial-time reduction from HAWK-n key recovery over K_n = Q(ζ₂ℓ) to poly(n) calls to an exact Shortest Vector Problem (SVP) oracle in dimension n/2 + 1, where n = 2^ℓ⁻¹ is the ring degree. The reduction uses a nontrivial automorphism of the key lattice, supplied by the Galois involution τ: ζ �→−ζ and recoverable as a shortest vector of a public rank-n lattice isometric, up to scaling,

√

^(to) ^Z^(n/)²⁺¹ ⊕ 2 Z^(n/)²⁻¹. Ducas’s block reduction [Duc23; BN24] on this near-hypercubic class finds the automorphism, and the descent of van Gent and Pulles [GP25] recovers the key from it. In the gate-count model of [AGPS20], the attack lowers the key-recovery cost of HAWK-512 from 2¹⁵⁰ to 2¹⁰⁸ and of HAWK-1024 from 2²⁸⁸ to 2¹⁸². We demonstrate this with a practical implementation that recovers a HAWK-256 secret key end-to-end in a few hours on a single server. The construction does not transfer to Falcon. Conductors m ∈{p^k, 2p^k} (p an odd prime), i.e. the m > 4 with cyclic (Z/m)×, evade the attack.

**Keywords:** HAWK · Lattice Isomorphism Problem · Module-LIP · Cyclotomic fields · Key recovery · SVP

## 1 Introduction

NIST’s post-quantum signature competition [NIST22] attracted several proposals based on hard lattice problems outside the LWE/SIS family. Among these, HAWK [HAWK25], originally proposed in [DPPvW22], bases its security on the module Lattice Isomorphism Problem (module-LIP) over power-of-two cyclotomic rings, and has fast, floating-point-free signing and compact keys. It was recently selected for the third round of evaluation [Ala26], the only lattice-based candidate to advance. The secret key is a short basis B ∈ SL₂(R_n) of the standard lattice R²_n over K_n = Q(ζ), where ζ := ζ₂ℓ is a primitive 2^ℓ-th root of unity (ℓ ≥ 3) and R_n is its ring of integers. The public key is its Gram matrix Q = B∗B (∗ is the conjugate-transpose), Hermitian with respect to complex conjugation. Key recovery entails finding any B′ with B′∗B′ = Q and reduces to the search module-LIP problem (smLIP) for the isometry class of R²_n.

The best previously known key-recovery attack is direct Block–Korkine–Zolotarev (BKZ) lattice reduction on the rank-2n key lattice. HAWK’s designers derive blocksizes β_(key) ∈{211, 452, 940} for the three parameter sets [HAWK25, Table 7] to achieve different security bounds based on best-known attacks. Ducas [Duc23] provides a powerful tool: a block-reduction algorithm that, given a lattice already known to be isometric to a scaled Z^d, returns its hidden orthogonal basis with calls to an exact-SVP oracle in dimension only ⌊d/2⌋+1. By itself this yields no HAWK attack: applied to the rank-2n key lattice, it gives oracle dimension n + 1, with no improvement on the blocksizes above. Nevertheless, NIST’s second-round status report encourages further analysis of HAWK’s “security assumptions, particularly the smLIP problem within the specific structure of cyclotomic number fields” and notes that prior module-LIP techniques “currently appear inapplicable to the complex cyclotomic number fields utilized by HAWK” [Ala26, §3.4].

Prior module-LIP cryptanalysis [GS02; MPPW24; EP24; Che25; LJPW24] works with complex conjugation c, whose fixed field is totally real. We use a second order-2 Galois involution on the base field, τ: ζ �→−ζ, whose fixed field is the complex cyclotomic subfield Q(ζ²). We show that the associated τ-cocycle V_τ = B⁻¹τ(B) is a shortest vector of a publicly computable lattice of rank only n: 2×2 matrices over R_n cut out by Q-linear constraints with coefficients depending only on Q.

We prove this lattice is isometric to the near-hypercubic lattice n/4 Z^(n/)²⁺¹⊕ n/2 Z^(n/)²⁻¹ (Proposition 4.5), so Ducas’s block reduction [Duc23; BN24]¹ finds

all its shortest vectors with SVP calls in dimension n/2 + 1 (Theorem 5.1, Appendix E). Recovering the key from V_τ is then the descent of van Gent and Pulles [GP25]: their kernel sublattice {x ∈ R²_n: τ(x) = V ⁻¹x} is isometric to a scaled Zⁿ (Proposition D.2), and one further run of Ducas’s algorithm on it returns an equivalent key. Combined, this is our main result (Theorem 6.1): HAWK key recovery reduces deterministically to poly(n) calls to exact SVP in dimension n/2 + 1. We implement the attack and recover HAWK-256 secret keys end-to-end in §6.2. The construction does not transfer to Falcon (Appendix F). Conductors with cyclic (Z/m)× (for m > 4, those of the form p^k or 2p^k with p an odd prime) evade it; we expect many other composite conductors do not (§7).

τ

In the gate-count model of the specification [HAWK25, §5.3], the reduction lowers the key-recovery cost of HAWK-512 from 2¹⁵⁰ to at most 2¹⁰⁸ gates and of HAWK-1024 from 2²⁸⁸ to at most 2¹⁸² (Table 1, §6.1). §2 outlines the attack; §3 fixes notation; §§4–6 contain the construction, the reduction, and the experiments; §§7–9 cover the scope of the attack, prior work, and open questions.

¹ The term near-hypercubic is Bambury and Nguyen’s [BN24]; the precise class meant throughout this paper is fixed in §3.3.

## 2 Technical Overview

A HAWK public key is a matrix Q = B∗B ∈ GL₂(R_n), where B ∈ SL₂(R_n) is the secret key, K_n = Q(ζ) for a primitive 2^ℓ-th root of unity ζ, R_n = Z[ζ], and n = 2^ℓ⁻¹ is the degree of K_n (§3.1). Key recovery asks for any B′ with B′∗B′ = Q; such a B′ signs in place of the secret key [HAWK25, §5.1]. The Galois group of K_n/Q contains three involutions: complex conjugation c, the map τ: ζ �→−ζ, and σ := cτ (§3.2). The attack computes the matrix V_τ := B⁻¹τ(B) from Q alone (without needing B), then computes a B′ from V_τ. It has three steps.

### 2.1 The attack in three steps

1. Step 1 (§4) computes from Q a basis of a lattice Λ⁽_B^τ⁾ ⊂ M₂(R_n) of rank n that contains V_τ as a shortest vector in polynomial time.
2. Step 2 (Theorem 5.1) computes all 2(n/2 + 1) shortest vectors of Λ⁽^τ⁾

_B. §6.1 bounds the number of SVP-oracle calls in dimension n/2 + 1 by O(n² log n). In practice, a single progressive sieve sufficed for HAWK-256, §6.2.

3. Step 3 (Proposition D.2, Appendix D) computes B′ from the 2(n/2 + 1) candidates: exactly two of them, ±V_τ, satisfy Y ≡ I (mod 2), and these are followed by at most two further reduction runs, each with SVP-oracle calls in dimension at most n/2 + 1.

Theorem 6.1 combines the three steps into a deterministic reduction: for every power of two n ≥ 4, HAWK-n key recovery reduces to poly(n) arithmetic operations and poly(n) calls to an exact-SVP oracle in dimension at most n/2+1. Table 1 (§6.1) lists the costs per parameter set; Appendix F explains why Falcon is unaffected.

### 2.2 Derivation overview

**Step 1: the cocycle lattice.** The attack needs, from the public key alone, a lattice that contains a vector leading back to the secret key. That vector is the cocycle V_τ = B⁻¹τ(B). Although it is built from B, the vector satisfies the cocycle equation and an intertwining relation between the two public Gram matrices Q and τ(Q). Both become Q-linear conditions on its entries with coefficients computable from the public key (Lemma 4.1). The integer solutions of the two conditions form the lattice Λ⁽^τ⁾

_B, of rank n (Lemma 4.3). A Z-basis of it is computed from Q in polynomial time (§4.1). V_τ is a shortest vector of Λ⁽^τ⁾

_B. Lengths are measured by Q⁽^τ⁾(Y) := Tr_F (det Y ), which is the trace from the degree-n/4 field F fixed by c and τ, §3.2. det V_τ = 1 since det B = 1, and so its squared length is the minimum Tr_F (1) = n/4, regardless of the key-generation distribution (Lemma 4.4). The step uses two properties of HAWK: det B = 1, and the public key is the Gram matrix of B.

**Step 2: the isometry class and its reduction.** Finding the shortest vectors of Λ⁽^τ⁾ requires its isometry class. The change of variables Y �→ BY τ(B)⁻¹

B

carries the cocycle lattice of any key isometrically to that of the trivial key B = I (Lemma 4.2). The map is secret, but only its existence matters, so the class can be read off at B = I. There, working in the power basis, (Λ⁽^τ⁾

_I, Q⁽^τ⁾) ∼= n/4 Z^(n/)²⁺¹ ⊕ n/2 Z^(n/)²⁻¹ (Proposition 4.5): up to scaling, the cocycle lattice

√ is in the near-hypercubic class [Z^p ⊕ 2 Z^q] with p = n/2 + 1, q = n/2 − 1.

Ducas’s block-reduction framework [Duc23; BN24] solves LIP for this class with SVP-oracle calls in dimension p = n/2+1 (Theorem 5.1, proved in Appendix E), returning all 2(n/2 + 1) shortest vectors of Λ⁽^τ⁾

_B.

**Step 3: from a shortest vector to the key.** This step is the automorphism framework of [GP25] (§5, Appendix D). Each shortest vector Y defines an order-2 automorphism of the public quadratic module, with fixed sublattice M_Y := {x ∈ R²_n: τ(x) = Y ⁻¹x} under the form T(x, y) := Tr_K_n(x∗Qy). Only Y = ±V_τ lead back to the key, and they are the two candidates with Y ≡ I (mod 2) (the parity test, Appendix D). For ±V_τ, (M_Y, T) is isometric to √n Zⁿ with the columns of B⁻¹ (up to roots of unity) as its shortest vectors (Proposition D.2). One run of the algorithm of [Duc23] returns the shortest vectors with SVP-oracle calls in dimension at most n/2 + 1, and any pair u₁, u₂ with u∗₁Qu₂ = 0 gives an equivalent key [u₁ u₂]⁻¹. Theorem 6.1 assembles the three steps; §6.1 counts the oracle calls and gates.

## 3 Preliminaries

### 3.1 Fields, dimensions, and the key-recovery problem

Throughout, ℓ ≥ 3 is fixed, ζ_m denotes a primitive m-th root of unity and ζ := ζ₂ℓ, and

```
        K_n = Q(ζ), R_n = Z[ζ],
n := [K_n : Q] = 2^ℓ⁻¹, K⁺ _n := Q(ζ + ζ⁻¹).
```

Here K_n and R_n are the cyclotomic field and its ring of integers, in the notation of the specification [HAWK25]; n is the ring degree (also the specification’s n), the module lattice R²_n has Z-rank 2n, K⁺ _n is the maximal totally real subfield of K_n, and [K⁺ _n: Q] = n/2. For a general number field E, O_E denotes its ring of integers, and we abbreviate Tr_E := Tr_(E/)_Q and N_E := N_(E/)_Q for the trace and norm down to Q. Superscripts on a ring or field carry several meanings, always distinguishable from context:

- the unit group (R×) and the k-fold Cartesian power (R^k for an integer k ≥ 1);
- the fixed field or ring of an automorphism, or of the subgroup ⟨· · · ⟩ generated by several (E^γ, E⟨^(c,τ)⟩, O^γ_E, R^γ_n);
- the (−1)-eigenspace of an involution (E^γ⁼⁻¹, R^γ⁼⁻¹);

n

- the maximal totally real subfield (E⁺).

For X ∈ M_a_×_b(K_n) (the a × b matrices over K_n; we abbreviate M_a := M_a_×_a) write X∗ := X^T where ¯· = c is complex conjugation ζ �→ ζ⁻¹; for x ∈ K_n we set |x|² := x c(x), an element of K⁺ _n. The HAWK parameter sets HAWK-256, HAWK-512, and HAWK-1024 are ℓ ∈{9, 10, 11}, i.e. n ∈{256, 512, 1024}; the names refer to n, as in the specification.

A HAWK secret key is B ∈ SL₂(R_n); the public key is Q = B∗B ∈ GL₂(R_n), which is Hermitian with det Q = 1. Two keys B, B′ are equivalent if B′ = UB for some U ∈ U₂(R_n) := {U ∈ GL₂(R_n): U ∗U = I} (equivalently B′∗B′ = Q). The **key-recovery problem** HAWK-KR(n) (smLIP for the isometry class of R²_n) is: given Q, output any B′ ∈ GL₂(R_n) with B′∗B′ = Q. Any such B′ suffices to forge signatures [HAWK25, §5.1].

### 3.2 The three involutions

Gal(K_n/Q) ∼= (Z/2^ℓ)× ∼= Z/2 × Z/2^ℓ⁻² is non-cyclic for ℓ ≥ 3. Its 2-torsion subgroup has order 4, with three nontrivial commuting involutions:

c: ζ �→ ζ⁻¹, τ: ζ �→−ζ, σ := cτ = τc: ζ �→−ζ⁻¹.

Their fixed fields are K^c_n = K⁺ _n (totally real), K^τ_n = Q(ζ²) = Q(ζ₂ℓ−1) (complex cyclotomic — the field underlying HAWK-(n/2)), and K^σ_n (a CM field of degree n/2, i.e. a totally imaginary quadratic extension of a totally real field). Set F := K⟨^(c,τ)⟩ = K⁺ _n ∩ K^τ_n, totally real of degree n/4.

n

### 3.3 Lattice conventions

For a Euclidean lattice Λ, λ₁(Λ) denotes the length of a shortest nonzero vector, Λ∨ := {w ∈ span(Λ): ⟨w, Λ⟩⊆ Z} the dual lattice, and [Λ] the isometry (LIP) class; between quadratic lattices, ∼= always means isometry, never mere Z-module isomorphism. For s > 0, s · Λ denotes Λ with all lengths scaled by s (equivalently, its Gram matrix scaled by s²). We write A ⊕ B for the orthogonal direct sum of quadratic lattices, and call a lattice hypercubic if it is isometric to a scaling s · Z^m of the integer lattice for some s > 0. Bambury and Nguyen [BN24] call a lattice near-hypercubic when its first minimum is almost as short as the integer lattice’s, the operational hypothesis being λ₁(Λ) λ₁(Λ∨) < 1 − ε for some ε = 1/poly(rank Λ) [BN24, Thm 1]. The term names a broad family, and in this paper it always refers to the specific class arising from HAWK, the lattices

√

√ isometric to a scaling of Z^p ⊕ 2 Z^q (for which λ₁(Λ) λ₁(Λ∨) = 1/ 2, for any p, q ≥ 1 and any scaling).

We equip R_n with the trace form ⟨x, y⟩_K_n := Tr_K_n(x c(y)); the power-of-two trace formula (stated in the proof of Proposition 4.5) makes the power basis (ζ^j) orthogonal for it, with all squared norms equal to n. The block-reduction notation (primitive sublattices, volumes, projected blocks) used by Algorithm 1, §9, and Appendices D–E is set up at the start of Appendix E.

## 4 The τ-Cocycle Lattice

The matrix V_τ := B⁻¹τ(B) measures the failure of the secret basis to be τ- equivariant. Since det B = 1, its determinant (det B)⁻¹τ(det B) equals 1, and applying τ once more gives the cocycle equation V_τ τ(V_τ) = I: V_τ is the Galois 1-cocycle of B for the quadratic extension K_n/K^τ_n. On its own this equation pins down nothing: every A ∈ GL₂(K_n) yields a solution A⁻¹τ(A). Two further constraints, both publicly checkable, cut V_τ down to a shortest vector of a rank-n lattice.

### 4.1 Definition

( _Y₂₂

For Y ∈ M₂(K_n) write adj Y = ₋_Y₂₁

−Y₁₂ )

_Y₁₁, so Y · adj Y = (det Y )I. Define the

τ-cocycle lattice of the public key Q, and the quadratic form on it, as

|  | { |  | } |
| --- | --- | --- | --- |
| Λ⁽^τ⁾ := B | Y ∈ M₂(R_n) : τ(Y ) = adj Y | and Q Y = σ(Y )^T τ(Q) | , |
|  |    (C1) |    (C2) |  |

Q⁽^τ⁾(Y) := Tr_F (det Y ),

where Q is the public Gram matrix and F = K_n⟨^(c,τ)⟩ the totally real field of degree n/4 from §3.2.

Constraint (C1) linearizes the cocycle equation τ(Y) = Y ⁻¹ by replacing Y ⁻¹ with adj Y; constraint (C2) imposes the relation QY = σ(Y )^T τ(Q) between the public Gram matrices Q and τ(Q) with Y as the unknown.

Both constraints are Q-linear in the 4n rational coordinates of Y (with τ and σ acting entrywise): (C1) has constant coefficients and (C2) has coefficients determined by Q and τ(Q), both publicly computable. Hence Λ⁽_B^τ⁾ is the integer kernel of a public linear system, and a Z-basis is computable in polynomial time via Hermite normal form.

The form Q⁽^τ⁾ is Q-valued on Λ⁽^τ⁾

_B: for Y ∈ Λ⁽^τ⁾

_B, (C1) gives τ(det Y) = det(adj Y) = det Y, and taking det of (C2) with det Q = det τ(Q) = 1 gives σ(det Y) = det Y, so det Y ∈ K^τ ⁿ ⁼^K⟨^(c,τ)⟩ = F, hence det Y ∈O_F. (Neither _n∩K^σ _n

constraint alone suffices: (C1) places det Y in K^τ_n, (C2) in K^σ_n.) Shortness is measured with respect to Q⁽^τ⁾ throughout. Explicitly, det Y is quadratic in the 4n rational coordinates of Y, so Q⁽^τ⁾ is a quadratic form in the usual sense; the associated bilinear form is (Y, Y ′) �→ ¹₂Tr_F det(Y +Y ′) − det Y − det Y ′), and the Gram matrices of Λ⁽^τ⁾ used elsewhere are taken with respect to it.

B

### 4.2 The secret cocycle and the secret-basis isometry

**Lemma 4.1.** Let V_τ := B⁻¹τ(B) ∈ SL₂(R_n). Then V_τ ∈ Λ⁽^τ⁾ and det V_τ = 1.

B

Proof. det V_τ = (det B)⁻¹ · τ(det B) = 1. **(C1):** τ(V_τ) = τ(B)⁻¹B = V _τ⁻¹ = adj V_τ (since det V_τ = 1). **(C2):** QV_τ = B∗B · B⁻¹τ(B) = c(B)^T τ(B), and

```
σ(V_τ)^T τ(Q) = [cτ(B⁻¹) · c(B)]^T · τ(B∗B)
            = c(B)^T (cτ)(B)⁻^T · (cτ)(B)^T τ(B)
            = c(B)^T τ(B). □
```

The defining constraints involve Q, so the lattice itself depends on the key; the following (secret) isometry shows that its rank, minimum, and isometry class do not.

**Lemma 4.2.** The map φ_τ: Y �→ BY τ(B)⁻¹ is a Z-linear bijection M₂(R_n) → M₂(R_n) carrying Λ⁽^τ⁾ onto Λ⁽^τ⁾ (the lattice of §4.1 for the trivial key B = I, i.e. Q = I) and preserving det (hence Q⁽^τ⁾).

B

I

Proof. B, τ(B) ∈ SL₂(R_n), so φ_τ is an R_n-bimodule automorphism. For W = φ_τ(Y ): τ(W) = τ(B)τ(Y )B⁻¹, and adj W = adj(τ(B)⁻¹) · adj Y · adj B = τ(B)·adj Y ·B⁻¹ (using adj X = X⁻¹ for X ∈ SL₂ and adj(XY Z) = adj Z·adj Y · adj X). These agree iff (C1) holds for Y. Rewriting (C2) as QY τ(Q)⁻¹ = σ(Y )^T and substituting Q = c(B)^T B, τ(Q)⁻¹ = τ(B)⁻¹(cτ)(B)⁻^T gives: (C2) ⇔ W = σ(W)^T, which is (C2) at Q = I. Finally det W = det B·det Y ·τ(det B)⁻¹ = det Y. □

The attacker does not know φ_τ (it depends on B). Its existence shows that (Λ⁽^τ⁾

_B, Q⁽^τ⁾) and (Λ⁽^τ⁾

_I, Q⁽^τ⁾) are isometric as quadratic Z-lattices, so rank, minimum, shortest-vector count, and isometry class can be read off from the Q = I case.

### 4.3 Rank and explicit parametrization

At B = I the two constraints decouple entrywise, yielding an explicit parametrization and the rank. Write R^σ_n := R_n ∩ K^σ_n for the fixed ring of σ and R_n^τ⁼⁻¹ := {x ∈ R_n: τ(x) = −x} for the (−1)-eigenspace of τ. We call the intersection of R_n with an eigenspace of an involution an eigenlattice.

_I {( b a ) n } **Lemma 4.3.** rank_Z Λ⁽^τ⁾ = n, and Λ⁽^τ⁾ =

B _σ₍_b₎ _τ₍_a₎: a ∈ R^σ_n, b ∈ R^τ⁼⁻¹.

Proof. By Lemma 4.2 it suffices to parametrize Λ⁽_I^τ⁾ = {W ∈ M₂(R_n):

( _a _b )

τ(W) = adj W, W = σ(W)^T }. Writing W = _b′ _a′, constraint (C1) gives τ(a) = a′, τ(b) = −b, τ(b′) = −b′ entrywise, and constraint (C2) gives a = σ(a), a′ = σ(a′), b′ = σ(b). Thus a ∈ R^σ_n is free (n/2 Z-dimensions since [K_n: K^σ_n] = 2) and a′ = τ(a) is determined, consistently since σ(a′) = στ(a) = τσ(a) = a′. Similarly b ∈ R^τ⁼⁻¹ is free (n/2 Z-dimensions, basis {ζ²^j⁺¹: 0 ≤ j < n/2}) and b′ = σ(b) is determined, consistently since τ(b′) = τσ(b) = στ(b) = −σ(b) = −b′. The total rank is n. □

n

This computation is where the hypothesis τ̸ = c is used: for τ = c the composite σ = cτ is the identity, constraint (C2) degenerates, and the analogous lattice has rank 3n/2 (§8.3, Appendix C).

( b a )

We write W(a, b) :=

_σ₍_b₎ _τ₍_a₎ for the general element of Λ⁽^τ⁾

_I, so that Λ⁽^τ⁾ = {W(a, b): a ∈ R^σ_n, b ∈ R^τ⁼⁻¹}. Its determinant a τ(a) − b σ(b) simplifies:

n

I

since σ(a) = a, τ(a) = τσ(a) = c(a) and a τ(a) = |a|²; since τ(b) = −b, σ(b) = cτ(b) = −c(b) and −b σ(b) = |b|². Hence det W(a, b) = |a|² + |b|², with no cross term between a and b.

### 4.4 Positive-definiteness and shortest vectors

**Lemma 4.4.** (i) Q⁽^τ⁾ is positive-definite on Λ⁽^τ⁾

_B; (ii) min_Y_̸₌₀ Q⁽^τ⁾(Y) = n/4,

attained exactly at the 2(n/2 + 1) vectors Y with Y τ(Y) = I (equivalently det Y = 1).

Proof. By Lemma 4.2 work in Λ⁽^τ⁾

_I. By §4.3, det W(a, b) = |a|² + |b|², a sum of two elements of the form x c(x), totally ≥ 0 in F, and = 0 iff W = 0. Therefore Q⁽^τ⁾(W) = Tr_F (|a|² + |b|²) > 0 for W̸ = 0.

By the AM–GM inequality over the [F: Q] = n/4 real embeddings, together with N_F (det W) ∈ Z_≥₁ (nonzero algebraic integer), we have Q⁽^τ⁾(W) ≥ (n/4) N_F (det W)⁴^(/n) ≥ n/4. Equality throughout holds iff det W = 1: equality in the AM–GM forces det W to be constant across the real embeddings of F, and a totally positive constant of integer norm 1 is 1. Conversely every Y with det Y = 1 has Q⁽^τ⁾(Y) = Tr_F (1) = n/4. Hence the minimum is n/4, attained exactly at the Y with det Y = 1, equivalently (since Y · adj Y = (det Y )I and adj Y = τ(Y) by (C1)) at the Y with Y τ(Y) = I.

For the count, a shortest vector is a W(a, b) with |a|² + |b|² = 1, both summands totally non-negative algebraic integers in O_F: if both were nonzero, each would lie in (0, 1) at every real embedding, hence have norm in (0, 1), which is impossible. So one summand vanishes, and the nonzero one of a, b is an algebraic integer all of whose archimedean absolute values equal 1, hence a root of unity by Kronecker’s theorem. Either b = 0 and a is a root of unity of K^σ_n, i.e. a = ±1 (since σ(ζ^k) = ζ^k forces ζ²^k = (−1)^k, i.e. k ∈{0, n}), giving the 2 vectors ±I; or a = 0 and b is a root of unity of K_n with τ(b) = −b, i.e. b ∈{ζ^k: k odd}, giving n vectors. Total 2(n/2 + 1). □

### 4.5 The isometry class

By Lemma 4.2 the isometry class of (Λ⁽^τ⁾

_B, Q⁽^τ⁾) is that of the trivial-key lattice:

**Proposition 4.5.** (Λ⁽^τ⁾

_I, Q⁽^τ⁾) ∼= n/4 Z^(n/)²⁺¹ ⊕ n/2 Z^(n/)²⁻¹.

Proof. By §4.3, Λ⁽^τ⁾ = {W(a, b): a ∈ R^σ_n, b ∈ R^τ⁼⁻¹} with det W(a, b) =

n

I

|a|² + |b|², so the two summands are Q⁽^τ⁾-orthogonal and Q⁽^τ⁾(W(a, b)) = Tr_F (|a|²) + Tr_F (|b|²) = ¹₄⟨a, a⟩_K_n + ¹₄⟨b, b⟩_K_n, where ⟨·, ·⟩_K_n is the trace form of §3.3 and we used |a|², |b|² ∈ F and [K_n: F] = 4. It remains to compute the restriction of ⟨·, ·⟩_K_n to the eigenlattices R^τ⁼⁻¹ = ker(τ +1)|_R_n and R^σ_n = ker(σ−1)|_R_n.

n

By the power-of-two trace formula (Tr_K_n(ζ^m) equals n if m ≡ 0, −n if m ≡ n, else 0, mod 2^ℓ), the power basis (ζ^j)₀_≤_(j\<n) is ⟨·, ·⟩_K_n-orthogonal with all squared norms equal to n: (R_n, ⟨·, ·⟩_K_n) ∼= √n Zⁿ. Every γ ∈ Gal(K_n/Q) is an isometry of this lattice (Tr_K_n(γ(x)γ(y)) = Tr_K_n(γ(xy)) = Tr_K_n(xy)) and maps each ζ^j to ±ζ^j′, i.e. acts on the orthogonal basis by a signed permutation. For an involution the cycles have length 1 or 2, and the ε-eigenlattice (ε = ±1) decomposes orthogonally over the cycles: a basis vector fixed with sign ε contributes itself (squared norm n); a basis vector fixed with sign −ε contributes nothing; a 2-cycle ζ^j �→ sζ^j′ �→ ζ^j contributes the single vector ζ^j + εsζ^j′ (squared norm 2n).

For τ: τ(ζ^j) = (−1)^jζ^j — every basis vector is fixed up to sign, there are no 2-cycles, and the (−1)-eigenlattice is the span of the odd powers: R_n^τ⁼⁻¹ = _j _(odd) Zζ^j ∼= √n Z^(n/)².

For σ: σ(ζ^j) = (−1)^jζ⁻^j = (−1)^j⁺¹ζⁿ⁻^j for 1 ≤ j ≤ n − 1 (using ζ⁻^j = −ζⁿ⁻^j), and σ(1) = 1. The underlying permutation j �→ n − j has two fixed points, j = 0 (sign +1; this is the case σ(1) = 1 treated separately above) and j = n/2 (sign (−1)^(n/)²⁺¹ = −1 since n/2 is even), and n/2 − 1 two-cycles {j, n − j}; on the rank-2 sublattice Zζ^j ⊕ Zζⁿ⁻^j the involution acts by ( ⁰ ^s _s ₀) with s = (−1)^j⁺¹, whose integer fixed vectors are exactly Z(ζ^j + sζⁿ⁻^j). Hence

√

j=1 (

R^σ_n = Z · 1 ⊕ ⨁^(n/)²⁻¹ Z ζ^j + (−1)^j⁺¹ζⁿ⁻^j) ∼= √n Z ⊕ 2n Z^(n/)²⁻¹.

Dividing all squared norms by 4 (n/4 and n/2) and combining the two Q⁽^τ⁾- orthogonal summands gives the claim. The n/2 + 1 short basis vectors (squared norm n/4) are W(1, 0) = I and W(0, ζ^j) for j odd. □

**Corollary 4.6.** After rescaling by 4/n (i.e. 2/√n), the public lattice Λ⁽^τ⁾

B

is in the LIP class [Λ′] [DvW21] of the near-hypercubic lattice

```
          √
Λ′ := Z^p ⊕ 2 Z^q, p := n/2 + 1, q := n/2 − 1, p + q = n.
```

The Gram representative D = diag(I_p, 2I_q) is integral; the dual class is [Z^p ⊕

1

√₂Z^q]. (The integers p, q fixed here are used throughout §5 and Appendix E; they are not to be confused with the odd prime p of §7.)

**Remark 4.7.** The proof of Proposition 4.5 uses Tr_K_n(ζ^m) = 0 for all 0 < |m| < n. For non-power-of-two conductors this fails (e.g., Tr_Q₍_ζ_p₎_/_Q(ζ^m _p) = −1 for

an odd prime p and all m̸ ≡ 0), and the analogous lattice need not be isometric to any a Z^p′ ⊕ b Z^q′, 0 < a < b; see §7.

## 5 Recovering the Key from Λ⁽_B^τ⁾

√ Corollary 4.6 places the rescaled cocycle lattice in the LIP class [Λ′] = [Z^p⊕ 2 Z^q], p = n/2 + 1, q = n/2 − 1. We run Ducas’s two-block reduction [Duc23, Alg. 1] with cut k := p − 1:

|  | The reduction operations are defined in §E.4. | Algorithm 1 Ducas’s two-block reduction [Duc23, Alg. 1] on [Λ′], cut k = p − 1. |
| --- | --- | --- |
| **Require:** |  | integral Gram matrix of a basis B = (b₀, . . . , b_(p+q−1)) of Λ ∈ [Λ′] (this B is |
|  | unrelated to the secret key of §3.1) T |  |
| **Ensure:** | U ∈ GL_(p+q)(Z) with U | (input) U = diag(I_p, 2I_q) up to signed permutation |
| 1: | while vol(B_([0:k−1]))² > 1 do |  |
| 2: |  | dual-SVP reduce B_([0:k]); primal-SVP reduce B_([k:p+q−1]) |
| 3: |  | HKZ-reduce B_([0:k−1]); HKZ-reduce B_([k:p+q−1]); size-reduce B |

Ducas’s progress lemma [Duc23, Lemma 4] fails on [Λ′] (§E.1); Appendix E adapts the product-progress framework of [BN24, Lemma 1, Thm 1] to [Λ′], supplying the no-abort bound (Lemma E.2; see Remark E.5), and proves:

**Theorem 5.1.** On input an integral Gram matrix H of a basis of a lattice in [Λ′], Algorithm 1 terminates after at most p² ln p+p ln 2(p−1) ln max_i ∥b_i∥ +3p

√

iterations (any basis of [Λ′] has max_i ∥b_i∥≥ 2) and outputs U ∈ GL_p₊_q(Z) with U ^T HU = diag(I_p, 2I_q) up to signed permutation, using SVP-oracle calls in dimension ≤ p = n/2 + 1 only.

Proof: Appendix E.

Algorithm 1 returns all 2(n/2 + 1) shortest vectors of Λ⁽^τ⁾

_B. For each, x �→ Y τ(x) is an order-2 automorphism of the public form (R²_n, T) outside the trivial group of [GP25] (Lemma D.1), so the descent of van Gent and Pulles [GP25, Props. 1–2] applies: a short vector of the kernel sublattice M_Y recovers an equivalent key.

Appendix D sharpens the analysis to an unconditional bound: the parity test Y ≡ I (mod 2) selects the two candidates Y = ±V_τ, for which the kernel is exactly √n Zⁿ (Proposition D.2), so one further run of Ducas’s algorithm [Duc23] on it returns the key with SVP-oracle calls in dimension at most n/2 + 1.

## 6 Main Theorem and Security Consequences

**Theorem 6.1.** For every power of two n ≥ 4 there is a deterministic algorithm that, given a HAWK-n public key Q = B∗B with B ∈ SL₂(R_n), outputs B′ ∈ GL₂(R_n) with B′∗B′ = Q, making poly(n) arithmetic operations and poly(n) calls to an exact-SVP oracle in dimension at most n/2 + 1.

Proof.

1. Compute a Z-basis and Gram matrix G⁽^τ⁾ of (Λ⁽^τ⁾

_B, Q⁽^τ⁾) from Q. By Lemma 4.2 and Proposition 4.5, ⁴_nG⁽^τ⁾ is an integral Gram matrix of a lattice in [Λ′].

2. LLL-reduce ⁴_nG⁽^τ⁾ and apply Algorithm 1 (Theorem 5.1): the p output basis vectors of minimal norm, pulled back to M₂(R_n) and taken with both signs, are the 2(n/2 + 1) shortest vectors of Λ⁽^τ⁾

_B. This uses poly(n) × SVP(n/2 + 1).

3. For each of the two Y with Y ≡ I (mod 2) (exactly ±V_τ, by the parity test of Appendix D): compute a Z-basis and T-Gram of M_Y, T(x, y) := Tr_K_n(x∗Qy), by Hermite normal form on the constraint τ(x) = Y ⁻¹x (with Y ⁻¹ = adj Y ∈ M₂(R_n) since det Y = 1); LLL-reduce ¹_n T-Gram and solve Zⁿ-LIP on it via [Duc23], using poly(n) × SVP(n/2 + 1) (Appendix D). For each pair (u₁, u₂) (_n)

from the resulting shortest-vector set with u∗₁Qu₂ = 0 (at most pairs up to sign), test whether B′ := [u₁ u₂]⁻¹ satisfies B′ ∈ GL₂(R_n) and B′∗B′ = Q; output the first such B′.

2

By Proposition D.2, step (3) succeeds for Y = ±V_τ. □

### 6.1 Cost estimates

Table 1 compares the per-call cost of the SVP oracle at the designers’ blocksize β_(key) and at the oracle dimension n/2+1 of Theorem 6.1, under both the Core-SVP heuristic (2⁰.²⁹²^β [BDGL16]) and the gate-count model of Albrecht, Gheorghiu, Postlethwaite, and Schanck [AGPS20]. Asymptotically the improvement is a factor of two in the oracle dimension: β_(key)/n → 1 under the model of [HAWK25, §5.1] while ours is n/2 + 1. With the provable sieve of [ADRS15] as the oracle this gives time 2⁽^(n/)²⁺¹⁾⁺^o⁽ⁿ⁾ unconditionally.

**Table 1.** Cost of one SVP-oracle call. β is the oracle dimension: β_(key) [HAWK25, Table 7] for the spec, n/2 + 1 for the attack. ∗Core-SVP is our conversion 2⁰.²⁹²^β (exponent rounded to the nearest integer); the specification reports blocksizes and AGPS20 gate counts only. AGPS20 gates are the classical list-decoding gate counts of [AGPS20] at sieve dimension β_(eff) = β − d4f(β), with dimensions-for-free [Duc18] computed and rounded as in [HAWK25, §5.3]. †HAWK-256 is a challenge parameter set [HAWK25, §3.2], for which the specification states no gate count (the entry 2⁷⁴ at β_(key) is our computation); §6.2 reports actual recoveries.

|  | n | Spec | β Attack | Spec | Core-SVP∗ Attack | Spec | AGPS20 gates Attack |
| --- | --- | --- | --- | --- | --- | --- | --- |
| HAWK-256† | 256 | 211 | **129** | 2⁶² | 2³⁸ | 2⁷⁴ | 2⁵² |
| HAWK-512 | 512 | 452 | **257** | 2¹³² | 2⁷⁵ | 2¹⁴¹ | 2⁸⁶ |
| HAWK-1024 | 1024 | 940 | **513** | 2²⁷⁴ | 2¹⁵⁰ | 2²⁷⁸ | 2¹⁵⁸ |

The HAWK specification reports total key-recovery costs of 2¹⁵⁰ and 2²⁸⁸ gates for HAWK-512 and HAWK-1024 [HAWK25, §5.3], computed as n · C_(gate)(β_(eff)):

C_(gate) is the AGPS20 gate count of one sieve call [AGPS20], β_(eff) = β_(key)−d4f(β_(key)), and n is the spec’s lower bound on the number of oracle calls in one BKZ tour. Under the same model at our dimension n/2 + 1 (so β_(eff) = 224 and 464 after dimensions-for-free), the per-call costs are 2⁸⁶.⁰ and 2¹⁵⁷.⁸; multiplying by the call count below gives totals of at most 2¹⁰⁸ and 2¹⁸².

The reduction makes O(n² log n) oracle calls in at most three reduction runs: one Algorithm 1 run in step (2) and at most two Zⁿ-LIP runs in step (3), each preceded by LLL. After LLL every basis vector has squared norm at most 2ⁿ, since ∥b_i∥² ≤ 2^D⁻¹λ_i(Λ)² for rank D [LLL82, p. 518] and the successive minima

√

λ_i are key-independent (at most 2 and 1 for steps (2) and (3) respectively, by Propositions 4.5 and D.2). At this input size, the iteration bound of Theorem 5.1 is (n/2+1)² ln(n/2+1) + O(n log n) for step (2), and that of Remark D.3 is (n+1)(n/2+1) ln(n/2+1) + O(n log n) per step-(3) run; each iteration makes two oracle calls, and the terminal HKZ reductions add O(n). The totals come to at most 2²¹.⁹ and 2²⁴.⁰ calls for HAWK-512 and HAWK-1024, with the input basis entering only through a doubly-logarithmic term contributing under 1%.

Only the SVP-oracle calls are priced, on both sides. The polynomial-time arithmetic outside the oracle (HNF, LLL, Gram updates, the parity tests of step (3)) is omitted, as is the non-oracle cost of a BKZ tour in the specification’s count. Neither side prices memory access, the progressivity factor of roughly 2⁵ [SAB22, §5.2.1], or the overheads of [Duc22]; the latter two are explicitly set aside in [HAWK25, §5.3].

A heuristic estimate in the specification’s own methodology goes further: under the GSA-intersect model of Appendix C, progressive BKZ reaches the minimum of the rescaled cocycle lattice — a τ-cocycle, by Lemma 4.4 — at blocksize 205 (HAWK-512) and 432 (HAWK-1024) rather than the proven oracle dimension n/2 + 1, giving heuristic key-recovery costs of about 2⁸⁰.⁸ and 2¹⁴⁶.⁵ gates against the specification’s 2¹⁵⁰ and 2²⁸⁸. The provable totals above are thus conservative by roughly a further 2²⁷ and 2³⁵; Appendix C gives the conversion and its caveats.

### 6.2 Implementation and key recovery for HAWK-256

We implemented the attack as a released end-to-end program [code] and recovered the secret keys of two HAWK-256 public keys generated by the reference key generator [HAWK25]. The implementation follows steps (1)–(3) of Theorem 6.1, replacing the provable LIP solvers with heuristic lattice reduction and taking two shortcuts in step (3); the theorem’s cost bound does not depend on either.

Step (1) constructs the 256 × 256 integer Gram matrix of Λ⁽_B^τ⁾ via an integer Hermite-normal-form kernel computation followed by LLL reduction of the resulting basis.

Step (2) BKZ-reduces this Gram matrix with fpylll to blocksize 44 and runs a progressive BGJ-type sieve [BGJ15], using the AMX implementation of Zhao, Ding, and Yang [ZDY25], to a maximum sieving dimension of 118. The sieve returns two shortest vectors Y, Y ′ of Λ⁽_B^τ⁾ not related by sign. A sieve database contains some shortest vectors long before it provably contains all of them; Remark 6.2 is what makes two enough.

**Remark 6.2 (intertwiner sublattice).** Let Y, Y ′ be shortest vectors of Λ⁽^τ⁾ with Y̸ = ±Y ′ and neither equal to ±V_τ, and set M := Y · adj(Y ′). The rank-n/2 sublattice

B

Λ_a := {X ∈ Λ⁽^τ⁾ _B: MX = Xτ(M)}

is cut out by one further public linear system (its coefficients involve only Q, Y, Y ′), and its two shortest vectors are ±V_τ (proof in Appendix D). The hypothesis that neither sieve output equals ±V_τ is testable by the parity test of Appendix D; when it fails the construction is unnecessary.

The implementation locates ±V_τ directly from Λ_a: it computes an explicit Z-basis of this rank-128 lattice and runs LLL followed by progressive BKZ; blocksize at most 24 sufficed in every run. It then reaches an equivalent key by a τ-tower descent from ℓ = 9 down to ℓ = 3 (Appendix D, after Lemma D.4) in place of the single Zⁿ-LIP solve of step (3); each level re-runs steps (1)–(2) at half the degree, and the resulting rank-128 cocycle lattice at the ℓ = 8 level was solved at BKZ blocksize at most 16, every lower level by LLL alone. We make no provable claim for the tower descent; the provable path remains the single Zⁿ-LIP solve.

Every attempt succeeded. For one of the two keys, two independent runs each produced a solution: distinct but unitarily-equivalent secret keys, both passing the reference implementation’s sign/verify check. A recovery completes within a few hours on a single 96-core Sapphire Rapids server, dominated by the step-(2) sieve. The release is a single-command pipeline with per-stage checkpoints that verifies its output against the HAWK reference implementation as its final step; Appendix A lists the lemma checks and the (heuristic) end-to-end runs at small ℓ. For HAWK-512 the proven oracle dimension is 257; we have not attempted it.

## 7 Scope of the Attack

The attack requires two ingredients: a τ-cocycle lattice (§4), and a half-dimension reduction for its isometry class (§5, Appendix E). The first is settled by:

**Theorem 7.1.** An order-2 Galois element τ̸ = c of Q(ζ_m) — and hence the construction of §4 — exists iff (Z/m)× is non-cyclic, iff m /∈{1, 2, 4, p^k, 2p^k} for p an odd prime.

Proof. §4 requires an order-2 Galois element τ̸ = c; by Lemma B.1 one exists iff (Z/m)× is non-cyclic. □

For the second, Theorem 6.1 is proven only for powers of two, but for every non-cyclic m the cocycle lattice has V_τ as a shortest vector with minimum φ(m)/4 (the proof of Lemma 4.4 uses only τ ² = 1, τ̸ = c), and we expect heuristic lattice reduction to find it at blocksize somewhat below φ(m)/2 (roughly 0.36–0.42 φ(m) at the power-of-two parameter sets under the model of Appendix C) whenever m has a small prime factor: preliminary computations at small parameters for m = 4p and m = 3 · 2^ℓ suggest the cocycle lattice satisfies the hypothesis of

√

[BN24, Thm 1] with the same constant λ₁λ∨₁ → 1/ 2 as the power-of-two case.

Conductors m ∈{p^k, 2p^k} (and the degenerate m ≤ 4) evade the construction. Over those fields the rank-3φ(m)/2 c-cocycle of §8.3 still applies, with blocksize roughly 0.72 β_(key) under the same model (Appendix C).

## 8 Relation to Prior Work

### 8.1 Subfield attacks

The NTRU subfield attack of Albrecht, Bai, and Ducas [ABD16] norms the public key h �→ N_K_n_(/E)(h) to a subfield E; the subring variant of Kirchner and Fouque [KF17] instead restricts the multiplication-by-h matrix to a subring of the same index. Kirchner and Fouque prove a complexity bound [KF17, Thm 7] that depends on the secret width only through n log σ_(sk) (where σ_(sk) is the width of the NTRU secret), a quantity they observe is invariant under subfield descent [KF17, §4.2], so descent gains nothing at non-overstretched parameters. By contrast, the cocycle V_τ of §4 has det V_τ = 1 and Q⁽^τ⁾(V_τ) = n/4 regardless of the key-generation distribution (Lemma 4.4), so the conservation argument has no analogue; the construction of §4 involves neither a modulus nor a subfield descent.

### 8.2 Gentry–Szydlo and quaternion methods

Gentry and Szydlo [GS02, §8] propose extending their algorithm to recover f from a basis of (f) and the relative norm of f over an index-2 subfield only “where the degree-2 extension is complex conjugation”. Every subsequent module-LIP reduction we are aware of — to a relative- or reduced-norm principal-ideal problem [MPPW24; Che25; APvW25], via the symplectic automorphism [LJPW24], or via the Hermitian square-basis oracle of [EP24] — likewise uses no Galois involution other than complex conjugation. The construction of this paper instead uses the involution τ, whose fixed field K^τ_n = Q(ζ₂ℓ−1) is complex cyclotomic; the resulting public lattice has rank n rather than 2n, and the reduction target is SVP in dimension n/2 + 1 rather than a principal-ideal problem.

### 8.3 Comparison with the c-cocycle

Chevignard et al. [Che25, §1] construct a rank-2n lattice from the public key whose shortest vector is the secret (their d is our n); for HAWK it is hypercubic, and they show a single SVP call in dimension 2n breaks the scheme. Replacing τ by c throughout §4 gives a related c-cocycle lattice of rank 3n/2: constraint (C2) degenerates to “QY symmetric” (since σ = c² = id), so it is not the lattice of [Che25], which imposes neither (C1) nor (C2). For τ̸ = c, σ = cτ̸ = id is itself an order-2 automorphism and (C2) is an independent n/2-dimensional restriction; this rank saving is the source of the factor-2 blocksize improvement. The third involution σ gives the same rank n, since the proofs use only τ ² = 1, cτ̸ = 1, [K_n: K^τ_n] = 2, and the power-of-two trace orthogonality, all of which hold with τ ↔ σ. Higher-order Galois elements admit no adj-linearized analogue of (C1), since the linearization of γ(Y) = Y ⁻¹ requires γ² = id; we found no useful replacement.

### 8.4 The reductions of Ducas and of Bambury–Nguyen

Ducas [Duc23] solves Z^d-LIP with polynomially many SVP-oracle calls in dimension ⌊d/2⌋ + 1, by a two-block reduction whose progress lemma [Duc23, Lemma 4] bounds the per-round drop of an integer potential. Bambury and Nguyen [BN24] extend the early-abort form of the reduction to any sublattice of Z^D with λ₁(Λ)λ₁(Λ∨) < 1 − ε, returning one short primal or dual vector at the same oracle dimension. As noted in §5, we run Ducas’s algorithm on the class [Λ′], where his progress lemma fails and Appendix E supplies the replacement; Remark E.5 compares the two routes in detail.

### 8.5 Lattice automorphisms and van Gent–Pulles

Van Gent and Pulles [GP25] show that, given any Z-automorphism of the public form outside the trivial group generated by the roots of unity and the symplectic automorphism of [LJPW24], smLIP reduces to BKZ on a kernel sublattice of half the rank: their Propositions 1–2 construct the kernel and recover the key from a short vector of it, deterministically and in polynomial time, and their Theorem 1 estimates the BKZ cost heuristically. §5 and Appendix D run their descent on the automorphisms x �→ Y τ(x) that the shortest vectors of the cocycle lattice supply (Lemma D.1); Appendix D identifies the kernel exactly as √n Zⁿ, which lets Ducas’s algorithm replace the heuristic BKZ step.

## 9 Discussion and Open Questions

One attempt to halve the oracle dimension again, to n/4 + 1, by running Algorithm 1 at cut ⌊p/2⌋, is blocked: the loop reaches the non-terminal fixed point S = Z⌊^(p/)²⌋ ⊂ Z^p (where vol(S) = 1 and the product-progress quantity of Lemma E.2 equals 1), and for n > 8 the residual back-block LIP still requires SVP(n/2−1) by duality and Corollary E.4. As a generic [Λ′]-LIP problem this would require a

√

gap- 2 Rankin solver below half-dimension, for which no technique is known.

The HAWK instance carries structure a generic member of [Λ′] lacks: Λ⁽_B^τ⁾ is publicly a rank-4 quadratic O_F -lattice (for f ∈O_F, both (C1) and (C2) commute with multiplication by f, and φ_τ(fY) = fφ_τ(Y )), with O_F -valued form det Y. Since F is totally real its only roots of unity are ±1, which appears to rule out the known structured-sieve speedups; we leave open whether this rank-4 module structure admits a solver with SVP-oracle dimension below n/2.

## 10 Acknowledgements and Disclosures

The majority of mathematical discoveries in this paper were AI-assisted. Human author contribution mainly consisted of directing, organizing and verifying AI work. The write-up was partially AI-assisted but was reviewed and edited by the authors.

We thank Thomas Pornin and the rest of the HAWK team for reviewing the work, and especially for feedback on proper attribution for some of our attack’s components — something AI-assisted work makes more difficult.

## References

[ABD16] M. R. Albrecht, S. Bai, and L. Ducas. “A subfield lattice attack on overstretched NTRU assumptions: Cryptanalysis of some FHE and graded encoding schemes”. In: CRYPTO 2016, Part I. Ed. by M. Robshaw and J. Katz. Vol. 9814. LNCS. Springer, 2016, pp. 153–178. url: https://doi.org/10.1007/978-3-662-53018-4_6.

[ADRS15] D. Aggarwal, D. Dadush, O. Regev, and N. Stephens-Davidowitz. “Solving the shortest vector problem in 2ⁿ time using discrete Gaussian sampling”. In: STOC 2015. ACM, 2015, pp. 733–742.

[AGPS20] M. R. Albrecht, V. Gheorghiu, E. W. Postlethwaite, and J. M. Schanck. “Estimating quantum speedups for lattice sieves”. In: ASIACRYPT 2020. Vol. 12492. LNCS. Springer, 2020, pp. 583–613.

[Ala26]

G. Alagic, M. Bros, P. Ciadoux, Q. Dang, T. H. Dang, J. Kelsey, J. Lichtinger, Y.-K. Liu, C. Miller, D. Moody, R. Peralta, R. Perlner, A. Robinson, H. Silberg, D. Smith-Tone, and N. Waller. Status Report on the Second Round of the Additional Digital Signature Schemes for the NIST Post-Quantum Cryptography Standardization Process. NIST Internal Report 8610. NIST, 2026. url: [`https: //doi.org/10.6028/NIST.IR.8610`](https://doi.org/10.6028/NIST.IR.8610).

[APvW25] B. Allombert, A. Pellet-Mary, and W. van Woerden. “Cryptanalysis of rank-2 module-LIP: A single real embedding is all it takes”. In: EUROCRYPT 2025. Vol. 15602. LNCS. Springer, 2025, pp. 184–212. url: https://doi.org/10.1007/978-3-031-91124-8_7.

[BDGL16] A. Becker, L. Ducas, N. Gama, and T. Laarhoven. “New directions in nearest neighbor searching with applications to lattice sieving”. In: SODA 2016. SIAM, 2016, pp. 10–24.

[BGJ15]

A. Becker, N. Gama, and A. Joux. Speeding-up lattice sieving without increasing the memory, using sub-quadratic nearest neighbor search. Cryptology ePrint Archive, Report 2015/522. 2015. url: https://eprint.iacr.org/2015/522.

[BN24]

H. Bambury and P. Q. Nguyen. “Improved provable reduction of NTRU and hypercubic lattices”. In: Post-Quantum Cryptography – PQCrypto 2024. Vol. 14772. LNCS. Springer, 2024, pp. 343–370.

[Che25]

C. Chevignard, G. Mureau, T. Espitau, A. Pellet-Mary, H. Pliatsok, and A. Wallet. A reduction from Hawk to the principal ideal problem in a quaternion algebra. EUROCRYPT 2025. 2025. hawk_recover. `hawk_recover`: attack implementation and lemma-

[code] verification scripts for §6.2. https://github.com/anthropics/cryptography-research-demo.

[DPPvW22] L. Ducas, E. W. Postlethwaite, L. N. Pulles, and W. van Woerden. “HAWK: Module LIP makes lattice signatures fast, compact and simple”. In: Advances in Cryptology – ASIACRYPT 2022, Part IV. Ed. by S. Agrawal and D. Lin. Vol. 13794. LNCS. Springer, 2022, pp. 65–94. url: https://doi.org/10.1007/978-3-031-22972-5_3.

[Duc18]

L. Ducas. “Shortest vector from lattice sieving: a few dimensions for free”. In: EUROCRYPT 2018. Vol. 10820. LNCS. Springer, 2018, pp. 125–145.

[Duc22]

L. Ducas. “Estimating the hidden overheads in the BDGL lattice sieving algorithm”. In: PQCrypto 2022. Springer, 2022, pp. 480–497.

[Duc23]

L. Ducas. “Provable lattice reduction of Zⁿ with blocksize n/2”. In: Des. Codes Cryptogr. 92.4 (2024), pp. 909–916.

[DvW21] L. Ducas and W. van Woerden. On the lattice isomorphism problem, quadratic forms, remarkable lattices, and cryptography. EU-ROCRYPT 2022. 2022.

[EP24]

T. Espitau and H. Pliatsok. On Hermitian decomposition lattices and the module-LIP problem in rank 2. Cryptology ePrint Archive, Report 2024/1148. 2024. url: https://eprint.iacr.org/2024/1148.

[GP25]

D. M. H. van Gent and L. N. Pulles. “HAWK: Having automorphisms weakens key”. In: IACR Communications in Cryptology 2.2 (2025). art. 20. url: https://doi.org/10.62056/a3qjp2w9p.

[GS02]

C. Gentry and M. Szydlo. “Cryptanalysis of the revised NTRU signature scheme”. In: EUROCRYPT 2002. Ed. by L. R. Knudsen. Vol. 2332. LNCS. Springer, 2002, pp. 299–320.

[HAWK25] J. W. Bos, O. Bronchain, L. Ducas, S. Fehr, Y.-H. Huang, T. Pornin, E. W. Postlethwaite, T. Prest, L. N. Pulles, and W. van Woerden. HAWK. Tech. rep. version 1.1, submission to the NIST PQC additional-signatures call. National Institute of Standards and Technology, 2025. url: https://hawk-sign.info.

[KF17]

P. Kirchner and P.-A. Fouque. “Revisiting lattice attacks on overstretched NTRU parameters”. In: EUROCRYPT 2017, Part I. Vol. 10210. LNCS. Springer, 2017, pp. 3–26.

[LJPW24] H. Luo, K. Jiang, Y. Pan, and A. Wang. “Cryptanalysis of rank-2 module-LIP with symplectic automorphisms”. In: ASIACRYPT 2024. Springer, 2024, pp. 359–385.

[LLL82]

A. K. Lenstra, H. W. Lenstra Jr., and L. Lovász. “Factoring poly-nomials with rational coefficients”. In: Math. Ann. 261.4 (1982), pp. 515–534.

[MPPW24] G. Mureau, A. Pellet-Mary, H. Pliatsok, and A. Wallet. Cryptanalysis of rank-2 module-LIP in totally real number fields. EURO-CRYPT 2024. 2024.

[NIST22] NIST. Call for additional digital signature schemes for the post-quantum cryptography standardization process. 2022. url: [`https: //csrc.nist.gov/projects/pqc-dig-sig`](https://csrc.nist.gov/projects/pqc-dig-sig).

[PFH20] T. Prest, P.-A. Fouque, J. Hoffstein, P. Kirchner, V. Lyubashevsky, T. Pornin, T. Ricosset, G. Seiler, W. Whyte, and Z. Zhang. FALCON. Tech. rep. Specification v1.2 (2020-10-01). NIST Post-Quantum Cryptography Standardization Process, 2020. url: https://falcon-sign.info.

[SAB22]

P. Schwabe, R. Avanzi, J. Bos, L. Ducas, E. Kiltz, T. Lepoint, V. Lyubashevsky, J. M. Schanck, G. Seiler, and D. Stehlé. CRYSTALS-Kyber. Tech. rep. v3.02. NIST PQC submission, 2021.

[ZDY25] Z. Zhao, J. Ding, and B.-Y. Yang. “Sieving with streaming memory access”. In: IACR Trans. Cryptogr. Hardw. Embed. Syst. 2025.2 (2025). Software: [`https: / / github. com / zhaoziyu0008 / BGJ - Sieve- AMX`](https://github.com/zhaoziyu0008/BGJ-Sieve-AMX), pp. 362–384. url: https://doi.org/10.46586/tches.v2025.i2.362-384.

## A Computational Verification

The released code [code] is the heuristic implementation of §6.2, not the provable reduction of §5: its SVP stage is progressive BKZ plus a sieve. An accompanying script re-derives the §4 statements exactly on a random key at ℓ ≤ 6: Lemmas 4.1– 4.4 and Proposition 4.5, including the isometry class n/4 Z^(n/)²⁺¹⊕ n/2 Z^(n/)²⁻¹ and the shortest-vector count 2(n/2 + 1) by exact enumeration. End-to-end, the same code recovers keys on synthetic instances at ℓ = 5, 6, 7, 8 in 0.7 s, 1.4 s, 19 s, and 8.6 minutes respectively (single core; BKZ alone reaches the minimum for n ≤ 128), and on HAWK-256 keys at ℓ = 9. Instances at ℓ ≤ 8 are synthetic (a random SL₂(R_n) basis from a reimplemented generator); at ℓ = 9 keys are generated, and every recovered key is checked by a sign/verify round-trip, using the official HAWK submission package [HAWK25].

## B Involutions of (Z/m)×

The following lemma is the group-theoretic input to Theorem 7.1; we include its proof for completeness.

**Lemma B.1.** For m ≥ 1 the following are equivalent: (i) (Z/m)× contains an element of order 2 other than −1; (ii) (Z/m)× is non-cyclic; (iii) m /∈ {1, 2, 4, p^k, 2p^k} for p an odd prime.

Proof. By the Chinese Remainder Theorem, (Z/m)× ∼= _i(Z/p^k^i _i )× over the prime-power factors p^k_i^i of m. Each factor with p_i odd is cyclic (the primitive root theorem) of order p^k_i^i⁻¹(p_i − 1), which is even; (Z/2)× is trivial, (Z/4)× is cyclic of order 2, and (Z/2^k)× ∼= Z/2 × Z/2^k⁻² is non-cyclic for k ≥ 3.

- (iii) ⇒ (i): if m /∈{1, 2, 4, p^k, 2p^k} then either 8 | m, in which case the factor (Z/2^k)× with k ≥ 3 already contains (Z/2)² in its 2-torsion, or the decomposition has at least two factors of even order (this happens when two distinct odd primes divide m, or when one odd prime divides m and 4 | m). When there are at least two even-order factors, the element that reduces to −1 in one of them and to +1 in every other factor has order 2 and differs from −1 in a second even-order factor. Either way the 2-torsion subgroup has order at least 4 and contains an involution other than −1.
- (i) ⇒ (ii): for m > 2 the class of −1 has order 2, so (i) provides two distinct elements of order 2; a cyclic group has at most one. (For m ≤ 2 the group is trivial and (i) is false.)
- (ii) ⇒ (iii): contrapositively, for m ∈{1, 2, 4, p^k, 2p^k} the decomposition has at most one nontrivial factor, which is cyclic. □

## C The 0.72 β_(key) estimate of §7

Throughout this appendix m is the conductor and d₊ := [K⁺ _n: Q] = φ(m)/2

(d₊ = n/2 for the power-of-two parameter sets). The blocksize model is the heuristic GSA-intersect estimate (GSA: Geometric Series Assumption), as used for [HAWK25, Table 8]: an unusually short vector of length ν in a rank-d lattice of volume V is found by progressive BKZ at the smallest β with

```
√
  β/d ν ≤ δ ²^β⁻^d⁻¹ V¹^(/d),
            β
       ( _β _)₁_/₍₂₍_β₋₁₎₎
  δ_β = ₂_(πe)       ,
```

a condition that depends only on d and the gap ln ν − ¹_d ln V; the gap-0 instance is [DPPvW22, eq. (4)].

For every conductor, the c-cocycle parametrization at B = I is W = ^a ^b with a ∈ R_n, b ∈ R^c⁼⁻¹, det W = |a|² + |b|², and Q⁽^c⁾(W) = Tr_K+(det W) =

b c(a)

n

n

¹₂⟨a, a⟩_K_n + ¹₂⟨b, b⟩_K_n (using |a|², |b|² ∈ K⁺ _n and [K_n: K⁺ _n] = 2). As in Lemma 4.4 with K⁺ _n in place of F, the minimum is Tr_K_n+(1) = d₊, attained at the secret cocycle B⁻¹c(B), so ν = d₊.

**Power-of-two conductors.** The key lattice is a scaled Z²ⁿ, gap 0; the model gives β_(key) = 221/457/933, within ±10 of the simulated values 211/452/940 of [HAWK25, Table 7] and within ±1 of [HAWK25, Table 8]. For the c-cocycle lattice, the trace-orthogonal power basis (§3.3) gives (R_n, ⟨·, ·⟩_K_n) = √n Zⁿ, and c acts on that basis as a signed permutation with one fixed point (1), one antifixed point (ζ^(n/)²), and d₊ − 1 sign-2-cycles, giving (R_n^c⁼⁻¹, ⟨·, ·⟩_K_n) =

√

√n Z ⊕ 2n Z^d⁺⁻¹ by the per-cycle accounting of the proof of Proposition 4.5.

I √

Hence Λ⁽^c⁾ ∼= d₊ Z²^d⁺⁺¹ ⊕ 2d₊ Z^d⁺⁻¹, gap ≈−¹₆ ln 2.

**Power-of-two** τ**-cocycle.** The same model applies to the rescaled cocycle

√

lattice of Corollary 4.6, Λ′ = Z^(n/)²⁺¹ ⊕ 2 Z^(n/)²⁻¹: rank d = n, ν = 1, V = 2⁽^(n/)²⁻¹⁾/², so the gap is −^(n/)²⁻¹ ln 2 ≈−¹₄ ln 2. The model then gives blocksizes

2n

92/205/432 at HAWK-256/-512/-1024, that is 0.42–0.46 of the same-model β_(key) above and somewhat below the oracle dimension n/2+1 of Theorem 6.1; the next paragraph converts these into the gate counts quoted in §6.1. The ±10 calibration against the simulated blocksizes is for the key lattice only; a simulator run on the class [Λ′], as was done for the key lattice in [HAWK25, Table 7], would be the proper counterpart.

**Odd-prime-power conductors.** The power basis is not orthogonal, so neither lattice has gap 0. The key-lattice minimum is φ(m): for x ∈ R_n \ {0}, Tr_K_n|x|² = ∑_σ |σ(x)|² ≥ φ(m) |N(x)|²^(/φ)⁽^m⁾ ≥ φ(m) by AM–GM and |N(x)| ≥ 1, with equality iff x is a root of unity. The volumes follow from |disc K_n| and a closed form for det(R_n^c⁼⁻¹, ⟨·, ·⟩_K_n), both checked against exact linear algebra at m ∈{5, 7, 9, 11, 13, 25, 27}.

**Ratio.** Across every conductor we computed, β_c_(-cocycle)/β_(key) ∈ [0.69, 0.73]: 0.71–0.72 at HAWK-512 and HAWK-1024, 0.72–0.73 for odd-prime-power conductors of comparable degree (m = 769, 1153, 3⁷, 5⁵, 2309), and 0.69–0.73 at HAWK-256 depending on whether the denominator is the simulated or same-model β_(key). The ratio 3/4 suggested by the ranks alone is corrected downward chiefly by the 2¹/⁶ volume excess: the cocycle target is relatively shorter in its lattice than the unit vectors are in the key lattice.

**Gate-count conversion for §6.1.** At the power-of-two τ-cocycle blocksizes above (205 for HAWK-512, 432 for HAWK-1024), the recipe of [HAWK25, §5.3] converts as follows: dimensions-for-free d4f(β) = β ln(4/3)/ ln(β/(2πe)), rounded, with β_(eff) lowered to a multiple of 8, gives 176 and 392; the classical list-decoding gate counts of [AGPS20] are 2⁷¹.⁸ and 2¹³⁶.⁵ per call; and multiplying by n for one tour gives the heuristic totals 2⁸⁰.⁸ and 2¹⁴⁶.⁵ quoted in §6.1. Isolating ±V_τ from the shortest vectors (Remark 6.2) is cheaper by the same recipe. The estimate counts only the top-level step-(2) reduction and prices the final descent by the τ-tower of §6.2; the alternative, a direct reduction on the Zⁿ-LIP kernel of step (3), would cost more (2⁸⁵.⁵ and 2¹⁵³.⁶). Each tower level repeats the top-level computation at half the degree and is cheaper by the same recipe (the n = 256 level costs about 2⁵¹, the n = 512 level about 2⁸¹), so the top level dominates the tower. The blocksizes are GSA-intersect estimates rather than the simulated ones behind [HAWK25, Table 7], a difference of about ±10 in β, or ±2.4 bits; memory, the progressivity factor, and the overheads of [Duc22] remain unpriced on both sides, as in §6.1.

## D The Descent as a Strengthened Analysis of van Gent–Pulles

Throughout, Y denotes one of the 2(n/2 + 1) shortest vectors of Λ⁽^τ⁾

_B, so that Y τ(Y) = I and det Y = 1 (Lemma 4.4(ii)), hence Y ⁻¹ = τ(Y ), and Y ∗QY = τ(Q): by (C2), Y ∗QY = Y ∗σ(Y )^T τ(Q), and Y ∗σ(Y )^T = (σ(Y) c(Y ))^T = σ(Y τ(Y ))^T = I using cτ = σ and (C1).

**Lemma D.1.** The map U_Y: R²_n → R²_n, x �→ Y τ(x), is an order-2 automorphism of the quadratic Z-module (R²_n, T), T(x, y) = Tr_K_n(x∗Qy), lying outside the trivial group G_n of [GP25] (generated by the roots of unity and the symplectic automorphism, the latter included after [LJPW24]); and ker(U_Y − 1) = M_Y, ker(U_Y + 1) = M₋_Y.

Proof. Order 2: U ²_Y (x) = Y τ(Y) x = x by the cocycle equation. Isometry: T(U_Y x, U_Y y) = Tr_K_n(τ(x)∗ Y ∗QY τ(y)) = Tr_K_n(τ(x)∗ τ(Q) τ(y)) = Tr_K_n(τ(x∗Qy)) = T(x, y), using Y ∗QY = τ(Q), τ(x)∗ = τ(x∗) (the involutions c and τ commute), and the Galois-invariance of the trace. Exclusion: U_Y is τ-semilinear (U_Y (αx) = τ(α) U_Y (x) for α ∈ R_n), while every element of G_n is R_n- linear and τ̸ = id. Kernels: U_Y x = ±x ⇐⇒ τ(x) = (±Y )⁻¹x ⇐⇒ x ∈M_±_Y, using Y ⁻¹ = τ(Y ). □

In the terminology of [GP25], U_Y lies in the orthogonal group of the public form outside their trivial group, M_±_Y = ker(U_Y ∓1) are the kernel sublattices of [GP25, Prop. 2], and [GP25, Prop. 1] — proved there, deterministic polynomial time — recovers an equivalent key from any sufficiently short kernel vector.

√

[GP25, Lem. 3 and Prop. 2] prove that these kernels are of the form Z^s ⊕ 2 Z^t √

for some s, t ≥ 0 with λ₁ ≤ 2 — enough for the heuristic pricing of [GP25, Thm. 1], but not enough to determine the split (s, t), which differs between Y = ±V_τ and the other candidates. The proofs below identify the kernels exactly — (M_±_V_τ, T) ∼= √n Zⁿ, with the columns of B⁻¹ up to roots of unity as shortest vectors — and this exactness is what admits the provable solver of [Duc23] (Remark D.3) and so upgrades the endgame from the heuristic pricing of [GP25, Thm. 1] to the unconditional accounting of Theorem 6.1.

**Proposition D.2.** Let Y ∈ Λ⁽^τ⁾ be a shortest vector with φ_τ(Y) = ±I. Then:

B

1. M_Y = B⁻¹O² (resp. B⁻¹(ζO_Kτn)² for −I), a Z-lattice of rank n;

```
                K^τ_n
2. (M_Y , T) ∼= √n Zⁿ;
```

3. the shortest vectors of (M_Y, T) are {±B⁻¹ζ²^je_k: 0 ≤ j < n/2, k ∈{1, 2}} (resp. {±B⁻¹ζ²^j⁺¹e_k} in the −I case), where e₁, e₂ is the standard basis of R²_n; any pair (u₁, u₂) from this set with u∗₁Qu₂ = 0 satisfies [u₁ u₂]⁻¹ ∈ U₂(R_n) · B, an equivalent HAWK secret key. (Here [u₁ u₂] is the matrix with columns u₁, u₂.)

Proof. **(1)** For Y = V_τ: τ(x) = V ⁻¹x = τ(B)⁻¹Bx ⇔ τ(Bx) = Bx ⇔ Bx ∈

τ

(K^τ_n)². Intersecting with R²_n and using BR²_n = R²_n (B ∈ SL₂(R_n)) and R_n ∩K^τ_n = O_Kτn: M_Y = B⁻¹O². For Y = −V_τ, τ(Bx) = −Bx gives M_Y = B⁻¹(ζO_Kτn)².

K^τ_n

- (2) For x = B⁻¹y: x∗Qx = y∗(B⁻¹)∗QB⁻¹y = y∗y, so T(x, x′) = Tr_K_n(y∗y′). On the basis {ζ²^je_k: 0 ≤ j < n/2, k ∈{1, 2}} of O²: Tr_K_n(ζ²^jζ²^j′) = n δ_(j,j)′.

K^τ_n

Hence Gram = nI_n. **(3)** The shortest vectors of a lattice in class [Z^m] are its orthogonal Z-basis up to sign, so here {±B⁻¹ζ²^je_k}. For any two of these, (B⁻¹ζ²^je_k)∗Q(B⁻¹ζ²^j′e_k′) = ζ²⁽^j′⁻^j⁾δ_(k,k)′, which vanishes iff k̸ = k′. For such a pair, [u₁ u₂] = B⁻¹M with M a monomial matrix whose nonzero entries are 2n-th roots of unity, hence M ∈ U₂(R_n) and [u₁ u₂]⁻¹ ∈ U₂(R_n) · B. □

**Selecting** ±V_τ**: the parity test.** The other n shortest vectors do not lead to the key: for Y with φ_τ(Y) = W(0, ω), ω = ζ^j with j odd (proof of Lemma 4.4(ii)), the substitution y = Bx of Proposition D.2’s proof turns the defining condition of M_Y into y₂ = −ω⁻¹τ(y₁) with y₁ ∈ R_n free, and T(x, x′) =

√

2 Tr_K_n(y₁y′₁), so (M_Y, T) ∼= 2n Zⁿ, whose shortest vectors carry no orthonormal pair. The two useful candidates are recognized by reduction modulo 2: since τ(ζ^i) = (−1)^iζ^i ≡ ζ^i, the involution τ acts trivially on R_n/2R_n, so τ(B) ≡ B and ±V_τ = ±B⁻¹τ(B) ≡ I (mod 2); whereas any other shortest vector Y = B⁻¹W(0, ω)τ(B) ≡ B⁻¹W(0, ω)B̸ ≡ I (mod 2), because B is invertible modulo 2 (as det B = 1), so conjugation by it is a bijection of M₂(R_n/2R_n) fixing I, and W(0, ω) has zero diagonal. Thus exactly the two candidates ±V_τ satisfy Y ≡ I (mod 2R_n), an O(n)-coefficient check. (The reduction does require the exact shortest vectors: M_Y̸ = 0 iff det Y = 1, so an approximate-SVP output Y ′ with Q⁽^τ⁾(Y ′) > n/4 gives M_Y ′ = {0}.)

**Remark D.3 (improved iteration count for [Duc23]).** The two-bound termination analysis of Theorem 5.1 (in the notation of its proof, §E.4: potential W_t, primal factor α) applies to [Duc23, Alg. 1] on a lattice in [Z^d], d = 2k′ + 1: after the primal step the front block L(B_([0:)_k′_]) is a primitive rank-(k′+1) sublattice of volume W ¹/²α with α ≤ 1 [Duc23, Lemma 3], its dual has covolume (W ¹/²α)⁻¹, and Minkowski’s theorem gives the same re-

t

t

cursion W_t₊₁ ≤ (k′+1) W ¹⁻¹/⁽^k′⁺¹⁾; the basic per-iteration factor is 1 − 1/d

t

[Duc23, Lemma 4]. The iteration count of [Duc23, Thm 2] therefore improves to d 1 + (k′+1) ln(k′+1) + (k′+1) ln 2k′ ln max_i ∥b_i∥ + 3(k′+1) for any input basis, again doubly logarithmic in the input. Applied through the even-rank adjustment Λ �→ Λ ⊕ Z of [Duc23] (the rank-n lattice (M_Y, ¹_nT) becomes the odd rank n + 1), it gives (n+1)(n/2+1) ln(n/2+1) + O(n log n) iterations per descent run under the LLL input bound of §6.1.

**Lemma D.4 (the** τ**-tower step).** Let Y ∈ Λ⁽_B^τ⁾ be a shortest vector with φ_τ(Y) = ±I (so Y τ(Y) = I, det Y = 1, and Y ≡ I (mod 2)), and write K′ := K^τ_n, O′ := O_K′, so that R_n = O′ ⊕ ζO′. Then (i) M_Y is the O′-module generated by the columns of (I + Y )/2 and (I − Y )/(2ζ) (both in M₂(R_n)), and (ii) the alternating O′-bilinear form µ(x, y) := ¹₂Tr_K_n_(/K)′ det[x y] on M_Y is unimodular: µ(f₁, f₂) ∈O′× for every O′-basis (f₁, f₂). Consequently any pair (x, y) ∈M²_Y with µ(x, y) = 1 is a free O′-basis of M_Y.

Proof. (i) The matrices (I + Y )/2 and (I − Y )/(2ζ) are integral because

(_I₊_Y ) ₌ _I₊_Y ⁻¹

Y ≡ I (mod 2) and ζ is a unit. For a ∈O′²: τ ₂ a

₂ a = Y ⁻¹ ^I⁺^Y ₂ a,

and likewise for (I − Y )/(2ζ) using τ(ζ) = −ζ, so both columns lie in M_Y. Conversely, for x ∈M_Y write x = a + ζb with a, b ∈O′²; averaging x = a + ζb with x = Y τ(x) = Y a − ζY b gives x = ^I⁺^Y ^a⁺ ^I⁻^Y

```
        ₂_ζ (ζ²b) with ζ²b ∈O′².
2
```

- (ii) By Proposition D.2(1), M_Y = B⁻¹Ω O′² with Ω = 1 (resp. Ω = ζ for −I). For x = B⁻¹Ωu, y = B⁻¹Ωw with u, w ∈O′², since det B = 1 we get det[x y] = Ω² det[u w] ∈ K′, hence µ(x, y) = Ω² det[u w] (det[x y] is already τ- fixed). For an O′-basis (f₁, f₂) = (B⁻¹Ωu₁, B⁻¹Ωu₂) we have [u₁ u₂] ∈ GL₂(O′), so µ(f₁, f₂) = Ω² det[u₁ u₂] ∈O′×. Finally, µ(x, y) = det(C) µ(f₁, f₂) where C ∈ M₂(O′) expresses (x, y) in the basis; if µ(x, y) = 1 then det C ∈O′× and (x, y) is a basis. □

For the other shortest vectors (the case φ_τ(Y) = W(0, ω), ω = ζ^j, above) the same computation gives µ with values in 2ζ¹⁻^jO′, never a unit — a second reason that only ±V_τ descend.

**The** τ**-tower descent (§6.2).** The implementation replaces the single Zⁿ-LIP solve of step (3) by a descent through the tower of τ-fixed subfields Q(ζ) ⊃ Q(ζ²) ⊃ Q(ζ⁴) ⊃· · ·, i.e. from the conductor exponent ℓ down to 3. Each level computes an O_Kτn-basis of M_V_τ = B⁻¹O²: by (i), the module is generated by the columns of (I + V_τ)/2 and (I − V_τ)/(2ζ), and by (ii), a free basis is any pair (x, y) with µ(x, y) = 1, obtained by a Bézout step in O′ (no class-group computation). The level then Gauss-reduces this basis under the Q-Hermitian form and recurses on the resulting HAWK public key over K^τ_n, re-running steps (1)–(2) there to obtain the next level’s V_τ.

K^τ_n

Proof of Remark 6.2. Recall M := Y adj(Y ′) and Λ_a := {X ∈ Λ⁽^τ⁾

_B: MX =

Xτ(M)} for shortest vectors Y̸ = ±Y ′ of Λ⁽^τ⁾

_B, neither equal to ±V_τ. Transporting by the isometry φ_τ of Lemma 4.2, the condition MX = Xτ(M) becomes NW = Wτ(N) with N = φ_τ(Y) · adj(φ_τ(Y ′)); since φ_τ(Y ), φ_τ(Y ′) are shortest vectors other than ±I, they have the form W(0, b) with b = ζ^k, k odd (§4.3; proof of Lemma 4.4(ii)), so N is diagonal. For W = W(a, b) the diagonal entries of NW − Wτ(N) vanish identically and the off-diagonal entries vanish only for b = 0 (using Y̸ = ±Y ′), so φ_τ(Λ_a) = {W(a, 0): a ∈ R^σ_n}, the summand of Λ⁽^τ⁾

I

containing ±I, whose two shortest vectors are ±I by Proposition 4.5. □

## E Correctness of Block Reduction on [Λ′]

√

This appendix proves that LIP for the class [Λ′] = [Z^p ⊕ 2 Z^q] is solvable with polynomially many calls to exact SVP in dimension p (Theorem 5.1). The algorithm is Ducas’s two-block reduction [Duc23, Alg. 1], run unchanged on [Λ′] — the same primal/dual loop at the same oracle dimension, with only the cut fixed at k := p − 1 for this even-rank class and a final size-reduction made explicit; what is new is the analysis, since Ducas’s integrality and progress lemmas are proved only for Z^d (Lemmas E.1–E.2 replace them, and this appendix re-derives termination and correctness). The missing ingredient is the no-abort product-progress bound for [Λ′]. In outline: the algorithm maintains a basis of the lattice and alternates two SVP-oracle steps on projected blocks of dimension at most p: a primal step that makes the Gram–Schmidt length ∥b⋆_p₋₁∥ as short as possible and a dual step that makes it as long as possible. The squared volume of the first p − 1 basis vectors is a positive integer (Lemma E.1) that each primal-plus-dual round multiplies by a factor at most 1 − 1/p (Lemma E.2), so after O(n² log n) rounds (for polynomially-bounded input) it reaches 1, at which point the front block spans a copy of Z^p⁻¹ and the hidden orthogonal basis can be read off (Theorem 5.1).

**Notation.** A sublattice S of a lattice Λ is primitive if S = span(S) ∩ Λ; vol(S) is its covolume (root-determinant of its Gram), π_U (for a subspace U) is

|  | orthogonal projection onto U, π⊥ |  | _S is orthogonal projection onto span(S)⊥, and for S primitive in Λ one has S∨ = π_(span()_S₎(Λ∨). For a basis B = (b₀, . . . , b_d₋₁) |
| --- | --- | --- | --- |
|  |  |  | (unrelated to the secret key of §3.1) of a lattice L(B), b⋆_i denotes the i-th Gram–Schmidt vector (the star is unrelated to the adjoint ∗) and B_[_i_:_j_] := |
| (π⊥ | _{_b₀_(,...,b)_i₋₁_}(b_i), . . . , π⊥ | _{_b₀_(,...,b)_i₋₁_}(b_j)) the projected block. |  |
|  | Write {e_j}^p⁻¹ |  | _j₌₀ for the standard basis of the Z^p summand (norm 1) and |
| √ |  | √ | √ |
| { | 2f_m}^q⁻¹ _m₌₀ for the | 2 Z^q summand (norm | 2), and R^p, R^q ⊂ R^p⁺^q for the |

spans of the two families; the algorithm is given only the Gram matrix of an arbitrary basis, so this orthogonal basis exists but is hidden, and finding it is the task. Set k := p − 1 for the cut between the two blocks: the cut must satisfy k < p for the front block to be able to terminate as an orthonormal subset of the Z^p summand (and for Lemma E.2’s Case 1 to find a unit vector outside it), and k = p − 1, the largest such cut, keeps both blocks’ SVP dimensions at most p.

### E.1 Block reduction for Z^d and its obstruction

Ducas [Duc23, Thms 1, 2] solves Z^d-LIP with poly(d) SVP calls in dimension ⌊d/2⌋ + 1, via a 2-block slide reduction with invariant vol(B_([0:)_k₋_(1]))² ∈ Z_>₀. Its progress lemma is [Duc23, Lemma 4]: if S ⊂ Z^d is primitive of rank k with vol(S) > 1, then λ₁(π⊥

_S (Z^d)) ≤ 1 − 1/d. This is the per-round drop of the integer potential described above, for the hypercubic class.

√

This lemma is **false** for Λ′: take S = Z^k⁻¹ ⊕ 2 Z ⊂ Λ′ (rank k, vol² = 2 > 1). Then e_k₋₁ ∈ Λ′, e_k₋₁ ⊥ S, ∥e_k₋₁∥ = 1, so λ₁(π⊥

_S (Λ′)) = 1 > 1 − 1/(p + q), so

the lemma fails.

Nor can the input itself be transformed into a hypercubic class: the determinant class in Q×/(Q×)² of a rational quadratic form of even rank is unchanged by rescaling, dualizing, and passing to a commensurable lattice, and for Λ′ that class is 2^q ≡ 2 (q odd) while for every rationally scaled hypercubic lattice it is 1. The fix is to bound the **product** of the primal and dual steps’ contributions. The dual lattice Λ′∨ = Z^p ⊕ √₂Z^q has its short vectors in the q-block — where Λ′ has its long vectors — so when the primal step stalls, the dual step compensates.

1

### E.2 The integrality lemma

**Lemma E.1 (Analogue of [Duc23, Lemma 2]).** For any sublattice S ⊂ Λ′ of rank r ≥ 1: vol(S)² ∈ Z_>₀. If vol(S)² = 1 then S ⊂ Z^p and S ∼= Z^r.

Proof. A Z-basis of S has the form M = ( ^A

_C) with A ∈ Z^p×^r, C ∈ Z^q×^r,

and Gram G_S = M ^T DM = A^T A + 2C^T C ∈ Z^r×^r, so vol(S)² = det G_S ∈ Z_>₀. Suppose det G_S = 1. Reducing mod 2: det(A^T A) ≡ 1 (mod 2), so det(A^T A) is odd, hence A has full rank r and A^T A is positive-definite. The Minkowski determinant inequality det(P +P ′) ≥ det P for P positive-definite and P ′ positive-semidefinite (equivalently det(I +P ⁻¹/²P ′P ⁻¹/²) ≥ 1, since all eigenvalues of the identity plus a positive-semidefinite matrix are ≥ 1) gives det(A^T A) ≤ det G_S = 1. As det(A^T A) ∈ Z_>₀, it equals 1. Then det(I + 2(A^T A)⁻¹/²C^T C(A^T A)⁻¹/²) = 1 with positive-semidefinite inner factor forces C^T C = 0, i.e. C = 0. So S ⊂ Z^p with vol(S) = 1; [Duc23, Lemma 2] applied inside Z^p gives S ∼= Z^r. □

### E.3 The Product Progress Lemma

One primal step and the subsequent dual step of [Duc23, Alg. 1] jointly multiply vol(B_([0:)_k₋_(1])) by the product bounded in the following lemma.

**Lemma E.2.** Let S ⊂ Λ′ be primitive of rank k = p − 1 with vol(S) > 1. Let v be a shortest nonzero vector of π⊥

_S (Λ′), let ˜v ∈ Λ′ be any lift of v, and set S′ := S + Z˜v (primitive of rank p). Then

```
  (      )           √
λ₁ π⊥ _S (Λ′) · λ₁(S′∨) ≤ 1 − 1/p.
```

Proof. S′ is primitive: v is shortest in π⊥

_S (Λ′), hence primitive there. The map π⊥

_S: Λ′ → π⊥

_S (Λ′) is a surjective lattice homomorphism with kernel span(S)∩Λ′ = S (by primitivity of S), so S′ = (π⊥

_S )⁻¹(Zv) and Λ′/S′ ∼= π⊥

_S (Λ′)/Zv is torsion-free. Hence S′∨ = π_(span()_S′₎(Λ′∨).

Case 1: span(S)̸ ⊂ R^p. Since dim span(S) = k < p, some e_j /∈ span(S); then 0̸ = π⊥

_S (e_j) ∈ π⊥ _S (Λ′) with ∥π⊥ _S (e_j)∥≤ 1, so λ₁(π⊥ _S (Λ′)) ≤ 1. As

span(S′) ⊃ span(S) has a vector with nonzero R^q-component, some f_m satisfies π_(span()_S′₎(f_m)̸ = 0. Since √

1

1

₂f_m ∈ Λ′∨, we get 0̸ = √₂π_(span()_S′₎(f_m) ∈ S′∨ with _√1 √

1

norm ≤ √₂. Product ≤ 1 · ₂ ≤ 1 − 1/p for all p ≥ 2.

Case 2: span(S) ⊂ R^p. Then S ⊂ Λ′ ∩ R^p = Z^p, and S is primitive in Z^p. [Duc23, Lemma 4] (applied inside Z^p at rank k < p, vol > 1) gives λ₁(π⊥

_S (Z^p)) ≤ 1 − 1/p, and π⊥

_S (Z^p) ⊂ π⊥

_S (Λ′) transfers the bound. For the dual factor: the

√

p + q vectors {e_j} ∪{ ¹₂f_m} ⊂ Λ′∨ span R^p⁺^q and each has norm ≤ 1, so at least one projects nonzero onto the p-dimensional span(S′); that projection witnesses λ₁(S′∨) ≤ 1. Product ≤ 1 − 1/p · 1. □

√ **Remark E.3.** In Case 1 the hypothesis vol(S) > 1 is not used; the 2-

structure supplies the progress. In Case 2 it is used where [Duc23, Lemma 4] needs it. The counterexample from §E.1 falls under Case 1, where the dual step supplies the factor √₂.

1

### E.4 Termination and correctness of Algorithm 1

In Algorithm 1, primal-SVP reduction of a projected block inserts a shortest vector of that block at its first position, so that the primal step sets ∥b⋆_k∥ = λ₁(π⊥

_{_b₀_(,...,b)_k₋₁_}(Λ)). Dual-SVP reduction of B_([0:)_k_] applies a unimodular transform to the first k + 1 basis vectors making ∥b⋆_k∥ as large as possible, namely 1/λ₁(L(B_([0:)_k_])∨) [Duc23]. Size reduction translates each basis vector by integer multiples of the preceding ones so that every Gram–Schmidt coefficient µ_(ij) := ⟨b_i, b⋆_j⟩/∥b⋆_j∥² satisfies |µ_(ij)| ≤ ₂. HKZ (Hermite–Korkine–Zolotarev) reduction of a block size-reduces it and SVP-reduces it and, re-cursively, each of its projected sub-blocks. All SVP calls are in dimension ≤ max(k + 1, p + q − k) = max(p, q + 1) = p = n/2 + 1. The algorithm reads and updates only the Gram matrix of B; “outputting a basis” means outputting the unimodular transform from the input basis to it.

1

Proof of Theorem 5.1. **Termination.** By Lemma E.1, W_t := vol(B_([0:)_k₋_(1]))² ∈ Z_>₀ throughout. Let S_t := L(B_([0:)_k₋_(1])) after iteration t’s dual step; S_t is primitive in Λ′ (as the lattice generated by the first k vectors of a Z-basis). We account for the drop in the potential W_t across the primal step of iteration t and the dual step of iteration t+1. The primal step sets ∥b⋆_k∥ = λ₁(π⊥

_S_t(Λ′)) =: α and L(B_([0:)_k_]) =: S′_t

with vol(S′_t) = W 1/²α. The next dual step sets ∥b⋆_k∥ = 1/λ₁(S′∨ _t) =: 1/γ, so

t

W ¹/² _t₊₁ = vol(S′_t) · γ = W 1/² · αγ. If W_t > 1, Lemma E.2 gives αγ ≤ 1 − 1/p, so W_t₊₁ ≤ (1 − 1/p)W_t. From W₀ ≤ (max_i ∥b_i∥)²^k: at most 2pk ln max_i ∥b_i∥ iterations.

t

The dependence on the input basis can be reduced to a doubly logarithmic one. The argument has two phases: first, a recursion proved next brings ln W_t to at most 1 + p ln p; then the factor 1 − 1/p of Lemma E.2 brings the potential to 1. In every iteration we additionally have W_t₊₁ ≤ p W _t¹⁻¹^(/p). The primal step’s contribution satisfies α ≤ 1: since dim span(S_t) = k < p, some e_j lies outside span(S_t) and projects to a nonzero vector of π⊥

_S_t(Λ′) of norm at most 1. For the dual step, S′∨ is a lattice of rank p and covolume 1/vol(S′_t) = (W 1/²α)⁻¹. The closed cube of side 2 covol(S′∨ _t )¹^(/p) has volume 2^p covol(S′∨ _t ), so by Minkowski’s convex-body theorem it contains a nonzero point of S′∨ _t, of Euclidean norm at most √p covol(S′∨ _t )¹^(/p). This gives γ² = λ₁(S′∨ _t )² ≤ p (W 1/²α)⁻²^(/p). Hence

t t

t

W_t₊₁ = W_t(αγ)² ≤ p α²⁽¹⁻¹^(/p)⁾W ¹⁻¹^(/p) ≤ p W ¹⁻¹^(/p). Writing v_t := ln W_t, this reads v_t₊₁ ≤ ln p+(1−1/p) v_t. Hence v_t ≤ (1−1/p)^tv₀+p ln p, and v_t ≤ 1+p ln p within ⌈p ln v₀⌉ iterations. The factor 1 − 1/p of Lemma E.2 then brings the integer potential to 1 within p (1 + p ln p) further iterations. With v₀ = ln W₀ ≤ 2k ln max_i ∥b_i∥ this gives the bound stated in the theorem (the +3p there absorbs the ceiling and the unpaired first dual step).

t t

**Correctness.** At termination vol(B_([0:)_k₋_(1]))² = 1, so by Lemma E.1 the front block S := L(B_([0:)_k₋_(1])) is a rank-k sublattice of Z^p with an orthonormal basis; since the only vectors of Z^p of norm 1 are the ±e_j, S is the span of k of the p unit vectors. The final step HKZ-reduces the blocks B_([0:)_k₋_(1]) (rank k) and B_[_k_:_p₊_q₋_(1]) (rank q + 1) and size-reduces the full basis, using SVP calls in dimension at most max(k, q + 1) = n/2 < p.

For the front block: in an HKZ-reduced basis of S every Gram–Schmidt vector is a unit vector ±e_j of Z^p (inductively: the first basis vector is a norm-1 vector of S ⊆ Z^p, hence some ±e_j; projecting S orthogonally to it leaves the span of the remaining unit vectors, whose norm-1 vectors are again ±e_j); the size-reduction coefficients µ_(ij) = ⟨b_i, b⋆_j⟩/∥b⋆_j∥² = ⟨b_i, ±e_j⟩ are integers, hence are reduced to 0; the front block becomes an orthonormal set of k unit vectors.

√

√

For the back block: π⊥

_S (Λ′) = Z^p⁻^k ⊕ 2 Z^q = Z ⊕ 2 Z^q. Its shortest vector is the remaining unit vector, unique up to sign (everything outside Ze has norm

√

≥ 2), so the first HKZ vector of the back block is ±e; the projection orthogonal

√

to it is 2 Z^q, whose HKZ basis is its orthogonal basis by the same argument as √

for the front block (scaled by 2). Size reduction again clears the cross terms:

against a unit vector b⋆_j = ±e the coefficient is an integer, and against a vector

√

√

b⋆_j = ± 2f the coefficient is ⟨b_i, 2f⟩/2 ∈ (2Z)/2 = Z. The output basis is √

√

therefore the hidden orthogonal basis (e₀,..., e_p₋₁, 2f₀,..., 2f_q₋₁) of Λ′ up to signed permutation. (These terminal HKZ reductions use SVP dimension n/2 rather than the ⌊n/4⌋ + 1 that a recursive half-dimension LIP solve would give; the main loop already requires dimension p = n/2 + 1, so the theorem’s bound is unaffected, and plain HKZ is also how [Duc23, Alg. 1] finishes for Z^d.) □

**Corollary E.4.** [Z^p ⊕ √s Z^q]-LIP ≤_(det) poly(p) × SVP(p) (deterministic reduction) for any integer s ≥ 2 and p > q ≥ 0. (Replace “mod 2” by “mod s” in Lemma E.1; Lemma E.2 Case 1 gives product ≤ 1/√s ≤ 1 − 1/p for p ≥ 2; Case 2 is unchanged.)

**Remark E.5 (relation to [BN24]).** Bambury–Nguyen [BN24, Thm 1] prove that for any rank-d lattice Λ ⊆ Z^d′ with λ₁(Λ)λ₁(Λ∨) < 1 − ε, a nonzero vector of norm ≤ λ₁(Λ) in Λ or one of norm ≤ λ₁(Λ∨) in Λ∨ can be found with polynomially many SVP calls in dimension ⌊d/2⌋ + 1, terminating as soon as one is found; their Theorem 4 returns a full orthogonal basis of Λ ∼= Z^d with a γ-approximate oracle for any γ < 2 − 2/d. The class [Λ′] satisfies the hypothesis

√

of their Theorem 1 with λ₁(Λ′)λ₁(Λ′∨) = 1/ 2, and Theorem 5.1 can be read as a near-hypercubic instance of their framework that returns all shortest vectors. The analysis here builds on theirs: [BN24, Lemma 1] expresses the per-round volume drop as the product of the primal and dual steps’ contributions, and their Theorem 1 bounds that product by λ₁(Λ)λ₁(Λ∨) while neither half-block contains a shortest vector. Lemma E.2 bounds the same product under vol(S) > 1 alone, using the structure of [Λ′], so that the loop runs until the front-block volume reaches 1, where all shortest vectors can be read off (the direct analogue of [Duc23, Lemma 4] fails for Λ′, §E.1). An alternative route iterates [BN24, Thm 1], removing each found primal or dual shortest vector and recursing; the residual

√

lattices remain of the form Z^p′ ⊕ 2 Z^q′ until q′ = 0, where the hypercubic solver of [Duc23] applies. We organize the argument as a single termination bound.

## F Falcon and NTRU-Type Schemes Are Not Affected

Falcon [PFH20] uses the same field K_n = Q(ζ₂ℓ), so τ exists. However, the τ-cocycle construction does not transfer, for two independent structural reasons. Throughout this section we use Falcon’s standard notation: q denotes the NTRU modulus (not the integer q = n/2 − 1 of Corollary 4.6), f, g, F, G denote the four ring elements of Falcon’s secret basis (unrelated to the field F of §§3–4), and σ_(sk) is the Gaussian width of the NTRU secret.

- (i) **No public Hermitian Gram.** Falcon publishes h = gf ⁻¹ mod q ∈ R_n/q [PFH20, eq. (3.17)], not the Gram of the secret basis B. Two secret keys with the same h have different Grams (they differ by left-multiplication by an element of GL₂(R_n) that need not be unitary), so constraint (C2) of §4.1 — which has coefficients depending on the Gram matrix — is not a function of the public key. Without (C2), the lattice of matrices satisfying (C1) alone has rank 2n, not n, and offers no advantage.
- (ii) det B = q̸ = 1. Lemma 4.2’s integral isometry requires B ∈ SL₂(R_n), and Lemma 4.4’s minimum n/4 requires det V_τ = 1. Falcon’s secret basis is B = ^g ⁻^f [PFH20, eq. (2.2)], and the NTRU equation fG − gF = q [PFH20,

G −F

eq. (3.15)] is det B = q /∈ R× _n; the resulting cocycle qB⁻¹τ(B) has determinant q² and Q⁽^τ⁾-value q² ·n/4, above the Gaussian heuristic (the expected first minimum of a random lattice of the same volume) of any publicly derived q-ary lattice (one containing q M₂(R_n)) — a worse target than (f, g) ∈ Λ_h := {(u, v) ∈ R²_n: uh ≡ v mod q} directly.

More generally, consider any polynomial in the entries of B and their Galois conjugates whose norm is independent of σ_(sk). Each monomial mixes short factors (f, g, of size ∼ σ_(sk)) with long ones (the completion F, G, of size ∼ q/σ_(sk)); for the product to be σ_(sk)-independent the two must balance, and any non-constant balanced monomial has norm ≥ Θ(q). Reason (i) and this scale-imbalance argument apply to any NTRU-type scheme, not only to Falcon. The distribution-independent minimum of Lemma 4.4 is possible for HAWK because all four entries of B have the same scale. To the best of our effort, none of the related side-constructions — descent via N_K_n_(/K)τn or N_K_n_(/F), or the LIP reduction of Corollary E.4 applied to q-ary lattices — helps against Falcon: each either reduces to the standard subfield attacks [ABD16; KF17] or has no Falcon instance.
