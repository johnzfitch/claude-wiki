---
title: "Infinitely Many Pairwise Non-Isomorphic ICC Groups with Property (T) and a Common Group von Neumann Algebra"
source_url: https://www-cdn.anthropic.com/files/4zrzovbb/website/aa58ac140721d83f9850ce35c507daf387ba6334.pdf
description: "PDF, 39 pages"
---

# Infinitely Many Pairwise Non-Isomorphic ICC Groups with Property (T) and a Common Group von Neumann Algebra

**INFINITELY MANY PAIRWISE NON-ISOMORPHIC ICC GROUPS WITH PROPERTY (T) AND A COMMON GROUP VON NEUMANN ALGEBRA**

Abstract. We construct a countably infinite family {Γ_i}_i_∈_N of pairwise non-isomorphic countable discrete ICC groups, each with Kazhdan’s property (T), such that the group von Neumann algebras L(Γ_i) are mutually isomorphic (trace-preservingly). The groups are twisted extensions

G_f = F_q[t]⁴^g ×_f_d Sp₂_g(F_q[t]), f ∈ F_q[t], q = 2^s, g ≥ 2,

of the symplectic group H = Sp₂_g(F_q[t]) by the H-module A = F_q[t]⁴^g, where **d** is a characteristic-two metaplectic 2-cocycle extracted from intertwiners of a Weyl system over the local field k_∞ = F_q((t⁻¹)). Three phenomena drive the proof: (1) after a conjugate doubling which cancels all scalar (Weil-index) ambiguities, the cocycle **d** becomes an exact coboundary with coefficients in the unitary group of L∞( ˆ

A), and a dual isogeny (“isogeny spreading”) transports

the one untwisting family to all multiples f**d** at once — whence L(G_f) ∼= L(G₀) for every f;

- (2) in characteristic two the Weil index of a metaplectic unipotent is not a scalar but a lattice vector, namely the half-Frobenius derivative du/dt, which makes the map f �→ f[**d**] injective on cohomology; (3) a Morita/Noether–Skolem rigidity analysis of abstract isomorphisms G_f → G_f′ shows that each isomorphism class meets the family {G_f}_f_∈_R in at most q(q −1)²s members. Hence infinitely many of the G_td are pairwise non-isomorphic while all of them have the same II₁ factor. In particular, group von Neumann algebras need not remember ICC Kazhdan groups, and they can fail to do so with infinite multiplicity.
    1. Introduction

For a countable discrete group G, the group von Neumann algebra L(G) ⊆ B(ℓ²G) is the bicommutant of the left regular representation (λ_h)_h_∈_G; it carries the faithful normal tracial state τ(x) = ⟨xδ_e, δ_e⟩, and it is a II₁ factor whenever G is infinite with infinite conjugacy classes (ICC) — Lemma 2.6 below. Connes’ rigidity conjecture predicts that for ICC groups with Kazhdan’s property (T), the algebra L(G) should completely remember G. The present paper refutes this prediction in a strong, quantified form:

**Main Theorem.** There exists a countably infinite family {Γ_i}_i_∈_N of pairwise non-isomorphic countable discrete ICC groups, each with Kazhdan’s property (T), such that L(Γ_i) ∼= L(Γ_j), trace-preservingly, for all i, j. Explicitly, for any prime power q = 2^s and any g ≥ 2 one may take a suitable infinite subfamily of the twisted extensions

```
     (
G_f = F_q[t]⁴^g) ×_f_d Sp₂_g(F_q[t]), f = t^d, d ∈ N,
```

where **d** is the characteristic-two metaplectic 2-cocycle constructed in §5; the common II₁ factor is L(G₀), the group von Neumann algebra of the split extension G₀ = F_q[t]⁴^g ⋊ Sp₂_g(F_q[t]).

**1.1 Strategy.** Fix once and for all a prime power q = 2^s and an integer g ≥ 2, and write

R := F_q[t], k_∞ := F_q((t⁻¹)), S := R²^g, H := Sp₂_g(R), A := S ⊕ S = R⁴^g, with H acting on S through the standard symplectic representation and on A diagonally. All groups of the family are extensions of the same pair (H, A): for a normalized 2-cocycle c ∈ Z²(H, A) we write A ×_c H for the set A × H with multiplication (a, γ)(b, γ′) = (a + γb + c(γ, γ′), γγ′). The family is {G_f = A ×_f_d H}_f_∈_R, where **d** = (d, d) and d ∈ Z²(H, S) is a metaplectic cocycle. The proof has three independent parts.

**(I) One algebra for all** f **(§§3–6).** The cocycle d arises as follows. The additive group V_∞ = k²^g

_∞ carries a Weyl system v �→ u_v on H = L²(k^g_∞) with multiplier β, whose restriction to the discrete cocompact lattice S ⊂ V_∞ is an honest unitary representation generating a maximal abelian subalgebra (“lattice masa”). Each γ ∈ H preserves the relations, and by the Stone–von Neumann–Mackey uniqueness theorem there are intertwining unitaries V ′_γ, which can be normalized so as to permute the lattice Weyl operators without phases: V ′_γu_nV ′∗

_γ = u_(γn)

(n ∈ S). The composition law then reads

V ′_γV ′_γ′ = µ(γ, γ′) u_d₍_(γ,γ)′₎ V ′_(γγ)′, µ(γ, γ′) ∈ T, d(γ, γ′) ∈ S,

and d is a normalized 2-cocycle whose class κ = [d] ∈ H²(H, S) is independent of all choices. The scalar µ — the Weil-index part — is uncontrollable, but the conjugate doubling V_γ := V ′_γ ⊗ V ′_γ on H ⊗H cancels it identically, leaving the exact relation V_γV_γ′ = U_d₍_(γ,γ)′₎V_(γγ)′, where a �→ U_a is a representation of A generating a masa isomorphic to L∞(X), X = ˆA. Comparing V_γ with the Koopman unitaries of the dual action H ↷ X produces unitaries w_γ ∈U(L∞(X)) with the exact identity

```
w_γ · ^γw_γ′ = e_d₍_(γ,γ)′₎ w_(γγ)′,
      )
```

i.e. the image of [**d**] in H²(H, U(L∞(X)) vanishes — with no measurable selection anywhere: all identities hold on the nose in the unitary group of L∞(X). Finally, multiplication by f on A dualizes to a measure-preserving surjection ˆf: X → X commuting with the H-action, and composing, w⁽^f⁾ := w_γ ◦ ˆf untwists f**d** — one untwister spreads to the whole ladder {f**d**}_f_∈_R at once. Feeding w⁽^f⁾ into the canonical copy of L∞(X) inside M = L(G₀) yields unitaries π_f(a, γ) ∈ M satisfying the G_f-relations, with full generation and the right trace; a standard recognition principle then gives trace-preserving isomorphisms L(G_f) ∼= M for every f ∈ R.

γ

**(II) Infinitely many groups (§§9–10).** Distinguishing the G_f needs the opposite estimate: the classes fκ must not die. Here characteristic two produces a small miracle. Restrict κ to the Siegel unipotent one-parameter subgroup N_α = {ν_u}_u_∈_R ∼= (R, +). An explicit normalized gauge over N_α by multiplication operators exists, and its cocycle is computed by second-degree characters h_u of k_∞: the resulting symmetric R-valued cocycle ρ(u, u′) has diagonal

```
        √
ρ(u, u) = du/dt ∈ R
```

— the half-Frobenius derivative: in characteristic two the square of a metaplectic unipotent is not a scalar (a Weil index) but a lattice translation, and it is unbounded as u ranges over R. On the other hand, over a module of exponent two the diagonal of any equivariant coboundary is forced to be of the Frobenius-square form u �→ r₀u². Since f du/dt = r₀u² for all u forces r₀ = 0 (take u = 1) and then f = 0 (take u = t), we get Ann_R(κ) = 0: the ladder f �→ fκ is injective. To convert this into non-isomorphism of the groups we analyse an arbitrary abstract isomorphism Ψ: G_f → G_f′. A transvection argument in characteristic two shows that A is the largest abelian normal subgroup of each G_f (every abelian normal subgroup of Sp₂_g(R) is trivial — note that −I = I here, so this is sharper than in characteristic zero), whence Ψ(A) = A and Ψ induces a compatible pair (α, β) and an Eilenberg–MacLane class equation α_∗[f**d**] = β∗[f′**d**]. A Morita/Noether–Skolem analysis of α — the F₂-span of the diagonal H-action on A is all of M₂_g(R) acting diagonally — factors α = G ◦ θ_• ◦ Λ with θ in the finite group Aut(R), G = diag(g, g) with g normalizing H (hence g ∈ F× _q H: the H-invariant bilinear forms are R ω and q − 1 is odd), and Λ ∈ GL₂(R) mixing the two legs. Pushing the class equation through this factorization, using that inner transports act trivially on H² and a unit lemma coming from the inverse isomorphism, leaves the master equation

f′ κ = ξ θ(f) κ_θ, ξ ∈ F× _q, θ ∈ Aut(R),

with κ_θ depending only on θ. As f ′ �→ f′κ is injective, at most (q − 1) · | Aut(R)| = q(q − 1)²s polynomials f ′ can have G_f′ ∼= G_f. The infinite set {G_td}_d_∈_N therefore meets infinitely many isomorphism classes.

**(III) ICC and property (T) (§§7–8).** Each G_f is ICC by direct orbit computations with symmetric shears. For property (T), G₀ = A ⋊ H is a lattice in G = k⁴^g _∞ ⋊ Sp₂_g(k_∞) — discreteness and a fundamental-domain computation with the compact exact domain m⁴^g, together with the Harder–Behr theorem that H is a lattice in Sp₂_g(k_∞). The ambient group G has (T): relative property (T) for (G, k⁴^g

_∞) is assembled from 2g embedded copies of SL₂(k_∞) ⋉ k²_∞ by a uniformity-plus-circumcenter argument, and Sp₂_g(k_∞) has (T) for g ≥ 2. Hence G₀ has (T); by Connes–Jones, the II₁ factor M = L(G₀) has property (T), and since each G_f is ICC with L(G_f) ∼= M, the converse direction of Connes–Jones gives property (T) for every G_f.

**Why characteristic** 2. Four mechanisms make the construction work precisely in characteristic 2. (i) The symplectic form ω is symmetric and all characters of the exponent-2 lattice are {±1}-valued, so the conjugate doubling V �→ V ⊗ V cancels the metaplectic scalar exactly, with no sign hazards. (ii) The Weil index of a metaplectic unipotent degenerates from a root of unity into a lattice vector — the half-Frobenius identity ρ(u, u) = du/dt of §9 — which is unbounded over R and makes the ladder f �→ fκ injective. (iii) Over exponent-2 modules, the diagonal of a symmetric coboundary equation collapses to a Frobenius square r₀u², transverse to f du/dt. (iv) |F× _q | = q − 1 is odd, so the scalar arising in the normalizer computation of §10 is automatically a square, and no similitude-type outer automorphisms appear.

**Split versus twisted.** G₀ is the split extension; each G_f with f̸ = 0 is a non-split twist of the same pair (H, A), and G_f̸ ∼= G₀ (Theorem 10.15). The twist is visible to group cohomology with coefficients in A but becomes invisible after pushing the coefficients into the unitary group of L∞( ˆA): that is the precise sense in which these groups are identical to the von Neumann algebra and different to group theory.

Throughout, q = 2^s and g ≥ 2 are fixed.

**1.2 Results from the literature.** We use the following named results with precise statements and without reproof.

- **[SvN]** (Stone–von Neumann–Mackey; Mackey, A theorem of Stone and von Neumann, Duke Math. J. 16 (1949); see also Kleppner, Math. Ann. 158 (1965), and Baggett–Kleppner, J. Funct. Anal. 14 (1973)). Let Y be a second countable locally compact abelian group and β a continuous multiplier on Y whose symmetrizer y �→ β(y, ·)β(·, y)⁻¹ is a topological isomorphism Y → ˆY. Then any two irreducible strongly continuous β- representations of Y are unitarily equivalent. (We apply this only to Y = k²^g _∞ with the explicit multiplier β(v, w) = ψ(⟨v₂, w₁⟩), which is the Mackey–Heisenberg multiplier of G × ˆG for the self-dual group G = k^g_∞.)
- **[HB]** (Reduction theory over function fields: Harder, Invent. Math. 7 (1969); Behr, Invent. Math. 7 (1969); see also Margulis, Discrete Subgroups of Semisimple Lie Groups, I.3.2). Let k = F_q(t), let G be a semisimple k-group, and let ∞ be the place with completion k_∞ = F_q((t⁻¹)) and ring of integers away from ∞ equal to F_q[t]. Then G(F_q[t]) is a lattice in G(k_∞): a discrete subgroup such that the quotient carries a G(k_∞)-invariant Borel probability measure. In particular this holds for G = Sp₂_g.
- **[BHV-HR]** (Bekka–de la Harpe–Valette, Kazhdan’s Property (T), Thm. 1.6.1). For every local field K and g ≥ 2, Sp₂_g(K) has property (T). (The treatment there is uniform in the local field — it proceeds through relative property (T) for pairs of the form (SL₂(K) ⋉ K², K²) and root-subgroup generation — and imposes no restriction on the characteristic.)
- **[BHV-SL2]** (BHV, §1.4). For every local field K, the pair (SL₂(K) ⋉ K², K²) has relative property (T).
- **[BHV-Lat]** (BHV, Thm. 1.7.1). A lattice in a locally compact second countable group with property (T) has property (T). (Lattice: a discrete subgroup such that the quotient carries a finite invariant regular Borel measure; the invariant measure our Lemma 8.6 produces is Radon, hence regular.)
- **[CJ]** (Connes–Jones, Bull. London Math. Soc. 17 (1985)). For a countable ICC group G, the II₁ factor L(G) has property (T) in the sense of Connes–Jones if and only if G has property (T). Property (T) for a II₁ factor is defined intrinsically (in terms of correspondences, i.e. Hilbert bimodules, of the factor); in particular it is an invariant of the factor up to ∗-isomorphism.

We freely use standard facts from measure theory, abstract harmonic analysis, and von Neumann algebra theory — existence and uniqueness of Haar measure, Riesz–Markov, Stone–Weierstrass, density of C(K) in L², the bicommutant theorem, Kaplansky density, σ-weak continuity of normal ∗-homomorphisms on bounded sets, divisibility of T (extension of characters from subgroups) and the fact that T has no small subgroups, regularity of finite Borel measures on locally compact second countable spaces, compact-metrizability of duals of countable discrete abelian groups, Urysohn’s lemma, and the structure theorem for finitely generated modules over a PID — and cite these as **[SF]** at the point of use. Noether–Skolem for matrix rings over a PID, needed in §10, is proved in Appendix A.

2. Preliminaries

**2.1 Group cohomology and twisted extensions.** Let Q be a group acting on an abelian group B (written (γ, b) �→ γb, by automorphisms). A map c: Q × Q → B is a 2-cocycle if

γ₁c(γ₂, γ₃) + c(γ₁, γ₂γ₃) = c(γ₁γ₂, γ₃) + c(γ₁, γ₂) (γ_i ∈ Q),

and a 2-coboundary if c = ∂n for some n: Q → B, where (∂n)(γ, γ′) := γn(γ′)−n(γγ′)+n(γ). Coboundaries are cocycles (direct substitution), and H²(Q, B) := Z²(Q, B)/B²(Q, B). A cocycle is normalized if c(e, γ) = c(γ, e) = 0 for all γ. Setting γ₁ = γ₂ = e in the cocycle identity gives c(e, γ₃) = c(e, e), and γ₂ = γ₃ = e gives c(γ₁, e) = γ₁c(e, e); hence subtracting ∂n for the constant map n ≡ c(e, e) normalizes any cocycle without changing its class.

If a commutative ring R acts on B by endomorphisms commuting with the Q-action, then (f · c)(γ, γ′) := f c(γ, γ′) makes Z², B², H² into R-modules (note f · ∂n = ∂(f ◦ n)). For a subgroup N ≤ Q, restriction of cochains induces an R-linear map res^Q

_N: H²(Q, B) → H²(N, B).

If B = B₁ ⊕ B₂ as Q- and R-modules, then cochains split componentwise and H²(Q, B) = H²(Q, B₁) ⊕ H²(Q, B₂), compatibly with the R-structure and with restriction.

Given a normalized c ∈ Z²(Q, B), the set B × Q with the multiplication

(a, γ)(b, γ′) := (a + γb + c(γ, γ′), γγ′)

is a group, denoted B ×_c Q: associativity is exactly the cocycle identity; (0, e) is the unit by normalization; and (a, γ)⁻¹ = γ⁻¹a+γ⁻¹c(γ, γ⁻¹), γ⁻¹) whenever B has exponent 2 (the case relevant to this paper; in general one inserts minus signs), as one checks by multiplying out. The subset B × {e} is a subgroup isomorphic to B (by normalization, (a, e)(b, e) = (a + b, e)); the projection p(a, γ) := γ is a surjective homomorphism B ×_c Q → Q with kernel B × {e}, which is therefore normal; and conjugation on the kernel is the given action:

(b, γ)(a, e)(b, γ)⁻¹ = (γa, e). (2.1)

Indeed (b, γ)(a, e) = (b + γa, γ) = (γa, e)(b, γ), using normalization of c twice. We identify B with B × {e} ⊴ B ×_c Q throughout. For c = 0 this is the semidirect product B ⋊ Q.

**2.2 Property (T) for locally compact groups.** All topological groups in this paper are locally compact, Hausdorff, second countable (lcsc), hence σ-compact and metrizable. A strongly continuous unitary representation (π, H) of an lcsc group G has almost invariant vectors (a.i.v.) if for every compact Q ⊂ G and every ε > 0 there is a unit vector ξ with sup_g_∈_Q ∥π(g)ξ−ξ∥≤ ε; such a vector is called (Q, ε)-invariant. For a closed subgroup N ≤ G, the pair (G, N) has relative property (T) if every strongly continuous unitary representation of G with a.i.v. has a nonzero N-invariant vector; G has property (T) if (G, G) does. For countable discrete groups (“compact”=“finite”) this is the usual definition. Relative property (T) is an invariant of the pair: if ϕ: G → G′ is a topological group isomorphism with ϕ(N) = N ′, then (G, N) has relative (T) iff (G′, N′) does (compose representations with ϕ).

**Lemma 2.1 (circumcenter).** Let B̸ = ∅ be a bounded subset of a Hilbert space H. There is a unique c₀ ∈H minimizing r(c) := sup_b_∈_B ∥c − b∥, and every unitary u of H with uB = B satisfies uc₀ = c₀.

Proof. Let r := inf_c r(c) and pick c_n with r(c_n) → r. For any b ∈ B, the parallelogram law gives

```
                                    ∥∥_c_n₊_c_m ∥∥₂.
∥c_n − c_m∥² = 2∥c_n − b∥² + 2∥c_m − b∥² − 4 ₂ − b
```

Bound the first two terms by 2r(c_n)² + 2r(c_m)²; taking the supremum over b ∈ B in the subtracted term yields −4 sup_b ∥^cⁿ⁺₂^c^m − b∥² = −4 r ₂

( ^c_n⁺^c_m )² ≤−4r². Hence ∥c_n − c_m∥² ≤ 2r(c_n)² + 2r(c_m)² − 4r² → 0: the sequence is Cauchy, with limit c₀, and r(c₀) = r since r(·) is 1-Lipschitz. If c′₀ is another minimizer, the same inequality applied to the pair c₀, c′₀ gives ∥c₀ − c′₀∥² ≤ 4r² − 4r² = 0. Finally, if uB = B then r(uc₀) = sup_b_∈_B ∥uc₀ − b∥ = sup_b_∈_B ∥c₀ − u⁻¹b∥ = r(c₀) = r, so uc₀ = c₀ by uniqueness.

□

**2.3 Topological facts.** We record, with proofs or precise references, the point-set facts we use.

**Lemma 2.2.** Let G be an lcsc group. (i) There are compact sets Q₁ ⊆ Q₂ ⊆· · · with Q_n ⊆ int Q_n₊₁ and ⋃_n Q_n = G; consequently every compact subset of G is contained in some Q_n. (ii) If N ⊴ G is closed, the quotient G/N is an lcsc group, the quotient map p: G → G/N is continuous and open, and every compact subset of G/N is the image under p of a compact subset of G. (iii) A discrete subgroup Γ ≤ G is closed, and G/Γ is a locally compact Hausdorff second countable space on which G acts continuously with open orbit maps.

Proof. (i) By σ-compactness write G = ⋃_n K_n with K_n compact. Set Q₁ := K₁ and inductively let Q_n₊₁ be a compact set containing the compact Q_n ∪ K_n₊₁ in its interior (cover Q_n ∪ K_n₊₁ by finitely many compact neighborhoods and take their union). If K is compact, the open sets int Q_n cover K, and they increase, so K ⊆ Q_n for some n. (ii) Openness of p: for U ⊆ G open, p⁻¹(p(U)) = UN is open. G/N is Hausdorff (N closed), locally compact and second countable (continuous open images preserve both), and a topological group. Compact lifting: let ˙K ⊂ G/N be compact, and let W be a compact neighborhood of e in G. The open sets p(gW ◦), g ∈ G, cover G/N; choose g₁,..., g_k with ˙K ⊆ ⋃_i p(g_iW ◦). Then K := _i g_iW ∩ p⁻¹( ˙K) is compact (p⁻¹( ˙K) is closed) with p(K) = ˙K. (iii) Let Γ be discrete: there is an open U ∋ e with U ∩ Γ = {e}; choose an open symmetric V ∋ e with V ⁻¹V ⊆ U. For any x ∈ G, the set xV meets Γ in at most one point: if γ, γ′ ∈ Γ ∩ xV then γ⁻¹γ′ ∈ (xV )⁻¹(xV) = V ⁻¹V ⊆ U, so γ = γ′. Now let x ∈ Γ; since xV is a neighborhood of x, there is a (then unique) γ ∈ Γ∩xV. If x̸ = γ, then xV ∖{γ} is a neighborhood of x disjoint from Γ, contradicting x ∈ Γ. So x = γ ∈ Γ: Γ is closed. The quotient G/Γ is then a locally compact Hausdorff second countable space, the projection is open (as in (ii)), and compact subsets of G/Γ lift to compact subsets of G (same proof as in (ii)).

□

**2.4 Dual pairs, masas, and normal maps.** For a countable discrete abelian group Y, the dual ˆY = Hom(Y, T) is a compact metrizable abelian group; let µ be its Haar probability measure and e_y ∈ C(ˆY ), e_y(x) := x(y), so that e_ye_y′ = e_y₊_y′, e_y = e₋_y, e₀ = 1.

**Lemma 2.3 (dual pair).** (i) {e_y}_y_∈_Y is an orthonormal basis of L²(ˆY, µ). (ii) The commutant of {M_e_y: y ∈ Y } in B(L²(ˆY )) is {M_F: F ∈ L∞(ˆY )}; in particular L∞(ˆY) (acting by multiplication) is a masa, and {M_e_y}′′ = L∞(ˆY ). (iii) Let y �→ S_y be a unitary representation of Y on a Hilbert space K with a unit vector Ω such that ⟨S_yΩ, Ω⟩ = δ_(y,)₀ and span{S_yΩ} = K. Then there is a unique unitary W: L²(ˆY) →K with We_y = S_yΩ for all y; it satisfies WM_e_yW ∗ = S_y; hence S := {S_y}′′ is a masa in B(K) and ˆJ := Ad W: L∞(ˆY) →S is a unital normal ∗-isomorphism with ˆJ(e_y) = S_y and ⟨ ˆJ(F)Ω, Ω⟩ = F dµ for all F ∈ L∞(ˆY ).

Proof. (i) Orthonormality: ⟨e_y, e_y′⟩ = e_y₋_y′ dµ, so it suffices to show e_y dµ = 0 for y̸ = 0. There is x₀ ∈ ˆY with x₀(y)̸ = 1: the cyclic group ⟨y⟩ admits a character not trivial at y (if y has infinite order, send y to any z̸ = 1; if order m > 1, send y to a primitive m-th root of unity), and characters extend from subgroups to all of Y since T is divisible. Translation invariance gives e_y(x) dµ(x) = e_y(x₀x) dµ(x) = x₀(y) e_y dµ, so e_y dµ = 0. Completeness: span{e_y} is a unital ∗-subalgebra of C(ˆY) separating points (distinct characters of Y differ at some y), hence norm-dense by Stone–Weierstrass [SF]; and C(ˆY) is dense in L² [SF].

- (ii) Let T commute with every M_e_y and put F₀ := T1 ∈ L². For every f ∈T := span{e_y} we get Tf = TM_f1 = M_fT1 = fF₀, hence

```
∫                           ∫
  |f|² |F₀|² dµ = ∥Tf∥²₂ ≤∥T∥² |f|² dµ (f ∈T ).
```

Fix ε > 0 and let E := {|F₀| ≥∥T∥ + ε}. Choose f_n ∈T with f_n → **1_E** in L²(µ) (density, by (i)) and, passing to a subsequence, µ-a.e. By Fatou’s lemma,

(∥T∥+ε)²µ(E) ≤ **1_E** |F₀|² dµ ≤ lim inf |f_n|²|F₀|² dµ ≤∥T∥² lim inf |f_n|² dµ = ∥T∥²µ(E),

n n

forcing µ(E) = 0. Hence F₀ ∈ L∞ with ∥F₀∥_∞ ≤∥T∥, and T = M_F₀ on the L²-dense subspace T, so T = M_F₀. Conversely every M_F (F ∈ L∞) commutes with the M_e_y. This proves the commutant statement. Consequently {M_e_y}′′ = {M_e_y}′)′ = {M_F: F ∈ L∞}′ = {M_F: F ∈ L∞}, where the last equality holds because {M_F } is abelian (so {M_F } ⊆{M_F }′) while any T ∈{M_F }′ commutes in particular with the M_e_y and hence lies in {M_F } by the commutant statement. Thus L∞(ˆY) equals its own commutant: it is maximal abelian, and {M_e_y}′′ = L∞(ˆY ).

- (iii) W is well defined and isometric on span{e_y} since ⟨S_yΩ, S_y′Ω⟩ = ⟨S_y₋_y′Ω, Ω⟩ = δ_(y,y)′ = ⟨e_y, e_y′⟩, and extends to a unitary onto K by (i) and the cyclicity hypothesis; uniqueness is clear. For y, y′: WM_e_yW ∗ S_y′Ω= WM_e_ye_y′ = We_y₊_y′ = S_y₊_y′Ω= S_yS_y′Ω; the vectors S_y′Ω are total, so WM_e_yW ∗ = S_y. Hence Ad W (a normal ∗-isomorphism B(L²) → B(K)) carries {M_e_y}′′ = L∞(ˆY) onto {S_y}′′ = S, which is therefore a masa; and ⟨ ˆJ(F)Ω, Ω⟩ = ⟨WM_F W ∗ W1, W1⟩ = ⟨F · 1, 1⟩_L2₍_µ₎ = F dµ.

□

**Lemma 2.4 (uniqueness of normal extensions).** Let N be a von Neumann algebra and ϕ₁, ϕ₂: L∞(ˆY) → N unital normal ∗-homomorphisms with ϕ₁(e_y) = ϕ₂(e_y) for all y ∈ Y. Then ϕ₁ = ϕ₂.

Proof. They agree on span{e_y}, hence on its norm closure C(ˆY) (∗-homomorphisms are norm-continuous). C(ˆY) is a σ-weakly dense C∗-subalgebra of L∞(ˆY) (its weak closure is a von Neumann algebra containing all M_e_y, hence equal to L∞ by Lemma 2.3(ii)), so by Kaplansky’s density theorem [SF] the unit ball of C(ˆY) is σ-strongly dense in that of L∞(ˆY ); normal ∗-homomorphisms are σ-weakly continuous on bounded sets [SF].

□

**Lemma 2.5 (normality criterion).** Let ϕ: M → N be a unital ∗-homomorphism between abelian von Neumann algebras, and let ρ be a faithful normal state on N such that ρ ◦ ϕ is normal on M. Then ϕ is normal.

Proof. Let (x_i) be a bounded increasing net of self-adjoint elements of M with supremum x. Then (ϕ(x_i)) is increasing with ϕ(x_i) ≤ ϕ(x) (ϕ preserves order), so it has a supremum y ≤ ϕ(x) in N, and ϕ(x_i) → y σ-strongly. Then ρ(y) = lim_i ρ(ϕ(x_i)) = lim_i(ρ ◦ ϕ)(x_i) = (ρ ◦ ϕ)(x) = ρ(ϕ(x)) by normality of ρ and of ρ ◦ ϕ. Since ϕ(x) − y ≥ 0 and ρ(ϕ(x) − y) = 0 with ρ faithful, y = ϕ(x). A ∗-homomorphism preserving suprema of bounded increasing nets is normal. □ **2.5 Group von Neumann algebras.** For a countable discrete group G, let λ, ρ denote the left and right regular representations on ℓ²G (λ_gδ_h = δ_(gh), ρ_gδ_h = δ_(hg)−1); they commute. Set L(G) := {λ_g: g ∈ G}′′ and τ(x) := ⟨xδ_e, δ_e⟩.

**Definition (II₁ factor).** In this paper, a II₁ factor is an infinite-dimensional von Neumann algebra with trivial center which possesses a faithful normal tracial state. (This is equivalent to the standard classification-theoretic definition; only the stated properties are ever used, and [CJ] concerns exactly such algebras.)

**Lemma 2.6.** (i) τ is a faithful normal tracial state on L(G), and δ_e is cyclic and separating for L(G). (ii) If G is infinite and ICC, then L(G) is a II₁ factor.

Proof. (i) Normality and τ(1) = 1 are clear; δ_e is cyclic since λ_gδ_e = δ_g. For x ∈ L(G) put ˆx := xδ_e ∈ ℓ²G. Since x commutes with all ρ_g, we get xδ_g = xρ_g−1δ_e = ρ_g−1 ˆx, i.e.

(xδ_g)(h) = ˆx(hg⁻¹) (g, h ∈ G). (2.2)

If τ(x∗x) = ∥ˆx∥² = 0 then xδ_g = 0 for all g by (2.2), so x = 0: τ is faithful and δ_e separating. Traciality: for x, y ∈ L(G), using (2.2) and ˆ

```
                      x∗(h) = ⟨δ_e, xδ_h⟩ = (xδ_h)(e) = ˆx(h⁻¹),
                    ∑              ∑
τ(xy) = ⟨yδ_e, x∗δ_e⟩ = ˆy(h) ˆ x∗(h) = ˆy(h) ˆx(h⁻¹),
                     h              h
```

which is symmetric under x ↔ y (substitute h �→ h⁻¹; the sum converges absolutely by Cauchy–Schwarz). Hence τ(xy) = τ(yx). (ii) Let z ∈ L(G) be central and c := ˆz. By (2.2), (zλ_gδ_e)(k) = (zδ_g)(k) = c(kg⁻¹), while (λ_gzδ_e)(k) = ˆz(g⁻¹k) = c(g⁻¹k); centrality gives c(kg⁻¹) = c(g⁻¹k) for all g, k ∈ G. Substituting k = gh yields c(ghg⁻¹) = c(h) for all g, h: c is constant on conjugacy classes. As c ∈ ℓ², it vanishes on all infinite classes; since G is ICC, c = c(e)δ_e, so zδ_e = c(e)δ_e, and z = c(e)1 because δ_e is separating. Thus L(G) is a factor with a faithful normal trace; it is infinite-dimensional: the vectors δ_g = λ_gδ_e, g ∈ G, are orthonormal, and a finite-dimensional algebra has finite-dimensional cyclic modules, whereas L(G)δ_e ⊇ span{δ_g} is infinite-dimensional. By the definition above, L(G) is a II₁ factor. □

**Lemma 2.7 (recognition principle).** Let G₀ be a countable discrete group, M := L(G₀) on ℓ²(G₀) with trace τ and trace vector δ_e. Let Λ be a countable group and π: Λ →U(M) a homomorphism with τ(π(h)) = δ_(h,e) for all h ∈ Λ and π(Λ)′′ = M. Then there is a trace-preserving ∗-isomorphism L(Λ) → M with λ_h �→ π(h) for all h ∈ Λ.

Proof. Define W: ℓ²(Λ) → ℓ²(G₀) on the canonical basis by Wδ_h := π(h)δ_e; it is isometric because ⟨π(h)δ_e, π(k)δ_e⟩ = τ(π(k)∗π(h)) = τ(π(k⁻¹h)) = δ_(h,k). Let A₀ := span π(Λ), a unital ∗-subalgebra of M (π(h)∗ = π(h⁻¹)) with A′′₀ = M. The closure of ran W is A₀δ_e, an A₀- invariant and A∗₀-invariant subspace, so the projection p onto it lies in A′₀. For m ∈ M = A′′₀: mδ_e = mpδ_e = pmδ_e ∈A₀δ_e. Since Mδ_e ⊇{δ_g: g ∈ G₀} is total, p = 1 and W is unitary. On basis vectors, Wλ_hW ∗ π(k)δ_e = Wδ_(hk) = π(h)π(k)δ_e, so Wλ_hW ∗ = π(h) by totality. Hence Ad W maps L(Λ) = {λ_h}′′ onto π(Λ)′′ = M, and it preserves the traces because Wδ_e = δ_e: τ(WxW ∗) = ⟨xW ∗δ_e, W ∗δ_e⟩ = ⟨xδ_e, δ_e⟩ for x ∈ L(Λ).

□

3. The field k_∞, the character ψ, and duality

Let R := F_q[t] and let k_∞ := F_q((t⁻¹)) be the field of formal Laurent series in t⁻¹: every x ∈ k_∞ ∖ {0} has a unique expansion x = ∑_i_≤_N x_it^i with x_i ∈ F_q, x_N̸ = 0. Let O := F_q[[t⁻¹]] (those x with x_i = 0 for i > 0) and m := t⁻¹O. With the valuation topology, k_∞ is a nondiscrete locally compact second countable totally disconnected field of characteristic 2 (a local field): the sets

B_N := t^NO = {x: x_i = 0 for i > N} (N ∈ Z)

are compact open additive subgroups which form a neighborhood basis of 0 as N →−∞ and exhaust k_∞ as N → +∞. Each coefficient functional x �→ x_i ∈ F_q is locally constant (constant on cosets of B_i₋₁), hence continuous. Haar measure on (k_∞, +) is normalized by Haar(m) = 1, and on all finite powers k^m

_∞ we use the corresponding product measure, so that Haar(m^m) = 1. **Splitting.** As topological groups, k_∞ = R ⊕ m:

every x is uniquely the sum of its polynomial part ∑_i_≥₀ x_it^i ∈ R and its tail ∑_i_(≤−)₁ x_it^i ∈ m. Here R is discrete (R ∩ m = {0} with m open, so 0 is isolated in R) and therefore closed in k_∞ (Lemma 2.2(iii) applied to the subgroup R), while m is compact open. In particular m is a compact exact fundamental domain for R: each coset x + R meets m in exactly one point.

**The character.** Define the nontrivial character ψ₀: F_q →{±1}, ψ₀(a) := (−1)^(Tr()^a⁾, Tr := Tr_F_q_/_F₂. Since the trace commutes with the Frobenius a �→ a² and takes values in F₂ (where squaring is the identity), Tr(a²) = Tr(a), i.e.

ψ₀(a²) = ψ₀(a) (a ∈ F_q). (3.1)

Moreover the F₂-bilinear form (a, b) �→ Tr(ab) on F_q is nondegenerate: if b̸ = 0 then a �→ Tr(ab) is a nonzero functional (as a runs over F_q, ab runs over F_q, and Tr̸ ≡ 0 because the polynomial ∑_s₋₁

_j₌₀ _X₂^j has at most 2^s⁻¹ < q roots). Define res(x) := x₋₁ and

ψ := ψ₀ ◦ res: k_∞ →{±1}, a continuous additive character (res is additive, continuous), trivial on R and on B₋₂ = t⁻²O. As k_∞ has exponent 2, every character of every subquotient of every k^m _∞ is {±1}-valued; in particular ψ⁻¹ = ψ = ψ, and we never need to track inversion of values of ψ.

**Lemma 3.1 (self-duality).** (i) R⊥ := {x ∈ k_∞: ψ(xy) = 1 ∀y ∈ R} = R. (ii) y �→ ψ(y ·) is injective as a map from k_∞ to characters of k_∞; moreover for y ∈ R∖{0} the character ψ(y ·)|_m is nontrivial, and for y ∈ m ∖ {0} the character ψ(y ·)|_R is nontrivial. (iii) Every continuous character of k_∞ is ψ(y ·) for a unique y ∈ k_∞; every continuous character of m is ψ(n ·)|_m for a unique n ∈ R; every character of the discrete group R is ψ(m ·)|_R for a unique m ∈ m.

Proof. (i) Suppose ψ(xy) = 1 for all y ∈ R. For j ≥ 0 and a ∈ F_q, taking y = at^j: 1 = ψ(at^jx) = ψ₀(a x₋_j₋₁), so by nondegeneracy of the trace form x₋_j₋₁ = 0 for all j ≥ 0, i.e. x ∈ R. Conversely if x ∈ R then xR ⊆ R ⊆ ker ψ.

- (ii) Let y̸ = 0, y = ∑_i_≤_N y_it^i with y_N̸ = 0. Take z := at⁻^N⁻¹ with a ∈ F_q chosen so that Tr(ay_N)̸ = 0; then res(yz) = ay_N and ψ(yz) = ψ₀(ay_N)̸ = 1. If y ∈ R ∖ {0} then N ≥ 0, so z ∈ m; if y ∈ m ∖ {0} then N ≤−1, so z ∈ R. Injectivity on k_∞: if ψ(y ·) = ψ(y′ ·) then ψ((y − y′) ·) ≡ 1, forcing y = y′ by the above.
- (iii) Characters of m. Let χ be a continuous character of the compact group m. Since T has no small subgroups and the subgroups B₋_k₋₁ (k ≥ 1) form a neighborhood basis of 0 in m, χ(B₋_k₋₁) is a subgroup of T contained in a small neighborhood of 1 for large k, hence trivial: χ factors through the finite group m/B₋_k₋₁, an F_q-space with basis the classes of t⁻¹,..., t⁻^k, of order q^k. Let F_k := ⨁^k⁻¹ _i₌₀ F_qt^i ⊂ R and consider the pairing

```
                                            ( k−1 ∑     )
F_k × m/B₋_k₋₁ →{±1}, (n, ¯m) �→ ψ(nm) = ψ₀ n_im₋₁₋_i
                                              i=0
```

(well defined: nB₋_k₋₁ ⊆ B₋₂ for n ∈ F_k). By (ii) it is nondegenerate in each variable (for ¯m̸ = 0, some m₋₁₋_i̸ = 0 with 0 ≤ i ≤ k − 1, and n = at^i detects it; symmetrically for n̸ = 0 use a suitable ¯m). Hence n �→ ψ(n ·) is an injective map F_k → � m/B₋_k₋₁ between finite groups of equal order: for a finite group W of exponent 2 — an F₂-vector space of some finite dimension δ — every character is {±1}-valued, so ˆ

W = Hom_F₂(W, F₂) is the F₂-linear dual space, of cardinality 2^δ = |W|; here |F_k| = |m/B₋_k₋₁| = q^k, and both are F₂-vector spaces. An injective map between finite sets of equal cardinality is bijective; so χ = ψ(n ·)|_m for a (by (ii) unique in R) n ∈ F_k. Characters of R. R is discrete, so any homomorphism χ: R → T is a character, determined by its restrictions to the slices F_qt^i (i ≥ 0). By nondegeneracy of the trace form, for each i there is a unique m₋₁₋_i ∈ F_q with χ(at^i) = ψ₀(am₋₁₋_i) for all a ∈ F_q (the map b �→ ψ₀( · b) is a bijection from F_q onto ˆ F_q, both of order q). Set m := ∑_i_≥₀ m₋₁₋_it⁻¹⁻^i ∈ m; then ψ(mat^i) = ψ₀(am₋₁₋_i) = χ(at^i) for all i, a, so χ = ψ(m ·)|_R; uniqueness by (ii). Characters of k_∞. Given a continuous character χ of k_∞, choose m₀ ∈ m with χ|_R = ψ(m₀ ·)|_R and n₀ ∈ R with χ|_m = ψ(n₀ ·)|_m. Then ψ((m₀ + n₀) ·) agrees with χ on R (as ψ(n₀R) = 1 by (i)) and on m (as m₀m ⊆ B₋₂ ⊆ ker ψ), hence on R + m = k_∞; uniqueness by (ii).

□

**The symplectic space.** Let V_∞ := k²^g

_∞, elements written v = (v₁, v₂) with v_i ∈ k^g_∞, equipped with

```
                                        g
                                       ∑
ω(v, w) := ⟨v₁, w₂⟩ + ⟨v₂, w₁⟩, ⟨x, y⟩ := x_jy_j.
                                       j=1
```

In characteristic 2, ω is alternating (ω(v, v) = 2⟨v₁, v₂⟩ = 0) and symmetric (ω(v, w) = ω(w, v)); it is nondegenerate. Put

S := R²^g ⊂ V_∞, H := Sp₂_g(R) := {γ ∈ GL₂_g(R): ω(γv, γw) = ω(v, w) ∀v, w};

( ₀ _I )

H preserves S. In matrix terms, with J :=_I ₀ the Gram matrix of ω: γ ∈ Sp₂_g iff γ^TJγ = J; in particular γ⁻¹ = J⁻¹γ^TJ is again a matrix over the same ring, and Sp₂_g(R) = Sp₂_g(k_∞) ∩ GL₂_g(R).

**Lemma 3.2.** (i) S⊥ := {x ∈ V_∞: ψ(ω(x, n)) = 1 ∀n ∈ S} = S. (ii) Every continuous character of V_∞ equals ψ(ω(x, ·)) for a unique x ∈ V_∞. (iii) The map V_∞ → ˆS, x �→ ψ(ω(x, ·))|_S, is surjective with kernel S.

Proof. For x = (x₁, x₂) and n = (n₁, n₂), ψ(ω(x, n)) = ∏^g_j₌₁ ψ (x₁)_j(n₂)_j ψ (x₂)_j(n₁)_j. (ii) A continuous character of V_∞ = k²^g

_∞ restricts to a continuous character of each coordinate copy of k_∞ and is the product of these restrictions; by Lemma 3.1(iii) it is v �→ ψ ⟨y₁, v₁⟩ + ⟨y₂, v₂⟩ for unique y₁, y₂ ∈ k^g_∞, and this equals ψ(ω(x, ·)) for the unique x := (y₂, y₁). (iii) A character of S = R²^g is likewise a product of characters of the coordinate copies of R, hence by Lemma 3.1(iii) of the form n �→ ψ(⟨m′, n₁⟩ + ⟨m, n₂⟩) with m, m′ ∈ m^g, which is ψ(ω(x, ·))|_S for x = (m, m′): the map is surjective. Its kernel is S⊥ by definition, and coordinatewise application of Lemma 3.1(i) gives S⊥ = S, proving (i) and (iii).

□

**Lemma 3.3 (linear maps and Haar measure).** For a ∈ GL_n(k_∞) and Borel E ⊆ kⁿ_∞, Haar(aE) = | det a| Haar(E), where |d| := Haar(dO)/ Haar(O) for d ∈ k× _∞ is a multiplicative function with |t| = q and |u| = 1 for u ∈O×. In particular every l ∈ Sp₂_g(k_∞) has det l = 1 and preserves Haar measure on k²^g

_∞, and the diagonal action of l on k⁴^g _∞ ⊕ k²^g _∞ = k²^g _∞ also preserves Haar measure.

Proof. For fixed a ∈ GL_n(k_∞), E �→ Haar(aE) is a nonzero translation-invariant Radon measure, hence = c(a) Haar for a unique c(a) > 0 [SF], and c is multiplicative. We evaluate c on generators of GL_n(k_∞): Elementary matrices 1 + rE_(ij) (i̸ = j): by Fubini, integrating first over the i-th coordinate, the shear x_i �→ x_i + rx_j is a translation for each fixed x_j, so c = 1. Diagonal matrices diag(d₁,..., d_n): by Fubini, c = ∏_i c₁(d_i), where c₁(d) := Haar_k_∞(dE)/ Haar_k_∞(E) (independent of E); taking E = O gives c₁(d) = |d|, and multiplicativity of c₁ gives multiplicativity of | · |. For a unit u ∈O×: multiplication by u is an automorphism of the compact group O, hence preserves its (restricted) Haar measure, so |u| = 1. And |t⁻¹| = Haar(t⁻¹O)/ Haar(O) = [O: m]⁻¹ = q⁻¹ (the compact group O is the disjoint union of q translates of m), so |t| = q. Generation: every a ∈ GL_n(k_∞) is a product of elementary and diagonal matrices, by Gaussian elimination over a field: some entry of the first column is nonzero, so adding a multiple of one row to another makes the (1, 1) entry nonzero; further elementary row and column operations clear the rest of the first row and column; induct on n. (Row operations are left multiplication by elementary matrices, column operations right multiplication.) Since c and | det(·)| are both multiplicative and agree on elementary (det = 1, c = 1) and diagonal matrices, c(a) = | det a| for all a. Symplectic determinant: γ^TJγ = J gives (det γ)² det J = det J and det J̸ = 0, so (det γ)² = 1; in characteristic 2, x² = 1 implies (x + 1)² = 0, i.e. x = 1. Hence det l = 1, c(l) = 1; the diagonal action on k⁴^g _∞ is l ⊕ l with det(l ⊕ l) = 1.

□

4. The Weyl system over k_∞ and the lattice masa

On H := L²(k^g_∞) define, for v = (v₁, v₂) ∈ V_∞,

u_v := T_v₁M_v₂, (T_v₁ξ)(x) := ξ(x + v₁), (M_v₂ξ)(x) := ψ(⟨x, v₂⟩) ξ(x),

so that

(u_vξ)(x) = ψ(⟨x + v₁, v₂⟩) ξ(x + v₁). (4.1) **Lemma 4.1.** Set β(v, w) := ψ(⟨v₂, w₁⟩) and q₀(v) := ⟨v₁, v₂⟩. For all v, w, x ∈ V_∞: (i) u_vu_w = β(v, w) u_v₊_w; β is a continuous {±1}-valued bicharacter on V_∞ × V_∞ (in particular a multiplier: the 2-cocycle identity β(v, w)β(v + w, x) = β(w, x)β(v, w + x) holds, both sides being ψ(⟨v₂, w₁⟩+⟨v₂, x₁⟩+⟨w₂, x₁⟩)), and β(v, w)β(w, v) = ψ(ω(v, w)); (ii) u_v is unitary with u∗_v = u⁻¹ = ψ(q₀(v)) u_v; (iii) u_xu_vu∗_x = ψ(ω(x, v)) u_v; (iv) β ≡ 1 on S × S; hence n �→ u_n

v

(n ∈ S) is a unitary representation of the group S; (v) v �→ u_v is strongly continuous.

Proof. (i) By (4.1),

(u_vu_wξ)(x) = ψ(⟨x + v₁, v₂⟩) ψ(⟨x + v₁ + w₁, w₂⟩) ξ(x + v₁ + w₁),

while (u_v₊_wξ)(x) = ψ(⟨x + v₁ + w₁, v₂ + w₂⟩) ξ(x + v₁ + w₁). The ratio of the phases is

```
 (                                              )
ψ ⟨x+v₁, v₂⟩ + ⟨x+v₁+w₁, w₂⟩ + ⟨x+v₁+w₁, v₂+w₂⟩ = ψ(⟨w₁, v₂⟩) = β(v, w)
```

(all signs may be taken + in characteristic 2, and ψ = ψ⁻¹). The remaining claims in (i) are immediate from the formula for β and bilinearity of ⟨·, ·⟩; for the symmetrizer, β(v, w)β(w, v) = ψ(⟨v₂, w₁⟩ + ⟨w₂, v₁⟩) = ψ(ω(v, w)). (ii) u_v is a product of two unitaries. By (i), u_vu_v = β(v, v)u₂_v = ψ(⟨v₂, v₁⟩)u₀ = ψ(q₀(v)) · 1 (as 2v = 0), so u⁻¹ = ψ(q₀(v))u_v. (iii) By (i) and (ii):

v

u_xu_vu∗_x = ψ(q₀(x)) u_xu_vu_x = ψ(q₀(x)) β(x, v) β(x+v, x) u₂_x₊_v = ψ ⟨x₁, x₂⟩+⟨x₂, v₁⟩+⟨x₂+v₂, x₁⟩ u_v, and the exponent is ⟨x₂, v₁⟩ + ⟨v₂, x₁⟩ = ω(x, v). (iv) For n, m ∈ S, ⟨n₂, m₁⟩∈ R ⊆ ker ψ. (v) Since the u_v are unitaries and (v, ξ) �→ u_vξ is linear in ξ, it suffices to check ∥u_vξ − ξ∥→ 0 as v → 0, for ξ in the subspace of locally constant compactly supported functions — which is dense in L²(k^g_∞): simple functions are dense, every Borel set of finite measure is approximated in measure by finite unions of balls (regularity of Haar measure [SF], and the balls x + B_N^g generate the topology and form a ring of sets up to finite disjoint unions), and indicators of balls are locally constant with compact support. Such ξ is invariant under translations by B^g₋_N and supported in B^g_N for some N; for v ∈ B²^g

₋_N_′ with N′ ≥ N large, T_v₁ξ = ξ and |ψ(⟨x, v₂⟩)−1| = 0

for x ∈ B^g_N, v₂ ∈ B^g₋_N₋₂ (then ⟨x, v₂⟩∈ B₋₂ ⊆ ker ψ); so u_vξ = ξ for v small.

□

Let ξ₀ := **1_m**g ∈H, a unit vector (Haar(m^g) = 1).

We record a consequence of Lemma 3.1(iii) for use in the next proof. The map m^g → ˆ R^g, m �→

ψ(⟨m, ·⟩)|_Rg, is a group isomorphism: by the ˆR-clause of Lemma 3.1(iii), applied coordinatewise, every character of R^g equals ψ(⟨m, ·⟩)|_Rg for a unique m ∈ m^g. It is continuous: for fixed n ∈ R^g, the value ψ(⟨m, n⟩) depends only on finitely many coefficients of m, each of which varies continuously (indeed locally constantly) with m; so the map into the dual, with its topology of pointwise convergence, is continuous. A continuous bijective homomorphism from a compact group onto a Hausdorff topological group is a homeomorphism (continuous bijections from compact spaces to Hausdorff spaces are closed maps). Hence it transports the Haar probability of m^g to that of ˆ

R^g; and the Haar probability of the compact open subgroup m^g ⊂ k^g_∞ is the restriction of the ambient Haar measure (that restriction is a translation-invariant Borel probability on m^g under our normalization, so it is the Haar probability; uniqueness [SF]). Consequently, by Lemma 2.3(i) applied to Y = R^g, the characters y �→ ψ(⟨y, n₂⟩) of m^g, indexed by n₂ ∈ R^g, form an orthonormal basis of L²(m^g) (with respect to the restricted Haar measure).

**Lemma 4.2 (lattice masa).** (i) ⟨u_nξ₀, ξ₀⟩ = δ_(n,)₀ for all n ∈ S. (ii) ξ₀ is cyclic for A := {u_n: n ∈ S}′′, i.e. span{u_nξ₀: n ∈ S} = H. (iii) Consequently (Lemma 2.3 with Y = S) there is a unique unitary W_S: L²(ˆS) →H with W_Se_n = u_nξ₀; it satisfies W_SM_e_nW ∗_S = u_n; the algebra A is a masa in B(H); and J_S := Ad W_S: L∞(ˆS) →A is a normal isomorphism with J_S(e_n) = u_n and ⟨J_S(F)ξ₀, ξ₀⟩ = F dµ_ˆ_S.

Proof. Use the splitting k^g_∞ = R^g ⊕ m^g (§3). For n = (n₁, n₂) ∈ S and x = p + y with p ∈ R^g, y ∈ m^g, formula (4.1) gives

```
                                    (            )              (            )
(u_nξ)(p + y) = ψ(⟨p + y + n₁, n₂⟩) ξ (p + n₁) + y = ψ(⟨y, n₂⟩) ξ (p + n₁) + y ,
```

since ⟨p + n₁, n₂⟩∈ R ⊆ ker ψ. (i) ξ₀ is supported on the coset 0 + m^g, and u_nξ₀ on n₁ + m^g (set ξ = ξ₀ above: nonzero only if p + n₁ = 0). So ⟨u_nξ₀, ξ₀⟩ = 0 unless n₁ = 0, in which case it equals _m_g ψ(⟨y, n₂⟩) dy. The functions y �→ ψ(⟨y, n₂⟩) on m^g, for n₂ ∈ R^g, form an orthonormal basis of L²(m^g) (paragraph preceding this lemma); orthogonality against the constant function 1 (the member with n₂ = 0) shows that for n₂̸ = 0 the integral vanishes, while for n₂ = 0 it is 1. (ii) By the displayed formula, u_nξ₀ = **1_n₁₊_m**g · ψ(⟨· − n₁, n₂⟩), i.e. the function supported on n₁ + m^g whose restriction, translated to m^g, is the character ψ(⟨·, n₂⟩). For fixed n₁, these characters (n₂ ∈ R^g) have dense span in L²(m^g) (they are an orthonormal basis; paragraph preceding Lemma 4.2). Hence span{u_nξ₀} contains L²(n₁ + m^g) for every n₁ ∈ R^g, and H = ⨁_n₁_∈_R_g L²(n₁ + m^g). (iii) Lemma 2.3.

□

**Lemma 4.3 (irreducibility).** {u_v: v ∈ V_∞}′ = C1; consequently {u_v: v ∈ V_∞}′′ = B(H).

Proof. Let T commute with all u_v. In particular T ∈A′ = A (Lemma 4.2(iii)), say T = J_S(F), F ∈ L∞(ˆS). Fix v ∈ V_∞ and let χ_v := ψ(ω(v, ·))|_S ∈ ˆS. By Lemma 4.1(iii), Ad u_v maps u_n �→ χ_v(n) u_n and preserves A. Let τ_v: L∞(ˆS) → L∞(ˆS) be the translation (τ_vF)(x) := F(χ⁻¹ _v x), an automorphism with τ_v(e_n) = χ_v(n)⁻¹e_n; it is normal by Lemma 2.5, being a unital ∗- homomorphism of an abelian von Neumann algebra which preserves the faithful normal state

- dµ (translation invariance of Haar). Then J⁻¹

_S ◦Ad u_v◦J_S and τ −¹ are normal automorphisms

v

of L∞(ˆS) agreeing on every e_n (both send e_n �→ χ_v(n)e_n), hence equal (Lemma 2.4). Since T commutes with u_v, F is τ ⁻¹ _v -invariant, i.e. invariant under translation by χ_v; and by Lemma 3.2(iii) the characters χ_v, v ∈ V_∞, exhaust ˆS. Thus F ∈ L∞(ˆS) is invariant under every translation of the compact group ˆS: with c := F dµ, Fubini gives

|F(x)−c| dµ(x) =

F(x)−F(s⁻¹x) dµ(s)||| dµ(x) ≤ ∫∫||F(x)−F(s⁻¹x)|| dµ(x) dµ(s) = 0,

because for each fixed s the inner integral vanishes. Hence F = c a.e. and T = c1. The consequence is the bicommutant theorem [SF].

□

**Corollary 4.4 (Stone–von Neumann datum).** The multiplier β on the second countable locally compact abelian group V_∞ has symmetrizer v �→ β(v, ·)β(·, v) = ψ(ω(v, ·)), which is a topological isomorphism V_∞ → ˆ

V_∞. Hence [SvN] applies: any two irreducible strongly continuous β-representations of V_∞ are unitarily equivalent. The Weyl system v �→ u_v is one such (β-representation by Lemma 4.1(i), strongly continuous by 4.1(v), irreducible by Lemma 4.3).

Proof. The symmetrizer is a group homomorphism into ˆ

V_∞ (bilinearity of ω) and is bijective by Lemma 3.2(ii). Continuity into the compact-open topology: for a compact C ⊂ V_∞ we have C ⊆ B²^g

_N for some N, and for v ∈ B²^g

₋_N₋₂ we get ω(v, w) ∈ B₋₂ for all w ∈ C, so ψ(ω(v, ·)) ≡ 1 on C: the symmetrizer is continuous at 0, hence (being a homomorphism) everywhere. Openness: we claim that for every M ∈ Z,

M−2) {

σ B²^g = Ann B²^g := χ ∈ ˆ

V_∞: χ|_B2g ≡ 1, σ(v) := ψ(ω(v, ·)).

−M

M−2

“⊆”: for v ∈ B²^g

₋_M and w ∈ B²^g

_M₋₂, every product of a coordinate of v with a coordinate of w lies in B₋_MB_M₋₂ ⊆ B₋₂ ⊆ ker ψ, so σ(v)(w) = 1. “⊇”: by Lemma 3.2(ii) every element of ˆ V_∞ is some σ(v); if a coordinate v_∗ of v does not lie in B₋_M, its leading term has degree N ′ ≥−M +1, and the vector w with the dual coordinate equal to z := at⁻^N′⁻¹ and all other coordinates 0 lies in B²^g

_M₋₂ (as −N′ − 1 ≤ M − 2) and satisfies σ(v)(w) = ψ(v_∗z) = ψ₀(a (v_∗)_N′)̸ = 1 for suitable a — so σ(v) /∈ Ann(B²^g

_M₋₂). Finally, since every character of the exponent-2 group V_∞ is {±1}-valued, the compact-open basic neighborhood {χ: |χ(w) − 1| < 1 ∀w ∈ C} of the trivial character equals Ann(C), and Ann(C) ⊇ Ann(B²^g

_M) whenever C ⊆ B²^g

_M; thus {Ann(B²^g

_M)}_M_∈_Z

is a neighborhood basis of the trivial character. So σ maps a neighborhood basis of 0 onto a neighborhood basis of 1, hence is open. Being a continuous open bijective homomorphism, σ is a topological isomorphism.

□

5. Second-degree characters, normalized intertwiners, and the class κ

**5.1 Second-degree characters. Definition.** Let U be an abelian topological group of exponent 2 and b: U × U →{±1} a continuous symmetric bicharacter. A second-degree character for b is a continuous map h: U → T with

h(x + y) = h(x) h(y) b(x, y) (x, y ∈ U).

Setting x = y = 0 gives h(0) = 1; setting y = x gives 1 = h(0) = h(x)²b(x, x), so h(x)² = b(x, x)⁻¹ ∈{±1} and h takes values in µ₄ = {±1, ±i}.

**Lemma 5.1 (existence and extension).** Let U = k^m

_∞ (any m ≥ 1), let b be a continuous symmetric {±1}-valued bicharacter on U, let B ≤ U be a subgroup, and let h_B: B → µ₄ be a second-degree character for b|_B_×_B (if B = 0, take h_B = 1). Assume there is a compact open subgroup C₀ ≤ U with b|_C₀_×_C₀ ≡ 1 and B ∩C₀ = 0. Then there exists a second-degree character h: U → µ₄ for b with h|_B = h_B.

Proof. First define h on the open subgroup U₀ := B ⊕ C₀ by

h(x + c) := h_B(x) b(x, c) (x ∈ B, c ∈ C₀);

this is well defined because the sum is direct. It satisfies the second-degree identity on U₀: for x, x′ ∈ B, c, c′ ∈ C₀,

h (x+c)+(x′+c′) = h_B(x+x′) b(x+x′, c+c′) = h_B(x)h_B(x′)b(x, x′) b(x, c)b(x, c′)b(x′, c)b(x′, c′), while

h(x + c) h(x′ + c′) b(x + c, x′ + c′) = h_B(x)b(x, c) h_B(x′)b(x′, c′) b(x, x′)b(x, c′)b(c, x′)b(c, c′);

the two agree because b is symmetric (b(x′, c) = b(c, x′)) and b(c, c′) = 1. It is continuous: near x₀ + c₀, every point of U₀ is x₀ + (c₀ + c) with c ∈ C₀ small, and h(x₀ + c₀ + c) = h(x₀ + c₀) b(x₀, c) → h(x₀ + c₀) as c → 0 (b continuous, b(x₀, 0) = 1).

The quotient U/U₀ is discrete (as U₀ is open) and σ-compact (U is), hence countable; since U has exponent 2, U/U₀ is an F₂-vector space, so it has a countable basis; lift basis vectors to u₁, u₂, · · · ∈ U and set U_n := U_n₋₁ ⊕{0, u_n} (the sums are direct by linear independence of the basis mod U₀), so that U = ⋃_n_≥₀ U_n with each U_n open. Inductively extend h from U_n₋₁ to U_n: choose ϵ_n ∈ µ₄ with ϵ²_n = b(u_n, u_n)⁻¹ (possible: b(u_n, u_n) ∈{±1} and every element of {±1} has a square root in µ₄), and define

h(y + δu_n) := h(y) ϵ^δ_n b(y, u_n)^δ (y ∈ U_n₋₁, δ ∈{0, 1}).

The second-degree identity on U_n: take y + δu_n, y′ + δ′u_n with y, y′ ∈ U_n₋₁, δ, δ′ ∈{0, 1}. If δ′ = 0 (or symmetrically δ = 0):

```
 (
h (y + δu_n) + y′) = h(y + y′)ϵ^δ_nb(y + y′, u_n)^δ = h(y)h(y′)b(y, y′)ϵ^δ_nb(y, u_n)^δb(y′, u_n)^δ,
```

and h(y + δu_n)h(y′)b(y + δu_n, y′) = h(y)ϵ^δ_nb(y, u_n)^δh(y′)b(y, y′)b(u_n, y′)^δ: equal, by symmetry of b. If δ = δ′ = 1: the sum is (y + y′) + 2u_n = y + y′ ∈ U_n₋₁, and

h(y + y′) vs. h(y + u_n)h(y′ + u_n)b(y + u_n, y′ + u_n)

= h(y)h(y′)ϵ²_n b(y, u_n)b(y′, u_n) · b(y, y′)b(y, u_n)b(u_n, y′)b(u_n, u_n).

Using b(·, ·)² = 1 and ϵ²_nb(u_n, u_n) = 1, the right side reduces to h(y)h(y′)b(y, y′) = h(y + y′). So the identity holds on U_n. Continuity on U_n holds because U_n = U_n₋₁ ⊔ (u_n + U_n₋₁) is a disjoint union of open sets on each of which h is continuous (on the second piece, h(u_n + y) = h(y)ϵ_nb(y, u_n), continuous in y). The union h: U → µ₄ is a second-degree character (any pair

x, y lies in some U_n) extending h_B.

## 5.2 Intertwining pairs. For γ ∈ Sp₂_g(k_∞) define

□

b_γ(v, w) := β(γv, γw) β(v, w) (v, w ∈ V_∞),

a continuous {±1}-valued bicharacter. It is symmetric: using Lemma 4.1(i) twice,

b_γ(v, w) b_γ(w, v) = ψ(ω(γv, γw)) ψ(ω(v, w)) = ψ(ω(v, w))² = 1,

and since all values are ±1 this says b_γ(v, w) = b_γ(w, v).

**Definition.** An intertwining pair for γ is a pair (c, V) where c: V_∞ → T is continuous, V is a unitary of H, and

V u_v V ∗ = c(v) u_(γv) (v ∈ V_∞). (5.1)

**Lemma 5.2 (existence).** For every γ ∈ Sp₂_g(k_∞) there exists an intertwining pair for γ.

Proof. Since b_γ is continuous with b_γ(0, 0) = 1 and {1} is open in {±1}, there is a neighborhood W of (0, 0) with b_γ|_W = 1; choosing N with C × C ⊆ W for the subgroup C := B²^g ₋_N (balls are subgroups!), we get b_γ|_C_×_C ≡ 1. By Lemma 5.1 (with B = 0) there is a second-degree character c for b_γ. Then v �→ c(v)u_(γv) is a strongly continuous β-representation:

c(v)u_(γv) · c(w)u_(γw) = c(v)c(w)β(γv, γw)u_γ₍_v₊_w₎

= c(v + w) b_γ(v, w)⁻¹β(γv, γw) u_γ₍_v₊_w₎ = β(v, w) c(v + w)u_γ₍_v₊_w₎, using the second-degree identity and b⁻¹

_γ β(γ·, γ·) = β. It is irreducible, because the operators c(v)u_(γv) generate the same von Neumann algebra as the u_w (w ∈ V_∞), namely B(H) (Lemma 4.3). By Corollary 4.4 ([SvN]) there is a unitary V with V u_vV ∗ = c(v)u_(γv) for all v.

□

**Lemma 5.3 (classification).** Fix γ and an intertwining pair (c, V) for γ. (i) If V ′ is a unitary and c′: V_∞ → T is an arbitrary function such that V ′u_vV ′∗ = c′(v)u_(γv) for all v, then c′ is automatically continuous, and it is a second-degree character for b_γ; in particular (c′, V ′) is an intertwining pair, and so is (c, V) itself, i.e. c is a second-degree character for b_γ. (ii) The intertwining pairs for γ are exactly the pairs

```
(                    )
 c · ψ(ω(x, γ ·)), z u_xV , x ∈ V_∞, z ∈ T,
```

and (x, z) is uniquely determined.

Proof. (i) Multiplying V ′u_vV ′∗ = c′(v)u_(γv) and V ′u_wV ′∗ = c′(w)u_(γw) and comparing with V ′u_vu_wV ′∗ = β(v, w)V ′u_v₊_wV ′∗ gives c′(v)c′(w)β(γv, γw) = β(v, w)c′(v + w), the second-degree identity. Continuity: fix v₀ and choose unit vectors ξ, η with ⟨u_(γv)₀ξ, η⟩̸ = 0; by strong continuity (Lemma 4.1(v)) the function v �→⟨u_(γv)ξ, η⟩ is continuous, hence nonzero on a neighborhood of v₀, on which

```
c_′(v) = ⟨V ′u_vV ′∗ξ, η⟩
           ⟨u_(γv)ξ, η⟩
```

is a quotient of continuous functions. (ii) Let (c′, V ′) be an intertwining pair and Y := V ′V ∗. For w ∈ V_∞ write w = γv:

```
                      )
Y u_wY ∗ = V ′(V ∗u_(γv)V V ′∗ = V ′ c(v)⁻¹u_vV ′∗ = c′(v)c(v)⁻¹ u_w.
```

The function χ(w) := c′(γ⁻¹w) c(γ⁻¹w)⁻¹ is a quotient of two second-degree characters for the same bicharacter b_γ, hence a continuous character of V_∞; by Lemma 3.2(ii), χ = ψ(ω(x, ·)) for a unique x ∈ V_∞. By Lemma 4.1(iii), u_xu_wu∗_x = ψ(ω(x, w))u_w = χ(w)u_w as well, so u∗_xY commutes with every u_w, hence u∗_xY = z1 for some z ∈ T by Lemma 4.3, i.e. V ′ = z u_xV; then c′(v) = χ(γv)c(v) = c(v)ψ(ω(x, γv)). Conversely, for any (x, z), (zu_xV )u_v(zu_xV )∗ = u_x c(v)u_(γv) u∗_x = c(v)ψ(ω(x, γv))u_(γv) by Lemma 4.1(iii), so these are intertwining pairs. Uniqueness: if zu_xV = z′u_x′V then u∗_xu_x′ ∈ T1, so by Lemma 4.1(i) u_x₊_x′ ∈ T1; but if y̸ = 0 then u_y is not scalar (Lemma 4.1(iii) and Lemma 3.2(ii): Ad u_y multiplies u_v by the nontrivial character

ψ(ω(y, ·))); hence x = x′ and then z = z′.

**5.3 The normalized gauge.** Now restrict to γ ∈ H = Sp₂_g(R), so that γS = S.

□

**Lemma 5.4 (normalization).** Let γ ∈ H. (i) For any intertwining pair (c, V) for γ, the restriction c|_S is a ({±1}-valued) character of S. (ii) There exists an intertwining pair for γ with

V u_nV ∗ = u_(γn) (n ∈ S),

(5.2) equivalently c|_S ≡ 1; call such pairs normalized. (iii) Two normalized pairs (c, V ), (c′, V ′) for γ differ exactly by V ′ = z u_nV with z ∈ T, n ∈ S (and then c′ = c · ψ(ω(n, γ·))).

Proof. (i) For n, m ∈ S: b_γ(n, m) = β(γn, γm)β(n, m) = 1 by Lemma 4.1(iv) (both arguments in S × S, as γS = S), so c(n + m) = c(n)c(m); a character of the exponent-2 group S is {±1}-valued. (ii) Start from any intertwining pair (c, V) (Lemma 5.2). By (i) and Lemma 3.2(iii) there is y ∈ V_∞ with ψ(ω(y, ·))|_S = c|_S (a character of S). Put x := γy. Then by Lemma 5.3(ii), (c · ψ(ω(x, γ·)), u_xV) is an intertwining pair, and for n ∈ S:

c(n) ψ(ω(x, γn)) = c(n) ψ(ω(γy, γn)) = c(n) ψ(ω(y, n)) = c(n)² = 1.

- (iii) By Lemma 5.3(ii), V ′ = zu_xV with c′ = c ψ(ω(x, γ·)); normalization of both forces ψ(ω(x, γn)) = 1 for all n ∈ S, i.e. (as γS = S) ψ(ω(x, m)) = 1 for all m ∈ S, i.e. x ∈ S⊥ = S (Lemma 3.2(i)). Conversely every such pair is normalized, since for n ∈ S, ψ(ω(x, γn)) = 1. □

**Standing choice.** Fix once and for all, for each γ ∈ H, a normalized intertwining pair (c_γ, V ′_γ), with (c_e, V ′_e) = (1, 1). (This is a countable family of choices — H is countable — and no continuity or measurability in γ is ever required: H is discrete. This is the reason no measurable-selection issues arise anywhere in this paper.)

**5.4 The class** κ**. Proposition 5.5.** (i) There are unique maps µ: H × H → T and d: H × H → S with

V ′_γV ′_γ′ = µ(γ, γ′) u_d₍_(γ,γ)′₎ V ′

_(γγ)′ (γ, γ′ ∈ H).

(5.3) (ii) d is a normalized 2-cocycle: d ∈ Z²(H, S), d(e, ·) = d(·, e) = 0. (iii) The class κ := [d] ∈ H²(H, S) does not depend on the choice of the normalized family {(c_γ, V ′_γ)}_γ_∈_H with V ′_e = 1. (Requiring V ′_e = 1 costs nothing: any normalized pair for e may be replaced by (1, 1).) (iv) All of (i)–(iii) hold verbatim for a family of normalized pairs indexed by a subgroup N ≤ H (with

V ′_e = 1), producing a class κ_N ∈ H²(N, S); and κ_N = res^H

_N κ. In particular the restriction of κ to N may be computed from any normalized family over N, not necessarily the restriction of the global one.

Proof. (i) V ′_γV ′_γ_′ satisfies, for v ∈ V_∞,

```
                 (V ′_γV ′_γ′)u_v(V ′_γV ′_γ′)∗ = V ′_γ c_γ′(v)u_γ′_v V ′∗ _γ = c_γ′(v) c_γ(γ′v) u_(γγ)′_v,
(                     γ′)
```

so c_γ′ · (c_γ ◦ γ′), V ′_γV ′ is an intertwining pair for γγ′ (the trivializing function is continuous, being a product of continuous functions; alternatively Lemma 5.3(i)). Its restriction to S is trivial: for n ∈ S, c_γ′(n) = 1 and c_γ(γ′n) = 1 since γ′n ∈ S. Comparing with the normalized pair (c_(γγ)′, V ′_(γγ)_′) via Lemma 5.4(iii) — both are normalized pairs for γγ′ — yields unique µ(γ, γ′) ∈ T and d(γ, γ′) ∈ S with (5.3). (Uniqueness also directly: if µu_dV ′_(γγ)_′ = ˜µu ˜_dV ′_(γγ)_′ then u_d_(+ ˜)_d is scalar, so d = ˜d, then µ = ˜µ.)

- (ii) Expand (V ′_γ₁V ′_γ₂)V ′_γ₃ = V ′_γ₁(V ′_γ₂V ′_γ₃) using (5.3), the relation V ′_γ₁u_nV ′∗ _γ₁ = u_γ₁_n (5.2), and

u_nu_m = u_n₊_m for n, m ∈ S (Lemma 4.1(i),(iv)):

LHS = µ(γ₁, γ₂)µ(γ₁γ₂, γ₃) u_d₍_γ₁_(,γ)₂₎₊_d₍_γ₁_γ₂_(,γ)₃₎ V ′_γ₁_γ₂_γ₃, RHS = µ(γ₂, γ₃) V ′_γ₁_u_d₍_γ₂_(,γ)₃₎_V _(′∗)

_γ₁ V ′_γ₁V ′_γ₂_γ₃ = µ(γ₂, γ₃)µ(γ₁, γ₂γ₃) u_γ₁_d₍_γ₂_(,γ)₃₎₊_d₍_γ₁_(,γ)₂_γ₃₎ V ′_γ₁_γ₂_γ₃_. By the uniqueness in (i) (comparing the S-parts),

d(γ₁, γ₂) + d(γ₁γ₂, γ₃) = γ₁d(γ₂, γ₃) + d(γ₁, γ₂γ₃),

the cocycle identity. Normalization: V ′_e = 1 gives V ′_γV ′_e = V ′_γ = µ(γ, e)u_d₍_(γ,e)₎V ′_γ, so d(γ, e) = 0, µ(γ, e) = 1; similarly d(e, γ) = 0.

- (iii) By Lemma 5.4(iii), any other normalized family has the form ˜V_γ = z_γu_n_γV ′_γ with z_γ ∈ T, n_γ ∈ S, and z_e = 1, n_e = 0 (since ˜V_e = 1 and the pair (z, n) for e is unique). Then, using (5.2) and β|_S_×_S = 1,

γ )

˜V_(γγ)_′ ˜V_γ ˜V_γ′ = z_γz_γ′ u_n_γ V ′_γu_n_γ_′V ′∗ V ′_γV ′_γ′ = z_γz_γ′µ(γ, γ′) u_n_γ₊_(γn)_γ_′₊_d₍_(γ,γ)′₎ V ′_(γγ)′ = z_γz_γ′z_(γγ)′ µ(γ, γ′) _u_˜_d₍_(γ,γ)′₎

with ˜d = d + ∂n, (∂n)(γ, γ′) = γn_γ′ − n_(γγ)′ + n_γ (signs irrelevant: exponent 2). So [ ˜d] = [d].

- (iv) Every step above used only products of group elements within the indexing set, so the same arguments apply to a family indexed by a subgroup N, yielding d_N ∈ Z²(N, S) and a class κ_N independent of the choice of normalized family over N. Taking as one such family the restriction {(c_γ, V ′_γ)}_γ_∈_N of the global family, whose cocycle is d|_N_×_N, we get κ_N = [d|_N_×_N] = res^H

_N κ.

□

**5.5 The groups.** Let A := S ⊕ S = R⁴^g with the diagonal H-action ˆγ(s, s′) := (γs, γs′), and let **d** := (d, d) ∈ Z²(H, A),

a normalized cocycle (componentwise, by Proposition 5.5(ii)) with class [**d**] = (κ, κ) under H²(H, A) = H²(H, S) ⊕ H²(H, S). The polynomial ring R acts on S and on A by scalar multiplication, commuting with the H-action; thus f**d** ∈ Z²(H, A) is a normalized cocycle for every f ∈ R, with class (fκ, fκ).

**Definition 5.6.** For f ∈ R put

G_f := A ×_f_d H

(§2.1). Each G_f is a countable discrete group containing A = A × {e} as a normal subgroup with G_f/A ∼= H, and conjugation on A is the diagonal action (2.1). For f = 0, G₀ = A ⋊ H is the semidirect product.

**Remark 5.7 (gauge-independence of the family).** The cocycle d, hence **d** and each G_f, depends on the fixed choice of normalized family made above. This dependence is harmless: if { ˜V_γ} is another normalized family (with ˜V_e = 1), its cocycle is ˜d = d + ∂n for some n: H → S with n_e = 0 (proof of Proposition 5.5(iii)), so f ˜**d** = f**d** + ∂ f(n, n), and the map (a, γ) �→ (a+f(n_γ, n_γ), γ) is an isomorphism A×_f_d H → A×_f_˜_d H (direct computation with the twisted multiplication). All statements proved below about the groups G_f are therefore independent of the gauge. For definiteness we keep the family fixed once and for all, and d, **d**, κ, G_f always refer to it.

6. Doubling, untwisting, isogeny spreading: L(G_f) ∼= L(G₀) for all f

**6.1 The dual solenoid.** Let X := ˆA, the dual of the countable discrete group A = R⁴^g: a compact metrizable abelian group with Haar probability µ. Since A has exponent 2, every character is {±1}-valued and X has exponent 2. Write e_a ∈ C(X), e_a(x) = x(a), as in §2.4. The H-action dualizes: for γ ∈ H define Φ_γ: X → X by (Φ_γx)(a) := x(ˆγ⁻¹a); each Φ_γ is a continuous automorphism of the compact group X, hence preserves µ: the pushforward (Φ_γ)_∗µ is a Borel probability measure with ((Φ_γ)_∗µ)(E + y) = µ(Φ⁻¹

_γ E + Φ⁻¹ _γ y) = µ(Φ⁻¹ _γ E) for all

y ∈ X, i.e. translation-invariant, so it equals µ by uniqueness of Haar measure [SF]; γ �→ Φ_γ is an action, and

e_a ◦ Φ⁻¹ = e_ˆ_(γa) =: ^γe_a, more generally ^γF := F ◦ Φ⁻¹ (F ∈ L∞(X)) (6.1)

γ

γ

defines an action of H on L∞(X) by trace-preserving (i.e. ∫ ^γF dµ = F dµ, by µ-preservation of Φ_γ) automorphisms, which are normal by Lemma 2.5 (each ^γ(·) is a unital ∗-homomorphism of the abelian von Neumann algebra L∞(X) whose composition with the faithful normal state

- dµ is again · dµ, hence normal).

**6.2 Conjugate doubling.** Let H denote the conjugate Hilbert space of H (same additive group, written ¯ξ; scalar action c · ¯ξ := ¯cξ; inner product ⟨¯ξ, ¯η⟩ := ⟨η, ξ⟩). For T ∈ B(H) let ¯T ∈ B(H), ¯T ¯ξ := Tξ; then T �→ ¯T is conjugate-linear, multiplicative, ∗-preserving, unital, and bijective; in particular zT = ¯z ¯T for z ∈ C and ¯T is unitary iff T is.

On K := H ⊗H define, for a = (n, n′) ∈ A = S ⊕ S,

U_a := u_n ⊗ ¯u_n′, Ω:= ξ₀ ⊗ ¯ξ₀.

**Lemma 6.1.** (i) a �→ U_a is a unitary representation of A with ⟨U_aΩ, Ω⟩ = δ_(a,)₀, and Ω is cyclic for B := {U_a: a ∈ A}′′. Consequently (Lemma 2.3) there is a unitary W₀: L²(X) →K with W₀e_a = U_aΩ, the algebra B is a masa in B(K), and ˆJ := Ad W₀: L∞(X) →B is a normal ∗-isomorphism with ˆJ(e_a) = U_a and ⟨ ˆJ(F)Ω, Ω⟩ = F dµ.

- (ii) Let ρ_γ be the Koopman unitaries on L²(X): (ρ_γh)(x) := h(Φ⁻¹ _γ x) (unitary since Φ_γ preserves µ; ρ_(γγ)′ = ρ_γρ_γ′), and put ˜ρ_γ := W₀ρ_γW ∗₀ ∈U(K). Then ˜ρ_γU_a˜ρ⁻¹ = U_ˆ_(γa), and

```
                                            γ
ˆJ ◦ (^γ ·) = Ad ˜ρ_γ ◦ ˆJ on L∞(X).                         (6.2)
```

Proof. (i) U is a representation: U_aU_b = u_nu_m ⊗ ¯u_n′ ¯u_m′ = u_n₊_m ⊗ u_n′u_m′ = U_a₊_b by Lemma 4.1(i),(iv) (no scalars on S) and multiplicativity of the bar map. Orthonormality: ⟨U_aΩ, Ω⟩ = ⟨u_nξ₀, ξ₀⟩⟨¯u_n′ ¯ξ₀, ¯ξ₀⟩ = δ_(n,)₀⟨u_n′ξ₀, ξ₀⟩ = δ_(n,)₀δ_n′,₀ by Lemma 4.2(i). Cyclicity: U_aΩ= u_nξ₀ ⊗ u_n′ξ₀; by Lemma 4.2(ii) the vectors u_nξ₀ are total in H and the u_n′ξ₀ are total in H (the bar map is a conjugate-linear isometric bijection, preserving totality), and elementary tensors of total sets are total in the Hilbert tensor product (a vector orthogonal to all ξ ⊗ ¯η with ξ, ¯η running through total sets is orthogonal to all elementary tensors — inner products against elementary tensors are separately continuous and linear in each leg — hence zero, as elementary tensors are total by definition of H ⊗H). The rest is Lemma 2.3 with Y = A, ˆY = X.

- (ii) First, on L²(X): ρ_γM_e_aρ⁻¹ = M_e_a_◦_Φ−1 = M_e_ˆ_(γa) (direct computation: (ρ_γM_e_aρ⁻¹ _γ h)(x) =

γ

γ

e_a(Φ⁻¹

_γ x)h(x)). Conjugating by W₀ and using W₀M_e_aW ∗₀ = U_a (Lemma 2.3(iii)) gives ˜ρ_γU_a˜ρ⁻¹ =

γ

U_ˆ_(γa). Now both sides of (6.2) are normal unital ∗-homomorphisms L∞(X) → B(K) (compositions of such), and on the generator e_a: ˆJ(^γe_a) = ˆJ(e_ˆ_(γa)) = U_ˆ_(γa) = ˜ρ_γ ˆJ(e_a)˜ρ⁻¹

_γ. Apply Lemma 2.4.

□

For γ ∈ H set

V_γ := V ′_γ ⊗ V ′_γ ∈U(K).

**Lemma 6.2.** For all γ, γ′ ∈ H and a ∈ A:

- (i) V_γU_aV∗_γ = U_ˆ_(γa); (ii) V_γV_γ′ = U_d₍_(γ,γ)′₎ V_(γγ)′; (iii) V_e = 1.

Proof. (i) By (5.2), V ′_γu_nV ′∗ = u_(γn); applying the bar map (which is multiplicative and ∗-

γ

∗

preserving) to the same scalar-free relation for n′ gives V ′_γ ¯u_n′ V ′_γ = ¯u_(γn)′; tensoring, V_γU₍_(n,n)′₎V∗_γ = U₍_(γn,γn)′₎ = U_ˆ_(γa). (ii) By (5.3) and conjugate-linearity of the bar map,

V ′_γ V ′_γ_′ = V ′_γV ′_γ_′ = µ(γ, γ′) ¯u_d₍_(γ,γ)′₎ V ′_(γγ)_′,

hence

```
         ( )         (                  )
V_γV_γ′ = µµ (γ, γ′) _u_d₍_(γ,γ)′₎_⊗ _¯_u_d₍_(γ,γ)′₎ _V_(γγ)′ ₌_U₍_(d,d)₎₍_(γ,γ)′₎_V_(γγ)′,
```

since |µ(γ, γ′)|² = 1. (iii) V ′_e = 1.

□

The conjugate doubling has annihilated the uncontrollable Weil-index scalar µ: identity (ii) is exact.

**6.3 The untwister. Proposition 6.3.** Define ϖ_γ := V_γ ˜ρ⁻_γ¹ and w_γ := ˆJ⁻¹(ϖ_γ). Then ϖ_γ ∈U(B), so w_γ ∈U(L∞(X)) (a T-valued L∞ class); w_e = 1; and for all γ, γ′ ∈ H:

w_γ · ^γw_γ′ = e_d₍_(γ,γ)′₎ w_(γγ)′ in U(L∞(X)). (6.3)

Proof. For every a ∈ A, by Lemma 6.1(ii) and Lemma 6.2(i),

```
               (        ) γ
ϖγ Ua ϖ⁻¹ = V_γ ˜ρ⁻¹ γ _γ U_a˜ρ_γ V⁻¹ = V_γU_ˆ_γ−1_aV⁻¹ = U_ˆ_γ_ˆ_γ−1_a = U_a, γ
         (
```

so ϖ_γ ∈{U_a: a ∈ A}′ = {U_a}′′)′ = B′ = B (B is a masa, and the commutant of a set equals the commutant of the von Neumann algebra it generates). Clearly ϖ_e = 1. Now

```
     (         γ )
ϖ_γ · ˜ρ_γ ϖ_γ′ ˜ρ⁻¹ = V_γ ˜ρ⁻¹ ˜ρ_γ V_γ′ ˜ρ⁻¹ _γ γ _γ_′ ˜ρ⁻¹ = V_γV_γ′ ˜ρ⁻¹ γγ′ = Ud(γ,γ′) ϖγγ′,
                                                                                    )
```

using ˜ρ_γ ˜ρ_γ′ = ˜ρ_(γγ)′ and Lemma 6.2(ii). Apply ˆJ⁻¹: by (6.2), ˆJ⁻¹(˜ρ_γϖ_γ′ ˜ρ⁻¹ _γ) = ^γ(ˆJ⁻¹ϖ_γ′ =

^γw_γ′, and ˆJ⁻¹(U_d) = e_d; (6.3) follows.

□

**6.4 Isogeny spreading. Lemma 6.4.** Let f ∈ R ∖ {0}. Multiplication by f on A is an injective H-equivariant endomorphism; its dual ˆf: X → X, ( ˆfx)(a) := x(fa), is a continuous surjective endomorphism of X with: (i) e_a ◦ ˆf = e_(fa) for all a ∈ A; (ii) ˆf ◦ Φ_γ = Φ_γ ◦ ˆf for all γ ∈ H; (iii) ˆf_∗µ = µ. Consequently Ξ_f: L∞(X) → L∞(X), Ξ_f(F) := F ◦ ˆf, is a well-defined unital, integral-preserving, normal ∗-endomorphism with Ξ_f(e_a) = e_(fa), Ξ_f ◦ ^γ = ^γ ◦ Ξ_f, and Ξ_f maps U(L∞) into U(L∞).

Proof. Injectivity of a �→ fa: A is a free R-module and R is a domain. Equivariance: the H- action is R-linear. ˆf is a continuous homomorphism with (i) by definition. Surjectivity: given y ∈ X, define a character χ₀ on the subgroup fA ≤ A by χ₀(fa) := y(a) — well defined by injectivity — and extend χ₀ to a character x of A (A is an F₂-vector space: choose a complement of fA and extend by 1; or quote divisibility of T). Then ˆfx = y. (iii) ˆf_∗µ is a Borel probability on X; for y = ˆfz ∈ ˆf(X) = X and Borel E: ( ˆf_∗µ)(E+y) = µ( ˆf⁻¹E+z) = µ( ˆf⁻¹E) = ( ˆf_∗µ)(E) (using ˆf⁻¹(E + ˆfz) = ˆf⁻¹(E) + z, valid since ˆf is a surjective homomorphism, and translation invariance of µ). So ˆf_∗µ is translation invariant, hence = µ [SF]. Consequently: Ξ_f is well defined on L∞-classes and integral-preserving because µ( ˆf⁻¹(null)) = 0 and F ◦ ˆf dµ =

F d( ˆf_∗µ) = F dµ; it is clearly a unital ∗-homomorphism, and it is normal by Lemma 2.5 (the normality criterion), applied with the faithful normal state ρ = · dµ on L∞(X): the composition ρ ◦ Ξ_f = · dµ is normal. Commutation with the H-action: by (ii), (^γF) ◦ ˆf = F ◦ Φ⁻¹

_γ ◦ ˆf = F ◦ ˆf ◦ Φ⁻¹ = ^γ(F ◦ ˆf). Unitaries go to unitaries: |F| = 1 a.e. implies |F ◦ ˆf| = 1

γ

a.e.

□

| Proposition 6.5. For f ∈ R define w⁽^f⁾ := Ξ_f(w_γ) = w_γ ◦ ˆf if f̸ = 0, and w⁽⁰⁾ := 1. Then γ w⁽^f⁾ = 1 and, for all γ, γ′ ∈ H, e |  | γ |
| --- | --- | --- |
| w⁽^f⁾ · ^γw⁽^f⁾ _γ_′ ₌_e_f_d₍_(γ,γ)′₎_w₍_f₎ γ γγ′ | in U(L∞(X)). | (6.4) |

Proof. For f̸ = 0: apply the normal ∗-homomorphism Ξ_f to (6.3), using Ξ_f(e_d) = e_f_d and Ξ_f(^γw_γ′) = ^γΞ_f(w_γ′) = ^γw⁽^f⁾ (Lemma 6.4). For f = 0: e₀ = 1 and the identity is trivial. □

γ′

**6.5 The canonical copy of** L∞(X) **inside** L(G₀) **and the isomorphism theorem.** Let M := L(G₀) act on ℓ²(G₀), with trace τ as in §2.5, and write

u_a := λ₍_(a,e)₎, ℓ_γ := λ₍₀_(,γ)₎ (a ∈ A, γ ∈ H).

(From here through the end of §8, the symbol u_a refers to these group-von-Neumann-algebra unitaries; the Weyl operators u_v of §§4–6.4 enter §§6.5–8 only through the functions w_γ⁽^f⁾ ∈ L∞(X). The Weyl operators reappear, with their original meaning, in §9, which is independent of §§6.5–8.) From the group law of G₀ = A ⋊ H: u_au_b = u_a₊_b, ℓ_γℓ_γ′ = ℓ_(γγ)′, ℓ_γu_aℓ∗_γ = u_ˆ_(γa), λ₍_(a,γ)₎ = u_aℓ_γ, and τ(u_aℓ_γ) = δ₍_(a,γ)₎,₍₀_(,e)₎.

Under the unitary ℓ²(G₀) ∼= ℓ²(A)⊗ℓ²(H), δ₍_(a,γ)₎ �→ δ_a⊗δ_γ, one computes from (a, e)(b, γ′) = (a + b, γ′) and (0, γ)(b, γ′) = (ˆγb, γγ′):

u_a = S_a ⊗ 1, ℓ_γ = T_γ ⊗ λ^H

_γ, where S_aδ_b = δ_a₊_b, T_γδ_b = δ_ˆ_(γb), λ^H

_γ δ_γ′ = δ_(γγ)′. (6.5)

**Lemma 6.6.** (i) N := {u_a: a ∈ A}′′ = {S_a}′′ ⊗ 1 (as sets of operators on ℓ²(A) ⊗ ℓ²(H)), and there is a normal unital ∗-isomorphism

- (ii) For every γ ∈ H and F ∈ L∞(X): ℓ_γ ȷ(F) ℓ∗_γ = ȷ(^γF).

F ∈U(L∞(X)), ȷ(F) ∈U(N) ⊆U(M).

- dµ.
- (iii) N is abelian, and for ȷ: L∞(X) →N, ȷ(e_a) = u_a, τ ◦ ȷ =

Proof. (i) Apply Lemma 2.3 to Y = A on ℓ²(A) with the representation S and the vector δ₀: ⟨S_aδ₀, δ₀⟩ = δ_(a,)₀ and {S_aδ₀} = {δ_a} is total; this gives a normal iso j₀: L∞(X) →{S_a}′′, j₀(e_a) = S_a, with ⟨j₀(F)δ₀, δ₀⟩ = Fdµ. Next, {S_a ⊗ 1}′′ = {S_a}′′ ⊗ 1: the inclusion ⊇ holds because for x ∈{S_a}′′, by Kaplansky [SF] there is a bounded net x_i ∈ span{S_a} with x_i → x σ-strongly, and then x_i ⊗ 1 → x ⊗ 1 σ-strongly with x_i ⊗ 1 ∈ span{u_a}; the inclusion ⊆: every

T ∈{S_a}′ gives T ⊗ 1 ∈{S_a ⊗ 1}′, so any y ∈{S_a ⊗ 1}′′ commutes with {T ⊗ 1} and with 1⊗B(ℓ²H) (as each S_a⊗1 does); the commutant of 1⊗B(ℓ²H) is B(ℓ²A)⊗1 (matrix-coefficient computation over an orthonormal basis of ℓ²H: writing y as an H × H matrix of operators on ℓ²A, commutation with all 1⊗e_(γγ)′ forces y diagonal with constant diagonal), so y = x⊗1 with x commuting with every T ∈{S_a}′, i.e. x ∈{S_a}′′. Define ȷ(F) := j₀(F)⊗1; then ȷ(e_a) = u_a and τ(ȷ(F)) = ⟨(j₀(F) ⊗ 1)δ₍₀_(,e)₎, δ₍₀_(,e)₎⟩ = ⟨j₀(F)δ₀, δ₀⟩ = Fdµ; ȷ is normal (j₀ is, and x �→ x ⊗ 1 is a normal isomorphism onto its image). (ii) Both sides are normal unital ∗-homomorphisms L∞(X) → B(ℓ²G₀); on generators, ℓ_γȷ(e_a)ℓ∗_γ = ℓ_γu_aℓ∗_γ = u_ˆ_(γa) = ȷ(e_ˆ_(γa)) = ȷ(^γe_a). Apply Lemma 2.4. (iii) Clear.

□

**Theorem 6.7.** For every f ∈ R, the map

```
                                                   ( )
π_f : G_f →U(M), π_f(a, γ) := u_a W ⁽^f⁾ ℓ_γ, W ⁽^f⁾ := ȷ w⁽^f⁾ , γ γ γ
```

is a group homomorphism with τ(π_f(a, γ)) = δ₍_(a,γ)₎,₍₀_(,e)₎ and π_f(G_f)′′ = M. Consequently (Lemma 2.7) there is a trace-preserving ∗-isomorphism

```
       ∼
L(G_f) ⁼ −−→ L(G₀) = M, λ₍_(a,γ)₎ �→ π_f(a, γ).
```

Proof. Homomorphism. Using (6.5)-relations, Lemma 6.6(ii), commutativity of N, and the ȷ-image of (6.4):

π_f(a, γ) π_f(b, γ′) = u_aW ⁽^f⁾ ℓ_γ u_bW ⁽^f⁾

_γ_′ ℓ_γ′ = u_a W (^f⁾ u_ˆ_(γb) ȷ(^γw⁽^f⁾

_γ_′) ℓ_γℓ_γ′ = u_a_(+ˆ)_(γb) ȷ w⁽^f⁾ _γ′ _γ ·^γw⁽^f⁾ ℓ_(γγ)′

γ

γ

= u_a_(+ˆ)_(γb) ȷ _e_f_d₍_(γ,γ)′₎ ȷ w⁽^f⁾ _ℓ_(γγ)′ ₌_u_a_(+ˆ)_(γb)₊_f_d₍_(γ,γ)′₎ _W ₍_f₎

_(γγ)_′ ℓ_(γγ)′ = π_f (a, γ)(b, γ′),

γγ′

where (a, γ)(b, γ′) = (a + ˆγb + f**d**(γ, γ′), γγ′) is the G_f-law and we used ȷ(e_c) = u_c. Also π_f(0, e) = W ⁽^f⁾ = ȷ(1) = 1. Since each π_f(a, γ) is unitary, π_f is a homomorphism into U(M)

e

(u_a, ℓ_γ ∈ M and W ⁽^f⁾ ∈N ⊆ M).

γ

Trace. For γ̸ = e: y := u_aW ⁽^f⁾ ∈N = {S_b ⊗ 1}′′. By Kaplansky [SF] there is a bounded net y_i ∈ span{u_b: b ∈ A} with y_i → y σ-weakly. Then

γ

```
 (          )
τ π_f(a, γ) = ⟨y ℓ_γδ₍₀_(,e)₎, δ₍₀_(,e)₎⟩ = ⟨y δ₍₀_(,γ)₎, δ₍₀_(,e)₎⟩ = lim⟨y_iδ₍₀_(,γ)₎, δ₍₀_(,e)₎⟩ = 0,
                                                           i
```

because ⟨u_bδ₍₀_(,γ)₎, δ₍₀_(,e)₎⟩ = ⟨δ₍_(b,γ)₎, δ₍₀_(,e)₎⟩ = 0 for every b when γ̸ = e. For γ = e: w_e⁽^f⁾ = 1, so τ(π_f(a, e)) = τ(u_a) = δ_(a,)₀.

Generation. π_f(a, e) = u_a, so π_f(G_f)′′ ⊇{u_a}′′ = N = ȷ(L∞(X)); in particular (W ⁽^f⁾)⁻¹ ∈

γ

π_f(G_f)′′, whence ℓ_γ = (W ⁽^f⁾)⁻¹ π_f(0, γ) ∈ π_f(G_f)′′ for every γ. But {u_a, ℓ_γ} generate {λ₍_(a,γ)₎ =

γ

u_aℓ_γ}, hence M. So π_f(G_f)′′ = M.

Lemma 2.7 (applied with G₀, Λ = G_f, π = π_f) finishes the proof.

□

**Remark.** One untwisting family (w_γ) serves all f ∈ R simultaneously through Ξ_f; every identity above holds exactly in U(L∞(X)) and U(M).

7. All G_f are ICC

Recall the symmetric shears: for symmetric matrices b, c ∈ Sym_g (over any commutative ring of characteristic 2 under consideration),

```
     ( )            ( )
      1 b            1 0
x_b :=     , y_c :=
```

(block form, acting on columns (v₁, v₂)^T).

0 1 c 1

**Lemma 7.1.** For b, c ∈ M_g: x_b ∈ Sp₂_g iff b is symmetric, and y_c ∈ Sp₂_g iff c is symmetric. In particular x_b, y_c ∈ H for b, c ∈ Sym_g(R).

Proof. ω(x_bv, x_bw) = ⟨v₁+bv₂, w₂⟩+⟨v₂, w₁+bw₂⟩ = ω(v, w)+⟨bv₂, w₂⟩+⟨v₂, bw₂⟩ = ω(v, w)+ ⟨(b + b^T)v₂, w₂⟩, which vanishes identically iff b + b^T = 0, i.e. (characteristic 2) b = b^T. The computation for y_c is symmetric.

□

**Proposition 7.2.** (i) For every γ ∈ H ∖ {e}, the subgroup (1 + ˆγ)A = {a + ˆγa: a ∈ A} of A is infinite. (ii) Every orbit of the diagonal H-action on A ∖ {0} is infinite.

Proof. (i) 1+ˆγ is an R-linear endomorphism of A (the R-action commutes with ˆγ). If its image were {0} then ˆγ = id_A, so γ would fix S = R²^g pointwise, i.e. γ = e — excluded. A nonzero R-submodule of the torsion-free R-module A contains a nonzero cyclic submodule Rx ∼= R, which is infinite. (ii) Let 0̸ = a = (n, n′) ∈ A = S ⊕ S. Since the action is diagonal, it suffices to treat the case n = (n₁, n₂)̸ = 0 (if n = 0 then n′̸ = 0 and the identical argument applies to the second summand). If n₁̸ = 0, pick α with (n₁)_α̸ = 0 and consider γ_u := y_(uE)_(αα) ∈ H, u ∈ R: then γ_un = (n₁, n₂ + u(n₁)_αe_α), and these vectors are pairwise distinct as u ranges over the infinite ring R (their second components differ, since (n₁)_α̸ = 0 and R is a domain). Hence the vectors ˆγ_ua = (γ_un, γ_un′) are pairwise distinct, and the orbit of a is infinite. If n₁ = 0 then n₂̸ = 0; use x_(uE)_(αα) with (n₂)_α̸ = 0 instead, which moves n to (n₁ + u(n₂)_αe_α, n₂).

□

**Proposition 7.3.** For every f ∈ R, the group G_f is a countably infinite ICC group. In particular (Lemma 2.6) M := L(G₀) is a II₁ factor.

Proof. G_f is countable and infinite. Let h ∈ G_f ∖{(0, e)}. Case h = (a, e), a̸ = 0: by (2.1), the conjugacy class of h contains {(ˆγa, e): γ ∈ H}, infinite by Proposition 7.2(ii). Case h = (a, γ), γ̸ = e: since A has exponent 2 and the cocycle f**d** is normalized, (b, e)⁻¹ = (b, e) for b ∈ A, and

(b, e)(a, γ)(b, e)⁻¹ = (b + a, γ)(b, e) = b + a + ˆγb + f**d**(γ, e), γ = a + (1 + ˆγ)b, γ.

As b ranges over A, this set is infinite by Proposition 7.2(i).

□

8. Property (T)

**8.1 Uniformity and assembly. Lemma 8.1 (uniformity).** Let G be lcsc, N ⊴ G closed, and suppose (G, N) has relative property (T). Then for every ε > 0 there are a compact Q ⊂ G and δ > 0 with the following property: in every strongly continuous unitary representation (π, H) of G, every (Q, δ)-invariant unit vector ξ satisfies ∥ξ − Pξ∥≤ ε, where P is the orthogonal projection onto the space H^N of N-invariant vectors.

Proof. First, H^N is G-invariant: for ξ ∈H^N, g ∈ G, n ∈ N: π(n)π(g)ξ = π(g)π(g⁻¹ng)ξ = π(g)ξ since g⁻¹ng ∈ N. Hence (H^N)⊥ is G-invariant and P ∈ π(G)′.

Suppose the conclusion fails for some ε₀ > 0. Take an exhaustion Q₁ ⊆ Q₂ ⊆· · · of G as in Lemma 2.2(i). For each n there are then a strongly continuous representation (π_n, H_n) and a (Q_n, ¹_n)-invariant unit vector ξ_n with ∥ξ_n−P_nξ_n∥ > ε₀. Put η_n := (1−P_n)ξ_n, so ∥η_n∥ > ε₀, and let ζ_n := η_n/∥η_n∥, a unit vector in the subrepresentation π⊥ _n of π_n on (H^N _n )⊥ — a representation with no nonzero N-invariant vectors (an N-invariant vector there lies in H^N _n )⊥ = 0).

_n ∩ (H^N

Since 1 − P_n ∈ π_n(G)′, for g ∈ Q_n:

```
∥π_n(g)ζ_n − ζ_n∥ = ∥(1 − P_n)(π_n(g)ξ_n − ξ_n)∥ ≤ 1/n
                                               .
                          ∥η_n∥             ε₀
```

The direct sum π⊥ := ⨁_n π⊥ _n is a strongly continuous unitary representation of G with no nonzero N-invariant vector (each component would be one). But it has a.i.v.: given a compact Q and ε > 0, choose n with Q ⊆ Q_n (Lemma 2.2(i)) and 1/(nε₀) ≤ ε; then the vector ζ_n, viewed in the direct sum, is (Q, ε)-invariant. This contradicts relative property (T) of (G, N). □

**Lemma 8.2 (assembly).** Let G be lcsc and N ≤ G a closed subgroup such that N = N₁N₂ · · · N_r (every element of N is a product n₁ · · · n_r with n_i ∈ N_i), where each N_i is a closed subgroup of G admitting a closed subgroup Σ_i ≤ G with N_i ⊴ Σ_i and (Σ_i, N_i) having relative property (T). Then (G, N) has relative property (T).

Proof. Let (π, H) be a strongly continuous representation of G with a.i.v. Set ε := ¹₈_r and, for each i, apply Lemma 8.1 to the lcsc group Σ_i (closed subgroups of lcsc groups are lcsc) with its closed normal subgroup N_i, obtaining (Q_i, δ_i) with Q_i ⊂ Σ_i ⊆ G compact. Choose a unit

(⋃_r

vector ξ ∈H which is _i₌₁ Q_i, min_i δ_i -invariant. For each i, the restriction π|_Σ_i is strongly continuous and ξ is (Q_i, δ_i)-invariant for it, so by the choice of (Q_i, δ_i) there is an N_i-invariant vector η_i (namely P_iξ) with ∥ξ − η_i∥≤ ε. Hence for every n_i ∈ N_i:

∥π(n_i)ξ − ξ∥≤∥π(n_i)(ξ − η_i)∥ + ∥π(n_i)η_i − η_i∥ + ∥η_i − ξ∥≤ 2ε.

For n = n₁ · · · n_r ∈ N, telescoping:

```
              ∑ r                               r
                               (          )∥∥ = ∑
∥π(n)ξ − ξ∥≤ ∥∥π(n₁ · · · n_i₋₁) π(n_i)ξ − ξ       ∥π(n_i)ξ − ξ∥≤ 2rε = ¹₄.
              i=1                              i=1
```

Let B := π(N)ξ: a nonempty bounded subset of H (contained in the unit sphere) with π(n)B = B for every n ∈ N. By Lemma 2.1 its circumcenter c₀ is fixed by every π(n), n ∈ N, and ∥c₀ − ξ∥≤ r(ξ) = sup_b_∈_B ∥ξ − b∥≤ ¹₄, so c₀̸ = 0: a nonzero N-invariant vector.

□

**Lemma 8.3 ((T) from relative (T) and the quotient).** Let G be lcsc and N ⊴ G closed. If (G, N) has relative property (T) and G/N has property (T), then G has property (T).

Proof. Let (π, H) be a strongly continuous representation of G with a.i.v.; we must produce a nonzero G-invariant vector. Split H = H^N ⊕ (H^N)⊥, a G-invariant decomposition with P ∈ π(G)′ the projection onto H^N (proof of Lemma 8.1). The subrepresentation π⊥ on (H^N)⊥ has no nonzero N-invariant vectors, so by relative property (T) it does not have a.i.v.: there are a compact Q₀ ⊂ G and δ₀ ∈ (0, 1] such that no unit vector of (H^N)⊥ is (Q₀, δ₀)-invariant for π⊥.

Claim: the representation π^N of G on H^N has a.i.v. Let Q′ ⊂ G be compact and ε′ > 0; we may assume ε′ ≤ 1. Put δ := ¹₄ min(δ₀, ε′) and choose a unit vector ξ which is (Q₀ ∪ Q′, δ)- invariant for π; write ξ = η ⊕ ζ with η = Pξ. If ∥ζ∥ > δ/δ₀, then ζ/∥ζ∥ would be a unit vector of (H^N)⊥ with ∥π⊥(g) ^ζ ^ζ

_∥_ζ_∥ − _∥_ζ_∥∥≤∥π(g)ξ −ξ∥/∥ζ∥≤ δ/∥ζ∥ < δ₀ for g ∈ Q₀ (using P ∈ π(G)′)

- impossible. So ∥ζ∥≤ δ/δ₀ ≤ ¹₄ and ∥η∥² = 1−∥ζ∥² ≥ ¹⁵

₁₆, in particular ∥η∥≥ ¹₂. For g ∈ Q′:

```
              _η ∥∥∥ = ∥P(π(g)ξ − ξ)∥ δ
∥∥∥π^N(g) ^η _∥_η_∥ − _∥_η_∥         ≤ 1/2 = 2δ ≤ ε′.
                           ∥η∥
```

This proves the claim.

Since N acts trivially on H^N, π^N factors through a unitary representation ˙π of G/N, which is strongly continuous: for fixed ξ ∈H^N the map G →H, g �→ π^N(g)ξ, is continuous and constant on cosets of N, and the quotient map p is open (Lemma 2.2(ii)), so the factored map gN �→ ˙π(gN)ξ is continuous (p open and continuous implies that a function on G/N is continuous iff its pullback is). Moreover ˙π has a.i.v.: every compact ˙Q ⊂ G/N is p(Q) for some compact Q ⊂ G (Lemma 2.2(ii)), and a (Q, ε)-invariant unit vector for π^N is ( ˙Q, ε)- invariant for ˙π. By property (T) of G/N there is a nonzero ˙π(G/N)-invariant vector in H^N; it is π(G)-invariant.

□

### 8.2 The ambient group G and its property (T). Let

L := Sp₂_g(k_∞), V := k⁴^g

_∞ = V_∞ ⊕ V_∞ (diagonal L-action), G := V ⋊ L, with the product topology on V ×L and multiplication (v, l)(w, m) = (v +lw, lm). Here L is a closed subset of the second countable locally compact space M₂_g(k_∞) (cut out by the polynomial equations γ^TJγ = J) and a topological group (multiplication is polynomial; inversion γ⁻¹ = J⁻¹γ^TJ is polynomial), hence lcsc; and G is lcsc (k_∞ is second countable, products preserve this; the action map L × V → V is polynomial, hence continuous).

Let ε₁,..., ε_g, φ₁,..., φ_g be the standard basis of V_∞ = k^g_∞ ⊕k^g_∞ (ε_i := (e_i, 0), φ_i := (0, e_i)), so that ω(ε_i, φ_j) = δ_(ij) and ω(ε_i, ε_j) = ω(φ_i, φ_j) = 0: a hyperbolic (symplectic) basis, and V_∞ = ⨁^g_i₌₁ P_i with P_i := k_∞ε_i ⊕ k_∞φ_i.

For each i let SL⁽^i⁾ ≤ GL₂_g(k_∞) be the copy of SL₂(k_∞) acting on P_i in the basis (ε_i, φ_i)

2

and trivially on ⨁_j_̸₌_i P_j. These matrices are symplectic: write V_∞ = P_i ⊕ P_i ⊥^ω with P ⊥^ω =

i

_j_̸₌_i P_j; a map T preserving P_i and fixing P_i ⊥^ω pointwise satisfies ω(Tv, Tw) = ω(v, w) whenever v, w lie in different summands (both sides vanish: ω(P_i, P_i ⊥^ω) = 0 and TP_i = P_i) or both in P ⊥^ω (where T = id); and on the plane P_i a linear map preserves the nondegenerate alternating form ω|_P_i iff its determinant is 1 (for 2 × 2 matrices, ω(Tv, Tw) = det T · ω(v, w)).

i

So SL⁽^i⁾ ≤ L, and it is closed in L (cut out by the linear conditions fixing the complement and preserving P_i, together with det = 1 on the P_i-block). For j ∈{1, 2} let P_i ⁽^j⁾ ≤ V be the copy of P_i in the j-th summand of V = V_∞ ⊕ V_∞, and set

2

Σ⁽^j⁾ := SL⁽^i⁾ _i i ₂ ⋉P (^j⁾ ≤ G,

i.e. the closed subgroup P ⁽^j⁾ ⋊ SL⁽^i⁾ = {(v, l): v ∈ P ⁽^j⁾, l ∈ SL⁽^i⁾

₂ } (a subgroup because SL⁽^i⁾

2

2 i i

preserves P ⁽^j⁾; closed as a product of closed sets in V × L). The map

```
i
                               (       ) ( i
   SL₂(k_∞) ⋉ k²_∞ −→ Σ⁽^j⁾ _i , (x, y), T �→ xε⁽^j⁾ + yφ⁽^j⁾ _i , T (^i⁾)
```

(where T ⁽^i⁾ ∈ SL⁽^i⁾ is T in the basis (ε_i, φ_i), and ε⁽^j⁾ _i _i, φ⁽^j⁾ are the copies in leg j) is an isomor-

2

phism of topological groups carrying k²_∞ onto P (^j⁾: it is a homeomorphism by construction, and a homomorphism because the SL⁽^i⁾

i

₂ -action on P (^j⁾ is the standard action in the chosen basis. Thus by [BHV-SL2] and invariance of relative property (T) under isomorphism of pairs (§2.2), each pair (Σ⁽^j⁾ _i _i, P (^j⁾) has relative property (T).

i

**Proposition 8.4.** G has property (T).

Proof. The 2g closed subgroups P _i⁽^j⁾ ≤ V ≤ G (1 ≤ i ≤ g, j ∈{1, 2}) satisfy: V is their setwise product in any fixed order, each element of V being the sum of its components in the decomposition V = ⨁^(i,j) ^P⁽^j⁾ — a product of r = 2g elements. Each P ⁽^j⁾ is normal in the closed subgroup Σ⁽^j⁾ _i, and (Σ⁽^j⁾ _i _i, P (^j⁾) has relative property (T) as just shown. By Lemma 8.2, (G, V) has relative property (T). The quotient G/V is topologically isomorphic to L (the map (v, l) �→ l is a continuous open surjective homomorphism with kernel V ), and L = Sp₂_g(k_∞) has property (T) by [BHV-HR] (g ≥ 2, k_∞ a local field). By Lemma 8.3, G has property (T). □

i i

**8.3** G₀ **is a lattice in** G. The subgroup A = R⁴^g is discrete in V (coordinatewise: R is discrete in k_∞, §3), and D₀ := m⁴^g is a compact exact fundamental domain for A in V: every v ∈ V decomposes uniquely as v = δ + w with δ ∈ A, w ∈ D₀ (the splitting k_∞ = R ⊕ m, coordinatewise); also Haar(D₀) = 1. The subgroup H is discrete in L: if γ ∈ H, the neighborhood {l ∈ L: l − γ ∈ M₂_g(m)} meets M₂_g(R) ⊇ H only in γ (two matrices over R differing by a matrix over m are equal, since R ∩ m = 0). Hence G₀ = A ⋊ H is a discrete subgroup of G: as a subset of V × L it is the product A × H of two discrete subsets, which is discrete in the product topology — and the topology of G is the product topology. By Lemma 2.2(iii), G₀ is closed in G and the quotient G/G₀ is a locally compact Hausdorff second countable space. By [HB] (applied to G = Sp₂_g) there is an L-invariant Borel probability measure ν on L/H. We record that supp ν = L/H, i.e. every nonempty open subset of L/H has positive ν-measure. Indeed, fix a countable base {B_i} of the second countable space L/H and let N be the union of those B_i with ν(B_i) = 0: then ν(N) = 0 (countable subadditivity), N contains every open null set, and supp ν := (L/H) ∖ N is closed and nonempty (ν̸ = 0). For l ∈ L, left translation by l is a homeomorphism preserving ν, so it maps open null sets to open null sets; hence it preserves N and supp ν. Thus supp ν is a nonempty closed L-invariant subset of the transitive L-space L/H, so it is everything.

**Lemma 8.5 (two-domain identity).** Let h: V → C be Borel, A-periodic (h(v + δ) = h(v) for δ ∈ A), and either nonnegative or bounded. Then for any two Borel exact fundamental domains F, F ′ of A in V of finite Haar measure, _F h = _F _′ h (both integrals being defined, and absolutely convergent in the bounded case).

Proof. The sets F ∩ (F ′ + δ), δ ∈ A, are pairwise disjoint Borel sets with union F (existence and uniqueness of the decomposition v = δ + w′, w′ ∈ F ′, for v ∈ F), and likewise the sets (F − δ) ∩ F ′ partition F ′. By translation invariance of Haar measure and A-periodicity of h,

```
∫           ∫                       ∫                            ∫              ∫
        ∑                       ∑                            ∑
   h =                h(v) dv =               h(w + δ) dw =                h = h.
 F           F∩(F ′+δ)               (F−δ)∩F ′                    (F−δ)∩F ′      F ′
        δ∈A                     δ∈A                          δ∈A
```

For h ≥ 0 all terms are defined in [0, ∞] and the interchanges are countable additivity. For bounded h, apply the same computation to |h| first to see absolute convergence (∑_δ _F_∩₍_F _′₊_δ₎ |h| ≤ ∥h∥_∞ Haar(F) < ∞), then to h.

□

**Lemma 8.6.** G₀ is a lattice in G: the quotient G/G₀ carries a nonzero finite G-invariant Radon measure.

Proof. For F ∈ C_c(G/G₀) define

```
        ∫
            (        )
φ_F (l) := F (lv, l) G₀ dv (l ∈ L).
         D₀
```

The map (l, v) �→ F((lv, l)G₀) is continuous (composition of the continuous maps (l, v) �→ (lv, l), the open continuous projection G → G/G₀, and F), so by compactness of D₀ and uniform continuity on compacta, φ_F is continuous; and |φ_F (l)| ≤∥F∥_∞ Haar(D₀) = ∥F∥_∞. For fixed l, the function v �→ F((lv, l)G₀) is A-periodic: (l(v + δ), l) = (lv, l)(δ, e) and (δ, e) ∈ G₀.

Right H-invariance. For λ ∈ H: (lλv, lλ) = (lλv, l)(0, λ) with (0, λ) ∈ G₀, so F((lλv, lλ)G₀) = F((lλv, l)G₀); substituting v′ = λv (Haar-preserving, Lemma 3.3) gives

```
        ∫                  ∫
             (        )          (       )
φ_F (lλ) = F (lλv, l)G₀ dv = F (lv′, l)G₀ dv′.
         D₀                 λD₀
```

Now λD₀ is again a Borel exact fundamental domain for A (λ is a bijection of V with λA = A, so v ∈ λδ + λD₀ uniquely, and λA = A reindexes), of measure 1; by Lemma 8.5 (bounded case) the last integral equals φ_F (l). Hence φ_F descends to a continuous function ˙φ_F on L/H (L → L/H is open).

Compact support. supp F is a compact subset of G/G₀, hence (Lemma 2.2(iii)) the image of a compact K ⊂ G; enlarging K, we may take K = K_V ×K_L with K_V ⊂ V, K_L ⊂ L compact. If φ_F (l)̸ = 0 then (lv, l)G₀ ∈ supp F for some v ∈ D₀, so (lv, l) = (k_V, k_L)(δ, h) for some k_V ∈ K_V, k_L ∈ K_L, (δ, h) ∈ G₀; comparing second coordinates, l = k_Lh, i.e. lH ∈{kH: k ∈ K_L}, a compact subset of L/H (continuous image of K_L). So ˙φ_F ∈ C_c(L/H).

The functional and its measure. Define I(F) := _(L/H) ˙φ_F dν — defined since ˙φ_F ∈ C_c, with |I(F)| ≤∥F∥_∞ since ν is a probability measure. I is linear and positive (F ≥ 0 ⇒ φ_F ≥ 0). By the Riesz–Markov theorem [SF] on the locally compact Hausdorff second countable space G/G₀, there is a Radon measure m with I(F) = F dm; and m(G/G₀) = sup{I(F): F ∈ C_c, 0 ≤ F ≤ 1} ≤ 1 < ∞.

G-invariance. Fix g₀ = (v₀, l₀) ∈ G; note (v₀, l₀)⁻¹ = (l⁻¹ ₀ ), since (v₀, l₀)(l⁻¹ ₀) =

₀ v₀, l⁻¹

₀ v₀, l⁻¹ (v₀ + v₀, e) = (0, e) in characteristic 2. Then

```
           (                 ) (                      )
g⁻¹ ₀ (lv, l) = l⁻¹ ₀ lv, l⁻¹ ₀ v₀ + l⁻¹ ₀ l = (l⁻¹ ₀ l)(v + l⁻¹v₀), l⁻¹ ₀ l ,
```

so, substituting w := v + l⁻¹v₀ (a Haar-preserving translation),

```
           ∫                   ∫
               (          )             (              )
_φ_F₍_g⁻¹_·₎(l) = F g⁻¹ ₀ (lv, l)G₀ dv = F ((l⁻¹ ₀ l)G₀ ₀ l)w, l⁻¹ dw.
    0
            D₀                  D₀+l⁻¹v₀
```

The integrand is a bounded A-periodic Borel function of w (as before), and D₀ + l⁻¹v₀ is a Borel exact fundamental domain of A (a translate of one); by Lemma 8.5 the integral equals the one over D₀, which is φ_F (l⁻¹

₀ l). Hence ˙φ_F₍_g−1_·₎(lH) = ˙φ_F (l⁻¹

₀ lH) and, by L-invariance of ν,

0

I(F(g⁻¹

₀ ·)) = I(F). By uniqueness in Riesz–Markov, g₀·m = m: the measure m is G-invariant. Nontriviality. Fix any x₀ = (v₀, l₀)G₀ ∈ G/G₀ and choose F ∈ C_c(G/G₀), F ≥ 0, F(x₀) = 1

(Urysohn on the locally compact Hausdorff space). Write l⁻¹

₀ v₀ = δ + v∗ with δ ∈ A, v∗ ∈ D₀.

Then

(l₀v∗, l₀) G₀ ∋ (l₀v∗, l₀)(δ, e) = (l₀v∗ + l₀δ, l₀) = (l₀(l⁻¹ ₀ v₀), l₀) = (v₀, l₀),

so (l₀v∗, l₀)G₀ = x₀ and the integrand of φ_F (l₀) equals 1 at v = v∗; by continuity, φ_F (l₀) > 0. Hence ˙φ_F > 0 on a nonempty open subset of L/H, and since supp ν = L/H, I(F) > 0. So m̸ = 0, and G₀ is a lattice in G.

□

**8.4 Property (T) for every** G_f**. Theorem 8.7.** (i) G₀ has property (T). (ii) M = L(G₀) is a II₁ factor with property (T) in the sense of Connes–Jones. (iii) For every f ∈ R, the group G_f has property (T). (iv) Every countable discrete group with property (T), in particular every G_f, is finitely generated.

Proof. (i) G₀ is a lattice in G (Lemma 8.6), and G has property (T) (Proposition 8.4); by [BHV-Lat], G₀ has property (T). (ii) G₀ is ICC (Proposition 7.3), so M is a II₁ factor (Lemma 2.6), and M = L(G₀) has property (T) by the forward direction of [CJ]. (iii) Fix f. The group G_f is ICC (Proposition 7.3), so L(G_f) is a II₁ factor, and L(G_f) ∼= M by Theorem 6.7. Property (T) in the sense of Connes–Jones is an invariant of the abstract ∗-isomorphism class of a II₁ factor: we recall that a II₁ factor N has property (T) if there are a finite set F ⊂ N and ε > 0 such that every Hilbert N-N-bimodule containing a unit vector ξ with ∥xξ −ξx∥≤ ε for all x ∈ F contains a nonzero central vector (xη = ηx for all x ∈ N); bimodules transport along any ∗-isomorphism, so the notion is invariant. Hence L(G_f) has property (T), and by the converse direction of [CJ], G_f has property (T). (iv) Let G be countable discrete with (T), and write G = ⋃_n F_n with finite sets F₁ ⊆ F₂ ⊆· · ·, e ∈ F₁; let G_n := ⟨F_n⟩. The unitary representation ⨁ _n ℓ²(G/G_n) (quasi-regular representations) has a.i.v.: for finite Q ⊂ G and any ε, pick n with Q ⊆ F_n; the vector δ_(eG)_n ∈ ℓ²(G/G_n) is fixed by every g ∈ Q (as gG_n = G_n). By property (T) there is a nonzero invariant vector, hence some ℓ²(G/G_n) contains a nonzero G-invariant vector ξ. Invariance means ξ is constant on the G-orbits in G/G_n; the action is transitive, so ξ is a nonzero constant function, which lies in ℓ² only if [G: G_n] < ∞. Choosing coset representatives t₁,..., t_k of G_n in G, we get G = ⋃_i t_iG_n = ⟨F_n ∪{t₁,..., t_k}⟩: G is

finitely generated.

9. Faithfulness of the ladder: Ann_R(κ) = 0 □

Throughout this section fix α ∈{1,..., g} and let E := E_(αα) ∈ Sym_g(R) be the corresponding diagonal matrix unit. For u ∈ R define

```
                              (                 ) (                   )
ν_u := y_(uE) ∈ H, ν_u(v₁, v₂) = v₁, u(v₁)_αe_α + v₂  v = (v₁, v₂) ∈ V_∞ ;
```

ν_u is symplectic by Lemma 7.1 (uE is symmetric). Clearly ν_uν_u′ = ν_u₊_u′, and u �→ ν_u is injective (ν_u(e_α, 0) = (e_α, ue_α) determines u). Thus

N_α := {ν_u: u ∈ R} ≤ H, N_α ∼= (R, +),

an infinite elementary abelian 2-group (ν²_u = ν₂_u = ν₀ = e).

**9.1 An explicit normalized family over** N_α. For u ∈ R define b_u: k_∞ × k_∞ →{±1}, b_u(y, z) := ψ(uyz): a continuous, symmetric, {±1}-valued bicharacter of k_∞. It is trivial on R × R (for y, z ∈ R, uyz ∈ R ⊆ ker ψ), so the constant function 1 is a second-degree character for b_u|_R_×_R. For u̸ = 0 set N_u := ⌈(deg u + 2)/2⌉≥ 1 and C₀ := B₋_N_u; then for y, z ∈ C₀ we have uyz ∈ t^(deg)^u⁻²^N^uO ⊆ t⁻²O ⊆ ker ψ (as deg u − 2N_u ≤−2), so b_u|_C₀_×_C₀ ≡ 1; and R ∩ C₀ = 0 since N_u ≥ 1. By Lemma 5.1 (with U = k_∞, B = R, h_B ≡ 1) choose, once and for all for each u ∈ R ∖ {0}, a second-degree character

h_u: k_∞ → µ₄, h_u(y + z) = h_u(y) h_u(z) ψ(uyz), h_u|_R ≡ 1,

and set h₀ := 1 (a second-degree character for b₀ ≡ 1, trivial on R). Define

f_u(x) := h_u(x_α) (x ∈ k^g_∞), V ′′

_ν_u := m_f_u (multiplication by f_u on H),

a unitary (f_u is continuous with |f_u| ≡ 1); note V ′′

```
          _ν₀ = 1.
(     ν_u)
```

**Lemma 9.1.** For every u ∈ R, the pair c_u, V ′′, where c_u(v) := h_u(s) ψ(us²) with s := (v₁)_α, is a normalized intertwining pair for ν_u (in the sense of §5.2–5.3).

Proof. Let ξ ∈H and v = (v₁, v₂), s = (v₁)_α. Using (4.1) and m∗_f_u = m_f_u:

```
(             )
 mf_u uv m∗_f_u ξ (x) = f_u(x) ψ(⟨x + v₁, v₂⟩) f_u(x + v₁) ξ(x + v₁).
```

By the second-degree identity, h_u(x_α + s) = h_u(x_α)h_u(s)ψ(ux_αs), so

f_u(x) f_u(x + v₁) = h_u(x_α) h_u(x_α) h_u(s) ψ(ux_αs) = h_u(s) ψ(ux_αs)

(ψ is {±1}-valued, so ψ(·) = ψ(·)). On the other hand ν_uv = (v₁, use_α + v₂), so by (4.1)

```
               (                  )              (          )
(u_ν_u_vξ)(x) = ψ ⟨x + v₁, use_α + v₂⟩ ξ(x + v₁) = ψ us(x_α + s) ψ(⟨x + v₁, v₂⟩) ξ(x + v₁).
                                                          (           )
```

Comparing the two displays: with χ_(u,v)(x) := h_u(s) ψ(ux_αs) ψ us(x_α + s) (a function of x), we get m_f_u u_v m∗_f_u = m_χ_(u,v) u_ν_u_v; and the x-dependent factors cancel,

χ_(u,v)(x) = h_u(s) ψ(ux_αs) ψ(usx_α) ψ(us²) = h_u(s) ψ(us²) (x ∈ k^g_∞), using ψ(·) = ψ(·) and ψ(ux_αs)ψ(usx_α) = 1. So m_f_uu_vm∗_f_u is the constant c_u(v) = h_u(s)ψ(us²) times u_ν_u_v. The function c_u is continuous (h_u, ψ and v �→ (v₁)_α are), so (c_u, V ′′ _ν_u) is an intertwining pair for ν_u. It is normalized: for n ∈ S we have s = (n₁)_α ∈ R, so h_u(s) = 1 and us² ∈ R ⊆ ker ψ, giving c_u(n) = 1, i.e. V ′′ _ν_u = u_ν_u_n.

□

ν_uunV ′′ ∗

**Lemma 9.2.** For u, u′ ∈ R put g_(u,u)′ := h_u h_u′ h_u₊_u′: k_∞ → T. Then: (i) g_(u,u)′ is a continuous character of k_∞, trivial on R; hence there is a unique ρ(u, u′) ∈ R with g_(u,u)′ = ψ ρ(u, u′) ·.

- (ii) ρ is symmetric with ρ(u, 0) = ρ(0, u) = 0, and

```
                                               (               )
  ν_u V ′′
V ′′ _ν_u_′ ₌_u_D₍_(u,u)′₎ _V _(′′) _ν_u₊_u_′ , D(u, u′) := 0, ρ(u, u′) e_α ∈ S = R^g ⊕ R^g.
```

- (iii) D is a normalized cocycle in Z²(N_α, S) and

res^H

_N_α κ = [D] ∈ H²(N_α, S).

Proof. (i) For y, z ∈ k_∞, using the second-degree identity for each of h_u, h_u′, h_u₊_u′ and ψ(·) = ψ(·):

g_(u,u)′(y+z) = h_u(y)h_u(z)ψ(uyz)·h_u′(y)h_u′(z)ψ(u′yz)·h_u₊_u′(y) h_u₊_u′(z) ψ (u+u′)yz = g_(u,u)′(y) g_(u,u)′(z);

so g_(u,u)′ is a continuous character, trivial on R because all three factors are. By Lemma 3.1(iii) it equals ψ(w ·) for a unique w ∈ k_∞, and triviality on R forces w ∈ R⊥ = R (Lemma 3.1(i)).

- (ii) Symmetry is clear, and g_(u,)₀ = h_u · 1 · h_u = 1 gives ρ(u, 0) = 0. Multiplication operators compose exactly:

```
                                                                 (           )
 ν_uV ′′
V ′′ _ν_u_′ = m_f_u_f_u_′, f_u(x)f_u′(x) = g_(u,u)′(x_α) h_u₊_u′(x_α) = ψ ρ(u, u′) x_α f_u₊_u′(x).
```

Finally m_ψ₍_ρ₍_·₎_α₎ = M_(ρe)_α = u₍₀_(,ρe)_α₎ by (4.1) (no translation part; ψ(⟨x, ρe_α⟩) = ψ(ρx_α)). Hence

ν_uV ′′

V ′′ _ν_u_′ ₌_u₍₀_(,ρ)₍_(u,u)′₎_e_α₎_V _(′′)

νu+u′.

- (iii) The family {(c_u, V ′′

_ν_u)}_u_∈_R, indexed by N_α ∼= (R, +) via u �→ ν_u, is a family of normalized intertwining pairs with V ′′

_ν₀ = 1 (Lemma 9.1). By (ii) and the uniqueness clause of Proposition 5.5(i) (applied over the subgroup N_α), the associated cocycle of this family is exactly D (with scalar part µ ≡ 1). By Proposition 5.5(iv), D ∈ Z²(N_α, S) is a normalized cocycle and [D] = κ_N_α = res^H

_N_α κ. (Concretely, the cocycle identity for D reads ν_uD(u′, u′′) + D(u, u′ + u′′) = D(u + u′, u′′) + D(u, u′); since D takes values in {0} ⊕ Re_α and ν_u(0, re_α) = (0, re_α) — the action fixes vectors with vanishing first block — this amounts to the scalar identity ρ(u′, u′′)+ρ(u, u′+u′′) = ρ(u+u′, u′′)+ρ(u, u′), which also follows directly from g_u′_(,u)′′ g_(u,u)′₊_u′′ = g_u₊_u′_(,u)′′ g_(u,u)′, an identity immediate from the definition of g.)

□

**9.2 The half-Frobenius Weil index.** In characteristic 2, squaring is additive. For x = _i_≤_N x_it^i ∈ k_∞, x² = x²_i t²^i:

i≤N

the coefficient of tⁿ in x² is the finite sum ∑_i₊_j₌_n x_ix_j, in which the off-diagonal terms cancel in pairs (x_ix_j + x_jx_i = 0), leaving x²_(n/)₂ for even n and 0 for odd n. Recall also that the Frobenius a �→ a² is an automorphism of F_q (additive in characteristic 2 since (a + b)² = a² + b², multiplicative, injective since a² = 0 forces a = 0, hence bijective on the finite set F_q); write √· for its inverse.

**Definition.** For u = ∑_k_≥₀ u_kt^k ∈ R set

```
       √
        du ∑
D(u) := dt := √u_k t⁽^k⁻¹⁾/² ∈ R.
```

k odd

(In characteristic 2 the formal derivative is du/dt = ∑_k ku_kt^k⁻¹ = ∑_k _(odd) u_kt^k⁻¹, with all exponents even, and applying √· to its coefficients and halving exponents yields the displayed polynomial, whose square is du/dt.) Note

D(1) = 0, D(t) = 1.

**Proposition 9.3 (half-Frobenius identity).** For every u ∈ R: ρ(u, u) = D(u). Equiv- ( ν_u

alently, V ′′ )² = u₍₀,_D₍_u₎_e_α₎: the square of the metaplectic unipotent V ′′ _ν_u is the lattice Weyl operator of the vector (0, du/dt e_α). In particular ρ(u, u) does not depend on the choice of the characters h_u.

Proof. Since 2u = 0 we have h₂_u = h₀ = 1, so g_(u,u) = h²_u. The second-degree identity at z = y gives 1 = h_u(0) = h_u(2y) = h_u(y)² ψ(uy²), i.e.

h_u(y)² = ψ(uy²) (y ∈ k_∞),

using ψ(·)⁻¹ = ψ(·). Thus g_(u,u)(y) = ψ(uy²), and by the uniqueness in Lemma 9.2(i) it suffices to prove

```
           (       )
ψ(uy²) = ψ D(u) y (y ∈ k_∞).
                                 (∑              _i t₂_i)
```

Write y = ∑_i_≤_N y_it^i. By the additivity of squaring, uy² = _k u_kt^k)(∑_i y², and the coefficient of t⁻¹ collects the finitely many pairs with k+2i = −1, i.e. k odd and i = −(k+1)/2:

)₂

res(uy²) = u_k y²₋₍_k₊₁₎_/₂ ₌

√u_k y₋₍_k₊₁₎_/₂,

k odd k odd

the last equality again by additivity of squaring, now in F_q. Hence, using first the definition ψ = ψ₀ ◦ res and then the Frobenius-invariance (3.1) of the trace character ψ₀ — i.e. ψ₀(c²) = ψ₀(c), applied with c = ∑ √u_k y₋₍_k₊₁₎_/₂ ∈ F_q —

k odd

ψ(uy²) = ψ₀ res(uy²) = ψ₀(c²) = ψ₀

√u_k y₋₍_k₊₁₎_/₂.

k odd

∑i

On the other hand, D(u) y = ∑ _k _(odd) √u_k y_i t⁽^k⁻¹⁾/²⁺^i, and the coefficient of t⁻¹ collects i = −(k + 1)/2:

res D(u)y = √u_k y₋₍_k₊₁₎_/₂.

k odd

So ψ(uy²) = ψ(D(u)y) for all y, as required. The final sentence holds because D(u) is defined without reference to h_u.

□

(In characteristic 0, the square of a metaplectic lift of a unipotent differs from the lift of its square by a scalar — a Weil index. Proposition 9.3 says that in characteristic 2 this scalar has become a lattice translation, by the vector (0, du/dt e_α) ∈ S — whose entry D(u) = du/dt ∈ R is unbounded as u ranges over R. This is the engine of the whole separation argument.)

**9.3 Nonvanishing. Theorem 9.4.** For every f ∈ R ∖ {0} we have fκ̸ = 0 in H²(H, S). Hence Ann_R(κ) = 0 and the map R → H²(H, S), f �→ fκ, is injective.

Proof. Suppose fκ = 0. Restriction res^H

_N_α is R-linear (§2.1), so by Lemma 9.2(iii),

0 = res^H

_N_α(fκ) = f [D] = [f D] in H²(N_α, S).

Identify N_α = (R, +) via u �→ ν_u. Then there is a map σ = (σ₁, σ₂): R → S = R^g ⊕ R^g with f D(u, v) = ν_u σ(v)−σ(u+v)+σ(u) (u, v ∈ R), where ν_u(s₁, s₂) = (s₁, u(s₁)_αe_α+s₂).

Write ϕ := (σ₁)_α: R → R and s := (σ₂)_α: R → R for the α-coordinates. Taking the α-coordinate of the second block of the displayed equation (the second block of ν_uσ(v) is u(σ₁(v))_αe_α + σ₂(v), and the second block of fD(u, v) is fρ(u, v)e_α):

f ρ(u, v) = u ϕ(v) + s(v) − s(u + v) + s(u) (u, v ∈ R). (⋆)

Symmetry. The left-hand side of (⋆) is symmetric in (u, v) (Lemma 9.2(ii)), and so is the part s(v) − s(u + v) + s(u); subtracting the instance of (⋆) with u, v interchanged therefore yields u ϕ(v) = v ϕ(u) for all u, v ∈ R. Setting u = 1: ϕ(v) = r₀ v with r₀ := ϕ(1) ∈ R. Diagonal. Taking u = v = 0 in (⋆) gives 0 = s(0). Now take v = u in (⋆): since R has characteristic 2, s(v) + s(u) = 2s(u) = 0 and s(u + v) = s(2u) = s(0) = 0, so, using Proposition 9.3,

f D(u) = r₀ u² for all u ∈ R.

At u = 1: D(1) = 0, so r₀ = 0 (R is a domain and 1² = 1). At u = t: D(t) = 1, so f = r₀t² = 0

- contradicting f̸ = 0.

□

(Characteristic 2 enters exactly twice: over an exponent-2 module the diagonal of the coboundary part of a symmetric cocycle equation collapses to the Frobenius-square form r₀u²; and the half-Frobenius D exists. The two one-parameter families u �→ f du/dt and u �→ r₀u² are transverse: they agree for all u only when f = r₀ = 0.)

    10. Separation: each isomorphism class is finite in the family

Throughout this section, f, f ′ ∈ R and Ψ: G_f → G_f′ denotes a group isomorphism. We show (Theorem 10.15) that for fixed f there are at most q(q − 1)²s elements f′ ∈ R with G_f′ ∼= G_f.

**10.1 Transvections and abelian normal subgroups of symplectic groups in characteristic 2.** Let K ⊇ R be an infinite field of characteristic 2 — we fix K := F_q(t) — and extend ω to K²^g by the same formula. For 0̸ = v ∈ K²^g and λ ∈ K, the transvection

T_(v,λ)(x) := x + λ ω(x, v) v

satisfies:

**Lemma 10.1.** (i) T_(v,λ) ∈ Sp₂_g(K); (ii) T_(v,λ)T_(v,λ)′ = T_(v,λ)₊_λ′, T_(v,)₀ = 1, T ⁻¹ _(v,λ) = T_(v,λ); (iii) gT_(v,λ)g⁻¹ = T_(gv,λ) for g ∈ Sp₂_g(K); (iv) T_(µv,λ) = T_(v,λµ)2 for µ ∈ K×.

Proof. (i) ω(Tx, Ty) = ω(x, y) + λω(x, v)ω(v, y) + λω(y, v)ω(x, v) + λ²ω(x, v)ω(y, v)ω(v, v) = ω(x, y), using ω(v, v) = 0 and symmetry ω(v, y) = ω(y, v) with characteristic 2. (ii) T_(v,λ)T_(v,λ)′x = x + λ′ω(x, v)v + λω(x + λ′ω(x, v)v, v)v = x + (λ + λ′)ω(x, v)v (again ω(v, v) = 0); and T ²_(v,λ) = T_(v,)₂_λ = 1. (iii) gT_(v,λ)g⁻¹x = g g⁻¹x + λω(g⁻¹x, v)v = x + λω(x, gv)gv. (iv) Immediate from the formula.

□ Let U⁺(K) := {x_b: b ∈ Sym_g(K)} and U⁻(K) := {y_c: c ∈ Sym_g(K)} (Lemma 7.1 over K), ( ₀ _I )

and w₀ :=

_I ₀ (symplectic: it swaps the two blocks, and ω is symmetric under this swap).

**Lemma 10.2.** Let Γ₁ := ⟨U⁺(K) ∪ U⁻(K)⟩≤ Sp₂_g(K). Then: (i) w₀ = x_Iy_Ix_I ∈ Γ₁; (ii) for every v₁ ∈ K^g ∖ {0} and z ∈ K^g there is c ∈ Sym_g(K) with cv₁ = z; (iii) Γ₁ acts transitively on K²^g ∖ {0}; (iv) Γ₁ contains every transvection T_(v,λ) (v̸ = 0, λ ∈ K).

Proof. (i) Block computation in characteristic 2:

```
    ( )( ) ( )               ( )( ) ( )
     1 1 1 0    0 1           0 1 1 1   0 1
x_Iy_I =     =     , (x_Iy_I)x_I =    =     = w₀.
     0 1 1 1    1 1           1 1 0 1   1 0
```

- (ii) Pick j with (v₁)_j̸ = 0 and set µ := (v₁)⁻¹ _j. The symmetric matrices µE_(jj) and µ(E_(mj) +E_(jm)) (m̸ = j) send v₁ to e_j and to e_m + µ(v₁)_me_j respectively. Hence the image of the linear map Sym_g(K) → K^g, c �→ cv₁, contains e_j and e_m + µ(v₁)_me_j for all m̸ = j, hence contains e₁,..., e_g: it is all of K^g. (iii) Let (v₁, v₂)̸ = 0. If v₁̸ = 0: choose c with cv₁ = v₂ (by (ii)); then y_c(v₁, v₂) = (v₁, cv₁ + v₂) = (v₁, 0). If v₁ = 0: w₀(0, v₂) = (v₂, 0) with v₂̸ = 0. So every nonzero vector is Γ₁-equivalent to some (v₁, 0), v₁̸ = 0. Next, w₀(v₁, 0) = (0, v₁), and choosing b ∈ Sym_g with bv₁ = e₁ (by (ii)), x_b(0, v₁) = (bv₁, v₁) = (e₁, v₁); choosing c with ce₁ = v₁, y_c(e₁, v₁) = (e₁, ce₁ + v₁) = (e₁, 0). Hence every nonzero vector is Γ₁-equivalent to (e₁, 0). (iv) For v = (e₁, 0): ω(x, v) = ⟨x₂, e₁⟩ = (x₂)₁, so T₍_e₁,₀₎_(,λ)(x₁, x₂) = (x₁ + λ(x₂)₁e₁, x₂) = x_(λE)₁₁x, i.e. T₍_e₁,₀₎_(,λ) ∈ U⁺(K) ⊆ Γ₁. For general v̸ = 0, write v = g(e₁, 0) with g ∈ Γ₁ (by (iii)); then T_(v,λ) = gT₍_e₁,₀₎_(,λ)g⁻¹ ∈ Γ₁ by Lemma 10.1(iii).

□

**Lemma 10.3 (key rigidity lemma).** Let K be an infinite field of characteristic 2 and g ≥ 1. Let **N** ≤ Sp₂_g(K) be an abelian subgroup normalized by every transvection. Then **N** = {1}.

Proof. Suppose 1̸ = n ∈ **N**. First note that for any z with ω(z, nz) = 0 and any λ,

```
m_(z,λ) := [n, T_(z,λ)] = n T_(z,λ) n⁻¹ T ⁻¹ _(z,λ) = T_(nz,λ) T_(z,λ) ∈ N,
                                                (         z,λ)
```

by Lemma 10.1(ii),(iii); membership in **N** holds because m_(z,λ) = n · T_(z,λ)n⁻¹T ⁻¹ is a product of two elements of **N** (**N** is normalized by T_(z,λ)). The same formula [n, T_(z,λ)] = T_(nz,λ)T_(z,λ) ∈ **N** holds for arbitrary z̸ = 0 (no orthogonality needed for membership).

**Case 1: there is** v **with** µ₀ := ω(v, nv)̸ = 0. Put w := nv. Then v, w are linearly independent (w = µv would force ω(v, w) = µ ω(v, v) = 0), and P := Kv + Kw is a symplectic plane (ω|_P is nondegenerate since ω(v, w) = µ₀̸ = 0). Both T_(v,λ) and T_(w,λ) fix P ⊥^ω pointwise (ω(x, v) = ω(x, w) = 0 there) and preserve P; on P, in the basis (v, w), using ω(w, v) = ω(v, w) = µ₀ (symmetry!):

```
      ( )              ( )
        1 a             1 0
T_(v,λ)|_P = , T_(w,λ)|_P =  , a := λµ₀
        0 1             a 1
```

(e.g. T_(v,λ)v = v, T_(v,λ)w = w + λω(w, v)v = w + av). Hence

```
                         ( )( ) (        )
                          1 0 1 a   1 a
m_λ := [n, T_(v,λ)] = T_(w,λ)T_(v,λ) ∈ N, m_λ|_P = = .
                          a 1 0 1   a 1 + a²
```

For a̸ = b both nonzero, the (1, 2)-entries of m_am_b|_P and m_bm_a|_P are a+b+ab² and a+b+a²b, which differ because ab² + a²b = ab(a + b)̸ = 0. Since K is infinite, choose λ̸ = λ′ nonzero and put a = λµ₀, b = λ′µ₀: then m_λ, m_λ′ ∈ **N** do not commute (they agree on P ⊥ and differ on P) — contradicting commutativity of **N**.

**Case 2:** ω(v, nv) = 0 **for all** v. Polarizing (0 = ω(x + y, n(x + y)) = ω(x, ny) + ω(y, nx)) gives

ω(x, ny) = ω(y, nx) (x, y). (10.1)

Replacing x by nx in (10.1) and using ω(nx, ny) = ω(x, y) (symplecticity) and symmetry of ω:

```
                                            (           )
ω(y, n²x) = ω(nx, ny) = ω(x, y) = ω(y, x) ⇒ ω y, (n² + 1)x = 0 ∀x, y ⇒ n² = 1.
```

So n is an involution; (n + 1)² = n² + 2n + 1 = 0, hence F := ker(n + 1) ⊇ im(n + 1), and n̸ = 1 gives rank(n + 1) ≥ 1. (In particular n is not a nontrivial scalar: µ² = 1 forces µ = 1 in characteristic 2.)

Subcase rank(n + 1) = 1. Write (n + 1)x = ℓ(x)u₀ with u₀̸ = 0 and ℓ a nonzero linear functional; nx = x + ℓ(x)u₀. From (n + 1)² = 0: ℓ(x)ℓ(u₀)u₀ = 0 for all x, so ℓ(u₀) = 0. Symplecticity of n: for all x, y,

ω(x, y) = ω(nx, ny) = ω(x, y) + ℓ(y)ω(x, u₀) + ℓ(x)ω(u₀, y) ⇒ ℓ(y)ω(x, u₀) = ℓ(x)ω(y, u₀), using symmetry. Pick x₀ with ℓ(x₀)̸ = 0. If ω(x₀, u₀) = 0, then ℓ(x₀)ω(y, u₀) = 0 for all y, forcing u₀ = 0 (nondegeneracy) — absurd; so ω(x₀, u₀)̸ = 0 and ℓ = λ₀ ω(·, u₀) with λ₀ := ℓ(x₀)/ω(x₀, u₀)̸ = 0. Thus n = T_u₀_(,λ)₀, and then ω(x, nx) = λ₀ω(x, u₀)², which is nonzero for suitable x — contradicting the Case-2 hypothesis.

Subcase rank(n + 1) ≥ 2. Fix v /∈ F and put w := nv̸ = v, u := (n + 1)v = v + w ∈ F ∖ {0}; note ω(v, w) = ω(v, nv) = 0, and w /∈ Kv: if nv = µv then v = n²v = µ²v gives µ² = 1, µ = 1, w = v — excluded. Also (n + 1)w = (n² + n)v = (1 + n)v = u.

Choose z with

ω(z, v)̸ = 0 and (n + 1)z /∈ Ku.

Existence: since rank(n + 1) ≥ 2, im(n + 1)̸ ⊆ Ku, so there is z₂ with (n + 1)z₂ /∈ Ku; by nondegeneracy there is z₁ with ω(z₁, v)̸ = 0. If z₂ also has ω(z₂, v)̸ = 0, take z = z₂; if z₁ also has (n + 1)z₁ /∈ Ku, take z = z₁; otherwise ω(z₂, v) = 0 and (n + 1)z₁ ∈ Ku, and z := z₁ + z₂ has ω(z, v) = ω(z₁, v)̸ = 0 and (n + 1)z = (n + 1)z₁ + (n + 1)z₂ /∈ Ku.

Claim: v, w, z, nz are linearly independent. First, z /∈ Kv + Kw: on that plane (n + 1) has image Ku (as (n + 1)v = (n + 1)w = u), while (n + 1)z /∈ Ku. So v, w, z are independent (v, w independent as shown). Suppose nz = αv+βw+γz. Applying n (with nv = w, nw = n²v = v): z = n²z = αw+βv+γnz = αw+βv+γ(αv+βw+γz), i.e. (1+γ²)z = (β +γα)v+(α+γβ)w. Independence of v, w, z forces γ² = 1, so γ = 1, and then β = α (coefficients: β + α = 0). Hence (n+1)z = nz +z = αv +αw = αu ∈ Ku — contradiction. So no such dependence exists and v, w, z, nz are independent.

Now, since ω(x, nx) ≡ 0, both z and v satisfy the orthogonality needed for the commutator formula with cross terms killed: for any z′ with ω(z′, nz′) = 0,

```
m_z′_(,λ) = T_(nz)′_(,λ)T_z′_(,λ) = 1 + λQ_z′, Q_z′x := ω(x, z′)z′ + ω(x, nz′) nz′,
                              (
```

because T_(nz)′_(,λ)T_z′_(,λ)x = x + λω(x, z′)z′ + λω x + λω(x, z′)z′, nz′)nz′ and the cross term carries the factor ω(z′, nz′) = 0. Apply this with z′ = v (Q := Q_v, Q_vx = ω(x, v)v + ω(x, w)w, as nv = w) and z′ = z (Q_z): for all λ, λ′ ∈ K,

1 + λQ_v, 1 + λ′Q_z ∈ **N** ⇒ (1 + λQ_v)(1 + λ′Q_z) = (1 + λ′Q_z)(1 + λQ_v) ⇒ Q_vQ_z = Q_zQ_v

(take λ = λ′ = 1 and expand: 1 + P + Q + PQ = 1 + Q + P + QP). Write a(x) := ω(x, v), b(x) := ω(x, w), c(x) := ω(x, z), d(x) := ω(x, nz) and p := ω(z, v), p′ := ω(z, w), r := ω(nz, v), r′ := ω(nz, w). Using symmetry of ω:

Q_vQ_zx = c(x) pv + p′w + d(x) rv + r′w, Q_zQ_vx = a(x) pz + r nz + b(x) p′z + r′ nz.

The functionals a, b, c, d are linearly independent (they are ω-pairings against the independent vectors v, w, z, nz, and ω is nondegenerate), so there is x with (a, b, c, d)(x) = (1, 0, 0, 0). For this x: Q_vQ_zx = 0 while Q_zQ_vx = pz+r nz; independence of z, nz forces p = 0 — contradicting p = ω(z, v)̸ = 0.

□

**10.2 Abelian normal subgroups of** H **and of** G_f**. Lemma 10.4 (polynomial density).** Let K be a field, R₀ ⊆ K an infinite subset, and P ∈ K[X₁,..., X_m] a polynomial vanishing on R^m

₀. Then P = 0.

Proof. Induction on m. For m = 1: a nonzero one-variable polynomial P has at most deg P roots (each root c splits off a factor: division with remainder gives P = (X₁ − c)Q + P(c) = (X₁ − c)Q with deg Q < deg P; induct), but P vanishes on the infinite set R₀. For m > 1: write P = ∑_j P_j(X₁,..., X_m₋₁)X^j_m; for each fixed (x₁,..., x_m₋₁) ∈ R^m⁻¹ the one-variable polynomial ∑

0

_j P_j(x)X^j_m vanishes on R₀, hence all P_j(x) = 0; by induction each P_j = 0. □

We consider Sp₂_g(K) ⊆ M₂_g(K) = A⁴^g²(K) with the Zariski topology (closed sets = common zero sets of polynomials in the matrix entries). For fixed h, the maps x �→ hx, x �→ xh, x �→ hxh⁻¹ and x �→ x⁻¹ = J⁻¹x^TJ (on Sp₂_g) are polynomial with polynomial inverses, hence Zariski-homeomorphisms of Sp₂_g(K). (We never need joint continuity of multiplication, which fails for the Zariski topology; all arguments below use one variable at a time.)

**Lemma 10.5.** Let N ≤ Sp₂_g(K) be a subgroup and **N** := N its Zariski closure. (i) **N** is a subgroup. (ii) If N is abelian, so is **N**. (iii) The set Nor := {x ∈ Sp₂_g(K): x**N**x⁻¹ ⊆ **N** and x⁻¹**N**x ⊆ **N**} is a Zariski-closed subgroup, and it contains every h with hNh⁻¹ = N.

Proof. (i) Inversion is a homeomorphism mapping N onto N, so **N⁻¹** = N⁻¹ = **N**. For n ∈ N: left translation by n is a homeomorphism mapping N into N, so n**N** = nN ⊆ **N**. Thus N**N** ⊆ **N**; now for y ∈ **N**: right translation by y maps N into **N** (just shown), so **N**y = Ny ⊆ **N** = **N**. Hence **NN** ⊆ **N**. (ii) For fixed n ∈ N, the centralizer C(n) = {x: xn = nx} is Zariski closed (linear equations in x) and contains N, hence contains **N**: every y ∈ **N** commutes with every n ∈ N. So for fixed y ∈ **N**, C(y) is closed and contains N, hence contains **N**. (iii) For fixed m ∈ **N**, {x: xmx⁻¹ ∈ **N**} is closed (the map x �→ xmx⁻¹ = xm J⁻¹x^TJ is polynomial; preimage of the closed set **N**), and similarly for x⁻¹mx; Nor is the intersection over m ∈ **N** of these closed sets. It is a subgroup: it is symmetric (x ∈ Nor ⇔ x⁻¹ ∈ Nor by construction) and closed under products (xy m (xy)⁻¹ = x(ymy⁻¹)x⁻¹ ∈ x**N**x⁻¹ ⊆ **N**, and likewise for the inverse condition). If hNh⁻¹ = N then, conjugation by h being a homeomorphism, h**N**h⁻¹ = hNh⁻¹ = **N**, so h ∈ Nor.

□

**Proposition 10.6.** (i) Every abelian normal subgroup of H = Sp₂_g(R) is trivial. (ii) For every f ∈ R: the subgroup A ⊴ G_f is abelian and normal, and every abelian normal subgroup of G_f is contained in A. Consequently every isomorphism Ψ: G_f → G_f′ satisfies Ψ(A) = A.

Proof. (i) Let ¯N ⊴ H be abelian, and **N** its Zariski closure inside Sp₂_g(K), K = F_q(t). By Lemma 10.5, **N** is an abelian subgroup and the closed subgroup Nor contains H (normality of ¯N in H). We claim Nor ⊇ U ±(K): the set U⁺(K) is Zariski closed in M₂_g(K) and the parametrization Sym_g(K) ∼= K^g⁽^g⁺¹⁾/² → U⁺(K), b �→ x_b, is linear in the entries with linear inverse; hence a Zariski-closed subset of Sp₂_g(K) containing U ⁺(R) = {x_b: b ∈ Sym_g(R)} contains U ⁺(K), because a polynomial in the entries of b vanishing on Sym_g(R) — i.e. on R^g⁽^g⁺¹⁾/² — vanishes identically (Lemma 10.4, R infinite). Since U ⁺(R) ⊆ H ⊆ Nor and Nor is closed, U ⁺(K) ⊆ Nor; likewise U ⁻(K) ⊆ Nor. As Nor is a subgroup, Γ₁ = ⟨U±(K)⟩⊆ Nor, so by Lemma 10.2(iv) every transvection normalizes **N**. By Lemma 10.3, **N** = {1}, hence ¯N = {1}.

- (ii) A is abelian normal in G_f (§2.1). Let N ⊴ G_f be abelian, and let p: G_f → H be the projection. Then p(N) is an abelian normal subgroup of H (images of normal subgroups under surjections are normal; of abelian, abelian), hence trivial by (i); so N ⊆ ker p = A. For the consequence: Ψ(A) is an abelian normal subgroup of G_f′, so Ψ(A) ⊆ A; applying the same to Ψ⁻¹ gives Ψ⁻¹(A) ⊆ A, i.e. A ⊆ Ψ(A).

□

**10.3 The Eilenberg–MacLane class equation. Lemma 10.7 (class equation).** Let Q be a group, let B, B′ be Q-modules, and let c ∈ Z²(Q, B), c′ ∈ Z²(Q, B′) be normalized cocycles. Let Ψ: B ×_c Q → B′ ×_c′ Q be an isomorphism with Ψ(B) = B′ (identifying B ∼= B × {e} etc.). Then: (i) Ψ(a, e) = (αa, e) for a group isomorphism α: B → B′, and there are a map t: Q → B′ and a bijection β: Q → Q with Ψ(0, γ) = (t_γ, βγ); β is a group automorphism of Q and t_e = 0. (ii) Compatibility: α(γa) = β(γ) α(a) for all γ ∈ Q, a ∈ B — i.e. α: B → B_β′ is a Q-module isomorphism, where B′_β denotes B′ with the twisted action γ ∗ b := β(γ)b. (iii) For all γ, γ′ ∈ Q:

α c(γ, γ′) = c′(βγ, βγ′) + β(γ)t_γ′ − t_(γγ)′ + t_γ. Consequently α_∗[c] = β∗[c′] in H²(Q, B′_β), where α_∗[c] := [α◦c] and β∗[c′] := [c′◦(β ×β)]. Both operations are well defined on cohomology: α ◦ c and c′ ◦ (β × β) are cocycles for the twisted action (see the proof), and coboundaries map to twisted coboundaries — α ◦ ∂n = ∂_β(α ◦ n) by (ii), and (∂n′) ◦ (β × β) = ∂_β(n′ ◦ β) by substitution, where ∂_β is the coboundary for the action γ ∗ b = β(γ)b. In particular α_∗: H²(Q, B) → H²(Q, B′_β) is an isomorphism, with inverse (α⁻¹)_∗ defined analogously through the compatibility α⁻¹(β(γ)b) = γ α⁻¹(b).

Proof. (i) Ψ restricted to the subgroup B is an isomorphism onto B′, written α. Let p: B×_cQ → Q and p′: B′ ×_c′ Q → Q be the projections (homomorphisms, §2.1). The composite p′ ◦ Ψ is a surjective homomorphism killing B = ker p (as Ψ(B) = B′ = ker p′), so there is a unique map β: Q → Q with β ◦ p = p′ ◦ Ψ, and β is a surjective homomorphism. It is injective: if β(γ) = e then Ψ(0, γ) ∈ ker p′ = B′, so (0, γ) ∈ Ψ⁻¹(B′) = B, forcing γ = e. Thus β ∈ Aut(Q), and Ψ(0, γ) = (t_γ, βγ) for some t_γ ∈ B′. Finally Ψ(0, e) = (0, e) (Ψ maps the unit to the unit) gives t_e = 0. (ii) Apply Ψ to the conjugation identity (2.1): Ψ (0, γ)(a, e)(0, γ)⁻¹) = Ψ(γa, e) = (α(γa), e); on the other hand it equals (t_γ, βγ)(αa, e)(t_γ, βγ)⁻¹ = (β(γ)α(a), e), again by (2.1) in the target group. (iii) Apply Ψ to (0, γ)(0, γ′) = (c(γ, γ′), γγ′) = (c(γ, γ′), e)(0, γγ′):

```
                    (                                  )
(t_γ, βγ)(t_γ′, βγ′) = t_γ + β(γ)t_γ′ + c′(βγ, βγ′), β(γγ′)
                  (                          )
```

must equal Ψ(c(γ, γ′), e) Ψ(0, γγ′) = α(c(γ, γ′)) + t_(γγ)′, β(γγ′). Comparing B′-components gives the displayed identity; it says precisely that the twisted-action cocycles α◦c and c′◦(β×β) differ by the twisted coboundary ∂t (for the action γ ∗ b = β(γ)b, under which both are indeed cocycles: for α ◦ c use (ii) and the cocycle identity for c; for c′ ◦ (β × β) substitute β’s into the identity for c′).

□

Applying Lemma 10.7 to Ψ: G_f → G_f′ (legitimate by Proposition 10.6: Ψ(A) = A), with B = B′ = A, c = f**d**, c′ = f′**d**, we obtain α ∈ Aut(A), β ∈ Aut(H) with

```
        α(ˆγa) = ˆ βγ α(a),                             (10.2)
α_∗[fd] = β∗[f′d] in H²(H, A_β).                        (10.3)
```

**Corollary 10.8.** If f̸ = 0 then G_f̸ ∼= G₀.

Proof. Suppose Ψ: G_f → G₀ is an isomorphism. With f ′ = 0, (10.3) gives α_∗[f**d**] = 0; since α_∗ is an isomorphism H²(H, A) → H²(H, A_β) (inverse (α⁻¹)_∗, using (10.2)), [f**d**] = 0, i.e.

(fκ, fκ) = 0, so fκ = 0 and f = 0 by Theorem 9.4.

From now on assume f, f ′̸ = 0.

□

**10.4 Rigidity of** α**: Morita/Noether–Skolem.** Let E ⊆ End_F₂(A) be the F₂-linear span of {ˆγ: γ ∈ H}. Since {ˆγ} is closed under composition and contains 1 = ˆe, E is a unital ring.

**Lemma 10.9.** E = {diag(m, m): m ∈ M₂_g(R)}, acting diagonally on A = R²^g ⊕ R²^g; thus E ∼= M₂_g(R) as rings. Its center is {r · id_A: r ∈ R} ∼= R.

Proof. “⊆”: each ˆγ = diag(γ, γ) with γ ∈ M₂_g(R), and the F₂-span of such block-diagonal “doubled” matrices consists of doubled matrices. “⊇”: working inside M₂_g(R) (one leg; everything is doubled),

```
          ( )( ) ( )
           0 b 0 0    bc 0
(x_b − 1)(y_c − 1) = =    ,
           0 0 c 0    0 0
```

and (x_b − 1)(y_c − 1) = x_by_c − x_b − y_c + 1 lies in the span of {ˆγ} (each of the four terms is ± an element of H or 1; signs are irrelevant over F₂). The products bc of symmetric matrices F₂-span M_g(R): E_(αα) · (rE_(αα)) = rE_(αα), and for α̸ = β, E_(αα) · r(E_(αβ) + E_(βα)) = rE_(αβ); every matrix is the sum of such single-entry matrices. So E contains all ( ^m ⁰

₀ ₀ ), m ∈ M_g(R) (doubled). Multiplying ( ₀ _I )

on the left and/or right by ˆw₀ ∈E (w₀ =

_I ₀ ∈ H) produces all four g × g corner blocks: w₀( ^m ⁰

₀ ₀) = ( ⁰ ⁰ ₀ ₀ )w₀ = ( 0 ^m

_m ₀ ), ( m ⁰

₀ ₀ ), w₀( m ⁰

₀ ₀ )w₀ = ( 0 ⁰

₀ _m ). Sums of corner blocks give every matrix of M₂_g(R) (doubled). Center: an element diag(m, m) is central iff m commutes with all of M₂_g(R), iff m = r 1 with r ∈ R (commuting with every matrix unit E_(ij) forces m diagonal with all diagonal entries equal). The map r �→ r id_A = diag(r1, r1) is a ring isomorphism of R onto the center, injective because A is a faithful R-module.

□

By (10.2), the conjugation map Θ := α(·)α⁻¹ on End_F₂(A) maps ˆγ �→ ˆ βγ; being an F₂- algebra automorphism of End_F₂(A) carrying the generating set {ˆγ} bijectively onto itself (via the bijection β), it restricts to a ring automorphism Θ of E ∼= M₂_g(R). Θ preserves the center, so it defines θ ∈ Aut_(ring)(R) by Θ(r id) = θ(r) id, and then

α(ra) = θ(r) α(a) (r ∈ R, a ∈ A). (10.4)

**Lemma 10.10.** Aut_(ring)(R) is the finite group Θ_(fin) of the maps determined by θ|_F_q = φ ∈ Gal(F_q/F₂) and θ(t) = at + b (a ∈ F× _q, b ∈ F_q); its order is q(q − 1)s.

Proof. A ring automorphism θ preserves the unit group R× = F× _q and 0, hence preserves F_q = F× _q ∪{0} setwise, restricting to a field automorphism φ of F_q (necessarily fixing the prime field F₂). There are exactly s such automorphisms: choosing a primitive element α of F_q over F₂ with minimal polynomial m_α of degree s, any automorphism is determined by its value on α, which must be one of the at most s roots of m_α in F_q; and the iterated Frobenius maps x �→ x²^j, 0 ≤ j < s, are s pairwise distinct automorphisms: if x²^j = x²^j′ for all x, with 0 ≤ j < j′ < s, then composing with the inverse of the j-th iterate gives x²^j′−^j = x for all x ∈ F_q — but that equation has at most 2^j′⁻^j ≤ 2^s⁻¹ < q solutions. So Aut(F_q) = Gal(F_q/F₂) has order s. Let p := θ(t). Then θ(R) = φ(F_q)[p] = F_q[p]. If deg p = 0 then F_q[p] = F_q̸ = R; if deg p ≥ 2 then every element of F_q[p] ∖F_q has degree ≥ 2, so t /∈ F_q[p]. Surjectivity thus forces deg p = 1: θ(t) = at + b, a̸ = 0. Conversely, each choice of (φ, a, b) defines an automorphism (its inverse corresponds to (φ⁻¹, φ⁻¹(a⁻¹), φ⁻¹(−a⁻¹b))). The count is s · (q − 1) · q.

□ For θ ∈ Θ_(fin) let θ_∗ denote the entrywise application of θ to matrices — a ring automorphism of M₂_g(R) fixing J (entries 0, 1), hence satisfying θ_∗(H) = H — and let θ_• denote the coordinatewise application of θ to S = R²^g or A = R⁴^g: an additive bijection with θ_•(r a) = θ(r) θ_•(a), θ_•(ma) = θ_∗(m) θ_•(a) (m ∈ M₂_g(R) acting on a leg, or doubled on A).

(10.5)

**Proposition 10.11 (canonical form of** α). (In this statement and for the rest of §10, the symbol g in expressions like g ∈ GL₂_g(R), Ad(g), G = diag(g, g) denotes a matrix; the subscript 2g continues to refer to the fixed integer g ≥ 2. No expression below uses the two meanings in the same formula ambiguously.) There exist g ∈ GL₂_g(R) and Λ = (λ_(ij)) ∈ GL₂(R) such that, with G := diag(g, g) acting on A and Λ acting “across the legs” by Λ(s₁, s₂) := (λ₁₁s₁ + λ₁₂s₂, λ₂₁s₁ + λ₂₂s₂):

α = G ◦ θ_• ◦ Λ and β(γ) = g θ_∗(γ) g⁻¹ (γ ∈ H).

(10.6)

Moreover g normalizes H in GL₂_g(R).

Proof. The map (θ⁻¹)_∗◦Θ is an automorphism of M₂_g(R) ∼= E which is R-linear: (θ⁻¹)_∗Θ(rm) = (θ⁻¹)_∗ θ(r)Θ(m) = r (θ⁻¹)_∗Θ(m). By Noether–Skolem over the PID R (Theorem A.1, proved in Appendix A), (θ⁻¹)_∗◦Θ = Ad(g₁) for some g₁ ∈ GL₂_g(R); hence Θ = θ_∗◦Ad(g₁) = Ad(g)◦θ_∗ with g := θ_∗(g₁).

Translate to endomorphisms of A: for m ∈ M₂_g(R), writing ˆm := diag(m, m), we have Θ( ˆm) = � gθ_∗(m)g⁻¹ = G θ_• ˆm θ⁻¹

- G⁻¹ by (10.5). Since also Θ( ˆm) = α ˆmα⁻¹, the additive bijection

α₂ := θ⁻¹ _• G⁻¹α

commutes with every ˆm ∈E.

Commutants: we claim the additive maps A → A commuting with all of E are exactly the maps Λ as in the statement with λ_(ij) ∈ R. Indeed, the two inclusions ι₁, ι₂: S → A and projections p₁, p₂: A → S are E-equivariant (for the diagonal action), so ϕ_(ij) := p_i ◦ α₂ ◦ ι_j: S → S is an additive map commuting with the M₂_g(R)-action on the standard module S = R²^g. For such ϕ := ϕ_(ij): E₁₁ϕ(ε₁) = ϕ(E₁₁ε₁) = ϕ(ε₁) forces ϕ(ε₁) ∈ Rε₁, say = λε₁; then ϕ(ε_i) = ϕ(E_i₁ε₁) = E_i₁λε₁ = λε_i, and ϕ(rε_i) = ϕ((rI)ε_i) = (rI)λε_i = λrε_i; by additivity ϕ = λ · id_S. (Here ε₁,..., ε₂_g is the standard basis of S and E_i₁, rI ∈ M₂_g(R).) Hence α₂ = Λ with Λ = (λ_(ij)) ∈ M₂(R). Since α₂ is bijective, so is Λ, and its inverse — being the same construction applied to α⁻¹

₂, which also commutes with E — is again of this form; so Λ ∈ GL₂(R).

This proves α = Gθ_•Λ. For β: by (10.2), ˆ

βγ = αˆγα⁻¹ = Θ(ˆγ) = � gθ_∗(γ)g⁻¹, and m �→ ˆm is

injective, so β(γ) = gθ_∗(γ)g⁻¹. Finally β(H) = H and θ_∗(H) = H give gHg⁻¹ = H.

□

| Lemma 10.12 (normalizer). {h ∈ GL₂_g(R) : hHh⁻¹ = H} = F× |  | _q · H. |
| --- | --- | --- |
| Proof. Step 1: the H-invariant R-bilinear forms on R²^g are R ω. Let M ∈ M₂_g(R) be the |  |  |
|  | ( M₁₁ M₁₂ ) |  |
| Gram matrix of an invariant form, in blocks M = | _M₂₁ _M₂₂ | . Invariance under x_b means |
| ( _I _b ) |  | ( _I ₀ ) |

x^T_b Mx_b = M for all symmetric b; with x_b =₀ _I (column action) and x^T_b =:

```
                                                   b I
         (                                    )
             M₁₁             M₁₁b + M₁₂
x^T_b Mx_b =                                    .
          bM₁₁ + M₂₁ bM₁₁b + bM₁₂ + M₂₁b + M₂₂
```

Equality with M for all symmetric b forces M₁₁b = 0 for all b (take the (1, 2) block), so M₁₁ = 0 (b = I), and then bM₁₂ + M₂₁b = 0, i.e. (characteristic 2) bM₁₂ = M₂₁b for all symmetric b.

Taking b = E_(ii): E_(ii)M₁₂ has nonzero entries only in row i, and M₂₁E_(ii) only in column i; equality forces (M₁₂)_(ij) = 0 = (M₂₁)_(ji) for j̸ = i and (M₁₂)_(ii) = (M₂₁)_(ii). So M₁₂ = M₂₁ = D diagonal. Taking b = E_(ij) + E_(ji) (i̸ = j): bD = D_(jj)E_(ij) + D_(ii)E_(ji) and Db = D_(ii)E_(ij) + D_(jj)E_(ji), so D_(ii) = D_(jj):

( ₀ _I )

D = λI. Invariance under the y_c symmetrically forces M₂₂ = 0. Hence M = λ_I ₀ = λJ, the Gram matrix of λω.

Step 2. Let h normalize H. For γ ∈ H: hγh⁻¹ ∈ H preserves ω, so γ^T(h^TJh)γ = h^TJh: the form with Gram matrix h^TJh is H-invariant, so h^TJh = cJ with c ∈ R by Step 1. Taking determinants: c²^g det J = (det h)² det J, and det J̸ = 0, so c²^g = (det h)² ∈ R× = F×_q (h ∈ GL₂_g(R)). Since degrees add in the domain R, c²^g ∈ F× _q forces deg c = 0 and c̸ = 0, i.e. c ∈ F× _q. Since |F× _q | = q − 1 is odd, squaring is a bijection of F× _q, so c = ζ² for some ζ ∈ F× _q; then (ζ⁻¹h)^TJ(ζ⁻¹h) = ζ⁻²cJ = J, i.e. ζ⁻¹h ∈ H and h ∈ F× _q H.

Step 3. Conversely, scalars are central in GL₂_g(R) and H normalizes itself, so F× _q H normalizes H.

□

**10.5 Transports on** H²(H, S)**. Definition.** A transport pair is a pair (T, β) where β ∈ Aut(H) and T: S → S is an additive bijection with T(γs) = β(γ)T(s) for all γ ∈ H, s ∈ S. It induces

```
                                    [                  ]
T_♯ : H²(H, S) → H²(H, S), T_♯[c] := T ◦ c ◦ (β⁻¹ × β⁻¹) .
```

**Lemma 10.13.** (i) T_♯ is well defined and bijective; (T, β)_♯ ◦ (T ′, β′)_♯ = (T ◦ T ′, β ◦ β′)_♯; (id, id)_♯ = id, and (T ⁻¹, β⁻¹) is a transport pair with (T ⁻¹)_♯ = (T_♯)⁻¹. (ii) If T is θ-semilinear (T(rs) = θ(r)T(s)) then T_♯(r x) = θ(r) T_♯(x) for x ∈ H²(H, S), r ∈ R. In particular, for such T, Ann_R(T_♯κ) = θ(Ann_R κ) = 0 by Theorem 9.4. (iii) For ζ ∈ F× _q, (ζ · id_S, id_H) is a transport pair with (ζ·)_♯ = ζ· (the R-module action). (iv) (Inner transports are trivial.) For h₀ ∈ H, the pair (h₀·, Ad h₀) — s �→ h₀s, γ �→ h₀γh⁻¹ — is a transport pair, and (h₀·)_♯ = id on H²(H, S).

0

Proof. (i) Let c ∈ Z²(H, S) and c^T := T ◦ c ◦ (β⁻¹ × β⁻¹). Using T(β⁻¹(γ)s) = γT(s):

```
                               (                                              )
γ₁c^T (γ₂, γ₃) + c^T (γ₁, γ₂γ₃) = T β⁻¹(γ₁)c(β⁻¹γ₂, β⁻¹γ₃) + c(β⁻¹γ₁, β⁻¹(γ₂γ₃)) ,
```

and similarly for the other side of the cocycle identity; the identity for c at the triple (β⁻¹γ₁, β⁻¹γ₂, β⁻¹γ₃) transports. Likewise T ◦∂n◦(β⁻¹ ×β⁻¹) = ∂(T ◦n◦β⁻¹). Composition and inverses are direct computations. (ii) T ◦ (rc) ◦ (β⁻¹ × β⁻¹) = θ(r) T ◦ c ◦ (β⁻¹ × β⁻¹). For the annihilator:

rT_♯κ = 0 ⇐⇒ T_♯(θ⁻¹(r)κ) = 0 ⇐⇒ θ⁻¹(r)κ = 0 ⇐⇒ r = 0. (iii) Clear. (iv) It is a transport pair: h₀(γs) = (h₀γh⁻¹

₀ )(h₀s). Let c ∈ Z²(H, S) be a cocycle; we may assume c normalized (adjust by a coboundary; T_♯ respects coboundaries). Consider the extension E_c := S ×_c H and the inner automorphism Ψ₀ := Ad (0, h₀) of E_c. It preserves S: by (2.1), Ψ₀(a, e) = (h₀a, e).

Lemma 10.7 applies with B = B′ = S, c = c′, and yields the data α₀ = h₀· (computed above) and β₀ = Ad h₀ (the element Ψ₀(0, γ) = (0, h₀)(0, γ)(0, h₀)⁻¹ has H-component h₀γh⁻¹

₀ ); thus

(h₀)_∗[c] = (Ad h₀)∗[c] in H²(H, S_β₀), i.e. [h₀ ◦ c] = [c ◦ (Ad h₀ × Ad h₀)].

Composing both classes with (β₀⁻¹ × β⁻¹

₀) — which maps Z²(H, S_β₀)-cocycles to Z²(H, S)- cocycles and coboundaries to coboundaries (same computation as (i)) — gives [h₀ ◦ c ◦ (β₀⁻¹ × β⁻¹

₀ )] = [c], i.e. (h₀·)_♯[c] = [c].

□

**10.6 The master equation and the finiteness theorem. Proposition 10.14.** Let f, f ′ ∈ R ∖ {0} and let Ψ: G_f → G_f′ be an isomorphism, with data θ ∈ Θ_(fin), g = ζh₀ (ζ ∈ F× _q, h₀ ∈ H; Lemma 10.12), Λ ∈ GL₂(R) as in Proposition 10.11. Set T := g ◦ θ_•: S → S, i.e.

T(s) = g θ_•(s) (a θ-semilinear additive bijection; it is a transport pair for β, as checked below) and λ⁽^i⁾ := λ_i₁ + λ_i₂ ∈ R (i = 1, 2). Then:

θ(λ⁽^i⁾) θ(f) T_♯κ = f′κ (i = 1, 2). (10.7)

Moreover λ⁽¹⁾ = λ⁽²⁾ =: λ, λ ∈ F×

```
                    _q , and
f′ κ = ξ θ(f) κ_θ, where ξ := θ(λ) ζ ∈ F× and κ_θ := (θ_•, θ_∗)_♯ κ. q       (10.8)
```

Proof. Derivation of (10.7). T is a transport pair for β: T(γs) = gθ_•(γs) = g θ_∗(γ)θ_•(s) = β(γ) g θ_•(s) = β(γ)T(s), using (10.5) and (10.6). Compute α ◦ (f**d**): since **d**(γ, γ′) = (d, d) is diagonal,

Λ fd, fd = λ⁽¹⁾fd, λ⁽²⁾fd, hence α f**d**(γ, γ′) = θ(λ⁽¹⁾f) T(d(γ, γ′)), θ(λ⁽²⁾f) T(d(γ, γ′)),

using Gθ_•(λ⁽^i⁾fd) = θ(λ⁽^i⁾f) gθ_•(d) (θ_• semilinear, g R-linear). The twisted action on A_β is diagonal (γ ∗ a = ˆ

βγa), so H²(H, A_β) = H²(H, S_β) ⊕ H²(H, S_β) and (10.3) splits into two leg-equations in H²(H, S_β):

```
[            ] [              ]
 θ(λ⁽^i⁾f) T ◦ d = f′ d ◦ (β × β) (i = 1, 2).
```

Apply the coboundary-preserving bijection x �→ x ◦ (β⁻¹ × β⁻¹) from β-twisted to standard coefficients (as in Lemma 10.13): the right side becomes f ′[d] = f′κ and the left side becomes θ(λ⁽^i⁾f) [T ◦ d ◦ (β⁻¹ × β⁻¹)] = θ(λ⁽^i⁾)θ(f) T_♯κ. This is (10.7).

Equal row sums, λ̸ = 0. Subtracting the two instances of (10.7): θ (λ⁽¹⁾−λ⁽²⁾)f T_♯κ = 0; by Lemma 10.13(ii), θ((λ⁽¹⁾−λ⁽²⁾)f) = 0, and θ injective, R a domain, f̸ = 0 give λ⁽¹⁾ = λ⁽²⁾ =: λ. If λ = 0, (10.7) gives f′κ = 0, so f′ = 0 (Theorem 9.4) — excluded. So λ̸ = 0.

λ is a unit. Apply (T ⁻¹)_♯ = (T_♯)⁻¹ (Lemma 10.13(i)) to (10.7): since T ⁻¹ = θ⁻¹

- g⁻¹ is θ⁻¹-semilinear,

(T ⁻¹)_♯ θ(λf) T_♯κ = λf κ, (T ⁻¹)_♯(f′κ) = θ⁻¹(f′) (T ⁻¹)_♯κ,

so

λf κ = θ⁻¹(f′) (T ⁻¹)_♯ κ.

(10.9) Now apply the whole analysis to the isomorphism Ψ⁻¹: G_f′ → G_f. Its restriction to A is α⁻¹ = Λ⁻¹θ⁻¹

- G⁻¹. We bring it to canonical form: θ⁻¹
    - G⁻¹ = ˜G θ⁻¹ with ˜G := diag(˜g, ˜g),

•

˜g := θ⁻¹

_∗ (g⁻¹) (by (10.5)); and Λ⁻¹ ˜G = ˜GΛ⁻¹ (leg-matrices commute with doubled matrices: both act by R-linear operations, one across legs with scalar coefficients, the other within legs), and Λ⁻¹θ⁻¹ = θ⁻¹ θ₊(Λ⁻¹) where θ₊(Λ⁻¹) applies θ to the entries of Λ⁻¹ (check on (s₁, s₂),

•

•

using θ⁻¹

- (θ(r)s) = rθ⁻¹
    - (s)). Hence

α⁻¹ = ˜G ◦ θ⁻¹ ◦ ˜Λ, ˜Λ := θ₊(Λ⁻¹) ∈ GL₂(R), •

which is the canonical form of Ψ⁻¹, with ring automorphism θ⁻¹ (note (θ⁻¹)_• = θ⁻¹

- ) and transport ˜T := ˜g ◦ θ⁻¹
- . We claim ˜T = T −¹: indeed, for s ∈ S, ˜g θ⁻¹
    - (s) = θ⁻¹

_∗ (g⁻¹) θ⁻¹

        - (s) = θ⁻¹
- (g⁻¹s) by (10.5), so ˜T = θ⁻¹ ◦ (g⁻¹·) = (g ◦ θ_•)⁻¹ = T ⁻¹. The automorphism of H induced by Ψ⁻¹ is β⁻¹ (the two induced automorphisms compose to the identity), and (T ⁻¹, β⁻¹) is a transport pair by Lemma 10.13(i); moreover α⁻¹(ra) = θ⁻¹(r)α⁻¹(a) by (10.4). Hence the derivation of (10.7), run verbatim for Ψ⁻¹ with the canonical form just exhibited, gives (with ˜λ := common row sum of ˜Λ, equal for the two rows and nonzero by the same Step applied to Ψ⁻¹):

•

θ⁻¹(˜λ) θ⁻¹(f′) (T ⁻¹)_♯κ = f κ.

Substituting (10.9) — i.e. θ⁻¹(f′)(T ⁻¹)_♯κ = λfκ — gives θ⁻¹(˜λ) λ f κ = fκ, so θ⁻¹(˜λ)λ − 1 f ∈ Ann_R(κ) = 0; since f̸ = 0 and R is a domain, θ⁻¹(˜λ) λ = 1: λ ∈ R× = F× _q. Factoring the transport. Write g = ζh₀ (Lemma 10.12). As transport pairs,

(T, β) = (ζ·, id) ◦ (h₀·, Ad h₀) ◦ (θ_•, θ_∗):

the T-components compose to ζ h₀ θ_• = gθ_• = T, and the automorphism components to Ad(h₀) ◦ θ_∗ = Ad(ζh₀) ◦ θ_∗ = Ad(g) ◦ θ_∗ = β (scalars act trivially by conjugation). (Note (θ_•, θ_∗) is a transport pair by (10.5), and θ_∗ ∈ Aut(H).) By Lemma 10.13(i),(iii),(iv):

T_♯κ = ζ · (h₀)_♯(θ_•)_♯κ = ζ κ_θ.

Substituting into (10.7) (with λ⁽^i⁾ = λ): f′κ = θ(λ)θ(f) ζ κ_θ = ξ θ(f) κ_θ.

**Theorem 10.15 (separation).** Fix f ∈ R ∖ {0}. Then

□

#{f′ ∈ R: G_f′ ∼= G_f} ≤ (q − 1) · |Θ_(fin)| = q(q − 1)²s < ∞.

Moreover G_f′̸ ∼= G₀ for every f′̸ = 0.

Proof. If G_f′ ∼= G_f then f′̸ = 0: otherwise G_f ∼= G_f′ = G₀, contradicting Corollary 10.8 (as f̸ = 0). So by Proposition 10.14 there are ξ ∈ F× _q and θ ∈ Θ_(fin) with f′κ = ξ θ(f) κ_θ.

Thus f′κ lies in the set {ξ θ(f) κ_θ: ξ ∈ F× _q, θ ∈ Θ_(fin)}, of cardinality at most (q − 1)|Θ_(fin)| — note κ_θ depends only on θ, not on Ψ. Since f ′ �→ f′κ is injective (Theorem 9.4), at most (q − 1)|Θ_(fin)| = q(q − 1)²s values of f′ are possible. The last sentence is Corollary 10.8. □

11. Proof of the Main Theorem

Consider the countable family {G_td}_d_∈_N (t^d̸ = 0, pairwise distinct). By Theorem 10.15, each isomorphism class of groups meets {G_f: f ∈ R} — in particular meets {G_td} — in at most q(q −1)²s members; hence the groups G_td, d ∈ N, fall into infinitely many isomorphism classes. Choose d₁ < d₂ < · · · with G_td₁, G_td₂,... pairwise non-isomorphic, and set Γ_i := G_tdi. Then:

- each Γ_i is a countable discrete ICC group (Proposition 7.3) with Kazhdan’s property (T) (Theorem 8.7), in particular finitely generated;
- L(Γ_i) ∼= L(G₀) = M trace-preservingly for every i (Theorem 6.7), and M is a II₁ factor (Proposition 7.3) with property (T) (Theorem 8.7);
- the Γ_i are pairwise non-isomorphic, by choice.

This proves the Main Theorem. ■

The smallest instance is q = 2, g = 2: infinitely many pairwise non-isomorphic twisted extensions F₂[t]⁸ ×_td_d Sp₄(F₂[t]), all with group von Neumann algebra the II₁ factor L F₂[t]⁸ ⋊ Sp₄(F₂[t]).

## Appendix A. Noether–Skolem over a principal ideal domain

**Theorem A.1.** Let R be a commutative principal ideal domain and n ≥ 1. Every R-algebra automorphism Θ of M_n(R) is inner: there is Y ∈ GL_n(R) with Θ = Ad(Y ), i.e. Θ(m) = Y mY ⁻¹ for all m ∈ M_n(R).

Proof. Let E_(ij) be the matrix units and e := E₁₁. The matrix ε := Θ(e) ∈ M_n(R) is an idempotent (ε² = Θ(e²) = ε), so the R-module

L := εRⁿ ⊆ Rⁿ

is a direct summand of Rⁿ (with complement (1 − ε)Rⁿ), hence finitely generated and torsion-free; over the PID R it is therefore free ([SF], structure theorem), say L ∼= R^k.

Step 1: k = 1. Let K be the field of fractions of R and Θ_K := Θ ⊗_R K, a K-algebra automorphism of M_n(K); then L⊗_R K = εKⁿ (localize the direct sum Rⁿ = L⊕(1−ε)Rⁿ), so k = dim_K εKⁿ =: rank ε, and it suffices to show rank Θ_K(e) = 1. We use the following algebraic characterization: for idempotents ε₁,..., ε_m ∈ M_n(K) which are pairwise orthogonal (ε_iε_j = 0 for i̸ = j), the images ε_iKⁿ are linearly independent subspaces and rank(ε₁ + · · · + ε_m) = _i rank ε_i. Indeed, if v_i = ε_iw_i and ∑_i v_i = 0, applying ε_j gives v_j = 0; and (∑_i ε_i)v_j =

ε²_jw_j = v_j, so the image of ∑ ε_i is exactly ⨁_i ε_iKⁿ (it is contained in the sum, and contains each summand).

Now apply Θ_K to the decomposition 1 = ∑ⁿ_i₌₁ E_(ii) into n pairwise orthogonal idempotents: 1 = ∑ⁿ_i₌₁ Θ_K(E_(ii)) is again a sum of n pairwise orthogonal idempotents (ring automorphisms preserve idempotency and orthogonality), each nonzero (automorphisms are injective), hence each of rank ≥ 1. Since the ranks add up to rank(1) = n, each Θ_K(E_(ii)) has rank exactly 1. In particular rank ε = rank Θ_K(E₁₁) = 1, i.e. k = 1 (using the [SF] structure theorem: the finitely generated torsion-free R-module L is free, of rank dim_K(L ⊗_R K)). So L = Rx₀ for some x₀ ∈ L with Ann_R(x₀) = 0.

Step 2: construction of the intertwiner. For v = (v₁,..., v_n)^T ∈ Rⁿ let Ξ(v) := ∑ⁿ_i₌₁ v_iE_i₁ ∈ M_n(R) (the matrix with first column v and other columns 0); note Ξ(mv) = m Ξ(v) for m ∈ M_n(R) and Ξ(v)e = Ξ(v). Define

```
                       ( )
ϕ : Rⁿ → Rⁿ, ϕ(v) := Θ Ξ(v) x₀.
```

Then ϕ is R-linear (Θ is R-linear and Ξ is), and for every m ∈ M_n(R):

```
          (      )
ϕ(mv) = Θ Ξ(mv) x₀ = Θ(m) Θ(Ξ(v)) x₀ = Θ(m) ϕ(v).               (A.1)
```

Step 3: ϕ is surjective. Let y ∈ Rⁿ. From 1 = ∑_i E_(ii) = ∑_i E_i₁ e E₁_i we get

```
     n
    ∑
y = Θ(E_i₁) ε Θ(E₁_i) y.
    i=1
```

Each vector ε Θ(E₁_i)y lies in L = Rx₀, say εΘ(E₁_i)y = c_i x₀ with c_i ∈ R. Hence, with c := (c₁,..., c_n)^T,

y = Θ(E_i₁) c_i x₀ = Θ c_iE_i₁ x₀ = Θ(Ξ(c)) x₀ = ϕ(c).

i i

Step 4: conclusion. ϕ is given by a matrix Y ∈ M_n(R) (R-linearity), and ϕ surjective means the columns of Y generate Rⁿ; solving Y z_i = e_i for each standard basis vector produces Z ∈ M_n(R) with Y Z = 1, so det Y det Z = 1, det Y ∈ R×, and Y ∈ GL_n(R). Equation (A.1) reads Y m = Θ(m)Y for all m ∈ M_n(R) (both sides are R-linear maps agreeing on every v), i.e. Θ(m) = Y mY ⁻¹.

□

Remark. The paper applies this with R = F_q[t], a Euclidean domain and in particular a PID.
