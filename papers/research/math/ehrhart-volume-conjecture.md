---
title: "A proof of Ehrhart's volume conjecture, with its equality case"
source_url: https://www-cdn.anthropic.com/files/4zrzovbb/website/cfcc6aabc79542930d3a37fec61db8f5bdc35fe4.pdf
description: "PDF, 44 pages"
---

# A proof of Ehrhart's volume conjecture, with its equality case

**Abstract**

We prove Ehrhart’s volume conjecture together with its equality case: if K ⊂ Rⁿ is a convex body whose centroid lies in Zⁿ and is the only point of Zⁿ in the interior of K, then vol(K) ≤ (n+1)ⁿ/n!, with equality if and only if K is unimodularly equivalent to the simplex

−**1** + (n + 1) · conv{0, e₁,..., e_n}. Part I (Sections 1–7) proves the inequality by a complex-analytic scheme built on the Monge–Ampère (moment-measure) potential of K, a rank-one property of the associated weighted Bergman space, Berndtsson’s plurisubharmonicity theorem, and an equilibrium mass bound for envelopes with prescribed Lelong number. Part II (Sections 8–12) proves the equality case: the saturation identities forced by equality yield a sharp energy bound for the contact threshold, which is upgraded—via a spectral gap with constant exactly one and a boundary-positive ¯∂-Neumann saturation argument—to a real-analytic eigenfunction with holomorphic gradient field, whose Laurent-mode structure and Monge–Ampère rigidity pin K to the simplex.

**Theorem (Main).** Let K ⊂ Rⁿ be a convex body (a compact convex set with nonempty 1 ∫

interior). Suppose that the centroid b(K) =

point of Zⁿ in the interior of K. Then _(vol()_K₎ _K x dx lies in Zⁿ and that b(K) is the only

vol(K) ≤ (n + 1)ⁿ,

n!

with equality if and only if K is unimodularly equivalent to the simplex

S := −**1** + (n + 1) · conv{0, e₁,..., e_n} = {x ∈ Rⁿ: x_j ≥−1 (1 ≤ j ≤ n), ∑_j x_j ≤ 1}.

(“Unimodularly equivalent” means equal up to a map x �→ Ax + t with A ∈ GL_n(Z), t ∈ Zⁿ.) Translating by −b(K) ∈ Zⁿ we normalize b(K) = 0 throughout; the hypotheses become

```
                  ∫
              1
(i) b(K) :=           y dy = 0,
```

- (ii) int K ∩ Zⁿ = {0},

vol K _K

and since unimodular maps preserve (i), (ii) and volume, and a unimodular affine map x �→ Ax+t carrying S to a body with centroid 0 forces t = A b(S)+t = b(AS +t) = 0, the equality statement to be proved is: vol(K) = (n + 1)ⁿ/n! forces K = A(S) for some A ∈ GL_n(Z).

This paper is organized as follows. **Part I** (Sections 1–7) proves the inequality n! vol(K) ≤ (n + 1)ⁿ by a complex-analytic scheme, with complete proofs. **Part II** (Sections 8–12) proves the equality case: Section 8 records the easy direction and the exact saturation identities (E1), (E2) forced by equality; Section 9 converts them into a sharp energy bound for the contact threshold; Section 10 upgrades this, via a spectral gap with constant exactly one (the only further use of the lattice hypothesis) and a boundary-positive ¯∂-Neumann saturation argument, to a real-analytic eigenfunction with holomorphic gradient field; Section 11 extracts the Laurent-mode structure of the eigenfunction — finitely many modes at lattice points, exact functional equations for the dual potential — and closes the equality case by Monge–Ampère rigidity: the dual potential is an exact Guillemin-type log-affine potential whose facet data is balanced and integral, products of lower-dimensional factors are excluded by the already-proved inequality, and the volume pins K = A(S); Section 12 assembles the proof.

Throughout, “psh” abbreviates plurisubharmonic, and classical results are used with attribution: the moment-measure existence theorem (Cordero-Erausquin–Klartag, building on Wang–Zhu and Berman–Berndtsson), Caffarelli’s interior regularity theory for the real Monge–Ampère equation, Berndtsson’s theorem on plurisubharmonicity of Bergman kernels, the Bedford–Taylor pluripotential calculus (comparison principle, decreasing convergence, plurifine locality), the Perron–Bremermann–Walsh solution of the homogeneous complex Monge–Ampère Dirichlet problem on balls, and the Green function of a plane annulus; and, in Part II: Hörmander–Demailly weighted L² estimates for ¯∂ on weakly pseudoconvex Kähler manifolds, the classical ¯∂-Neumann graph-density lemma (Chen–Shaw; Folland–Kohn; Hörmander), Kato’s representation theorem for closed forms, the spectral theorem, Weyl’s lemma, elliptic and analytic-elliptic regularity (Morrey, Hopf, Morrey–Nirenberg), and the Alexandrov estimate for Monge–Ampère measures of convex functions (as in Figalli’s monograph).

## Part I. The inequality

## 1 Notation and pluripotential preliminaries

Let T := (C∗)ⁿ, and let

L: T → Rⁿ, L(z) := (log |z₁|²,..., log |z_n|²), x := L(z).

With Ω:= ⋀ⁿ ^(dz)_j set µ_Ω := iⁿ²Ω ∧ Ω. In polar coordinates z_j = e^x^j/²⁺^(iθ)^j,

```
j=1 z_j
                         dV_j
            µ_Ω = 2ⁿ ∏ |z_j|₂ = dx ⊗ dθ, θ ∈ [0, 2π)ⁿ,                           (1.1)
                      j
```

where dV is Lebesgue measure on Cⁿ ∼= R²ⁿ. For u psh and locally bounded, (i∂ ¯∂u)ⁿ denotes the Bedford–Taylor Monge–Ampère measure, and we normalize

```
          1
m_u := (2π)_nn!(i∂ ¯∂u)ⁿ.                               (1.2)
```

For u ∈ C², (i∂ ¯∂u)ⁿ = n! 2ⁿ det(u_j¯_k) dV.

**Lemma 1.1 (Invariant dictionary).** If ψ: Rⁿ → R is smooth and convex and Ψ = ψ ◦ L, then

(i∂ ¯∂Ψ)ⁿ = n! det D²ψ(L(z)) dx dθ, hence L_∗m_Ψ = det D²ψ dx.

Proof. Locally L_j = log z_j + log ¯z_j, so Ψ_j¯_k = ψ_(jk)(L)/(z_j¯z_k), whence

(i∂ ¯∂Ψ)ⁿ = n! 2ⁿ det(ψ_(jk)(L)) |z_j|⁻²dV;

j

now use (1.1). Integrating out θ produces the factor (2π)ⁿ cancelled by (1.2).

**Lemma 1.2 (Stokes mass equality).** Let B ⊂ Cⁿ be a ball and u, v psh and locally bounded near B, with u = v on a neighbourhood N of ∂B. Then _B(i∂ ¯∂u)ⁿ = _B(i∂ ¯∂v)ⁿ.

Proof. Choose a concentric ball B′ ⊃ B with B′ \ B ⊂ N and χ ∈ C∞ _c (B′) with χ ≡ 1 on a

**neighbourhood** of B; then supp dχ ⊂ B′ \ B ⊂ N (where dχ vanishes on an open set, χ is locally constant, so also supp(i∂ ¯∂χ) ⊆ supp dχ). By locality of the Monge–Ampère operator the two measures agree on N, so χ[(i∂ ¯∂u)ⁿ − (i∂ ¯∂v)ⁿ] equals the difference of the masses over B. Writing (i∂ ¯∂u)ⁿ − (i∂ ¯∂v)ⁿ = i∂ ¯∂(u − v) ∧T with T = ∑ⁿ⁻¹ _k₌₀(i∂ ¯∂u)^k ∧ (i∂ ¯∂v)ⁿ⁻¹⁻^k closed positive, two integrations by parts (legitimate for locally bounded psh functions, Bedford–Taylor) give χ i∂ ¯∂(u − v) ∧T = (u − v) i∂ ¯∂χ ∧T = 0, since u − v ≡ 0 on supp dχ.

ε²

**Lemma 1.3 (Model masses).** (a) i∂ ¯∂ log(|z|² + ε²))ⁿ = n! 2ⁿ ₍_|_z_|₂₊_ε₂₎_n₊₁ dV, of total mass (2π)ⁿ on Cⁿ, concentrating at 0 as ε ↓ 0. (b) For s > 0, v_s := max(log |z|², −s) has (i∂ ¯∂v_s)ⁿ supported on {|z| = e⁻^(s/)²} with total mass (2π)ⁿ. (c) For λ > 0, a ∈ Cⁿ, s > 0, the truncated model λ max(log |z − a|², −s) has Monge–Ampère mass λⁿ(2π)ⁿ carried by {|z − a| = e⁻^(s/)²}; in the normalization (1.2) its m-mass is λⁿ/n!.

¯z_jz_k

Proof. (a) With u = log(|z|²+ε²), det(u_j¯_k) = ε²(|z|²+ε²)⁻⁽ⁿ⁺¹⁾ (the matrix is ^δ_(jk) with eigenvalues ₍_|_z_|₂^ε²₊_ε₂₎₂ (once, on the eigenvector ¯z) and _|_z_|₂₊_ε₂ (n − 1 times)). Substituting

|z|²+ε² − (|z|²+ε²)², 1

2πⁿ ∫ _∞

z = εw and using Vol(S²ⁿ⁻¹) = ₍_n₋_(1)!),

₀ r²ⁿ⁻¹(1 + r²)⁻ⁿ⁻¹dr = ¹

₂_n, the total mass is (2π)ⁿ; the same substitution shows the mass outside any fixed ball tends to 0. (b) v_s is constant on {|z| < e⁻^(s/)²} and maximal ((i∂ ¯∂ log |z|²)ⁿ = 0) on {|z| > e⁻^(s/)²}, so by locality the measure sits on the sphere. For the mass: v^ε_s := max(log(|z|² + ε²), −s) agrees with log(|z|² + ε²) near ∂B(0, 1) for small ε, so by Lemma 1.2 and (a), _B₍₀,₁₎(i∂ ¯∂v^ε_s)ⁿ → (2π)ⁿ; by locality and (a) the part of this mass on {|z| > ρ₁} tends to 0 for every fixed ρ₁ > e⁻^(s/)², while on {|z| < ρ₀} with ρ₀ < e⁻^(s/)² the measure vanishes for small ε (v^ε_s ≡−s there once ρ²₀ + ε² < e⁻^s). Fix ρ₀ < e⁻^(s/)² < ρ₁ < 1 and χ ∈ C_c(B(0, 1)), 0 ≤ χ ≤ 1, χ ≡ 1 on a neighbourhood of the closed annulus {ρ₀ ≤|z| ≤ ρ₁}; the sandwich µ_ε({ρ₀ ≤|z| ≤ ρ₁}) ≤ χ dµ_ε ≤ µ_ε(B(0, 1)) for µ_ε := (i∂ ¯∂v^ε_s)ⁿ then gives χ (i∂ ¯∂v^ε_s)ⁿ → (2π)ⁿ. Since v^ε_s ↓ v_s with all functions locally bounded, Bedford–Taylor decreasing convergence gives weak∗ convergence of the Monge–Ampère measures, so χ (i∂ ¯∂v_s)ⁿ = (2π)ⁿ; as this measure sits on the sphere, where χ ≡ 1, its total mass is (2π)ⁿ.

- (c) Translate and scale: (i∂ ¯∂(λu))ⁿ = λⁿ(i∂ ¯∂u)ⁿ.

**Lelong numbers.** For u psh near p, M_u(r) := sup_|_z₋_p_|₌_r u is, as a function of t = log r², convex and nondecreasing. Define

ν_p(u) := sup{c ≥ 0: u ≤ c log |z − p|² + O(1) near p}.

(So ν_p(log |z − p|²) = 1; this convention differs by a factor 2 from the one based on log |z − p|.) **Lemma 1.4 (Slope lemma).** Let u be psh near B(p, r₀) with u ≤ M₀ there. If ν_p(u) ≥ λ then

```
u(z) ≤ λ log |z − p|² + M₀ (|z − p| ≤ r₀).                       (1.3)
               r²₀
                       (               )
```

Conversely (1.3) implies ν_p(u) ≥ λ. Moreover ν_p (1 − t)u₀ + tu₁ ≥ (1 − t)ν_p(u₀) + tν_p(u₁) for t ∈ [0, 1].

Proof. Let m(t) = M_u(e^(t/)²), convex nondecreasing in t, t₀ = log r²₀. For c < λ there is C with m(t) ≤ ct + C for t near −∞; convexity then forces every slope of m to be ≥ c (a slope < c at some t₁ would give m(t) ≥ m(t₁) + α(t − t₁), α < c, for t ≤ t₁, contradicting m(t) ≤ ct + C as t →−∞). Hence m(t) ≤ m(t₀) + c(t − t₀) ≤ M₀ + c(t − t₀) for t ≤ t₀; let c ↑ λ. The converse and the concavity statement are immediate from the definition.

We freely use: the regularized supremum (sup_α u_α)∗ of a family of psh functions locally uniformly bounded above is psh (or ≡−∞) and equals sup u_α off a pluripolar (hence Lebesgue-null) set; a decreasing limit of psh functions on a connected open set is psh or ≡−∞; and u ≥ v a.e. implies u ≥ v everywhere for psh u, v.

## 2 The Monge–Ampère potential

**Theorem 2.1 (Wang–Zhu; Berman–Berndtsson; Cordero-Erausquin–Klartag).** Let K be a convex body with b(K) = 0. There is a convex ϕ: Rⁿ → R, an Alexandrov solution of det D²ϕ = e⁻^ϕ on Rⁿ, ∇ϕ(Rⁿ) = K, (∇ϕ)_∗ e⁻^ϕdx = **1_K** dy, unique up to translation of the variable. Conversely solvability forces b(K) = 0.

This is the moment-measure theorem of Cordero-Erausquin–Klartag applied to µ = **1_K** dy (finite, barycenter 0, not supported on a hyperplane). Three standard deductions turn their statement (an essentially continuous convex ϕ: Rⁿ → (−∞, +∞] with moment measure **1_K**dy) into the form quoted: (a) ϕ is finite on all of Rⁿ: int dom ϕ̸ = ∅ (else the moment measure would be null, not **1_K** dy); on int dom ϕ every subgradient lies in the compact K (by the argument in (b) below, which uses only the pushforward identity and — via Rockafellar, Thms. 25.5/25.6, valid for finite convex functions on open convex sets — applies verbatim on int dom ϕ), so ϕ is globally R_K-Lipschitz there, R_K := max_y_∈_K |y|. If dom ϕ̸ = Rⁿ, then dom ϕ is a convex set with nonempty interior, not all of Rⁿ, so ∂(dom ϕ) is locally the graph of a Lipschitz function and has positive Hⁿ⁻¹-measure. At every x ∈ ∂(dom ϕ): the Lipschitz bound gives a finite limit of ϕ from inside, and lower semicontinuity forces ϕ(x) ≤ lim inf < ∞, so ϕ(x) is finite; yet every neighbourhood of x meets {ϕ = +∞}, so ϕ is discontinuous at x. Thus the discontinuity set of ϕ contains ∂(dom ϕ), of positive Hⁿ⁻¹-measure — exactly what CEK’s essential continuity (lower semicontinuity plus Hⁿ⁻¹-null discontinuity set) excludes. (b) The Alexandrov form |∂ϕ(E)| = _E e⁻^ϕdx. Write µ := e⁻^ϕdx, let D be the full-measure set where ϕ is differentiable, and T := ∇ϕ: D → Rⁿ. First, every subgradient lies in K: T(x) ∈ K for a.e. x ∈ D by the pushforward identity; the set {x ∈ D: T(x) ∈ K} is therefore dense, and since T is continuous relative to D (Rockafellar, Convex Analysis, Thm. 25.5) and K is closed, T(x) ∈ K for **every** x ∈ D; finally, for any x₀, ∂ϕ(x₀) is the convex hull of limits of gradients T(x_k), x_k ∈ D, x_k → x₀ (Rockafellar, Thm. 25.6, applied on the open set int dom ϕ — which is all of Rⁿ once (a) is in place, and which is how (a) itself invokes this argument), hence ∂ϕ(x₀) ⊆ K. Consequently, with Mϕ(E) := |∂ϕ(E)| the Monge–Ampère measure, Mϕ(Rⁿ) = |∂ϕ(Rⁿ)| ≤|K| = µ(Rⁿ). Second, Mϕ ≥ µ setwise: for Borel E, E ∩ D ⊆ T ⁻¹(T(E ∩ D)), so

```
                   (              )
µ(E) = µ(E ∩ D) ≤ µ T ⁻¹(T(E ∩ D)) = ||T(E ∩ D) ∩ K|| ≤|∂ϕ(E)| = Mϕ(E)
```

(here: ∂ϕ(E) is Lebesgue measurable and E �→|∂ϕ(E)| is a countably additive Borel measure — the classical Alexandrov facts, see e.g. Figalli, The Monge–Ampère Equation and Its Applications, Thm. 2.3; images of Borel sets under the Borel map T are analytic, hence universally measurable, by Lusin–Sierpiński, and the pushforward identity extends to such sets by squeezing between Borel hulls B₁ ⊆ A ⊆ B₂ with (T_∗µ)(B₂\B₁) = 0). Two finite Borel measures with Mϕ ≥ µ setwise and Mϕ(Rⁿ) ≤ µ(Rⁿ) coincide (pass to complements). Hence Mϕ = e⁻^ϕdx. Moreover ∇ϕ(Rⁿ) = K: once Proposition 2.2 below gives smoothness and strict convexity (it uses only the Alexandrov form just proved and the local pinching of e⁻^ϕ), U := ∇ϕ(Rⁿ) ⊆ K is open with |K \ U| = 0 (pushforward), and an open subset of K of full measure has closure containing int K, hence equal to K. (c) In the necessity computation below no pointwise decay is needed: g := e⁻^ϕ ∈ L¹(Rⁿ) (its pushforward is **1_K** dy, of finite mass), and |∇g| = |∇ϕ| e⁻^ϕ ≤ max_y_∈_K |y| e⁻^ϕ ∈ L¹ since all subgradients lie in K by (b); hence g ∈ W ¹,¹(Rⁿ), and for cutoffs χ_R(x) = χ(x/R),

|| ≤ _(∥∇)_χ_∥_∞ ∫

g ∂_iχ_R

_R _{_R_(≤|)_x_(|≤)₂_R_} g → 0, so _R_n ∂_ig = 0 for each i. Variationally one minimizes 1 ∫

J(ϕ) = _(vol)_K _K ϕ∗dy − log e⁻^ϕdx, which is invariant under ϕ �→ ϕ + c (the two terms shift by −c and +c) and — precisely because b(K) = 0 — under translations ϕ �→ ϕ(· − x₀) (which add ⟨x₀, b(K)⟩ to the first term); writing ψ = ϕ∗, J is convex along linear interpolation of ψ (by Prékopa–Leindler, ψ �→ log e⁻^ψ∗dx is concave) and coercive after a John normalization, and its Euler–Lagrange equation — after normalizing e⁻^ϕ = vol K by the ϕ �→ ϕ + c invariance — is the stated moment-measure equation. Necessity: 0 = ∇(e⁻^ϕ)dx = − ∇ϕ e⁻^ϕdx = − _K y dy.

**Proposition 2.2 (Regularity).** The ϕ of Theorem 2.1 is smooth and strictly convex, with D²ϕ > 0.

Proof. ϕ is convex finite on Rⁿ, hence locally Lipschitz, so f = e⁻^ϕ is locally Lipschitz and locally pinched between positive constants. If ϕ were not strictly convex, it would agree with a supporting affine ℓ on a closed convex set W with more than one point; by Caffarelli’s localization theorem (Caffarelli, A localization property of viscosity solutions to the Monge–Ampère equation and their strict convexity, Ann. of Math. **131** (1990): if 0 < λ ≤ Mϕ ≤ Λ locally, the contact set of a supporting affine function has no exposed points in the interior of the domain) W has no exposed point in the (here: full) domain — the density e⁻^ϕ is pinched between positive constants on every section compactly contained in Rⁿ, as that theorem requires; by Straszewicz’s theorem (exposed points are dense in the extreme points of a closed convex set) W then has no extreme point either, and a closed convex set with more than one point and no extreme point contains a line x₀ + Rv (Rockafellar, Thm. 18.5). For any x and any subgradient y ∈ ∂ϕ(x), comparing the affine-in-t functions ℓ(x₀ + tv) = ϕ(x₀ + tv) ≥ ϕ(x) + ⟨y, x₀ + tv − x⟩ forces ⟨y, v⟩ = ⟨∇ℓ, v⟩; thus ∇ϕ(Rⁿ) lies in a hyperplane H — but then the pushforward (∇ϕ)_∗(e⁻^ϕdx) = **1_K** dy would be carried by H, while |K| > 0: contradiction. Caffarelli’s interior theory (strictly convex Alexandrov solutions with locally Hölder, locally pinched right-hand side are C²^(,α) _(loc); see Figalli’s monograph, Thms. 4.20 and 4.42) then gives C²^(,α) _(loc), and bootstrapping the now uniformly elliptic equation with smooth dependence gives C∞; det D²ϕ > 0 with D²ϕ ≥ 0 gives D²ϕ > 0.

From now on K satisfies (i)+(ii), ϕ is the potential above, and

V := vol(K), τ := (n!V )¹^(/n), Φ₀ := ϕ ◦ L.

The inequality to prove is τ ≤ n + 1.

**Lemma 2.3.** (a) _R_n e⁻^ϕdx = V. (b) ϕ(x) ≤ ϕ(0) + h_K(x) for all x, h_K the support function.

- (c) Φ₀ ∈ C∞(T) is strictly psh and, with m := m_Φ₀,

```
                                    ∫
       1
m =                   m(T) = V,       e⁻^Φ⁰µ_Ω = (2π)ⁿV.          (2.1)
     (2π)n e⁻^Φ⁰µ^Ω,
                                     T
                                                ∫ ₁
```

Proof. (a) Total masses in (∇ϕ)_∗(e⁻^ϕdx) = **1_K**dy. (b) ϕ(x) − ϕ(0) = ₀ ⟨∇ϕ(tx), x⟩dt ≤ h_K(x) since ∇ϕ ∈ K. (c) Lemma 1.1 and the equation give (i∂ ¯∂Φ₀)ⁿ = n!e⁻^Φ⁰µ_Ω; integrate using (1.1) and (a).

Write β := m/V, a probability measure; dβ = e⁻^Φ⁰µ_Ω/((2π)ⁿV ).

**Lemma 2.4 (Legendre package).** Let ϕ∗(y) := sup_x(⟨x, y⟩− ϕ(x)) be the Legendre transform. Then: (a) 0 = b(K) ∈ int K. (b) int K ⊆ dom ϕ∗ ⊆ K, so int dom ϕ∗ = int K, and ϕ∗ is convex, locally bounded on int K. Moreover ϕ is proper: for every r with ¯B(0, r) ⊂ int K there is C_r with ϕ(x) ≥ r|x| − C_r. (c) ∇ϕ: Rⁿ → int K is a C∞ diffeomorphism; ϕ∗ ∈ C∞(int K) with ∇ϕ∗ = (∇ϕ)⁻¹ and D²ϕ∗(y) = D²ϕ(x))⁻¹ at y = ∇ϕ(x); ∇ϕ∗ maps int K **onto** Rⁿ and is proper: if y_k → y∗ ∈ ∂K then |∇ϕ∗(y_k)| →∞. (d) ϕ(x) = sup_y_∈_(int)_K ⟨x, y⟩− ϕ∗(y) for every x.

Proof. (a) If 0 /∈ int K, a supporting hyperplane at 0 gives a unit u with ⟨u, y⟩≤ 0 on K; since |K| > 0, K̸ ⊆{⟨u, ·⟩ = 0}, so ⟨u, y⟩ < 0 on a set of positive measure, whence ⟨u, b(K)⟩ < 0 — contradicting b(K) = 0.

- (b) If y /∈ K, pick a unit u with ⟨u, y⟩ > h_K(u); by Lemma 2.3(b), ϕ(tu) ≤ ϕ(0) + t h_K(u), so ϕ∗(y) ≥ sup_(t>)₀ t⟨u, y⟩− ϕ(0) − t h_K(u) = +∞. If y ∈ int K: since ∇ϕ(Rⁿ) is dense in K (Theorem 2.1) we may choose y₀,..., y_n ∈∇ϕ(Rⁿ), y_i = ∇ϕ(x_i), whose convex hull contains B(y, δ) for some δ > 0; the gradient inequalities ϕ(x) ≥ ϕ(x_i) + ⟨y_i, x − x_i⟩ give ϕ(x) ≥ max_i⟨y_i, x⟩− C ≥⟨y, x⟩ + δ|x| − C (as y + δ ^x

_|_x_| ∈ conv{y_i}), whence ϕ∗(y) ≤ C < ∞, locally uniformly near y. The same estimate with y = 0 and δ = r is the properness claim.

- (c) ∇ϕ is injective (⟨∇ϕ(x₁) −∇ϕ(x₂), x₁ − x₂⟩ > 0 by strict convexity) and a local diffeomorphism (D²ϕ > 0, inverse function theorem), so U := ∇ϕ(Rⁿ) is open, U ⊆ K, hence U ⊆ int K. Conversely for y ∈ int K = int dom ϕ∗ the subdifferential ∂ϕ∗(y) is nonempty (Rockafellar, Thm. 23.4), and x ∈ ∂ϕ∗(y) ⇐⇒ y ∈ ∂ϕ(x) = {∇ϕ(x)} (the inversion rule, Rockafellar, Thm. 23.5), so y ∈ U: thus U = int K and ∇ϕ: Rⁿ → int K is a smooth bijective local diffeomorphism, i.e. a diffeomorphism. Its inverse is ∇ϕ∗ (by the inversion rule ∂ϕ∗(y) = {(∇ϕ)⁻¹(y)}, a single point, so ϕ∗ is differentiable on int K with that gradient, and smoothness follows from the inverse function theorem), and differentiating ∇ϕ∗ ◦∇ϕ = id gives D²ϕ∗(y) = (D²ϕ(x))⁻¹. Surjectivity of ∇ϕ∗ is the bijectivity just proved. Properness: if y_k → y∗ ∈ ∂K while x_k := ∇ϕ∗(y_k) stays in a compact set, a subsequence x_k → ¯x gives ∇ϕ(¯x) = y∗ ∈ ∂K — contradicting ∇ϕ(Rⁿ) = int K.
- (d) ϕ is convex and continuous, so ϕ = ϕ∗∗ = sup_y_∈_(dom)_ϕ∗(⟨x, y⟩− ϕ∗(y)). For y ∈ dom ϕ∗ and t ∈ (0, 1], y_t := (1 − t)y ∈ int K (segment from the interior point 0, by (a)), and convexity gives ϕ∗(y_t) ≤ (1 − t)ϕ∗(y) + tϕ∗(0), so ⟨x, y_t⟩− ϕ∗(y_t) ≥ (1 − t) ⟨x, y⟩− ϕ∗(y) − tϕ∗(0); letting t ↓ 0 shows the sup over int K is no smaller than over dom ϕ∗.

## 3 The rank-one property

For ψ psh on T let H_ψ := {f ∈O(T): ∥f∥²_ψ := _T |f|²e⁻^ψµ_Ω < ∞}, and for m ∈ Zⁿ, J(m) := _R_n e⟨^(m,x)⟩−^ϕ⁽^x⁾dx.

**Lemma 3.1.** J(0) = V < ∞, and J(m) = ∞ for every m ∈ Zⁿ \ int K.

Proof. By Lemma 2.3(b), e⟨^(m,x)⟩−^ϕ⁽^x⁾ ≥ e⁻^ϕ⁽⁰⁾e⁻^h^K′⁽^x⁾ with K′ = K − m. If m /∈ intK then 0 /∈ intK′, so some unit u has h_K′(u) ≤ 0; on Σ := {tu + w: t ≥ 0, |w| ≤ 1}, subadditivity gives h_K′(tu + w) ≤ t h_K′(u) + h_K′(w) ≤ c := max_|_w_(|≤)₁ h_K′(w), so the integrand is ≥ e⁻^ϕ⁽⁰⁾⁻^c > 0 on a set of infinite measure. (The statement holds for every real m /∈ intK; the lattice plays no role here.)

**Lemma 3.2 (Rank one).** If int K ∩ Zⁿ = {0} then H_Φ₀ = C · 1.

Proof. Expand f = ∑_m_∈_Z_n c_mz^m (the Laurent expansion of a holomorphic function on the Reinhardt domain (C∗)ⁿ, converging locally uniformly; see e.g. Range, Holomorphic Functions and Integral Representations in Several Complex Variables, II.1). The weight is θ- independent and |z^m|² = e⟨^(m,x)⟩, so for compact E ⊂ Rⁿ, Parseval in θ gives _L₋₁₍_E₎ |f|²e⁻^Φ⁰µ_Ω = (2π)ⁿ ∑_m |c_m|² ∫_E e⟨^(m,x)⟩−^ϕdx; let E ↑ Rⁿ: ∥f∥²_Φ₀ = (2π)ⁿ ∑_m |c_m|²J(m). Finiteness kills every c_m with J(m) = ∞, i.e. all m̸ = 0 by Lemma 3.1 and (ii). And ∥1∥²_Φ₀ = (2π)ⁿV < ∞.

## 4 Envelopes with prescribed Lelong number

Fix a base point p ∈ T. (The standard choice is p = (1,..., 1); all constructions below depend on p, and in Part II we will vary p, every choice being admissible. By invariance of Φ₀ under the compact torus, constructions at p and at p′ with L(p) = L(p′) are carried to each other by the rotation z �→ (e^(iα)^jz_j).)

For open Ω ⊆ T containing p (the letter Ω is used for open subsets of T in this section only; no confusion with the holomorphic form Ω of Section 1 will arise) put

```
                                                 (         )_∗
F_λ(Ω) := {Γ ∈ PSH(Ω) : Γ ≤ Φ₀, ν_p(Γ) ≥ λ}, P ^Ω _λ := sup Γ , P_λ := P ^T_λ ,
                                                   Γ∈F_λ(Ω)
```

with sup ∅ := −∞. Fix once and for all r₀ ∈ (0, ¹₂] with B(p, r₀) ⊂ T and M₀ := sup_B₍_(p,r)₀₎ Φ₀ < ∞.

**Lemma 4.1.** (a) P₀ = Φ₀; P ^Ω

_λ ≤ Φ₀; λ �→ P Ω

_λ is nonincreasing. (b) (Uniform singularity bound; for Ω ⊇ B(p, r₀), which holds in every use below) Every Γ ∈F_λ(Ω), and P ^Ω _λ itself, satisfies Γ ≤ λ log |^z⁻^p|² + M₀ on B(p, r₀); in particular ν_p(P ^Ω

_λ) ≥ λ and P Ω

_λ ∈F_λ(Ω) whenever

r²₀

P ^Ω

_λ̸ ≡−∞. (c) (Concavity) For fixed z, λ �→ P Ω

_λ (z) is concave on [0, ∞). (d) (Interval property) If P_λ₁(z) = Φ₀(z) and 0 ≤ λ ≤ λ₁ then P_λ(z) = Φ₀(z).

Proof. (a) Φ₀ ∈F₀; the bound P ^Ω

_λ ≤ Φ₀ survives regularization because Φ₀ is continuous. (b) For each r < r₀, Γ is psh on a neighbourhood of B(p, r) ⊂ Ω with Γ ≤ Φ₀ ≤ M₀ there, so Lemma 1.4 gives Γ ≤ λ log |^z⁻^p|² + M₀ on B(p, r); let r ↑ r₀. The continuous majorant passes to the regularized sup; the converse part of Lemma 1.4 gives ν_p ≥ λ. (c) If Γ_i ∈F_λ_i, then (1−t)Γ₀+tΓ₁ ∈F₍₁₋_t₎_λ₀₊_(tλ)₁ by Lemma 1.4; take sups and use that regularization changes nothing off a pluripolar, hence Lebesgue-null, set (Choquet’s lemma plus Bedford–Taylor: negligible sets are pluripolar), then extend the a.e. inequality u ≥ v between psh functions to everywhere via v(z) ≤−_B₍_(z,r)₎ v ≤−_B₍_(z,r)₎ u ↓ u(z) as r ↓ 0. (Degenerate ≡−∞ cases are trivially consistent.)

r²

- (d) Interpolate λ = (1 − ^λ) · 0 + ^λ λ₁ in (c).

λ₁

λ₁

**Definition 4.2.** C_λ := {P_λ = Φ₀} (closed, since P_λ − Φ₀ is u.s.c.), and

λ∗(z) := sup{λ ∈ [0, τ): z ∈ C_λ} ∈ [0, τ] (sup ∅ := 0; C₀ = T).

**Lemma 4.3.** λ∗ is Borel, {λ∗ > λ} ⊆ C_λ ⊆{λ∗ ≥ λ} for λ ∈ (0, τ), and for every finite Borel measure µ,

```
∫       ∫ _τ
  λ∗dµ = µ(C_λ) dλ.
 T       0
```

Proof. By Lemma 4.1(d) the sup defining λ∗ may be taken over rational λ, so {λ∗ > c} = _λ_∈_Q_∩₍_(c,τ)₎ C_λ for every c ∈ [0, τ) (and {λ∗ > c} = ∅ for c ≥ τ); hence λ∗ is Borel, and

∫ _τ

∫ _τ

the inclusions hold. Layer-cake: λ∗dµ = ₀ µ({λ∗ > λ})dλ = ₀ µ({λ∗ ≥ λ})dλ (the two integrands differ only at the at most countably many atoms of the law of λ∗), and both ends

∫ _τ

sandwich ₀ µ(C_λ)dλ; each integrand, being monotone in λ, is measurable.

## 5 The ray and the convexity engine

**Construction 5.1.** On X := H × T, H := {ζ: Re ζ > 0}, define

U(ζ, z) := sup P_λ(z) + Re ζ (λ − τ), Ψ := U∗ (joint u.s.c. regularization).

λ∈[0,τ]

U, hence Ψ, depends only on s := Re ζ; write Ψ_s(z).

**Lemma 5.2.** (a) Ψ is psh on X; each Ψ_s is psh on T. (b) Φ₀ − sτ ≤ Ψ_s ≤ Φ₀; s �→ Ψ_s(z) is convex and nonincreasing; and the Danskin bound holds:

Ψ_s(z) ≥ Φ₀(z) + s(λ∗(z) − τ) (z ∈ T, s > 0). (5.1)

- (c) (Well bound) For s > 0: Ψ_s ≤ M₀ − sτ on B_s := {|z − p| < r₀e⁻^(s/)²}.

Proof. (a) Each (ζ, z) �→ P_λ(z) + Reζ(λ − τ) with P_λ̸ ≡−∞ is psh on X (the λ’s with P_λ ≡−∞ may be discarded from the family without changing the sup — the λ = 0 term is present), and the family is locally bounded above by Φ₀; so Ψ = U∗ is psh unless ≡−∞, excluded by U ≥ Φ₀ − sτ. Since U is invariant under ζ �→ ζ + it and this symmetry commutes with the local lim sup regularization, Ψ depends only on s = Re ζ, as claimed in Construction 5.1. (b) Φ₀ − sτ ≤ U ≤ Φ₀ pointwise; continuity of Φ₀ preserves the upper bound under regularization. Convexity: for fixed z, s �→ U(s, z) is a sup of affine functions with slopes λ − τ ≤ 0, hence convex nonincreasing; regularize jointly (for s₀ = (1 − t)s₁ + ts₂ and (s, z) → (s₀, z₀), write s′_i = s_i + (s − s₀), use U(s, z) ≤ (1 − t)U(s′₁, z) + tU(s′₂, z), and take lim sup). Monotonicity of s �→ Ψ_s(z) then follows for free: a finite convex function on (0, ∞) that is bounded above (here by Φ₀(z)) is nonincreasing. (5.1): for λ < λ∗(z), z ∈ C_λ (Lemma 4.1(d)), so Ψ_s(z) ≥ U(s, z) ≥ Φ₀(z) + s(λ − τ); let λ ↑ λ∗(z). (c) For z ∈ B_s and any λ ∈ [0, τ], Lemma 4.1(b) gives P_λ(z) + s(λ − τ) ≤ λ(log |^z⁻^p|² + s) + M₀ − sτ ≤ M₀ − sτ, the bracket being ≤ 0 on B_s. The set

r²₀

{(s, z): z ∈ B_s} is open in (0, ∞) × T, so the bound survives joint regularization.

Define

```
           ∫
                                           (       )
g(s) := − log e⁻^Ψ^sµ_Ω (s > 0), g(0) := − log (2π)ⁿV .
            T
```

By Lemma 5.2(b) and (2.1), e⁻^Φ⁰ ≤ e⁻^Ψ^s ≤ e^(sτ)e⁻^Φ⁰, so g is finite and

|g(s) − g(0)| ≤ sτ. (5.2)

**Theorem 5.3 (Berndtsson).** Let D ⊆ C_ζ × Cⁿ_z be pseudoconvex and φ psh on D. For ζ in the base let K_ζ(z, w) be the Bergman kernel of the holomorphic functions on the fiber D_ζ square-integrable against e⁻^φ⁽^(ζ,)·⁾dV. Then log K_ζ(z, z) is psh (or ≡−∞) on D.

We use Theorem 5.3 for weights that are merely upper semicontinuous psh (our φ below). This is covered by the theorem as published: Berndtsson (Ann. Inst. Fourier **56** (2006), Theorem 1.1) assumes only that the weight is plurisubharmonic on the pseudoconvex domain D — no smoothness or boundedness — and that the domain is pseudoconvex; we cite it in exactly that generality.

**Theorem 5.4 (Rank-one convexity).** If H_Φ₀ = C · 1, then g is convex on [0, ∞).

Proof. **Step 1.** For s > 0: Ψ_s ≤ Φ₀ gives ∥f∥_Φ₀ ≤∥f∥_Ψ_s, so H_Ψ_s ⊆H_Φ₀ = C · 1; and 1 ∈H_Ψ_s since e⁻^Ψ^sµ_Ω ≤ e^(sτ)(2π)ⁿV. So H_Ψ_s = C · 1.

**Step 2.** For R > 0 let A_R := {e⁻^R < |t| < e^R}, D_R := Aⁿ_R ⋐ T, and on the pseudoconvex D⁽^R⁾ := {Reζ > 0}×D_R take the psh weight φ(ζ, z) := Ψ(ζ, z)+∑_i log |z_i|². By (1.1), e⁻^Ψ^sµ_Ω =

∫D_R

2ⁿe⁻^φdV, so |f|²e⁻^φ⁽^(ζ,)·⁾dV = 2⁻ⁿ ∫ |f|²e⁻^Ψ^sµ_Ω. Theorem 5.3 makes log K⁽^R⁾(z, z) psh on D⁽^R⁾; it depends only on Reζ.

ζ

D_R

∫D_R

**Step 3.** Write ∥f∥²_D_R_(,ζ) := |f|²e⁻^φ⁽^(ζ,)·⁾dV, and ∥f∥²_(T,ζ) for the integral over T, = 2⁻ⁿ∥f∥²_Ψ_s. Since K_ζ(z₀, z₀) = sup{|f(z₀)|²: ∥f∥≤ 1} and norms increase with the domain, K_ζ⁽^R⁾(z₀, z₀) ≥ ^K⁽^R′⁾(z₀, z₀) ≥ K^T_ζ (z₀, z₀) for R < R′, where K^T is the kernel of H_Ψ_s in the norm ∥· ∥_(T,ζ). Note

ζ

K⁽^R⁾(z₀, z₀) > 0 (constants are candidates of finite norm), so we may take extremals f_R with

ζ

∥f_R∥_D_R_(,ζ) = 1, |f_R(z₀)|² = K⁽^R⁾(z₀, z₀) (attained: the weight is bounded above on compacts of D_R, so a maximizing sequence in the unit ball is locally uniformly bounded; Montel and Fatou produce a maximizer in the unit ball). On any fixed D_R₁ the weight is bounded above, so

ζ

_D_R₁ |f_R|²dV is bounded uniformly in R > R₁; the sub-mean-value property bounds |f_R| locally uniformly on D_R₁; a diagonal extraction over the exhaustion {D_R₁}_R₁_∈_N and Montel give a subsequence → F ∈O(T) locally uniformly, and Fatou on each D_R₁ followed by monotone convergence gives ∥F∥_(T,ζ) ≤ 1, so F ∈H_Ψ_s = C · 1 and |F(z₀)|² = lim_R K_ζ⁽^R⁾(z₀, z₀) ≤ K^T_ζ (z₀, z₀) (the full limit exists and equals the subsequential one by monotonicity in R). Hence

```
                                 1
K⁽^R⁾(z, z) ↓ K^T_ζ (z, z) =             = 2ⁿe^g⁽^s⁾,
  ζ
                          2−n ∫_T e⁻^Ψ^sµ_Ω
```

the kernel of the line C·1. A decreasing limit of psh functions being psh, (ζ, z) �→ n log 2+g(Reζ) is psh; a subharmonic function of ζ depending only on Reζ is convex in it. So g is convex on (0, ∞), and (5.2) extends convexity to [0, ∞) by continuity at 0.

**Lemma 5.5 (Well estimate).** There is C with g(s) ≤−(τ − n)s + C for all s ≥ 0.

Proof. By Lemma 5.2(c), _T e⁻^Ψ^sµ_Ω ≥ e^(sτ)⁻^M⁰µ_Ω(B_s). On B(p, r₀) the quantities |z_j| are bounded above by R_p := max_j sup_B₍_(p,r)₀₎ |z_j| < ∞, so (1.1) gives µ_Ω ≥ c₀(p) dV with c₀(p) = ²ⁿ^R⁻²ⁿ, whence µ_Ω(B_s) ≥ c₀(p)c₂_nr²ⁿ

₀ e⁻^(ns) (c₂_n = unit-ball volume; for the standard p =

p

(1,..., 1) and r₀ ≤ ¹₂ one may take c₀ = 2ⁿ(3/2)⁻²ⁿ). Take logs; C depends on p but the slope −(τ − n) does not. (The proof gives s > 0; the case s = 0 follows by letting s ↓ 0 using the continuity (5.2).)

**Proposition 5.6.** If H_Φ₀ = C · 1 then _T λ∗dβ ≤ n.

Proof. By convexity the difference quotient q(s) = ^g⁽^s⁾⁻_s^g⁽⁰⁾ is nondecreasing; Lemma 5.5 gives lim sup_s_(→∞) q(s) ≤−(τ − n), hence

```
q(s) ≤−(τ − n) (s > 0).                              (5.3)
                    ∫
```

From (5.1), e⁻^Ψ^s ≤ e⁻^Φ⁰e^s⁽^τ⁻^λ∗⁾, so g(s) − g(0) ≥− log _T e^s⁽^τ⁻^λ∗⁾dβ. With X := τ − λ∗ ∈ [0, τ] (bounded Borel, by Lemma 4.3) and s ↓ 0: e^(sX)dβ = 1 + s Xdβ + O(s²) (uniformly, since e^(sX) ≤ 1 + sX + ^s²^τ²

₂ e^(sτ)) while, by (5.3), e^(sX)dβ ≥ e^s⁽^τ⁻ⁿ⁾ ≥ 1 + s(τ − n) (valid for either sign of τ − n); divide by s and let s ↓ 0: Xdβ ≥ τ − n, i.e. λ∗dβ ≤ n.

## 6 The equilibrium mass bound

**Theorem 6.1.** For every λ > 0,

```
 (        ) ≤ λⁿ
m {P_λ < Φ₀}
```

equivalently m(C_λ) ≥ V − λⁿ

n!, n!.

Only smoothness and strict psh-ness of Φ₀ are used. (If P_λ ≡−∞ the convention is {P_λ < Φ₀} = T; the proof below covers this case.) We use the Bedford–Taylor comparison principle in the form: if u, v are locally bounded psh on bounded open Ω and {u < v} ⋐ Ω, then _{_(u\<v)_}(i∂ ¯∂v)ⁿ ≤ _{_(u\<v)_}(i∂ ¯∂u)ⁿ. This follows from the usual boundary form (Bedford–Taylor; Guedj–Zeriahi, Degenerate Complex Monge–Ampère Equations, Cor. 3.30): choose open Ω′ with {u < v} ⊂ Ω′ ⋐ Ω; then u ≥ v on a neighbourhood of ∂Ω′, i.e. lim inf_z_→_∂_Ω′(u − v) ≥ 0, and the boundary form applies on Ω′. We also use Bedford–Taylor decreasing convergence, plurifine locality in the precise form **1_{_(u>v)_}**(i∂ ¯∂ max(u, v))ⁿ = **1_{_(u>v)_}**(i∂ ¯∂u)ⁿ for locally bounded psh u, v — valid for the possibly non-open set {u > v} (Bedford–Taylor 1987; Guedj–Zeriahi, Prop. 3.27) — the Perron–Bremermann solution on balls (existence, continuity and maximality: Bremermann, Walsh, Bedford–Taylor), the gluing lemma, and the Green function g_A(·, a) of a plane annulus. We record once the normalization (i∂ ¯∂ log |z − p|²)ⁿ = (2π)ⁿδ_p, consistent with Lemma 1.3(c) and with the Lelong convention of Lemma 1.4.

### 6.1 Bounded envelopes and Green bounds

Fix λ > 0 and R so large that B(p, r₀) ⋐ D_R = Aⁿ_R. Put

```
u := P ^D^R, σ_R(z) := 2 max g_A_R(z_j, p_j) ∈ PSH(D_R), σ_R ≤ 0,
      λ
                      1≤j≤n
```

where p = (p₁,..., p_n); for the standard p = (1,..., 1), σ_R(z) = 2 max_j g_A_R(z_j, 1).

**Lemma 6.2.** Let C_R := max_j max_t_∈_(∂A)_R log |t − p_j|, M_R := sup_D_R Φ₀, C′ := λ(log n + 2C_R) − inf_D_R Φ₀. (a) ν_p(σ_R) = 1 and σ_R(z) ≥ log |^z⁻^p|² − 2C_R on D_R. (b) For every ε > 0 there is compact D′ ⊂ D_R with σ_R > −ε on D_R \ D′. (c) Φ₀ + λσ_R ∈F_λ(D_R); consequently

n

Φ₀ + λσ_R ≤ u ≤ Φ₀ on D_R, u(z) ≥ λ log |z − p|² − C′, (6.1)

so u ∈F_λ(D_R), u is locally bounded on D_R \ {p}, and for j > 0,

```
                                   _j = M_R + C′ − j
{u ≤ Φ₀ − j} ⊆ B(p, r_j) ∩ D_R, log r²              (r_j ↓ 0)
                                            λ
```

(only large j, for which B(p, r_j) ⊂ D_R, will be used).

Proof. (a) h_j := g_A_R(·, p_j) − log | · −p_j| has a removable singularity at p_j, hence extends harmonically across p_j; since the two boundary circles of A_R are regular, g_A_R(·, p_j) extends continuously to A_R with boundary value 0, so h_j is continuous on A_R with h_j = − log |t − p_j| ≥−C_R on ∂A_R; thus h_j ≥−C_R by the minimum principle. Near p, σ_R = log(max_j |z_j − p_j|²) + O(1) and _n¹|z − p|² ≤ max_j |z_j − p_j|² ≤|z − p|², so ν_p(σ_R) = 1 and the global lower bound follows. (b) g_A_R(·, p_j) is continuous up to ∂A_R where it vanishes; pick compact A′_j ⊂ A_R with g_A_R(·, p_j) > −ε/2 outside A′_j, and let D′ = ∏ A′_j: if z /∈ D′ then some z_j /∈ A′_j and σ_R(z) ≥ 2g_A_R(z_j, p_j) > −ε. (c) Φ₀ + λσ_R is psh, ≤ Φ₀, with ν_p ≥ λ by (a) (Φ₀ smooth); so it competes, giving the lower bounds; Lemma 4.1(b) gives ν_p(u) ≥ λ. If u(z) ≤ Φ₀(z) − j then λ log |z − p|² − C′ ≤ M_R − j.

### 6.2 Maximality off the contact set

**Lemma 6.3.** (i∂ ¯∂u)ⁿ = 0 on W := {u < Φ₀} \ {p}.

Proof. Fix z₀ ∈ W, ρ′ > 0 with B(z₀, ρ′) ⊂ W, and set δ := min_B₍_z₀_(,ρ)_′₎(Φ₀ − u) > 0 (positive: Φ₀ − u is l.s.c. and > 0 on the compact), A := sup_B₍_z₀_(,ρ)_′₎ ∆Φ₀ (note A > 0 since Φ₀ is strictly psh), r := min(ρ′, 2nδ/A), B := B(z₀, r).

Claim: every w ∈ PSH(B) with lim sup_z_→_ζ w(z) ≤ u(ζ) for all ζ ∈ ∂B satisfies w ≤ u on B. First, w ≤ H_B[Φ₀] − δ where H_B[Φ₀] is the harmonic extension of Φ₀|_(∂B) (as w is subharmonic with boundary values ≤ u ≤ Φ₀ − δ). The function H_B[Φ₀] − Φ₀ − ^A ₄_n(r² −|z − z₀|²) is subharmonic on B (Laplacian = −∆Φ₀ + A ≥ 0 in R²ⁿ) with zero boundary values, hence ≤ 0; so H_B[Φ₀] ≤ Φ₀ + ^(Ar)²

₄_n ≤ Φ₀ + ^δ₂ and w ≤ Φ₀ − ^δ₂ on B. Glue: ˆw := max(w, u) on B, := u elsewhere on D_R; psh by the boundary condition; ˆw ≤ Φ₀; ˆw = u near p (as p /∈ B), so ν_p( ˆw) ≥ λ; hence ˆw ∈F_λ(D_R), so ˆw ≤ P ^D^R = u, i.e. w ≤ u on B.

λ

Now choose continuous h_k ↓ u|_(∂B) (u.s.c. on a compact), and Perron–Bremermann solutions u_k ∈ PSH(B) ∩ C(B), u_k|_(∂B) = h_k, (i∂ ¯∂u_k)ⁿ = 0. Then u ≤ u_k (u competes for data h_k), u_k decreases to some ˜u ≥ u with lim sup_z_→_ζ ˜u ≤ h_k(ζ) ∀k, so ≤ u(ζ); the Claim gives ˜u ≤ u, so u_k ↓ u on B, all bounded on B; Bedford–Taylor decreasing convergence gives (i∂ ¯∂u)ⁿ = lim(i∂ ¯∂u_k)ⁿ = 0 on B. Cover W by such balls; since W is open, hence σ-compact, countably many suffice, and the measure vanishes on W.

### 6.3 The comparison scheme

Proof of Theorem 6.1. Fix λ, ε, δ > 0 and R as above; keep the notation of Lemma 6.2 and set

O := {z ∈ D_R: u(z) < Φ₀(z) − ε} (open), u_j := max(u, Φ₀ − j) ∈ PSH ∩ L∞ _(loc)(D_R).

Step 0 (compact containment). By (6.1) and Lemma 6.2(b) with ε/λ, there is compact D′ with u ≥ Φ₀ − ε off D′; so O ⊆ D′ ⋐ D_R, and {u_j < Φ₀ − ε} = O for j > ε.

Step 1 (global comparison). The comparison principle on D_R for the pair (u_j, Φ₀ − ε) (both locally bounded, {u_j < Φ₀ − ε} = O ⋐ D_R) gives

```
∫              ∫
   (i∂ ¯∂Φ₀)ⁿ ≤ (i∂ ¯∂u_j)ⁿ.                              (6.2)
 O               O
```

Step 2 (localization at p). Split O by {u > Φ₀ − j} and its complement. On D_R \ {p}, u and Φ₀ − j are locally bounded, and plurifine locality gives **1_{_(u>)_Φ₀₋_j_}**(i∂ ¯∂u_j)ⁿ = **1_{_(u>)_Φ₀₋_j_}**(i∂ ¯∂u)ⁿ there; on O \ {p} ⊆ W this vanishes by Lemma 6.3. Also p /∈{u > Φ₀ − j} (u(p) = −∞). By Lemma 6.2(c), O ∩{u ≤ Φ₀ − j} ⊆ B(p, r_j). Hence

```
∫               ∫
   (i∂ ¯∂u_j)ⁿ ≤         (i∂ ¯∂u_j)ⁿ.                             (6.3)
 O                B(p,r_j)
```

Step 3 (model cap). Fix ρ₁ ∈ (0, r₀) with B(p, ρ₁) ⊂ D_R; let M₁, m₁ be the sup and inf of Φ₀ on B(p, ρ₁), ˜λ := (1 + δ)λ,

```
w(z) := ˜λ log |z − p|² + M₁ + 1, w⁽^m⁾ := max(w, −m).
               ρ²₁
```

Choose κ₀ > 0 with 2κ₀˜λ < ¹₂. On the collar {ρ₁e⁻^κ⁰ < |z − p| < ρ₁}, w⁽^m⁾ ≥ w > M₁ + ¹₂ > Φ₀ ≥ u_j, so {w⁽^m⁾ < u_j} ∩ B(p, ρ₁) ⊆ B(p, ρ₁e⁻^κ⁰) ⋐ B(p, ρ₁). For m > j − m₁ we have u_j ≥ m₁ − j > −m on B(p, ρ₁), so {w⁽^m⁾ < u_j} = {w < u_j} there. Comparison on B(p, ρ₁) for (w⁽^m⁾, u_j) plus Lemma 1.3(c) (for large m the mass-carrying sphere of w⁽^m⁾ lies in B(p, ρ₁), total mass ˜λⁿ(2π)ⁿ) give

```
∫                           ∫
                (i∂ ¯∂u_j)ⁿ ≤       (i∂ ¯∂w⁽^m⁾)ⁿ = (1 + δ)ⁿλⁿ(2π)ⁿ.             (6.4)
 {w<u_j}∩B(p,ρ₁)              B(p,ρ₁)
```

Finally B(p, r_j) ⊆{w < u_j} ∩ B(p, ρ₁) for large j: on B(p, r_j) ⊂ B(p, ρ₁), u_j ≥ m₁ − j while w ≤ ˜λ log ^r²_j + M₁ + 1 = (1 + δ)(M_R + C′ − j) + c₁, so w − u_j ≤−δj + O(1) < 0 for j ≥ j₀(δ).

ρ²₁

Fix ε, δ > 0 and (admissible, large) R; take j ≥ max(j₀(δ), ε, j₁) where j₁ ensures r_j < ρ₁; then take m > max(j − m₁, m_∗(j)), with m_∗(j) large enough that the mass-carrying sphere of w⁽^m⁾ lies in B(p, ρ₁). Combining (6.2)–(6.4) for such j, m (the final bound is j, m-free) and dividing by (2π)ⁿn!:

```
  ( λ             ) ≤ (1 + δ)ⁿλⁿ
m {P ^D^R < Φ₀ − ε}
```

(for all admissible R and all ε, δ > 0). (6.5) n!

Step 4 (limits). For R < R′ (taking R ∈ N, say) restriction maps F_λ(D_R′) into F_λ(D_R) and global competitors restrict, so P_λ ≤ P ^D^R′ ≤ P ^D^R on D_R: the pointwise limit Q := lim_R P _λ^D^R ≥

λ

λ

P_λ exists on T. If Q̸ ≡−∞, Q is psh (locally a decreasing limit), ≤ Φ₀, and satisfies the uniform bound of Lemma 4.1(b) (its constants don’t depend on R), so ν_p(Q) ≥ λ, Q ∈F_λ(T), Q ≤ P_λ; in all cases Q = P_λ. Hence {P ^D^R < Φ₀ − ε} ↑{P_λ < Φ₀ − ε}, and letting R ↑∞ in (6.5), then ε ↓ 0, then δ ↓ 0, gives the theorem.

λ

**Remark 6.4.** Taking λ < τ shows m(C_λ) ≥ V − λⁿ/n! > 0, so C_λ̸ = ∅ and P_λ̸ ≡−∞ for λ < τ.

## 7 Proof of the inequality

We now combine the pieces. The standing hypotheses (i)+(ii) are in force: by Lemma 3.2 (hypothesis (ii)), H_Φ₀ = C · 1, so Theorem 5.4 and Proposition 5.6 apply; and by Lemma 2.3 (hypothesis (i), through Theorem 2.1) we have the identities m(T) = V, τ ⁿ = n!V, and m = V β

- the last being precisely the Kähler–Einstein/moment-measure equation (i∂ ¯∂Φ₀)ⁿ = n! e⁻^Φ⁰µ_Ω of (2.1), which identifies the Monge–Ampère normalization of m with the weighted-measure normalization of β. By Lemma 4.3 with µ = m (λ �→ m(C_λ) is monotone by Lemma 4.1(d), hence measurable) and Theorem 6.1,

```
∫          ∫ _τ            ∫ _τ (       )
                                                      τ ⁿ⁺¹      n
   λ∗dm = m(C_λ)dλ ≥            V − λⁿ dλ = V τ −                            (7.1)
 T          0                0       n!             (n + 1)! = n + 1τV,
                  τV
```

using τ ⁿ = n!V (so ^τ ⁿ⁺¹ _n₊₁). By Proposition 5.6 and m = V β,

```
(n+1)! =
                   ∫
                       λ∗dm ≤ nV.                                      (7.2)
                     T
```

Hence ⁿ _n₊₁τV ≤ nV and V > 0, i.e. τ ≤ n + 1:

n! vol(K) ≤ (n + 1)ⁿ. ■

## Part II. The equality case

**Notation for Part II.** We refer to the results of Part I by the following labels. (P1) = the Kähler–Einstein potential package (Theorem 2.1, Proposition 2.2, Lemma 2.3); (P2) = rank-one-ness (Lemma 3.2); (P3) = the envelope bound of Lemma 4.1(b); (P4) = the mass bound (Theorem 6.1); (P5) = the ray package of Section 5; (P6) = the inequality (Section 7); (E1), (E2) = the saturation identities of Proposition 8.2; (F1)–(F9) = the facts recalled at the start of Section 9 ((F1) sandwich/convexity of the ray, (F2) Danskin, (F3) wells, (F4) = (E1)–(E2), (F5) properties of λ∗, (F6) the first-derivative identity of Lemma 9.1(e), (F7) rank-one with Parseval, (F8) the support-function/Legendre facts of Part I (Lemma 2.3(b) and Lemma 2.4), (F9) the extremal-model data); c := ⁿ _n₊₂, N := n + 1, m, β as in Sections 2 and 9.

## 8 Equality: the easy direction and the saturation identities

**Lemma 8.1 (The simplex attains equality).** S = {x: x_j ≥−1, ∑_j x_j ≤ 1} satisfies b(S) = 0, int S ∩ Zⁿ = {0}, and vol(S) = (n + 1)ⁿ/n!.

Proof. S = −**1** + (n + 1)∆ with ∆= conv{0, e₁,..., e_n}: vol(S) = (n + 1)ⁿvol(∆) = (n + 1)ⁿ/n!; the centroid of (n + 1)∆ is the vertex-average ⁰⁺⁽ⁿ⁺¹⁾^e¹_n₊₁⁺···⁺⁽ⁿ⁺¹⁾^eⁿ = **1**, so b(S) = 0. Interior lattice points of (n + 1)∆: int((n + 1)∆) = {y: y_j > 0, ∑_j y_j < n + 1}, and an integer point there has every m_j ≥ 1 and ∑_j m_j ≤ n, forcing m = **1**; translating by −**1**, int S ∩ Zⁿ = {0}.

Assume now, for the rest of Part II, that K satisfies (i), (ii) and

vol(K) = (n + 1)ⁿ

```
     , i.e. τ = n + 1.
n!
                                    λ , C(p)
```

All constructions of Part I are available **for every base point** p ∈ T; we write P ⁽^p⁾ _λ, λ∗_p, Ψ⁽^p⁾ _s, g_p when the dependence matters.

**Proposition 8.2 (Saturation).** For every p ∈ T: (E1) m C⁽^p⁾ = V − λⁿ n! for all but countably many λ ∈ (0, n + 1); equivalently m({P ⁽^p⁾ < Φ₀}) = λⁿ/n! for the same co-countable set of λ. Consequently λ∗_p has under m the exact distribution^λⁿ⁻¹

λ

λ

₍_n₋_(1)!)dλ on [0, n + 1]. (E2) g_p(s) = g_p(0) − (τ − n)s = g_p(0) − s for all s ≥ 0.

Proof. With τ = n + 1 the outer bounds in (7.1)–(7.2) coincide: ⁿ _n₊₁τV = nV. Hence both are equalities:

```
∫ _τ (              )
     m(C_λ) − V + λⁿ dλ = 0,
 0                n!
```

with nonnegative integrand (Theorem 6.1), so m(C_λ) = V − λⁿ/n! for a.e. λ; since λ �→ m(C_λ) is nonincreasing (Lemma 4.1(d)) and the right side is continuous, equality holds at every continuity point of the left side, i.e. off a countable set. For the distributional consequence, write G(λ) := m({λ∗ > λ}), G⁻(λ) := m({λ∗ ≥ λ}), F(λ) := V − λⁿ/n!; by Lemma 4.3, G(λ) ≤ m(C_λ) ≤ G⁻(λ) on (0, τ). Fix λ₀ ∈ (0, τ). Letting λ ↓ λ₀ through values with m(C_λ) = F(λ) (a co-countable, hence dense, set): from {λ∗ ≥ λ} ⊆{λ∗ > λ₀}, F(λ) ≤ G⁻(λ) ≤ G(λ₀), so F(λ₀) ≤ G(λ₀) by continuity of F. Letting λ ↑ λ₀ through such values: {λ∗ ≥ λ₀} ⊆{λ∗ > λ} gives G⁻(λ₀) ≤ G(λ) ≤ m(C_λ) = F(λ), so G⁻(λ₀) ≤ F(λ₀). With G ≤ G⁻, all three coincide: G = G⁻ = F on (0, τ). Thus the survival function of λ∗ under m is exactly V − λⁿ/n!, there are no atoms (none at the endpoints either, by the limits G → V, 0), and the law of λ∗ under m is exactly ^λⁿ⁻¹

₍_n₋_(1)!)dλ on [0, n + 1], of total mass ⁽ⁿ⁺¹⁾ⁿ = V — i.e. the normalized law under β proof of Proposition 5.6, g(s) − g(0) ≥− log e^(sX)dβ = −s Xdβ + O(s²) = −(τ − n)s + O(s²) as s ↓ 0, so the nondecreasing quotient q satisfies q(0⁺) ≥−(τ − n); with (5.3), q ≡−(τ − n), i.e. g is affine with slope −(τ − n) = −1.

n!

| is ^(nλ)ⁿ⁻¹ |  | ₍_n₊₁₎_n dλ. (A byproduct: being squeezed between G and G⁻, in fact m(C_λ) = V − λⁿ/n! for |
| --- | --- | --- |
| every λ ∈ (0, τ).) |  |  |
| ∫ |  | ∫ |
| For (E2): equality in (7.2) reads | λ∗dβ = n, i.e. | X dβ = τ − n with X = τ − λ∗. In the |
|  | ∫ | ∫ |

Sections 9–10 derive from Proposition 8.2, at a single base point p, the exact analytic structure of the contact threshold: the sharp energy bound, the spectral pinching to a real-analytic eigenfunction, and the holomorphy of its gradient field. Section 11 converts this into the Laurent-mode structure of the eigenfunction (11A) and closes the equality case (11B): the unique base-zero theorem, log-affine rigidity of ∇ϕ∗, balance and integrality of the facet data, exclusion of products, and the volume pinch give K = A(S). Section 12 assembles the proof.

## 9 The energy bound at s = 0

Standing notation for Part II: ω₀ := i∂ ¯∂Φ₀, a smooth strictly positive (1, 1)-form; by Lemma 2.3(c), e⁻^Φ⁰µ_Ω = ¹_n_!(i∂ ¯∂Φ₀)ⁿ, i.e. the measure (2π)ⁿm **is** the Riemannian volume ^ω⁰ⁿ _n_! of ω₀; in the log chart below, Ric(ω₀) = −i∂ ¯∂ log det(ϕ_(jk)(x)) = i∂ ¯∂ϕ = ω₀ by det D²ϕ = e⁻^ϕ: (T, ω₀) is Kähler–Einstein with constant 1, noncompact, of finite volume. Set c := ⁿ _n₊₂; fix p ∈ T, write λ∗ = λ∗_p, Ψ = Ψ⁽^p⁾. **Standing assumption of Part II:** τ = n + 1**, so (E1), (E2) of Proposition 8.2 hold for every** p.

Throughout this section we write (9.Fk) for the fact (Fk) from the Notation for Part II; in particular (9.F1) is the sandwich Φ₀ − sτ ≤ Ψ_s ≤ Φ₀ with convexity of the ray (Lemma 5.2(b)), (9.F2) is the Danskin bound (5.1), (9.F5) records 0 ≤ λ∗ ≤ τ with the contact inclusions of Lemma 4.3, (9.F6) is the first-derivative identity ˙Ψ₀+ = λ∗ − τ (proved in Lemma 9.1(e) below), and (9.F9) is the model data for K = S: in the p-centered coordinate on T = C∗ with u = u_p the Fubini–Study potential,

```
    _ω₀ = u(n+1−u)
|¯∂u|²             .                              (9.F9)
           n + 1
```

### 9.0 Conventions

**(C1) Coordinates and frames.** T = (C∗)ⁿ, log coordinates ζ_j with z_j = e^ζ^j, x_j = 2 Re ζ_j = log |z_j|², θ_j = Im ζ_j. The vector fields ∂_ζ_j := z_j∂_z_j, ∂¯_ζ_j := ¯z_j∂_¯_z_j are a **global** holomorphic frame and its conjugate; in (x, θ),

∂_ζ_j = ∂_x_j − ^i₂∂_θ_j, ∂¯_ζ_j = ∂_x_j + ^i₂∂_θ_j.

µ_Ω = dx dθ. Both operators are µ_Ω-divergence free:

```
∫           ∫
   ∂_ζ_jF µ_Ω = ∂¯_ζ_jF µ_Ω = 0 (F ∈ C¹_c (T)).           (C1.1)
 T            T
```

**(C2) Metric and norms.** g_j¯_k := ∂_ζ_j∂¯_ζ_kΦ₀ = ϕ_(jk)(x) > 0 (real symmetric, smooth; D²ϕ > 0 by (P1)). For (1, 0)-fields W = ∑ W ^j∂_ζ_j: |W|²_ω₀ := ∑ g_j¯_kW jW k. For (0, 1)-forms α = ∑ a¯_kd¯ζ_k we set |α|²_ω₀ := |U|²_ω₀, where U is the unique field with a¯_k = ∑_j g_j¯_kU^j; equivalently |α|²_ω₀ = sup_W_̸₌₀ | ∑_k a¯_kW k|²/|W|²_ω₀. For real u, |∂u|²_ω₀ = |¯∂u|²_ω₀.

**(C3) Measures.** dm₀ := e⁻^Φ⁰µ_Ω, m₀(T) = (2π)ⁿ ∫_R_n e⁻^ϕdx = (2π)ⁿV by (P1); m = (2π)⁻ⁿm₀, β = m₀/((2π)ⁿV ).

**(C4) Ray parameter.** σ = s + it ∈ H = {Re σ > 0}; ∂_σ = ¹₂(∂_s − i∂_t), ∂_σ∂_¯_σ = ¹₄(∂²_s + ∂²_t ). On X := H × T the global frame is e₀ := ∂_σ, e_j := ∂_ζ_j, and the reference measure is Vol := ds dt µ_Ω.

Ψ is u.s.c. psh on X, a function of (s, z); Ψ_s(z) := Ψ(s + i0, z); by (9.F1): Φ₀ − sτ ≤ Ψ_s ≤ Φ₀, Ψ₀ = Φ₀, s �→ Ψ_s(z) convex nonincreasing.

**(C5) Distributions** on T (resp. X) are defined against µ_Ω (resp. Vol): e.g. ⟨∂¯_ζ_ku, F⟩ := − _T u ∂¯_ζ_kF µ_Ω. In any simply connected product chart these conventions agree with the standard coordinate ones up to the harmless global constant µ_Ω = 2ⁿ · Leb.

**(C6) Energy.** E₀(u) := _T |¯∂u|²_ω₀dβ if ¯∂u (distributional) is represented by an L²_(loc) form with finite such integral; +∞ otherwise.

**Lemma 9.1** (Pointwise structure in s; measurability)

For every z ∈ T, write F_z(s) := Ψ_s(z).

- (a) F_z is finite, convex, nonincreasing on [0, ∞), Lipschitz with constant τ, F_z(0) = Φ₀(z). The difference quotients v_s(z) := ^Ψ^s⁽^z⁾⁻^Φ⁰⁽^z⁾ ∈ [−τ, 0] are nondecreasing in s, and v₀(z) :=

s

˙Ψ₀+(z) = lim_s_↓₀ v_s(z) = inf_(s>)₀ v_s(z) ∈ [−τ, 0] exists everywhere.

- (b) For s > 0 the one-sided derivatives ˙Ψ_s±(z) exist, are nondecreasing in s, take values in [−τ, 0], satisfy v_s ≤ ˙Ψ_s− ≤ ˙Ψ_s+, and lim_s_↓₀ ˙Ψ_s±(z) = v₀(z). Moreover Ψ_b(z) − Ψ_a(z) = ∫ _b

_a ˙Ψ_u+(z) du for 0 ≤ a ≤ b.

∫ _∞

- (c) There is a unique positive Radon measure ν_z on (0, ∞) with χ dν_z = Ψ_s(z)χ′′(s) ds for all χ ∈ C²_c ((0, ∞)); and ν_z (a, b) = ˙Ψ_b−(z) − ˙Ψ_a+(z) for 0 < a < b, while

0

```
  ( )
ν_z (0, h) = ˙Ψ_h−(z) − v₀(z) (h > 0).                      (9.1.1)
```

- (d) The maps (s, z) �→ Ψ_s(z), v_s(z), ˙Ψ_s±(z) and z �→ v₀(z) are Borel.
- (e) v_s ≥ λ∗ − τ for all s > 0, hence v₀ ≥ λ∗ − τ **pointwise on** T; and v₀ = λ∗ − τ β-a.e. (hence µ_Ω-a.e.).
- (f) For each s ≥ 0, Ψ_s ∈ PSH(T) ∩ L∞ _(loc); Ψ_s → Φ₀ uniformly as s ↓ 0, with ∥Ψ_s − Φ₀∥_∞ ≤ sτ.

Proof. (a) Finiteness, convexity, monotonicity, and the sandwich are (9.F1). Chord slopes of a convex function are nondecreasing; the chord over [0, s] has slope ≥−τ (sandwich) and ≤ 0 (monotonicity), and any chord over [s, s′] ⊂ [0, ∞) has slope between the chord slope over [0, s] and 0; hence all chord slopes lie in [−τ, 0], giving the τ-Lipschitz bound and v_s ∈ [−τ, 0]. Monotonicity of s �→ v_s is convexity; the monotone bounded limit v₀ exists everywhere.

- (b) Standard convex analysis gives existence and monotonicity of ˙Ψ_s±, the bound [−τ, 0] (limits of chord slopes), and v_s ≤ ˙Ψ_s− ≤ ˙Ψ_s+ (chord over [0, s] vs. derivative at s). For the limit as s ↓ 0: for 0 < u < s, ˙Ψ_u+ ≤ ^F^z⁽^s⁾⁻^F^z⁽^u⁾ → v_s as u ↓ 0 (continuity of F_z at 0 from the sandwich), so lim_u_↓₀ ˙Ψ_u+ ≤ inf_s v_s = v₀; conversely ˙Ψ_u+ ≥ v_u ≥ v₀. Squeezing, and ˙Ψ_u− between v_u and ˙Ψ_u+. The FTC holds because F_z is τ-Lipschitz on [0, b], hence absolutely continuous, with a.e. derivative equal to ˙Ψ_u+ (convexity).

s−u

- (c) F_z is locally Lipschitz; integrating by parts once, F_zχ′′ = − F ′_zχ′, where F ′_z is the (a.e.-defined, nondecreasing, bounded) derivative; a second Lebesgue–Stieltjes integration by parts against the right-continuous monotone modification u �→ ˙Ψ_u+ gives − F ′_zχ′ = χ dν_z with ν_z := d( ˙Ψ_·₊). Then ν_z((a, b)) = ˙Ψ_b− − ˙Ψ_a+ is classical, and (9.1.1) follows from (b): lim_a_↓₀ ˙Ψ_a+ = v₀.
- (d) Ψ is u.s.c. on X, hence Borel; (s, z) �→ Ψ_s(z) is Borel (composition with the continuous section s �→ s + i0); v_s is Borel. Since r �→ ^Ψ^s⁺^r⁽^z⁾⁻^Ψ^s⁽^z⁾ is nondecreasing and continuous in r (convex functions are continuous on open intervals), ˙Ψ_s+(z) = inf_r_∈_Q_∩₍₀,₁₎

r

Ψ_s₊_r(z)−Ψ_s(z)

, a

r

Ψ_s(z)−Ψ_s₋_r(z)

countable infimum of Borel functions; similarly ˙Ψ_s−(z) = sup_r_∈_Q_∩₍₀,_(min(1)_(,s)₎₎

- the

r

guard r < s keeps the quotient inside the domain, and each quotient, extended by −∞ for r ≥ s, is a globally defined Borel function of (s, z) — and v₀(z) = inf_r_∈_Q+ v_r(z).

- (e) The Danskin bound (9.F2) gives Ψ_s ≥ Φ₀ + s(λ∗ − τ), i.e. v_s ≥ λ∗ − τ; let s ↓ 0. For the β-a.e. equality we first verify g′(0⁺) = v₀ dβ: writing e⁻^g⁽^s⁾ = _T e⁻^Φ⁰e⁻^(sv)^sµ_Ω, one has || ^e⁻^(svs)⁻¹|| ≤ τe^(sτ) pointwise (from |v_s| ≤ τ) with the finite dominating measure e⁻^Φ⁰µ_Ω, while ^e⁻^(svs)⁽^z⁾⁻¹ →−v₀(z) pointwise (since sv_s = Ψ_s − Φ₀ → 0 and v_s → v₀); dominated convergence on difference quotients gives _(ds)

s

s d || 0₊e−g(s) = − ∫ ∫

```
               _T v₀ e⁻^Φ⁰µ_Ω, i.e. g′(0⁺) = v₀ dβ. By (E2),
∫
```

g′(0⁺) = −1, while (E1) gives (λ∗ − τ)dβ = n − (n + 1) = −1; the integrand v₀ − (λ∗ − τ) is nonnegative with zero integral. Since dβ has smooth positive density w.r.t. µ_Ω, “β-a.e.” = “µ_Ω-a.e.”.

- (f) Ψ_s is the restriction of the psh Ψ to the complex submanifold {s + i0} × T; it is psh or ≡−∞ on the connected T, and the sandwich excludes −∞ and gives local boundedness and the uniform convergence.

**Lemma 9.2** (exact remainder budget)

Let R_h := Ψ_h − Φ₀ − h(λ∗ − τ), h > 0. Then R_h is Borel and

0 ≤ R_h ≤ τh pointwise on T,

(9.2.1)

and there are h₀ = h₀(n) := ¹

₂₍_n₊₁₎ and an explicit C₁ = C₁(n) (e.g. C₁ = (n + 1)³ + 2(n + 1)) such that

|||E_β[R_h] − c2h²||| ≤ C₁h³ (0 < h ≤ h₀). (9.2.2)

Proof. Borel: Lemma 9.1(d) and (9.F5). Lower bound in (9.2.1): Lemma 9.1(e) (v_h ≥ λ∗ − τ).

Upper: R_h = (Ψ_h − Φ₀) + h(τ − λ∗) ≤ h(τ − λ∗) ≤ hτ, using Ψ_h ≤ Φ₀ and 0 ≤ λ∗ ≤ τ (9.F5).

Set X := n + 1 − λ∗ ∈ [0, n + 1] (in this proof only, X denotes this random variable, as in Proposition 5.6 — not the manifold H × T of (C4)). Pointwise, e⁻^Ψ^h = e⁻^Φ⁰ e^(hX)e⁻^R^h, so by (E2) (in the form _T e⁻^Ψ^hµ_Ω = (2π)ⁿV e^h, (9.F4)), dividing by (2π)ⁿV:

```
   [        ]
E_β e^(hX)e⁻^R^h = e^h.                         (9.2.3)
```

All integrands are bounded Borel, so (9.2.3) is a legitimate identity of finite integrals. By (E1) ((9.F4)), λ∗ has law ^(nλ)ⁿ⁻¹

₍_n₊₁₎_n dλ on [0, n + 1] under β; direct integration gives E[λ∗] = n, E[(λ∗)²] = ⁿ

_n₊₂(n + 1)², hence

E[X] = 1, E[X²] = 1 + c.

Taylor with remainder, using 0 ≤ X ≤ n + 1 and e^(hX) ≤ e⁽ⁿ⁺¹⁾^h ≤ e¹/² ≤ 2 for h ≤ h₀:

```
M(h) := E[e^(hX)] = 1 + h + ¹⁺^c ₂ h² + r₁, 0 ≤ r₁ ≤ ^h³₆ E[X³e^(hX)] ≤ ⁽ⁿ⁺¹⁾³ h³,
                                                                 3
```

and e^h = 1 + h + ^h²₂ + r₂, 0 ≤ r₂ ≤ ^h³₃. Hence with C₀ := ⁽ⁿ⁺¹⁾³⁺¹,

```
                                                       3
||| E                            ||| =
   [                   ]
     e^(hX)(1 − e⁻^R^h) − ^c₂h² ||M(h) − e^h − ^c₂h²|| ≤ C₀h³.                           (9.2.4)
```

Now use 1 ≤ e^(hX) and 1 − e⁻^t ≥ t(1 − ^t₂) for t ≥ 0, with t = R_h ≤ τh and ^(τh)

```
                                             ₂ ≤ ¹₄:
 [              ] (         2 )
E e^(hX)(1 − e⁻^R^h) ≥ 1 − ⁽ⁿ⁺¹⁾^h E[R_h],
```

whence, by (9.2.4) and (1 − x)⁻¹ ≤ 1 + 2x for x ≤ ¹₂,

```
        (_c                     )
E[R_h] ≤ ₂h² + C₀h³)(1 + (n + 1)h ≤ ^c₂h² + C₁h³.
```

Conversely 1 − e⁻^R^h ≤ R_h and e^(hX) ≤ e⁽ⁿ⁺¹⁾^h give

```
                  [             ]
E[R_h] ≥ e⁻⁽ⁿ⁺¹⁾^h E e^(hX)(1 − e⁻^R^h) ≥ e⁻⁽ⁿ⁺¹⁾^h(^c₂h² − C₀h³).
```

Two cases. If ^c₂h² − C₀h³ ≥ 0, then multiplying e⁻⁽ⁿ⁺¹⁾^h ≥ 1 − (n + 1)h by the nonnegative bracket,

```
         (          )(_c            c (    C0 + c(n+1))
                                    ₂h2 −
E[R_h] ≥ 1 − (n + 1)h ₂h² − C₀h³) ≥              ₂ h³ ≥ ^c₂h² − C₁h³.
```

If ^c₂h² − C₀h³ < 0, then also ^c₂h² − C₁h³ < 0 ≤ E[R_h] (by (9.2.1) and C₁ > C₀), and the lower bound holds trivially. One checks C₁ = (n + 1)³ + 2(n + 1) suffices for both bounds (since ^c₂ ≤ ¹₂,

C0 ≤ (n+1)³+1

₃, h ≤ h₀ ≤ ¹₂).

**Lemma 9.3** (Tauberian step)

Define, for h > 0,

```
                      ]                             ]
q(h) := E_β[˙Ψ_h₊ − ˙Ψ₀₊ ,   q⁻(h) := E_β[˙Ψ_h₋ − ˙Ψ₀₊ .
```

Then q, q⁻ are well defined with values in [0, τ], q is nondecreasing, q⁻ ≤ q,

```
∫ _h
    q(u) du = E_β[R_h] (h > 0),                       (9.3a)
 0
```

and there are h₁ = h₁(n), C₂ = C₂(n) with

q(h)

|q(h)−ch| ≤ C₂h³/², |q⁻(h)−ch| ≤ C₂h³/² (0 < h ≤ h₁); in particular lim = lim _h

```
              ^q⁻⁽^h⁾ = c.
     h
h↓0        h↓0
               (9.3b)
```

Proof. By Lemma 9.1(b,e), ˜D_u(z) := ˙Ψ_u+(z) − v₀(z) ∈ [0, τ] is jointly Borel (Lemma 9.1(d)), nondecreasing in u; thus q(u) = E_β[ ˜D_u] ∈ [0, τ] is nondecreasing, and q⁻ ≤ q since ˙Ψ_h− ≤ ˙Ψ_h+.

By the FTC of Lemma 9.1(b) with a = 0, for **every** z:

```
                        ∫ _h
Ψ_h(z) − Φ₀(z) − h v₀(z) = ˜D_u(z) du.
                         0
 (                 )
```

The left side equals R_h(z)−h v₀(z)−(λ∗(z)−τ), and the bracket vanishes for β-a.e. z (Lemma 9.1(e), one fixed null set independent of h). Integrating in β and applying Tonelli (nonnegative, jointly Borel) gives (9.3a).

Tauberian step. Fix 0 < ε ≤ 1 and 0 < h ≤ h₁ := h₀/4, so (1 + ε)h ≤ 2h ≤ h₀. By monotonicity and (9.3a), (9.2.2):

```
                                           2(
εh q(h) ≤ ∫ ⁽¹⁺^ε⁾^h q = E[R₍₁₊_ε₎_h] − E[R_h] ≤ ^c 2ε + ε²)h² + 9C₁h³,
           h
                               √
```

hence q(h) ≤ ch + ^c₂εh + ⁹^C¹

_ε h²; choosing ε = h, q(h) ≤ ch + ( ^c₂ + 9C₁)h³/². Similarly

∫ _h

εh q(h) ≥ q ≥ ^c₂(2ε − ε²)h² − 2C₁h³ ⇒ q(h) ≥ ch − ^c₂εh − ²^C¹

_ε h² ≥ ch − ( c₂ + 2C₁)h³/²

(1−ε)h

√

with ε = h. Set C₂ := 1 + 9C₁. For q⁻: q⁻(h) ≤ q(h), and for u < h, ˙Ψ_h− ≥ ˙Ψ_u+ pointwise, so q⁻(h) ≥ sup_(u\<h) q(u) ≥ ch − C₂h³/² (let u ↑ h in the lower bound for q(u)).

**Lemma 9.4** (Coefficient measures of a psh function; Cauchy–Schwarz)

Let Y be either X = H × T (frame e₀ = ∂_σ, e_j = ∂_ζ_j, measure Vol, N = n + 1) or T (frame ∂_ζ_j, measure µ_Ω, N = n), and let u ∈ PSH(Y) ∩ L¹_(loc). Define distributions

T_a¯_b(F) := u ∂_e_a∂_¯_e_bF d(reference measure), F ∈ C∞ _c (Y ).

Y

Then:

- (a) Each T_a¯_b is (represented by) a complex Radon measure; T_a_¯_a ≥ 0; T_b_¯_a = T_a¯_b; for

|  | ( ) |
| --- | --- |
| every relatively compact Borel E the matrix | T_a¯_b(E) _(a,b) is Hermitian positive semidefinite, and |
| 2( ) |  |
| \|T_a¯_b\|(E) ≤ ¹ T_a_¯_a(E) + T_b¯_b(E) . |  |
|  | ( ) |

- (b) With Λ := ∑_a T_a_¯_a and τ_a¯_b := dT_a¯_b/dΛ, the matrix τ_a¯_b(w) is Hermitian psd for Λ-a.e. w.
- (c) For every bounded Borel f ≥ 0 with compact support and bounded Borel fields ξ, η: Y → C^N, all integrals below are finite, the two right-hand factors are ≥ 0, and

```
||| ∫            ||| (∑      ∫           )(∑ ∫               )
 ∑                2
       f ξ^a¯η^b dT_a¯_b ≤     f ξ^a¯ξ^b dT_a¯_b   f η^a¯η^b dT_a¯_b .  (9.4a)
  a,b                     a,b                a,b
```

Proof. (a) In a simply connected product chart the frame is the coordinate frame and the reference measure is 2ⁿ·Lebesgue, so all claims are chart-local statements about the classical Hessian coefficients of a psh function, scaled by a positive constant; distributions defined by the single global formula automatically agree on overlaps. For constant ξ, P(ξ) := ∑ ξ^a¯ξ^bT_a¯_b ≥ 0 as a distribution: positivity is local, and in a chart the Euclidean mollification u ∗ ρ_ε (equivalently, on T = Cⁿ/2πiZⁿ, the global group convolution, which preserves psh since translations are biholomorphic) is smooth psh with pointwise psd complex Hessian, so ∑ ξ^a¯ξ^b∂_a∂¯_b(u ∗ ρ_ε) ≥ 0 pointwise; since u ∗ ρ_ε → u in L¹_(loc), the limit distribution is positive; positive distributions are positive Radon measures (Riesz–Markov). Polarization for the sesquilinear B(ξ, η) = ∑ ξ^a¯η^bT_a¯_b,

```
            3
         4 ∑
B(ξ, η) = ¹ i^k P(ξ + i^kη),
           k=0
```

exhibits every T_a¯_b as a finite combination of positive measures, hence a complex Radon measure. Hermitian symmetry follows from u real and the commuting frame fields. The identity of measures ∑ ξ^a¯ξ^bT_a¯_b = P(ξ) holds because both sides are Radon measures agreeing on C∞ _c; evaluating at any relatively compact Borel E gives psd matrices M(E) = (T_a¯_b(E)); psd Hermitian matrices satisfy |M_(ab)| ≤ √M_(aa)M_(bb) ≤ ¹₂(M_(aa) + M_(bb)), and taking suprema over partitions yields the total-variation bound.

- (b) By (a), T_a¯_b ≪ Λ; for each ξ with coordinates in Q + iQ, the density of P(ξ) w.r.t. Λ, namely ∑ ξ^a¯ξ^bτ_a¯_b, is ≥ 0 Λ-a.e.; discard the countable union of null sets and use continuity of the quadratic form in ξ.
- (c) Write each integral as f (∑ τ_a¯_bξ^a¯η^b)dΛ; finiteness is clear (f bounded with compact support, Λ Radon, fields bounded). Apply, pointwise Λ-a.e., the Cauchy–Schwarz inequality for psd Hermitian forms, then Cauchy–Schwarz in L²(f dΛ).

**Lemma 9.5** (block evaluation on the slab)

Fix a smooth compactly supported (1, 0)-field W on T; fix ρ ∈ C∞

```
              _c (T) with 0 ≤ ρ ≤ 1, ρ ≡ 1
∫
```

on a neighborhood of supp W; fix κ ∈ C∞ _c (R), κ ≥ 0, κ dt = 1. Fix h > 0 and for 0 < δ < h/2

let χ_δ ∈ C∞ _c ((0, h)), 0 ≤ χ_δ ≤ 1, be the edge cutoff χ_δ(s) = ψ(s/δ)ψ((h − s)/δ), where ψ ∈ C∞, ψ ≡ 0 on (−∞, ¹₄], ψ ≡ 1 on [³₄, ∞), 0 ≤ ψ′ ≤ 4; then χ′_δ ds = µ⁺ _δ with probability measures _δ − µ⁻

µ⁺

_δ on (0, ³^δ₄] and µ⁻

_δ on [h − ³^δ₄, h).

Let T_a¯_b be the coefficient measures (Lemma 9.4) of Ψ on X, and set f := χ_δ(s)κ(t)ρ(z)e⁻^Φ⁰⁽^z⁾ ∈ C∞ _c (X), f ≥ 0. Define

```
     ∫                     ∫                       ∫
                        ∑                      ∑
A_δ := f dT_σ_¯_σ, M_δ :=    f W ^k dT_σ¯_k, B_δ :=  f W ^jW ^k dT_j¯_k,
                         k                      j,k
```

and on T: G_k := e⁻^Φ⁰W ^k, H_(jk) := e⁻^Φ⁰W ^jW ^k (note ρG_k = G_k, ρH_(jk) = H_(jk)),

```
            ∫                                       ∫
        ∑                                        ∑
L(s) :=        v_s ∂¯_ζ_kG_k µ_Ω (s > 0), L(0) :=       v₀ ∂¯_ζ_kG_k µ_Ω,
             T                                        T
         k                                        k
                              ∫
                          ∑
                  b(s) :=        Ψ_s ∂_ζ_j∂¯_ζ_kH_(jk) µ_Ω.
                               T
                          j,k
```

Then:

1

)µ_Ω = (2π)ⁿV

- (i) 0 ≤ A_δ = 1 ρe⁻^Φ⁰ χ_δ dν_z µ_Ω ≤ e⁻^Φ⁰(˙Ψ_h₋ − v₀ q⁻(h) ≤ 4 _T

4 _T

4

(2π)ⁿV q(h).

4

∫ _∞

−h

- (ii) M_δ = 1 χ′_δ(s) s L(s) ds −−−→ 2 L(h). Moreover |L(s)| ≤ τC_W with C_W :=

δ↓0

2 ₀

_k ∥∂¯_ζ_kG_k∥_L1₍_µ_Ω₎ < ∞; L is continuous on (0, ∞); and L(s) →L(0) as s ↓ 0.

- (iii) b ≥ 0 on [0, ∞), |b(s) − b(0)| ≤ sτC′_W with C′_W := ∑_(j,k) ∥∂_ζ_j∂¯_ζ_kH_(jk)∥_L1₍_µ_Ω₎ < ∞,

b(0) = |W|²_ω₀ e⁻^Φ⁰µ_Ω = |W|²_ω₀ dm₀,

T

T

∫ _∞

W

and 0 ≤ B_δ = χ_δ(s) b(s) ds ≤ h b(0) + τC′ h².

2

0

Proof. Throughout, each quantity equals the distribution T_a¯_b applied to a smooth compactly supported test function (the measure represents the distribution), and the defining double integrals converge absolutely (Ψ is bounded on the compact support by sup_(supp) |Φ₀| + hτ), so Fubini applies freely.

- (i) With F = χ_δκ G, G := ρe⁻^Φ⁰: ∂_σ∂_¯_σF = ¹⁴ ⁽^χ′′_δκ + χ_δκ′′)G. Integrating in t first and using that Ψ is t-independent, κ′′ = 0, κ = 1:

```
      ∫     [ ∫ _∞          ]         ∫ [ ∫      ]
A_δ = 1 G(z)     χ′′_δ(s) Ψ_s(z) ds µ_Ω(dz) = 1 G χ_δ dν_z µ_Ω,
     4 _T     0                     4 _T
                                             ∫
```

by Lemma 9.1(c) applied for each fixed z. Since 0 ≤ χ_δ ≤ **1₍₀_(,h)₎**, χ_δdν_z ≤ ν_z((0, h)) = ˙Ψ_h−(z) − v₀(z) by (9.1.1); since 0 ≤ G ≤ e⁻^Φ⁰ and the integrand is ≥ 0, the stated chain follows, the last identity by (C3) and the definition of q⁻; q⁻ ≤ q by Lemma 9.3. (All integrands are Borel by Lemma 9.1(d).) Positivity A_δ ≥ 0: T_σ_¯_σ ≥ 0, f ≥ 0.

- (ii) With F_k := χ_δκ G_k (note fW ^k = χ_δκG_k because ρ ≡ 1 on supp W ^k): ∂¯_ζ_kF_k = χ_δκ ∂¯_ζ_kG_k and ∂_σ(χ_δκ) = ¹₂(χ′_δκ − iχ_δκ′). Integrating in t ( κ′ = 0, κ = 1):

```
       ∫ _∞    [∑ ∫             ]
M_δ = 1 χ′_δ(s)       Ψ_s ∂¯_ζ_kG_k µ_Ω ds.
      2 ₀            T
                 k
                   (∑ ∫            )∫              ∫
```

Write Ψ_s = Φ₀ + s v_s. The Φ₀-part contributes ¹₂ _k Φ₀∂¯_ζ_kG_kµ_Ω χ′_δ ds = 0, since χ′_δ = 2 ∫

0. Hence M_δ = ¹ χ′_δ(s) s L(s) ds. Bounds: |v_s| ≤ τ gives |L(s)| ≤ τC_W. Continuity on (0, ∞): s �→ v_s(z) is continuous for each z (Lemma 9.1(a), convexity) and bounded; dominated convergence. Limit at 0: v_s ↓ v₀ pointwise (Lemma 9.1(a)); dominated convergence. Edge limit: 2[∫

δ ]

M_δ = ¹ sL(s)dµ⁺_δ − sL(s)dµ⁻; the first term is ≤ ³^δ₄ τC_W → 0; the second converges to h L(h) because sL(s) is continuous at h and µ⁻

_δ → δ_h weakly.

- (iii) With F_(jk) := χ_δκH_(jk) (again fW ^jW ^k = χ_δκH_(jk) by the choice of ρ): ∂_ζ_j∂¯_ζ_kF_(jk) = χ_δκ ∂_ζ_j∂¯_ζ_kH_(jk); Fubini and t-integration give B_δ = χ_δ(s) b(s) ds. Positivity of b(s): b(s) =

_(j,k)(Θ_s)_j¯_k(H_(jk)) where (Θ_s)_j¯_k are the coefficient measures of Ψ_s ∈ PSH(T) (Lemma 9.1(f)); this j,k ∫

equals ∑ (ρe⁻^Φ⁰) W ^jW ^k d(Θ_s)_j¯_k ≥ 0 by Lemma 9.4(c) on T with ξ = η = W, f₀ = ρe⁻^Φ⁰.

The Lipschitz estimate: b(s) − b(0) = ∑∫ (Ψ_s − Φ₀)∂_ζ_j∂¯_ζ_kH_(jk)µ_Ω and ∥Ψ_s − Φ₀∥_∞ ≤ sτ (Lemma 9.1(f)). The value b(0): integrate by parts twice using (C1.1) (all data smooth, compactly supported — **no boundary terms, no flux at infinity**):

```
          ∫                         ∫                     ∫
       ∑ (            )          ∑
b(0) =        ∂¯_ζ_k∂_ζ_jΦ₀ H_(jk) µ_Ω = g_j¯_kW ^jW ^ke⁻^Φ⁰µ_Ω = |W|²_ω₀dm₀.
           T
       j,k                       j,k
   ∫ _h
                    W
```

Finally B_δ ≤ ₀ b ≤ hb(0) + ^(τC)′₂ h² using χ_δ ≤ **1₍₀_(,h)₎**, b ≥ 0.

**Theorem 9.6 (the** s = 0 **energy bound).**

**Under the standing equality assumption** τ = n + 1**, for every** p ∈ T: the distributional (0, 1)-form ¯∂v₀ = ¯∂ ˙Ψ₀+, which coincides with ¯∂λ∗_p in D′(T), is represented by a form α ∈ L²₍₀,₁₎, unique as an L²-class, with

|  | ∫ |  | n |
| --- | --- | --- | --- |
| E₀(λ∗ _p) = | T \|¯∂λ∗ _p\|² ω₀ dβ | ≤ | n + 2 |

| ∫ | ∫ |  |
| --- | --- | --- |
|  | n | n |
| equivalently | \|¯∂λ∗ _p\|² _ω₀ dm₀ ≤ n + 2(2π)ⁿV and | \|¯∂λ∗ _p\|² _ω₀ dm ≤ n + 2V . |
|  | T | T |

Proof. **Step 1 (slab Cauchy–Schwarz).** Fix W, ρ, κ as in Lemma 9.5, and 0 < h ≤ h₁, 0 < δ < h/2. Apply Lemma 9.4(c) on X to u = Ψ (psh and locally bounded by (9.F1)), with weight f = χ_δκρe⁻^Φ⁰, constant field ξ = (1, 0,..., 0) (= ∂_σ-direction) and field η = (0, W ¹(z),..., W ⁿ(z)):

|M_δ|² ≤ A_δ · B_δ.

By Lemma 9.5(i),(iii), the right side is bounded **uniformly in** δ:

```
                     (          W )
|M_δ|₂ ≤ (2π)ⁿV
                q(h) · h b(0) + τC′ h² .
            4                   2
```

Let δ ↓ 0 and use Lemma 9.5(ii):

h²

W )

W )

4 |L(h)|² ≤ (2π)ⁿV q(h) h b(0)+τC′ h², i.e. |L(h)|² ≤ (2π)ⁿV q(h) b(0)+τC′ h.

4

2 h

2 (9.5a)

**Step 2** (h ↓ 0). By Lemma 9.5(ii), L(h) →L(0); by Lemma 9.3, q(h)/h → c. Hence

```
                    ∫
|L(0)|² ≤ c (2π)ⁿV |W|²_ω₀ dm₀.                        (9.5b)
                     T
```

**Step 3 (Riesz representation).** Define, on smooth compactly supported fields,

```
                      ∫
                   ∑          (
ℓ(W) := −L(0) = −        v₀ ∂¯_ζ_k e⁻^Φ⁰W ^k) µ_Ω.
                       T
                    k
```

This is conjugate-linear in W and, by (9.5b) (the bound is independent of the auxiliary ρ),

```
                                   ∫
       √
|ℓ(W)| ≤ c (2π)ⁿV ∥W∥_m₀, ∥W∥²_m₀ := |W|²_ω₀dm₀.
                                    T
```

Let L²Γ be the Hilbert space of measurable (1, 0)-fields with finite ∥· ∥_m₀ (the fiber metric is smooth, m₀ is σ-finite), and H the closure of the smooth compactly supported fields. Extending ℓ continuously to H and applying the Riesz representation theorem for bounded conjugate-linear functionals, there is a unique U ∈H ⊂ L²Γ with

| ∫ | ∑ | ∫ |  |  |
| --- | --- | --- | --- | --- |
| ℓ(W) = | ⟨U, W⟩_ω₀ dm₀ = | g_j¯_kU^jW ^k e⁻^Φ⁰µ_Ω | ∀W test, | ∥U∥² _m₀ ≤ c (2π)ⁿV. (9.5c) |
|  | T j,k | T |  |  |
|  |  | Step 4 (identification of ¯∂v₀). Fix k₀ and take W = F ∂_ζ_k₀ , F ∈ C∞ |  | _c (T). Given arbitrary |
| G ∈ C∞ |  |  |  | _c (T), choose F := e^Φ⁰G (smooth, compactly supported); then e⁻^Φ⁰F = G, and (9.5c) |

becomes

```
  ∫            ∫
                                               ∑
− v₀ ∂¯_ζ_k₀ G µ_Ω = a¯_k₀ G µ_Ω ∀G ∈ C∞ _c (T), a¯_k := g_j¯_kU^j.
   T            T
                                                j
```

Since g is smooth with locally bounded inverse and U ∈ L²Γ, each a¯_k ∈ L²_(loc)(µ_Ω). Thus, in D′(T) (convention (C5); in charts, µ_Ω is a constant multiple of Lebesgue, so this is the ordinary distributional statement):

```
                                                  ∑
∂¯_ζ_kv₀ = a¯_k (k = 1, . . . , n), i.e. ¯∂v₀ = α := a¯_k d¯ζ_k ∈ L²_(loc).
                                                   k
```

By the musical isomorphism of (C2), |α|²_ω₀ = |U|²_ω₀ pointwise, so by (9.5c)

```
∫                                              ∫
                                                                     n
   |¯∂v₀|²_ω₀ dm₀ = ∥U∥²_m₀ ≤ c (2π)ⁿV, i.e.      |¯∂v₀|²_ω₀ dβ ≤ c =
 T                                               T                 n + 2.
```

**Step 5 (transfer to** λ∗). By Lemma 9.1(e), v₀ = λ∗ − τ µ_Ω-a.e.; both are bounded Borel, hence equal in L¹_(loc), hence have the same distributional derivatives; τ is constant. Therefore ¯∂λ∗ = ¯∂v₀ = α in D′(T), and all three displayed normalizations follow from (C3). Uniqueness of the L²-representative is immediate (it is determined as a distribution).

**Remark 9.7** (ζ- vs. s-conventions)

On t-independent data, ∂_σ∂_¯_σ = ¹₄∂²_s and ∂_σ = ¹₂∂_s. Accordingly, the penultimate inequality of Step 1 reads:

ζ(=σ)-convention (current blocks):

|  | ||| ∫ ||| 2 |  | ∫ ∫ |
| --- | --- | --- | --- |
|  | f T (∂_σ, W) | ≤ | f T (∂_σ, ∂_σ) · f T (W, W), T = i∂ ¯∂_(σ,z)Ψ, |
|  | ∫ | ∫ | ∫ |
| with | f T (∂_σ, ∂_σ) ≤ ¹ ₄Q_ρ(h), |  | fT (∂_σ, W) →−^h ₂L(h), fT (W, W) ≤ I_h, where Q_ρ(h) := |
| ∫ |  |  | ∫ _h |

_T ρe⁻^Φ⁰ν_z((0, h)) µ_Ω and I_h := ₀ b(s) ds.

s-convention: the factors ( ¹₂)² = ¹₄ cancel identically, leaving

h² |L(h)|² ≤ Q_ρ(h) · I_h,

with **no** residual factor of 2 or 4. In the limit, in the two normalizations:

```
                                             ∫
          ||₂ ≤ n                                           n
||⟨¯∂λ∗, W⟩_m₀ n + 2 (2π)ⁿV ∥W∥² m₀ ⇐⇒         |¯∂λ∗|²_ω₀dβ ≤
                                              T           n + 2.
```

The only places where the choice of conventions could have introduced factors are: (a) the ¹₂ ₄/ 1 above (they cancel exactly); (b) µ_Ω = 2ⁿ Lebesgue in charts (it enters all three blocks linearly and the Cauchy–Schwarz inequality is quadratically homogeneous, so it cancels); (c) m₀(T) = (2π)ⁿV (it cancels between (9.5b) and the definition of β). Proposition 9.8 verifies the net outcome against the model.

**Proposition 9.8** (The n = 1 model)

Let K = S = [−1, 1], n = 1, τ = 2, V = 2, c = ¹₃; use the model data of (9.F9): in the p-centered coordinate w, r := log |w|², t := |w|² = e^r, f(r) = 2 log(1 + e^r), local potential of ω₀ equal to f(r) + pluriharmonic, Ψ_s = f(r + s) − 2s (+ the same pluriharmonic), λ∗ =²^t ₁₊_t = f′(r).

Then each constant of Lemmas 9.1–9.3 and Theorem 9.6 is exact:

1. **Measure and law.** ω₀ = ²^(dt dθ)

₍₁₊_t₎₂, so m-mass = ⁴^π

₂_π = 2 = V, and dβ = ^(dt dθ)

₂_π₍₁₊_t₎₂. Hence

```
             (     λ )
β(λ∗ < λ) = β t <
```

₂₋_λ = ^λ₂: the law is uniform on [0, 2], exactly ^(nλ)ⁿ⁻¹

```
                                                                   ₍_n₊₁₎_n dλ; E[λ∗] = 1 = n,
Var = ¹₃ = c.
```

f(r+s)−f(r)−2s

2. **First-derivative identity (9.F6).** v₀ = lim_s_↓₀

```
       = f′(r) − 2 = λ∗ − τ —
s
```

exact, with empty null set.

3. **Lemma 9.2.** R_h = f(r + h) − f(r) − hf′(r) ∈ [0, 2h]. The identity (9.2.3): e^(hX)e⁻^R^h =

```
e²^he^f⁽^r⁾⁻^f⁽^r⁺^h⁾ and
                             ∫ _∞         )₂           ∫ _∞
             [                   ( 1 + t       dt              dt
              ef(r)−f(r+h)]
          E_β             =
                              ₀ 1 + e^ht (1 + t)² = (1 + e^ht)² = e⁻^h, 0
```

so E[e^(hX)e⁻^R^h] = e²^he⁻^h = e^h — (E2) verified exactly. Budget: E[R_h] = ^h²₂ E[f′′(r)]+O(h³)

```
                                       ∫ ₂ _λ₍₂₋_λ₎ _(dλ)
            (1+t)₂ = λ∗(2−λ∗)
and f′′(r) = ²^t       ₂ , so E[f′′] =  ₀ ₂ ₂ = ¹₃ = c: E[R_h] = ^c₂h² + O(h³).
                                                                     ∫ _h
```

4. **Lemma 9.3.** q(h) = E[f′(r + h) − f′(r)], so q(h)/h → E[f′′] = ¹₃ = c; ₀ q = E[R_h] trivially.
5. **Theorem 9.6 and item (9.F9).** g_w_¯_w = f′′(r)/|w|², ∂ _¯_wλ∗ = f′′/ ¯w, hence |¯∂λ∗|²_ω₀ =

f_(′′) · (f′′)²

|^w|² _|_w_|₂ = f′′(r) = ^λ∗⁽²⁻^λ∗⁾ — exactly (9.F9)’s ^u⁽ⁿ⁺¹⁻^u⁾ — and

```
2                       n+1
     E₀(λ∗) = E_β[f′′] = ¹ ⁿ ₃ = _n₊₂.
```

Thus the model **saturates** Theorem 9.6, so the constants of Lemmas 9.1–9.3 and Theorem 9.6 are sharp. □

## 10 The spectral gap and the holomorphic gradient field

This section proves: the sharp spectral-gap inequality on T (Theorem 10.5 — where the lattice hypothesis (ii) does its work in Part II); the eigenfunction package for the contact threshold (Theorem 10.7); and, unconditionally, the Matsushima-type holomorphy of its gradient field (Theorem 10.14), proved by a boundary-positive ¯∂-Neumann (Morrey–Kohn–Hörmander) argument on smoothed convex torus boxes combined with a saturation argument forced by the spectral pinching — no flux-decay at infinity is needed.

### 10.0 Conventions

Throughout, τ = n + 1 (equality case), p ∈ T is fixed, c :=ⁿ _n₊₂, V = vol(K) = ⁽ⁿ⁺¹⁾ⁿ.

n!

**Coordinates.** z_j = e^ζ^j, ζ_j = ^x^j₂ +iθ_j, so x_j = log |z_j|² = ζ_j+¯ζ_j. For f = f(x): ∂_ζ_jf = ∂¯_ζ_jf = f_x_j. One checks i dζ_j ∧d¯ζ_j = dx_j ∧dθ_j, hence µ_Ω = dx dθ = ∏_j i dζ_j ∧d¯ζ_j equals 2ⁿ·(Lebesgue measure of the ζ-chart) (globally on the cover Cⁿ), consistently with (C5) of Section 9; only its translation-invariance in ζ is used below.

**Metric and measures.** ω₀ = i∂ ¯∂Φ₀ = i g_j¯_k dζ^j ∧ d¯ζ^k with g_j¯_k = ϕ_(jk)(x) (as in (C2) of Section 9). The volume form is dV_ω₀ = ωⁿ₀ /n!; **from Lemma 10.8 through the proof of Theorem**

**10.14 we abbreviate** dV := dV_ω₀ (not Euclidean Lebesgue measure, which is not used there). Measures: m = ¹

₍₂_π₎_n e⁻^Φ⁰µ_Ω, β = m/V.

**Norms, gradient, Laplacian.** For a (0, 1)-form α = α¯_kd¯ζ^k: |α|²

```
ω₀ := gj¯kα¯kα¯j. For u:
∫
```

| ¯∂u = u¯_kd¯ζ^k, and for real u, \|¯∂u\|² ω₀ = gj¯kuju¯k. | Energy: E₀(u) := | _T \|¯∂u\|² _ω₀ dβ. | Complex |
| --- | --- | --- | --- |
| Laplacian: ∆u := g^j¯^k∂_j∂¯_ku (so ∆= ¹₂∆_(Laplace–Beltrami)). Gradient field: grad¹,⁰u := g^j¯^ku¯_k ∂_ζ_j, |  |  |  |
| and |  |  |  |
| V_p := grad¹,⁰ _ω₀ u_p (V ^j _p = g^j¯^k∂¯_ku_p; a constant phase rotation of V_p is immaterial in all uses). |  |  |  |
|  | ∫ | ∫ |  |
| Distributional ¯∂: u ∈ L¹_(loc) has ¯∂u = α distributionally if | u ∂¯_kχ dλ_ζ = − |  | α¯_kχ dλ_ζ for all |
|  | ∫ |  |  |
| χ ∈ C∞ _c , in every chart. L²₍₀,₁₎(ω₀, β) = measurable (0, 1)-forms with |  | \|α\|² _ω₀dβ < ∞. For a (0, 2)- |  |

form η = ¹ ∑ η¯_k¯_l d¯ζ^k∧d¯ζ^l (antisymmetric coefficients) we use the norm |η|²_ω₀ := ¹2 g¯kjg¯lmη¯k¯lη¯j ¯m —

2

the ¹₂**-convention** for antisymmetric two-tensors; similarly for two-tensors S¯_k¯_l without symmetry, ∥S∥² := g¯^(kj)g¯^(lm)S¯_k¯_lS¯_j_¯_m dV (no ¹₂).

**Standing hypotheses.** We use (P1)–(P6), (E1)–(E2), (F1)–(F9) and Theorem 9.6 (¯∂λ∗_p ∈ L², E₀(λ∗_p) ≤ c) throughout. Here s = Re ζ; Ψ_s enters only through (E1),(E2).

**Lemma 10.1** (Structural identities of the KE metric)

1

weighted measure **is** the metric volume.

- (b) **(Divergence identities.)** ∂_j det g g^j¯^k)

₍₂_π₎_n dV_ω₀: the

- (a) In ζ-charts, det(g_j¯_k) = det D²ϕ = e⁻^Φ⁰; hence dV_ω₀ = e⁻^Φ⁰µ_Ω, and m =

= 0 and ∂¯_k det g g^j¯^k) = 0. Consequently, for any smooth compactly supported field Z = Z ¯^m∂¯_ζ_m (resp. Y = Y ^j∂_ζ_j), _T ∇_¯_mZ ¯^m dβ = 0 (resp. _T ∇_jY ^j dβ = 0).

1 (

- (c) **(Drift cancellation.)** For u ∈ C²,

∂_j e⁻^Φ⁰g^j¯^k∂¯_ku = g^j¯^k∂_j∂¯_ku = ∆u. Thus the

e⁻^Φ⁰

Witten drift of the weight e⁻^Φ⁰ relative to µ_Ω cancels exactly against the metric divergence: the weighted adjoint operator is the metric Laplacian.

- (d) Ric(ω₀) := −i∂ ¯∂ log det g = i∂ ¯∂Φ₀ = ω₀, i.e. R_j¯_k = g_j¯_k.
- (e) **(Toric transport.)** ϕ is proper: since b(K) = 0, 0 ∈ int K, pick r > 0 with ¯B(0, r) ⊂ int K; then ϕ(x) ≥ sup_|_y_(|≤)_r(⟨x, y⟩− ϕ∗(y)) ≥ r|x| − C_r by (F8). For torus-invariant f = f(x): |¯∂f|²_ω₀ = ⟨(D²ϕ)⁻¹∇f, ∇f⟩, and for any Borel G ≥ 0 on Rⁿ,

```
∫              ∫                ∫
   G(x) dβ = 1 G e⁻^ϕdx = 1          G(x(y)) dy,
 T           V _Rⁿ            V _(int)_K
```

via the moment diffeomorphism y = ∇ϕ(x), dy = e⁻^ϕdx, with (D²ϕ(x))⁻¹ = D²ψ(y), ψ := ϕ∗ (F8).

Proof. (a) is the KE/MA equation (P1). (b): ∂_j(det g g^j¯^k) = det g [g^l ¯^m∂_jg_l_¯_m g^j¯^k − g^j ¯^m∂_jg_l_¯_m g^l¯^k] (by ∂_j det g = det g tr(g⁻¹∂_jg) and ∂g⁻¹ = −g⁻¹(∂g)g⁻¹), and the Kähler symmetry ∂_jg_l_¯_m = ∂_lg_j_¯_m (both equal Φ₀_(,jl)_¯_m) makes the bracket vanish after relabelling; the conjugate identity follows by conjugation (det g real, g^j¯^k = g^k¯^j). The integral statements follow from ∇_¯_mZ ¯^m =

1

_(det)_g∂_¯_m(det g Z ¯^m) (using ¯Γ ¯^m

_¯_m_¯_l = ∂¯_l log det g) and compact support, since µ_Ω is Lebesgue in ζ — the ζ-chart being the universal cover, integrate over a fundamental domain Rⁿ × [0, 2π)ⁿ; the θ-boundary terms cancel by periodicity and the x-boundary terms vanish by compact support.

- (c) expand and use (b) with det g = e⁻^Φ⁰. (d) direct. (e) computations shown; smoothness of ψ and of x(·) = ∇ψ is standard for smooth strictly convex ϕ with ∇ϕ a diffeomorphism onto int K (F8); and C_r := sup_|_y_(|≤)_r ϕ∗(y) < ∞ because ¯B(0, r) ⊂ int K ⊆ int dom ϕ∗ (for convex C with ¯C ⊇ K one has int K ⊆ int ¯C = int C) and convex functions are continuous, hence locally bounded, on the interior of their domain.

**Lemma 10.2** (Lefschetz commutator).

On any hermitian n-dimensional space, [L, Λ] = (p + q − n) Id on (p, q)-covectors, where L = ω ∧· and Λ = L∗. In particular [ω₀, Λ_ω₀] = Id on (n, 1)-forms.

Proof. Fix a unitary coframe e¹,..., eⁿ, ω = ∑_j ie^j ∧ ¯e^j, L = ∑_j L_j. Since e^j ∧ ¯e^j is of even degree, L_j and Λ_j act on the j-th tensor factor of the monomial basis without Koszul signs, and the inner product is multiplicative on monomials; hence for j̸ = k, [L_j, Λ_k] = 0 (they act on disjoint factors). For fixed j, on the four basis forms 1, e^j, ¯e^j, e^j ∧¯e^j one computes L_j(1) = ie^j ∧¯e^j, Λ_j(e^j ∧ ¯e^j) = −i, L_j, Λ_j kill the rest; hence [L_j, Λ_j] = (a_j + b_j − 1)Id where a_j, b_j ∈{0, 1} record the presence of e^j, ¯e^j (verified on each of the four basis elements: −1, 0, 0, +1). Summing, [L, Λ] = ∑_j(a_j + b_j − 1) = (p + q − n)Id.

**Lemma 10.3** (Exact unitary correspondences).

Let Ω:= ^(dz)¹ ∧· · · ∧ ^(dz)ⁿ _z_n = dζ¹ ∧· · · ∧ dζⁿ (global holomorphic, nowhere zero). Then:

z₁

- (a) iⁿ²Ω ∧ ¯Ω= µ_Ω and |Ω|²_ω₀ dV_ω₀ = iⁿ²Ω ∧ ¯Ω, hence |Ω|²_ω₀ = e^Φ⁰.
- (b) For v ∈ L²_(loc) and a (0, 1)-form α: |vΩ|²_ω₀e⁻^Φ⁰dV_ω₀ = |v|²e⁻^Φ⁰µ_Ω = (2π)ⁿ |v|²dm, and |α ∧ Ω|²_ω₀ = |α|²_ω₀|Ω|²_ω₀, hence |α ∧ Ω|²e⁻^Φ⁰dV_ω₀ = (2π)ⁿ ∫ |α|²_ω₀dm.
- (c) ¯∂(vΩ) = (¯∂v) ∧ Ω distributionally, and α �→ α ∧ Ω is injective pointwise.

Proof. (a) In a unitary coframe e = C dζ: ^ωⁿ _n_! = ∏_j(ie^j ∧ ¯e^j) = iⁿ²e¹···ⁿ ∧ ¯e¹···ⁿ — reordering

(_n)

(e¹, ¯e¹,..., eⁿ, ¯eⁿ) to (e¹,..., eⁿ, ¯e¹,..., ¯eⁿ) moves ¯e¹,..., ¯eⁿ⁻¹ past ∑ⁿ⁻¹ _j₌₁ _j ₌ odd-degree factors, costing (−1)ⁿ⁽ⁿ⁻¹⁾/², and iⁿ(−1)ⁿ⁽ⁿ⁻¹⁾/² = iⁿ². Since Ω= det(C⁻¹)e¹···ⁿ and |e¹···ⁿ| = 1, both identities follow; iⁿ²Ω ∧ ¯Ω = ∏_j(idζ^j ∧ d¯ζ^j) = µ_Ω by §1.1. (b) For the second identity write α = ∑ a¯_j¯e^j; then α ∧ Ω= det(C⁻¹) ∑ a¯_j ¯e^j ∧ e¹···ⁿ, an orthogonal expansion. (c) Ω is smooth with ¯∂Ω= 0; the product rule for distributions against smooth forms gives the identity; injectivity is clear pointwise since Ω̸ = 0.

2

**Theorem 10.4** (Hörmander estimate with constant one on T).

Let α ∈ L²₍₀,₁₎(ω₀, β) with ¯∂α = 0 distributionally. Then there exists v ∈ L²(β) with ¯∂v = α distributionally and

```
∫           ∫
   |v|² dβ ≤ |α|²_ω₀ dβ.
 T            T
```

Proof. We invoke:

**Theorem H (Hörmander–Andreotti–Vesentini–Demailly).** Let (X, ω) be a Kähler n-manifold admitting a smooth plurisubharmonic exhaustion. Let φ ∈ C∞(X) with i∂ ¯∂φ ≥ 0, and suppose A := [i∂ ¯∂φ, Λ_ω] is positive definite on (n, 1)- forms. Then for every (n, 1)-form g with L²_(loc) coefficients, ¯∂g = 0 distributionally and M := _X⟨A⁻¹g, g⟩_ωe⁻^φdV_ω < ∞, there is an (n, 0)-form h with ¯∂h = g and

```
∫
 _X |h|²_ωe⁻^φdV_ω ≤ M.
```

(J.-P. Demailly, Complex Analytic and Differential Geometry, Ch. VIII, Thm (6.1) — the weakly pseudoconvex form quoted here, for arbitrary, possibly incomplete, Kähler ω; cf. also Estimations L² pour l’opérateur ¯∂..., Ann. Sci. ÉNS **15** (1982), Thm 5.1 for the complete-metric version. The proof: Bochner–Kodaira–Nakano for the complete metrics ω_ε = ω+εi∂ ¯∂(χ◦ψ) ≥ ω — available since ψ is a psh exhaustion and Andreotti–Vesentini density applies on complete manifolds — followed by the limit ε ↓ 0, legitimate because for (n, q)-forms the quantity ⟨A⁻¹g, g⟩ dV is nonincreasing in the metric. **Incompleteness of** ω **is thus covered by the theorem.**)

Verification of hypotheses. X = T is Stein; ψ := ϕ ◦ L is a smooth psh exhaustion (psh: ϕ convex in x; exhaustion: Lemma 10.1(e) properness plus compactness of the θ-torus). ω = ω₀ Kähler, φ = Φ₀ smooth with i∂ ¯∂Φ₀ = ω₀ > 0. By Lemma 10.2, A = [ω₀, Λ_ω₀] = Id on (n, 1): positive definite, and ⟨A⁻¹g, g⟩ = |g|².

Apply Theorem H to g := α∧Ω (closed by Lemma 10.3(c); L²_(loc) since α ∈ L²(β) and all densities are locally bounded above and below): M = (2π)ⁿV |α|²_ω₀dβ < ∞ by Lemma 10.3(b). Write

the solution h = vΩ (Ω nonvanishing; on a compact E, _E |v|²dλ_ζ ≤ ¹₂ nesup_E Φ₀ ∫

```
           _E |v|²e⁻^Φ⁰µ_Ω <
∫
```

∞, so v ∈ L²_(loc)); Lemma 10.3(b),(c) give ¯∂v = α and (2π)ⁿV |v|²dβ ≤ M. Divide by (2π)ⁿV.

**Theorem 10.5** (complex Brascamp–Lieb on T).

For every u ∈ L²(β) (real or complex) whose distributional ¯∂u lies in L²₍₀,₁₎(ω₀, β):

```
           ∫
Var_β(u) ≤ |¯∂u|²_ω₀ dβ = E₀(u).
            T
```

Proof. α := ¯∂u is ¯∂-closed distributionally (¯∂² = 0 on distributions). Theorem 10.4 yields v ∈ L²(β), ¯∂v = α, ∥v∥²_L₂₍_β₎ ≤E₀(u). Then w := u − v satisfies ¯∂w = 0 distributionally, hence (hypoellipticity of ¯∂ in bidegree (0, 0) — Weyl’s lemma for ¯∂) w is a.e. equal to a holomorphic function; since |w|²e⁻^Φ⁰µ_Ω = (2π)ⁿV ∥w∥²_β < ∞, w ∈H_Φ₀ = C · 1 by (P2)/(F7). **This is where hypothesis (ii) (the lattice condition) does its work** (it is reused, in the same rank-one form, in Lemma 10.6(c) and in Theorem 10.14, Step 2). Thus u = v + const a.e., so Var_β(u) = Var_β(v) ≤∥v∥²_L₂₍_β₎ ≤E₀(u).

**Lemma 10.6** (Form, operator, kernel, gap).

Let D := {u ∈ L²(β): ¯∂u ∈ L²₍₀,₁₎(ω₀, β) distributionally} and Q(u, v) := ⟨¯∂u, ¯∂v⟩_ω₀dβ. Then:

- (a) (Q, D) is a densely defined, nonnegative, closed sesquilinear form; let L₀ be the unique self-adjoint operator associated with the closed form (Q, D) by the first representation theorem (Kato, Perturbation Theory, Thm VI.2.1); all statements below refer to this L₀ (the realization with the maximal form domain — nothing below requires the minimal one).
- (b) For u ∈ dom(L₀), L₀u = −∆u distributionally, where −∆u is understood in divergence form −e^Φ⁰∂_j(e⁻^Φ⁰g^j¯^k∂¯_ku), which for u ∈ C² equals −g^j¯^ku_j¯_k by Lemma 10.1(c).
- (c) ker L₀ = C**1**, and **1⊥** reduces L₀ with spec(L₀|₁⊥) ⊆ [1, ∞).

Proof. (a) Density: C∞ ⊂D is dense in L²(β) (β finite with smooth positive density). Closedness:

c

if u_k → u in L²(β) and ¯∂u_k → α in L²₍₀,₁₎, then both convergences hold in L¹_(loc) of the charts (densities locally bounded below), so ¯∂u = α distributionally and u ∈D. (b) Test Q(u, v) = ⟨L₀u, v⟩ with v ∈ C∞ and integrate by parts in ζ (Lebesgue measure, compact support); then apply Lemma 10.1(c). (c) Q(u) = 0 ⇒ ¯∂u = 0 ⇒ u ∈H_Φ₀ ∩ L² = C (as in Theorem 10.5). **1** ∈ dom(L₀), L₀**1** = 0, and ⟨L₀u, **1**⟩ = Q(u, **1**) = 0, so **1⊥** reduces L₀. For u ∈D ∩ **1⊥**, Theorem 10.5 gives Q(u) ≥ Var_β(u) = ∥u∥²; by the variational characterization, spec(L₀|₁⊥) ⊆ [1, ∞).

c

**Theorem 10.7** (pinching, eigenfunction, regularity, exact masses).

Let u₀ := λ∗_p − n ∈ L²(β). Then:

- (i) Var_β(λ∗) = E₀(λ∗) = c = ⁿ _n₊₂.
- (ii) u₀ ∈ dom(L₀) and L₀u₀ = u₀; equivalently ∆λ∗ + λ∗ = n distributionally.
- (iii) There is u_p ∈ C^ω(T) with u_p = λ∗_p m-a.e., solving ∆u_p+u_p = n classically, with 0 ≤ u_p ≤ n+1 on T and E_β[u_p] = n, Var_β(u_p) = E₀(u_p) = c.
- (iv) u_p(p) = 0 and du_p(p) = 0.
- (v) m({u_p < λ}) = λⁿ n! for **all** λ ∈ [0, n + 1]; every level set {u_p = λ} is m-null; and m D_λ(p) △{u_p < λ} = 0 for all λ ∈ (0, n + 1).

Proof. **(i)** By (E1)/(F4) the law of λ∗ under β is ^(nλ)ⁿ⁻¹

₍_n₊₁₎_n dλ on [0, n + 1]; hence E_β[λ∗] =

(n+1)_n · (n+1)ⁿ⁺¹

n n

_n₊₁ = n and Var_β(λ∗) = ⁿ⁽ⁿ⁺¹⁾² − n² = _n₊₂ = c. By Theorem 9.6, λ∗ ∈D with

n+2

E₀(λ∗) ≤ c; by Theorem 10.5, c = Var ≤E₀ ≤ c.

- (ii) u₀ ∈D ∩ **1⊥** with ∥u₀∥² = Var_β(λ∗) = c = Q(u₀). Let µ be the spectral measure of L₀|₁⊥ at u₀; supp µ ⊆ [1, ∞) by Lemma 10.6(c), u₀ lies in the form domain = dom(L¹₀/²), so Q(u₀) = ∥L¹/²u₀∥² = t dµ by the second representation theorem (Kato, Thm VI.2.23), and ∫ 0

∥u₀∥² = dµ. Hence (t − 1) dµ = 0 with t − 1 ≥ 0 on the support, so µ = c δ_{₁_}; in particular t² dµ = c < ∞, so u₀ ∈ dom(L₀), and ∥(L₀ − 1)u₀∥² = (t − 1)²dµ = 0, i.e. L₀u₀ = u₀. There

is no essential-spectrum escape: the extremizer is an explicit vector in the form domain and the spectral calculus converts saturation into a genuine eigenvector. By Lemma 10.6(b), −∆u₀ = u₀ distributionally.

- (iii) u₀ is a weak (H¹_(loc), since u₀, ¯∂u₀ ∈ L²_(loc) and u₀ real, so both ∂_x- and ∂_θ-derivatives lie in L²_(loc)) solution of the linear divergence-form elliptic equation −∂_j(e⁻^ϕg^j¯^k∂¯_ku₀) = e⁻^ϕu₀. In the real coordinates (x, θ) this is the scalar equation

```
    (            )      (           )
−∂_x_j e⁻^ϕϕ^(jk)∂_x_ku₀ − ¹₄ ∂_θ_j e⁻^ϕϕ^(jk)∂_θ_ku₀ = e⁻^ϕu₀,
```

with **no** first-order terms: using ∂_ζ_j = ∂_x_j − ^i₂∂_θ_j, the antisymmetric second-order cross terms

∂_x_j∂_θ_k−∂_θ_j∂_x_k cancel against the symmetric ϕ^(jk), and the first-order cross term ₂^i _(j,k) ∂_x_j(e⁻^ϕϕ^(jk)) ∂_θ_ku₀ vanishes because ∑_j ∂_x_j(e⁻^ϕϕ^(jk)) = 0 for each k — the differential identity of Lemma 10.1(b). (Likewise |¯∂u|²

_ω₀ ₌_ϕ_(jk)₍_u_x_j _u_x_k ₊ ₁₄u_θ_ju_θ_k) for real u.) This is a genuine scalar divergence-form equation on R²ⁿ, uniformly elliptic on compacts. Coefficients are real-analytic: ϕ ∈ C∞ strictly convex (P1/Caffarelli), and det D²ϕ = e⁻^ϕ is an analytic, elliptic-at-ϕ equation, so ϕ ∈ C^ω by the classical analyticity theorem for nonlinear analytic elliptic equations (E. Hopf 1932; Morrey, Multiple Integrals, Thm 6.7.6). Interior L²-regularity and bootstrap give u₀ ∈ C∞, then C^ω by the linear analytic-regularity theorem (Morrey–Nirenberg). Set u_p := u₀ + n: then u_p = λ∗ β-a.e.

(⇔ m-a.e.), and ∆u_p + u_p = n classically. Since 0 ≤ λ∗ ≤ n + 1 (F5) and β has full support (positive smooth density), continuity forces 0 ≤ u_p ≤ n + 1 everywhere. E[u_p] = n, Var = E₀ = c carry over from (i).

- (iv) For λ ∈ (0, n + 1), P_λ(p) = −∞ by the (P3) bound P_λ ≤ λ log |^z⁻_r₂^p|² + M₀ on B(p, r₀),

0

so p ∈ D_λ := {P_λ < Φ₀}, which is open (P_λ usc, Φ₀ continuous). By (F5), {λ∗ > λ} ⊆ C_λ, i.e. D_λ ⊆{λ∗ ≤ λ}. Hence u_p ≤ λ a.e. on the open set D_λ, so by continuity and full support u_p ≤ λ on D_λ; in particular u_p(p) ≤ λ for every λ > 0, so u_p(p) ≤ 0; with u_p ≥ 0, u_p(p) = 0. As an interior minimum of a C¹ function, du_p(p) = 0.

- (v) Let F(λ) := m({u_p < λ}), nondecreasing and left-continuous ({u_p < λ} = ⋃_λ_′_(<λ){u_p < λ′}). By (E1)/(F4) and u_p = λ∗ a.e., F(λ) = λⁿ/n! for all λ outside a countable set N. For arbitrary λ ∈ (0, n + 1] pick λ_k ↑ λ, λ_k /∈ N: left-continuity gives F(λ) = lim λⁿ_k/n! = λⁿ/n!;

F(0) = 0 trivially. The right limit inf_λ′_(>λ) F(λ′) = λⁿ/n! likewise, so m({u_p = λ}) = 0 for every λ. Finally {λ∗ < λ} ⊆ D_λ ⊆{λ∗ ≤ λ} (F5) plus null levels give m(D_λ△{u_p < λ}) = 0.

### Commutation identities and KE traces

All identities are verified in the global log frame (where g is the real matrix ϕ_(jk)(x)), a single chart covering every point — which suffices, since all subsequent computations are performed in that frame; the contracted combinations appearing below are in fact tensorial, because by (K1) they arise as coefficients of tensorial commutators.

**Lemma 10.8.** For smooth functions u, (1, 0)-fields W, (0, 1)-forms γ:

(K0) Mixed second covariant derivatives of functions are plain: ∇_j∇¯_ku = ∂_j∂¯_ku; and [∇¯_l, ∇¯_k] = 0 on (1, 0)-forms and on (0, 1)-forms (Kähler: curvature is type (1, 1)); in particular (¯∂γ)¯_k¯_l = ∇¯_kγ¯_l −∇¯_lγ¯_k.

(K1) [∇_j, ∇¯_k] γ¯_l = − ∂_j ¯Γ ¯^m γ ¯_m, and [∇_j, ∇¯_k]W ^m = R_j¯_k^(ml)W l with R_j¯_k^(ml) = −∂¯_kΓ^m

_(jl).

¯k¯l

(K2) (KE traces) g¯^(kj) ∂_j ¯Γ¯^q_¯_k_¯_l = −δ¯^q_¯_l and R_j¯_k^(jl) (= R_l¯_k) = g_l¯_k.

Proof. (K0): direct computation using that only pure-type Christoffels are nonzero; precisely, for a (1, 0)-form w: ∇¯_kw_m = ∂¯_kw_m and ∇¯_l(∇¯_kw_m) = ∂¯_l∂¯_kw_m − ¯Γ¯^q_¯_l_¯_k∂_¯_qw_m, symmetric in (¯l, ¯k).

) (¯Γ_¯_q

¯Γ¯r_¯_k_¯_q − For a (0, 1)-form γ, antisymmetrizing ∇¯_l∇¯_kγ ¯_m in (¯l, ¯k) leaves − ∂¯_l¯Γ¯^r_¯_k_¯_m − ∂¯_k¯Γ¯^r_¯_l_¯_m γ_¯_r + _¯_l_¯_m

¯k ¯m )

¯Γ¯^q ¯Γ¯r_¯_l_¯_q γ_¯_r; substituting ¯Γ¯^r_¯_k_¯_m = g^r¯^p ∂_kg_m_¯_p, the second-derivative terms of the first bracket cancel by symmetry of partials, and the remaining first-derivative terms match the second bracket after ∂g⁻¹ = −g⁻¹(∂g)g⁻¹ and relabelling — so the commutator vanishes (equivalently: the curvature of a Kähler metric is of type (1, 1), so its (0, 2)-part acting on (0, 1)-forms is zero). (K1): expanding as in (K0), all terms cancel except the derivative of the Christoffel; e.g. for W: ∇_j∇¯_kW ^m −∇¯_k∇_jW ^m = −(∂¯_kΓ^m _(jl))W l. (K2): work in the real frame. First, R_l¯_k = −∂¯_kΓ^m _(lm) =

−∂_l∂¯_k log det G = g_l¯_k (§10.0); the fully lowered tensor R_j¯_(kl)_¯_m = −∂_j∂¯_kg_l_¯_m + g¯^(pr)(∂¯_kg_r_¯_m)(∂_jg_l_¯_p) has the Kähler symmetries j ↔ l, ¯k ↔ ¯m (using ∂_jg_l_¯_p = ∂_lg_j_¯_p etc.), so both traces equal Ricci, giving R_j¯_k^(jl) = R_l¯_k = g_l¯_k. For the first trace: writing Γ^q_(kl) = ϕ^(qm)ϕ_(mkl),

```
∑                     [∑          ]
        (       )                        (
   ϕ^(kj)∂_x_j ϕ^(qm)ϕ_(mkl) = ϕ^(qm) ϕ^(kj)ϕ_(mklj) − ϕ^(qa) tr Φ_aΦ⁻¹Φ_lΦ⁻¹),
j,k                     k,j
```

where (Φ_a)_(bj) := ϕ_(abj). Differentiating ∑ ϕ^(kj)ϕ_(kjl) = ∂_x_l log det Φ′′ = −ϕ_x_l once more,

```
∑                     (
   ϕ^(kj)ϕ_(kjlm) = −ϕ_(lm) + tr Φ_mΦ⁻¹Φ_lΦ⁻¹),
```

and the two trace terms cancel, leaving ϕ^(qm)(−ϕ_(lm)) = −δ^q_l.

### The boundary divergence formula and the Morrey–Kohn–Hörmander identity (KE form)

ex_i−R + e−x_i−R)

**Smoothed boxes.** For R > log 2n set ρ_R(x) := log ∑ⁿ_i₌₁

(log-sum-exp of affine functions), with ρ_R(0) < 0 and ρ_R₊₁ = ρ_R − 1. Let: smooth, convex

D_R := {z ∈ T: ρ_R(x(z)) < 0}.

(Below, D_R denotes these smoothed torus boxes; the polyannuli Aⁿ_R of Sections 5–6, for which the same symbol was used, do not reappear.) From e|^x^j|−^R ≤ ∑ one gets the sandwich

i(ex_i−R + e−x_i−R) ≤ 2n e|x|_∞−R

```
max |x_j| − R ≤ ρ_R(x) ≤|x|_∞ − R + log 2n,
  j
```

which proves D_R ⋐ T, {|x|_∞ < R − log 2n} × Tⁿ ⊆ D_R, and D_R ↑ T. Moreover ∂D_R is smooth: on {ρ_R = 0}, ∇_xρ_R̸ = 0 since a smooth convex function has nonvanishing gradient on any level set above its minimum. The complex Hessian of ρ := ρ_R(x) is ρ_j¯_k = ∂²_x_j_x_kρ ≥ 0 (convexity): D_R is **pseudoconvex with Levi form** ≥ 0 **on all of** T_zCⁿ, not just complex-tangentially.

**Lemma 10.9 (divergence and flux).** For a C¹ (1, 0)-field U on D, D = D_R:

|  | ∫ | ∫ dS_(euc)(x) dθ |
| --- | --- | --- |
|  |  | ∇_jU^j dV = Fl(U) := detG U^jρ_x_j , |
|  | D | \|∇_xρ\| ∂D |
|  |  | and the conjugate identity for (0, 1)-fields with ρ¯_k = ρ_x_k. Here ∇_jU^j = (det G)⁻¹∂_j(det G U^j) |
|  | (contracted Christoffel = ∂ log det G). |  |
|  | ∫ | ∫ [ ∂x_j + 1 ] |
| Proof. | _D ∇_jU^j dV = | _˜_D ₂_i _∂_θ_j (det G U^j) dx dθ with ˜D = {ρ_R(x) < 0} × Tⁿ; the θ- |

derivatives integrate to zero by periodicity (no boundary in θ), and the x-part is the flat Gauss–Green theorem on the smooth domain {ρ_R < 0} ⊂ Rⁿ_x, for each θ.

**The Hilbert complex on** D. Let H₀ := L²(D, dV ), H₁ := L²₍₀,₁₎(D, ω₀, dV ), H₂ := L²₍₀,₂₎(D, ω₀, dV) (form norms as in §10.0, the (0, 2)-norm carrying the factor¹₂), and let T = ¯∂₀: H₀ → H₁, S = ¯∂₁: H₁ → H₂ be the **maximal (distributional) closed extensions**; C∞ ⊂ domains, so both are densely defined, and ran T ⊆ ker S (distributionally

c

¯∂² = 0, and ¯∂(Tu) = 0 ∈ L²). For γ smooth on D: by Lemma 10.9,

```
         ∫                 ∫
⟨γ, ¯∂f⟩ = W ^j∂_j ¯f dV = − (∇_jW ^j) ¯f dV + Fl(W ¯f), W ^j := g¯^(kj)γ¯_k,
          D                 D
```

so a smooth γ lies in dom(T ∗) **only if** (and, by Friedrichs graph-density, in fact iff)

W ^jρ_j = 0 on ∂D (Neu)

and then T ∗γ = −∇_jW ^j = −g¯^(kj)∇_jγ¯_k, which is also the interior distributional formula for T ∗ on all of dom(T ∗) (test with f ∈ C∞ _c (D)).

Necessity of (Neu): write h := W ^jρ_j and dσ′ := det G ^(dS)^(euc)⁽^x⁾^(dθ), so that Fl(W ¯f) =

|∇_xρ|

_(∂D) h ¯f dσ′. If γ ∈ dom(T ∗), then for all f ∈ C∞(D),

```
||| ∫∂D          ||| ≤
                       (                                        )
        h ¯f dσ′ ∥T ∗γ∥_L2₍_D₎ + ∥∇_jW ^j∥_L2₍_D₎ ∥f∥_L2₍_D₎.
```

Take f_δ := h^(ext) η(ρ/δ), where h^(ext) ∈ C∞(D) extends h|_(∂D) and η ∈ C∞(R), η(0) = 1, η ≡ 0 on (−∞, −1], 0 ≤ η ≤ 1. Then ¯f_δ|_(∂D) = ¯h, so _(∂D) h ¯f_δ dσ′ = _(∂D) |h|² dσ′ is independent of δ, while ∥f_δ∥²_L₂₍_D₎ ≤∥h^(ext)∥²_∞ vol_(dV) ({−δ < ρ < 0}) → 0 as δ ↓ 0. Hence _(∂D) |h|² dσ′ = 0, i.e. h ≡ 0 on ∂D. (A purely normal concentration is essential here — isotropically shrinking bumps do not violate boundedness for n ≥ 2; the collar functions f_δ concentrate in the normal direction only. This characterization of dom(T ∗) is classical: Chen–Shaw, Partial Differential Equations in Several Complex Variables, Lemma 4.2.1.)

**Lemma 10.10 (MKH identity, KE form).** Let γ be a (0, 1)-form, smooth on D, satisfying (Neu). Put S¯_k¯_l := ∇¯_kγ¯_l (= ¯∇γ). Then

∥¯∂γ∥² + ∥T ∗γ∥² = ∥γ∥² + ∥ ¯∇γ∥² + ρ_j¯_k W ^jW ^k dσ, dσ := det G dS^(euc) dθ ≥ 0, (MKH)

|∇_xρ|

∂D

with all norms in L²(D, dV) and ρ_j¯_k = ∂²_x_j_x_kρ ≥ 0. In particular the boundary term is ≥ 0.

Proof. Write A := ∥T ∗γ∥² = (∇_jW ^j)(∇_kW ^k) dV = (∇_jW ^j)(∇¯_kW ^k) dV.

**Step 1.** Integrate by parts in ∇¯_k (Lemma 10.9, conjugate): the flux density is

det G(∇_jW ^j)W ^kρ¯_k/|∇ρ| = det G(∇_jW ^j)W ^kρ_k/|∇ρ| = 0 on ∂D by (Neu).

Hence A = − (∇¯_k∇_jW ^j)W ^k dV.

**Step 2.** Commute (Lemma 10.8, (K1)) and trace (K2): ∇¯_k∇_jW ^j = ∇_j∇¯_kW ^j − R_j¯_k^(jl)^W^l ⁼ ∇_j∇¯_kW ^j − g_l¯_kW ^l. Therefore

```
      ∫
A = − (∇_j∇¯_kW ^j)W ^k dV + ∥γ∥².
```

**Step 3.** Integrate by parts in ∇_j with U ^j := (∇¯_kW ^j)W ^k:

```
  ∫                            ∫
− (∇_j∇¯_kW ^j)W ^k dV = −Fl(U) + (∇¯_kW ^j) (∇¯_jW ^k) dV =: −Fl(U) + C.
```

**Step 4 (boundary term).** Let h := W ^jρ_j ∈ C∞(D); by (Neu), h|_(∂D) = 0. The complex field ¯W := W ^k∂¯_k satisfies ¯W(ρ) = W ^kρ_k = 0 on ∂D (ρ real), i.e. ¯W is tangent to ∂D; hence ¯W(h)|_(∂D) = 0. Expanding ¯W(h) = W k[(∇¯_kW ^j)ρ_j + W ^jρ_j¯_k (mixed Hessian of ρ is tensorial), on ∂D:

U^jρ_j = W ^k(∇¯_kW ^j)ρ_j = −ρ_j¯_kW ^jW ^k =⇒ −Fl(U) = ρ_j¯_kW ^jW ^k dσ.

∂D

**Step 5 (the crossed term).** ∇¯_kW ^j = g ¯^(mj)S¯_k_¯_m and ∇¯_jW ^k = ∇_jW ^k, so C = ⟨S, S^t⟩ (transpose pairing), and with S = S^s+S^a (symmetric/antisymmetric parts — pointwise Hermitian-orthogonal: the pairing is invariant under simultaneous transposition of both arguments, so ⟨S^s, S^a⟩ = ⟨(S^s)^t, (S^a)^t⟩ = −⟨S^s, S^a⟩ = 0),

C = ∥S^s∥² −∥S^a∥².

Since (¯∂γ)¯_k¯_l = S¯_k¯_l −S¯_l¯_k = 2S^a_¯_k_¯_l and the (0, 2)-form norm carries the factor ¹₂, ∥¯∂γ∥² = ¹₂∥2S^a∥² = 2∥S^a∥². Adding,

```
                                   ∫
                  (
∥¯∂γ∥² + A = ∥γ∥² + ∥S^s∥² + ∥S^a∥²) + ρ_j¯_kW ^jW ^k dσ,
                                    ∂D
```

which is (MKH) since ∥ ¯∇γ∥² = ∥S∥² = ∥S^s∥² + ∥S^a∥². Positivity of the boundary term: ρ_j¯_k = ∂²_x_j_x_kρ_R ≥ 0 as a matrix.

**Lemma 10.11 (graph density; classical, cited).** Forms smooth on D and belonging to dom(T ∗) are dense in dom(T ∗) ∩ dom(S) for the graph norm γ �→∥γ∥ + ∥T ∗γ∥ + ∥Sγ∥.

This is the classical graph-density lemma of the ¯∂-Neumann theory (Chen–Shaw, Partial Differential Equations in Several Complex Variables, Lemma 4.3.2; Folland–Kohn, The Neumann Problem for the Cauchy–Riemann Complex; going back to Hörmander 1965): its proof is local (partition of unity, tangential mollification — here available globally in (x, θ) with θ-periodic convolution — plus the normal-component correction near ∂D), and requires only a smooth compact boundary and smooth hermitian data up to the boundary, both of which hold here. **Corollary 10.12 (closed MKH inequality).** For every γ ∈ dom(T ∗) ∩ dom(S): the distributional ¯∇γ (in D) lies in L²(D), and

∥Sγ∥² + ∥T ∗γ∥² ≥∥γ∥² + ∥ ¯∇γ∥². (‡1)

Proof. Take smooth γ_ν → γ in graph norm (Lemma 10.11); being smooth on D and in dom(T ∗), each γ_ν satisfies (Neu) (by the necessity direction above), so (MKH) applies to it. By (MKH), ∥ ¯∇γ_ν∥² ≤∥Sγ_ν∥² + ∥T ∗γ_ν∥², bounded; extract ¯∇γ_ν ⇀η in L²(D). Since ¯∇ is first order with smooth coefficients and γ_ν → γ in L², η = ¯∇γ distributionally in D. Pass to the limit in (MKH) using weak lower semicontinuity of ∥ ¯∇· ∥ and dropping the boundary term (≥ 0).

Remark. In particular (‡1) yields the basic estimate (‡0) of Lemma 10.13 below **with constant exactly** 1**, uniformly in** R — the coefficient ∥γ∥² comes from Ric(ω₀) = ω₀ (KE normalization) and the sign of the boundary term from ρ_j¯_k ≥ 0; the saturation argument of Theorem 10.14 depends on this uniformity.

### Abstract lemma (Neumann solution with potentials)

**Lemma 10.13.** Let H₀, H₁, H₂ be Hilbert spaces, T: H₀ → H₁, S: H₁ → H₂ closed densely defined with ran T ⊆ ker S, and suppose

∥γ∥² ≤∥T ∗γ∥² + ∥Sγ∥² ∀ γ ∈ dom(T ∗) ∩ dom(S).

(‡0)

Then for every α ∈ ker S there exists γ_⋆ ∈ dom(T ∗) ∩ ker S such that v := T ∗γ_⋆ satisfies Tv = α, v is the minimal-norm solution of Tv = α, and

∥v∥² = ⟨α, γ_⋆⟩, ∥γ_⋆∥≤∥α∥, ∥v∥≤∥α∥.

Proof. Let h := ker S (closed), α ∈ h. Since ran T ⊆ h, h⊥ ⊆ (ran T)⊥ = ker T ∗; hence the orthogonal projection P onto h preserves dom(T ∗) and T ∗P = T ∗ on dom(T ∗) (for γ ∈ dom(T ∗), γ′′ = (I −P)γ ∈ ker T ∗). In particular dom(T ∗)∩h is dense in h. On h, the form q(γ) := ∥T ∗γ∥², domain dom(T ∗) ∩ h, is closed (T ∗ closed, h closed) and, by (‡0) with Sγ = 0, q(γ) ≥∥γ∥². Its self-adjoint operator Λ ≥ 1 is boundedly invertible; set γ_⋆ := Λ⁻¹α, so ∥γ_⋆∥≤∥α∥, and for all δ ∈ dom(q): ⟨T ∗γ_⋆, T ∗δ⟩ = ⟨α, δ⟩. Let v := T ∗γ_⋆; for w ∈ dom(T ∗), writing w = w′ + w′′ as above: ⟨v, T ∗w⟩ = ⟨v, T ∗w′⟩ = ⟨α, w′⟩ = ⟨α, w⟩ (since α ⊥ h⊥). Hence v ∈ dom(T ∗∗) = dom(T) and Tv = α. v ∈ ran T ∗ ⊆ (ker T)⊥, so v is minimal. Finally ∥v∥² = q(γ_⋆) = ⟨Λγ_⋆, γ_⋆⟩ = ⟨α, γ_⋆⟩≤∥α∥∥γ_⋆∥≤∥α∥∥v∥ (using ∥γ_⋆∥² ≤ q(γ_⋆) = ∥v∥²), so ∥v∥≤∥α∥.

### The Matsushima theorem: holomorphy of the gradient field

**Theorem 10.14 (Matsushima).** Let u := u_p be as in Theorem 10.7, α := ¯∂u (smooth), and

V_p := grad¹,⁰

_ω₀ u_p, V ^j_p := g¯^(kj)∂¯_ku_p.

Then:

1. ι_V_pω₀ = i ¯∂u_p (with the convention ω₀ = ig_j¯_kdζ^j ∧ d¯ζ^k; authors normalizing the gradient as −iV_p obtain ιω₀ = ¯∂u_p; nothing below depends on this factor); pointwise |V_p|²_ω₀ = |¯∂u_p|²_ω₀, hence

```
∫
                                n
   |V_p|²_ω₀ dβ = E₀(λ∗_p) = c =              V_p(p) = 0.
 T                            n + 2̸ = 0;
```

2. ∆u_p + u_p = n (already Theorem 10.7(ii); restated for completeness).
3. **(Holomorphy.)** ¯∂V_p = 0, i.e. each component V ^j_p is holomorphic on T; equivalently ∇⁰,²u_p ≡ 0. Moreover the ¯∂-Neumann potentials of the exhaustion converge, γ_R ⇀ ¯∂u_p weakly in L²_(loc) (full sequence; the limit form is smooth), and the integrated Bochner identity (⋆) holds:

∥¯∂∗_βα∥²_L₂₍_β₎ −∥α∥²_L₂₍_β₎ = ∥¯∂V_p∥²_L₂₍_β₎ (= c − c = 0), div V_p := ∇_jV ^j_p = n − u_p.

Proof. **(1)** ι_V (i g_j¯_kdζ^j ∧ d¯ζ^k) = i V ^jg_j¯_kd¯ζ^k = i u¯_kd¯ζ^k = i¯∂u. Pointwise, |V |²_ω₀ = g_j¯_kV ^jV ^k = g¯^(kj)u_ju¯_k = |¯∂u|²_ω₀ (real frame: ϕ_(jk)ϕ^(lj)ϕ^(mk)u¯_lu_m = ϕ^(ml)u¯_lu_m). Integrate and use Theorem 10.7(i,iii). V_p(p) = 0 since du_p(p) = 0 (Theorem 10.7(iv)).

- (3) Work in L²(dV ); recall **E** = (2π)ⁿV c, and by Theorem 10.7(i,iii):

```
∫
   |α|²_ω₀ dV = (2π)ⁿV E₀(λ∗) = E, min ∥u − c₁∥²_L₂₍_(dV)₎ = (2π)ⁿV Var_β(λ∗) = E. (‡2)
                                   c₁∈C
 T
```

Step 1 (Neumann data on D_R). On each D_R (the smoothed boxes defined after Lemma 10.9) apply Lemma 10.13 with T = ¯∂₀, S = ¯∂₁ (maximal extensions); (‡0) holds by Corollary 10.12 and its Remark, with constant 1 uniformly in R. Since α|_D_R ∈ ker S (distributional restriction)

∫D_R

with ∥α∥²_R := |α|²dV ≤ **E**, we obtain γ_R ∈ dom(T ∗) ∩ ker ¯∂₁ and the **minimal** solution v_R = T ∗γ_R of ¯∂v_R = α on D_R, with

P_R := ∥v_R∥²_L₂₍_D_R₎ = ⟨α, γ_R⟩_R ≤∥α∥²_R, ∥γ_R∥_R ≤∥α∥_R.

(‡3)

By Corollary 10.12 with ¯∂₁γ_R = 0:

P_R = ∥T ∗γ_R∥² ≥∥γ_R∥²_R + ∥ ¯∇γ_R∥²_L²₍_D_R₎_. (‡4)

Step 2 (saturation forced by pinching). **Claim:** P_R → **E.** Upper bound: P_R ≤∥α∥²_R ≤ **E**. Lower bound: along any subsequence, a further subsequence gives v_R ⇀w weakly in L²(D_S, dV) for every S (uniform bounds (‡3), diagonal extraction), with ¯∂w = α on T (distributional limits against C∞ test forms) and ∥w∥²_L₂₍_T₎ ≤ lim inf P_R (lsc on each D_S, then S →∞ by monotone convergence). Now ¯∂(w − u) = 0 distributionally, so w − u is a.e. holomorphic (Weyl); and it lies in L²(dV) — note L²(dV) = L²(e⁻^Φ⁰µ_Ω) by Lemma 10.1(a), with u ∈ L²(dV) because 0 ≤ u_p ≤ n + 1 and dV (T) = (2π)ⁿV < ∞ — so by rank-one (Lemma 10.6(c), applied in the equivalent weighted space) w − u is constant; so by (‡2), ∥w∥² ≥ **E**. Thus lim inf P_R ≥ **E** along every subsequence, proving the claim; moreover then ∥α∥²_R → **E** as well (P_R ≤∥α∥²_R ≤ **E**, and ∥α∥²_R ↑ **E** by monotone convergence). From (‡3), ∥γ_R∥_R ≥ P_R/∥α∥_R, so with (‡4):

c

```
                       P ²_R
∥ ¯∇γ_R∥²_L₂₍_D_R₎ ≤ P_R −  −→ E − E = 0.                    (‡5)
                      ∥α∥²_R
```

Step 3 (limit potential). By (‡3), extract a subsequence with γ_R ⇀γ and v_R ⇀w weakly in L²(D_S) for every S (and, by Step 2, w = u − c₀ for some constant c₀). For any compactly supported smooth (0, 2)-type test tensor φ on T (support in some D_S):

```
⟨γ, ¯∇∗φ⟩ = lim⟨γ_R, ¯∇∗φ⟩ = lim⟨ ¯∇γ_R, φ⟩ = 0
             R               R
```

by Cauchy–Schwarz and (‡5) (here ¯∇γ_R is the L²(D_R) object of Corollary 10.12, which represents the distributional ¯∇γ_R in the interior). Hence

¯∇γ = 0 on T (distributions).

(‡6)

Also, testing T ∗ against C∞ _c: v_R = −g¯^(kj)∇_jγ_(R,)¯_k distributionally in the interior, so in the limit

u − c₀ = w = −g¯^(kj)∇_jγ¯_k = −∇_jW j, W ^j := g¯^(kj)γ¯_k. (‡7)

Step 4 (regularity of γ). From (‡6): for every smooth compactly supported (0, 1)-test ψ, ⟨γ, ¯∇∗ ¯∇ψ⟩ = 0, i.e. γ ∈ L²_(loc) solves the second-order system ¯∇∗ ¯∇γ = 0 in the very weak (distributional) sense; its principal symbol is |ξ⁰,¹|²_ω₀ · Id > 0 for real ξ̸ = 0 — diagonal to principal order — so the system is elliptic with smooth (C^ω) coefficients. Since γ is a priori only L²_(loc) (not H¹_(loc)), we invoke **hypoellipticity of elliptic operators with smooth coefficients acting on distributions** (parametrix construction; Hörmander, The Analysis of Linear Partial Differential Operators I–III — elliptic operators are hypoelliptic, and the principal part here is scalar): γ ∈ C∞(T), and then (‡6) holds classically.

Step 5 (identification V_p = W, holomorphy). With γ smooth, differentiate (‡7):

```
                       (                            (
∂¯_lu = −∇¯_l∇_jW ^j = −∇_j ∇¯_lW ^j) − [∇¯_l, ∇_j]W ^j = −∇_j ∇¯_lW ^j) + R_j¯_l^(jm)W m.
```

By (‡6), ∇¯_lW ^j = g¯^(kj)∇¯_lγ¯_k = 0; by (K1)–(K2), R_j¯_l^(jm)W m = g_m¯_lW m; hence

u¯_l = g_m¯_lW ^m, i.e. V ^j_p = g¯^(lj)u¯_l = W j, γ = ¯∂u_p.

Therefore ∂¯_lV ^j_p = ∇¯_lW j = 0: V_p **is holomorphic**, and equivalently ∇⁰,²u_p = ¯∇ ¯∂u_p = ¯∇γ = 0 (the equivalence is the identity ∂¯_kV ^j = g¯^(lj)∇¯_k∇¯_lu, proved by expanding ∂¯_k(g¯^(lj)u¯_l) with ∂¯_kg¯^(lj) = −g¯^(lm)(∂¯_kg_m_¯_q)g¯^(qj) and recognizing the barred Christoffel).

Step 6 (the identities in (3)). divV_p = ∇_jV ^j_p = g¯^(kj)∇_ju¯_k = ∆u_p = n − u_p (Theorem 10.7(ii)); comparing with (‡7) also fixes c₀ = n — a consistency check. Finally, ¯∂∗_βα = L₀u₀ = −∆u_p = u_p − n (with u₀ := u_p − n) (Lemma 10.6, Theorem 10.7), so ∥¯∂∗_βα∥²_L₂₍_β₎ = Var_β(λ∗) = c, ∥α∥²_L₂₍_β₎ = E₀ = c, and ∥¯∂V_p∥² = ∥∇⁰,²u_p∥² = 0: (⋆) holds with both sides equal to 0. (Also, every weak limit point of (v_R) was identified as u_p − n and of (γ_R) as ¯∂u_p; a bounded sequence with a unique weak limit point converges weakly, so the full sequences converge.)

**Remark.** Rank-one (lattice hypothesis) entered three times: Theorem 10.5; ker L₀ = C; and Step 2 of Theorem 10.14 (identification of all limit solutions as u − const). The centroid hypothesis entered only through (P1) (existence of the KE potential, Ric = ω₀), which produced the exact constant 1 in (MKH) and in Hörmander. Extremality (τ = n + 1) entered through (E1)–(E2) via Theorem 9.6 and the pinching, which is what forces the saturation (‡5): **the Levi flux of the smooth approximants and the** ¯∇**-energy are squeezed to zero by the spectral equality** — this is the rigorous form of “flux terms vanish along subsequences”, with no cutoff at infinity required.

**The model case** (n = 1**) revisited**

Model: K = S, ω₀ = (n + 1)ω_(FS) on Pⁿ ⊃ T, u_p = (n + 1) |^w|²

1+|w|².

1. **Law and moments.** (E1): density ^(nλ)ⁿ⁻¹

₍_n₊₁₎_n on [0, n + 1]; E = n, Var = ⁿ _n₊₂ = c. n = 1:

uniform on [0, 2], E = 1, Var = ¹₃. n = 2: density ²^λ

₉ on [0, 3]: E = 2, Var = ¹₂ = c.

2. **Eigen-equation, sign and eigenvalue.** Model: g_j¯_k(0) = (n + 1)δ_(jk), u ≈ (n + 1)|w|² 1 ∑

near w = 0, so ∆u(0) = _n₊₁ _j(n + 1) = n and u(0) = 0: ∆u + u = n; equivalently L₀(u − n) = −∆(u − n) = u − n: eigenvalue exactly 1 (consistent with Lemma 10.6’s L₀ = −∆ and Theorem 10.5’s spectral gap at 1).

3. **Energy and gradient field** (n = 1). |¯∂u|²^ω₀ ⁼ ^u⁽²⁻^u⁾; with u uniform on [0, 2]: E₀ =

2

∫ ₂ _u₍₂₋_u₎ _(du)

₀ ₂ ₂ = ¹₃ = c = Var (Theorem 10.7 pinching saturated). V = grad¹,⁰u = w∂_w:

```
                      ∫
(1+|w|₂)₂ = u(2−u) 2|w|²
```

holomorphic, V (p) = 0; |V |²_ω₀ =

₂; |V |²dβ = ¹₃ = c; divV = ∆u =

1 − u = n − u (at w = 0: 1 = n).

4. **Hessian identities.** The model Hessian identity u_j¯_k = ⁿ⁺¹⁻^u _n₊₁₋_u gives ∆u = n−u _n₊₁ g_j¯_k− ^u_j^u_¯_k

and, with the law, |∇¹,¹u|²dβ = (∆u)²dβ (for n = 2: ¹₉E[(3 − 2u)² + (3 − u)²] = ¹₂ = E[(2 − u)²]), consistent with (MKH) (no extra curvature term between ∥∇¹,¹u∥² and ∥∆u∥²), while ∥∇⁰,²u∥² = ∥∆u∥² −∥¯∂u∥² = c − c = 0: exactly (⋆) and Theorem 10.14(3).

5. **Hörmander constant.** Torus-invariant test functions in Theorem 10.5, transported by Lemma 10.1(e), reproduce the real Brascamp–Lieb inequality with constant 1.

This completes the proofs of Theorems 10.5, 10.7 and 10.14. The classical results cited in this section are the Hörmander–Demailly weighted L² estimate with constant 1 [Demailly CADG VIII, Thm (6.1); Hörmander 1965], Kato’s representation theorems for closed forms [Kato VI.2.1, VI.2.23], interior and analytic elliptic regularity (Morrey–Nirenberg; Morrey; Hopf; Hörmander), and the graph-norm density lemma for the ¯∂-Neumann complex on smoothly bounded domains [Hörmander 1965, Prop. 1.2.4; Folland–Kohn; Chen–Shaw], the last of which is the only cited input specific to the boundary theory (its hypotheses — smooth compact boundary, smooth data up to the boundary — hold for the smoothed boxes D_R).

## 11 Rigidity: the Laurent-mode structure of the eigenfunctions and the identification K = A(S)

This section completes the equality case. The logical chain is: **11A** (the Laurent-mode structure of u_p: representation, finite window, functional equations, supporting hyperplanes, spanning) → **11B** (the unique base-zero theorem, the log-affine rigidity of ∇ϕ∗, balance, integrality, exclusion of products, and the conclusion K = A(S)).

**11A. The Laurent-mode structure of** u_p

Throughout this subsection u = u_p, V_p = grad¹,⁰u_p (holomorphic, by Theorem 10.14), v^j := V ^j_p ∈O(T) with Laurent coefficients c^j_m, c_m = (c¹_m,..., cⁿ_m), Λ = Λ(p) := {m: c_m̸ = 0}, σ_m(x) := ⟨m, x⟩, y = ∇ϕ(x), M(y) := D²ϕ∗(y), N := n + 1.

**11A-I. Mode representation and pinning Theorem 11A.1 (representation).** For every m ∈ Zⁿ let ˆu_m(x) := (2π)⁻ⁿ ∫ u e⁻^i⟨^(m,θ)⟩dθ. Then there are constants b_m ∈ C with

ˆu_m(x) = e^σ^m⁽^x⁾/² ℓ_m(∇ϕ(x)), ℓ_m(y) := ⟨c_m, y⟩ + b_m,

and moreover b₀ = n, c₀ ∈ Rⁿ, while for m̸ = 0

b_m = −⟨m, c_m⟩, ℓ_m(y) = ⟨c_m, y − m⟩.

Also ˆu₋_m = ˆu_m, hence the **pair relation**

ℓ₋_m(y) = e^σ^m⁽^x⁾ ℓ_m(y) (y = ∇ϕ(x), x ∈ Rⁿ). (PR)

Proof. u ∈ C^ω, 0 ≤ u ≤ N, so ˆu_m ∈ C∞, |ˆu_m| ≤ N. We use the following modewise calculus, valid for w ∈ C¹(Rⁿ × Tⁿ): �

(∂_x_kw)_m = ∂_x_k ˆw_m (differentiation under the integral, locally uniform); �

(∂_θ_kw)_m = im_k ˆw_m (integration by parts on Tⁿ); multiplication by a θ-independent g(x) commutes with ˆ· _m; and if w = ∑_m_′ A_m′(x)e^i⟨^m′^(,θ)⟩ converges normally on compacts then ˆw_m = A_m (termwise integration and orthogonality). Laurent series of holomorphic functions on (C∗)ⁿ converge normally on compacts, so these rules apply to v^j and, since ∆= ϕ^(jk)(x) ∂_x_j − i )(

∂x_k + i )

₂∂_θ_j

₂∂_θ_k, they give the commutation � _x_j (∆u)_m e^i⟨^(m,θ)⟩ = ∆ ˆu_m e^i⟨^(m,θ)⟩) used below. From V_p = grad¹,⁰u: u¯_k = ϕ_(jk)v^j. In ζ_j = ₂ + iθ_j, ∂¯_ζ_k = ∂_x_k + ^i₂∂_θ_k; mode extraction gives

2 )

∂_x_k − ^m^k ˆu_m = ϕ_(jk)(x)c^j_me^σ^m/², i.e. ∇_x e⁻^σ^m/²ˆu_m = D²ϕ(x) c_m = ∇_x⟨c_m, ∇ϕ⟩. Since Rⁿ is connected, e⁻^σ^m/²ˆu_m = ⟨c_m, ∇ϕ⟩ + b_m.

Pinning: write ˆu_me^i⟨^(m,θ)⟩ = G_m(x)e⟨^(m,ζ)⟩, G_m = ℓ_m ◦∇ϕ. Since e⟨^(m,ζ)⟩ is holomorphic, = ϕ_(jk)[

∆ G_me⟨^(m,ζ)⟩)

∂_j∂_kG_m + m_j∂_kG_m e⟨^(m,ζ)⟩. Now ∂_kG_m = ϕ_(kl)c^l_m, ϕ^(jk)∂_j∂_kG_m = c^l_m _ϕ_(jk)_ϕ_(jkl) ₌ c^l_m∂_x_l log det D²ϕ = −⟨c_m, ∇ϕ⟩, and ϕ^(jk)m_jϕ_(kl)c^l_m = ⟨m, c_m⟩. The mode-m part of ∆u = n − u is −ˆu_m for m̸ = 0 (resp. n−ˆu₀), whence −⟨c_m, ∇ϕ⟩+⟨m, c_m⟩ = −⟨c_m, ∇ϕ⟩−b_m, i.e. b_m = −⟨m, c_m⟩; for m = 0, b₀ = n, and reality of u forces c₀ real. (PR) is ˆu₋_m = ˆu_m rewritten.

**Corollary 11A.2.** Λ := {m: c_m̸ = 0} satisfies Λ = −Λ; q_m := ℓ_mℓ₋_m is, on intK, real-valued with q_m = e^σ^m|ℓ_m|² = |ˆu_m|² ∈ [0, N²]; hence q_m is a **real quadratic polynomial**, 0 ≤ q_m ≤ N² on K, and |ℓ_m ◦∇ϕ| ≤ C_(K,m)e⁻^σ^m, |ˆu_m| ≤ C_(K,m)e⁻^σ^m/² with C_(K,m) = sup_K |ℓ₋_m|.

Proof. If c_m̸ = 0 then ˆu_m̸ ≡ 0 (ℓ_m nonconstant affine cannot vanish on the open set intK), so ˆu₋_m = ˆu_m̸ ≡ 0; if c₋_m = 0 then also b₋_m = −⟨−m, c₋_m⟩ = 0 (the pinning identity of Theorem 11A.1, valid for every nonzero mode), so ˆu₋_m ≡ 0 — contradiction; hence c₋_m̸ = 0. From (PR), q_m = e^σ^m|ℓ_m|² ≥ 0 and = |ˆu_m|² ≤ N² on intK; a polynomial real on an open set has real coefficients. Finally |ℓ_m| = e⁻^σ^m|ℓ₋_m| ≤ C_(K,m)e⁻^σ^m.

**11A-II. The window:** Λ **is finite Theorem 11A.3.** Λ ⊆ 2K ∩ Zⁿ; in particular |Λ| ≤ #(2K ∩ Zⁿ) < ∞.

Proof. Let m ∈ Λ \ {0}. Taking real or imaginary parts of ℓ_m, there exist a ∈ Rⁿ \ {0}, b ∈ R with

|⟨a, ∇ϕ(x)⟩ + b| ≤ N e⁻^σ^m⁽^x⁾/² (x ∈ Rⁿ).

(11A.2.1)

(If Re c_m = 0 use Im; a nonzero constant is impossible in (11A.2.1).) Let H_s := {⟨m, x⟩≥ s}. Since ∇ϕ is a diffeomorphism with (∇ϕ)_#(e⁻^ϕdx) = dy|_K,

```
∫
                   || ≤
```

||| ≤ 2N(diamK)ⁿ⁻¹ _e₋_(s/)₂

```
_H_s e⁻^ϕdx = ||∇ϕ(H_s) |||{y ∈ K : |⟨a, y⟩ + b| ≤ Ne⁻^(s/)²}
                                                                |a|
```

(the set on the right lies in a slab of width 2Ne⁻^(s/)²/|a| orthogonal to e := a/|a|; by Fubini its volume is at most that width times sup_t Hⁿ⁻¹(K ∩{⟨e, y⟩ = t}), and each section, convex of diameter ≤ diam K, lies in an (n − 1)-cube of side diam K, so Hⁿ⁻¹ ≤ (diamK)ⁿ⁻¹). Conversely, let ξ be **any** unit vector with ⟨m, ξ⟩ > 0 and set x_s := ^s⁺|^m|

_⟨_(m,ξ)_⟩ ξ. The unit ball B₁(x_s) ⊆ H_s, and on it h_K ≤ ⁽^s⁺|^m|⁾^h^K⁽^ξ⁾ + ¯h with ¯h := max_|_w_(|≤)₁ h_K(w). Using ϕ ≤ ϕ(0) + h_K,

```
⟨m,ξ⟩
        ∫                            (              )
                                       − (s+|m|)h_K(ξ)
            e⁻^ϕdx ≥ c_ne⁻^ϕ⁽⁰⁾⁻¯^h exp      ⟨m,ξ⟩ .
          H_s
```

Comparing the exponential rates as s →∞ forces h_K(ξ)/⟨m, ξ⟩≥ ¹₂, i.e. ⟨m, ξ⟩≤ 2h_K(ξ) — for every unit ξ with ⟨m, ξ⟩ > 0; for units with ⟨m, ξ⟩≤ 0 the inequality is trivial (h_K > 0 as 0 ∈ intK). Thus ⟨m, ξ⟩≤ h₂_K(ξ) for all ξ, i.e. m ∈ 2K.

**Theorem 11A.4 (nontriviality).** Λ \ {0}̸ = ∅.

Proof. If not, u = ˆu₀ = n + ⟨c₀, ∇ϕ(x)⟩. Then u ≥ 0 means ⟨c₀, y⟩≥−n on the open set intK = ∇ϕ(Rⁿ), and u(p) = 0 means the affine function ⟨c₀, ·⟩ attains the value −n — its infimum over the open set int K — at the **interior** point ∇ϕ(L(p)), where L(p) := (log |p₁|²,..., log |p_n|²) denotes the log coordinates of p. An affine function attaining an interior minimum is constant, so c₀ = 0; but then u ≡ n, contradicting u(p) = 0̸ = n.

**11A-III. The functional equations; supporting hyperplanes; rows of** D²ϕ∗ **Theorem 11A.5.** Let m ∈ Λ \ {0}. Then:

1. ℓ_m has no zero in intK, and c_m = e^(iχ)^ma_m with a_m ∈ Rⁿ \ {0} (real phase).
2. With Λ_m(y) := ε_m⟨a_m, y − m⟩ > 0 on intK (ε_m = ±1),

```
                    e_σ_m₍_y₎ = Λ₋_m(y)
                                        σ_m(y) = ⟨m, ∇ϕ∗(y)⟩,              (FE)
                             Λ_m(y) ,
and q_m = Λ_mΛ₋_m ≤ N² on K.
```

3. inf_(int)_K Λ_±_m = 0; hence H_m := {y: ⟨a_m, y⟩ = ⟨a_m, m⟩} is a **supporting hyperplane of** K **containing the lattice point** m. In particular m /∈ intK: Λ \ {0} ⊆ (2K \ intK) ∩ Zⁿ.
4. **Row formula:** on intK,

```
D²ϕ∗(y) m = ∇_y log Λ₋_m(y) −∇_y log Λ_m(y) = ε⁻^ma⁻^m     (ROW)
                                      Λ₋_m(y) − ε^ma^m Λ_m(y).
```

Proof. (1) By Corollary 11A.2, q_m = ℓ_mℓ₋_m is a real quadratic, and q_m̸ ≡ 0 (both factors are nonzero affine forms, by c_m̸ = 0 and Corollary 11A.2). Conjugating, ¯ℓ_m ¯ℓ₋_m = ℓ_mℓ₋_m; by unique factorization in C[y], ¯ℓ_m is a scalar multiple of ℓ_m or of ℓ₋_m. Case (i): ¯ℓ_m = µℓ_m. Conjugating again gives |µ| = 1; choosing χ_m with e²^(iχ)^m = ¯µ makes e⁻^(iχ)^mℓ_m real — i.e. ℓ_m is a real form times a phase, as claimed. (This covers the degenerate subcase ℓ₋_m ∝ ℓ_m, where both alternatives reduce to case (i).) Case (ii): ¯ℓ_m = νℓ₋_m with ℓ_m not proportional to a real form. Then ℓ₋_m = λ¯ℓ_m (λ = ν⁻¹), and (PR) reads λ¯ℓ_m = e^σ^m ¯ℓ_m on int K, so e^σ^m ≡ λ off the zero set of ¯ℓ_m, hence everywhere by continuity — contradicting that σ_m = ⟨m, ∇ϕ∗(y)⟩ is unbounded on int K (∇ϕ∗ is onto Rⁿ). So case (i) holds: ℓ_m = e^(iχ)^mL_m, L_m = ⟨a_m, y − m⟩ real affine; likewise

- the dichotomy applied to −m, whose case (ii) (¯ℓ₋_m ∝ ℓ_m) is, after conjugation, the same proportionality as the case (ii) just excluded — ℓ₋_m = e^(iχ)⁻^mL₋_m with L₋_m real affine. Then (PR) reads e^(iχ)⁻^mL₋_m = e^σ^m e⁻^(iχ)^mL_m; with L_±_m real and e^σ^m > 0, the phase factor must be ±1, so e^σ^m = ±L₋_m/L_m on intK off zeros. If L_m(y⁰) = 0, y⁰ ∈ intK, finiteness and positivity of e^σ^m⁽^y⁰⁾ force L₋_m(y⁰) = 0; two affine hyperplanes meeting intK in the same nonempty set coincide, giving L₋_m = cL_m and e^σ^m constant — contradiction. So L_±_m̸ = 0 on intK; fixing signs ε_±_m and using positivity of e^σ^m yields (FE), and q_m = Λ_mΛ₋_m.
    - (3) σ_m is unbounded above on intK while Λ₋_m is bounded on K; by (FE), inf Λ_m = 0, attained on ¯K; since Λ_m > 0 on intK and vanishes exactly on H_m, H_m supports ¯K, and Λ_m(m) = 0, i.e. m ∈ H_m. A supporting hyperplane misses intK, so m /∈ intK. The same argument applied to −m (using unboundedness of σ₋_m = −σ_m) gives inf_(int)_K Λ₋_m = 0 and the supporting hyperplane H₋_m ∋−m.
    - (4) Differentiate (FE): ∇_yσ_m = D²ϕ∗(y)m.

(The next two propositions are consequences of (FE)/(ROW) that are not needed for the proof of the main theorem.)

**Proposition 11A.6 (difference identity).** For m ∈ Λ \ {0} set

f_m := e^σ^m⟨M(y)⁻¹c_m, ¯c_m⟩ = e^σ^m⟨M(y)⁻¹a_m, a_m⟩ (≥ 0, continuous on intK),

and f₀ := ⟨M⁻¹c₀, c₀⟩. Then, pointwise on intK,

f_m − f₋_m = −Λ_m(y) ε₋_m⟨a₋_m, m⟩− Λ₋_m(y) ε_m⟨a_m, m⟩

- an affine function, bounded on K. In particular f_m is bounded (resp. ν-integrable for any finite measure) iff f₋_m is.

Proof. From (ROW), ε_ma_m = e⁻^σ^mε₋_ma₋_m−Λ_m Mm. Insert in ⟨M⁻¹a_m, a_m⟩, expand, multiply by e^σ^m, use e^σ^mΛ²_m = Λ_mΛ₋_m and κ_m := ⟨Mm, m⟩ = ^ε⁻^m⟨^a⁻^m^(,m)⟩

_Λ₋_m ⁻ ^ε_m⟨^a_m^(,m)⟩, and note e⁻^σ^m =

Λ_m

e^σ⁻^m.

**Proposition 11A.7 (cage relations).** For all m, m′ ∈ Λ \ {0}, symmetry of D²ϕ∗ and (ROW) give the rational identity on intK

```
ε₋_m⟨a₋_m, m′⟩ − ε_m⟨a_m, m′⟩ = ε₋_m′⟨a₋_m′, m⟩ − ε_m′⟨a_m′, m⟩
                                                       .
    Λ₋_m           Λ_m           Λ₋_m′          Λ_m′
```

Matching simple poles: for m′̸ = ±m, **either** ⟨a_m, m′⟩ = 0 **or** H_m ∈{H_m′, H₋_m′}.

Proof of the pole matching. Three ingredients. (a) Both sides of the displayed identity are global rational functions of y agreeing on the open set intK, hence identical on Rⁿ (off the pole locus).

- (b) H_m̸ = H₋_m — so there is no internal cancellation between the two terms of one side: if H_m = H₋_m then m, −m ∈ H_m (pinning), hence 0 = ¹₂(m + (−m)) ∈ H_m, impossible since H_m supports K and 0 ∈ intK; likewise H_m′̸ = H₋_m′. (c) Now suppose H_m /∈{H_m′, H₋_m′}; multiply the identity by Λ_m and let y → y⁰, where y⁰ ∈ H_m \ (H₋_m ∪ H_m′ ∪ H₋_m′) — such y⁰ exists since a hyperplane is not covered by finitely many other hyperplanes. The left side tends to −ε_m⟨a_m, m′⟩ and the right side to 0; hence ⟨a_m, m′⟩ = 0.

Moreover, by Parseval and (∇ϕ)_#(e⁻^ϕdx) = dy|_K,

```
∫                   ∫
                ∑                     n
   ⟨c₀, y⟩² dy +       Λ_mΛ₋_m dy =
 K                   K              n + 2 V.
              m∈Λ\0
```

Proof of the Parseval identity. (i) In the chart, m = (2π)⁻ⁿe⁻^ϕ⁽^x⁾dx dθ (Lemma 10.1(a) with µ_Ω = dx dθ), so m(T) = e⁻^ϕdx = V. (ii) u is real-analytic and nonconstant (a constant would contradict the exact law of Theorem 10.7(v)), so {u = N} is a proper analytic subset, m-null; with the exact law m({u < λ}) = λⁿ/n! on [0, N], the law of u under m is^λⁿ⁻¹ ₍_n₋_(1)!)dλ, whence

```
∫                                  ∫
              Nⁿ⁺¹                                Nⁿ⁺²
   u dm =                            u² dm =                             V.
          (n + 1)(n − 1)! = nV,               (n + 2)(n − 1)! = n(n + 1)² n + 2
                                 ∫            m ∫
```

- (iii) Fiberwise Parseval in θ plus Tonelli: u² dm = ∑ |ˆu_m|²e⁻^ϕdx, and each term equals _K q_m dy since |ˆu_m|² = e^σ^m|ℓ_m|² = q_m(y) is a function of y alone (by (PR)) and by the pushforward; the sum is finite by the window (Theorem 11A.3). (iv) For m = 0: _K(n + ⟨c₀, y⟩)²dy = n²V + _K⟨c₀, y⟩²dy, the cross term vanishing by b(K) = 0. Subtracting n²V from nV matches (ii), consistent with the chart normalization.)

n+2

### 11A-IV. Degeneracy exclusion: the active modes span

_K(n+⟨c₀, y⟩)dy =

- (ii) and using ⁿ⁽ⁿ⁺¹⁾² −n² = _n₊₂ⁿ yields the display. (As a byproduct, u dm =

**Lemma 11A.8 (spanning).** For every p ∈ T: span_R Λ(p) \ {0} = Rⁿ.

Proof. Suppose W := span_R(Λ(p) \ {0}) has dim W = n − d with d ≥ 1 (the case Λ \ {0} = ∅ is excluded by Theorem 11A.4). The θ-dependence of u_p is entirely through the characters e^i⟨^(m,θ)⟩, m ∈ Λ(p) ⊆ W (Theorem 11A.1, with normal convergence of the mode series on compacts). Let

T⊥ _W := {e^(iβ) ∈ (S¹)ⁿ: ⟨m, β⟩∈ 2πZ ∀m ∈ Λ(p)}◦,

the identity component of the annihilator subtorus; since the subgroup of Zⁿ generated by Λ(p) has rank ≤ n − d (for integer vectors, rank of the generated subgroup = dimension of the real span), the annihilator is a closed subgroup of (S¹)ⁿ with Lie algebra ⊇ W ⊥, so dim T⊥

_W ≥ d ≥ 1.

Then u_p is invariant under the (isometric, Φ₀-preserving) action of T⊥_W: for e^(iβ) ∈ T⊥_W, the continuous functions u_p(x, θ + β) and u_p(x, θ) of θ ∈ Tⁿ have identical Fourier coefficients (ˆu_m �→ e^i⟨^(m,β)⟩ˆu_m = ˆu_m on the support Λ(p)∪{0} of the Fourier expansion — modes with c_m = 0, m̸ = 0, vanish by pinning), hence are equal. By invariance and u_p(p) = 0, u_p vanishes identically on the orbit O := p · T⊥

_W, a compact embedded torus of dimension d′ = dim T⊥

_W ≥ 1 (the rotation action is free). Since moreover u_p ≥ 0, every point of O is a minimum: du_p = 0 on O. Taylor expansion with a uniform second-derivative bound on a compact tubular neighborhood gives u_p ≤ C dist(·, O)² there: with q the nearest point of O to z, u_p(z) ≤ ¹₂∥D²u_p∥_L∞|z − q|², the segment qz staying within distance |z − q| of O. Hence

{u_p < λ} ⊇{z: dist(z, O) < λ/C} (λ small).

The right side is a tube of radius r = λ/C about the compact d′-manifold O. In the flat chart, O = {x^p}×(θ^p+T⊥

_W ), and the r-tube contains Bⁿ_(r/)₂(x^p)×{θ: dist_Tn(θ, θ^p+T⊥

_W) < r/2}, of dx dθ-

measure ≥ c rⁿ · rⁿ⁻^d′ (any two smooth metrics are bi-Lipschitz on the compact neighborhood, so the choice of dist is immaterial); since m has a smooth positive density there, its m-mass is ≥ c₀ r²ⁿ⁻^d′ = c₀ (λ/C)ⁿ⁻^d′/² for small r. But m({u_p < λ}) = λⁿ/n! exactly (Theorem 10.7), and λⁿ⁻^d′/²/λⁿ →∞ as λ ↓ 0 when d′ ≥ 1: contradiction.

To summarize: for every p the active set Λ(p) ⊆ (2K \ intK) ∩ Zⁿ) ∪{0} is finite, spans Rⁿ, and carries the exact functional equations (FE)/(ROW) with supporting hyperplanes of K at lattice points.

**11B. Conclusion of the equality case: from the spanning modes to** K = A(S)

**11B-A. Zeros of** u_p**: the unique base-zero theorem Theorem 11B.1 (unique base-zero).** u⁻¹ _p (0) = {p}. Moreover at p = (x⁰, θ⁰), in the chart (x, θ),

u_(xx)(p) = ¹₂D²ϕ(x⁰), u_(xθ)(p) = 0, u_(θθ)(p) = 2D²ϕ(x⁰).

Proof. **(1) Laplacian in the chart.** With ζ_j = ^x^j₂ + iθ_j one has ∂_ζ_j = ∂_x_j + ¹₂_i _∂_θ_j, _∂_¯_ζ_k ₌ ∂_x_k − ¹₂_i∂_θ_k, hence (the mixed terms cancel against the symmetric ϕ^(jk)):

```
                         (                 )
∆u = ϕ^(jk) ∂² u = ϕ^(jk) u_x_j_x_k + ¹ 4 uθ_jθ_k .
             ζ_j ¯ζ_k
```

(Cf. the n = 1 model in §11B-J.1.) At any zero q = (x^q, θ^q) of u: u(q) = 0 is a minimum of u ≥ 0, so ∇u(q) = 0, the full (2n) × (2n) Hessian H_q ⪰ 0, and ∆u(q) = n − u(q) = n, i.e. with Φ := D²ϕ(x^q) and blocks A = u_(xx)(q), B = u_(θθ)(q), C = u_(xθ)(q):

tr(Φ⁻¹A) + ¹₄ tr(Φ⁻¹B) = n. (11B:A.1)

- (2) **Nondegeneracy of every zero.** Suppose H_qe = 0 for a unit vector e. Since u is smooth, √

u(q + te) ≤ C₃|t|³, and for nonnegative C² functions |∇u| ≤ 2Mu holds on a neighbourhood of q, with M := sup_B₍_(q,)₂_ρ₎ ∥D²u∥ for a fixed small ρ > 0: for y ∈ B(q, ρ) with ∇u(y)̸ = 0, Taylor along w := ∇u(y)/|∇u(y)| gives 0 ≤ u(y − tw) ≤ u(y) − t|∇u(y)| + ^M₂ t² for 0 ≤ t ≤ ρ, and the choice t = |∇u(y)|/M — admissible (≤ ρ) near q since ∇u(q) = 0 — yields the bound. Hence

√

for |t| ≤ ε₁λ¹/³ and s ∈ e⊥ with |s| ≤ ε₂ λ,

u(q + te + s) ≤ C₃|t|³ + 2MC₃|t|³ |s| + ^M₂ |s|² < λ

for small fixed ε₁, ε₂. So {u < λ} contains a tube of Lebesgue measure ≥ c λ¹/³ · λ⁽²ⁿ⁻¹⁾/² = cλ ⁿ⁻¹/⁶; since m has a locally positive smooth density, m({u < λ}) ≥ c′λⁿ⁻¹/⁶, and n − ¹₆ < n contradicts the exact law λⁿ/n! as λ ↓ 0. Hence H_q ≻ 0 at every zero; zeros are isolated.

- (3) **Local mass.** Fix a finite set q₁,..., q_N of zeros. By smoothness, u ≤ ¹₂⟨H_q_iσ, σ⟩ + C_i|σ|³ in local coordinates σ near q_i; hence on the ellipsoid E_i(λ, ε) := {¹₂⟨(H_q_i + εI)σ, σ⟩ < λ} one has u ≤ ¹₂⟨(H_q_i + εI)σ, σ⟩− ^ε₂|σ|² + C_i|σ|³ < λ provided |σ| ≤ ε/(2C_i) — which holds on all of E_i(λ, ε) for λ small, since E_i(λ, ε) ⊆{|σ| ≤ 2λ/ε}. Thus for every ε > 0 and all small λ, {u < λ} contains the ellipsoids E_i(λ, ε), pairwise disjoint for small λ (the zeros are isolated), of Lebesgue volume ω₂_n(2λ)ⁿ det(H_q_i + εI)⁻¹/², ω₂_n = πⁿ/n!. Using the density asymptotics

e−ϕ(x)

₍₂_π₎_n = (1 + o(1))^e⁻^ϕ⁽^(xqi)⁾ on E_i(λ, ε), dividing the exact law by λⁿ, letting λ ↓ 0, then ε ↓ 0:

```
(2π)ⁿ
           ∑ ^N ^e⁻^ϕ⁽^x^(qi)⁾ 2ⁿω₂_n 1
                      · √        ≤                         (11B:A.2)
           _i₌₁ (2π)ⁿ
```

det H_q_i n!.

- (4) **Determinant bound from (11B:A.1) and KE.** By Fischer’s inequality for psd block matrices, det H_q ≤ det A det B. By AM–GM applied to the eigenvalues of Φ⁻¹/²AΦ⁻¹/² (resp. B): det A ≤ (a/n)ⁿ det Φ, det B ≤ (4b/n)ⁿ det Φ, where a := tr(Φ⁻¹A), b := ¹₄ tr(Φ⁻¹B), a + b = n by (11B:A.1). Hence, using ab ≤ n²/4 and the **KE equation** det Φ = e⁻^ϕ⁽^x^q⁾:

det H_q ≤ 4ⁿ (ab)ⁿ

n₂_n (det Φ)² ≤ e⁻²^ϕ⁽^x^q⁾. (11B:A.3)

Plugging (11B:A.3) into (11B:A.2): each summand is ≥ ²ⁿ^ω²ⁿ _n_!, so N ≤ 1. Since u(p) = 0, p is the unique zero; equality throughout forces a = b = n/2, C = 0, A = ¹₂Φ, B = 2Φ.

(2π)ⁿ = 1

(Theorem 11B.1 independently reproves Lemma 11A.8: a rank-deficient Λ would produce a positive-dimensional torus of zeros.)

**11B-B. The canonical log-affine representation of** ∇ϕ∗ **and the root patterns Lemma 11B.2 (independence).** Let ℓ₁,..., ℓ_r be affine functions (write n_α := ∇ℓ_α̸ = 0) with pairwise distinct zero hyperplanes H_α = {ℓ_α = 0} ⊂ Rⁿ, all ℓ_α > 0 on a nonempty open set U (so that the logarithms are defined). Then {1, log ℓ₁,..., log ℓ_r} and {1/ℓ₁,..., 1/ℓ_r} (together with constants) are linearly independent over R as functions on U (also with vector or matrix coefficients, componentwise).

Proof. If c₀ + ∑ c_α log ℓ_α ≡ 0 on U, take gradients and multiply by ∏_β ℓ_β: a polynomial identity on U, hence on Rⁿ. Restrict to a point of H_α \ ⋃_β_̸₌_α H_β (nonempty: a hyperplane is not a finite union of proper affine subsets of itself): c_αn_α _β_̸₌_α ℓ_β = 0 there with the product̸ ≡ 0 on H_α, so c_α = 0; then c₀ = 0. The 1/ℓ_α case is identical.

**Theorem 11B.3 (representation and patterns).** There are finitely many **pairwise distinct supporting hyperplanes** H₁,..., H_r of K (r ≤ 2n), affine ℓ_α > 0 on int K with H_α = {ℓ_α = 0}, vectors w_α ∈ Rⁿ \ {0} and κ ∈ Rⁿ with

r

∇ϕ∗(y) = κ + w_α log ℓ_α(y) (y ∈ int K),

```
                                           (11B:B.1)
α=1
```

and this representation is unique (given the normalization of the ℓ_α; rescalings are absorbed into κ). Moreover {H_α} = {H_±_m: m ∈ Λ(p) \ 0} — in particular **each** H_α **contains a lattice point of** 2K ∩ Zⁿ — and for every m ∈ Λ(p) \ {0} there are indices α(m)̸ = α(−m) with

```
          −1, α = α(m)
⟨m, w_α⟩ = +1, α = α(−m) H_α₍_±_m₎ = H_±_m.       (11B:B.2)
```

0, else,

Proof. By Lemma 11A.8 choose a basis m⁽¹⁾,..., m⁽ⁿ⁾ ∈ Λ\0 with dual basis ξ₁,..., ξ_n. By (FE) (Theorem 11A.5(2)), ⟨m⁽^i⁾, ∇ϕ∗⟩ = log Λ₋_m(i) −log Λ_m(i), so ∇ϕ∗ = ∑_i ξ_i log Λ₋_m(i) −log Λ_m(i), which has the form (11B:B.1) with hyperplane list the distinct elements of {H_±_m(i)} (write α(±m) for the index of the list with H_α₍_±_m₎ = H_±_m; each Λ_±_m = t_±_mℓ_α₍_±_m₎ with t_±_m > 0, and the constants log t_±_m go into κ); a priori some coefficients could be 0. Uniqueness: given two representations (11B:B.1) with possibly different lists and nonzero coefficient vectors, first normalize the affine forms of coinciding hyperplanes to agree (rescalings shift constants into κ), then subtract and apply Lemma 11B.2 componentwise to the merged family of distinct hyperplanes on a small ball U ⊂ int K where all forms are positive: the coefficient of every hyperplane appearing in only one list must vanish — contradicting nonzeroness — and the shared coefficients and κ agree. By Theorem 11A.5(3) each listed H supports K and contains its lattice point ±m⁽^i⁾. Note H_m̸ = H₋_m always: otherwise Λ₋_m = cΛ_m and (FE) makes e^σ^m constant, impossible since σ_m = ⟨m, ∇ϕ∗⟩ is onto R (∇ϕ∗ is onto Rⁿ).

Now take any m ∈ Λ \ 0 and match coefficients in (FE) against (11B:B.1) using Lemma 11B.2 applied to the union family {ℓ_α} ∪{ℓ_H_±_m}: if H_m (or H₋_m) were **not** in the list, the coefficient of its log on the two sides would be 0 = −1 (resp. 0 = +1), absurd; hence H_±_m are in the list and (11B:B.2) holds, together with ⟨m, κ⟩ = log(t₋_m/t_m). In particular w_α̸ = 0 for every listed α (each listed α is some α(±m⁽^i⁾), and ⟨m⁽^i⁾, w_α₍_m(i)₎⟩ = −1).

**Corollary 11B.4 (symmetry implies collinearity).** Write n_α := ∇ℓ_α. Then w_α = γ_αn_α with γ_α̸ = 0, so

∑ n_αn^T_α

M(y) := D²ϕ∗(y) = γ_α

_α ℓ_α(y), and {n_α} spans Rⁿ.

Proof. Differentiating (11B:B.1), M = ∑_α w_αn^T_α/ℓ_α. Symmetry of M = D²ϕ∗ plus Lemma 11B.2 (for {1/ℓ_α}, matrix coefficients) gives w_αn^T_α = n_αw^T_α for each α, i.e. w_α ∥ n_α; γ_α̸ = 0 since w_α̸ = 0. Spanning: det M = e⟨^(y,)∇^ϕ∗⟩−^ϕ∗ > 0 somewhere, and ran M ⊆ span{n_α}.

(Differentiating (11B:B.1) recovers (ROW) and Proposition 11A.7 — consistency with the established facts.)

**11B-C. Monge–Ampère rigidity: balance, integer exponents, polynomial identity** Let d_α := ℓ_α(0) > 0 (centroid 0 ∈ int K). Integrating (11B:B.1):

|  | ϕ∗(y) = ⟨κ, y⟩ + | ∑ ( ) γ_α ℓ_α log ℓ_α − ℓ_α + C on int K. | (11B:C.1) |
| --- | --- | --- | --- |
|  |  | α |  |
|  |  | Since ⟨n_α, y⟩− ℓ_α = −d_α, the Legendre/KE relation det M = e⟨^(y,)∇^ϕ∗⟩−^ϕ∗ becomes, on int K, |  |
|  | ∏ ∑ (∏ | ) ∑ ∏ _α γ_αℓ_α ℓ 1−γ_αd_α |  |
| P(y) := det M · | ℓ_α = | γ_α det(n_A)² ∏ ℓ_α = e⁻^C e |  |

```
                                              _α , (11B:C.2)
α     |A|=n α∈A          α/∈A              α
```

using Cauchy–Binet; P is a polynomial, P > 0 on int K.

**Lemma 11B.5 (exp-affine vs. polynomial).** Let P̸ ≡ 0 be a polynomial, L affine, e_α ∈ R, with P = e^L ∏_α ℓ^e^α on a nonempty open subset U of {∏ ℓ_α̸ = 0} on which every ℓ_α > 0

α

(distinct hyperplanes; the positivity makes the real powers well defined). Then ∇L = 0, and e_α = k_α := ord_ℓ_α P ∈ Z_≥₀, and P = e^L ∏ ℓ^k^α

_α globally.

Proof. Write P = ∏ ℓ^k^α

_α Q, ℓ_α ∤ Q. Logarithmic differentiation and clearing denominators give the polynomial identity

```
   ∏     ∑     ∏        ∏     ∑     ∏
∇Q ℓ_α + Q k_αn_α ℓ_β = Q ∇L ℓ_α + Q e_αn_α ℓ_β,
   α      α    β̸=α     α      α    β̸=α
```

valid on U, hence on Rⁿ. Since ℓ_α ∤ Q, Q does not vanish identically on H_α (in affine coordinates with ℓ_α = y₁, a polynomial vanishing identically on {y₁ = 0} is divisible by y₁); so generic points of H_α — off the other H_β and off {Q = 0} — exist, and restricting there yields k_α = e_α. Subtracting, ∇Q = Q ∇L with ∇L =: v constant; if v̸ = 0 then deg(Qv) = deg Q > deg ∇Q — impossible; so v = 0, ∇Q = 0, and Q is a nonzero constant.

r

**Theorem 11B.6.** (i) **Balance:** γ_αn_α = w_α = 0; consequently r ≥ n + 1. (ii)

α=1 α

k_α := 1 − γ_αd_α ∈ Z_≥₀, and k_α̸ = 1 (else γ_α = 0); so for each α: either k_α = 0, γ_α = 1/d_α > 0, or k_α ≥ 2, γ_α < 0. (iii) P = c₀ _α ℓ^k^α

_α identically, c₀ > 0.

Proof. Apply Lemma 11B.5 to (11B:C.2) (on a small ball in int K, where all ℓ_α > 0): the affine exponent ∑ γ_αℓ_α − C must have zero gradient — this is (i) — and the exponents 1 − γ_αd_α must be the nonnegative integers k_α, giving (ii),(iii) with c₀ = e⁻^C⁺∑α ^γ^α^d^α > 0 (by (i) the affine function ∑ γ_αℓ_α is the constant ∑ γ_αℓ_α(0) = ∑ γ_αd_α). k_α̸ = 1 since k_α = 1 would give γ_αd_α = 0 with d_α > 0, i.e. γ_α = 0, excluded. r ≥ n + 1: the nonzero w_α span and satisfy the nontrivial relation (i), which n linearly independent vectors cannot.

**11B-D.** K **is a polytope Theorem 11B.7.** ∂K ⊆ ⋃_α H_α and

```
     ^r⋂
K = {y : ℓ_α(y) ≥ 0};
    α=1
```

in particular K is a polytope, every facet hyperplane of K is one of the H_α, and **every facet hyperplane of** K **contains a point of** 2K ∩ Zⁿ.

Proof. ∇ϕ∗: int K → Rⁿ is a homeomorphism (inverse of ∇ϕ), hence proper: y_k → y∗ ∈ ∂K ⇒ |∇ϕ∗(y_k)| →∞. If y∗ ∈ ∂K \ ⋃ H_α, all log ℓ_α(y_k) stay bounded, so by (11B:B.1) ∇ϕ∗(y_k) is bounded — contradiction. Hence ∂K ⊆ ⋃ H_α. Each H_α supports K, so K ⊆ P := ⋂{ℓ_α ≥ 0}. Conversely if z ∈ P \ K, the segment [0, z] (0 ∈ int K) exits K at some y∗ ∈ ∂K strictly before z; then y∗ ∈ H_α₀ for some α₀, and ℓ_α₀ is affine with ℓ_α₀(0) > 0, ℓ_α₀(y∗) = 0, hence ℓ_α₀(z) < 0, i.e. z /∈ P — contradiction. If a facet F of K, with hyperplane H_F, had H_F̸ = H_α for every α, then relint F ⊂ ∂K ⊆ ⋃_α H_α would be covered by the finitely many sets H_F ∩H_α of dimension ≤ n−2

- impossible, since relint F has positive Hⁿ⁻¹-measure while those sets are Hⁿ⁻¹-null. So each facet hyperplane equals some H_α, which contains a lattice point m ∈ 2K ∩ Zⁿ by Theorem 11B.3.

**11B-E. Relation classes:** K **is a product of simplex cells, and every** H_α **is a facet** Let R := {c ∈ R^r: ∑_α c_αw_α = 0}; dim R = r − n, and **1** ∈R by balance. Define α ∼ α′ iff c_α = c_α′ for all c ∈R; let C₁,..., C_k be the classes, W_j := span{w_α: α ∈ C_j}, V_j := ∑_i_̸₌_j _W_i, _U_j _(:=)_V _⊥

j

(annihilator), n_j := dim W_j ≥ 1, r_j := |C_j|.

**Theorem 11B.8.** (a) For every m ∈ Λ\0: α(m) ∼ α(−m) and m ∈ U_j₍_m₎, where C_j₍_m₎ ∋ α(m).

- (b) R_n = ⨁ _j W_j and dually Rⁿ = ⨁_j U_j with dim U_j = n_j and ⟨W_i, U_j⟩ = 0 for i̸ = j. (c) Every class is **balanced**: ∑_α_∈_C_j w_α = 0; the only relations are class-constants, so r_j = n_j + 1, any n_j of {w_α}_α_∈_C_j are linearly independent, and r = n + k. (d) Along y = ∑_j y_j (y_j ∈ U_j), each ℓ_α (α ∈ C_j) depends only on y_j; hence K = ∏^k_j₌₁ K_j with K_j ⊂ U_j cut out by the n_j + 1 conditions {ℓ_α ≥ 0}_α_∈_C_j. (e) Within each class all γ_α have the **same sign**, each K_j is a nondegenerate n_j-simplex, every condition {ℓ_α ≥ 0} defines a facet of K_j, hence of K; i.e. **every** H_α **is a facet hyperplane of** K.

Proof. (a) Pairing the pattern (11B:B.2) with a relation c ∈R: 0 = ∑_α c_α⟨m, w_α⟩ = c_α₍₋_m₎ − c_α₍_m₎; hence α(m) ∼ α(−m), and then (11B:B.2) gives ⟨m, w_β⟩ = 0 for all β /∈ C_j₍_m₎, i.e. m ∈ U_j₍_m₎.

_j U_j = (⋂

- (b) By (a) and Lemma 11A.8, Rⁿ = span Λ ⊆ ∑ _j V_j)⊥, so ⋂_j V_j = 0. If ∑_j x_j = 0

with x_j ∈ W_j and some x_j₀̸ = 0, then x_j₀ = − ∑_j_̸₌_j₀ x_j ∈ V_j₀ while x_j₀ ∈ W_j₀ ⊆ V_l for all l̸ = j₀, so x_j₀ ∈ ⋂ V_l = 0 — contradiction. Hence ⨁ W_j = Rⁿ (the sum is all of Rⁿ since ∑_j W_j ⊇ span{w_α} = Rⁿ by Corollary 11B.4); then dim U_j = n − dim V_j = n_j and ∑ dim U_j = n. Independence of the U_j: note W_i ⊆ V_j for i̸ = j, so ⟨W_i, U_j⟩ = 0 for i̸ = j. If _j u_j = 0 with u_j ∈ U_j, then for any x ∈ W_j₀: 0 = ⟨x, ∑_j u_j⟩ = ⟨x, u_j₀⟩; since also u_j₀ ⊥ W_i for

i̸ = j₀ and ∑_i W_i = Rⁿ, u_j₀ = 0. Hence Rⁿ = ⨁_j U_j, and the pairing W_j × U_j → R is perfect: if x ∈ W_j has ⟨x, U_j⟩ = 0, then x ⊥ ⨁_i U_i = Rⁿ, so x = 0; dimensions match.

- (c) Balance ∑_α w_α = 0 splits as ∑_j s_j = 0, s_j := ∑_C_j w_α ∈ W_j; by (b), s_j = 0. Every relation is class-constant by definition of ∼; a relation supported in C_j is then t**1_C_j**, admissible since s_j = 0. Hence relations = class-constants (dim = k, so r = n + k), and the only relation among {w_α}_C_j is **1_C_j**: r_j = n_j + 1, any n_j of them independent.

α [

- (d) ℓ_α(y) = γ⁻¹ (1 − k_α) + ⟨w_α, y⟩ (from Theorem 11B.6(ii): γ_αℓ_α = γ_α⟨n_α, y⟩ + γ_αd_α = ⟨w_α, y⟩ + 1 − k_α) and ⟨w_α, y⟩ = ⟨w_α, y_j⟩ for α ∈ C_j, since w_α ∈ W_j ⊥ U_i (i̸ = j). Theorem 11B.7 then gives K = ∏ K_j, meaning the internal direct sum K = ⨁_j K_j = {∑_j y_j: y_j ∈ K_j}.
- (e) K bounded ⇒ K_j bounded. The family {ν_α}_α_∈_C_j, ν_α := sgn(γ_α)w_α, positively spans W_j: rewriting each constraint, K_j = {y_j ∈ U_j: ⟨ν_α, y_j⟩≥ c′_α (α ∈ C_j)} with c′_α := − sgn(γ_α)(1 − k_α). If the closed convex cone generated by {ν_α} were a proper subset of W_j, a separation in W_j (using the perfect pairing W_j × U_j from (b)) would give v ∈ U_j \ {0} with ⟨ν_α, v⟩≥ 0 for all α ∈ C_j; then K_j + R_≥₀v ⊆ K_j, contradicting boundedness. A positively spanning finite family carries a strictly positive relation: each −ν_β (β ∈ C_j) is a nonnegative combination −ν_β = ∑^α ^s⁽^β⁾ _α ν_α; summing over β gives ∑_α t_αν_α = 0 with t_α = 1 + ∑ _α

^β ^s⁽^β⁾ ≥ 1 > 0. Now a positive relation ∑ t_α sgn(γ_α)w_α = 0 must, by (c), have t_α sgn(γ_α) = c · 1 on C_j, forcing all signs in C_j equal. So K_j is the intersection of the r_j = n_j + 1 (by (c)) half-spaces {⟨ν_α, y_j⟩≥ c′_α} in U_j, whose normals ν_α are n_j-wise independent (by (c), after sign flips) and carry a strictly positive relation ∑ µ_αν_α = 0, unique up to scale (relations among {w_α}_C_j are R**1_C_j** by (c)). Interior points are strictly feasible: K_j has nonempty interior in U_j (else K = ⨁ K_i would have empty interior); if ⟨ν_α, y◦⟩ = c′_α at an interior point y◦, moving in a direction u ∈ U_j with ⟨ν_α, u⟩ < 0 (which exists by the perfect pairing of (b)) stays in K_j for small steps and violates the constraint — contradiction. Hence, at any interior y◦, 0 = ∑ µ_α⟨ν_α, y◦⟩ > ∑_α µ_αc′_α. Vertex classification: no point of K_j has all n_j + 1 constraints active (that would give ∑ µ_αc′_α = 0); every vertex of the compact polyhedron K_j has at least n_j linearly independent active constraints, hence active set exactly C_j \ {α} for some α, and equals the unique point p_α solving ⟨ν_β, p_α⟩ = c′_β (β̸ = α).

α ∑

Each p_α satisfies ⟨ν_α, p_α⟩ = −µ⁻¹ _β_̸₌_α µ_βc′_β > c′_α (computed from the relation; the inequality is ∑ µc′ < 0), so each p_α is feasible, hence a vertex. Therefore K_j = conv{p_α: α ∈ C_j} has exactly n_j + 1 vertices; full-dimensionality forces them affinely independent: K_j is a nondegenerate n_j-simplex. The face {⟨ν_β, ·⟩ = c′_β} ∩ K_j contains the n_j affinely independent vertices {p_α}_α_̸₌_β, hence is a facet of K_j. Finally a facet F of K_j gives the facet F ⊕⨁_i_̸₌_j K_i of K, lying in H_β.

**11B-F. The facet sign law:** γ_α > 0, k_α = 0**, all heights** = −1 **Lemma 11B.9 (normal asymptotics).** ϕ∗ is bounded on int K (by (11B:C.1)). If x_k = t_k ˆξ + O(1) with t_k →∞, |ˆξ| = 1, then ⟨∇ϕ(x_k), ˆξ⟩→ h_K(ˆξ).

Proof. With y_k = ∇ϕ(x_k), Legendre gives ⟨x_k, y_k⟩ = ϕ(x_k) + ϕ∗(y_k) ≥ h_K(x_k) − osc ϕ∗, using ϕ(x) = sup_(int)_K(⟨x, y⟩− ϕ∗) ≥ h_K(x) − sup ϕ∗ (h_K(x) = sup ¯_K⟨x, ·⟩ = sup_(int)_K⟨x, ·⟩). Writing x_k = t_k ˆξ+e_k, |e_k| ≤ C, R := max_K |y|: on one side ⟨x_k, y_k⟩ = t_k⟨ˆξ, y_k⟩+⟨e_k, y_k⟩≤ t_k⟨ˆξ, y_k⟩+CR;

on the other, h_K(x_k) = h_K(t_k ˆξ + e_k) ≥ h_K(t_k ˆξ) − h_K(−e_k) ≥ t_kh_K(ˆξ) − CR (subadditivity and h_K(w) ≤|w|R). Combining, t_k⟨ˆξ, y_k⟩≥ t_kh_K(ˆξ) − 2CR − osc ϕ∗; divide by t_k →∞. The upper bound ⟨ˆξ, y_k⟩≤ h_K(ˆξ) is trivial.

**Theorem 11B.10.** For every α: γ_α > 0, hence k_α = 0, γ_α = 1/d_α, and

γ_αℓ_α(y) = 1 + ⟨w_α, y⟩, K = {y ∈ Rⁿ: ⟨w_α, y⟩≥−1, α = 1,..., r},

and each K_j = {y_j ∈ U_j: ⟨w_α, y_j⟩≥−1, α ∈ C_j}.

Proof. By Theorem 11B.8(e), H_α₀ carries a facet F of K. Choose y⁰ ∈ relint F not on any other H_β (possible: the sets H_β ∩ H_α₀ are ≤ (n − 2)-dimensional). Let y_t = (1 − t)y⁰, t ∈ (0, 1]; then y_t ∈ int K (segment from the interior point 0 to the boundary point y⁰), and ℓ_α₀(y_t) = (1 − t)ℓ_α₀(y⁰) + t ℓ_α₀(0) = t d_α₀ ↓ 0 (affinity) while ℓ_β(y_t) → ℓ_β(y⁰) > 0 for β̸ = α₀. By (11B:B.1), with the O(1) uniform for t ∈ (0, ¹₂],

x_t := ∇ϕ∗(y_t) = γ_α₀n_α₀ log(td_α₀) + O(1) = t′ˆξ + O(1), t′ →∞, ˆξ = − sgn(γ_α₀)ˆn_α₀

(note log(td_α₀) < 0 for small t). Applying Lemma 11B.9 along a sequence t_k ↓ 0 and using y_t_k → y⁰ gives ⟨y⁰, ˆξ⟩ = h_K(ˆξ). If γ_α₀ < 0, then ˆξ = +ˆn_α₀ and y⁰ would maximize ⟨ˆn_α₀, ·⟩ on K; but ℓ_α₀ ≥ 0 on K with ℓ_α₀(y⁰) = 0 says y⁰ **minimizes** it, and min < max since K has interior — contradiction. So γ_α₀ > 0; then k_α₀ = 1 − γ_α₀d_α₀ < 1 and k_α₀ ∈ Z_≥₀ force k_α₀ = 0, γ_α₀ = 1/d_α₀, and γℓ = 1 + ⟨w, ·⟩. Theorem 11B.7 finishes.

(At this point ϕ∗ = ⟨˜κ, y⟩ + ∑_α ˜ℓ_α log ˜ℓ_α + const with ˜ℓ_α = 1 + ⟨w_α, y⟩: an exact Guillemin potential with balanced data.)

**11B-G. Lattice saturation and integrality of the cage Theorem 11B.11.** (a) ZΛ(p) = Zⁿ. (b) w_α ∈ Zⁿ for all α. (c) With L_j := U_j ∩ Zⁿ: Zⁿ = ⨁^k_j₌₁ L_j.

Proof. (a) L := ZΛ(p) has full rank (Lemma 11A.8; for integer vectors the rank of the generated subgroup equals the dimension of the real span). If L ⊊Zⁿ, then the dual lattice satisfies L∗ ⊋Zⁿ (duality of full-rank lattices), so there is θ^g ∈ 2πL∗ \ 2πZⁿ, i.e. a nontrivial g = [θ^g] ∈ Tⁿ with ⟨m, θ^g⟩∈ 2πZ for all m ∈ Λ. By Theorem 11A.1 (pinning kills every nonzero mode with c_m = 0) and Theorem 11A.3 (finiteness), u_p is, on Rⁿ × Tⁿ, a **finite** Fourier sum u_p = ∑_m_∈_Λ_(∪{)₀_} ˆu_m(x)e^i⟨^(m,θ)⟩ with frequencies in Λ(p) ∪{0} (Fourier inversion for a continuous function whose coefficients vanish off a finite set). Hence u(x, θ+θ^g) = u(x, θ); so u (x⁰, θ⁰+θ^g) = u(p) = 0 with (x⁰, θ⁰ + θ^g)̸ = p on the torus — contradicting **Theorem 11B.1**.

- (b) By (11B:B.2), ⟨m, w_α⟩∈{0, ±1} ⊂ Z for all m ∈ Λ; by (a) and Z-linearity, ⟨v, w_α⟩∈ Z for all v ∈ Zⁿ; taking v = e_i gives w_α ∈ Zⁿ.
- (c) Each m ∈ Λ lies in some U_j₍_m₎ (Theorem 11B.8(a)), hence in L_j₍_m₎. So Zⁿ = ZΛ ⊆ _j L_j = ⨁_j L_j ⊆ Zⁿ.

**11B-H. Exclusion of products:** k = 1 Throughout this subsection set F(m) := (m + 1)^m — m!

the conjectured sharp volume bound in dimension m, proved in Part I.

**Lemma 11B.12 (strict superadditivity of** F). For k ≥ 2 and n₁,..., n_k ≥ 1 with ∑ n_j = n: _j F(n_j) < F(n).

Proof. F(m) = ∏^m _i₌₁ e_i with e_i := (1 + ¹_i )^i, by telescoping. e_i is strictly increasing (AM–GM on i copies of 1 + ¹_i and one 1: (1 + ¹_i )^i)¹/⁽^i⁺¹⁾ < 1 + _i₊₁¹, strict as factors differ). Hence for a, b ≥ 1: log F(a + b) − log F(b) = ∑^a⁺^b _i₌_b₊₁ log e_i > ∑^a_i₌₁ log e_i = log F(a), i.e. F(a + b) > F(a)F(b); induct on k.

**Theorem 11B.13.** k = 1; hence r = n + 1.

Proof. Suppose k ≥ 2. First, rank L_j = n_j and U_j = span_R L_j: by Theorem 11B.11(c), n = rank Zⁿ = ∑_j rank L_j ≤ ∑_j dim U_j = n, so equality holds termwise. Concatenating Z- bases of the L_j gives a Z-basis of Zⁿ = ⨁ L_j; let Ψ ∈ GL_n(Z) be the unimodular linear map sending it to the standard basis arranged in coordinate blocks Rⁿ¹ × · · · × Rⁿ^k; then | det Ψ| = 1, Ψ(Zⁿ) = Zⁿ, Ψ(U_j) = Rⁿ^j-block, Ψ(L_j) = Zⁿ^j-block. By Theorem 11B.8(d), ΨK = ∏_j K′_j, K′_j := ΨK_j ⊂ Rⁿ^j, a convex body (product facts used below: the interior of a product is the product of interiors; the centroid is computed factorwise by Fubini; volume is multiplicative).

Each factor satisfies the Ehrhart hypotheses in dimension n_j: (i) centroid: b(ΨK) = Ψb(K) = 0 and for a product body the centroid is the tuple of factor centroids (Fubini), so b(K′_j) = 0. (ii) interior lattice point: if ξ ∈ int K′_j ∩ Zⁿ^j, then v := (0,..., ξ,..., 0) ∈ Zⁿ and v ∈ int ΨK (the other components 0 are interior since 0 ∈ int K), so v ∈ Ψ(int K ∩ Zⁿ) = {0}, i.e. ξ = 0.

By the **fully proved Ehrhart inequality** (P1)–(P6) in dimension n_j: vol(K′_j) ≤ F(n_j). Hence, using | det Ψ| = 1 and Lemma 11B.12,

```
∏           ∏
               F(n_j) < F(n),
```

F(n) = vol(K) = vol(K′_j) ≤

j j

a contradiction. (No circularity: only the inequality — unconditionally proved in every dimension

- is used, never the equality classification.)

**11B-I. The balanced integer cage and the conclusion Theorem 11B.14 (equality case of Ehrhart’s conjecture).** Let K ⊂ Rⁿ be a convex body with b(K) = 0, int K ∩ Zⁿ = {0} and vol(K) = (n+1)ⁿ/n!. Then K = A(S) for some A ∈ GL_n(Z), where S = {x: x_j ≥−1, ∑_j x_j ≤ 1}. Consequently, for centroid in Zⁿ as in the original statement, K is unimodularly equivalent to S.

Proof. By Theorems 11B.8, 11B.10, 11B.11, 11B.13 there are w₀, w₁,..., w_n ∈ Zⁿ (r = n + 1, relabeled) with:

n

span{w_i} = Rⁿ,

```
   w_i = 0, K = {y : ⟨w_i, y⟩≥−1, i = 0, . . . , n}.
i=0
```

We conclude directly: any n of the w_i are linearly independent (Theorem 11B.8(c)); let B be the integer matrix with rows w₁,..., w_n, det B ∈ Z \ {0}. Under ξ = By, the constraints become ξ_j ≥−1 and ⟨w₀, y⟩ = − ∑_j ξ_j ≥−1, i.e. BK = S. Then

(n + 1)ⁿ = vol(K) = vol(S)

| det B| = (n + 1)ⁿ n! | det B| =⇒| det B| = 1,

n!

so B ∈ GL_n(Z) and K = B⁻¹(S).

Combined with (P1)–(P6), this completes **Ehrhart’s conjecture**: vol(K) ≤ (n + 1)ⁿ/n!, with equality iff K is unimodularly equivalent to S.

**11B-J. Examples J.1** (n = 1**, fully explicit).** K = [−1, 1], ϕ(x) = 2 log cosh(x/2) + log 2 solves ϕ′′ = e⁻^ϕ, e⁻^ϕ = 2 = V, y = tanh(x/2). Modes: u_p = 1 − sech(x/2) cos θ at p = (0, 0); Λ = {±1}; Λ₁ = t(1 − y), Λ₋₁ = t′(1 + y), (FE): e^x = ¹⁺^y

₁₋_y; rep (11B:B.1): ∇ϕ∗ = log(1 + y) − log(1 − y), so w_± = ±1, κ = 0; balance; d_± = 1, γ_± = 1, k_± = 0; polynomial identity (11B:C.2): M = ¹

₁₊_y + ¹ ₁₋_y₂, so P = det M · (1 − y²) = 2 = c₀, a positive constant.

₁₋_y = ²

Theorem 11B.1: unique zero at x = θ = 0; Hessian u_(xx) = ¹₄ = ¹₂ϕ′′(0), u_(θθ) = 1 = 2ϕ′′(0), u_(xθ) = 0;

1

law check at leading order: det H = ¹₄ = e⁻²^ϕ⁽⁰⁾, contribution _(1!). Saturation: ZΛ = Z; cage {y ≥−1} ∩{−y ≥−1} = K; finale: B = (1), K = S.

**J.2 (model, general** n). K = S: ℓ_i = ¹⁺⟨^v^i^(,y)⟩, v_j = e_j, v₀ = −**1**. Direct computation

| ( | \|⟨Z,P⟩\|² ) | n+1 |
| --- | --- | --- |
| (u_p = (n + 1) 1 − | _∥_P_∥²_∥_Z_∥² | for p ↔ P (hermitian pairing)) gives Λ(p) = {±e_i} ∪{e_i − e_j} |
|  |  | ( −1−∑ y_k ) |

— exactly the **Demazure roots**; e.g. ˆu_e_j = e^x^j/² · _n₊₁, so H_e_j = {⟨v₀, y⟩ = −1},

and Λ_e_j = ℓ₀; each root m pairs −1 with v_α₍_m₎, +1 with v_α₍₋_m₎, 0 otherwise — the pattern (11B:B.2). (FE): e^x^j = ℓ_j/ℓ₀, so (11B:B.1) holds with w_i = v_i (i.e. γ_i = n + 1, d_i = ¹ _n₊₁, k_i = 0), ∑ w_i = 0; ϕ∗ = ∑_i ˜ℓ_i log ˜ℓ_i+const (exact Guillemin); the polynomial identity reads c_n _i det(v_ˆ_i)² ˜ℓ_i = c_n _i ˜ℓ_i = const (unimodular corner determinants). ZΛ = Zⁿ (e_i ∈ Λ); k = 1, r = n + 1; a_m ∥ facet normals — so the argument specializes exactly to the model, and Theorem 11B.1’s Hessian identity matches u = (n + 1) |^w|²

₁₊_|_w_|₂, Hess = id in normal coordinates.

**J.3 (the square).** For [−1, 1]² (P¹ × P¹), the exact Guillemin potential satisfies the conclusions of §§11B-B–11B-G with k = 2 classes {±e₁}, {±e₂}, integer cage, d = 1 — and is eliminated **exactly** at §11B-H: F(1)² = 4 < 4.5 = F(2), matching vol = 4 < ⁹₂. So the volume hypothesis, and only it, separates products.

### 11B-K. Remarks

1. One fixed p suffices for the entire argument (the all-p freedom, Propositions 11A.6/11A.7, and the variance identity are not needed). Inputs: Theorems 11A.1, 11A.3 (finiteness — convenient, not essential), 11A.5 ((FE), supporting hyperplanes; H_m̸ = H₋_m re-derived in Theorem 11B.3), Lemma 11A.8, the exact law for all λ, u ∈ C^ω, u ≥ 0, u(p) = 0, ∆u = n − u, the KE equation and Legendre duality, and the **proved** Ehrhart inequality in dimensions < n (§11B-H). Hypotheses enter: (i) b(K) = 0 via (P1)/(E1)–(E2) upstream and via factor centroids in §11B-H; (ii) int K ∩ Zⁿ = {0} via the upstream machinery and factor lattice points in §11B-H; (iii) volume in §§11B-H–11B-I.
2. There is no circularity: §11B-H uses only the unconditional inequality (P1)–(P6) in strictly smaller dimensions; the equality classification is never invoked before being proved. No induction on dimension is needed in the main line.
3. The degenerate case span Λ ⊊Rⁿ is handled by Lemma 11A.8 (and independently by Theorem 11B.1).
4. Some technical points warrant remark: the tube/Morse asymptotics in §11B-A (real-analyticity gives clean third-order control, and only lower bounds on sublevel mass are used, so possible “mass at infinity” is harmless); Fischer’s inequality and the block AM–GM with the KE calibration det D²ϕ = e⁻^ϕ; the genericity choices on hyperplanes (finitely many distinct affine hyperplanes); and properness of ∇ϕ∗ (from the established diffeomorphism property).
5. **Byproducts.** det Hess u_p(p) = e⁻²^ϕ⁽^x⁰⁾ with the split Hessian u_(xx) = ¹₂D²ϕ, u_(θθ) = 2D²ϕ, u_(xθ) = 0 — the infinitesimal form of the model automorphism ray (∂V_p(p) = id, V_p the Euler field at p); polytopality and rationality of K are derived, not assumed; and every facet hyperplane of the extremal K carries a lattice point of 2K, quantizing heights exactly as in the Demazure picture.

## 12 Proof of the Main Theorem

**Inequality.** Part I (Sections 1–7): n! vol(K) ≤ (n + 1)ⁿ for every K satisfying (i), (ii).

**Equality is attained by the simplices** A(S) + b. Unimodular maps preserve the hypotheses and the volume, and Lemma 8.1 shows S itself satisfies (i), (ii) with vol(S) = (n + 1)ⁿ/n!.

**Equality forces** K = A(S). Let K satisfy (i), (ii) with vol(K) = (n + 1)ⁿ/n!, i.e. τ = n + 1. By Proposition 8.2, the saturation identities (E1), (E2) hold for every base point p ∈ T. Fix one p. Theorem 9.6 gives the energy bound E₀(λ∗ ⁿ

- p) ≤ _n₊₂; Theorems 10.5, 10.7 and 10.14 upgrade it to the eigenfunction package: a real-analytic u_p with u_p = λ∗_p a.e., ∆u_p = n − u_p, 0 ≤ u_p ≤ n + 1, u_p(p) = 0, the exact level-set law m({u_p < λ}) = λⁿ/n!, and a holomorphic gradient field V_p. Section 11A extracts the Laurent-mode structure of u_p: a finite active set Λ(p) ⊆ 2K ∩ Zⁿ carrying the functional equations (FE)/(ROW) with supporting hyperplanes of K at lattice points, and spanning Rⁿ (Lemma 11A.8). Section 11B then closes the argument: the unique base-zero theorem (11B.1), the log-affine representation of ∇ϕ∗ and its Monge–Ampère rigidity (11B.3–11B.7: balance, integer exponents, K a polytope cut out by its supporting hyperplanes), the product decomposition and the facet sign law (11B.8, 11B.10: all facets at height −1), lattice saturation and integrality of the normals (11B.11), the exclusion of products by strict superadditivity of (n + 1)ⁿ/n! together with the already-proved inequality in lower dimensions (11B.12–11B.13), and the final volume pinch (11B.14) give

K = A(S) for some A ∈ GL_n(Z).

**Undoing the normalization.** For the original body (before the translation x �→ x − b(K)) the conclusion reads: K is unimodularly equivalent to S, i.e. K = A(S) + t with A ∈ GL_n(Z), t = b(K) ∈ Zⁿ. ■
