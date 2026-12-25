---
title: "Lower bounds for the arithmetic formula and circuit complexity of the permanent"
source_url: https://www-cdn.anthropic.com/files/4zrzovbb/website/6d76536cc87bf228aad29d55fd71b029e2e956b9.pdf
description: "PDF, 44 pages"
---

# Lower bounds for the arithmetic formula and circuit complexity of the permanent

**Abstract**

We prove two unconditional lower bounds for the arithmetic complexity of the permanent over fields of characteristic zero. First, every arithmetic formula computing perm_n has Ω(n⁴/ log n) leaves, improving the classical Ω(n³) bound obtained from the algebraic form of Nechiporuk’s method. Second, every arithmetic circuit computing perm_n has at least n² log₂ log₂ n/500 internal nodes; in particular the circuit complexity of the permanent is super-quadratic. The formula bound combines a Nechiporuk–Kalorkoti transfer lemma with a new transcendence-degree estimate for the family of padded permanental minors attached to a diagonal arc of Θ(log n) cells, proved through a character-collapse identity in a square-zero algebra. The circuit bound applies Baur–Strassen and Strassen’s degree bound to an explicit valuated affine section of the graph of the permanental cofactor map, whose initial system is a “forced-column rook system”; the number of isolated points in a single fibre is driven up by an equivariant orbit construction whose nondegeneracy is certified by an Euler–Jacobi universality theorem together with a row-graded degeneration of the bare-window Jacobian.

## 1 Introduction

Let F be a field and let

n

perm_n =

```
         x_(iσ)₍_i₎ ∈ F[x₁₁, . . . , x_(nn)]
σ∈S_n i=1
```

be the permanent of a generic n × n matrix. The permanent is the standard hard polynomial of algebraic complexity theory: it is complete for Valiant’s class VNP [14], and proving super-polynomial lower bounds for its arithmetic circuit or formula size is the central open problem of the area [11, 2]. In the absence of such bounds one asks for the best unconditional bounds that current techniques can deliver. This paper proves two of them.

Throughout, an arithmetic formula over F is a rooted binary tree whose leaves are labelled by variables or constants of F and whose internal nodes are labelled + or ×; its size is its number of leaves, and L(f) is the minimum size of a formula computing f. An arithmetic circuit is a directed acyclic graph whose sources are labelled by variables or constants and whose internal nodes are labelled + or × with fan-in two and unrestricted fan-out (no division); its size is the number of internal nodes, and C(f) is the minimum size of a circuit computing f.

**Theorem** (Main Theorem A). Over every field of characteristic zero,

( n₄ )

L(perm_n) = Ω log n

in particular L(perm_n) = ω(n³).

;

**Theorem** (Main Theorem B). Over every field of characteristic zero,

C(perm_n) ≥ n² log2 log2 n for all sufficiently large n;

500

in particular C(perm_n) = ω(n²).

**Prior work.** Ryser’s formula [10] exhibits perm_n as a depth-3 formula of size O(n²2ⁿ), so L(perm_n) = 2^O⁽ⁿ⁾; no better upper bound is known. On the lower-bound side, Nechiporuk’s method [8] for Boolean formulas was transferred to the arithmetic setting by Kalorkoti [6], who replaced the count of subfunctions by the transcendence degree of the family of coefficients obtained by expanding the polynomial in a block of variables, and deduced L(perm_n) = Ω(n³). Main Theorem A improves this to Ω(n⁴/ log n); Remark I.6.3 shows that this is, up to constant factors, the largest bound that the Nechiporuk–Kalorkoti measure can yield for the permanent, so the bound is optimal for the method. For general circuits the only technique available is Strassen’s degree bound [12] combined with the derivative trick of Baur and Strassen [1]: a size-s circuit for f yields a size-5s circuit for the gradient of f, whose graph is an irreducible variety of degree at most 2⁵^s, so that 5 C(f) ≥ log₂ of the number of isolated points of any affine-linear section of that graph. For polynomials such as power sums this gives Ω(N log d) bounds in N variables of degree d; for the permanent, however, the method reduces to a hard counting problem about the permanental cofactor map X �→ (perm Xˆ^iˆ^j)_(ij), and we are not aware of any bound better than the trivial Ω(n²). Main Theorem B provides a super-quadratic bound. For restricted models much more is known; for instance Raz [9] proved super-polynomial lower bounds for multilinear formulas computing the permanent, and Mignon and Ressayre [7] proved a quadratic lower bound on the determinantal complexity of the permanent in characteristic zero.

**Overview of the proof of Main Theorem A.** Part I. The Nechiporuk–Kalorkoti transfer lemma (Lemma I.2.1) states that if Φ is a formula computing f and Y is a set of variables, then the transcendence degree of the family of coefficients of f expanded in the Y -monomials is at most 4s_Y (Φ) + 2, where s_Y (Φ) is the number of Y -labelled leaves; summing over a partition of the variables into blocks bounds L(f) from below. The new ingredient is the Key Lemma (Lemma I.4.1): for a block consisting of k = Θ(log n) cells in pairwise distinct rows and columns, the coefficient family — a family of padded permanental minors indexed by subsets T of the block — has transcendence degree Ω(n²), i.e. as large as the ambient number of variables allows. Since the blocks can be taken to be Θ(n²/ log n) disjoint “diagonal arcs”, this yields Ω(n⁴/ log n). The Key Lemma is proved by a Jacobian certificate: we evaluate the relevant minors of the Jacobian matrix at an explicit matrix built from a primitive M-th root of unity ω with M = 2^a − 1, factor each Jacobian entry into a product of two independent injection sums (Lemma I.4.2), and evaluate each injection sum in closed form by a character-collapse identity in the square-zero algebra C[x_i]/(x²_i) (Lemma I.4.3). The outcome is that the selected rows of the Jacobian become pairwise distinct characters of Z²_M, scaled by positive factorials; distinct characters are linearly independent, which furnishes a nonvanishing minor. The positivity of the factorial factors is precisely where the argument is permanental: the analogous determinantal certificate vanishes identically.

**Overview of the proof of Main Theorem B, I.** Part II. By Baur–Strassen and the degree bound it suffices to exhibit an affine-linear subspace W ⊆ A²ⁿ² meeting the graph Γ_n of the permanental cofactor map in 2^(Ω()ⁿ²^(log log)ⁿ⁾ isolated points. We work over the algebraic closure K of Q(τ) with its τ-adic valuation and design an explicit valuated “anchor” matrix P ◦(τ) together with a slice of battery variables; the section W freezes all non-battery entries, parametrizes the battery affinely, and pins a family of cofactors. An exact analysis of the minimal-weight “corrections” of the base matching (Theorem II.4.1 and its stacked form Theorem II.7.1) identifies the tight classes of the valuation and shows that all initial coefficients are positive sums with a delete-one generalized Vandermonde structure; consequently, after Hensel lifting (Theorem II.5.1 and Complement II.5.2), counting isolated points of Γ_n ∩W reduces to counting isolated solutions of a purely combinatorial forced-column rook system N_(j,k)(u) = ε_(j,k) on a staggered β × (q + β − 1) board.

**Overview of the proof of Main Theorem B, II.** The forced-column rook system is a mean-field system: by a M¨obius inversion (the Structure Theorem of § II.6.1) each column’s equations involve only that column’s own cells and 2^β −2 global aggregates, and the local system in one column is a complete intersection of multidegree (1, 2,..., β) with no zeros at infinity, hence of degree exactly β!. If the aggregates are symmetric, the β! roots of a local system form a single S_β-orbit; filling s blocks of β! columns with s complete orbits therefore produces a fibre invariant under ∏_i Sym(β!), so that one nondegenerate arranged configuration yields ((β!)!)^s of them (Lemma A). The nondegeneracy of an arranged configuration is equivalent to the nonsingularity of an explicit matrix M (Lemma L); the coupling block of M is a global residue, and the Euler–Jacobi vanishing theorem makes it graded-triangular with universal diagonal blocks (Theorem U), so that the set of bad orbit counts is finite. The remaining germ is resolved by specializing the formal family at orbit count s = 0, which collapses the Schur determinant to a single homogeneous polynomial D_β, the bare-window Jacobian; the Core Theorem (Appendix D) proves D_β̸ ≡ 0 for all β by a row-graded degeneration whose diagonal blocks admit a closed-form determinant. Finally the window length is aligned to the orbit count, q′ = s∗β! + β − 1, so that the certificate is invoked exactly on the windows it covers, and a scaling argument decouples B = Θ(n/β) stacked bands (Theorem II.7.2), multiplying the single-band count.

**Organization.** Part I (§§I.1–I.6) is self-contained and proves Main Theorem A. Part II proves Main Theorem B: §§II.1–II.2 contain the transfer to isolated-point counting, §§II.3–II.4 the valuated design and its tight classes, §II.5 the lifting, §II.6 the single-band counting machinery and the aligned Count Lemma, §II.7 the stacked assembly and the final budget, and §II.8 the synthesis. Appendix A discusses known obstructions, Appendix B records which statements were additionally confirmed by computer algebra, Appendix C contains the full proofs of the auxiliary results of §II.6.4, and Appendix D contains the proof of the Core Theorem.

## Part I: Formula size: L(perm_n) = Ω(n⁴/ log n)

**Theorem.** Let F be any field of characteristic zero and let L(perm_n) denote the minimum number of leaves of an arithmetic formula over F (a rooted binary tree whose leaves are labelled by variables or constants and whose internal nodes are labelled + or ×) computing perm_n =

n

```
         x_(iσ)₍_i₎.
σ∈S_n i=1
```

Then

( n₄ )

L(perm_n) = Ω

.

log n

In particular L(perm_n) = ω(n³).

Together with Ryser’s formula [10], which gives L(perm_n) = 2^O⁽ⁿ⁾ (see the end of Section I.5), the theorem locates the growth rate of L(perm_n) between n⁴/ log n and 2^O⁽ⁿ⁾.

The proof is organized as follows. Section I.1 fixes notation and records the elementary direction of the Jacobian criterion. Section I.2 proves the Nechiporuk–Kalorkoti transfer lemma. Section I.3 sets up a partition of the matrix of variables into Θ(n²/ log n) “diagonal arcs” of size Θ(log n) and identifies the per-arc coefficient family (padded permanental minors). Section I.4 contains the Key Lemma: each arc family has transcendence degree Ω(n²). Section I.5 assembles the theorem, and Section I.6 contains concluding remarks.

Throughout, [n] = {1,..., n}; for a matrix A and index sets R, C, the matrix “A with rows R and columns C deleted” is the submatrix of A on the remaining rows and columns; the permanent of the 0 × 0 matrix is 1. We abbreviate transcendence degree by td.

### I.1 Preliminaries

**Formulas.** A formula Φ over F in variables x₁,..., x_N is a rooted binary tree; each leaf is labelled by a variable or by a constant of F, and each internal node is labelled + or × and has exactly two children. We write ˆΦ for the polynomial computed at the root in the obvious bottom-up fashion, and |Φ| for the number of leaves of Φ. The formula size of f is L(f) := min{|Φ|: ˆΦ = f}.

**Transcendence degree.** For a family C ⊆ F[Z] of polynomials in a set of variables Z, we write td_F C for the transcendence degree over F of the subfield F(C) ⊆ F(Z). We use two standard facts: a field extension generated by N elements has transcendence degree at most N; and the following Jacobian criterion.

**Lemma I.1.1** (Jacobian certificate, characteristic 0). Let F be a field with char F = 0 and let c₁,..., c_r ∈ F[Z]. If some r × r minor of the Jacobian matrix ∂c_i/∂z _i_∈_[_r_]_(, z)_∈_Z is a nonzero element of F[Z], then c₁,..., c_r are algebraically independent over F; that is, td_F{c₁,..., c_r} = r.

Proof. Suppose not, and let P ∈ F[y₁,..., y_r] be a nonzero polynomial of minimal total degree with P(c₁,..., c_r) = 0. Applying ∂/∂z for each z ∈ Z and using the chain rule,

r

(∂_y_iP)(c₁,..., c_r) · ∂c^i

∂z = 0 for every z ∈ Z.

```
  i=1
(                             )
```

Thus the row vector (∂_y₁P)(**c**),..., (∂_y_rP)(**c**), with **c** = (c₁,..., c_r), annihilates the Jacobian matrix over the field F(Z). This vector is nonzero: since deg P ≥ 1 and char F = 0, some ∂_y_iP is a nonzero polynomial, and it has strictly smaller degree than P, so (∂_y_iP)(**c**)̸ = 0 by minimality of deg P. A nonzero vector over F(Z) annihilating the matrix forces every r × r minor to vanish identically, contradicting the hypothesis.

Remark I.1.2 (Base field). In Section I.4 we exhibit a minor with integer coefficients and prove that it is nonzero by evaluating it at a point whose coordinates lie in a cyclotomic field Q(ω). If a polynomial with rational coefficients takes a nonzero value at some point of Q(ω)^N, then it is a nonzero polynomial over Q, hence also nonzero as an element of F[Z] for every field F containing a copy of Q, in particular for every field of characteristic zero. Consequently all transcendence-degree lower bounds proved below hold simultaneously over every characteristic-zero field.

### I.2 The transfer lemma

**Lemma I.2.1** (Nechiporuk–Kalorkoti transfer). Let Φ be a formula computing f, let Y be a set of variables, and let Z be the set of all other variables occurring in Φ. Expand

```
    ∑
f = c_α(Z) Y ^α, c_α ∈ F[Z],
     α
```

the sum being over monomials Y ^α in the variables of Y (only finitely many c_α are nonzero). Let s_Y (Φ) denote the number of leaves of Φ labelled by a variable of Y. Then

td_F{c_α}_α ≤ 4 s_Y (Φ) + 2.

Proof. Write s = s_Y (Φ). If s = 0 then f = c₀ ∈ F[Z] and the coefficient family is a single polynomial, of transcendence degree at most 1 ≤ 2. Assume from now on s ≥ 1.

Let W be the set of Y -labelled leaves, |W| = s, and let P ⊆ Φ be the union of the root-to-leaf paths ending in the leaves of W; thus P is a subtree of Φ whose leaf set is exactly W. Call v ∈ P a branch vertex if both children of v lie in P; a tree with s leaves has at most s−1 branch vertices. Put

V ′ = W ∪{branch vertices of P} ∪{root}, |V ′| ≤ 2s.

Contracting P onto V ′ yields a tree T ′ with vertex set V ′ and at most 2s − 1 edges: each edge e of T ′ joins a vertex v ∈ V ′ to the first vertex v⁺ ∈ V ′ strictly above it in P. Define the gate set of e to consist of all vertices of P lying strictly between v and v⁺, together with v⁺ itself in the single case where v⁺ is the root and the root is not a branch vertex. In this way every vertex of P that is neither a W-leaf nor a branch vertex belongs to the gate set of exactly one edge.

Fix an edge e of T ′ and list its gates w₁,..., w_t in upward order (possibly t = 0). Each w_j is an internal node of Φ lying on P which is not a branch vertex, so exactly one of its two children lies in P; the subtree hanging at the other child contains no Y -leaf and therefore computes some polynomial u_j ∈ F[Z]. If w_j is a +-node it transforms the value g arriving from its P-child into g + u_j; if it is a ×-node, into u_j g. Composing these maps along the path yields an affine map

g �−→ A_e g + B_e, A_e, B_e ∈ F[Z]

(with A_e = 1, B_e = 0 when t = 0).

Let R ⊆ F[Z] be the F-subalgebra generated by the at most 2(2s − 1) = 4s − 2 elements {A_e, B_e: e ∈ E(T ′)}. We claim, by induction upward along T ′, that the polynomial computed at each non-root vertex of V ′ lies in R[Y ], and that f ∈ R[Y ].

Base case. At a leaf w ∈ W the computed value is a variable of Y, which lies in R[Y ]. Induction step at a branch vertex. Let v ∈ V ′ be a branch vertex, with operation ◦∈{+, ×},

and let e₁, e₂ be the two T ′-edges entering v from below, coming from vertices v₁, v₂ ∈ V ′ whose values G₁, G₂ lie in R[Y] by induction. Then the value computed at v equals

(A_e₁G₁ + B_e₁) ◦ (A_e₂G₂ + B_e₂) ∈ R[Y ].

The root. If the root is a branch vertex, the previous step applied at the root exhibits f ∈ R[Y ]. If the root is neither a branch vertex nor a leaf, let e₀ be the unique top edge of T ′, with lower endpoint v₀ and value G ∈ R[Y ]; the gate set of e₀ contains the root, so the affine map A_e₀(·) + B_e₀ accounts for the root’s own operation together with all gates below it, and f = A_e₀G + B_e₀ ∈ R[Y ]. Finally, if the root is itself a W-leaf then Φ is a single leaf and f is a variable of Y.

Since Y ∩ Z = ∅, the expansion of an element of F[Z][Y] in monomials of Y is unique, and the coefficients of an element of R[Y] lie in R. Hence every c_α lies in R, and

```
                (              )
td_F{c_α} ≤ td_F F {A_e, B_e}_e_∈_E₍_T_′₎ ≤ 2(2s − 1) = 4s − 2 ≤ 4s + 2.
```

**Corollary I.2.2** (Partition bound). Let Y₁,..., Y_p be pairwise disjoint sets of variables and let f be a polynomial. For each i, let τ_i be the transcendence degree of the family of coefficients obtained by expanding f in the variables of Y_i (the coefficients being polynomials in all remaining variables). Then for every subset G ⊆ [p],

```
       ∑ τ_i − 2
L(f) ≥         .
       _i_∈_G 4
```

Proof. Fix an optimal formula Φ for f, so that L(f) = |Φ| is its number of leaves. Each leaf carries at most one variable label, and by disjointness of the Y_i that variable belongs to at most one Y_i; hence the leaf sets counted by s_Y_i(Φ), i ∈ G, are pairwise disjoint and L(f) ≥ _i_∈_G s_Y_i(Φ). Applying Lemma I.2.1 to the same formula Φ for each i (with Y := Y_i and Z :=

all other variables occurring in Φ) gives s_Y_i(Φ) ≥ (τ_i − 2)/4. Summing over i ∈ G completes the proof.

### I.3 Arc blocks and padded permanental minors

Fix n and a block size k ≤ n. For 0 ≤ r ≤ n − 1 let

D_r = (i, 1 + ((i − 1 + r) mod n)): i ∈ [n]

be the r-th cyclic diagonal of the grid [n]×[n]. The sets D₀,..., D_n₋₁ partition the grid, and each of them is the support of a permutation matrix. Cut each D_r into ⌊n/k⌋ arcs of k consecutive cells (namely, for 0 ≤ j ≤⌊n/k⌋− 1, the cells of D_r with row indices jk + 1,..., jk + k), and place the at most k−1 remaining cells of each diagonal (those with row index exceeding k⌊n/k⌋) into a residual set. This produces p₀ = n ⌊n/k⌋

pairwise disjoint arc blocks, each consisting of k cells with pairwise distinct rows and pairwise distinct columns, together with residual cells; all together they partition the n² variables. Only the arc blocks will be used, via the subset G in Corollary I.2.2.

**Lemma I.3.1** (Symmetry). Let Y = {(a₁, b₁),..., (a_k, b_k)} be any set of k cells with pairwise distinct rows and pairwise distinct columns. The transcendence degree of the coefficient family obtained by expanding perm_n in the variables of Y equals the corresponding quantity for the diagonal prefix Y₀ = {(1, 1),..., (k, k)}.

Proof. Choose π, ρ ∈ S_n with π(a_j) = j and ρ(b_j) = j for j ∈ [k]; this is possible since the a_j are distinct and the b_j are distinct. The substitution x_(ab) �→ x_π₍_a₎_ρ₍_b₎ is a bijective relabelling of the variables, hence induces an F-algebra automorphism Ψ of F[x_(ab)]; it maps perm_n to perm_n, because permuting rows and columns leaves the permanent unchanged, and it maps the variables of Y bijectively onto the variables of Y₀ and the remaining variables bijectively onto the remaining variables. Applying Ψ to the expansion perm_n = ∑_α c_αY ^α gives perm_n = ∑_α Ψ(c_α)Y ^α

₀, so the coefficient family for Y₀ is the image under Ψ of the coefficient family for Y. Automorphisms preserve transcendence degree.

**The chunk family.** Let Y₀ = {(1, 1),..., (k, k)} (the chunk) and let Z denote the remaining n² − k variables. Since perm_n is multilinear and the chunk cells lie in distinct rows and distinct columns, the monomials of perm_n in the chunk variables are exactly ∏_i_∈_T x_(ii) for T ⊆ [k], and

perm_n =

T⊆[k] i∈T

where x_(ii) c_T,

c_T := perm X with rows and columns T deleted, and x_(ii) �→ 0 for i ∈ [k] \ T ∈ F[Z].

Indeed, the permutations contributing to the coefficient of ∏_i_∈_T x_(ii) are exactly those using all chunk cells of T and avoiding all other chunk cells; deleting the rows and columns indexed by T accounts for the former, and the substitution x_(ii) �→ 0 (i ∈ [k] \ T) accounts for the latter. We write

τ_n(k) := td_F{c_T: T ⊆ [k]},

so that, by Lemma I.3.1, every arc block has coefficient family of transcendence degree exactly τ_n(k).

For the Jacobian computation we record the following: for a non-chunk cell (a, b) with a, b /∈ T,

∂c_T

= perm X with rows T ∪{a} and columns T ∪{b} deleted, and x_(ii) �→ 0 (i ∈ [k] \ T), ∂x_(ab)

(I.3.1) since the permanent is multilinear with ∂ perm /∂x_(ab) equal to the permanental minor at (a, b), and the padding substitution commutes with this differentiation (the padded variables are distinct from x_(ab)). (If a ∈ T or b ∈ T, the variable x_(ab) does not occur in c_T and the derivative is 0.)

### I.4 The Key Lemma

**Lemma I.4.1** (Key Lemma). There is an absolute constant n₀ such that for all n ≥ n₀ and every integer k with 2 log₂ n + 4 ≤ k ≤ n/2,

```
         3                  3
τ_n(k) ≥ 64 (n − k + 1)² ≥ 256 n².
```

#### I.4.1 The evaluation point

Fix n and k as in the statement and put m := n − k (≥ n/2). Let

a := ⌊log₂(m + 1)⌋ (so 2^a ≤ m + 1 < 2^a⁺¹), M := 2^a − 1 (odd, ₂ ^m⁺¹ ≤ 2^a, M ≤ m),

and let ω ∈ C be a primitive M-th root of unity. For n ≥ n₀ (any n₀ ≥ 2¹⁰ works) we have m ≥ n/2 ≥ 2⁹ and hence a ≥ 9; moreover m + 1 ≤ n, so

2(a − 1) ≤ 2 log₂(m + 1) − 2 ≤ 2 log₂ n ≤ k.

We may therefore fix two disjoint subsets I₁ = {α₁ < · · · < α_a₋₁} and I₂ = {β₁ < · · · < β_a₋₁} of [k]. Define weight functions g, h: I₁ ∪ I₂ → Z_≥₁ by

g(α_j) = 2^j⁻¹, g(β_j) = 2^j⁻¹, h(α_j) = 2^j⁻¹, h(β_j) = 2^j (1 ≤ j ≤ a − 1),

and for B ⊆ I₁ ∪ I₂ write σ_g(B) = ∑_i_∈_B g(i) and σ_h(B) = ∑_i_∈_B h(i).

Define a point P #, an n×n matrix with entries in Q(ω), whose rows and columns are indexed by the chunk indices 1,..., k followed by the bottom indices k + u for u ∈ [m]:

- top-left k × k block: identically 0 (in particular all pad entries x_(ii), i ∈ [k], are 0);
- top-right cross: P #[ i, k +u] = ω ^g⁽^i⁾^u for i ∈ I₁ ∪I₂ and u ≤ M; all other top-right entries are 0 (i.e. for u > M, and for i /∈ I₁ ∪ I₂ the whole row is set to 0; its value is irrelevant, since such rows i lie in T_K = [k] \ K and will always be deleted);
- bottom-left cross: P #[ k + u, i] = ω ^h⁽^i⁾^u for i ∈ I₁ ∪ I₂ and u ≤ M; all other bottom-left entries are 0;
- bottom-right m × m block: all entries equal to 1.

We shall use only the following part of the Jacobian matrix of the family {c_T }:

- **rows** indexed by T_K := [k] \ K for K ⊆ I₁ ∪ I₂;
- **columns** indexed by the bottom-block cells (k+s, k+t) with s, t ∈ [M] (these are genuine variables of Z, since only the k chunk-diagonal cells are excluded from Z, and M ≤ m).

By (I.3.1), and because all pad entries of P # are already 0, the corresponding Jacobian entry evaluated at P # equals

]|||P #

J T_K, (k + s, k + t) = perm

NK,s,t,

(I.4.1)

where N_(K,s,t) is the matrix P # with rows T_K ∪{k + s} and columns T_K ∪{k + t} deleted.

#### I.4.2 Exact evaluation of the entries

Throughout we set κ := |K| ≤ 2(a − 1), and we freely identify [M] = {1,..., M} with Z_M via u �→ u mod M (legitimate because every quantity ω^(γu) depends only on u mod M).

**Lemma I.4.2** (Factorization). Let K ⊆ I₁ ∪ I₂ with κ = |K| ≤ m − 1, and let s, t ∈ [M]. Then

∑ ∏ ωg(i)π(i)

perm(N_(K,s,t)) = (m − 1 − κ)!

∑ ∏ ωh(i)ρ(i)

```
                                                         ,
π: K↪[M]\{t} i∈K             ρ: K↪[M]\{s} i∈K
```

where both sums range over injections (an empty set of injections, which occurs when κ > M −1, contributes the value 0; for K = ∅ each sum equals 1).

Proof. The rows of N_(K,s,t) are indexed by K ⊔{k + u: u ∈ [m] \ {s}} and its columns by K ⊔{k + v: v ∈ [m] \ {t}}. Consider a bijection φ from rows to columns whose associated product of entries is nonzero.

A top row i ∈ K has nonzero entries only in columns k+v with v ≤ M and v̸ = t (the top-left block of P # is zero, and the top-right cross entries vanish for v > M). Hence the restriction of φ to the rows in K determines an injection π: K ↪ [M] \ {t}, contributing the entry product

i∈K ωg(i)π(i).

Dually, a top column i ∈ K can only be hit by a bottom row k + u with u ≤ M and u̸ = s (again the top-left block is zero and the bottom-left cross entries vanish for u > M). Hence the restriction of φ⁻¹ to the columns in K determines an injection ρ: K ↪ [M] \ {s}, contributing

i∈K ωh(i)ρ(i).

The bottom columns used by π and the bottom rows used by ρ are independent resources; after they are fixed, the remaining m − 1 − κ bottom rows must be matched bijectively with the remaining m − 1 − κ bottom columns, and every such matching lies inside the all-ones block, contributing a factor 1. There are (m − 1 − κ)! matchings. Conversely, every triple (injection π, injection ρ, bijective completion) arises from exactly one bijection φ with nonzero entry product. Summing the products over all φ gives the stated identity.

The two injection sums are completely decoupled, and each is evaluated in closed form by the following character computation, which is the heart of the proof.

**Lemma I.4.3** (Character collapse). Let M ≥ 2, let ω ∈ C be a primitive M-th root of unity, let K be a finite set with integer weights (γ_i)_i_∈_K, and put κ = |K| and σ(B) := ∑_i_∈_B γ_i. Assume

σ(B)̸ ≡ 0 (mod M) for every nonempty B ⊆ K.

Then κ ≤ M − 1, and for every t ∈ Z_M,

(I.4.2)

```
    ∑
             ω∑^i∈^K ^γ^i^π⁽^i⁾ = (−1)^κ κ! ω ^(t σ)⁽^K⁾.
π: K↪Z_M\{t}
```

Proof. First, (I.4.2) forces κ ≤ M − 1: order K as i₁,..., i_κ and consider the κ + 1 prefix sums 0, γ_i₁, γ_i₁ +γ_i₂,...; if κ ≥ M, two of them would be congruent modulo M, and the corresponding nonempty block B = {i_p₊₁,..., i_q} would satisfy σ(B) ≡ 0 (mod M).

Work in the C-algebra

S := C[x_i: i ∈ K]/(x²_i: i ∈ K),

which has C-basis {x_B := ∏ _i_∈_B _x_i: B ⊆ K}; write [x_B] for the operator extracting the coefficient of x_B. For u ∈ Z_M set L_u := ∑_i_∈_K x_i ω^γ^i^u ∈ S.

- (a) Injection sums are coefficients. For any subset E ⊆ Z_M,

```
     ∏             ∑ ∑_i_∈_K γ_iπ(i).
[x_K] (1 + L_u) =      ω
    u∈E          π:K↪E
```

Indeed, expanding the product, each factor indexed by u contributes either 1 or a single term x_iω^γ^i^u; the coefficient of x_K collects exactly those choices in which each i ∈ K is selected precisely once, necessarily at pairwise distinct values of u, i.e. the injections π: K ↪ E (with π(i) the index of the factor contributing x_i).

- (b) The full product equals 1. Let P := ∏_u_∈_Z_M (1 + L_u). The assignment x_i �→ ω^γ^ix_i extends to an algebra automorphism of S which maps L_u to L_u₊₁; it therefore permutes the factors of P cyclically and fixes P. On the other hand it multiplies the coefficient of x_B by ω^σ⁽^B⁾. Hence [x_B]P = ω^σ⁽^B⁾ [x_B]P for every B, so [x_B]P = 0 whenever σ(B)̸ ≡ 0 (mod M), which by (I.4.2) is the case for every nonempty B. Since [x_∅]P = 1, we conclude P = 1 in S.
- (c) Dividing out one factor. The element L_t is nilpotent with L^κ_t⁺¹ = 0 (every monomial of degree κ+1 in the x_i repeats a variable), so 1+L_t is invertible with (1+L_t)⁻¹ = ∑^κ_r₌₀(−1)^rL r_t. Therefore

```
                                   κ
  ∏                               ∑
        (1 + L_u) = (1 + L_t)⁻¹P = (−1)^rL ^r_t .
u∈Z_M\{t}                         r=0
```

Extracting [x_K], only the term r = κ contributes, and by the multinomial expansion (all κ! orderings of the κ distinct variables)

```
             ∏
[x_K] L^κ_t = κ! ω^γ^i^t = κ! ω^(tσ)⁽^K⁾.
            i∈K
```

Combining with (a) applied to E = Z_M \ {t} yields the claim.

**Corollary I.4.4** (Entries are scaled characters). Let K ⊆ I₁ ∪ I₂ be such that condition (I.4.2) holds modulo M for both weight systems g|_K and h|_K. Then for all s, t ∈ [M],

```
 [                  ]|||
                         = γK ω t σ_g(K)+s σ_h(K),
J T_K, (k + s, k + t) _P #                           γ_K := (m − 1 − κ)! (κ!)² > 0.
```

Proof. By Lemma I.4.3 (applied to the weights g|_K) we have κ ≤ M − 1 ≤ m − 1, so the hypothesis of Lemma I.4.2 is satisfied. Combining (I.4.1), Lemma I.4.2, and Lemma I.4.3 — once with weights g|_K and excluded residue t, once with weights h|_K and excluded residue s — gives

```
  [                    ]|||P #                   (                      (
J T_K, (k + s, k + t) = (m − 1 − κ)! · (−1)^κκ! ω^(tσ)^g⁽^K⁾) · (−1)^κκ! ω^(sσ)^h⁽^K⁾),
```

and the two signs (−1)^κ multiply to +1.

#### I.4.3 The arithmetic design

Encode subsets B ⊆ I₁ ∪ I₂ by the pair of integers

```
       ∑                   ∑
x_B :=      2^j⁻¹, y_B :=       2^j⁻¹, x_B, y_B ∈ [0, 2^a⁻¹).
      j: α_j∈B            j: β_j∈B
```

The map B �→ (x_B, y_B) is a bijection onto [0, 2^a⁻¹)², and by construction

σ_g(B) = x_B + y_B, σ_h(B) = x_B + 2y_B.

**(F1) The weight system** g **never vanishes.** For nonempty B we have 1 ≤ σ_g(B) ≤ 2(2^a⁻¹ − 1) = M − 1, so σ_g(B)̸ ≡ 0 (mod M). Thus (I.4.2) holds for g on every K ⊆ I₁ ∪ I₂.

**(F2) Bad sets for** h **are large and few.** Call a nonempty B ⊆ I₁ ∪ I₂ bad if σ_h(B) ≡ 0 (mod M). Since 1 ≤ σ_h(B) ≤ 3(2^a⁻¹−1) < 2M, badness is equivalent to x_B+2y_B = M = 2^a−1. Writing w(·) for the binary digit sum and using subadditivity w(p + q) ≤ w(p) + w(q) together with w(2y) = w(y), a bad B satisfies

|B| = w(x_B) + w(y_B) ≥ w(x_B + 2y_B) = w(2^a − 1) = a.

Moreover the solutions of x + 2y = 2^a − 1 with x, y ∈ [0, 2^a⁻¹) are exactly y ∈ [2^a⁻², 2^a⁻¹) with x = M − 2y; hence there are exactly 2^a⁻² bad sets.

**(F3) The good family is large.** Let

G := {K ⊆ I₁ ∪ I₂: no subset B ⊆ K is bad}.

Every K ∈G satisfies (I.4.2) for g (by (F1)) and for h (by the definition of G). Each bad B is contained in exactly 2⁽²^a⁻²⁾−|^B| ≤ 2^a⁻² subsets of I₁ ∪ I₂, so by a union bound over the 2^a⁻² bad sets,

```
|G| ≥ 2²^a⁻² − 2^a⁻² · 2^a⁻² = ³₄ 2²^a⁻².
                      (                              )
```

**(F4) Distinct character pairs.** The map K �→ σ_g(K) mod M, σ_h(K) mod M is injective on subsets of I₁ ∪ I₂. Indeed, u := σ_g(K) = x_K + y_K lies in [0, M − 1], so u is determined by its residue; next, σ_h(K) − σ_g(K) = y_K lies in [0, 2^a⁻¹) ⊆ [0, M), so y_K is the unique representative in [0, M) of the residue (σ_h(K)− σ_g(K)) mod M; finally x_K = u−y_K, and (x_K, y_K) determines K.

#### I.4.4 Proof of the Key Lemma

Proof of Lemma I.4.1. Consider the submatrix of the Jacobian matrix of the family {c_T }_T_⊆_[_k_], evaluated at P #, with rows indexed by {T_K: K ∈G} and columns indexed by {(k + s, k + t): (s, t) ∈ [M]²}. By (F1), (F3) and Corollary I.4.4, the row corresponding to K ∈G is

γ_K · χ_K, χ_K(s, t) := ω ^(tA)^K⁺^(sB)^K, (A_K, B_K) := σ_g(K), σ_h(K) mod M, with γ_K > 0. As (s, t) ranges over [M]² ∼= Z_M × Z_M, the function χ_K is exactly the character (s, t) �→ ω^(tA)^K⁺^(sB)^K of the group Z²_M, evaluated at all group elements. By (F4) the pairs (A_K, B_K), K ∈G, are pairwise distinct, so the χ_K are pairwise distinct characters of Z²_M; distinct characters of a finite abelian group are linearly independent over C (orthogonality:

₍_(s,t)₎ χ(s, t)χ′(s, t) = M²δ_(χ,χ)′). Hence the displayed submatrix has rank |G| over C, and therefore some |G| × |G| minor of it is nonzero.

That minor is the evaluation at the point P # of the corresponding |G| × |G| minor of the Jacobian matrix of the family {c_T }, which is a polynomial in the variables Z with integer coefficients. Being nonzero at a point of Q(ω)|^Z|, it is a nonzero polynomial, and hence nonzero over every characteristic-zero field F (Remark I.1.2). By Lemma I.1.1 the |G| polynomials c_T_K, K ∈G, are algebraically independent over F. Using (F3) and 2^a > ^m₂⁺¹ we conclude

τ_n(k) ≥|G| ≥ ³ ₄ · 2²^a⁻² = ³ ₁₆ (2^a)² ≥ ³ ₆₄(m + 1)² = ³ ₆₄(n − k + 1)² ≥ ³ ₂₅₆ n²,

the last inequality because n − k + 1 > n − k ≥ n/2 for k ≤ n/2.

### I.5 Assembly: proof of the Theorem

Proof of the Theorem. Let n ≥ max(n₀, 2¹²) and set k := ⌈2 log₂ n⌉ + 4; then 2 log₂ n + 4 ≤ k ≤ n/2. Apply Corollary I.2.2 to f = perm_n with the partition of the n² variables into the p₀ = n⌊n/k⌋ arc blocks of Section I.3 together with the residual cells (taken, say, as singleton blocks), and with G the set of arc blocks. Each arc block consists of k cells in pairwise distinct rows and pairwise distinct columns, so by Lemma I.3.1 and Lemma I.4.1 its associated transcendence degree is τ_i = τ_n(k) ≥ ₂₅₆³n². Hence, using ⌊n/k⌋≥ n/(2k) for k ≤ n/2 and³

1

₂₅₆n² − 2 ≥ ¹⁰⁰ ⁿ²

for all large n,

```
( ₃      )                             ( n₄ )
                     1
 ₂₅₆n² − 2 ≥ n · ⁿ ₂_k · ¹⁰⁰ ⁿ² n⁴
```

L(perm_n) ≥ p⁰

```
                       = 800 k = Ω          ,
4               4                     log n
```

because k = Θ(log n). Since n⁴/ log n = ω(n³), this proves the Theorem.

For completeness of the picture, Ryser’s formula

n

perm_n = (−1)ⁿ

```
        (−1)|^S|       x_(ij)
∅̸=S⊆[n]        i=1 j∈S
```

is a depth-3 formula of size O(n²2ⁿ), so L(perm_n) = 2^O⁽ⁿ⁾. Thus

( n₄ )

Ω log n

### I.6 Remarks

≤ L(perm_n) ≤ 2^O⁽ⁿ⁾.

Remark I.6.1 (Where the hypotheses are used). Characteristic zero enters three times: in Lemma I.1.1 (the minimal-degree differentiation argument), in Remark I.1.2 (so that evaluations in Q(ω) certify nonvanishing over F), and through the positivity of the factorial factors γ_K = (m − 1 − κ)! (κ!)² in Corollary I.4.4: over a field of small positive characteristic these factorials could vanish and the certificate would be destroyed.

Remark I.6.2 (The argument is genuinely permanental). For the determinant, the analogue of the factor (m−1−κ)! in Lemma I.4.2 is the signed sum over the completions inside the all-ones block, i.e. up to sign the determinant of an all-ones block, which vanishes as soon as m−1−κ ≥ 2 — and in the range of parameters used above one always has m − 1 − κ ≥ m − 1 − 2(a − 1) ≥ 2. Every entry of the analogous certificate would therefore vanish at P #, and the certificate would be destroyed. The positive sum over the (m − 1 − κ)! completions inside the all-ones block — precisely where the determinant would cancel — is the permanental leverage of the argument. Remark I.6.3 (The ceiling of the measure). The measure ∑_(blocks) td(coefficient family) used in Corollary I.2.2 is capped by ∑_i min 2|^Y^i|, n²), which over all partitions of the n² cells is O(n⁴/ log n), attained by blocks of size Θ(log n). The bound proved here therefore matches, up to constants, the largest bound this measure can yield for the permanent.

Remark I.6.4 (An upper bound on τ_n(k)). The quantity τ_n(k) obeys the upper bound

τ_n(k) ≤ n² − k − (2n − k − 2) = (n − 1)² + 1.

Indeed the coefficient family {c_T } is preserved by the (2n − k − 1)-dimensional torus action

```
{                                   ∏             }
  x_(ab) �→ λ_aµ_b x_(ab) : λ_iµ_i = 1 (i ≤ k), _(a>k) λ_aµ_a = 1 ,
```

which acts on the space of Z-variables over F with generic orbits of dimension 2n−k −2, forcing the generic fibers of the coefficient map to have dimension at least 2n − k − 2. In the range k ≤ n/2 used above, the lower bound ³₆₄(n−k+1)² of Lemma I.4.1 is therefore within a constant factor of optimal. This upper bound is not needed for the Theorem.

## Part II: Circuit size: C(perm_n) = Ω(n² log log n)

### Overview and roadmap

**Problem.** Let F be a field of characteristic zero. An arithmetic circuit over F in the variables x₁,..., x_m is a directed acyclic graph whose sources are labelled by variables or field constants and whose internal nodes are labelled + or × (fan-in two, fan-out unrestricted, no division); its size is the number of internal nodes. For n ≥ 1 let C(perm_n) denote the minimum size of an arithmetic circuit computing perm_n(x) =

n

```
         x_(i,σ)₍_i₎.
σ∈S_n i=1
```

Is C(perm_n) = ω(n²)?

This part gives an unconditional proof of the following explicit form.

**Theorem.** Over every field of characteristic zero,

C(perm_n) ≥ n² log2 log2 n for all sufficiently large n;

500

in particular C(perm_n) = ω(n²).

**Roadmap.** The proof has the following layers: the transfer to isolated-point counting (§II.1–§II.2, Baur–Strassen together with the Strassen degree bound); the explicit valuated design and its exact tight-class analysis (§II.3–§II.4); lifting from initial systems to the permanental section (§II.5); the single-band counting machinery (§II.6) — orbit seeds, Euler–Jacobi universality (Theorem U), and the certificate theorem Cert(β), whose core is the bare-window Jacobian theorem D_β̸ ≡ 0, proved by an s = 0 specialization and a row-graded block triangularization with closed-form level blocks; the equivariant aligned Count Lemma (§II.6.5), which converts one nondegenerate arranged window into ((β!)!)^s isolated points of a single fiber; and the stacked-band assembly (§II.7): Theorem II.7.1 (stacked tight classes), Proposition B (generic smoothness), and Theorem II.7.2 (band decoupling by scaling), which multiply the single-band count across B = ⌊n/(3(β + 2))⌋ bands.

**Why the windows are aligned.** A natural but flawed route would select, at a fixed band length q, an orbit count s∗ ∈ [q/(2β!), q/β!] dodging the finite bad set B(β). Since

q − β + 1 − s∗β! ≡ q − β + 1 (mod β!)

can never be driven to 0 by the choice of s∗ alone, this leaves Θ(q) unused full (“reservoir”) columns inside the window, whereas the certificate Cert(β) is proved exactly for windows consisting of s complete orbit blocks plus bare head/tail — and its mechanisms genuinely fail in the presence of reservoir columns (incomplete root ensembles break Theorem U’s product formula; the s = 0 specialization no longer collapses to D_β; idle columns v = 0 are rank-1 degenerate in their own-cell jet, and the coupling matrix C(v) diverges as v → 0). The proof below removes the mismatch by inverting the quantifiers: the orbit count s∗ /∈B(β) is chosen first, and every band is then instantiated at the aligned length q′ = s∗β!+β −1, so that the full columns number exactly s∗β! and every instantiated window has zero reservoir columns. Thus Cert(β) is invoked strictly within its proved scope. The band length is a free design parameter (every statement in §II.3–§II.5 and §II.7 is parametric in q), so the only costs are a factor ≤ 2 in the per-band column budget and an additive sweep loss, both absorbed into the final constant. The choice is possible because B(β) is finite with an explicit cardinality bound — no bound on the location of its elements is needed, since the candidate interval for s∗ grows linearly with the budget Q while |B(β)| is independent of Q (§II.6.5).

**Conventions.** Throughout, K denotes the algebraic closure of F₀(τ) with F₀ = Q, equipped with the τ-adic valuation v (normalized by v(τ) = 1), valuation ring R and residue field k₀ = Q. Since any circuit over F is a circuit over an extension of F containing K’s ingredients, and perm_n has rational coefficients, it suffices to prove the lower bound for circuits over K (base change can only decrease circuit size).

### II.1 Baur–Strassen

**Lemma II.1.1.** If f ∈ K[x₁,..., x_N] has a circuit of size s, then there is a circuit of size at most 5s computing f and all N partial derivatives ∂f/∂x_i simultaneously.

Proof. We induct on s. For s = 0, f is a variable or a constant. For s ≥ 1 pick a bottom gate g = u ◦ v (with u, v sources). Replace g by a fresh variable y: the new circuit has size s − 1 and computes a polynomial f′ with f = f′(x, g(x)). By induction there is a circuit D′ of size at most 5(s − 1) computing f′ and all its partials. Build D as follows: one gate recomputes g and feeds every former use of y; then

```
       ||||   ||||
∂f = ∂f′ + ∂f′ · ∂g
                    ,
∂x_i ∂x_i _y₌_g ∂y _y₌_g ∂x_i
```

and ∂g/∂x_i̸ = 0 for at most the two labels u, v, with ∂g/∂u ∈{1, v} and ∂g/∂v ∈{1, u} (treating u, v as the two formal input wires; if they coincide as variables, only one correction is needed and the count only improves). The corrections cost at most 4 gates (at most 2 products and at most 2 sums). The total is at most 5(s − 1) + 5 = 5s.

Applied to perm_n: by multilinearity,

(X_ˆ_i_ˆ_j)

∂ perm_n

= Φ_(ij)(X) := perm

,

∂x_(ij) the (i, j) permanental cofactor. Hence a size-s circuit for perm_n yields a circuit with at most 5s internal nodes computing the cofactor map Φ: Aⁿ² → Aⁿ².

### II.2 Strassen’s degree bound and the master inequality

For an affine variety V (pure-dimensional or not), deg V denotes the sum of the degrees of its irreducible components. We use three standard facts over an algebraically closed field of characteristic zero.

(F1) If V is irreducible and h has degree d with V̸ ⊆{h = 0}, then deg(V ∩{h = 0}) ≤ d deg V (the sum being over all components; B´ezout in the refined form, e.g. [3, §8.4] or [2, Lemma 8.28]).

(F2) For an affine-linear map π, deg π(V) ≤ deg V.

(F3) For any affine-linear subspace W, the number of points isolated in V ∩ W is at most deg V (apply (F1) repeatedly to the hyperplanes cutting out W: at each step each component either lies inside the hyperplane or is cut properly, and isolated points of the final intersection are components).

**Lemma II.2.1.** Let a circuit with m product gates compute polynomials f₁,..., f_k. Then W = {(x, f(x)): x ∈ K^N} is closed, irreducible, of dimension N, and deg W ≤ 2^m.

Proof. Introduce a variable z_g per product gate, in topological order. Every wire value is an affine-linear combination of 1, x, z_(\<g) (sum gates preserve this). Let V ⊆ A^N⁺^m be cut out by the m quadratic equations z_g −P_gQ_g = 0 with P_g, Q_g affine-linear in (x, z_(\<g)). The projection to x is an isomorphism onto A^N (the gate semantics determine z), so V is irreducible of dimension N. Cutting the quadrics in topological order, each intermediate locus is the graph of a polynomial map A^N⁺^m⁻^j → A^j, hence irreducible and not contained in the next quadric; so by (F1) iterated, deg V ≤ 2^m. Each f_i is an affine-linear function on V; now apply (F2) to (x, z) �→ (x, λ(x, z)) with λ = (f₁,..., f_k).

**Corollary II.2.2** (master inequality). Let Γ_n = {(X, Φ(X))} ⊆ A²ⁿ² over K. For every affine-linear subspace W ⊆ A²ⁿ²,

C(perm_n) ≥ ¹₅ log₂ #{isolated points of Γ_n ∩ W}.

Proof. Combine Lemma II.1.1, Lemma II.2.1 and (F3).

Everything below constructs a subspace W with many isolated points.

### II.3 The design

Fix a window size β and a block count q; the single-band design below is the building block, stacked to full density in §II.7 (where the final parameters are fixed). All weights are integers and all units positive rationals. We index rows and columns by disjoint intervals of [n] in the following roles (any placement with the stated disjointness works; the sizes add up to at most n for β = q = n/10):

- battery rows W = {r₁,..., r_β};
- battery columns / zone rows Z = {z₁,..., z_β₊_q}: the column z_r₊_j carries the battery cell of block j in row r (see below), and the matrix row with the same index z is a zone row;
- pool rows P = {p₁,..., p_β₊₂};
- target rows T_ρ = {ρ₁,..., ρ_q} and target columns Y = {y₁,..., y_β}.

**Battery.** Block j ∈ [q] consists of the β cells b_(r,j) := (r_r, z_r₊_j), r = 1,..., β. (Thus block j’s columns are z₁₊_j,..., z_β₊_j; two cells share a column iff r + j = r′ + j′, and then they lie in different rows, so the transversal monomials below take at most one cell per row and per column.) The slice variables u_(r,j) sit at these cells with τ-weights µ ≡−5: on the slice, x_b_(r,j) = τ ⁻⁵u_(r,j).

**Anchor** P ◦(τ). All other cells are as follows (an absent cell is a structural zero):

- base: (i, i) for every i ∈ [n], weight 0, unit 1;
- uplinks: (z, p) for z ∈ Z, p ∈ P: weight 2, unit 1;
- services: (p, x) for p ∈ P, x ∈ W: weight 3, unit w_p, the w_p being pairwise distinct positive rationals;
- card-uplinks: (y_ℓ, p) for ℓ ∈ [β]: weight 2 if p = p_ℓ (the designated card station q(y_ℓ) := p_ℓ), else weight 9; unit 1;
- rooted pickups: (z₁₊_j, ρ_j) for j ∈ [q]: weight 5, unit 1 (so z₁ is never used as a battery column or pickup row; this slack is harmless);
- station-to-target-rows: (p, ρ_j): weight 9, unit w_p.

**The section** W. This is the affine subspace to be fed into Corollary II.2.2: freeze x at P ◦(τ) off the battery; put x_b_(r,j) = τ ⁻⁵u_(r,j) (an affine parametrization of the slice); and pin the outputs

Φ_ρ_j_(, y)_ℓ(X) = γ_(j,ℓ) τ ⁵, j ∈ [q], ℓ ∈ [β],

with γ_(j,ℓ) ∈ k₀ to be chosen (Lemma E). This is an affine-linear subspace of A²ⁿ²

_K: it consists of n² − βq coordinate pins on X, an affine chart on the battery, and βq coordinate pins on the Y -coordinates.

### II.4 Exact tight-class analysis

For a target t = (ρ_j, y_ℓ) and a transversal battery set A (that is, |A| = k ≤ β, with distinct rows, distinct columns, and rows and columns distinct from those of t — automatic here), define

coef(t, A) := perm P ◦ with rows/cols of {t} ∪ A deleted, all remaining battery cells → 0,

so that on the slice Φ_t = ∑_A coef(t, A) τ −⁵|^A| u^A.

**Theorem II.4.1** (tight classes). With the design of §II.3:

1. v(coef(t, A)) − 5k ≥ 5 for every A, with equality if and only if k ≥ 1 and z₁₊_j ∈ cols(A);
2. in the tight case the initial coefficient (the coefficient of τ ⁵^k⁺⁵ in coef(t, A), equivalently of τ ⁵ in coef(t, A) τ ⁻⁵^k) equals

```
                         (            )
c_(ℓ,k) = w_p_ℓ k! (k − 1)! e_k₋₁ {w_p}_p_∈_P_(\{)_p_ℓ_} > 0,
```

independently of which tight A (of size k) is taken;

3. the β × β matrices C⁽^j⁾ = (c_(ℓ,k))_(ℓ,k) are invertible (and do not depend on j).

Proof. Write the minor as base-diagonal plus corrections. Deleting the rows {ρ_j} ∪ rows(A) and the columns {y_ℓ} ∪ cols(A) leaves a matrix in which every remaining row has its base cell except the displaced rows S = {y_ℓ}∪cols(A) (their base columns are deleted; recall that deleting column z displaces row z, and deleting column y_ℓ displaces row y_ℓ), and every remaining column is covered by its base cell except the unclaimed columns T = {ρ_j} ∪ rows(A). A permutation contributing to the minor is the base matching outside a correction: a bijection from S to T realized by chains of designed non-base cells.

The designed support allows exactly the following moves: a zone row z may go to a pool column p (uplink; then row p is displaced onto the services/station cells); a pool row p may go to a column in W or to a column ρ_j; the row y_ℓ may go to a pool column; and the zone row z₁₊_j may go directly to column ρ_j. Rows in W have no non-base cells, and no other row is displaced, so corrections never pass through them; consequently every correction decomposes into disjoint chains of length one or two:

y_ℓ → p → x (x ∈ rows(A)), z → p → x, z → p → ρ_j, y_ℓ → p → ρ_j, z₁₊_j → ρ_j.

The weights are: 2 + 3 = 5 for the first two types; 2 + 9 = 11 for the third and fourth; 5 for the fifth; and y_ℓ → p costs 2 only for p = p_ℓ (else 9). The correction must match S = {y_ℓ} ∪ cols(A) (of size k + 1) onto T = {ρ_j} ∪ rows(A). The column ρ_j can be reached only by the pickup (cost 5, requiring z₁₊_j ∈ S, i.e. z₁₊_j ∈ cols(A)) or through a station (cost 11). Hence the minimum total weight is 5(k + 1), achieved precisely when z₁₊_j ∈ cols(A), via: the pickup; the chain y_ℓ → p_ℓ → x for some x ∈ rows(A); and the remaining k − 1 zone rows routed through pairwise distinct stations̸ = p_ℓ onto the remaining k−1 unclaimed W-columns. If z₁₊_j /∈ cols(A) (including the case k = 0), the minimum is at least 5k + 11 > 5k + 5 — a margin of at least 6. This proves (1), and shows that the minimum is attained only by the described matchings. (Optimal corrections contain no cycles: every designed non-base cell has weight ≥ 2 > 0, so a cyclic exchange strictly increases the weight; hence the optimal correction is a disjoint union of source-to-sink chains, and the chain taxonomy above is exhaustive for tight chains — the type y_ℓ → p → ρ_j has weight ≥ 11, hence is never tight — because W-rows and all remaining rows carry no non-base cells.)

Unit bookkeeping: the pickup and the card-uplink have unit 1; the card station p_ℓ serves one of the k unclaimed W-columns (k choices, unit w_p_ℓ); the remaining k −1 zone rows are matched to a (k − 1)-subset Q ⊆ P \ {p_ℓ} of stations in one of (k − 1)! ways, and those stations serve the remaining k − 1 unclaimed columns in one of (k − 1)! ways, contributing ∏_p_∈_Q w_p. Summing over Q gives c_(ℓ,k) = w_p_ℓ · k · (k − 1)!² e_k₋₁(w_P_\_p_ℓ) = w_p_ℓ k! (k − 1)! e_k₋₁(w_P_\_p_ℓ).

All terms are positive, so there is no cancellation. This proves (2).

For (3): the matrix C⁽^j⁾ has rows w_p_ℓ k!(k − 1)! e_k₋₁(w \ w_p_ℓ); dividing row ℓ by w_p_ℓ > 0 and column k by k!(k − 1)! > 0 leaves E := e_k₋₁(w_P_\_p_ℓ) _(ℓ,k)_∈_[_β_]. Suppose ∑_ℓ λ_ℓ (row ℓ) = 0. Row ℓ lists the coefficients of T |^P|−¹,..., T |^P|−^β of Π_ℓ(T) := ∏_p_̸₌_p_ℓ(T + w_p), so Σ := ∑_ℓ λ_ℓΠ_ℓ has degree at most |P| − β − 1 = 1. Each Π_ℓ is divisible by G(T) := ∏_p_∈_P_(\{)_p₁_(,...,p)_β_}(T + w_p), which has degree 2; hence G | Σ, and together with deg Σ ≤ 1 this forces Σ = 0, i.e.

```
∑ ∏
   λ_ℓ (T + w_p_ℓ_′) ≡ 0.
 ℓ ℓ′̸=ℓ
 ∏
```

Evaluating at T = −w_p_m gives λ_m _ℓ_′_̸₌_m(w_p_ℓ_′ − w_p_m) = 0, so λ_m = 0 for all m, and E is invertible.

### II.5 Lifting

**Theorem II.5.1.** Let N_(j,k)(u) := ∑ u^A, the sum being over the transversal battery sets A with |A| = k and z₁₊_j ∈ cols(A) (the forced-column rook sums: identifying the cell b_(r,j) with the rook square (row r, column r+j) on the staggered β×(β+q−1) board, N_(j,k) is the sum over placements of k non-attacking rooks one of which stands in board-column 1 + j). Suppose u∗ ∈ k₀^(βq) satisfies

_k c_(ℓ,k) N_(j,k)(u∗) = γ_(j,ℓ) (∀j, ℓ), det ∂ _k _c_(ℓ,k)_N_(j,k) ∂u (u∗)̸ = 0.

Then W (§II.3) contains an isolated point of Γ_n ∩ W with u ≡ u∗ modulo positive valuation, and distinct u∗ give distinct points. Consequently, by Corollary II.2.2,

C(perm_n) ≥ ₅¹ log₂ #{nondegenerate solutions of the forced-column rook system}.

Proof. On the slice, G_(j,ℓ)(u) := τ ⁻⁵(Φ₍_ρ_j_(,y)_ℓ₎ − γ_(j,ℓ)τ ⁵) has coefficients in R by Theorem II.4.1(1), and its reduction modulo the maximal ideal is ∑_k c_(ℓ,k)N_(j,k)(u) − γ_(j,ℓ) by Theorem II.4.1(2). The reduced Jacobian at u∗ is invertible by hypothesis, so by Hensel’s lemma (the multivariate version over the completion of R, after a finite extension if needed — K is algebraically closed, so all lifts stay in K) there is a unique solution u ≡ u∗. Its Jacobian determinant has valuation 0, in particular is nonzero, so the point is a multiplicity-one, isolated solution of the square system cutting out Γ_n ∩ W on the slice chart.

**Complement II.5.2** (isolated suffices). If u∗ is merely an isolated solution of the reduced system (possibly degenerate), the conclusion

#{isolated points of Γ_n ∩ W} ≥ #{such u∗}

still holds.

Proof. Pass to a finite subextension L/Q(τ) containing all coefficients of G and a lift ˜u∗ of u∗, with discrete valuation ring R₀ and completion ˆR₀. Isolatedness of u∗ in the special fiber means that the βq elements G_(j,ℓ) cut the regular local ring ˆR₀[[u − ˜u∗]] (of dimension βq + 1) down to dimension 1, so they form a regular sequence and the quotient is finite flat over ˆR₀ (Weierstrass preparation); its generic fiber is thus nonempty of dimension 0. Equivalently, the (uncompleted) localization (R₀[u]/(G))_u∗ has dimension 1; by the dimension formula over the universally catenary DVR R₀ (with 0-dimensional special fiber at u∗), every minimal prime through u∗ has generic fiber of transcendence degree 0 over L, i.e. is a closed point of V (G)_L with residue field finite over L. Each such point is an isolated K-solution of G = 0 (since K ⊃ L), and by construction specializes to u∗. Distinct u∗ give lifts with distinct reductions, hence distinct K-points.

Consequently Lemma E below may count merely isolated solutions.

Remark (extension to the stacked design of §II.7). Theorem II.5.1 and Complement II.5.2 are statements about a pinned valuated section whose tight-class structure is known: the only inputs are (1) integrality/valuation bounds for the scaled pin equations and (2) the identification of the reduced (initial) system with the designed tight-class system, both supplied for the stacked layout by Theorem II.7.1 in place of Theorem II.4.1 (with the stacked initial system — the band-coupled forced-column rook system — in place of N_(j,k)). The proofs go through verbatim; we use them in §II.7 with the isolated nondegenerate solutions produced by Theorem II.7.2.

### II.6 The Count Lemma

Let S(β, q) denote the number of isolated solutions of the forced-column rook system

N_(j,k)(u) = ε_(j,k) (j ∈ [q], k ∈ [β]),

maximized over the targets ε (by Theorem II.4.1(3), the targets γ = Cε realize any ε; for the lifting of §II.5 we use nondegenerate solutions).

**Lemma E (Count Lemma, aligned form).** There is an explicit q₀(β) ≤ β! 2²^β⁺⁵β¹⁰ such that for every β ≥ 10 and every integer Q ≥ q₀(β) there exist an integer s∗ ≥ Q/(2β!) and an aligned band length q′ = s∗β! + β − 1 ≤ Q

with

( ) 1

1

log₂ S(β, q′) ≥ s∗ log₂ (β!)! ≥ ₄ Q β log₂ β ≥ ₄ q′ β log₂ β, witnessed by ((β!)!)^s∗ isolated nondegenerate points in a single fiber of the forced-column rook map N on the board of length q′. (The assembly in §II.7 uses one such q′ per n; no claim is made, or needed, for non-aligned lengths.)

#### II.6.1 The Structure Theorem

Re-index the cells by (row r, column c), setting U_(r,c) = u_(r,c)₋_r: the board is the β × (q + β − 1) diagonal band; transversal sets are partial non-attacking rook placements; and N_(j,k) sums the placements of k rooks one of which stands in column j (columns β ≤ m ≤ q are full — they carry β cells; smaller and larger ones are head and tail columns). For ∅̸ = T ⊆{0,..., β − 1} c ∏

let ∆_T = ∑ _r_∈_T U_(r,c) (the aggregates; the 2^β − 2 of them with |T| < β occur).

**Structure Theorem.** With x_r := U_(r,m) denoting the forced column’s cells, M¨obius inversion over the column-coincidence partition lattice gives the exact formula

```
       ∑      ∑ ∑ ∏                     (      )
N_(m,k) = x_r             (−1)|^B|−¹(|B| − 1)! ∆_B − x_B .
        r  |S|=k−1, S̸∋r π⊢S B∈π
```

So each column’s equations involve only its own cells and the aggregates: the system is a mean-field model with coupling rank at most 2^β −2, and the aggregates are symmetric functions of the full columns’ cell vectors.

**II.6.2 The local system has degree exactly** β!

As a polynomial in x (with the aggregates frozen), the level-k equation has top form (−1)^k⁻¹k! e_k(x) (by the exponential formula ∑

_π_⊢_S _B(−1)|^B|(|B| − 1)! = (−1)|^S||S|!). Since e₁ = · · · = e_β = 0 forces x = 0, the local system F_k(x; ∆) = ε_k has no solutions at infinity for any parameter values: it is a 0-dimensional complete intersection of multidegree (1, 2,..., β), of degree exactly β!, with β! distinct simple roots for generic (∆, ε) (the Jacobian’s top form is ± ∏ _k k! · ∏_(r\<s)(x_r − x_s)̸ ≡ 0). In particular the per-column transfer rate is β!, and B´ezout gives the matching ceiling S(β, q) ≤ (β!)^q.

#### II.6.3 Exact laws and small cases

One has S(β, 1) = (β − 1)! and S(β, 2) = β (boundary; full elimination). For β = 2 and all q (proved by complete analysis of the branch patterns),

```
                       )
                 (q − 1
S(2, q) = 2 ^q⁻¹ −       .
                    2
```

This law is confirmed by exact Gr¨obner-basis counts at q = 2,..., 8: 2, 3, 5, 10, 22, 49, 107. Further data: S(3, 3) = 15 and S(3, 4) = 107 (ratio 7.1 > 3! — the growth meets and initially exceeds the per-column rate as the boundary dip fills in), and S(4, 3) = 89 (ratio 22 ≈ 4! at the boundary).

#### 6.3bis Dominance

The polynomial map N: C^(βq) → C^(βq), u �→ (N_(j,k)(u)), is dominant; hence its generic fiber count equals its degree, and the number of isolated points of any fiber is at most that degree.

Proof sketch (uniform witness). Evaluate DN at the configuration x⁽^c⁾ = t^cζ (c-th column; ζ a fixed generic vector with distinct nonzero coordinates) and let t → 0. Cross-entries ∂N_(j,k)/∂U_(r,m) (for m̸ = j) carry a column-j cell, hence an extra factor t ^j relative to the diagonal entries ∂N_(j,k)/∂U_(r,j) = B⁽¬^j⁾ _k₋₁ (¬r), whose leading t-term is the unique (k − 1)-rook assignment to the largest-scale available columns — a nonzero product of distinct ζ-coordinates. The leading form of each diagonal β × β block is a positive-diagonal rescaling of the delete-one matrix (e_k₋₁(ζ \ ζ_r))_(k,r), invertible by the divisibility argument of Theorem II.4.1(3); a weighted block-triangular expansion then gives det DN̸ = 0 for small t.

Combined with Complement II.5.2, the Count Lemma may therefore be proved by exhibiting, for a single (arbitrary) target ε, many points that are merely isolated in their fiber; nondegeneracy is not required anywhere downstream.

#### II.6.4 Orbit seeds, Euler–Jacobi universality, and the certificate

- (a) **Isolated points bound the degree.** If some fiber of the polynomial map Φ = (N_(j,k)) has M isolated points, then Φ is dominant and its generic fiber has at least M points: isolation forces dominance via fiber dimension, and the local topological index of a holomorphic isolated zero is at least 1, so nearby fibers meet each isolating ball (by continuity of the degree on balls avoiding Φ(∂B)); now intersect with the dense locus of generic targets.
- (b) **Orbit seeds (no genericity needed).** Call the aggregates symmetric if g_T = γ_|_T_|; then each local system F(·; g) is a symmetric polynomial system. For a ∈ C^β with distinct coordinates and η := F(a; g), the solution set of F(·; g) = η is exactly the S_β-orbit of a: the orbit gives β! distinct roots, and by §II.6.2 the total count with multiplicity is exactly β! for all parameters — hence all roots are simple and all local Jacobians invertible, unconditionally.

Multi-orbit seeds. For s ≥ 1 take base vectors a⁽¹⁾,..., a⁽^s⁾ and let sβ! full columns carry, one column per root, the s complete orbits, with head/tail cells 0. The orbit sums ∑_σ _r_∈_T _a_σ₍_r₎ ₌ t!(β − t)!e_t(a) are symmetric, so the configuration’s aggregates are symmetric and consistency holds identically. Setting ε := N(u∗), each orbit’s columns share the common target (all roots of one system take its value), so the group ∏_i S_β_! permuting each orbit’s columns preserves the fiber: the fiber contains all ((β!)!)^s arrangements, and isolation of one gives isolation of all.

- (c) **Euler–Jacobi universality.** The nondegeneracy of an arranged point reduces (by Schur complements and the implicit function theorem) to the invertibility of I + Σ with

```
    ∑
Σ = W(ξ_m)A(ξ_m)⁻¹B(ξ_m)
```

full m

(the coupling through the 2^β − 2 aggregates) together with a head/tail factor. Summed over a complete root ensemble, the coupling is a global residue with denominator the system Jacobian; since the local system is a complete intersection of degrees 1,..., β with no zeros at infinity, the Euler–Jacobi vanishing theorem kills all entries of grading |T| < |T ′| and makes the diagonal blocks universal — dependent on β only, Johnson-scheme operators. Hence

β−1

- (t) )

det(I + Σ) = det I + s Σ^(univ),

t=1

a polynomial in the orbit count s with value 1 at s = 0: the bad set B₁(β) of integers s is finite, unconditionally, and computable.

- (d) **The certificate theorem.** Nondegeneracy of an arranged point is equivalent (Lemma L, Appendix C) to the nonsingularity of

```
              )
   (I + Σ −W_h −W_t
M =            ,
    B_H A_H 0
```

and Cert(β) is the statement that the germ det M is not identically zero on the consistency chart.

**Certificate Theorem.** Cert(β) holds for every β ≥ 2.

(d1) Jets of F at x = 0, symmetric g. With

```
          ∑ ∏
P_m(γ) :=        (−1)|^B|−¹(|B| − 1)! γ_|_B_| (P₀ = 1),
         π⊢[m] B∈π
                              (_β₋₁)
```

one has F_k(0; g) = 0; ∂_g_BF_k(0; g) = 0; ∂_x_rF_k(0; γ) =_k₋₁ P_k₋₁ =: α_k₋₁;

```
                                                  )
                                      (β − 1 −|B|
∂²_x_r_g_BF_k(0; γ) = [r /∈ B] (−1)|^B|−¹(|B| − 1)!
                                        k − 1 −|B| ^P^k⁻¹−|^B|;
```

(_β₋₂)

and ∂²_x_r_x_r_′F_k(0; γ) = −2[r̸ = r′] P_k₋₂. (Each monomial of F_k carries a cell prefactor x_r;

k−2

differentiate it and count the free partitions.)

(d2) Schur form. For det(I + Σ)̸ = 0, block elimination of δg gives

det M = det(I + Σ) · det S, S = A_H + B_HRW_h || B_HRW_t, R := (I + Σ)⁻¹,

a β(β − 1)-square matrix on (head cells, tail cells).

(d3) The formal one-seed family and the s = 0 specialization. Keep a (with distinct coordinates) and the jet directions (Y, Z) transcendental, and take s identical orbit blocks of seed a: the seed aggregates are γ_b(s) = s b!(β − b)!e_b(a) and Σ = s ∑_σ C(σa; γ(s)), so that all entries of M lie in O := Q(a, Y, Z)[s]₍_s₎ (rational in s, regular at s = 0). Along the curve (y, z) = (κY, κZ) the consistency fixed point

```
            ∑ (              )
ˆg = γ(s) + s [ξ_σ(ˆg)] − [σa] + h(κY ) + t(κZ)
             σ
```

(here [v] := (∏_r_∈_T v_r)_T for v ∈ C^β) has a unique formal solution ˆg(κ) ∈O[[κ]]: the local root functions ξ_σ are defined over O because det A(σa; γ(s)) is a unit of O (at s = 0 it equals ± ∏ _k k! ∏_(i\<j)(a_i − a_j)̸ = 0, by F_k(x; 0) = (−1)^k⁻¹k!e_k(x)), and I + Σ is a unit of O (its determinant is 1 at s = 0).

At s = 0 the window is bare: ˆg = h(κY) + t(κZ) exactly, R = I, and

det S(κ) _s₌₀ = det DF(κY, κZ), F: (y, z) �→ F_k χ⁽^c′⁾; ˆg(y, z)

```
                       ,
c′=1,...,β−1, k=1,...,β
```

where χ⁽^c′⁾ is the head column c′ padded by zeros,

```
                ∑ ∏                  ∑ ∏
ˆg_B(y, z) =               y_(c,r) +             z_(c,r),
             c: B⊆[0,c) r∈B        c: B⊆[c,β) r∈B
```

and the identification is the chain rule (∂ˆg_B/∂y_(c,r) = (W_h)_(B,)₍_(c,r)₎, etc.). By quasi-homogeneity (deg x_r = 1, deg g_B = |B|, every monomial of F_k having degree k), det DF is homogeneous of degree d_β = β(β − 1)²/2 and

det S(κ)|_s₌₀ = κ^d^βD_β(Y, Z), D_β := det DF(Y, Z),

the bare window Jacobian.

(d4) Core Theorem: D_β̸ ≡ 0 for every β ≥ 2. The proof is the content of Appendix D below. (d5) Master reduction. If D_β̸ ≡ 0, then the κ^d^β-coefficient D_d_β(s) ∈O has D_d_β(0) = D_β̸ = 0

in Q(a, Y, Z), hence D_d_β̸ = 0 as a rational function of (s, a, Y, Z); its numerator P ∈ Q[s, a, Y, Z] is nonzero, so B₂(β) := {s∗: P(s∗, ·) ≡ 0} is finite. For any integer s∗ /∈B(β) := B₁(β) ∪B₂(β), generic numeric (a, Y, Z) give det S(κ)̸ ≡ 0 on the identical-seed chart at s∗, i.e. det M̸ = 0 at chart points arbitrarily close to the seed. Finally, the admissible-seed parameter space (tuples (a⁽^i⁾) with distinct coordinates and small (y, z)) is connected, I + Σ is invertible on all of it (Theorem U’s diagonal blocks are seed-independent), and the germ is analytic there; by the identity theorem, nonvanishing propagates from the identical-seed point to a generic admissible seed. Hence for every integer s /∈B(β), arranged multi-orbit windows with s blocks admit nondegenerate configurations: Cert(β) holds.

##### (e) Remarks.

Remark (why the s = 0 route). Along the uniform curve (y, z) = κ(Y, Z) at numeric s, the (_β₋₁)

germ det S(κ) vanishes to order N_β = ⁽^β⁻¹⁾⁽³₂^β⁻⁴⁾

(_β₋₁)

bases κ¹ ×(β −1); tail same-row differences κ² ×

₂; tail (anchors 0; head differences κ¹ ×

₂ — the tail κ¹-coefficients depend only on the row, not on the column); this vanishing order was confirmed by high-precision computation at β = 3, 4. Moreover, since R commutes with the S_β-action, the order-N_β coefficient factors through only five isotypic column-profiles, so its rank is at most 5(β − 1) < β(β − 1) for β ≥ 6: the leading uniform-κ coefficient vanishes identically for large β, and a uniform-jet certificate would need an unbounded cascade. The s = 0 specialization (d3) converts the whole cascade into the single homogeneous Jacobian D_β, and the row-graded degeneration (d4) resolves it in one stroke — level k of the triangularization is precisely “grade k − 1 fed by (k − 1)-fold cell products”.

#### II.6.5 The aligned Count Lemma (proof of Lemma E)

Throughout this subsection fix β ≥ 2 and an integer s ≥ 1, and put

q_s := s β! + β − 1.

On the staggered β ×(q_s +β −1) board the full columns are exactly the q_s −β +1 = s β! columns β ≤ c ≤ q_s (1-indexed as in §II.6.1); the β − 1 head columns and the β − 1 tail columns are partial. A window of aligned length q_s carrying s complete orbit blocks therefore has no unused full columns: it consists of exactly s complete orbit blocks plus bare head/tail — verbatim the hypothesis class in which Cert(β) is proved in §II.6.4(d1)–(d5). (At a fixed board length q the unused-column count r(s) = q − β + 1 − sβ! satisfies r(s) ≡ q − β + 1 (mod β!), so no choice of s alone can make it vanish in general; aligning the board length to the orbit count, rather than the other way around, is what eliminates reservoir columns.)

**Lemma A (equivariant transport).** Let q′ = q_s, let F = {c: β ≤ c ≤ q′} be the set of full columns, partitioned into blocks O₁,..., O_s with |O_i| = β!, and let G = ∏^s_i₌₁ Sym(O_i), of order |G| = ((β!)!)^s, act on C^(βq)′ by whole-column content permutation,

(ρ(π)u)_(r,c) := u_(r,π)−1₍_c₎

(π extended by the identity off ⋃_i O_i; this is well-formed because blocks consist of full columns only, all of which carry cells in all β rows). Let P_π permute the equation blocks by the same π: (P_πv)₍_(c,k)₎ := v₍_π−1₍_c₎_(,k)₎. Then:

1. N ◦ ρ(π) = P_π ◦ N for every π ∈G;
2. if the target ε is block-constant (ε₍_(c,)_·₎ = η⁽^i⁾ for all c ∈O_i and each i), then each ρ(π) maps the fiber N⁻¹(ε) bijectively onto itself;
3. DN(ρ(π)u) = P_π DN(u) ρ(π)⁻¹; consequently ρ(π) carries isolated (respectively nondegenerate) points of the fiber to isolated (respectively nondegenerate) points;
4. if for each i the β! column vectors {u∗_·_(,c)}_c_(∈O)_i are pairwise distinct, then the orbit ρ(G) u∗ consists of exactly ((β!)!)^s distinct points.

Proof. (1) By the Structure Theorem (§II.6.1), N_(c,k)(u) = F_k(u_·_(,c); ∆(u)) with one polynomial F_k uniform over all columns c (partial columns being evaluated with absent cells = 0), and c ∏

the aggregates ∆_T (u) = ∑ _r_∈_T u_(r,c) are column sums, hence invariant under any permutation of full-column contents: ∆(ρ(π)u) = ∆(u). Therefore N_(c,k)(ρ(π)u) = F_k u_·_(,π)−1₍_c₎; ∆(u) = N_π−1₍_c₎_(,k)(u) for c ∈F, while the head- and tail-column equations are unchanged (π(c) = c and ∆is invariant).

- (2) Block-constant targets satisfy P_πε = ε, so N(u) = ε implies N(ρ(π)u) = P_πε = ε; and ρ(π) is a linear automorphism.
- (3) Differentiating (1) gives DN(ρ(π)u) ρ(π) = P_π DN(u); both ρ(π) and P_π are permutation matrices, and a linear automorphism carrying a fiber onto a fiber preserves isolation, while (3) gives | det DN(ρ(π)u)| = | det DN(u)|.
- (4) ρ(π)u∗ = ρ(π′)u∗ forces u∗
    - _(,π)_(′−)₁₍_c₎ for all c; within-block distinctness then gives
    - ,π⁻¹(c) = u∗

π = π′.

**Lemma B-card (cardinality of the bad set).** For every β ≥ 2 the bad set B(β) = B₁(β) ∪ B₂(β) of §II.6.4 is finite, with the explicit cardinality bound

|B(β)| ≤ D(β) := 2²^β⁺³β¹⁰.

No bound on the location of its elements is asserted or needed.

Proof. The set B₁. By Theorem U, at an s-block seed the coupling is

Σ = s Σ^(univ) + (strictly graded-lower),

and by graded block-triangularity

β−1

- (t) )

det(I + Σ)|_κ₌₀ = ∆₀(s) := det I + s Σ^(univ),

t=1

a polynomial in s of degree at most G = 2^β − 2 (the total size of the graded blocks) with ∆₀(0) = 1; hence ∆₀̸ ≡ 0 and |B₁(β)| ≤ G.

The set B₂. We bound the s-degree of the numerator P of the κ^d^β-coefficient D_d_β(s) of det S(κ) in the identical-seed formal family of (d3). Recall from (d3) that every entry of the family lies in the localization R_∆ := Q(a, Y, Z)[s][∆₀(s)⁻¹], and:

- (i) The seed local Jacobian determinant det A(a; γ(s)) is a nonzero constant in s: indeed γ(s) is symmetric for every complex s, so by Lemma O (Appendix C) a is a simple root for every s ∈ C, and a univariate polynomial with no complex zeros is a nonzero constant. Hence the Taylor coefficients of the local root functions ξ_σ around the seed, and the entries of W, B, adj A there, are polynomials in s, of degree at most β² per entry (each entry of A, B has at most β −1 factors γ_b(s), each linear in s; each entry of adj A is a (β − 1)-minor).
- (ii) The fixed-point recursion for ˆg = γ(s) + δ, δ = ∑_j_≥₁ δ_jκ^j, reads (I + Σ|_κ₌₀) δ_j = Φ_j(δ₁,..., δ_j₋₁; s) with Φ_j polynomial in the lower coefficients and in s; inverting I + Σ|_κ₌₀ multiplies by adj(I +Σ|_κ₌₀)/∆₀(s), whose numerator entries have s-degree at most (G−1)(β² + 1) + 1 ≤ c_β := 2^β(β² + 2). By induction on j, δ_j = P_j(s)/∆₀(s)²^j⁻¹ with deg_s P_j ≤ j c_β β.
- (iii) The entries of the Schur matrix S(κ) are polynomial expressions in the (δ_j)_j_≤_κ_(-order), the jets of A_H, B_H, W_h, W_t (polynomial in s of degree at most β²) and one further factor R = (I + Σ)⁻¹; hence the κ^j-coefficient of every entry of S lies in R_∆ with numerator degree at most (j + 2) c_β β.
- (iv) Since det S is a β(β − 1)-fold sum of products,

D_d_β(s) = P(s, a, Y, Z)

, deg_s P ≤ β(β − 1) (d_β + 2) c_β β + eG, e ≤ β(β − 1)(d_β + 2), ∆₀(s)^e

and with d_β = β(β − 1)²/2 ≤ β³/2 one checks crudely that

deg_s P ≤ β² · β³ · 2^β(β² + 2) β + β²β³ · 2^β ≤ 2²^β⁺²β¹⁰.

By (d4)–(d5), P̸ = 0 (its value at s = 0 is D_β · (unit)̸ = 0), so the set B₂ of integers s∗ with P(s∗, ·) ≡ 0 has at most deg_s P elements. Adding |B₁| ≤ G ≤ 2^β gives the bound. (Any explicit bound of the form 2^O⁽^β⁾β^O⁽¹⁾ serves equally well: only log₂ D(β) = O(β) enters the assembly.)

Proof of Lemma E. Set q₀(β) := 2β! (D(β) + 3) ≤ β! 2²^β⁺⁵β¹⁰; all that is used downstream is log₂ q₀(β) ≤ log₂ β! + 2β + 10 log₂ β + 5. Let Q ≥ q₀(β).

Selection. The candidate interval I_Q := ⌈Q/(2β!)⌉, ⌊(Q − β + 1)/β!⌋ contains at least

```
Q − β + 1                    Q
         − 1 − Q 2β! − 1 + 1 ≥ 2β! − 2 ≥ D(β) + 1
   β!
```

integers, so it contains an integer s∗ /∈B(β). Then q′ := q_s∗ = s∗β!+β−1 ≤ Q and s∗ ≥ Q/(2β!).

One nondegenerate arranged window. Since s∗ /∈B(β), Cert(β) — §II.6.4(d5), whose scope is exactly the board of aligned length q_s∗, namely s∗ complete orbit blocks plus bare head/tail and no other columns — provides a consistency-chart point with (y, z) = κ₀(Y, Z)̸ = 0 at which det M̸ = 0. (The identical-seed chart point of (d5) already suffices; the identity-theorem propagation to arbitrary admissible seeds is available but not needed here.) Explicitly, the arranged configuration u∗ ∈ C^(βq)′ is: head/tail cells κ₀Y, κ₀Z; the β! columns of block O_i carry, one each, the β! roots of the common local system F(·; ˆg) = η⁽^i⁾, where ˆg = ˆg(κ₀) is the consistent aggregate vector of Lemma C and η⁽^i⁾ is the block target. By Lemma L, u∗ is an isolated nondegenerate point of its fiber N⁻¹(ε), where ε := N(u∗).

Equivariant multiplication. The target ε is block-constant by construction (every column of O_i is a root of the single system with the single value η⁽^i⁾, and the consistency of Lemma C says precisely that the configuration’s true aggregates are ˆg, so N_(c,)_·(u∗) = η⁽^i⁾ for c ∈O_i). The β! roots of one local system are pairwise distinct (all roots are simple: Lemma O at the seed, preserved on the chart by continuity of the simple roots and of det A), so within-block distinctness holds. Lemma A now produces ((β!)!)^s∗ distinct isolated nondegenerate points in the single fiber N⁻¹(ε):

S(β, q′) ≥ ((β!)!)^s∗.

Arithmetic. By Stirling, log₂(m!) ≥ m(log₂ m − log₂ e) with m = β!:

log₂ S(β, q′) ≥ s∗ β! (log₂ β! − log₂ e) ≥ Q 2 (log₂ β! − log₂ e).

For β ≥ 10 we have log₂ β! ≥ β log₂ β − β log₂ e and ¹₂β log₂ β ≥ (β + 1) log₂ e (at β = 10: 16.6 ≥ 15.9, and the left-hand side grows faster), whence ¹₂(log₂ β! − log₂ e) ≥ ¹₄β log₂ β and

log₂ S(β, q′) ≥ ¹ ₄ Q β log₂ β ≥ ¹₄ q′ β log₂ β.

Remark (why reservoir columns must be avoided). Fixing the board length q first and choosing s∗ ∈ [q/(2β!), q/β!]\B(β) would leave q −β +1−s∗β! = Θ(q) unused full columns (“reservoirs”) that Cert(β) does not cover: incomplete root ensembles break Theorem U’s product formula; with reservoirs present the s = 0 specialization of (d3) no longer collapses det S to the bare-window Jacobian D_β; and idle reservoir columns (v = 0) are rank-1 degenerate in their own-cell jet (∂_x_rF_k(0; g) = α_k₋₁ independently of r), with C(v) = WA⁻¹B divergent as v → 0, so no openness argument can start there. The aligned selection above eliminates reservoir columns identically.

### II.7 Assembly: the stacked-band layout

The board of §II.3 is β × (q + β − 1), so a single band has at most nβ cells; density Θ(n²) therefore requires stacking bands. The following layout achieves it with all budgets honest.

**Layout.** Partition the row indices into R_(bat) (n/3), R_(pool) (n/3) and R_(zone) (n/3), and use the column indices C_(bat) := R_(zone) (battery columns = zone-row indices) and C_(pool) := R_(pool) (station columns = pool-row indices; targets live there). There are bands b = 1,..., B (the band count B and the per-band block count q are fixed in the Budget paragraph below; q will be the aligned q′). Band b has battery rows W_b = {w_(b,)₀,..., w_(b,β)₋₁} (β private rows of R_(bat)), and its battery cells are staggered: with the q+β −1 active columns {z₀,..., z_q₊_β₋₂} ⊂ C_(bat), the row w_(b,r) carries the cells (w_(b,r), z_r₊_j), j = 0,..., q −1 — every band uses the same staggered β ×(q +β −1) diagonal-band board of §II.3–§II.6, translated to the shared columns. (The staggering is essential, not cosmetic: for the full-rectangle variant the initial system is positive-dimensional already at (B, β) = (1, 3) and (2, 2), while the staggered board carries the exponential laws S(β, q) of §II.6.) Band b further has a pool P_b (β + 2 private rows of R_(pool)) with services (p, x) gated to x ∈ W_b (weight 3, unit w_p, all units distinct positive rationals); uplinks (z, p) for all z ∈ R_(zone), p ∈ ⋃_b_′ P_b′ (weight 2, unit 1); base cells (i, i) everywhere (weight 0, unit 1); and battery weights µ ≡−5.

Targets. For each band b, each of the q forced columns z ∈{z₀,..., z_q₋₁} and each of β designated stations p ∈ T_b ⊆ P_b, pin the cofactor at the cell (z, p): deleting the zone row z unclaims column z (self-service forcing: only a battery monomial deleting column z can repair it, since column z hosts no anchor cells besides its base), and deleting column p displaces the station row p, which must then serve a W_b-column (band-gating). The number of equations is B · q · β, equal to the number of variables.

**Theorem II.7.1** (stacked tight classes). For the equation pinned at the cell (z, p) with p ∈ T_b, and a transversal battery set A, one has v(coef) + µ(A) ≥ θ := −2, with equality if and only if z ∈ cols(A) and A ∩ (band b)̸ = ∅; the initial coefficients are positive sums with the delete-one Vandermonde structure through w_p and the per-band pools.

Proof (taxonomy, as in Theorem II.4.1). Deleting the row z, the column p, and the rows and columns of A leaves: displaced rows = (the zone rows indexed by cols(A)\{z}, since the target’s row deletion removed the zone row z itself if z ∈ cols(A), else column z is unclaimed with no nonzero entry, i.e. is a zero column — see below) ∪ (the station row p); unclaimed columns = rows(A) (battery-row base columns) ∪ (column z, if not deleted by A). Non-base cells exist only on zone rows (uplinks) and pool rows (services, band-gated), so every correction chain has length at most 2 and is band-pure; and optimal corrections contain no cycles (all designed weights are positive).

Column z hosts no anchor cells except its base (whose row is deleted): if z /∈ cols(A) the minor has a zero column and the coefficient vanishes (valuation +∞) — the self-service forcing. The displaced station p can serve only W_b-columns, which are unclaimed only if A_b̸ = ∅; otherwise p has no non-base sink and the coefficient vanishes (valuation +∞). When both conditions hold, the minimum-weight correction matches: the station p to one of the |A_b| unclaimed W_b- columns, and each remaining displaced zone row through a distinct station of some band’s pool (minus p for band b) to an unclaimed W-column of that band; the cost is 3 + 5(|A| − 1), so that v(coef) + µ(A) = 3 + 5(|A| − 1) − 5|A| = −2 = θ, uniformly, with every minimal matching’s unit product positive. Summing gives the exact coefficient law

```
                  (                 )
                                       [                         ] ∏
                        K − 1
c(A; b, p) = w_p ·                    · k_b (k_b − 1)!² e_k_b₋₁(w_P_b_\_p) · (k_b′!)² e_k_b_′(w_P_b_′),
                    k_b − 1, (k_b′)_b′̸₌_b
                                                                    b′̸=b
```

where K = ∑ k_b′ and the multinomial counts the allocations of the K − 1 interchangeable displaced zone rows to the bands’ sink groups — an exponential-generating-function product across bands. All terms are positive.

**Level separation.** Fix (b, z). The β equations {(b, z, p)}_p_∈_T_b have coefficients w_p k_b(k_b − 1)!² e_k_b₋₁(w_P_b_\_p) · (a factor independent of p); the β × β matrix

```
        [                           ]
V ⁽^b⁾ := w_p ℓ! (ℓ − 1)! e_ℓ₋₁(w_P_b_\_p) _(p,ℓ)
```

is the delete-one generalized Vandermonde of §II.4, invertible for distinct positive units. So the system is equivalent to the level-separated system: for each band b, forced column z and level ℓ ∈{1,..., β},

| ∑ | ( )∏ K − 1 |
| --- | --- |
| G⁽^b⁾ _(z,ℓ)(x) := | (k_b′!)² e_k_b_′(w_P_b_′) x^A = ε_(b,z,ℓ), |
|  | ℓ − 1, (k_b′)_b′̸₌_b _b′_̸₌_b |
| A transversal, z∈cols(A), \|A_b\|=ℓ |  |
|  | where A_b′ is A’s part on band b′’s staggered board, k_b′ = \|A_b′\| and K = \|A\|. Every monomial of |
| G⁽^b⁾ | _(z,ℓ) has x_b-degree exactly ℓ and x_b′-degree k_b′ ≥ 0; the terms with all k_b′ = 0 have coefficient |
| 1 and are exactly the pure single-band forced-column rook sums N⁽^b⁾ | _(z,ℓ) (x_b) of §II.6 on band b’s |

staggered board.

**Theorem II.7.2** (band decoupling by scaling). Suppose the single-band forced-column rook system {N_(z,ℓ)(y) = δ_(z,ℓ)} on the staggered β × (q + β − 1) board has, for generic targets δ, at least S isolated nondegenerate solutions. Then there is a choice of pin initial values for which the coupled stacked system has at least S^B isolated nondegenerate solutions.

Remark (where the hypothesis comes from). It is supplied by §II.6.5 together with the following standard proposition, applied to the forced-column rook map N = N_q′ on the aligned board: the aligned Count Lemma produces S = ((β!)!)^s∗ isolated nondegenerate points in one fiber; by Proposition A the map is dominant of degree ≥ S; Proposition B then gives a dense open set of targets over which all deg N ≥ S solutions are nondegenerate.

**Proposition B (generic smoothness supplier).** Let Φ: C^m → C^m be a polynomial map, some fiber of which contains M isolated points. Then there is a dense Zariski-open U ⊆ C^m, defined over any field of definition of Φ, such that for every y ∈ U the fiber Φ⁻¹(y) consists of exactly deg Φ ≥ M points, at each of which det DΦ̸ = 0. In particular U contains points of Q^m when Φ is defined over Q.

Proof. By Proposition A (Appendix C), Φ is dominant and its generic fiber has deg Φ ≥ M points. Dominance in equal dimensions makes C(t) ↪ C(u) (with t_i := Φ_i) an algebraic, finitely generated — hence finite — field extension, separable because the characteristic is zero. By upper semicontinuity of fiber dimension (Chevalley) there is a dense open V₁ of the target over which all fibers are finite; by generic smoothness in characteristic zero ([5, Cor. III.10.7], applied to the dominant morphism Φ: A^m → A^m of smooth varieties) there is a dense open V₂ over which Φ is a smooth morphism; over V₁ ∩ V₂, smoothness of relative dimension 0 means exactly that DΦ is invertible at every preimage. Finally, shrinking to a dense open U ⊆ V₁ ∩ V₂ over which Φ restricts to a finite morphism (spread out the integral closure of C[t] in C(u): it is a finite module over a localization C[t][1/f]), the restriction is finite and ´etale onto the irreducible base U, so every fiber has exactly [C(u): C(t)] = deg Φ points. All the loci above are cut out by polynomials with coefficients in the field of definition, and a dense Zariski-open subset of A^m defined over Q contains Q-points since Q^m is Zariski dense.

| Proof of Theorem II.7.2. Choose generic per-band targets δ⁽^b⁾ = (δ⁽^b⁾ |  | _(z,ℓ)) and scaling parameters |
| --- | --- | --- |
| s = (s₁, . . . , s_B), and set the level-separated targets ε_(b,z,ℓ) := s ^ℓ^b ^δ⁽^b⁾ |  | _(z,ℓ) (equivalently, pin initial |
| values ∑_ℓ _V ₍_b₎ _b_δ₍_b₎ |  | p1 δ(b) |
| _(pℓ) s^ℓ _(z,ℓ), which are nonzero for all small s_b̸ = 0 since the leading term s_bV ⁽^b⁾ _(z,)₁̸ = 0). |  |  |
| Substitute x_b = s_b y_b and divide the (b, z, ℓ) equation by s ^ℓ_b : since every monomial carries x_b- |  |  |
| degree exactly ℓ and x_b′-degree k_b′, the rescaled system (writing c_A for the coefficient of x^A in |  |  |
| G⁽^b⁾ _(z,ℓ)) is |  |  |
| ∑ | (∏ ) |  |
| ˜G⁽^b⁾ _(z,ℓ)(y; s) = N⁽^b⁾ _(z,ℓ) (y_b) + | s ^k^b′ | c_A y^A = δ⁽^b⁾ _(z,ℓ), |

b′

∃b′̸=b: k_b′≥1 b′̸=b

a polynomial system in (y, s) whose value at s = 0 is the block-diagonal product of the B pure single-band systems, and whose Jacobian in y at s = 0 is block-diagonal with the single-band Jacobians as blocks. By hypothesis the block system has at least S^B solutions (y∗₁,..., y∗_B) (one S-set per band), each with invertible block-diagonal Jacobian. By the implicit function theorem applied at each such solution, for all small s̸ = 0 the rescaled system has an isolated nondegenerate solution y(s) near (y∗₁,..., y∗_B); distinct limits give distinct solutions. The s = 0 fiber is finite (a zero-dimensional product of single-band fibers), so a single sufficiently small rational s̸ = 0 lies in all of these neighbourhoods simultaneously. Fixing such s_b̸ = 0 and returning to x_b = s_by_b (an invertible linear change preserving isolation and nondegeneracy), the coupled stacked initial system with the stated pins has at least S^B isolated nondegenerate solutions.

**Budget (aligned instantiation).** Set

```
            ⌊           ⌋                  ⌊n⌋
                log₂ n
β = β(n) =               , Q = Q(n) = − β + 1.
             3 log2 log2 n                  3
```

For all large n we have β ≥ 10 and Q ≥ q₀(β): indeed log₂ q₀(β) ≤ log₂ β! + 2β + 10 log₂ β + 5, and log₂ β! ≤ β log₂ β ≤ ¹₃ log₂ n while β ≤ ¹₁₂ log₂ n once log₂ log₂ n ≥ 4, so that

log₂ q₀(β) ≤ ¹₃ log₂ n + ¹₆ log₂ n + O(log log n) ≤ ²₃ log₂ n,

i.e. q₀(β) ≤ n²/³ ≤ Q for all large n. Apply Lemma E (§II.6.5) with this Q: it returns s∗ /∈B(β) with s∗ ≥ Q/(2β!) and the aligned band length q′ = s∗β! + β − 1 ≤ Q.

Instantiate every band at length q′: band b carries battery cells (w_(b,r), z_r₊_j) only for j = 0,..., q′ −1, and pins only at the q′ forced columns z₀,..., z_q′₋₁. The unused shared columns z_c, c ≥ q′ + β − 1, carry no battery cells and no pins; their zone rows retain base cells and uplinks but are inert: a zone row is displaced in a tight correction only when its column is deleted, and the deleted columns are always battery columns of active blocks or station columns, never an unused column. Hence Theorem II.7.1’s taxonomy, coefficient law and level separation hold verbatim with q′ in place of q (they are parametric in the block count throughout). Budgets: battery rows Bβ ≤ n/3; pool rows B(β + 2) ≤ n/3 — take B = ⌊n/(3(β + 2))⌋ bands; shared battery/zone columns q′ + β − 1 ≤⌊n/3⌋; battery cells Bβq′ ≤ n²/9; pins Bβq′ ≤ n² outputs.

**Capacity and conclusion of the proof.** By Lemma E, Proposition A, Proposition B and Theorem II.7.2 (whose hypothesis is instantiated with S = ((β!)!)^s∗ at window length q′, the per-band generic targets being taken in Q from Proposition B’s dense open set and realized as pins through Theorem II.7.1’s invertible level separation), the coupled stacked initial system has at least S^B isolated nondegenerate solutions; by Theorem II.7.1 together with Theorem II.5.1 (the lifting, applied to the stacked design as described in §II.5) each lifts to a distinct isolated point of Γ_n ∩ W:

1

#{isolated points of Γ_n ∩ W} ≥ S^B, log₂ S ≥ ₄ Q β log₂ β.

Arithmetic, for all large n: B ≥ n/(3(β + 2)) − 1 ≥ n/(4β) (using β ≥ 10 and n large) and Q ≥ n/3 − β − 1 ≥ n/3.05, so n n

log₂ #{isolated} ≥ B · ¹₄Qβ log₂ β ≥ n²

```
     12.2 · β log₂ β =
4β ·                    48.8 log² β.
```

Moreover log₂ β ≥ log₂ log₂ n − log₂(3 log₂ log₂ n) − 1 ≥ ¹₂ log₂ log₂ n once log₂ log₂ n ≥ 13. By Corollary II.2.2,

C(perm_n) ≥ 15 · n² 2 log₂ log₂ n ≥ n² log² log² n for all sufficiently large n, 48.8 · 1

500

and in particular C(perm_n) = ω(n²). All constants are explicit and effective; for instance every step above holds for n ≥ 2²¹³, and smaller n are covered by the trivial bound C(perm_n) ≥ 0 after shrinking the constant.

### II.8 Synthesis: closing the chain and the final bound

Appendix D supplies exactly the statement used in §II.6.4(d5); we now retrace the chain to the final bound.

**II.8.1 From Theorem D to** Cert(β)

In the identical-seed formal family of §II.6.4(d3) (seed a with distinct transcendental coordinates, jet directions (Y, Z), orbit count s; all entries regular at s = 0 in O = Q(a, Y, Z)[s]₍_s₎), the Schur determinant satisfies det S(κ)|_s₌₀ = κ^d^βD_β(Y, Z). By Theorem D, D_β̸ = 0 in Q(a, Y, Z); hence the κ^d^β-coefficient D_d_β(s) ∈O has D_d_β(0)̸ = 0, so D_d_β̸ = 0 as a rational function and its numerator P ∈ Q[s, a, Y, Z] is a nonzero polynomial. The set B₂(β) = {s∗ ∈ Z: P(s∗, ·) ≡ 0} is therefore finite (bounded by deg_s P), and by Lemma B-card (§II.6.5),

|B(β)| = |B₁ ∪B₂| ≤ D(β) = 2²^β⁺³β¹⁰.

For any integer s∗ /∈B(β), generic numeric (a, Y, Z) give det S(κ)̸ ≡ 0 on the identical-seed chart at s∗, i.e. det M̸ = 0 at chart points arbitrarily close to the seed; by Lemma L (Appendix C) those chart points are isolated nondegenerate points of their fiber of the forced-column rook map. Thus Cert(β) holds for every integer s /∈B(β).

#### II.8.2 The aligned Count Lemma

With q₀(β) := 2β!(D(β) + 3) ≤ β! 2²^β⁺⁵β¹⁰: for every Q ≥ q₀(β) the interval [⌈Q/(2β!)⌉, ⌊(Q − β + 1)/β!⌋] contains at least D(β) + 1 integers, hence some s∗ /∈B(β); set q′ = s∗β! + β − 1 ≤ Q. The window of aligned length q′ consists of exactly s∗ complete orbit blocks plus bare head/tail — precisely the scope of Cert(β) — and §II.8.1 provides a nondegenerate arranged point u∗ of its fiber, with block-constant target. The β! roots of each block’s local system are pairwise distinct (Lemma O plus continuity on the chart), so the equivariant transport (Lemma A) yields ((β!)!)^s∗ pairwise distinct isolated nondegenerate points in the single fiber:

S(β, q′) ≥ ((β!)!)^s∗, s∗ ≥ Q/(2β!).

By Stirling (log₂ m! ≥ m(log₂ m − log₂ e) with m = β!) and β ≥ 10,

log₂ S(β, q′) ≥ s∗β! (log₂ β! − log₂ e) ≥ ¹ ₄ Q β log₂ β ≥ ¹₄ q′ β log₂ β.

#### II.8.3 Assembly across bands

By Proposition A (Appendix C) the forced-column rook map N = N_q′ on the aligned board is dominant with generic fiber count at least S := ((β!)!)^s∗; by Proposition B there is a dense Zariski-open set of targets, containing Q-points, over which all deg N ≥ S preimages are nondegenerate. Feeding these targets into Theorem II.7.2 (band decoupling by scaling: substitute x_b = s_by_b and divide the level-ℓ equation of band b by s^ℓ_b; at s = 0 the system is block-diagonal with the B single-band systems as blocks and block-diagonal Jacobian, and the implicit function theorem propagates each of the ≥ S^B nondegenerate block solutions to the coupled system at small s̸ = 0) gives at least S^B isolated nondegenerate solutions of the stacked initial system, where B = ⌊n/(3(β + 2))⌋ is the band count. Theorem II.7.1 (stacked tight classes; taxonomy, positive coefficient law, invertible level separation — all parametric in the block count, applied at the aligned length q′) identifies this stacked initial system with the reduction of the pinned permanental section, and Theorem II.5.1 / Complement II.5.2 (Hensel lifting over the valuation ring) lifts each solution to a distinct isolated point of Γ_n ∩ W for the affine-linear subspace W realizing the design and pins:

#{isolated points of Γ_n ∩ W} ≥ S ^B.

#### II.8.4 Parameters and arithmetic

Set log₂ n

⌊n⌋

β = β(n) =

, Q = Q(n) = − β + 1.

3

3 log2 log2 n

For all large n: β ≥ 10, and q₀(β) ≤ n²/³ ≤ Q (since log₂ q₀(β) ≤ log₂ β! + 2β + 10 log₂ β + 5 ≤ ¹₃ log₂ n + ¹₆ log₂ n + O(log log n) ≤ ²₃ log₂ n), so §II.8.2 applies with this Q and every band is instantiated at the one aligned length q′ ≤ Q; the row and column budgets close (Bβ ≤ n/3 battery rows, B(β + 2) ≤ n/3 pool rows, q′ + β − 1 ≤⌊n/3⌋ shared columns; unused shared columns are inert for the tight-class taxonomy, §II.7). Then, for all large n, using B ≥ n/(4β) and Q ≥ n/3.05:

n n n²

log₂ #{isolated points} ≥ B · ¹₄ Q β log₂ β ≥

```
     12.2 · β log₂ β =
4β ·                    48.8 log² β,
```

and log₂ β ≥ ¹₂ log₂ log₂ n once log₂ log₂ n ≥ 13. By the master inequality (Corollary II.2.2),

C(perm_n) ≥ 15 · n² 2 log₂ log₂ n ≥ n² log² log² n

48.8 · 1

500

for all sufficiently large n (explicitly for n ≥ 2²¹³, the smaller n being absorbed by shrinking the constant), and in particular C(perm_n) = ω(n²).

Remark (the role of the Core Theorem). The only use of §II.6.4(d4) is through §II.8.1: the nonvanishing of P — equivalently the finiteness of B₂(β) — requires precisely D_β̸ = 0 as an element of Q(a, Y, Z), i.e. D_β̸ ≡ 0 as a polynomial in the jet directions (Y, Z) (it does not involve a). This is what Theorem D proves, for every β ≥ 2.

### Appendix A: relation to known obstructions

- (i) No characters or cancellation. All anchor units are positive and every initial coefficient is a positive sum (Theorem II.4.1(2)); support-only decoupling is impossible, but is not used: the design needs only one-sided domination margins, which the weights provide.
- (ii) The multiplicativity collapse. Designs whose tight coefficients factor over deleted columns collapse onto row sums and have no isolated points; here the rooted pickup makes the tight support depend on cols(A) ∋ z₁₊_j — non-multiplicative — and the instances computed in Appendix B have finite solution sets.
- (iii) Twins. Monomials with equal (rows, cols) have equal coefficients (a structural identity); the count object N_(j,k) aggregates them, and the Count Lemma operates directly at the aggregated level.
- (iv) Caps. Product and tiling designs cap at 2^O⁽ⁿ²⁾; the present design is a single non-product system whose generic-coefficient count provably reaches 2^(Θ()ⁿ²^(log log)ⁿ⁾ (compare §II.6.2 and Lemma E).

### Appendix B: computer-algebra corroboration

The following statements were additionally checked by exact computer algebra (rational arithmetic) in small cases.

- The tight-class statements of Theorem II.4.1 (valuation inequality and the closed form of the initial coefficients) for (β, q) ∈{(2, 3), (3, 3)} and the corresponding matrix sizes, and the invertibility of the delete-one matrix E for β = 2, 3.
- The stacked tight-class law of Theorem II.7.1 (singleton, own-band pair, cross-band pair and third-order coefficients) for two stacked bands with β = 2.

(_q₋₁)

- The exact counts S(2, q) = 2^q⁻¹ −

₂ for q = 2,..., 8 (values 2, 3, 5, 10, 22, 49, 107), together with S(3, 1) = 2, S(3, 2) = 3, S(3, 3) = 15, S(3, 4) = 107, S(4, 2) = 4 and S(4, 3) = 89, computed from Gr¨obner staircases at random rational targets.

- The Structure Theorem identity N_(m,k) = F_k(x⁽^m⁾; ∆) on staggered boards, including partial (head/tail) columns by zero-padding, for (β, q) = (2, 4), (2, 5), (3, 4), (3, 6), (4, 5), (4, 6); and the top form F_k(x; 0) = (−1)^k⁻¹k! e_k(x) for β ≤ 5.
- The graded triangularity and universality of Theorem U, and the resulting bad sets B₁(2) =

B₁(3) = {1}, B₁(4) = ∅.

- The jet formulas of §II.6.4(d1) for β ≤ 4.
- Lemma D1 (multilinearity, row-support decomposition and initial forms) and Lemma D3 (vanishing pattern of J₀ and det J₀ = ∏_k det L⁽^k⁾) for β ≤ 7; the closed form of Theorem D6 for all 2 ≤ k ≤ β ≤ 8; and D_β̸ = 0 at random rational points for β ≤ 7, with homogeneity degrees d₃ = 6, d₄ = 18, d₅ = 40, d₆ = 75.
- Nondegenerate arranged window configurations at β = 3, 4, 5, and, on aligned boards, nondegeneracy of arranged windows exactly off the bad set (for instance det DN̸ = 0 at (β, s) = (2, 3), (2, 4), (2, 5), (3, 2), (3, 3) and det DN ≡ 0 along the whole chart at (β, s) = (_q₋₁)

(2, 2), matching B(2) = {1, 2} and the exact law S(2, q) = 2^q⁻¹−₂ ); and the equivariant transport of Lemma A at (β, s) = (2, 3), where all ((2!)!)³ = 8 arrangements are pairwise distinct, lie in one fiber and are nondegenerate.

### Appendix C: full proofs for §II.6.4

**Proposition A (isolated points bound the degree).** If some fiber Φ⁻¹(y₀) of a polynomial map Φ: C^N → C^N has M isolated points, then Φ is dominant and its generic fiber has at least M points.

Proof. If Φ were not dominant, every nonempty fiber of Φ: C^N → im Φ would have every component of dimension at least N − dim im Φ ≥ 1, so no fiber could have an isolated point. Hence Φ is dominant and there is a dense Zariski-open U in the target with #Φ⁻¹(y) = deg Φ for y ∈ U. Let x₁,..., x_M be isolated in Φ⁻¹(y₀); pick disjoint closed balls ¯B_i ∋ x_i with Φ⁻¹(y₀) ∩ ¯B_i = {x_i}; then y₀ /∈ Φ(∂B_i) (a compact set), so there are Euclidean balls V_i ∋ y₀ with V_i ∩ Φ(∂B_i) = ∅. For y ∈ V_i the topological degree of Φ − y on B_i is constant in y and equals the local index of Φ at x_i, which for a holomorphic map at an isolated zero is at least 1; hence Φ⁻¹(y) ∩ B_i̸ = ∅. Choosing y ∈ U ∩ ⋂_i V_i (possible, since U is Euclidean-dense) gives deg Φ ≥ M.

**Lemma O (orbit seeds).** If g_T = γ_|_T_| (symmetric aggregates) and a ∈ C^β has pairwise distinct coordinates, then with η := F(a; g) the solution set of F(·; g) = η is exactly the S_β-orbit {σa}, and all β! roots are simple.

Proof. The structure formula (§II.6.1) shows that each F_k(·; g) is a symmetric polynomial when g is symmetric, so the orbit is contained in the solution set, giving β! distinct solutions. By the Top-Form Lemma (§II.6.2) the system is a complete intersection of degrees 1,..., β with no zeros at infinity for all parameter values, so the solution count with multiplicity is exactly β!. Hence every orbit point is a simple root (and there are no others); simplicity of a square system’s root is invertibility of its Jacobian.

**Euler–Jacobi Lemma.** Let F₁,..., F_β have degrees 1,..., β, leading forms with only the trivial common zero, and simple roots; let J be the Jacobian determinant. For a polynomial H: (a)

(_β)

(_β)

if deg H ≤ − 1 then ∑_ξ H(ξ)/J(ξ) = 0; (b) if deg H = the sum depends only on the leading forms of H and of the F_k.

2

2

Proof. The functional τ(H) = ∑_ξ H/J has the global residue representation

```
               ∮           /∏
τ(H) = (2πi)⁻^β       H dx F_k
                {|F_k|=δ}
                              k
```

(properness coming from the no-zeros-at-infinity hypothesis), which is holomorphic in the coefficients of the F_k along families with fixed leading forms and agrees with the root sum off the discriminant, hence everywhere. Rescaling x �→ λx maps the family to itself and multiplies τ by λ^(deg)^H⁻(^β2)(1 + o(1)) as λ →∞; boundedness forces (a), and in case (b) the limit kills all sub-leading terms, proving the dependence claim. (This is the classical Euler–Jacobi vanishing theorem in the inhomogeneous complete-intersection form; see [4, 13].)

**Theorem U (coupling universality).** For any parameters with simple local roots, the complete-ensemble coupling Σ₁ = ∑_(all) _β_! _(roots) W(ξ)A(ξ)⁻¹B(ξ) is graded-triangular (that is, (Σ₁)_(T,T)_′ = 0 for |T| < |T ′|) and its graded-diagonal blocks are universal (they depend only on β).

Proof. Each entry of Σ₁ is ∑_ξ H_(T,T)_′(ξ)/ det A(ξ) with H = (W adjA B)_(T,T)_′ of degree at most (_β)

₂ + |T| −|T ′| by the weighted-degree bookkeeping (W_(T,r) has degree |T| − 1; A_(k,r) has degree k−1 with top form (−1)^k⁻¹k!e_k₋₁(x_ˆ_r); B_(k,T)_′ has degree k−|T ′|), while det A has degree exactly (_β)

₂ with top form a nonzero multiple of the Vandermonde. Apply the Euler–Jacobi Lemma: entries with |T| < |T ′| vanish (case (a)); entries with |T| = |T ′| depend only on the leading forms (case (b)), which are parameter-free — hence universal in β. With s complete ensembles, Σ = s Σ^(univ) + (strictly graded-lower), so det(I + Σ) = ∏_t det(I + s Σ^(univ)

- (t) ), a polynomial in s equal to 1 at s = 0: the set of integers s with I + Σ singular is finite and computable.

**Lemma L (reduction to the matrix** M). Let u∗ be an arranged window configuration (bulk columns carrying the roots of their blocks’ local systems, head/tail cells at (y, z)) at which every bulk column’s local Jacobian A_m = D_xF(ξ_m; ˆg) is invertible (true at orbit seeds by Lemma O, and on the chart by continuity). Then u∗ is an isolated, nondegenerate point of its fiber if and only if the square matrix

```
              )
   (I + Σ −W_h −W_t
M =
    B_H A_H 0
```

is nonsingular, where Σ = ∑_m W(ξ_m)A⁻¹

_m B_m.

Proof. Near u∗, each bulk column’s cells are determined by the aggregates: the pin equations of column m read F(·; ˆg) = ε_m with A_m invertible, so by the implicit function theorem the column equals the analytic root function ξ_m(ˆg), with D_ˆ_gξ_m = −A⁻¹

_m B_m. Substituting, the fiber near u∗ is the zero set of

(G) the aggregate consistency δˆg = Ξ(δˆg) + h(y + δy) − h(y) + t(z + δz) − t(z), where Ξ is the induced change of the bulk columns’ contributions, and

(H) the head columns’ pin equations F ⁽^c⁾(y⁽^c⁾ + δy⁽^c⁾; ˆg + δˆg) = ε_(c,)_·.

The derivative of a column’s aggregate contribution along δˆg is W(ξ_m)D_ˆ_gξ_m = −C(ξ_m), so the linearization of (G) is (I +Σ)δˆg = W_hδy+W_tδz, while the linearization of (H) is A_Hδy+B_Hδˆg =

(_β)

0. The unknowns are δˆg (G of them) and δy, δz (₂ each); the equations are G from (G) and β(β − 1) from (H) — a square system. A nonsingular linearization makes 0 an isolated nondegenerate solution of (G) & (H), hence u∗ isolated and nondegenerate in the fiber (the bulk cells follow analytically); conversely a singular M gives a kernel direction tangent to the fiber.

**Lemma C (the consistency chart).** Define K(ˆg; y, z) := ˆg − ∑_(i,j)[ξ_j(ˆg; η⁽^i⁾)] − h(y) − t(z), where the ξ_j(ˆg; η) are the local root functions. Then D_ˆ_gK = I +Σ; if I +Σ is invertible at a seed, then for all small (y, z) (and target shifts) there is a unique nearby consistent ˆg(y, z), analytic in all parameters, and the consistent configurations form a smooth connected chart through the seed family.

Proof. Implicit differentiation of F(ξ; ˆg) = η as in Lemma L; the seed family — tuples (a⁽^i⁾) with distinct coordinates — is connected, being the complement of a discriminant in a product of affine spaces.

### Appendix D: proof of the Core Theorem (§II.6.4(d4))

### D.0 Setting and statement

Rows are indexed by r ∈{0, 1,..., β − 1}. The bare window has β(β − 1) independent cell variables:

- head cells y_(c,r), for 1 ≤ c ≤ β − 1 and 0 ≤ r < c (head column c carries exactly the rows

[0, c) = {0,..., c − 1});

- tail cells z_(c,r), for 1 ≤ c ≤ β − 1 and c ≤ r ≤ β − 1 (tail column c carries exactly the rows [c, β)).

(These are the partial columns of the staggered board of §II.6.1 at orbit count s = 0: on the β × (q + β − 1) diagonal band the c-th head column from the left carries the rows [0, c) and the c-th tail column from the left carries the rows [c, β); the labels here are intrinsic and no board is needed.) Row r carries exactly β − 1 cells: the β − 1 − r head cells y_(c,r) (for c > r) and the r tail cells z_(c,r) (for c ≤ r). Write R_ρ for the set of cells in row ρ.

For ∅̸ = B ⊆ [0, β) the aggregates of the bare window are

```
              ∑ ∏                ∑ ∏
ˆg_B(y, z) =            y_(c,r) +         z_(c,r),
            c>max B r∈B        c≤min B r∈B
```

the sum over all window columns containing all rows of B of that column’s cell product over B (head columns c contribute iff B ⊆ [0, c), i.e. c > max B; tail columns iff B ⊆ [c, β), i.e. c ≤ min B). For each head column c′ ∈{1,..., β −1} let χ⁽^c′⁾ denote its zero-padded cell vector,

_B := ∏r∈B χ(c′)

^χ⁽^c′⁾ = y_c′_(,r) for r < c′ and χ⁽^c′⁾ = 0 for r ≥ c′, and set χ⁽^c′⁾ r.

r r

With the Structure Theorem polynomials (x a β-vector, g = (g_B))

```
            β−1
            ∑ ∑ ∑ ∏
F_k(x; g) = x_r                      (−1)|^B|−¹(|B| − 1)! (g_B − x_B) (k = 1, . . . , β),
            r=0   S⊆[0,β)\{r} π⊢S B∈π
                   |S|=k−1
```

where π runs over the set partitions of S and x_B = ∏_r_∈_B x_r, the bare-window map is the polynomial self-map of affine β(β − 1)-space

F: (y, z) �−→ _F₍_c′_(,k)₎

c′=1,...,β−1, k=1,...,β,

and

F₍_c′_(,k)₎ := F_k χ⁽^c′⁾; ˆg(y, z),

D_β := det DF ∈ Z[y, z] is its Jacobian determinant with respect to all β(β −1) cells (§II.6.4(d3); F₍_c′_(,k)₎ is the level-k pin equation of head column c′ of the bare window). Each ˆg_B is homogeneous of degree |B| and each F₍_c′_(,k)₎ homogeneous of degree k, so D_β is homogeneous of degree d_β = (β − 1) ∑^β_k₌₁(k − 1) = β(β − 1)²/2.

It is convenient to introduce the cumulant transform: for T ⊆ [0, β),

```
            ∑ ∏
K⁽^c′⁾(T) :=        (−1)|^B|−¹(|B| − 1)! M⁽^c′⁾ ^M⁽^c′⁾ := ˆg_B − χ⁽^c′⁾ _B , _B ,
                                                 B
            π⊢T B∈π
```

with K⁽^c′⁾(∅) = 1. Grouping the defining sum of F_k by the prefactor row and the partitioned set gives the identity

```
          β−1
          ∑ r χ(c′) ∑
F₍_c′_(,k)₎ =                K⁽^c′⁾(S).                     (D.0.1)
          r=0      S⊆[0,β)\{r}
                    |S|=k−1
```

**Theorem D (Core Theorem).** For every β ≥ 2, D_β̸ ≡ 0.

### D.1 Row grading and the support decomposition

Assign to each cell its row: row(y_(c,r)) = row(z_(c,r)) = r. The polynomial ring Q[y, z] carries the Z^β_≥₀-grading in which the multidegree of a monomial records, for each row ρ, its total degree in the cells of row ρ. For a subset T ⊆ [0, β) let Π_T be the linear projection onto the span of the multilinear monomials of row support exactly T (one cell from each row of T, no other cells).

**Lemma D1 (support decomposition).** For every c′, k:

1. every monomial of F₍_c′_(,k)₎ is multilinear in the cells and its row multiset is a set of exactly k distinct rows;
2. for every k-subset T ⊆ [0, β),

```
                                ∑ K₍_c_′₎(         )
                   Π_T F₍_c′_(,k)₎ = ^χ⁽^c′⁾ r T \ {r} =: F^T₍_c′_(,k)₎,
                                r∈T
and F₍_c′_(,k)₎ = ∑_|_T_|₌_k _F_T₍_c′_(,k)₎_.
```

Proof. Each ˆg_B is, by definition, a sum of products of one cell from each row of B and no other cells: it is multilinear with row support exactly B, and the same holds for χ⁽_B^c′⁾ (a single such product, or 0), hence for every monomial of M⁽^c′⁾

_B. A term of (D.0.1) indexed by (r, S, π) is )M(c′)

χ(c′) ∏ (

_B_∈_π (−1)|^B|−¹(|B| − 1)! _B; since {r} and the blocks B ∈ π are pairwise disjoint with union the k-set T = {r} ⊔ S, every monomial of this term takes exactly one cell from each row of T and no others. This proves 1 (for the sum (D.0.1)), and shows that the term (r, S, π) is fixed by Π_T for T = {r} ⊔ S and annihilated by Π_T_′ for T ′̸ = T. Applying Π_T to (D.0.1) retains exactly the terms with r ∈ T and S = T \ {r}; re-assembling the inner partition sums into K⁽^c′⁾(T \ {r}) gives 2; and summing 2 over all k-subsets T recovers (D.0.1), which also proves the final decomposition.

r

Note that χ⁽^c′⁾ = 0 for r ≥ c′, so the r-sum in F^T₍_c_′_(,k)₎ effectively runs over r ∈ T ∩ [0, c′); and

r

F^T₍_c_′_(,k)₎ involves only cells in the rows of T (each K⁽^c′⁾(T \{r}) involves only M_B with B ⊆ T \{r}).

**Lemma D1′ (injective-matching form; sign-free).** Index the window columns by C = {H₁,..., H_β₋₁, T₁,..., T_β₋₁} and set M_H_c_(,r) := y_(c,r) [r < c] and M_T_c_(,r) := z_(c,r) [r ≥ c] (the incidence weights of the window, with head and tail copies of an index c treated as distinct columns). Then for every c′ and every T ⊆ [0, β):

K⁽^c′⁾(T) =

M_f₍_r₎_(,r), and hence F₍_c′_(,k)₎ =

```
                                                                                     M_f₍_r₎_(,r) :
f: T↪C\{H_c′} r∈T
```

|T|=k, f: T↪C injective r∈T

H_c′∈im f

f injective

the (c′, k)-coordinate of F is the weighted count of k-cell partial matchings of rows to columns (one cell per row, one per column) forced to use head column c′, with all coefficients +1; and in⁽^c′⁾ is the same sum restricted to row set exactly [0, k).

```
k
                     B = ∑     ∏
```

Proof. By definition M⁽^c′⁾ = ˆg_B − χ⁽^c′⁾

B

_c_(∈C\{)_H_c_′_} _r_∈_B M_c_(,r) (the aggregate is the sum over

all columns supporting B, and subtracting χ⁽_B^c′⁾ removes exactly the H_c′-term). Expanding the product over the blocks of a partition π ⊢ T and interchanging sums,

```
              ∑ (∏               ) ∑ ∏
K⁽^c′⁾(T) =               Mh(r),r ·                (−1)|^B|−¹(|B| − 1)! ,
           h:T→C\{H_c′} r∈T            π⊢T     B∈π
```

π refines ker h

where ker h is the partition of T into the fibers of h (a partition-plus-column-choices datum induces the map h constant on blocks, and conversely the partitions compatible with a given h are exactly the refinements of ker h, the column choice then being determined). The inner sum factors over the fibers F ∈ ker h as ∏_F

formula

_π_F_⊢_F _B(−1)|^B|−¹(|B|−1)!, and by the exponential

```
∑ ∑ ∏ t^m                       (       )
            (−1)|^B|−¹(|B| − 1)! = exp log(1 + t) = 1 + t,
_m_≥₀ m! _B_∈_π
      π⊢[m]
```

each factor equals 1 if |F| ≤ 1 and 0 if |F| ≥ 2. So only injective h survive, each with coefficient 1. The formula for F₍_c′_(,k)₎ follows from (D.0.1) (note χ⁽_r^c′⁾ = M_H_c_′_(,r), and an injective f on T using H_c′ decomposes uniquely as the forced cell (r, H_c′) plus an injection of T \ {r} avoiding H_c′); the statement for in⁽^c′⁾ is then Lemma D1.2.

k

Lemma D1′ is not needed for the main line below — Lemmas D4–D5 are proved directly from the partition-sum definition — but it renders all signs transparent, identifies F with the forced-column rook map of §II.6.1 restricted to the bare window, and provides the reader with an independent combinatorial route to every entry computation below: an entry of L⁽^k⁾ is a doubly-rooted matching sum, and at the sparse point E_k of §D.3 the surviving matchings can be listed by hand.

Fix integer weights 0 < ω₀ < ω₁ < · · · < ω_β₋₁ (for instance ω_r = r+1; any strictly increasing choice works). For T ⊆ [0, β) put ω(T) = ∑_r_∈_T ω_r and W_k := ω([0, k)) = ω₀ + · · · + ω_k₋₁.

**Lemma D2 (weight gap).** For every k-subset T ⊆ [0, β), ω(T) ≥ W_k, with equality if and only if T = [0, k).

Proof. List T = {t₁ < · · · < t_k}; then t_i ≥ i − 1 for all i, so ω(T) = ∑_i ω_t_i ≥ ∑_i ω_i₋₁ = W_k by monotonicity. If T̸ = [0, k) then t_i > i − 1 for some i, and strict monotonicity of ω makes the inequality strict.

Define the initial form of the (c′, k)-equation:

```
                      ∑ K₍_c_′₎(                 )
                          χ(c′)
in⁽^c′⁾ := F^([0)^(,k)⁾    r         [0, k) \ {r} ,
  k         (c′,k) =
                      r<k
```

a polynomial in the cells of rows 0,..., k − 1 only. For k = 1: in⁽₁^c′⁾ = χ⁽^c′⁾ K⁽^c′⁾(∅) = y_c′,₀.

0

### D.2 The graded degeneration is block triangular

Let t be an indeterminate and s_t the substitution scaling every row-ρ cell by t^ω^ρ. Order the equations (c′, k) by level k = 1,..., β (each level a group of β − 1 equations, c′ = 1,..., β − 1) and the variables by row ρ = 0,..., β − 1 (each row a group of β − 1 cells, in any fixed order inside a group). Define the renormalized Jacobian

J_t := diag t⁻^W^k ₍_c_′_(,k)₎ · D F ◦ s_t.

**Lemma D3 (triangularization).** With this ordering:

1. the entry of J_t in equation row (c′, k) and variable column u ∈ R_ρ is

```
( )                ∑       _t _ω₍_T₎₋_W_k ∂F^T₍_c′_(,k)₎
 J_t ₍_c′_(,k)₎_(, u) ₌                         ∈ Q[t, y, z],
                                        ∂u
                |T|=k, ρ∈T
```

all exponents being ≥ 0;

k ]

2. at t = 0: the block of J₀ in level k and row group ρ equals ∂ in⁽^c′⁾/∂u

```
                                                                           _c′_(, u)_∈_R_ρ if ρ ≤ k − 1,
and 0 if ρ ≥ k;
```

3. hence J₀ is block lower triangular for the pairing (level k) ↔ (row group k−1), with square diagonal blocks

```
         [    k / ]
L⁽^k⁾ := ∂ in⁽^c′⁾ ∂u                        (k = 1, . . . , β),
                      c′=1,...,β−1, u∈R_k₋₁
```

each of size (β − 1) × (β − 1), and det J₀ = ∏^β_k₌₁ det L⁽^k⁾, with L⁽¹⁾ = I_β₋₁;

4. if det L⁽^k⁾̸ ≡ 0 in Q[y, z] for every k, then D_β̸ ≡ 0.

Proof. 1. By Lemma D1, F₍_c′_(,k)₎ = ∑

_|_T_|₌_k _F_T₍_c_′_(,k)₎ with F^T₍_c_′_(,k)₎ multilinear of row support T, so F^T₍_c_′_(,k)₎ ◦ s_t = t^ω⁽^T⁾ F^T₍_c_′_(,k)₎. Differentiating with respect to the coordinate u ∈ R_ρ kills the terms with ρ /∈ T and gives ∂(F^T₍_c_′_(,k)₎ ◦ s_t)/∂u = t^ω⁽^T⁾ ∂F^T₍_c_′_(,k)₎/∂u (both sides are polynomials in (Y, Z) after the substitution; the scaling factor of the monomials is unchanged by the derivative in the scaled coordinates precisely because we differentiate the composite with respect to the unscaled variable — explicitly, if G is row-homogeneous with support T then G ◦ s_t = t^ω⁽^T⁾G as polynomial maps, and one differentiates this identity). Multiplying the (c′, k)-row by t⁻^W^k and invoking Lemma D2 gives the display with exponents ω(T) − W_k ≥ 0.

2. Setting t = 0 retains exactly the terms with ω(T) = W_k, i.e. T = [0, k) (Lemma D2), which require ρ ∈ [0, k), i.e. ρ ≤ k − 1; the surviving entry is ∂F^([0)^(,k)⁾

```
₍_c_′_(,k)₎/∂u = ∂ in⁽^c′⁾/∂u.
                k
```

3. By 2, the (k, ρ)-block of J₀ vanishes whenever ρ ≥ k. With equation groups ordered k = 1,..., β and variable groups ordered ρ = 0,..., β −1, the k-th equation group faces the k-th variable group ρ = k − 1 on the diagonal, so J₀ is block lower triangular (every block strictly above the diagonal has ρ > k − 1, hence vanishes) with square diagonal blocks L⁽^k⁾ of size β − 1; the determinant of such a matrix is the product of the diagonal-block determinants, with no sign. For k = 1, in⁽^c′⁾ = y_c′,₀ and R₀ = {y_(c,)₀: 1 ≤ c ≤ β − 1}, so L⁽¹⁾ is the identity (ordering

1

R₀ by c).

4. Over the field Q(t) the chain rule gives

D(F ◦ s_t)(Y, Z) = DF (s_t(Y, Z)) · diag(t^ω^(row()^u⁾)_u,

hence det D(F ◦ s_t)(Y, Z) = D_β s_t(Y, Z) · t⁽^β⁻¹⁾ ∑^ρ ^ω^ρ,

and so, with the integer N := (β − 1) ∑_ρ ω_ρ − (β − 1) ∑_k W_k,

det J_t = t ^N D_β s_t(Y, Z) in Q(t)[Y, Z].

If D_β ≡ 0, the right-hand side vanishes identically, so det J_t ≡ 0 and in particular det J₀ = 0; but by 3 and the hypothesis, det J₀ = ∏_k det L⁽^k⁾ is a product of nonzero elements of the integral domain Q[y, z] — a contradiction.

By Lemma D3.3–4 it remains to prove that det L⁽^k⁾̸ ≡ 0 for 2 ≤ k ≤ β. We now prove it for all β, with a closed form.

### D.3 The evaluation point E_k and the entries of L⁽^k⁾|_E_k

Fix k with 2 ≤ k ≤ β and set ρ := k − 1 ∈{1,..., β − 1}. Let u₁,..., u_ρ, v₁,..., v_ρ₋₁ be fresh indeterminates and let E_k be the substitution

y_(c,c)₋₁ := u_c (1 ≤ c ≤ ρ), z_(c,c) := v_c (1 ≤ c ≤ ρ − 1), every other cell := 0.

(The active head cell of head column c ≤ ρ is its bottom cell, row c − 1; the active tail cell of tail column c ≤ ρ − 1 is its top cell, row c. All active cells lie in rows ≤ ρ − 1; head columns c > ρ and tail columns c ≥ ρ are entirely zero.) Define

```
                                              ρ−1
                                              ∏
w₀ := u₁, w_t := u_t₊₁ + v_t (1 ≤ t ≤ ρ − 1), W := w_t,
                                              t=0
```

and for T ⊆ [0, ρ) write W_T := ∏_t_∈_T w_t (so W = W_([0)_(,ρ)₎).

**Lemma D4 (aggregates at** E_k). Under E_k every column has at most one nonzero cell. Consequently:

1. ˆg_B|_E_k = 0 for all B with |B| ≥ 2, and χ⁽^c′⁾

_B |_E_k = 0 for all B with |B| ≥ 2 and all c′; hence

```
   M(c′)
     _B |_E_k = 0 for |B| ≥ 2;
2. ˆg_{_t_}|_E_k = w_t for 0 ≤ t ≤ ρ − 1 and ˆg_{_t_}|_E_k = 0 for t ≥ ρ;
```

3. χ⁽^c′⁾|_E_k = u_c′ δ_(r,c)′₋₁ for 1 ≤ c′ ≤ ρ, and χ⁽^c′⁾|_E_k = 0 for c′ ≥ k; hence, for every c′:

```
 r
M(c′)
  _{_t_} |_E_k = w_t for t ≤ ρ − 1 with t̸ = c′ − 1; M⁽^c′⁾
```

_{_c_′₋₁_}|_E_k = w_c′₋₁ − u_c′ when c′ ≤ ρ; and

M(c′)

_{_t_} |_E_k = 0 for every t ≥ ρ (in particular M⁽^c′⁾ _{_ρ_} |_E_k = 0).

Proof. Head column c has (at most) the single active cell y_(c,c)₋₁ (present iff c ≤ ρ); tail column c has (at most) the single active cell z_(c,c) (present iff c ≤ ρ − 1). A monomial of ˆg_B with |B| ≥ 2 is a product of at least 2 distinct cells of one column, hence vanishes at E_k; likewise χ⁽_B^c′⁾ is a product of at least 2 distinct cells of head column c′. For singletons: the active cells in row t are y_t₊₁_(,t) = u_t₊₁ (present iff t + 1 ≤ ρ) and z_(t,t) = v_t (present iff 1 ≤ t ≤ ρ − 1); summing, ˆg_{₀_}|_E_k = u₁ = w₀ and ˆg_{_t_}|_E_k = u_t₊₁ + v_t = w_t for 1 ≤ t ≤ ρ − 1, while rows t ≥ ρ host no active cells. Part 3 is immediate from the definition of E_k and part 2.

We now compute every entry of L⁽^k⁾|_E_k (derivatives first, then evaluation). The rows of L⁽^k⁾ are indexed by c′ ∈{1,..., β − 1}; the columns by the row-ρ cells

R_ρ = { y_(d,ρ): ρ + 1 ≤ d ≤ β − 1 } ∪{ z_(c,ρ): 1 ≤ c ≤ ρ },

ρ tail cells

β−k head cells

ordered head cells first (d increasing), then tail cells (c increasing). Recall that

```
            ∑                               )
in⁽^c′⁾ =           y_c′_(,r) K⁽^c′⁾([0, k) \ {r}
  k
         r<min(k,c′)
```

(using χ⁽^c′⁾ = y_c′_(,r) for r < c′ and = 0 otherwise), and record two facts used repeatedly.

r

(F-a) Which M’s depend on a row-ρ cell. M_B⁽^c′⁾ = ˆg_B −χ⁽^c′⁾ involves only cells in the rows of

B

B; so a row-ρ cell can occur only if ρ ∈ B. Moreover for B ∋ ρ: ˆg_B depends on the head cells y_(d,ρ) (d > max B ≥ ρ, hence every d ≥ ρ + 1 with B ⊆ [0, d)) and on the tail cells z_(c,ρ) (c ≤ min B); while χ⁽^c′⁾ contains the factor χ⁽^c′⁾, which is the variable y_c′_(,ρ) if c′ > ρ and is identically 0 if c′ ≤ ρ.

ρ

B

(F-b) Derivative of K⁽^c′⁾(T) at E_k. By the product rule,

B |||_E_k ∂M⁽^c′⁾ ||| ∏

∂K⁽^c′⁾(T)||| ∑ ∑

=

(−1)|^B⁰|−¹(|B₀| − 1)! ^B₀

(−1)|^B|−¹(|B| − 1)! M⁽^c′⁾, ∂u E_k

∂u E_k_B_∈_π_(\{)_B₀_}

π⊢T B₀∈π

and by Lemma D4.1 the undifferentiated blocks of a surviving partition must all be singletons. Hence, for a row-ρ cell u and T ∋ ρ,

```
        |||      ∑                                     M(c′)|||
∂K⁽^c′⁾(T)                               ∂M⁽^c′⁾ ||| ∏
            =          (−1)|^B⁰|−¹(|B₀| − 1)! ^B₀        {t} .       (D.3.1)
   ∂u E_k _B₀_⊆_(T,) _ρ_∈_B₀               ∂u E_k _t_∈_T_\_B₀ E_k
```

(Partitions of T whose differentiated block is B₀ and whose other blocks are singletons exist and are unique; B₀ must contain ρ by (F-a).)

**Lemma D5 (entries of** L⁽^k⁾|_E_k). Let T_c′ := [0, k) \ {c′ − 1} for 1 ≤ c′ ≤ ρ (so ρ ∈ T_c′ and T_c′ \ {ρ} = [0, ρ) \ {c′ − 1}). Then:

1. (high rows) for k ≤ c′ ≤ β − 1 and all row-ρ cells:

```
     k |||                           k |||
∂ in⁽^c′⁾                       ∂ in⁽^c′⁾
             = W δ_(d,c)′,                   = 0;
 ∂y_(d,ρ) E_k                    ∂z_(c,ρ) E_k
```

2. (low rows, head cells) for 1 ≤ c′ ≤ ρ and ρ + 1 ≤ d ≤ β − 1:

k |||

∂ in⁽^c′⁾

₌_u_c′_W_([0)_(,ρ)₎_(\{)_c′₋₁_} (independently of d); ∂y_(d,ρ) E_k

3. (low rows, tail cells) for 1 ≤ c′ ≤ ρ and 1 ≤ c ≤ ρ:

```
    k |||         (                                                                   )
∂ in⁽^c′⁾
            = u_c′ W_([0)_(,ρ)₎_(\{)_c′₋₁_} − [ c̸ = c′ − 1 ∧ c ≤ ρ − 1 ] v_c W_([0)_(,ρ)₎_(\{)_c′₋₁_(, c)_} .
 ∂z_(c,ρ) E_k
```

Proof. **(1).** Let c′ ≥ k, so all prefactors y_c′_(,r) (r < k ≤ c′) are genuine variables of in⁽_k^c′⁾ but vanish at E_k (the active head cells are y_(c,c)₋₁ with c ≤ ρ < c′). Derivative terms in which ∂/∂u hits a K-factor retain the prefactor y_c′_(,r) and die at E_k; so

```
∂ in⁽^c′⁾ ||| ∑                       )|||E_k
   k = [ u = y_c′_(,r) ] K⁽^c′⁾([0, k) \ {r} .
  ∂u E_k _(r<k)
```

A row-ρ cell equals y_c′_(,r) for some r < k iff u = y_c′_(,ρ) (using ρ = k − 1 < k and c′ > ρ); this forces d = c′ in the head-cell case and never happens in the tail-cell case. It remains to evaluate K⁽^c′⁾([0, k)\{ρ})|_E_k = K⁽^c′⁾([0, ρ))|_E_k: by Lemma D4.1 only the all-singleton partition survives, giving ∏_(t<ρ) _M₍_c′₎

_{_t_} |_E_k = ∏_(t<ρ) w_t = W, where M⁽^c′⁾

_{_t_} |_E_k = w_t because χ⁽^c′⁾|_E_k = 0 for c′ ≥ k (Lemma D4.3). This proves (1).

- (2) **and (3).** Let c′ ≤ ρ. Now the prefactors y_c′_(,r) have r < c′ ≤ ρ, so no prefactor is a row-ρ cell and the derivative passes to the K-factors:

```
   k |||                           |||              |||
∂ in⁽^c′⁾ ∑ ||| · ∂K⁽^c′⁾([0, k) \ {r}) = u_c_′ · ∂K⁽^c′⁾(T_c′)
        = yc′,r                                        ,
 ∂u E_k _(r<c)′  E_k      ∂u        E_k        ∂u E_k
```

by Lemma D4.3 (y_c′_(,r)|_E_k = u_c′δ_(r,c)′₋₁). We evaluate the right-hand factor via (D.3.1); note that the singleton values there are M⁽^c′⁾

_{_t_} |_E_k = w_t for all t ∈ T_c′ \ B₀ ⊆ [0, ρ) \ {c′ − 1} (Lemma D4.3; t̸ = c′ − 1 and t ≤ ρ − 1). By (F-a), and since χ⁽^c′⁾

_B₀ ≡ 0 for B₀ ∋ ρ when c′ ≤ ρ, only ˆg_B₀ is differentiated. We list the blocks B₀ ∋ ρ, B₀ ⊆ T_c′, with ∂ˆg_B₀/∂u|_E_k̸ = 0.

Case u = y_(d,ρ), d ≥ ρ + 1. Here ∂ˆg_B₀/∂y_(d,ρ) = [ d > max B₀] ∏_r_∈_B₀_(\{)_ρ_} y_(d,r). Since ρ ∈ B₀, max B₀ = ρ and the condition reads d > ρ, which holds. At E_k every cell of head column d ≥ ρ + 1 vanishes, so the product is nonzero only when empty: B₀ = {ρ}, with derivative 1 and sign/factorial factor (−1)⁰0! = 1. Then (D.3.1) gives

```
           |||      ∏
∂K⁽^c′⁾(T_c′)
               =          wt = W[0,ρ)\{c′−1},
   ∂y_(d,ρ) E_k _t_∈_T_c_′_(\{)_ρ_}
```

independently of d; multiplying by u_c′ proves (2).

Case u = z_(c,ρ), 1 ≤ c ≤ ρ. Here ∂ˆg_B₀/∂z_(c,ρ) = [ c ≤ min B₀] ∏_r_∈_B₀_(\{)_ρ_} z_(c,r) (only tail column c carries the cell z_(c,ρ)). At E_k the only (possibly) nonzero cell of tail column c is z_(c,c) = v_c, present iff c ≤ ρ − 1. So the product is nonzero only if B₀ \ {ρ} ⊆{c}:

- B₀ = {ρ}: derivative 1 (the condition c ≤ ρ holds); factor 1; contribution W_([0)_(,ρ)₎_(\{)_c′₋₁_}.
- B₀ = {c, ρ} with c < ρ: this requires B₀ ⊆ T_c′, i.e. c̸ = c′ − 1 (note that c ∈ [1, ρ − 1] ⊆ [0, k) automatically); the derivative is [ c ≤ c] z_(c,c)|_E_k = v_c; the sign/factorial factor is (−1)²⁻¹1! = −1; the undifferentiated product is W_([0)_(,ρ)₎_(\{)_c′₋₁_(,c)_}; contribution −v_c W_([0)_(,ρ)₎_(\{)_c′₋₁_(,c)_}.
- |B₀| ≥ 3: the derivative is a product of at least 2 cells of tail column c other than z_(c,ρ), at most one of which is nonzero at E_k; contribution 0. (Also, for c = ρ the block B₀ = {c, ρ} degenerates to {ρ}, already counted.)

Summing the contributions and multiplying by u_c′ proves (3).

### D.4 The closed form and nonvanishing of det L⁽^k⁾

**Theorem D6 (level-block closed form, general** β). For every 2 ≤ k ≤ β, with ρ = k − 1, in the ordering fixed above:

|||E_k

det L⁽^k⁾ = (−1)⁽^β⁻^k⁾^ρ W ^β⁻^k det Θ,

| [ ( |  |  |  |  | )]_ρ |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  |  | where Θ = u_c′ W_([0)_(,ρ)₎_(\{)_c′₋₁_} − [ c̸ = c′ − 1 ∧ c ≤ ρ − 1 ]v_c W_([0)_(,ρ)₎_(\{)_c′₋₁_(,c)_} |  |  |  |  | _c_′_(,c)₌₁ is the low-row/tail- |  |
|  |  | cell block of Lemma D5.3, and |  |  |  |  |  |  |
| ( | ρ ∏ | )( ^ρ⁻¹ ∏ | ) | W ^ρ | ( | ρ ∏ | )( ^ρ⁻¹ ∏ | ) |
| det Θ = (−1)^ρ⁻¹ | c′=1 | u_c′ _c₌₁ v_c | ∏_ρ | _c_′₌₁ _w_c′₋₁ ∏_ρ₋₁ c=1 wc | = (−1)^ρ⁻¹ w₀ W ^ρ⁻² | c′=1 | u_c′ _c₌₁ | v_c |

(the last expression for ρ ≥ 2; for ρ = 1, det Θ = u₁). In particular

|||E_k

det L⁽^k⁾ = 0 in Q[u, v]: at u ≡ v ≡ 1 its value is ± 2⁽^ρ⁻¹⁾⁽^β⁻^k⁺^ρ⁻²⁾ (ρ ≥ 2), ±1 (ρ = 1),

and therefore det L⁽^k⁾̸ ≡ 0 in Q[y, z] for every 2 ≤ k ≤ β.

Proof. By Lemma D5 the matrix L⁽^k⁾|_E_k, with rows grouped as (low: 1 ≤ c′ ≤ ρ; high: k ≤ c′ ≤ β − 1) and columns grouped as (head cells; tail cells), has the block form

```
          (         )
   |||                         [            ]
             H Θ
L⁽^k⁾ =               , H = _u_c′_W_([0)_(,ρ)₎_(\{)_c′₋₁_} 1≤c′≤ρ ,
    E_k    W I_β₋_k 0
                                             ρ<d≤β−1
```

the high-row blocks being WI (on head cells, by Lemma D5.1, with the identity pairing c′ = d) and 0 (on tail cells). Swapping the two column groups — (β − k)ρ column transpositions —

(Θ )

H

produces

0 WI

, block upper triangular with square diagonal blocks, so

|||E_k

det L⁽^k⁾ = (−1)⁽^β⁻^k⁾^ρ det Θ · W ^β⁻^k

(for k = β the high block is empty and the formula reads det L⁽^β⁾|_E_β = det Θ).

To evaluate det Θ, work in the field Q(u, v) (both sides of the final identity are polynomials, so computing in the fraction field is legitimate). Using W_([0)_(,ρ)₎_(\{)_c′₋₁_} = W/w_c′₋₁ and W_([0)_(,ρ)₎_(\{)_c′₋₁_(,c)_} = W/(w_c′₋₁w_c),

1,

Θ_c_′_(,c) = u_c′W

_w_c′₋₁ ψ_c(c′), ψ_c(c′) =

1 − v^c c = c′ − 1 or c = ρ,

= u_c₊₁

, c̸ = c′ − 1, c ≤ ρ − 1,

w_c w_c

where w_c − v_c = u_c₊₁ was used. Extracting the nonzero factor u_c′W/w_c′₋₁ from each row c′,

```
        ( ρ       )
         ∏ u_c′W
det Θ =  _c′₌₁ _w_c′₋₁ det Ψ, Ψ_c′_(,c) = ψ_c(c′) (1 ≤ c′, c ≤ ρ).
```

In Ψ, column ρ is the all-ones vector **1** (since c = ρ fails the condition c ≤ ρ − 1, so ψ_ρ ≡ 1), and for c ≤ ρ − 1 column c equals

```
        (         )
u_c₊₁
     1 + 1 − u^c⁺¹ e_c₊₁ = u^c⁺¹ 1 + v^c e_c₊₁,
 w_c          w_c          w_c    w_c
```

e_c₊₁ being the standard basis vector supported on row c′ = c+1 — the unique row with c = c′−1 (note c + 1 ∈ [2, ρ], a valid row index). Subtracting ^u^c⁺¹ _w_c × (column ρ) from column c, for each c = 1,..., ρ − 1, leaves the columns

v₁ e₂, v² e₃,..., v^ρ⁻¹ e_ρ, **1**.

w₁ w₂ w_ρ₋₁

By multilinearity the determinant has a single expansion term (columns 1,..., ρ − 1 contribute their basis vectors, covering rows 2,..., ρ; column ρ must contribute the row-1 component of **1**):

```
       ( ^ρ⁻¹ )                         ρ−1
        ∏ v_c                           ∏ v_c
det Ψ =
```

det[e₂, e₃,..., e_ρ, e₁] = (−1)^ρ⁻¹

_c₌₁ w_c

,

_c₌₁ w_c the sign being that of the ρ-cycle (1 2 · · · ρ). (For ρ = 1, Ψ = [1] and det Θ = u₁W/w₀ = u₁.) Combining, and using ∏^ρ_c_′₌₁ w_c′₋₁ = W and ∏^ρ⁻¹

```
                               _c₌₁ w_c = W/w₀,
             (∏ )(∏ )                                     ∏
                              W ^ρ
det Θ = (−1)^ρ⁻¹ u_c′ _c W · (W/w₀) = (−1)^ρ⁻¹w0 W ρ⁻² ∏ u_c′ v_c, v_c
               c′                                    c′    c
```

a polynomial (for ρ ≥ 2; the case ρ = 1 was computed directly). At u ≡ v ≡ 1: w₀ = 1, w_t = 2 (1 ≤ t ≤ ρ − 1), W = 2^ρ⁻¹, giving the stated nonzero values. Since the specialization E_k of det L⁽^k⁾ ∈ Q[y, z] is a nonzero element of Q[u, v], the polynomial det L⁽^k⁾ is itself nonzero.

### D.5 Proof of Theorem D

We have det L⁽¹⁾ = det I_β₋₁ = 1, and det L⁽^k⁾̸ ≡ 0 for 2 ≤ k ≤ β by Theorem D6; hence D_β̸ ≡ 0 by Lemma D3.4.

Remark (explicit small cases). One has D₂ = y₁,₀ and

```
                  [                                                       ]
D₃ = ± y² ₁,₀_y₂,₁_z₁,₁ (y₁,₀ − y₂,₀)² − (y₁,₀ − y₂,₀)(z₁,₁ + z₁,₂ + z₂,₂) + z₁,₁z₂,₂ ,
```

with homogeneity degrees d₃ = 6, d₄ = 18, d₅ = 40, d₆ = 75. The decomposition of Lemma D1, the vanishing pattern of Lemma D3 together with det J₀ = ∏_k det L⁽^k⁾̸ = 0, the closed form of Theorem D6 and the nonvanishing of D_β were additionally verified by exact computer algebra for small β (see Appendix B).

### References

[1] W. Baur and V. Strassen, The complexity of partial derivatives, Theoret. Comput. Sci. **22** (1983), 317–330.

[2] P. B¨urgisser, M. Clausen and M. A. Shokrollahi, Algebraic Complexity Theory, Grundlehren der mathematischen Wissenschaften **315**, Springer, 1997.

[3] W. Fulton, Intersection Theory, 2nd ed., Springer, 1998.

[4] P. Griffiths and J. Harris, Principles of Algebraic Geometry, Wiley, 1978.

[5] R. Hartshorne, Algebraic Geometry, Graduate Texts in Mathematics **52**, Springer, 1977.

[6] K. Kalorkoti, A lower bound for the formula size of rational functions, SIAM J. Comput. **14** (1985), 678–687.

[7] T. Mignon and N. Ressayre, A quadratic bound for the determinant and permanent problem, Int. Math. Res. Not. **2004** (2004), 4241–4253.

[8] E. I. Nechiporuk, On a Boolean function, Dokl. Akad. Nauk SSSR **169** (1966), 765–766; English translation: Soviet Math. Dokl. **7** (1966), 999–1000.

[9] R. Raz, Multi-linear formulas for permanent and determinant are of super-polynomial size, J. ACM **56** (2009), no. 2, Art. 8.

[10] H. J. Ryser, Combinatorial Mathematics, Carus Mathematical Monographs **14**, Mathematical Association of America, 1963.

[11] A. Shpilka and A. Yehudayoff, Arithmetic circuits: a survey of recent results and open questions, Found. Trends Theoret. Comput. Sci. **5** (2010), 207–388.

[12] V. Strassen, Die Berechnungskomplexit¨at von elementarsymmetrischen Funktionen und von Interpolationskoeffizienten, Numer. Math. **20** (1973), 238–251.

[13] A. K. Tsikh, Multidimensional Residues and Their Applications, Translations of Mathematical Monographs **103**, American Mathematical Society, 1992.

[14] L. G. Valiant, Completeness classes in algebra, in: Proc. 11th Annual ACM Symposium on Theory of Computing (STOC), 1979, 249–261.
