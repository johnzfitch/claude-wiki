---
title: "NP-Hardness of Approximating the Closest Vector Problem within a Polynomial Factor"
source_url: https://www-cdn.anthropic.com/files/4zrzovbb/website/e2cdf9dad157f298842a1224779ac0a8999e1da5.pdf
description: "PDF, 18 pages"
---

# NP-Hardness of Approximating the Closest Vector Problem within a Polynomial Factor

**Abstract**

We prove that there is an absolute constant c′ > 0 (one may take c′ = 1.8 × 10⁻⁵) such that the promise problem GapCVP_n_c′ is NP-hard under deterministic polynomial-time Karp reductions: given a basis B ∈ Qⁿ×ⁿ of a full-rank lattice L ⊂ Rⁿ and a target t ∈ Qⁿ, it is NP-hard to distinguish dist₂(t, L) ≤ 1 from dist₂(t, L) > n^c′. The proof is a direct algebraic reduction from 3SAT through a Reed–Muller consistency lattice. All lemmas are stated and proved in full; external citations are to: the Cook–Levin theorem, Bertrand’s postulate, the Delsarte–Goethals–MacWilliams duality for generalized Reed–Muller codes, the explicit Lang–Weil bounds of Cafure–Matera, the elementary point bound for affine varieties, and polynomial-time Hermite normal form computation.

**Theorem.** With c′ := 1.8×10⁻⁵, the promise problem GapCVP_n_c′ is NP-hard under deterministic polynomial-time Karp reductions.

## 1 Definitions, conventions, parameters

### 1.1 Lattices and the promise problem

A lattice L ⊂ Rⁿ is the set of integer combinations of a basis B = (b₁,..., b_n) of Rⁿ; we write dist₂(t, L) := min_v_∈_L ∥t − v∥₂ (the minimum is attained). For a function γ = γ(n) ≥ 1, the promise problem GapCVP_γ has instances (B, t) with B ∈ Qⁿ×ⁿ nonsingular and t ∈ Qⁿ; YES instances satisfy dist₂(t, L(B)) ≤ 1, NO instances satisfy dist₂(t, L(B)) > γ(n). A promise problem Π is NP-hard under deterministic Karp reductions if for every language Λ ∈ NP there is a deterministic polynomial-time computable map taking instances of Λ to instances of Π, mapping members to YES instances and non-members to NO instances. By the Cook–Levin theorem it suffices to reduce from 3SAT.

**Theorem 1.1** (Main). With c′ := 1.8 × 10⁻⁵, GapCVP_n_c′ is NP-hard under deterministic polynomial-time Karp reductions.

### 1.2 Measures, tables, codes, lattices of encodings

Fix a prime q. For a finite set Σ, Z[Σ] denotes the free abelian group with basis (e_v)_v_∈_Σ; its elements are called integer measures on Σ. For µ = ∑_v µ_ve_v we write aug µ := ∑_v µ_v, ∥µ∥²₂ := _v µ²_v and ∥µ∥₁ := ∑_v |µ_v|. A map ϕ: Σ → Σ′ induces the pushforward ϕ_∗: Z[Σ] → Z[Σ′],

e_v �→ e_ϕ₍_v₎. For Σ = F^J_q, marg_ȷ denotes the pushforward along **v** �→ v_ȷ. We write ¯µ := µ mod q and use the convention 0⁰ := 1.

A table on a finite domain X with J slots is a map F: X → Z[F^J_q ]; its coordinates are F(x)_v ∈ Z. A code C ⊆ (F^J_q )^X is an F_q-linear space of J-tuples of functions. For c ∈ C, Enc(c) is the table Enc(c)(x) := e_c₍_x₎, and

L(C) := Z-span{Enc(c): c ∈ C} ⊆ Z^X×^F^Jq.

With P := q²⁰⁰⁰, we say that a table F is C-structured if F ∈L(C) + P Z^X×^F^Jq.

RM(m₀, e) denotes the space of polynomials in F_q[x₁,..., x_m₀] of total degree ≤ e (identified with their evaluation tables on F^m_q⁰ when convenient). A code on X = F^m⁰ has coordinate degree

q

≤ ¯d if every slot function of every codeword is the evaluation of a polynomial of total degree ≤ ¯d.

Two standard facts will be used throughout.

**Lemma 1.2** (Schwartz–Zippel and reduced evaluation). (i) A nonzero f ∈ F_q[x₁,..., x_m₀] of total degree D has at most Dq^m⁰⁻¹ zeros in F^m⁰ _q.

- (ii) A nonzero polynomial all of whose individual degrees are ≤ q − 1 (in particular, any nonzero polynomial of total degree < q) does not vanish identically on F^m⁰ _q; consequently two polynomials of total degree < q defining the same function are equal.

Proof. (i) Induction on m₀ via the leading variable. (ii) The evaluation map is injective on the span of the monomials with individual degrees ≤ q −1 (dimension count q^m⁰ against q^m⁰ points, triangularity via interpolation; alternatively, induction on m₀).

### 1.3 Parameters

The input is a 3CNF formula φ with N variables and at least one clause (clauses are ordered triples of literals; formulas with no clause, or with N < N₀ below, are handled trivially in §2.6). We fix:

- m := 8, m′ := 3m + 3 = 27; h := ⌈N¹^(/m)⌉; d := 60h;
- q := the least prime ≥ d⁴⁰; by Bertrand’s postulate d⁴⁰ ≤ q < 2d⁴⁰, so h ≤ q¹/⁴⁰ and q ≥ h⁴⁰ ≥ N⁵;
- N₀ := 2²·¹⁰⁴, so that N ≥ N₀ implies q ≥ N⁵ ≥ 2¹⁰⁵; in particular every explicit constant ≤ 2¹⁰⁰ appearing below is ≤ q⁰.⁰⁰¹ (the “absorption rule”, used silently in the ledger of §12.1);
- H := {0, 1, 2,..., h − 1} ⊂ F_q (residues; {0, 1} ⊆ H, |H| = h ≥ 2);
- c := 10⁻³, c₃ := 10⁻²; g² := 16q²^c;
- witness degrees d₃ := m′h + 3(d + 1) + d = 267h + 3 and d₆ := 2d + mh = 128h;
- penalty weight W := q¹⁰⁰⁰, padding scale P := q²⁰⁰⁰;
- windows L₁ := ⌈q⁰.¹⁵⌉, L₂ := ⌊q⁰.³⌋.

The variables of φ are identified with distinct points of H^m via a fixed injection ι_(var) (base-h digits; h^m ≥ N). A clause C = (ℓ₁, ℓ₂, ℓ₃) with ℓ_ι = (v_ι, b_ι) (b_ι = 1 iff the literal is negated) is encoded as

```
         (                                                )
w(C) := ι_(var)(v₁), ι_(var)(v₂), ι_(var)(v₃), 1 − b₁, 1 − b₂, 1 − b₃ ∈ H^m′.
```

We write points of F^m′ as w = (y₁, y₂, y₃, s) with y_ι ∈ F^m _q, s = (s₁, s₂, s₃) ∈ F³_q, and put π_ι(w) := y_ι. For a Boolean assignment α, the literal ℓ_ι of C is true iff α(v_ι) = s_ι, where s_ι = 1−b_ι is the ι-th s-coordinate of w(C). Let ˆϕ: H^m′ →{0, 1} be the indicator of {w(C): C ∈ φ} and let ˆΦ ∈ F_q[w] be its unique extension with all individual degrees < h (Lemma 3.1); then ˆΦ̸ = 0 and deg ˆΦ ≤ m′(h − 1). Finally we set Z_κ(w) := ∏_η_∈_H(w_κ − η) (degree h, vanishing on {w_κ ∈ H}); on F^m _q we use the same notation Z_κ(x), κ ≤ m.

q

## 2 The construction

### 2.1 Layers

A layer is a quadruple τ = (X_τ, J_τ, C_τ, σ_τ) consisting of a domain, a slot number, a code and an integer scaling. We use exactly four layers (numbered 1, 2, 3, 6):

| τ | X_τ | J_τ | C_τ | ¯d_τ | σ_τ |
| --- | --- | --- | --- | --- | --- |
| 1 (A-layer) 2 (triple) 3 (clause witness) 6 (Bool. witness) | F^m q F^(m′) q F^(m′) q F^m q | 1 3 m′ m | {A : A ∈ RM(m, d)} {(Aπ₁, Aπ₂, Aπ₃) : A ∈ RM(m, d)} {(B₁, . . . , B_m′) : B_κ ∈ RM(m′, d₃)} {(B₁, . . . , B_m) : B_κ ∈ RM(m, d₆)} | d d d₃ d₆ | q²⁶ ⌈q^(33/2)⌉ ⌈q^(33/2)⌉ q²⁶ |

Here ¯d_τ is the coordinate degree of C_τ. With dim_τ := dim X_τ we have σ²_τq^(dim)^τ ∈ [q⁶⁰, 4q⁶⁰] for each τ, hence

```
       ∑
∆²_φ := σ²_τ q^(dim)^τ ∈ [4q⁶⁰, 16q⁶⁰], ∆_φ ≤ 4q³⁰.              (2.1)
        τ
```

### 2.2 Penalties

Each penalty is a Z-linear form ℓ_ρ on the joint table vector (F₁, F₂, F₃, F₆) with coefficients in {0, ±1}, together with a target value β_ρ ∈{0, 1}. The rows are:

**(P0)** for each τ and each x ∈ X_τ: aug F_τ(x) = 1.

| (P1) for each w ∈ F^m′ _q , ι ∈{1, 2, 3} and u ∈ F_q: | ( | ) marg_ι F₂(w) _u − | ( ) F₁(π_ιw) _u = 0, i.e. the |
| --- | --- | --- | --- |
| measure equality marg_ι F₂(w) = F₁(π_ιw). |  |  |  |
| ( ) ( |  | ) |  |

**(P4)** for each w and u ∈ F_q: (Θ_w)_∗F₂(w) _u − (Ξ_w)_∗F₃(w) _u = 0, where

```
             3                    m′
            ∏                    ∑
Θ_w(v) := ˆΦ(w) (v_ι − s_ι), Ξ_w(u) := Z_κ(w) u_κ.
            ι=1                  κ=1
          (      ) (           )
```

**(P6)** for each x ∈ F^m

```
             _q and u ∈ F_q: θ_∗F₁(x) _u − (Ξ^m _x )_∗F₆(x) _u = 0, where θ(v) := v² − v and
Ξ^m _x (u) := ∑^m _κ₌₁ Z_κ(x)u_κ.
```

Each row touches at most 2q^m′ table entries (with coefficients ±1). The number of rows is 2q⁸ + 2q²⁷ (P0) + 3q²⁸ (P1) + q²⁸ (P4) + q⁹ (P6).

### 2.3 Coordinates, lattice, target

The coordinate set is I = I_(mass) ⊔I_(pen): one mass coordinate per triple (τ, x, **v**) and one penalty coordinate per row ρ. In total,

```
D_(tot) = q⁹ + q³⁰ + q⁵⁴ + q¹⁶ + 2q⁸ + 2q²⁷ + 3q²⁸ + q²⁸ + q⁹ ≤ 2q⁵⁴ ≤ q⁵⁵. (2.2)

```

mass penalty

For a table u supported on layer τ define the vector Γ_τ(u) ∈ Z^I: the mass coordinates of layer τ carry σ_τu, the other mass coordinates carry 0, and penalty coordinate ρ carries Wℓ_ρ(u). The lattice L is generated by:

1. Γ_τ(b) for every vector b in the basis of L(C_τ) provided by Lemma 2.1, for each τ;
2. padding: σ_τ₍_i₎P e_i for every mass coordinate i (of layer τ(i)), and P e_ρ for every penalty coordinate ρ.

The target t⋆ ∈ Z^I is 0 on all mass coordinates and Wβ_ρ on penalty coordinate ρ (so W on P0 rows and 0 on P1/P4/P6 rows). By the padding, L has full rank n = D_(tot).

Every v ∈ L has the form

v = Γ_τ(u_τ) + P · (padding part), u_τ ∈L(C_τ),

τ

(2.3)

and its mass coordinates read σ_τF_τ(x)_v with F_τ := u_τ + Pµ⁽^τ⁾ for integer tables µ⁽^τ⁾, while penalty coordinate ρ reads Wℓ_ρ(F) + Pν_ρ for some ν_ρ ∈ Z (one absorbs W P ℓ_ρ(µ⁽·⁾) into Pν_ρ; note P | WP). In particular, **each** F_τ **is** C_τ**-structured**.

**Lemma 2.1** (Explicit bases). Given an F_q-basis c₁,..., c_k of a code C on X (q prime), a Z- basis of L(C), with entries of bit-size polynomial in |X|q^J, is computable in time polynomial in |X|q^Jk.

Proof. For 0 ≤ i ≤ k let C⁽^i⁾ := span(c₁,..., c_i). Let σ^j_i (0 ≤ j ≤ q − 1) be the coordinate permutation of Z^X×^F^J^q given by (σ^j_i u)_(x,)_v := u_(x,)_v₋_(jc)_i₍_x₎; then σ^j_i Enc(c) = Enc(c + jc_i). Since q is prime, every c′ ∈ C⁽^i⁾ equals c + jc_i with c ∈ C⁽^i⁻¹⁾ and j ∈{0,..., q − 1}; conversely all such elements lie in C⁽^i⁾. Hence

```
         q−1
         ∑
L(C⁽^i⁾) = σ^j_i L(C⁽^i⁻¹⁾).
         j=0
```

Starting from the basis {Enc(0)} of L(C⁽⁰⁾), iterate: given a basis B_i₋₁ (of size ≤|X|q^J), the set {σ^j_i b: b ∈ B_i₋₁, 0 ≤ j < q} (q|B_i₋₁| vectors) generates L(C⁽^i⁾); compute the Hermite normal form of the stacked matrix to obtain B_i. Polynomial running time and bit-sizes follow from polynomial-time HNF algorithms (Kannan–Bachem; entry bounds via Hadamard).

**Lemma 2.2** (Restrictions; plane membership is automatic). Let Y ⊆ X and let C|_Y denote the restricted code. Restriction of tables maps L(C) into L(C|_Y) and PZ^X×· into PZ^Y ×·. Hence a C-structured table restricts, on every affine plane Π ⊂ X = F^m⁰ _q, to a C|_Π-structured table. Likewise, any pushforward applied pointwise (marginals, ϕ_∗ with ϕ depending on the point) maps Enc(c) to Enc of the image codeword and hence maps structured tables to structured tables for the image code. The same holds for domain-extended families of pointwise pushforwards: if (ϕ_z)_z_∈_Z is a family of maps F^J_q → F^J′ and F is C-structured on X, then ˜F(x, z) := (ϕ_z)_∗F(x)

q

is ˜C-structured on X ×Z for ˜C := {(x, z) �→ ϕ_z(c(x)): c ∈ C} (an F_q-linear code whenever each ϕ_z is linear on values).

Proof. Immediate from Enc(c)|_Y = Enc(c|_Y) and (ϕ_z)_∗ Enc(c)(x) = e_ϕ_z₍_c₍_x₎₎ (so the family map sends Enc(c) to Enc of the image codeword on X ×Z), together with the Z-linearity of all maps involved (the PZ parts are preserved since pushforwards have integer matrices).

### 2.4 Output instance

The reduction computes all generators and the target exactly (evaluating ˆΦ by Lagrange interpolation over H), stacks the generators, computes a basis B₀ of L by HNF, computes the integer ∆²_φ and the rational R := ⌈ q²⁰∆²_φ ⌉/q¹⁰ — the ceiling integer square root, so that ∆_φ ≤ R ≤ ∆_φ + q⁻¹⁰ ≤ (1 + q⁻¹⁰)∆_φ (using ∆_φ ≥ 2q³⁰ ≥ 1) — and outputs (B₀/R, t⋆/R).

### 2.5 Sizes and time

We have q ≤ 2(60(N¹/⁸ + 1))⁴⁰ = O(N⁵) and n ≤ 2q⁵⁴ = O(N²⁷⁰). The primitive data (penalty coefficients, paddings, W, P, target entries) have bit-size O(log q) · 2100 = poly(N); the generators Γ_τ(b) inherit the polynomial bit-sizes of the bases of Lemma 2.1, and the final HNF basis again has polynomial bit-size. The prime q is found by trial division in time O(d⁸⁰). Code dimensions are at most m′(^d³_m_′⁺^m′ ≤ q. The total running time is polynomial in N (of large but fixed degree), and the reduction is deterministic.

### 2.6 Degenerate inputs

If φ has no clause, output a fixed YES instance (B = (1), t = 0, n = 1: distance 0 ≤ 1). If N < N₀, decide φ by brute force (constant time) and output either the fixed YES instance above or the fixed NO instance B = (3), t = 3/2, n = 1 (distance 3/2 > 1 = n^c′).

## 3 Completeness

**Lemma 3.1** (Low-degree extension). Every f: H^M → F_q has a unique extension F ∈ F_q[w₁,..., w_M] with all individual degrees < h; and a polynomial with individual degrees < h vanishing on H^M is 0.

∏ w_κ−η

Proof. Existence: Lagrange interpolation, F = ∑_z_∈_H_M f(z) ∏_κ

_η_̸₌_z_κ _z_κ₋_η. Vanishing: induction on M; write R = ∑_(j\<h) R_j(w′)w^j_M; for each w′ ∈ H^M⁻¹ the univariate polynomial of degree < h vanishes on h points, so all R_j vanish on H^M⁻¹; now induct. Uniqueness follows.

**Lemma 3.2** (Division). If P ∈ F_q[w₁,..., w_M] vanishes identically on H^M, then P = ∑^M

_κ₌₁ Z_κB_κ with deg B_κ ≤ deg P − h.

Proof. Divide P by the monic univariate Z₁(w₁): since Z₁ − w^h₁ has degree ≤ h − 1, each cancellation step replaces a term of total degree ≤ deg P by terms of strictly smaller w₁-degree and total degree ≤ deg P; hence P = Z₁B₁ + R₁ with deg B₁ ≤ deg P − h, deg R₁ ≤ deg P and deg_w₁ R₁ < h. Divide R₁ by Z₂ (this does not increase w₁-degrees), and so on. The final remainder R has all individual degrees < h and vanishes on H^M, hence R = 0 by Lemma 3.1.

**Proposition 3.3** (Completeness). If φ is satisfiable then dist₂(t⋆, L) ≤ ∆_φ.

Proof. Let α be a satisfying assignment, extended by 0 to all of H^m, and let A ∈ F_q[x₁,..., x_m] be its individual-degree-< h extension; then deg A ≤ m(h − 1) ≤ 8h ≤ d, so A ∈ RM(m, d). Set F₁ := Enc(A) and F₂ := Enc((Aπ₁, Aπ₂, Aπ₃)).

Clause witness. The polynomial P_α := ˆΦ ∏_ι(A(y_ι) − s_ι) vanishes on H^m′: at w ∈ H^m′, either ˆϕ(w) = 0 = ˆΦ(w), or w = w(C) for a clause C satisfied by α, so that some literal is true, i.e. A(y_ι) = s_ι for some ι. By Lemma 3.2, P_α = ∑_κ Z_κB_κ with deg B_κ ≤ deg P_α − h ≤ 27(h − 1) + 3 · 8(h − 1) − h ≤ 50h ≤ d₃. Set F₃ := Enc((B₁,..., B_m′)).

Booleanity witness. Since α is Boolean, A² − A vanishes on H^m, so A² − A = ∑_κ_≤_m _Z_κ_B₍₆₎

κ

with deg B⁽⁶⁾ ≤ 2m(h − 1) − h ≤ 15h ≤ d₆. Set F₆ := Enc(**B⁽⁶⁾**).

κ

All penalties hold exactly: (P0) each point carries a single unit atom; (P1) marg_ι e₍_A₍_y₁₎_(,A)₍_y₂₎_(,A)₍_y₃₎₎ = e_A₍_y_ι₎; (P4) both sides at w equal e_P_α₍_w₎; (P6) both sides at x equal

e(A²−A)(x).

The lattice vector v := ∑_τ Γ_τ(F_τ) (no padding) then matches t⋆ exactly on all penalty coordinates, and ∥v − t⋆∥²₂ = ∑_τ σ²_τ|X_τ| = ∆²_φ.

## 4 Soundness radius: coherent integer proofs

**Definition 4.1.** A coherent integer proof is a quadruple of tables (F₁, F₂, F₃, F₆) such that:

- (a) each F_τ is C_τ-structured;
- (b) all penalties (P0), (P1), (P4), (P6) hold exactly over Z;
- (c) ∑

_x_∈_X_τ ∥F_τ(x)∥²₂ ≤ g²q^(dim)^τ for each τ, where g² = 16q²^c.

**Proposition 4.2.** If dist₂(t⋆, L) ≤ q^c∆_φ then a coherent integer proof exists.

Proof. Take v ∈ L with ∥v − t⋆∥≤ q^c∆_φ ≤ q⁰.⁰⁰¹ · 4q³⁰ < q³¹ and decompose it as in (2.3); let F_τ = u_τ + Pµ⁽^τ⁾ be the integer tables read off the mass coordinates. Part (a) holds by τ ∑

construction. For (c): the mass part of ∥v − t⋆∥² is ∑_τ σ² _x ∥F_τ(x)∥² ≤ q²^c∆²_φ, and σ²_τ ≥ q⁶⁰⁻^(dim)^τ together with ∆²_φ ≤ 16q⁶⁰ gives (c). For (b): pointwise, |F_τ(x)_v| ≤ g²q²⁷ ≤ q¹⁴, so |ℓ_ρ(F)| ≤ 2q²⁷·q¹⁴ = 2q⁴¹ for every row. Penalty coordinate ρ of v−t⋆ equals W(ℓ_ρ(F)−β_ρ)+Pν_ρ with |W(ℓ_ρ(F) − β_ρ)| ≤ q¹⁰⁰⁰ · 3q⁴¹ < q¹⁰⁴². If ν_ρ̸ = 0 the coordinate has absolute value ≥ P − q¹⁰⁴² > q³¹, a contradiction; so ν_ρ = 0, and then W|ℓ_ρ(F) − β_ρ| < q³¹ < W forces ℓ_ρ(F) = β_ρ.

The rest of the paper proves: if φ is unsatisfiable, no coherent integer proof exists (Corollary 11.3). Together with Propositions 3.3 and 4.2 this yields Theorem 1.1 (§12).

## 5 Moment machinery

Throughout §§5–8, “layer” means: a domain F^m_q⁰ (2 ≤ m₀ ≤ 28), a code C of coordinate degree ≤ ¯d ≤ q⁰.⁰⁴, and a C-structured table F with aug F(x) = 1 for all x. For **k** ∈ Z^J_≥₀ define

```
       ∑                          ∏
µ_k(x) := v^k ¯F(x)_v ∈ F_q, where v^k = v^k^ȷ _ȷ .
        v                          ȷ
```

**Lemma 5.1** (Plane moment invariant). Let Π ⊂ F^m_q⁰ be an affine plane (∼= F²_q), u a C|_Π- structured table on Π, p a bivariate polynomial on Π, and suppose deg p + |**k**| ¯d ≤ 2q − 3. Then _s_∈_Π p(s) ∑_v **v^k**u_(s,)_v ≡ 0 (mod q).

Proof. The expression is linear in u and vanishes mod q on the PZ-part (since q | P). On a generator Enc(c|_Π) it equals ∑_s_∈_Π p(s) ∏_ȷ c_ȷ(s)^k^ȷ, a full-plane sum of a bivariate polynomial of vanishes unless a is a positive multiple of q − 1 (for a = 0 the sum is q ≡ 0). contribution therefore needs a, b ≥ q − 1, i.e. total degree ≥ 2q − 2.

(y,z)∈F²_q

_y y^a A nonzero degree ≤ 2q − 3. For a monomial y^az^b we have ∑ y^az^b = (∑_y y^a)(∑_z z^b), and ∑

**Proposition 5.2** (Delsarte–Goethals–MacWilliams duality; quoted). For 0 ≤ ρ ≤ 2(q − 1) − 1

F²

one has GRM_q(ρ, 2)⊥ = GRM_q(2q − 3 − ρ, 2), where GRM_q(ρ, 2) ⊆ F_q^q is the evaluation code of bivariate polynomials of degree ≤ ρ.

**Lemma 5.3** (Lines to global). Let f: F^m_q⁰ → F_q and let e satisfy 2e ≤ q − 1. If the restriction of f to every affine line agrees with a univariate polynomial of degree ≤ e, then f agrees with a polynomial of total degree ≤ e.

Proof. Induction on m₀; the case m₀ = 1 is trivial. Fix distinct u₀,..., u_e ∈ F_q. Each slice f|_x_m₀₌_u_j satisfies the hypothesis on F^m⁰⁻¹, hence by induction lies in RM(m₀ − 1, e). For each x′, the axis-line restriction u �→ f(x′, u) is a polynomial of degree ≤ e, so f(x′, u) = ∑_i_≤_e c_i(x′)u^i where each c_i is a fixed linear combination of the slices at u₀,..., u_e; hence c_i ∈ RM(m₀ − 1, e) (reduced representatives, degree ≤ e). Suppose M := max_i_:_c_i_̸₌₀(deg c_i + i) > e; note M ≤ 2e ≤ q −1. For any ξ′, b′, restricting to the line u �→ (ξ′ +ub′, u) gives the polynomial ∑_i c_i(ξ′ +ub′)u^i of degree ≤ M ≤ q − 1; by hypothesis it agrees on all q points with a polynomial of degree ≤ e < M, and two polynomials of degree ≤ q − 1 agreeing on F_q are identical; hence its u^M- coefficient vanishes. That coefficient equals ∑_i_(:deg)_c_i₊_i₌_M(c_i)_(deg)_c_i(b′), where (c_i)_D denotes the degree-D homogeneous part (terms with deg c_i + i < M contribute nothing at u^M, and the top coefficient of c_i(ξ′ + ub′) in u is (c_i)_(deg)_c_i(b′), independently of ξ′). So a sum of nonzero homogeneous polynomials of distinct degrees ≤ e ≤ q − 1, with individual degrees ≤ q − 1, vanishes identically on F^m⁰⁻¹; by Lemma 1.2(ii) it is the zero polynomial, so each part is zero, contradicting c_i̸ = 0. Hence M ≤ e.

q

q

**Proposition 5.4** (Global moment polynomials). Let F be a layer as above and let **k** satisfy 2|**k**| ¯d ≤ q − 1. Then there is a unique polynomial P_k of total degree ≤|**k**| ¯d with P_k(x) = µ_k(x) for all x ∈ F^m⁰ _q. Moreover P₀ = 1.

Proof. Fix a plane Π; by Lemma 2.2, F|_Π is C|_Π-structured; by Lemma 5.1, µ_k|_Π is orthogonal to GRM_q(2q−3−|**k**| ¯d, 2), hence by Proposition 5.2 lies in GRM_q(|**k**| ¯d, 2): every plane restriction of µ_k is a bivariate polynomial of degree ≤|**k**| ¯d. Every line lies in a plane (m₀ ≥ 2), so every line restriction has degree ≤ e := |**k**| ¯d, and 2e ≤ q −1; Lemma 5.3 produces the polynomial, and uniqueness follows from Lemma 1.2(ii). Finally P₀ = 1 by the augmentation aug F ≡ 1.

## 6 Algebraic toolkit

**Lemma 6.1** (Hankel–valuation power-sum lemma). Let K be a field with a valuation v: K× → Z (i.e. v(ab) = v(a) + v(b) and v(a + b) ≥ min(v(a), v(b))). Let γ₁,..., γ_ν ∈ K× be distinct with v(γ_j) ≤−1 and v(γ_i − γ_j) ≤ 2H (i̸ = j, H ∈ Z_≥₀), and let b₁,..., b_ν ∈ K with v(b_j) = 0. Let β ∈ Z_≥₀ and p_l := ∑_j b_jγ l_j. Then there is l with 1 ≤ l ≤ β + 2Hν + 2ν − 1 and v(p_l) < −β.

Proof. Suppose v(p_l) ≥−β for all l ∈{Λ,..., Λ + 2ν − 2}, where Λ := β + 2Hν + 1. Over any commutative ring, det _p_(Λ+)_i₊_j

```
₀_≤_(i,j<ν) ₌ b_jγ^Λ (γ_i − γ_j)², j            (6.1)
           j       i<j
```

since the matrix equals V ⊤ diag(b_jγ^Λ_j )V with V_(kj) = γ j_k the square Vandermonde matrix, and det V = ∏_(i\<j)(γ_j − γ_i). The left-hand side, being a sum of ν-fold products of entries, has v ≥−νβ. The right-hand side is nonzero and has

v(RHS) ≤ Λ v(γ_j) + 2 v(γ_i − γ_j) ≤−Λν + 2Hν(ν − 1) ≤−Λν + 2Hν² = −νβ − ν < −νβ, a contradiction.

j i\<j

**Lemma 6.2** (Multivariate separation, SEP). Let K be a field and let **p₁**,..., **p_M** ∈ K^J be distinct. Then there exist polynomials δ₁,..., δ_M ∈ span_K{**X^t**: **t** ∈{0,..., M − 1}^J} with δ_u(**p_u**′) = 1 if u = u′ and δ_u(**p_u**′) = 0 otherwise. Consequently: (i) the evaluation matrix (**p^t_u**)_u_;_t_(∈{)₀_(..M)₋₁_}J has full row rank M; (ii) if ∑_u w_u**p^t_u** = 0 for all **t** ∈{0..M − 1}^J then all w_u = 0.

Proof. Induction on J. For J = 1 this is Lagrange interpolation. For J > 1, group the points by their last coordinate, with values z₁,..., z_p (p ≤ M). Points within a group have distinct truncations in K^J⁻¹; take their inductive indicators (individual degrees ≤ M − 1) and, for a point **p_u** lying in the group with last coordinate z_g, multiply by ∏ ^X_J⁻^z_g′ (degree

g′̸=g z_g−z_g′

≤ p − 1 ≤ M − 1), which vanishes on the other groups. Claims (i) and (ii) follow by applying the functional ∑_u w_u(·)(**p_u**) to δ_u₀.

**Lemma 6.3** (Class separation, CS). Let K be a field and let {(u_s, P_s)}_s_≤_S₁, {(v_r, Q_r)}_r_≤_S₂ be finite weighted lists with the P_s pairwise distinct and the Q_r pairwise distinct elements of K, and weights in K. Let S be the number of distinct elements of {P_s} ∪{Q_r}. If ∑_s u_sP ^l_s = ∑_r v_rQ l_r for 0 ≤ l ≤ S − 1, then the lists are equal as finitely supported measures: for every R ∈ K, _s_:_P_s₌_R u_s = ∑_r_:_Q_r₌_R _v_r_.

Proof. Merge the lists into one list on the distinct elements R₁,..., R_S with coefficients c_i = (P-net) − (Q-net); then ∑_i c_iR^l_i = 0 for 0 ≤ l ≤ S − 1, and the S × S Vandermonde matrix at distinct nodes is invertible.

Remark (Merging). When Lemma 6.3 is applied below (Lemmas 9.1–9.3), the input lists — e.g. {(¯b_j, γ^ι_j)}_j — may contain repeated atoms; we first merge equal atoms, summing their weights (this changes neither the power sums nor the induced class measure, and only shrinks the list sizes used in the window counts). The conclusions are always stated for the induced class measures, so no generality is lost.

## 7 The Scalar Decoding Lemma

**Theorem 7.1** (Scalar decoding). Let 2 ≤ m₀ ≤ 28 and let F: F^m_q⁰ → Z[F_q] satisfy:

- (i) F is C-structured for a code C of coordinate degree ≤ ¯d ≤ q⁰.⁰⁴ (with J = 1);
- (ii) aug F(x) = 1 for all x;
- (iii) there is E₀ with |E₀| ≤ q^m⁰⁻^c³ and ∑_(x/)_∈_E₀ ∥F(x)∥²₂ ≤ ˆg²q^m⁰, where 16 ≤ ˆg² ≤ q⁰.⁰².

Then, with ˆt := ⌈ˆg²q^c³⌉ (≤ 2q⁰.⁰³), there exist 1 ≤ r ≤ min(ˆt, 2ˆg²) distinct polynomials g₁,..., g_r of total degree ≤ ¯d, nonzero integers a₁,..., a_r with ∑_j a_j = 1 and ∑_j a²_j ≤ 2ˆg², and a set X ⊇ E₀ with |X| ≤ 3q^m⁰⁻^c³, such that

```
       ∑
F(x) = a_j e_g_j₍_x₎ for all x /∈X,
        j
```

and moreover ∑_j ¯a_jg l_j = P_l in F_q[**x**] for all 0 ≤ l ≤ L₁ = ⌈q⁰.¹⁵⌉, where P_l is the global moment polynomial of Proposition 5.4.

Proof. Write t_x := | supp ¯F(x)| (≥ 1 by (ii), and ≤∥F(x)∥²₂). All moment polynomials used below are within the range of Proposition 5.4 (2l ¯d ≤ 2L₁ ¯d ≤ 2q⁰.¹⁹ ≤ q − 1).

**Step 1 (rank collapse).** Put E₁ := E₀ ∪{x: t_x > ˆt}; since ˆt + 1 > ˆg²q^c³, Markov’s inequality gives |E₁| ≤ 2q^m⁰⁻^c³. Let T := ˆt and H_T := (P_i₊_j)₀_≤_(i,j)_≤_T over F_q[**x**]. For x /∈ E₁ we have H_T (x) = V ⊤DV with V ∈ F^t^x×⁽^T⁺¹⁾ the Vandermonde matrix of supp ¯F(x) and D the invertible diagonal matrix of weights; as t_x ≤ T + 1, V has full row rank, so rank H_T (x) = t_x (valid in any characteristic: V ⊤ is then injective, so ker(V ⊤DV) = ker(DV) = ker V, of dimension (T+1) − t_x). Let r be the rank of H_T over F_q(**x**). Any nonzero ϱ × ϱ minor is a polynomial of degree ≤ 2ˆt(ˆt + 1) ¯d ≤ 12q⁰.¹ < q(1 − 2q⁻^c³), hence (Lemma 1.2(i)) is nonzero at some x /∈ E₁, giving ϱ ≤ t_x ≤ ˆt; so r ≤ ˆt, and the pointwise rank bound ≤ r gives t_x ≤ r for x /∈ E₁. All r-minors cannot vanish off E₁ (same degree bound), so some x∗ /∈ E₁ has t_x∗ = r; there the leading principal minor ∆_r := det(P_i₊_j)_(i,j\<r) is nonzero (square V ⊤DV ), so ∆_r̸ ≡ 0 and deg ∆_r ≤ 2r² ¯d ≤ 8q⁰.¹. Define the good set G := {x /∈ E₁: ∆_r(x)̸ = 0}; for x ∈G we get r ≤ rank H_T (x) = t_x ≤ r, so t_x = r. Also |G^c| ≤ 2q^m⁰⁻^c³ + 8q^m⁰⁻⁰.⁹, and r ≥ 1 since P₀ = 1. **Step 2 (splitting).** Let Ψ(**x**, X) := det M, where M is the (r+1) × (r+1) matrix with rows (P_l,..., P_l₊_r) for l = 0,..., r − 1 and last row (1, X,..., X^r). Expansion along the last row gives lc_X Ψ = ∆_r, deg_X Ψ = r, deg_x Ψ ≤ r(2r − 1) ¯d ≤ 8q⁰.¹, and total degree δ_Ψ ≤ D₀ := 9q⁰.¹. For x ∈G with support {v₁,..., v_r}, the coefficient vector **c** of χ_x(X) := ∏_i(X − v_i) satisfies M(x, v_i′)**c** = 0 (the moment rows because ∑_i ¯F(x)_v_iv^l_iχ_x(v_i) = 0; the last row because χ_x(v_i′) = 0), so Ψ(x, v_i′) = 0 for each i′; since deg_X Ψ(x, ·) = r with nonzero leading coefficient, Ψ(x, X) = ∆_r(x)χ_x(X): at good x, Ψ(x, ·) has exactly r distinct roots, namely the support.

q

Claim: every irreducible factor of Ψ in F_q[**x**, X] involving X has deg_X = 1. Let G | Ψ be irreducible with n := deg_X G ≥ 1 and δ := deg G ≤ D₀. Specializing a factorization, for x ∈G we have lc_X(G)(x)̸ = 0 (the X-leading coefficients of the factors multiply to ∆_r(x)̸ = 0), and G(x, ·) divides the squarefree, totally split Ψ(x, ·), hence has exactly n distinct roots in F_q. So the hypersurface V (G) ⊂ A^m⁰⁺¹ satisfies #V (F_q) ≥ n|G| ≥ n q^m⁰(1 − 3q⁻^c³).

- If G is absolutely irreducible, Cafure–Matera’s explicit estimate (applicable since q > 2δ⁴: 2(9q⁰.¹)⁴ ≤ q⁰.⁴² < q) gives

#V (F_q) ≤ q^m⁰ + (δ − 1)(δ − 2)q^m⁰⁻¹2 + 5δ¹³/³q^m⁰⁻¹ ≤ q^m⁰(1 + q⁻⁰.²⁹ + q⁻⁰.⁵⁵).

Hence n ≤ ¹⁺²^q⁻⁰.²⁹

₁₋₃_q₋₀_.₀₁ < 2, so n = 1.

- If G is irreducible but not absolutely irreducible, then over ¯F_q we have G = c ∏^e_i₌₁ _G_i with e ≥ 2 and Frobenius permuting the G_i transitively (otherwise an orbit product would be a proper rational factor). Any F_q-point p with G_i(p) = 0 also satisfies G_i′(p) = 0 for some i′̸ = i (apply σ with G^σ_i ∼ G_i′; σ fixes p). So all rational points lie on _(i\<i)_′ V (G_i) ∩ V (G_i′), a variety of dimension ≤ m₀ − 1 and degree ≤ δ² (B´ezout), whence

#V (F_q) ≤ δ²q^m⁰⁻¹ ≤ q^m⁰⁻⁰.⁷⁹ (using the standard bound #W(F_q) ≤ deg W · q^(dim)^W) — contradicting #V (F_q) ≥ ¹₂q^m⁰.

So Ψ = c(**x**) ∏^r_j₌₁(A_jX −B_j) with each factor irreducible (A_j̸ = 0, gcd(A_j, B_j) = 1); degrees of factors add, so deg A_j, deg B_j ≤ D₀ =: H₀. Put γ_j := B_j/A_j ∈ F_q(**x**). If γ_i = γ_j for some i̸ = j, then the factors are proportional (B_iA_j = B_jA_i together with coprimality), making Ψ(x, ·) non-squarefree at good points with A_i(x)̸ = 0 — which exist, since c ∏_j A_j = ∆_r is nonzero on G; so the γ_j are pairwise distinct. Define the very good set VG := {x ∈G: (B_iA_j − B_jA_i)(x)̸ = 0 ∀i < j}; note that ∆_r(x)̸ = 0 already forces c(x)̸ = 0 and all A_j(x)̸ = 0. Then

(_r)

|G \ VG| ≤ 2H₀q^m⁰⁻¹ ≤ q^m⁰⁻⁰.⁸³, and at x ∈VG we have supp ¯F(x) = {γ₁(x),..., γ_r(x)}, r distinct values.

2

**Step 3 (weights are constants).** Solve the Vandermonde system ∑_j γ^k_j W_j = P_k (0 ≤ k ≤ r− 1) by Cramer’s rule over F_q(**x**): after clearing denominators (columnwise, γ^k ^j ^A^r⁻¹⁻^k/A^r⁻¹), _j = B^k _j j

W_j = U_j/V₀ with deg U_j, deg V₀ ≤ D_A := r²H₀ + r ¯d ≤ q⁰.¹⁷ and V₀̸ = 0 on VG; uniqueness of the solution gives W_j(x) = ¯F(x)_γ_j₍_x₎̸ = 0 at every x ∈VG. Suppose some W_j is nonconstant. Let M₁ := ⌊q⁰.⁰⁵⌋ and R_(sm) := {ρ mod q: ρ ∈ Z, |ρ| ≤ M₁}. The set of x where W_j is defined and takes a value in R_(sm) has size ≤ (2M₁ + 1)D_Aq^m⁰⁻¹ ≤ q^m⁰⁻⁰.⁷⁷ (each level set is contained in the zero set of U_j − λV₀̸ ≡ 0), and V₀ vanishes at ≤ D_Aq^m⁰⁻¹ points. At every other x ∈VG, the integer F(x)_γ_j₍_x₎ ≡ W_j(x) /∈ R_(sm), so |F(x)_γ_j₍_x₎| > M₁ and ∥F(x)∥² > M²₁ ≥ ¹₄q⁰.¹. There are ≥|VG| − 2q^m⁰⁻⁰.⁷⁷ ≥ ¹₂q^m⁰ such points, all outside E₀, giving mass > ¹₈q^m⁰⁺⁰.¹ > ˆg²q^m⁰ — contradicting (iii). So each W_j is a constant ¯a_j ∈ F× _q.

**Step 4 (polynomiality and degree).** For 0 ≤ l ≤ L₁, the rational function ∑_j ¯a_jγ l_j − P_l vanishes on VG; its numerator over ∏_j A^l_j has degree ≤ l( ¯d + rH₀) ≤ L₁( ¯d + rH₀) ≤ 19q⁰.²⁸ < q(1 − 3q⁻^c³), so by Lemma 1.2,

```
∑
    ¯a_jγ ^l_j = P_l in F_q(x), 0 ≤ l ≤ L₁.                   (7.1)
 j
```

No finite poles. Fix an irreducible π and the π-adic valuation v_π; let S := {j: v_π(γ_j) ≤−1} and suppose S̸ = ∅. For i̸ = j, v_π(γ_i − γ_j) ≤ v_π(B_iA_j − B_jA_i) ≤ deg(B_iA_j − B_jA_i) ≤ 2H₀. Apply Lemma 6.1 (β = 0, H = H₀, weights ¯a_j): some l ≤ 2H₀|S| + 2|S| − 1 ≤ 40q⁰.¹³ ≤ L₁ has v_π(∑_j_∈_S ¯a_jγ^l_j) < 0. But by (7.1), ∑_j_∈_S ¯a_jγ^l_j = P_l − ∑_(j /)_∈_S ¯a_jγ^l_j has v_π ≥ 0: a contradiction. So every γ_j is a polynomial (a priori of degree ≤ H₀).

Degree ≤ ¯d. Let S := {j: deg γ_j ≥ ¯d + 1}, ν := |S|, and suppose ν ≥ 1. Set p^S :=

l

_j_∈_S ¯a_jγ^l_j = P_l − ∑_(j /)_∈_S ¯a_jγ^l_j, of degree ≤ l ¯d for 0 ≤ l ≤ L₁. Take Λ := 2ν ¯d + 1; the window satisfies Λ + 2ν − 2 ≤ 2r ¯d + 2r ≤ 10q⁰.⁰⁷ ≤ L₁. Identity (6.1) for the S-family with offset Λ: the left-hand side has degree ≤ ν(Λ + 2ν − 2) ¯d, while the right-hand side is nonzero of degree ≥ Λ ∑_j_∈_S deg γ_j ≥ Λν( ¯d + 1). Hence Λ( ¯d + 1) ≤ (Λ + 2ν − 2) ¯d, i.e. Λ ≤ (2ν − 2) ¯d < Λ, a contradiction. So all deg γ_j ≤ ¯d; set g_j := γ_j.

**Step 5 (lift and junk).** Let a_j ∈ (−q/2, q/2] lift ¯a_j (so a_j̸ = 0). Call x ∈VG clean if F(x) = ∑_j a_je_g_j₍_x₎ as integer measures. At x ∈VG we have ¯F(x) = ∑_j ¯a_je_g_j₍_x₎ with distinct atoms; if x is not clean, some entry of F(x) differs from its canonical lift by a nonzero multiple of q, so ∥F(x)∥² ≥ q²/4; hence at most 4ˆg²q^m⁰⁻² points of VG are unclean. At clean x:

_j a_j = aug F(x) = 1 (exactly, over Z) and ∥F(x)∥² = ∑_j a²_j; averaging the mass bound over the clean points (≥ q^m⁰(1 − 3q⁻^c³) ≥ ¹₂q^m⁰ of them, all outside E₀) gives ∑_j a²_j ≤ 2ˆg², and in particular r ≤ 2ˆg². Let X be the complement of the clean set; collecting the estimates, |X| ≤ 2q^m⁰⁻^c³ + 8q^m⁰⁻⁰.⁹ + q^m⁰⁻⁰.⁸³ + 4q^m⁰⁻¹.⁹⁸ ≤ 3q^m⁰⁻^c³. Finally, (7.1) with γ_j = g_j is the stated polynomial identity.

## 8 The Tuple Decoding Lemma

The naive route — decode each slot marginal and place the support in the product grid — is unsound: marginals of signed measures can cancel. For instance, e₍₀,₀₎+e₍₁,₁₎−e₍₀,₁₎−e₍₁,₀₎+e₍₂,₂₎ has both slot marginals equal to e₂, hiding the values 0, 1. We repair this by a formal mixing coordinate: one extra domain variable θ, with the mix ℓ_θ(**v**) := v₁ + θv₂ + · · · + θ^J⁻¹v_J, turns the tuple problem into a scalar problem one dimension up, with no loss of information.

**Theorem 8.1** (Tuple decoding). Let 2 ≤ m₀ ≤ 27, 1 ≤ J ≤ 27, and let F: F^m_q⁰ → Z[F^J_q] satisfy: (i) F is C-structured with C of coordinate degree ≤ ¯d ≤ q⁰.⁰³⁵; (ii) aug F ≡ 1; (iii) _x ∥F(x)∥²₂ ≤ ˆg²q^m⁰ with 16 ≤ ˆg² ≤ q⁰.⁰⁰³. Then there exist 1 ≤ r ≤ 2ˆg² distinct tuples

**γ_j** = (γ¹_j,..., γ^J_j) of polynomials of total degree ≤ ¯d + J − 1, nonzero integers b_j with ∑_j b_j = 1 and ∑

_j b²_j ≤ 2ˆg², and a set X with |X| ≤ 4q^m⁰⁻^c³/², such that

```
       ∑                              ∑
F(x) = b_j e_γ_j₍_x₎ (x /∈X), and        ¯b_j γ^k_j = P_k in F_q[x] for all |k| ≤ L₂, (8.1)
        j                              j
```

where P_k are the global moment polynomials of Proposition 5.4 and **γ^k** := ∏_ȷ(γ^ȷ)^k^ȷ.

Proof. Let ˆt := ⌈ˆg²q^c³⌉ and let t_x := | supp F(x)| be the integer support size (this is the right count both for the ℓ₁–ℓ₂ comparison and for the atom bookkeeping below; it dominates the mod-q support size). Each nonzero integer entry contributes ≥ 1 to ∥F(x)∥²₂, so t_x ≤∥F(x)∥²₂ and Markov’s inequality gives |{x: t_x > ˆt}| ≤ q^m⁰⁻^c³.

**The** θ**-extension.** Define ˜F: F^m⁰⁺¹ → Z[F_q] by ˜F(x, θ₀) := (ℓ_θ₀)_∗F(x). By Lemma 2.2

q

(pointwise pushforward along the point-dependent map ℓ_θ₀), ˜F is ˜C-structured, where ˜C := {˜c(x, θ₀) = ∑^ȷ ^θ^ȷ⁻¹c_ȷ(x): **c** ∈ C} is a linear code on F^m⁰⁺¹ of coordinate degree ≤ ˜d :=

q

0

¯d + J − 1 ≤ q⁰.⁰⁴. Augmentation is preserved. As for mass, ∥ ˜F(x, θ₀)∥²₂ ≤∥F(x)∥²₁ ≤ t_x∥F(x)∥²₂, so with E′₀ := {x: t_x > ˆt} × F_q (of size ≤ q⁽^m⁰⁺¹⁾⁻^c³) we get ∑

```
₍_(x,θ)₀₎_/_∈_E′ ∥ ˜F∥² ≤ ˆtˆg²q^m⁰⁺¹, and
        0
```

16 ≤ ˆtˆg² ≤ 2q⁰.⁰¹⁶ ≤ q⁰.⁰². Apply Theorem 7.1 to ˜F (domain dimension m₀ +1 ≤ 28): we obtain ˜r ≤ ˆt′ := ⌈ˆtˆg²q^c³⌉≤ 2q⁰.⁰³ distinct polynomials ˜g_j(**x**, θ) of degree ≤ ˜d, nonzero integers ˜a_j, and ˜

X with | ˜

X| ≤ 3q⁽^m⁰⁺¹⁾⁻^c³, such that ˜F = ∑_j ˜a_je_˜_g_j off ˜

X.

**Reconstruction.** Call x good if: (a) t_x ≤ ˆt; (b) |{θ₀: (x, θ₀) ∈ ˜

X}| ≤ q¹⁻^c³/²; (c) for all

j̸ = j′, ˜g_j(x, ·)̸ = ˜g_j′(x, ·) as polynomials in θ. The failure sets have sizes: (a) ≤ q^m⁰⁻^c³; (b) ≤ 3q⁽^m⁰⁺¹⁾⁻^c³/q¹⁻^c³/² = 3q^m⁰⁻^c³/² (Markov); (c) for each pair, some θ-coefficient of ˜g_j − ˜g_j′ is a nonzero polynomial in **x** of degree ≤ ˜d, giving ≤ ˜r² ˜dq^m⁰⁻¹ ≤ q^m⁰⁻⁰.⁸⁹ (since ˜r² ˜d ≤ 4q⁰.⁰⁶·q⁰.⁰⁴ ≤ q⁰.¹⁰¹ by the absorption rule).

Fix a good x and let S_x := supp F(x) (so |S_x| = t_x, with integer weights w_v := F(x)_v̸ = 0).

(_ˆ_t)

Call θ₀ valid if: (x, θ₀) /∈ ˜

X; ℓ_θ₀ is injective on S_x (this excludes the roots of at most₂ nonzero polynomials ⟨(1, θ,..., θ^J⁻¹), **v**−**v′**⟩ of degree ≤ J −1, i.e. ≤ ˆt²J values); and the values ˜g_j(x, θ₀) are pairwise distinct (excluding ≤ ˜r² ˜d values). At least q − q¹⁻^c³/² − ˆt²J − ˜r² ˜d ≥ q/2 valid θ₀ exist. For valid θ₀ the two integer measures

```
 ∑                            ∑
     w_v e_ℓ_θ₀₍_v₎ = ˜F(x, θ₀) = _˜_a_j_e_˜_g_j₍_(x,θ)₀₎
v∈S_x                           j
```

have distinct atoms on each side, so the atom sets coincide with matching weights; in particular t_x = ˜r, and there is a bijection σ_θ₀: S_x → [˜r] with ˜g_σ_θ₀₍_v₎(x, θ₀) = ℓ_θ₀(**v**) and ˜a_σ_θ₀₍_v₎ = w_v. Fix **v** ∈ S_x: by pigeonhole some j has σ_θ₀(**v**) = j for at least (q/2)/˜r ≥ ¹₄q⁰.⁹⁷ > ˜d valid θ₀, whence the polynomial identity in θ:

```
           J
          ∑
˜g_j(x, θ) = v_ȷ θ^ȷ⁻¹.                               (8.2)
           ȷ=1
```

Distinct **v** yield distinct right-hand sides of (8.2), hence distinct j (two **v**’s sharing the same j would force their moment-curve polynomials to coincide, i.e. **v** = **v′**); and (c) guarantees that each **v** determines a unique j(**v**). Since |S_x| = t_x = ˜r, the assignment **v** �→ j(**v**) is a bijection, every ˜g_j(x, ·) has the form (8.2), and w_v = ˜a_j₍_v₎.

**Globalization.** Write ˜g_j(**x**, θ) = ∑_i_≥₀ γ_(j,i)₊₁(**x**)θ^i with γ_(j,i) ∈ F_q[**x**] of degree ≤ ˜d. By (8.2), for every good x the coefficients with i ≥ J vanish; since the good set has ≥ q^m⁰(1−5q⁻^c³/²) points and ˜d < q/2, these coefficients vanish identically. Set **γ_j** := (γ_(j,)₁,..., γ_(j,J)) (distinct tuples, degrees ≤ ˜d), b_j := ˜a_j and r := ˜r. For every good x, F(x) = ∑_j b_je_γ_j₍_x₎ with the tuples **γ_j**(x) pairwise distinct (by (c) and (8.2)). Hence at good x the augmentation gives ∑_j b_j = 1 over Z, and ∥F(x)∥² = ∑_j b²_j; averaging the mass bound over good points gives ∑_j b²_j ≤ 2ˆg² and r ≤ 2ˆg². Let X be the non-good set: |X| ≤ q^m⁰⁻^c³ + 3q^m⁰⁻^c³/² + q^m⁰⁻⁰.⁸⁹ ≤ 4q^m⁰⁻^c³/². **Moment identities.** For |**k**| ≤ L₂ we have 2|**k**| ¯d ≤ 2q⁰.³³⁵ ≤ q − 1, so P_k exists (of degree ≤|**k**| ¯d) and equals µ_k everywhere; at good x, µ_k(x) = ∑_j ¯b_j**γ_j**(x)^k; the difference of the two polynomials has degree ≤|**k**| ˜d ≤ q⁰.³⁴ < q(1 − 4q⁻^c³/²) and vanishes off X, hence is zero (Lemma 1.2).

## 9 Decoding the layers; converting penalties into class identities

Let (F₁, F₂, F₃, F₆) be a coherent integer proof (Definition 4.1). Apply Theorem 7.1 to F₁ (budget g², E₀ = ∅) and Theorem 8.1 to F₂, F₃, F₆ (budget g² ≤ q⁰.⁰⁰³; coordinate degrees d, d₃, d₆ ≤ q⁰.⁰³¹ ≤ q⁰.⁰³⁵). This yields:

- F₁: a list {(a_i, A_i)}_i_≤_r₁ with A_i distinct, deg A_i ≤ d, a_i ∈ Z \ {0}, ∑_i a_i = 1, ∑_i a²_i ≤ 2g²;

|X₁| ≤ 3q^m⁻^c³.

- F₂: {(b_j, **γ_j**)}_j_≤_r₂, distinct triples, deg γ^ι_j ≤ d₊ := d + 2; |X₂| ≤ 4q^m′⁻^c³/²; identities (8.1) up to L₂.
- F₃: {(c_k, **B_k**)}_k_≤_r₃, deg B_(kκ) ≤ d₃ + 26; |X₃| ≤ 4q^m′⁻^c³/².
- F₆: {(f_k, **D_k**)}_k_≤_r₆, deg D_(kκ) ≤ d₆ + 7; |X₆| ≤ 4q^m⁻^c³/².

√

All list sizes are ≤ 2g², all weights are nonzero integers of absolute value ≤ 2g < q/2 (hence nonzero mod q), and every net (sum of weights over a sublist) has absolute value ≤ 2g² < q/2;

hence **mod-**q **equalities of nets upgrade to** Z**-equalities**. Class measures: for a weighted list of polynomials, ∑

_j n_j[P_j] denotes the induced finitely supported Z- (or F_q-) valued measure on the polynomial ring.

**Lemma 9.1** (Slot pinning). For each ι: _j b_j[γ^ι_j] = ∑_i a_i[A_i ◦ π_ι] as Z-valued class measures on F_q[w].

Proof. By (P1), marg_ι F₂(w) = F₁(π_ιw) for all w. For w /∈X₂ ∪ π⁻¹ _ι (X₁) (a set of size ≤ 4q^m′⁻^c³/²+3q^m′⁻^c³ ≤ 5q^m′⁻^c³/²), taking l-th moments of both sides gives, mod q, ∑_j ¯b_jγ^ι_j(w)^l = _i ¯a_iA_i(π_ιw)^l. For 0 ≤ l ≤⌈q⁰.⁰⁰⁴⌉, both sides are polynomials of degree ≤ l d₊ ≤ q⁰.⁰³⁵ <

q(1 − 5q⁻^c³/²), so by Lemma 1.2 they are equal as polynomials. Since ⌈q⁰.⁰⁰⁴⌉≥ r₁ + r₂, Lemma 6.3 (over K = F_q(w)) gives equality of the F_q-class measures; nets upgrade to Z.

**Lemma 9.2** (P4 matching: clause composites). Define Comp_j := ˆΦ · ∏_ι(γ^ι_j − s_ι) ∈ F_q[w] and G_k := ∑_κ Z_κB_(kκ). Then ∑_j ¯b_j[Comp_j] = ∑_k ¯c_k[G_k] as F_q-class measures. Consequently, **every class of the composite list whose net is nonzero mod** q **equals some** G_k **and hence vanishes identically on** H^m′ (each Z_κ vanishes on H^m′).

Proof. By (P4), (Θ_w)_∗F₂(w) = (Ξ_w)_∗F₃(w) for all w. For w /∈X₂ ∪X₃, the l-th moments give, mod q, ∑_j ¯b_j Comp_j(w)^l = ∑_k ¯c_kG_k(w)^l. Degrees: deg Comp_j ≤ m′(h − 1) + 3d₊ ≤ 210h and deg G_k ≤ h + d₃ + 26 ≤ 270h; for 0 ≤ l ≤⌈q⁰.⁰⁰⁴⌉ (≥ r₂ + r₃) we have l · 270h ≤ q⁰.⁰³⁶ < q(1 − 8q⁻^c³/²), so Lemma 1.2 upgrades these to polynomial identities, and Lemma 6.3 concludes.

**Lemma 9.3** (P6 matching: a Boolean class exists). There is i∗ ≤ r₁ with a_i∗̸ = 0 and A_i∗(x) ∈ {0, 1} for every x ∈ H^m.

Proof. By (P6) and the same derivation (exceptional set X₁∪X₆, degrees ≤ max(2d, h+d₆+7) ≤ 130h, window ⌈q⁰.⁰⁰⁴⌉≥ r₁ + r₆),

```
∑                ∑ k               k ∑
   ¯a_i [ A²_i − A_i ] = ¯f_k [ G⁽⁶⁾ ], G⁽⁶⁾ := Z_κD_(kκ),
 i                k                     κ≤m
```

as F_q-class measures on F_q[x₁,..., x_m]. Partition {1,..., r₁} according to the polynomial A²_i −A_i; the part nets sum to ∑

_i ¯a_i = ¯1̸ = 0, so some part P has net̸ = 0 mod q. By the measure equality, its polynomial equals some G⁽⁶⁾ _k, and every G⁽⁶⁾ vanishes identically on H^m (each Z_κ does; the zero polynomial also qualifies). Pick any i∗ ∈P: then (A²_i∗ − A_i∗)|_Hm = 0, i.e. A_i∗ is Boolean on H^m, and a_i∗̸ = 0. (The pairing A ↔ 1 − A merging into one part is harmless: any member serves.)

k

Remark. Lemma 9.3 deliberately uses only polynomial-identity class facts evaluated on H^m, never table values at points of H^m: the subcube H^m (of size h^m ≤ q^(m/)⁴⁰) is far smaller than any exceptional set, so pointwise facts there would be worthless.

## 10 Moment membership, the extended window, and triple rigidity

**Lemma 10.1** (Moment membership, MM). Write F₂ = ∑_i_∈_I c_i Enc(A′_i**π**) + Pµ with c_i ∈ Z and A′_i ∈ RM(m, d) distinct (possible since F₂ is C₂-structured; I may be astronomically large).

Then for every **k** and every w,

µ_k(F₂)(w) ≡ ¯c_i A′_i(y₁)^k¹A′_i(y₂)^k²A′_i(y₃)^k³ (mod q).

i

Moreover, if 2|**k**|d ≤ q − 1, then as polynomials

```
     ∑ ∏
P_k = ¯c_i A′_i(y_ι)^k^ι;                        (10.1)
      i    ι
```

in particular P_k does not involve the s-variables, it involves the block y_ι only if k_ι > 0, and deg_y_ι P_k ≤ k_ιd — **uniformly in the other components of k**.

Proof. The first display follows from Enc(A′**π**)(w) = e₍_A′₍_y₁₎_(,A)′₍_y₂₎_(,A)′₍_y₃₎₎, the linearity of µ_k, and q | P. The right-hand side of (10.1) is a polynomial of total degree ≤|**k**|d < q computing the same function as P_k (of degree ≤|**k**|d < q); by Lemma 1.2(ii) they are equal as polynomials, and the structural properties are inherited from each summand.

**Lemma 10.2** (Extended-window identities, R+). For all **k** with |**k**| ≤ L₂ = ⌊q⁰.³⌋,

```
∑ ∏              ∑ ∏
   ¯b_j γ^ι_j(w)^k^ι = ¯c_i A′_i(y_ι)^k^ι in F_q[w].  (R+)
 j    ι           i   ι
```

Proof. Concatenate (8.1) for F₂ with (10.1); both are valid for |**k**| ≤ L₂ (indeed 2|**k**|d ≤ q − 1 holds).

**Theorem 10.3** (Triple rigidity, R2). ∑_j b_j[**γ_j**] = _i a_i[(A_iπ₁, A_iπ₂, A_iπ₃)] as Z-valued class measures on tuples; equivalently, r₂ = r₁ and, after reindexing, b_i = a_i and **γ_i** = (A_iπ₁, A_iπ₂, A_iπ₃).

Proof. Write θ_k for the common polynomial in (R+).

**Phase I (locality).** Claim: for each slot ι and each variable ξ outside the block y_ι (i.e. in y_ι′ with ι′̸ = ι, or in s), deg_ξ γ^ι_j = 0 for all j. Take ι = 1 (the other cases are symmetric, using the tag pairs (1, 3) and (1, 2)). Fix a foreign ξ and let v := − deg_ξ, a valuation on F_q(w) with v ≤ 0 on nonzero polynomials and v = 0 exactly on the ξ-free ones. Group the indices j by the pair (ψ_u, χ_u) := (γ²_j, γ³_j ): say N ≤ r₂ distinct pairs. Fix a group u₀. By Lemma 6.2 the evaluation matrix (ψ^t² _u )_u_;_t_(∈{)₀_(..)_(N−)₁_}2 over F_q(w) has rank N; choose N independent columns, _u χ^t³

let ∆̸ = 0 be the corresponding minor, and solve by Cramer’s rule for c_t = (cofactor)/∆with _t c_tψ^t² _u = δ_(uu)₀. Entry ξ-degrees are ≤ 2(N − 1)d₊, so deg_ξ ∆and all cofactor degrees are _u χ^t³

≤ 2r²₂d₊. For every k with k + 2r₂ ≤ L₂, grouping (R+) at **k** = (k, t₂, t₃) gives

Q_k := ¯b_j(γ¹_j )^k = 1 (cofactor)_t θ₍_(k,t)₂_(,t)₃₎.

```
             ∆ t
j∈u₀
```

By Lemma 10.1, deg_ξ θ₍_(k,t)₂_(,t)₃₎ ≤ r₂d (more precisely ≤ t₂d if ξ ∈ y₂, ≤ t₃d if ξ ∈ y₃, and = 0 if ξ ∈ s) — **uniformly in** k. Hence v(Q_k) ≥− ¯D for all such k, where ¯D := 5r²₂d₊ ≤ q⁰.⁰⁴. Let S := {j ∈ u₀: deg_ξ γ¹_j ≥ 1} and suppose S̸ = ∅, ν := |S|. Within the group the γ¹_j are pairwise distinct (the tuples are distinct and the pair is fixed). For j /∈ S the terms ¯b_j(γ¹_j )^k are ξ-free, so p_k := ∑_j_∈_S ¯b_j(γ¹_j )^k satisfies v(p_k) ≥− ¯D for all k ≤ L₂ − 2r₂. Apply Lemma 6.1 with H = 0 (differences are nonzero polynomials, so v ≤ 0), β = ¯D and weights ¯b_j ∈ F× _q: some l ≤ ¯D + 2ν − 1 ≤ q⁰.⁰⁵ ≤ L₂ − 2r₂ has v(p_l) < − ¯D, a contradiction. So S = ∅. Applying this to all foreign ξ and all slots: γ^ι_j = G^ι_j(y_ι) with G^ι_j ∈ F_q[y_ι] of degree ≤ d₊.

**Phase II (coupling).** Substitute y₂ := y₁ into (R+) (a ring homomorphism, so identities are preserved). The right-hand side becomes ∑_i ¯c_iA′_i(y₁)^k¹⁺^k²A′_i(y₃)^k³, a function of (k₁+k₂, k₃) only. Subtracting the identities for (k₁, k₂, k₃) and (k₁−1, k₂+1, k₃) (with k₁ ≥ 1),

```
∑ (                     )
    ¯b_j G¹_j(y₁) − G²_j(y₁) G¹_j(y₁)^k¹⁻¹G²_j(y₁)^k²G³_j(y₃)^k³ = 0.
 j
```

The nodes **n_j** := (G¹_j(y₁), G²_j(y₁), G³_j(y₃)) ∈ F_q(y₁, y₃)³ are pairwise distinct (coordinatewise equality forces equality of the polynomial triples, i.e. j = j′). Taking (k₁ − 1, k₂, k₃) = **t** ∈ {0,..., r₂ −1}³ (all with |**k**| ≤ 3r₂ ≤ L₂), Lemma 6.2(ii) gives ¯b_j(G¹_j −G²_j) = 0 for every j; since ¯b_j̸ = 0, G¹_j = G²_j. The substitution y₃ := y₁ likewise gives G¹_j = G³_j. So every tuple is coupled: **γ_j** = (G_jπ₁, G_jπ₂, G_jπ₃) with G_j := G¹_j pairwise distinct.

**Phase III (identification).** Lemma 9.1 with ι = 1 reads ∑_j b_j[G_j(y₁)] = ∑_i a_i[A_i(y₁)] with all atoms distinct on each side; hence the weighted sets coincide: {(b_j, G_j)} = {(a_i, A_i)}.

## 11 Endgame

**Lemma 11.1** (Injectivity of composites). The map A �→ Comp_A := ˆΦ · ∏³_ι₌₁(A(y_ι) − s_ι) is injective on F_q[x₁,..., x_m] (for arbitrary degrees), and Comp_A̸ = 0.

Proof. We have ˆΦ̸ = 0 (as φ has a clause), and each factor A(y_ι) − s_ι is a nonzero polynomial, of degree 1 in s_ι with leading coefficient −1 (a unit), and hence irreducible in the UFD F_q[y₁, y₂, y₃, s₁, s₂, s₃] (a factorization would have a unit degree-0-in-s_ι factor). If Comp_A = Comp_A′′, cancel ˆΦ: the irreducible factors of ∏_ι(A(y_ι) − s_ι) match those of ∏_ι(A′′(y_ι) − s_ι) up to scalars. Only the ι-th factor on each side involves s_ι (the three variable blocks (y_ι, s_ι) are disjoint), so A(y₁) − s₁ = c(A′′(y₁) − s₁) for a scalar c; comparing s₁-coefficients gives c = 1, hence A = A′′.

**Theorem 11.2** (Extraction). If a coherent integer proof exists, then φ is satisfiable.

Proof. Decode as in §9. By Theorem 10.3, r₂ = r₁ and the layer-2 classes are {(a_i, (A_iπ₁, A_iπ₂, A_iπ₃))}_i_≤_r₁; thus the composite list of Lemma 9.2 is {(a_i, Comp_A_i)}_i_≤_r₁.

- (i) **Every class is clause-good.** By Lemma 11.1 the Comp_A_i are pairwise distinct, so each class of the composite partition is a singleton {i} with net a_i, and ¯a_i̸ = 0 (since 0 < |a_i| < q/2). By Lemma 9.2, **for every** i the polynomial Comp_A_i = ˆΦ ∏_ι(A_i(y_ι) − s_ι) vanishes identically on H^m′.
- (ii) **A Boolean class exists.** By Lemma 9.3 there is i∗ with a_i∗̸ = 0 and A_i∗ Boolean on H^m. **Combination.** Define α(v) := A_i∗(ι_(var)(v)) ∈{0, 1} for each variable v of φ. Let C be any clause and w := w(C) ∈ H^m′. Then ˆΦ(w) = ˆϕ(w) = 1, so by (i) applied at the point w we get ∏

_ι(A_i∗(y_ι) − s_ι) = 0, i.e. A_i∗(y_ι) = s_ι for some ι; since y_ι = ι_(var)(v_ι) ∈ H^m, this says α(v_ι) = s_ι = 1 − b_ι, i.e. the literal ℓ_ι is true under α. So α satisfies every clause.

**Corollary 11.3** (Soundness). If φ is unsatisfiable, then dist₂(t⋆, L) > q^c∆_φ.

Proof. Otherwise Proposition 4.2 yields a coherent integer proof, and Theorem 11.2 a satisfying assignment.

## 12 Parameter ledger and proof of the main theorem

### 12.1 Ledger

Throughout, N ≥ N₀ = 2²·¹⁰⁴, hence q ≥ 2¹⁰⁵ and every explicit constant ≤ 2¹⁰⁰ is ≤ q⁰.⁰⁰¹ (absorption). Base quantities: h ≤ q¹/⁴⁰; d = 60h ≤ q⁰.⁰²⁶; d₊ = d + 2; d₃ = 267h + 3 ≤ q⁰.⁰³¹; d₆ = 128h ≤ q⁰.⁰²⁹; ˜d ≤ ¯d + 26 ≤ q⁰.⁰³²; g² = 16q⁰.⁰⁰² ≤ q⁰.⁰⁰³; list sizes r_• ≤ 2g² ≤ q⁰.⁰⁰³¹; ˆt = ⌈ˆg²q^c³⌉≤ 2q⁰.⁰³ for scalar calls with ˆg² ≤ q⁰.⁰², while for the θ-calls of §8 (where ˆg² = g²) one has ˆt ≤ 2q⁰.⁰¹³; windows L₁ = ⌈q⁰.¹⁵⌉, L₂ = ⌊q⁰.³⌋.

| # | Requirement | Instantiation | Check |
| --- | --- | --- | --- |
| 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 | Bertrand: d⁴⁰ ≤ q < 2d⁴⁰ scalar cap ¯d ≤ q^(0.04) scalar budgets 16 ≤ ˆg² ≤ q^(0.02) Step-1 minor SZ: 2ˆt(ˆt + 1) ¯d < q(1 − 2q^(−c3)) Prop. 5.4 ranges used: 2l ¯d ≤ q − 1 for l ≤ max(2ˆt, L₁); 2\|k\| ¯d ≤ q −1 for \|k\| ≤ L₂ CM precondition q > 2δ⁴, δ ≤ D₀ = 9q^(0.1) CM slack: (δ−1)(δ−2)q^(−1/2) + 5δ^(13/3)q⁻¹ ≤ 2q^(−0.29) conjugate case: δ²q⁻¹ ≤ q^(−0.79) ≪ 1 very-good losses ≤ 2r²H₀q⁻¹ ≤ q^(−0.83) Step 3: D_A = r²H₀ + r ¯d ≤ q^(0.17); (2M₁+2)D_Aq⁻¹ ≤ q^(−0.77); M² /32 > 1 ˆg² no-poles window 2H₀r+2r ≤ 40q^(0.13) ≤ L₁ degree window 2r ¯d+2r ≤ 10q^(0.07) ≤ L₁ (7.1)-SZ: L₁( ¯d + rH₀) ≤ 19q^(0.28) < q/2 √ lift: unclean ≤ 4ˆg²q^(m0−2); 2ˆg < q/2; \|X\| ≤ 3q^(m0−c3) tuple: \|E′ ₀\| ≤ q^((m0+1)−c3) (scalar E₀cap) tuple: valid θ₀ count ≥ q−q^(0.995)−ˆt²J− ˜r² ˜d ≥ q/2; pigeonhole (q/2)/˜r > ˜d tuple exceptional ≤ 4q^(m0−c3/2); downstream SZ uses 1 − 8q^(−c3/2) > 1 2 (8.1)/(R+) SZ: L₂ ˜d ≤ q^(0.34) < q/2; MM-form L₂d < q CS windows: ⌈q^(0.004)⌉ ≥ r₁ + r₂, r₂ + r₃, r₁ + r₆ (≤ 4g² ≤ q^(0.0032)); degrees l · 270h ≤ q^(0.036) < q/2 Phase I: ¯D = 5r² ₂d₊ ≤ q^(0.04); window ¯D+2r₂−1+2r₂ ≤ q^(0.05) ≤ L₂; k+2r₂ ≤ L₂ Phase II window 3r₂ ≤ q^(0.004) ≤ L₂ completeness degrees: 50h ≤ d₃, 15h ≤ d₆, m(h − 1) ≤ d soundness radius: q^c∆_φ < q³¹; \|ℓ_ρ(F)\| ≤ 2q⁴¹; W · 3q⁴¹ < q¹⁰⁴³ < P − q³¹; q³¹ < W nets: 2g² < q/2 (mod-q to Z upgrades) n ≤ 2q⁵⁴ ≤ q⁵⁵; (1 + q⁻¹⁰) ≤ q¹⁰⁻⁵ ; c − 10⁻⁵ ≥ 55c′ | — max: d₃ + 26 ≤ q^(0.032) direct: g²; θ-calls: ˆt ≤ 2q^(0.013), so ˆtg² ≤ 2q^(0.016) ≤ 12q^(0.1) 2L₁ ¯d ≤ q^(0.2); 2L₂d₃ ≤ 2q^(0.335) 2δ⁴ ≤ q^(0.42) — — H₀ = D₀ M₁ = ⌊q^(0.05)⌋: q^(0.1)/32 > q^(0.02) — — — — — 1 ₄q^(0.97) > q^(0.032) — — Lemmas 9.1–9.3 — — — Prop. 4.2 32q^(0.002) < q/2 9.9 × 10⁻⁴ = 55 · 1.8 × 10⁻⁵ | ✓ ✓ ✓ ✓ ✓ ✓ ✓ ✓ ✓ ✓ ✓ ✓ ✓ ✓ ✓ ✓ ✓ ✓ ✓ ✓ ✓ ✓ ✓ ✓ ✓ |

### 12.2 Proof of Theorem 1.1

The reduction of §2 maps a 3CNF formula φ to (B₀/R, t⋆/R) in deterministic polynomial time (§2.5), with lattice rank n ≤ q⁵⁵ by (2.2). If φ is satisfiable, then dist₂(t⋆, L) ≤ ∆_φ (Proposition 3.3), so the output instance has distance ≤ ∆_φ/R ≤ 1: a YES instance. If φ is unsatisfiable, then dist₂(t⋆, L) > q^c∆_φ (Corollary 11.3), so the output distance exceeds

```
q^c∆_φ      q^c             ₌_q₉_.₉_×₁₀⁻⁴ (q55)1.8×10⁻⁵
      ≥ 1 + q₋₁₀ ≥ q^c⁻¹⁰⁻⁵            ≥              ≥ n^c′,
  R
```

a NO instance (ledger #25). Degenerate inputs are handled by §2.6 (for n = 1 we have n^c′ = 1, and the fixed instances have distances 0 and 3/2). Composing with the Cook–Levin reduction of any NP language to 3SAT completes the proof, with c′ = 1.8 × 10⁻⁵. ■

**External results used without proof.** Cook–Levin; Bertrand’s postulate; polynomial-time Hermite normal form computation with polynomial bit-sizes (Kannan–Bachem); the Delsarte–Goethals–MacWilliams duality GRM_q(ρ, 2)⊥ = GRM_q(2q − 3 − ρ, 2) (Proposition 5.2); Cafure–Matera’s explicit estimate |#V (F_q) − q^(dim)^V | ≤ (δ − 1)(δ − 2)q^(dim)^V⁻¹/² + 5δ¹³/³q^(dim)^V⁻¹ for absolutely irreducible affine V of degree δ under q > 2δ⁴, and the elementary bound #W(F_q) ≤ deg W ·q^(dim)^W. The use of the Cafure–Matera bound has massive slack: any bound of the shape q^m⁰ + δ^O⁽¹⁾q^m⁰⁻¹/² valid for q > δ^O⁽¹⁾ suffices, since δ ≤ 9q⁰.¹ here.
