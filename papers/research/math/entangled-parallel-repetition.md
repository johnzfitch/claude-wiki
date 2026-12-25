---
title: "Exponential parallel repetition for the entangled value of two-player one-round games"
source_url: https://www-cdn.anthropic.com/files/4zrzovbb/website/bf2a107323136383e9efc8e6ac6659068e8bc561.pdf
description: "PDF, 21 pages"
---

# Exponential parallel repetition for the entangled value of two-player one-round games

**Abstract**

We prove that the entangled value of the n-fold parallel repetition of a two-player one-round game G with val∗(G) < 1 decays exponentially in n: there are constants c(G) > 0, C(G) < ∞ with val∗(G⊗ⁿ) ≤ C(G)e⁻^c⁽^G⁾ⁿ. The proof reduces the general case to the anchored case, for which exponential decay is known by the theorem of Bavarian, Vidick and Yuen. The reduction interrogates an arbitrary N-coordinate strategy through M ≪ N randomly routed anchored coordinates, carrying a tunable “flag” rate which controls the probability that a routed coordinate is severed (i.e. receives a product-distributed input pair instead of a µ-distributed one); the resulting acceptance probability is an explicit real polynomial of degree ≤ M in the no-severance parameter λ. This polynomial is bounded by the anchored repetition bound on the realizable segment λ ∈ [0, 1 − q], and — by a Parseval ledger in the Hirschfeld–Gebelein–R´enyi singular basis of the question distribution combined with a hypergeometric moment-generating-function estimate — is bounded by b^M on a disk of radius ≈ ln(1/ρ) N/M. A two-constants argument from classical potential theory, proved below in full with explicit constants, then transfers the segment bound to the unrealizable point λ = 1, which dominates the win-all probability of the original strategy.

## 0 Introduction

### 0.1 The problem

Let G = (µ, V) be a two-player one-round game: a referee draws a question pair (x, y) from a distribution µ on a finite set X × Y, sends x to Alice and y to Bob, receives answers a ∈A, b ∈B without further communication, and accepts iff V (x, y, a, b) = 1. The entangled value val∗(G) is the supremum of the acceptance probability over all finite-dimensional quantum strategies: a shared entangled state and local measurements. The n-fold parallel repetition G⊗ⁿ plays n independent copies of G simultaneously, in one round, and accepts iff all n copies are won.

The parallel repetition problem asks whether val∗(G) < 1 forces val∗(G⊗ⁿ) → 0, and at what rate. Classically, the corresponding statement for the classical value val(G) is Raz’s celebrated parallel repetition theorem [15], later simplified and sharpened [10, 14, 5]; the naive guess val(G⊗ⁿ) = val(G)ⁿ is false [7], so some such theorem is genuinely needed. In the entangled setting, where the players may share entanglement [3], parallel repetition has been established with exponential decay for several restricted classes of games: XOR games [4], unique games [12], free games (product question distributions) [11, 2], projection games [6], and — the result on which we build — anchored games [1]. For arbitrary games with val∗(G) < 1, a general bound tending to zero was obtained by Yuen [17], but with a polynomial rather than exponential rate.

We prove exponential decay in full generality.

**Main Theorem.** For every two-player one-round game G with val∗(G) < 1 there exist constants c(G) > 0 and C(G) < ∞ such that

val_∗(G_⊗_n)

≤ C(G) e⁻^c⁽^G⁾ⁿ for all n ≥ 1.

All constants are explicit in terms of the parameters of G and the constants appearing in the anchored parallel repetition theorem of Bavarian, Vidick and Yuen [1], which is the only cited external result; every other step is proved from scratch below.

### 0.2 Method and novelty

The existing exponential bounds for structured classes of games are proved by information-theoretic arguments that condition on winning a large subset of coordinates and then analyse the post-measurement state; extending such arguments to arbitrary question distributions has been the main obstruction. The present proof takes an orthogonal route: it uses the anchored repetition theorem [1] as a black box and converts it into a statement about general games by a probabilistic simulation together with complex analysis. No conditioning on winning, no selection of near-optimal witnesses, and no control of post-measurement states occurs anywhere; each value val∗(G⊗^N) is bounded directly, uniformly over all strategies.

The two analytic ingredients are (i) a Parseval-type ledger for the singular-basis (Hirschfeld–Gebelein–R´enyi [9, 8, 16]) Fourier coefficients of the measurement operators of an arbitrary N- coordinate strategy, which caps the total mass the strategy can place at spectral level w by a ρ ^w-weighted budget, and (ii) the classical two-constants (Nevanlinna) principle of potential theory, see e.g. [13], here proved in full with explicit constants. The bridge between them is the observation that the acceptance probability of the simulation is an exact polynomial in the severance parameter, with an explicit hypergeometric dependence on the ratio M/N.

### 0.3 Overview of the proof

Throughout, G = (µ, V) is a game with question sets X, Y, answer sets A, B, question distribution µ on X × Y and predicate V. We write v_n := val∗(G⊗ⁿ) and ε₀ := 1 − val∗(G) > 0.

The proof has the following skeleton.

1. **Reduction to connected games (§2).** Decompose the bipartite support graph of µ into connected components. The entangled value is the µ-weighted average of the component values, so some component game G_κ∗ has val∗(G_κ∗) < 1; a Chernoff argument reduces the Main Theorem to the case where the support graph of µ is connected (and all marginal probabilities are positive).
2. **A singular basis for** µ **(§3).** For connected µ the maximal-correlation coefficient satisfies ρ_(max)(µ) < 1. We fix singular (Hirschfeld–Gebelein–R´enyi) bases of L²(µ_A) and L²(µ_B) which diagonalize the correlation operator of µ, with singular values 1 = ϱ₀ > ϱ₁ = ρ_(max) ≥ ϱ₂ ≥
    - · · ≥ 0.
3. **Anchoring (§4).** Let G_⊥ be the game obtained from G by anchoring with parameter β = ³₄: each player’s question is independently replaced by a dummy symbol ⊥ with probability β, and any round in which a ⊥ occurs is accepted automatically. Then val∗(G_⊥) = 1 − ¹₁₆ε₀ < 1, and the theorem of Bavarian–Vidick–Yuen [1] gives constants δ_B > 0, M₁ ≥ 1 with val∗(G⊗_⊥^M) ≤

e⁻^δ^B^M for all M ≥ M₁.

4. **The flagged routed family (§5).** Fix any strategy S for G⊗^N and M ≤ N. We construct a one-parameter family {R_φ[S]}_φ_∈_([0),_(1]) of honest strategies for G⊗_⊥^M: the M anchored coordinates are routed to M random distinct slots of an N-slot board, the remaining slots are filled with correlated shared junk distributed exactly like real questions, and the players then run S on the assembled N-coordinate question strings. Coordinates where exactly one player received ⊥ are unavoidably severed: at the corresponding slot S sees an input pair with the product law µ_A ⊗ µ_B instead of µ. Coordinates where both players received ⊥ can be filled with the shared junk pair — an honest µ-distributed input — but, and this is the key design element, Bob additionally re-randomizes his junk there with probability φ (i.i.d. “flags”), which severs those slots as well. The exact conditional law of the construction is computed in Lemma 5.2: conditionally on the live set, each non-live routed slot is severed independently with probability

```
1 − λ, where
                            λ := (1 − q)(1 − φ), q = ²₅,
```

and q is the conditional probability that a non-live anchored coordinate is one-sided (forced severance).

5. **The occupancy profile (§6–§7).** Expanding the win-kernel of S in the singular basis and integrating out the severance randomness yields an exact identity

val R_φ[S] = G (1 − q)(1 − φ), where G is a real polynomial of degree ≤ M depending only on S (not on φ) — the occupancy profile of S. Three further properties are proved: 0 ≤G ≤ 1 on [0, 1]; the floor G(1) ≥ val(S); and — from the Parseval mass ledger for the singular-basis coefficients of S’s measurement operators, combined with a hypergeometric moment-generating-function bound — the disk bound |G(z)| ≤ b^M for all |z| ≤ R, where b := 1 + ¹₁₆(√m − 1), m := min(|A|, |B|), and

```
R := 1 + ln(1/ρ) N − M + 1
                    M
```

is large when M ≪ N. (Here ρ := max(ρ_(max)(µ), ¹₂) < 1.)

6. **Two-constants argument (§8–§9).** By steps 3–5, 0 ≤G ≤ e⁻^δ^B^M on the whole segment [0, 1 − q] (those are values of honest anchored strategies, capped by the Bavarian–Vidick–Yuen bound). The point λ = 1 is not realizable by the family — the forced severance rate q > 0 is a wall — but the two-constants theorem of classical potential theory (proved from scratch in §8, with explicit constants) lets the segment bound tunnel through the wall: a polynomial that is ≤ ε in modulus on [0, 1 − q] and ≤ Ξ in modulus on the disk of radius R satisfies

```
ln G(1) ≤ ln ε + 4√q ε .
                ln R ln Ξ
```

Choosing M = Θ(θ₀N) with an explicit θ₀(G) > 0 makes ln R large enough that the correction term is ≤ ¹₄δ_BM, whence val(S) ≤G(1) ≤ e⁻³ v_N ≤ e⁻^c⁽^G⁾^N for all large N (§9), and the Main Theorem follows.

₄ δ_BM = e−Ω_G(N).

Since S was arbitrary,

The mechanism, in one sentence: an N-coordinate strategy interrogated through M ≪ N randomly routed anchored coordinates can respond to the severance of a slot only through singular-basis mass that touches that slot, and Parseval plus the hypergeometric rarity of hitting a small random window tax that response so heavily that the strategy’s acceptance profile is analytic and bounded on a disk of radius ≈ ln(1/ρ) N/M; analyticity at that scale forces the profile’s value at the unrealizable no-severance point λ = 1 — which dominates the win-all probability — down to the anchored-repetition cap that holds on the realizable segment.

**Where the hypotheses enter.** val∗(G) < 1 enters only through δ_B > 0 (step 3) — this is the sole step that is sensitive to the difference between finite-dimensional entangled strategies and more general commuting-operator models, as any correct proof must be. Connectivity enters only through ρ < 1. Finiteness of the answer alphabets enters only through the ledger constant m¹/². No step conditions on winning, selects near-optimal witnesses, tracks post-measurement states, or assumes anything about the structure or dimension of S.

**Organization.** §1 preliminaries; §2 components; §3 singular basis; §4 anchoring; §5 the flagged routed family; §6 spectral representation and ledger; §7 the occupancy profile; §8 the two-constants lemma; §9 assembly; §10 concluding remarks.

## 1 Preliminaries

### 1.1 Games, strategies, values

A (two-player one-round) game G = (µ, V) consists of finite nonempty question sets X, Y, finite nonempty answer sets A, B, a probability distribution µ on X × Y and a predicate V: X × Y × A × B →{0, 1}.

A (finite-dimensional quantum) strategy S for G consists of finite-dimensional Hilbert spaces H_A, H_B, a unit vector ψ ∈H_A ⊗H_B, and projective measurements {A^x_a}_a_(∈A) on H_A (for each x ∈X) and {B^y_b }_b_(∈B) on H_B (for each y). Its value is

val(S) := µ(x, y) V (x, y, a, b) ⟨ψ|A^x_a ⊗ B^y_b |ψ⟩,

x,y a,b

and val∗(G) := sup_S val(S). The n-fold repetition G⊗ⁿ has questions ¯x ∈X ⁿ, ¯y ∈Yⁿ drawn from µ⊗ⁿ, answers ¯a ∈Aⁿ, ¯b ∈Bⁿ, and predicate ∏ⁿ_j₌₁ V (x_j, y_j, a_j, b_j). We write v_n := val∗(G⊗ⁿ).

Two standing conventions, both without loss of generality:

- **(Full marginals.)** We may delete from X all letters x with µ_A(x) = 0 and likewise for Y (here µ_A, µ_B denote the marginals of µ). Questions outside the reduced sets occur with probability 0 in G and in every G⊗ⁿ, so no value v_n changes: given a strategy for the reduced game one extends it by arbitrary measurements on the deleted letters without changing the value, and conversely one restricts. From §2 onward we assume µ_A, µ_B have full support.
- **(Operator generality.)** All lemmas below are stated and proved for families of operators satisfying only 0 ⪯ A^x_a, ∑_a A^x_a = I (POVMs); projective strategies are the special case relevant to val∗ as defined. No Naimark dilation is ever needed.

### 1.2 Shared randomness

**Lemma 1.1** (shared randomness is free). Let H be a game, Ω a finite set, p a probability distribution on Ω, and for each r ∈ Ω let S_r be a strategy for H. Then there is a single strategy ¯S for H with

val( ¯S) = p(r) val(S_r).

r∈Ω

Consequently any “strategy with shared randomness” — a pair of local procedures which first read a common random seed r ∼ p and then play S_r — has acceptance probability ≤ val∗(H), and this remains true when the seed also selects which classical pre- and post-processing each player applies.

Proof. Write S_r = (H_(A,r), H_(B,r), ψ_r, A^(x,r) _b ). Put H_A := ⨁_r H_(A,r), H_B := ⨁_r H_(B,r),

```
                        _a , B^(y,r)
    ∑ √        ⨁ (          )                  ⨁             ⨁
ψ :=    p(r) ψ_r ∈ H_(A,r) ⊗H_(B,r) ⊆H_A ⊗H_B, A^x_a := A^(x,r) _a , B^y_b := B^(y,r) _b .
     r          r                               r             r
```

These are projective (resp. POVM) measurements if the blocks are, and ψ is a unit vector since the blocks H_(A,r) ⊗H_(B,r) are pairwise orthogonal in H_A ⊗H_B. For r̸ = r′ the operator A^x_a ⊗ B^y_b maps the block of r′ into itself, which is orthogonal to the block of r; hence all cross terms vanish:

```
                 ∑
⟨ψ|A^x_a ⊗ B^y_b |ψ⟩ = p(r) ⟨ψ_r|A^(x,r) ⊗ B^(y,r) a _b |ψ_r⟩.
                  r
```

Summing against µ(x, y)V (x, y, a, b) gives val( ¯S) = ∑_r p(r)val(S_r). A strategy with shared randomness is exactly such a p-mixture (classical pre/post-processing of questions and answers can be absorbed into the measurement operators of each S_r), so its acceptance probability equals val( ¯S) ≤ val∗(H).

### 1.3 Advice

**Lemma 1.2** (question-independent advice is useless). Let H be a game and let (r_A, r_B) be a pair of random variables with an arbitrary joint distribution ν on a finite set, independent of the questions. Suppose the players play as follows: Alice receives r_A, Bob receives r_B, and conditionally on (r_A, r_B) = (u, v) they play a strategy S_(u,v) (state and measurements may depend arbitrarily on the advice). Then the acceptance probability is ≤ val∗(H).

Proof. The acceptance probability equals ∑_(u,v) ν(u, v) val(S_(u,v)) ≤ max_(u,v) val(S_(u,v)) ≤ val∗(H), because conditionally on the advice the questions still have law µ_H (independence) and S_(u,v) is a bona fide strategy.

The point of Lemma 1.2 is that the advice may be correlated between the players; only independence from the questions is required. The lemma’s conclusion is simply a bound on the average _(u,v) ν(u, v) val(S_(u,v)), which is what the application uses; in the one place it is used — Proposi-

tion 2.2 — each player’s processing in fact depends only on their own advice component, with a fixed shared state, so the protocol there is locally realizable and its acceptance probability is exactly such an average.

### 1.4 Answer marginalization

**Lemma 1.3.** Let S = (ψ, {A¯^x_¯_a}, {B¯^y_¯_b }) be a strategy for G⊗^N (POVMs allowed), let T ⊆ [N], and fix questions (¯x, ¯y). For ¯a_T ∈A^T define the coarse-grained operators

```
                       ∑                                               ∑
A_¯_a_T (¯x) :=                   A¯^x_¯_a, B¯_b_T (¯y) :=                       B¯^y_¯_b .
                   ¯a : ¯a|_T =¯a_T                                ¯b :¯b|_T =¯b_T
```

Then {A_¯_a_T (¯x)}_¯_a_T_(∈A)T is a POVM (0 ⪯ A_¯_a_T, ∑_¯_a_T A_¯_a_T = I), likewise for Bob, and for every set E ⊆A^T × B^T of “good” T-answer pairs,

```
       ∑                                        ∑
                  ⟨ψ|A¯^x_¯_a ⊗ B¯^y_¯_b |ψ⟩ =          ⟨ψ|A_¯_a_T (¯x) ⊗ B¯_b_T (¯y)|ψ⟩.
¯a,¯b : (¯a|_T ,¯b|_T )∈E                   (¯a_T ,¯b_T )∈E
```

Proof. Positivity and completeness of the coarse-grainings are immediate. The identity is obtained by grouping the (finite, absolutely convergent) sum on the left according to (¯a|_T ,¯b|_T) and using bilinearity of (A, B) �→⟨ψ|A ⊗ B|ψ⟩.

In particular, the probability that the answers of S satisfy the predicate at all coordinates of T (“win T”) depends on the answer distribution only through the coarse-grained POVMs above.

## 2 Reduction to connected games

Let Γ(µ) be the bipartite graph on vertex set X ⊔Y with an edge {x, y} whenever µ(x, y) > 0 (full marginals assumed; every vertex has positive degree). Let its connected components be indexed by κ ∈ K, inducing partitions X = ⨆_κ X_κ, Y = ⨆_κ Y_κ. Every (x, y) ∈ suppµ has both endpoints in the same component; write κ(x), κ(y) for the component of a letter and p_κ := µ(X_κ × Y_κ) > 0. Let G_κ := (µ_κ, V) be the component game with µ_κ := µ( · | X_κ × Y_κ), question sets X_κ, Y_κ, and the restricted predicate.

**Lemma 2.1.** val∗(G) = p_κ val∗(G_κ). Consequently, if val∗(G) < 1 there is a component κ∗

κ

with p_κ∗ > 0 and val∗(G_κ∗) < 1.

Proof. “≤”: for any strategy S for G, conditioning the value on the component (an event of the questions) gives val(S) = ∑_κ p_κ val_κ(S), where val_κ(S) is the value of the induced strategy for G_κ (same state; measurements restricted to questions in the component) — a bona fide strategy for G_κ — so val(S) ≤ ∑_κ p_κval∗(G_κ).

“≥”: given ε > 0 pick for each κ a strategy S_κ = (ψ_κ, A^(x,κ), B^(y,κ)) with val(S_κ) ≥ val∗(G_κ) − ε.

| Form the product state ψ := ⨂_κ ψ_κ on | (⨂ ) κ HA,κ | ⊗ | (⨂ ) _κ _H_(B,κ) | and define, for x ∈X_κ, the |
| --- | --- | --- | --- | --- |
| measurement A^x_a := A^(x,κ)⊗I_(other) _(factors), likewise for Bob. Each letter determines its own component, a |  |  |  |  |

so this is well defined, and for (x, y) in component κ,

```
⟨ψ|A^x_a ⊗ B^y_b |ψ⟩ = ⟨ψ_κ|A^(x,κ) ⊗ B^(y,κ)|ψ_κ⟩. a
                               b
```

Hence the value is ∑_κ p_κval(S_κ) ≥ ∑_κ p_κval∗(G_κ) − ε. Let ε ↓ 0.

If every component with p_κ > 0 had value 1, the display would force val∗(G) = 1.

**Proposition 2.2** (component reduction). Let κ∗ be as in Lemma 2.1, p∗ := p_κ∗, and suppose the connected game G_κ∗ satisfies v_k(G_κ∗) ≤ C∗e⁻^c∗^k for all k ≥ 1 with constants C∗ ≥ 1, c∗ > 0. Then for all n ≥ 1 v_n(G) ≤ C∗e⁻^c∗^p∗^(n/)² + e⁻^p∗^(n/)⁸.

Proof. Fix a strategy S for G⊗ⁿ. Let ¯κ = (κ₁,..., κ_n) be the (random) component labels of the n question pairs; the κ_j are i.i.d. with Pr[κ_j = κ∗] = p∗. Conditionally on ¯κ, the n question pairs are independent, pair j having law µ_κ_j. Let T = T(¯κ) := {j: κ_j = κ∗} and t := |T| ∼ Bin(n, p∗).

Condition on ¯κ. The questions split into (¯x_T, ¯y_T) — i.i.d. µ_κ∗ pairs — and (¯x_T_c, ¯y_T_c), which are independent of the former. Treat (¯x_T_c, ¯y_T_c) as advice in the sense of Lemma 1.2 (correlated between the players, independent of the T-questions): the players of G⊗^t

_κ∗ receive questions (¯x_T, ¯y_T ), use the advice to fill in the other coordinates, run S, and output the T-coordinates of their answers. Winning all n coordinates of G⊗ⁿ implies winning all coordinates of T, so

Pr[ S wins all | ¯κ] ≤ Pr[ win T | ¯κ] ≤ v_t G_κ∗ by Lemma 1.2 (note that each player can compute T from their own questions, since κ_j is determined by either letter of pair j; in any case T is fixed by the conditioning). Averaging over ¯κ and using v_t ≤ 1:

2 ]

val(S) ≤ E v_t(G_κ∗) ≤ Pr t < ^p∗ⁿ + C∗e⁻^c∗^p∗^(n/)².

The standard multiplicative Chernoff bound gives Pr[Bin(n, p) ≤ np/2] ≤ e⁻^(np/)⁸. Take the supremum over S.

Thus it suffices to prove the Main Theorem for **connected** G (with full marginals): the general case follows by applying Proposition 2.2 to κ∗, since C∗e⁻^c∗^p∗^(n/)² + e⁻^p∗^(n/)⁸ ≤ (C∗ +

1)e− min(c∗p∗/2, p∗/8) n.

**From now until the end of §9,** G **is connected with full marginals and** val∗(G) < 1.

## 3 The singular basis of µ

**Lemma 3.1** (Hirschfeld–Gebelein–R´enyi basis). There exist orthonormal bases {ϕ_i}₀_≤_(i<)_(|X|) of L²(X, µ_A) and {ψ_i}₀_≤_(i<)_(|Y|) of L²(Y, µ_B), consisting of real-valued functions, such that ϕ₀ ≡ 1, ψ₀ ≡ 1, and

_E₍_(x,y)₎_∼_µ ϕ_i(x) ψ_j(y) = ϱ_i δ_(ij) for all i < |X|, j < |Y|, where 1 = ϱ₀ ≥ ϱ₁ ≥ ϱ₂ ≥· · · ≥ 0 (indices beyond min(|X|, |Y|) − 1 get ϱ_i := 0). Moreover ϱ₁ < 1, and in fact ϱ₁ = ρ_(max)(µ), the maximal correlation of µ.

Proof. Consider the |X| × |Y| real matrix Q_(xy) := µ(x, y)/ µ_A(x)µ_B(y) (well defined by full marginals). For f ∈ L²(µ_A), g ∈ L²(µ_B) let F ∈ R^X, G ∈ R^Y be F(x) = µ_A(x)f(x), G(y) = µ_B(y)g(y); the maps f �→ F, g �→G are isometric isomorphisms onto ℓ²(X), ℓ²(Y), and

E_µ[f(x)g(y)] = F ^TQ G.

(3.1)

By Cauchy–Schwarz under µ, |E_µ[fg]| ≤∥f∥_L2₍_µ_A₎∥g∥_L2₍_µ_B₎, so ∥Q∥_(op) ≤ 1. Take a real singular value decomposition Q = ∑_(i\<d) ϱ_iu_iv^T_i with d := min(|X|, |Y|), orthonormal u_i ∈ R^X, v_i ∈ R^Y, ϱ₀ ≥ ϱ₁ ≥· · · ≥ ϱ_d₋₁ ≥ 0; complete {u_i} and {v_i} to orthonormal bases of R^X, R^Y (the completions lie in the cokernel/kernel of Q, so u^T_i Qv_j = ϱ_iδ_(ij) holds for all i, j with the zero-padding convention). Define ϕ_i(x) := u_i(x)/ µ_A(x), ψ_j(y) := v_j(y)/ µ_B(y); by the isometry these are real orthonormal bases and (3.1) gives E_µ[ϕ_iψ_j] = ϱ_iδ_(ij).

The vector u(x) := µ_A(x) satisfies (Qv)(x) = µ_A(x) for v(y) := µ_B(y), i.e. Qv = u, and ∥u∥ = ∥v∥ = 1, ∥Q∥≤ 1; hence (u, v) is a singular pair with singular value 1 = ϱ₀, and we may take u₀ = u, v₀ = v, i.e. ϕ₀ = ψ₀ ≡ 1. (Even if the singular value 1 is degenerate this choice is available: from Qv = u, ∥u∥ = ∥v∥ = 1, ∥Q∥≤ 1 one gets Q^TQv = v — because ∥Qv∥ = ∥v∥ and Q^TQ ⪯ I force (I − Q^TQ)¹/²v = 0 — so v lies in the right singular-value-1 space V₁, on which Q restricts to an isometry onto the left space U₁; choose an orthonormal basis of V₁ whose first vector is v and take its image under Q, whose first vector is u, as the corresponding left basis. This yields an SVD with u₀ = u, v₀ = v.) By the variational principle for singular values,

```
         {                                                             }
ϱ₁ = max E_µ[f(x)g(y)] : ∥f∥ = ∥g∥ = 1, ⟨f, 1⟩_L2₍_µ_A₎ = E_µ_Af = 0, E_µ_Bg = 0 = ρ_(max)(µ).
```

Finally, ϱ₁ < 1 for connected µ: suppose f, g are unit-norm, mean-zero with E_µ[fg] = 1. Cauchy–Schwarz E_µ[fg] ≤ E_µf²√E_µg² = 1 holds with equality, so g(y) = τf(x) for µ-a.e. (x, y) and some constant τ; unit norms force τ ² = 1 and E_µ[fg] = 1 > 0 forces τ = 1. Thus f(x) = g(y) whenever µ(x, y) > 0: the function equal to f on X and g on Y is constant along every edge of Γ(µ), hence constant on the connected graph Γ(µ); mean-zero then forces f ≡ 0, contradicting ∥f∥ = 1. (Conversely disconnected supports admit ϱ₁ = 1, which is why §2 was needed.)

**Convention.** Henceforth fix such bases and set

```
          ( )
ρ := max ϱ₁, ¹ ∈ [¹₂, 1).
              2
```

All we use about ρ is: ϱ_i ≤ ρ for all i ≥ 1 (hence ϱ-products are dominated by ρ-powers) and 0 < ln(1/ρ) ≤ ln 2. The floor ¹₂ only tidies constants (it covers, e.g., product µ, where ϱ₁ = 0).

**Tensorization.** For a finite index set U and a multi-index **k** = (k_j)_j_∈_U with 0 ≤ k_j < |X|, write Φ_k(¯x_U) := ∏_j_∈_U ϕ_k_j(x_j); similarly Ψ_k(¯y_U) := ∏_j ψ_k_j(y_j) for 0 ≤ k_j < |Y|. These are orthonormal bases of L²(X ^U, µ⊗^U

_A) and L²(Y^U, µ⊗^U

_B ). Define supp**k** := {j: k_j̸ = 0}, w(**k**) := |supp**k**|, and ϱ⁽^k⁾ := ∏_j_∈_(supp)_k ϱ_k_j ∈ [0, ρ w⁽^k⁾].

Two facts we will use repeatedly (both immediate from orthonormality of {ϕ_i} in L²(µ_A), i.e. from orthogonality of the matrix [ µ_A(x)ϕ_i(x)]_(x,i), whose columns — hence also rows — are orthonormal):

_i ϕ_i(x)ϕ_i(x′) = δ_(xx)′/µ_A(x) (completeness), E_µ_A[ϕ_iϕ_i′] = δ_(ii)′ (orthonormality), (3.2) and their tensorizations over U; likewise for {ψ_j}, µ_B.

## 4 Anchoring

Fix the anchoring parameter

```
                                        2β(1 − β)
β := ³₄, ℓ := (1 − β)² = ¹₁₆, q :=                             = ²₅.
                                       1 − (1 − β)² = 2(1 − β) 2 − β
```

(The only properties used later are ℓ> 0 and q ≤ ¹₂; any β ∈ [2/3, 1) would do.)

**Definition** (anchored game). Let ⊥ be a fresh symbol. The anchored game G_⊥ has question sets X_⊥ := X ∪{⊥}, Y_⊥ := Y ∪{⊥}, the same answer sets A, B, question distribution sampled as

```
                   {                        {
                     ⊥ w.p. β                 ⊥ w.p. β
(x◦, y◦) ∼ µ; ˜x :=                     ˜y :=
                     x◦ w.p. 1 − β ,          y◦ w.p. 1 − β
```

(the two Bernoulli(β) anchor indicators independent of each other and of (x◦, y◦)), and predicate

```
                  {
                    1               if ˜x =⊥ or ˜y =⊥,
V_⊥(˜x, ˜y, a, b) :=
                    V (˜x, ˜y, a, b) otherwise.
```

**Lemma 4.1.** val∗(G_⊥) = 1 − ℓε₀ < 1.

Proof. “≥”: given ε > 0, take a strategy S for G with val(S) ≥ 1 − ε₀ − ε and extend it to G_⊥ by letting each player, upon receiving ⊥, apply the measurement for some fixed question and answer accordingly (any behavior at ⊥ is accepted). With probability 1 − ℓ at least one question is ⊥ (automatic acceptance); with probability ℓ both are real and distributed µ. The value is ≥ 1 − ℓ + ℓ(1 − ε₀ − ε).

“≤”: for any strategy S_⊥ for G_⊥, conditioning on the event that both questions are real — under which the question pair has law exactly µ, and the restriction of S_⊥ to real questions is a strategy for G — gives val(S_⊥) = 1 − ℓ + ℓ · val_(real) ≤ 1 − ℓ + ℓ(1 − ε₀).

**Theorem 4.2** (Bavarian–Vidick–Yuen [1]). For every game G with val∗(G) < 1 and every anchoring parameter β ∈ (0, 1) there exist constants δ_B = δ_B(G, β) > 0 and M₁ = M₁(G, β) ≥ 1 such that val_∗( )

```
G⊗^M ≤ e⁻^δ^B^M for all M ≥ M₁.
 ⊥
```

This is the anchored parallel repetition theorem of [1]: for anchored games — and G_⊥ is precisely the (β-)anchored transformation of G treated there, with val∗(G_⊥) < 1 by Lemma 4.1 — the entangled value of the M-fold repetition decays exponentially in M, at a rate depending only on β, ε₀ and the alphabet sizes. Any bound of the form val∗(G⊗_⊥^M) ≤ C₀e⁻^δ⁰^M (δ₀ > 0) yields the stated clean form by decreasing δ_B and increasing M₁. Without loss of generality we take δ_B ≤ 1 and M₁ ≥ 1. **This citation is the only cited external result to the proof, and the only step in which the restriction to finite-dimensional (tensor-product) strategies is used.**

We emphasize the quantifier structure: Theorem 4.2 is a bound on the value of every finite-dimensional strategy for G⊗^M. It will be applied in §7 to the explicitly constructed strategies of

⊥

§5.

## 5 The flagged routed family

**Standing data for §§5–7:** G connected with full marginals, val∗(G) < 1; integers N ≥ M ≥ 1; a strategy S = (ψ, {A¯^x_¯_a}_¯_a_(∈A)N, {B¯^y_¯_b }¯_b_(∈B)N) for G⊗^N (projective, WLOG; POVMs would do); and a flag rate φ ∈ [0, 1].

### 5.1 The construction R_φ[S]

We define a strategy with shared randomness for G⊗_⊥^M.

**Referee’s sampling (a coupling).** By definition of G_⊥, the M question pairs of G⊗_⊥^M can be sampled as follows, independently across coordinates c ∈ [M]: draw the underlying pair (x◦_c, y◦_c) ∼ µ and independent anchor indicators a_c, b_c ∼ Bernoulli(β); send Alice ˜x_c :=⊥ if a_c = 1, else x◦_c; send Bob ˜y_c :=⊥ if b_c = 1, else y◦_c. Classify coordinate c by its type:

3

Live (a_c = b_c = 0, prob ℓ = ¹₁₆), Asev (a_c = 1, b_c = 0, ₁₆), Bsev (a_c = 0, b_c = 1, ³₁₆),

Null (a_c = b_c = 1, ⁹₁₆).

Types are i.i.d. across coordinates and independent of the underlying pairs (x◦_c, y◦_c)_c, which are i.i.d. µ. Note

Pr[Asev or Bsev | not Live] = 2β(1 − β) = q = ²₅, Pr[Null | not Live] = 1 − q = ³₅. (5.1) 1 − ℓ

**Shared randomness.** Independent of the referee: a uniformly random injection ι: [M] → [N]; i.i.d. junk pairs (x′_i, y′_i) ∼ µ for i ∈ [N]; i.i.d. fresh letters y′′_i ∼ µ_B for i ∈ [N]; and a random flag set F ⊆ [M] containing each c independently with probability φ. All four ingredients are independent of each other. (A finite probability space; Lemma 1.1 applies.)

**Alice’s local procedure.** Given her questions (˜x_c)_c_∈_[_M_] and the shared randomness, she assembles ¯x ∈X ^N by

```
       {
         ˜x_c ˜x_c̸ =⊥
¯x_ι₍_c₎ :=            (c ∈ [M]), ¯x_i := x′ (i /∈ ι([M])), i
         x′ ˜x_c =⊥
          ι(c)
```

measures {A¯^x_¯_a} on her half of ψ, obtains ¯a ∈A^N, and answers coordinate c with ¯a_ι₍_c₎.

**Bob’s local procedure.** He assembles ¯y ∈Y^N by

```
         ˜y_c ˜y_c̸ =⊥
¯y_ι₍_c₎ := y′′ ˜y_c =⊥, c ∈ F (c ∈ [M]), ¯y_i := y′ (i /∈ ι([M])), i
          ι(c)
         y′ ˜y_c =⊥, c /∈ F
          ι(c)
```

measures {B¯^y_¯_b }, obtains ¯b, and answers coordinate c with ¯b_ι₍_c₎.

Each player’s procedure reads only their own questions and the shared randomness, so R_φ[S] is a legal strategy with shared randomness for G⊗_⊥^M; by Lemma 1.1 its acceptance probability, denoted val(R_φ[S]), is the value of an honest finite-dimensional strategy and hence

⊥ )

val(R_φ[S]) ≤ val∗(G⊗^M.

(5.2)

We stress that val(R_φ[S]) is a plain acceptance probability at the anchored game’s own question distribution — no conditioning, reweighting or post-selection is involved anywhere.

### 5.2 The conditional law

Define, for the run of R_φ[S]:

T := ι(Live), C′ := ι [M] \ Live, Σ := ι Asev ∪ Bsev ∪ (Null ∩ F) ⊆ C′,

where Live ⊆ [M] denotes the set of live coordinates, etc. Let t := |Live|. For Σ ⊆ [N] let

```
     ⨂ (      ) ⨂
ν_Σ :=  µ_A ⊗ µ_B ⊗ µ
     i∈Σ          i/∈Σ
```

denote the product question law on (X × Y)^N which is severed (independent halves, correct marginals) on Σ and honest elsewhere. Finally set

λ := (1 − q)(1 − φ) ∈ [0, 1 − q].

**Lemma 5.2** (exact conditional law). In the run of R_φ[S]:

- (a) Conditionally on the types, the flags and ι: the assembled pair (¯x, ¯y) ∈X ^N × Y^N has law exactly ν_Σ; the T-slot questions are the underlying pairs of the live coordinates transported by ι; and the acceptance event of R_φ[S] equals the event that the answers of S win all coordinates of T (with the predicate at slot ι(c) evaluated at the question pair (x◦_c, y◦_c)).
- (b) Conditionally on t alone, the joint law of (T, C′, Σ, ¯z_T ), where ¯z_T := (¯x_T, ¯y_T ), is: T is a uniformly random t-subset of [N]; given T, C′ is a uniformly random (M −t)-subset of [N]\T; given (T, C′), Σ contains each slot of C′ independently with probability 1−λ; and ¯z_T ∼ µ⊗^T, independent of (T, C′, Σ). Moreover t ∼ Bin(M, ℓ).

Proof. (a) Fix the types, flags and ι. We list, for each slot i ∈ [N], the pair of inputs (¯x_i, ¯y_i) and its law; all randomness left is (underlying pairs, junk pairs, fresh letters), whose components are independent of each other and of the conditioning.

- i = ι(c), c ∈ Live: inputs (x◦_c, y◦_c) ∼ µ.
- i = ι(c), c ∈ Asev: inputs (x′_i, y◦_c). The two halves come from independent sources, with laws µ_A and µ_B (marginals of µ); hence the law is µ_A ⊗ µ_B. (Whether c ∈ F is irrelevant: Bob’s question is real here, so his flag rule does not act.)
- i = ι(c), c ∈ Bsev \ F: inputs (x◦_c, y′_i) — again independent halves, law µ_A ⊗ µ_B. (x′_i is unused at this slot and at every other slot, since slot i is in the image of ι and Alice used her real question.)
- i = ι(c), c ∈ Bsev ∩ F: inputs (x◦_c, y′′_i) — independent halves, law µ_A ⊗ µ_B: the same law as the unflagged case, so at Bsev coordinates the flag is a no-op in distribution.
- i = ι(c), c ∈ Null \ F: inputs (x′_i, y′_i) — the shared junk pair, law µ (honest!).
- i = ι(c), c ∈ Null ∩ F: inputs (x′_i, y′′_i) — independent halves, law µ_A ⊗ µ_B (severed).
- i /∈ ι([M]): inputs (x′_i, y′_i), law µ.

Distinct slots use disjoint collections of the independent ingredients (the underlying pair of the coordinate routed there, if any; the junk pair and fresh letter indexed by that slot), so the slot input pairs are independent across i. Comparing with the list: the law is severed exactly on Σ = ι(Asev ∪ Bsev ∪ (Null ∩ F)) and honest elsewhere, i.e. the assembled pair has law ν_Σ; and the T-slots carry the live underlying pairs. For the acceptance event: the predicate V_⊥ accepts automatically at every coordinate with at least one ⊥, i.e. at every non-live coordinate; at a live coordinate c it requires V (x◦_c, y◦_c, ¯a_ι₍_c₎,¯b_ι₍_c₎) = 1. So acceptance = win at every slot of T, which reads only the T-components of the answers of S.

- (b) Conditionally on the types, consider the severance markers σ_c := **1**[c ∈ Asev ∪ Bsev] ∨ **1**[c ∈ Null, c ∈ F] for c /∈ Live: by (5.1) and independence of the flags, conditionally on Live the markers (σ_c)_(c/)_∈_(Live) are i.i.d. Bernoulli with

Pr[σ_c = 1] = q + (1 − q)φ = 1 − (1 − q)(1 − φ) = 1 − λ,

independent of ι, of the underlying pairs, and of everything else. (t ∼ Bin(M, ℓ) since types are i.i.d.)

Now condition on t and use the independence of ι from (types, flags, pairs). Given Live (any fixed t-set), the pair ι(Live), ι(Live^c) is a uniformly random ordered pair of disjoint subsets of [N] of sizes (t, M − t) — this is the distribution of the image sets of a uniform injection — and is independent of the markers. Transporting the i.i.d. markers through the uniform bijection ι|_(Live)c: Live^c → C′ (independent of them) yields: given (T, C′), each slot of C′ lies in Σ independently with probability 1 − λ. Finally the live underlying pairs (x◦_c, y◦_c)_c_∈_(Live) are i.i.d. µ and independent of (types, flags, ι), hence ¯z_T ∼ µ⊗^T independent of (T, C′, Σ).

### 5.3 The win-T functional

Fix T ⊆ [N], |T| = t, and a tuple ¯z_T = (¯x_T, ¯y_T) ∈ (X × Y)^T. Write U := [N] \ T. Using Lemma 1.3, define for ¯a ∈A^T the coarse POVM-valued functions of the off-T questions (the fixed ¯x_T is suppressed from the notation)

```
              ∑ A(¯x_T ,¯x_U)
A_¯_a(¯x_U) :=
```

_¯_a′, B¯_b(¯y_U) likewise (¯b ∈B^T ),

¯a′∈A^N: ¯a′|_T =¯a

the win event E = E(T, ¯z_T) := {(¯a,¯b) ∈A^T × B^T: V (x_j, y_j, a_j, b_j) = 1 ∀j ∈ T}, and B_(E,)_¯_a := _¯_b_(:(¯)_(a,)_¯_b₎_∈_E B¯_b, so that 0 ⪯ B_(E,)_¯_a ⪯ I. For Σ ⊆ U set

```
                               ∑ ⟨                          ||ψ⟩
F_(T,)_¯_z_T (Σ) := E_((¯)_x_U,_¯_y_U₎_∼_ν_Σ_|_U ψ||A_¯_a(¯x_U) ⊗ B_(E,)_¯_a(¯y_U) ∈ [0, 1]. (5.3)
                              ¯a∈A^T
```

(F ≥ 0 because each summand is ⟨ψ|P ⊗ Q|ψ⟩ with P, Q ⪰ 0; F ≤ 1 because enlarging B_(E,)_¯_a to I and using completeness gives ∑_¯_a⟨ψ|A_¯_a ⊗ I|ψ⟩ = 1.)

By Lemma 5.2(a) and Lemma 1.3, conditionally on (types, flags, ι) and on the live underlying pairs, the acceptance probability of R_φ[S] equals F_(T,)_¯_z_T (Σ): the T-slot questions are fixed by the conditioning, the off-T questions have law ν_Σ|_U (independence of slots), and acceptance is the win-T event, which depends on the answers only through their T-components. Combining with Lemma 5.2(b):

(M)

M

val R_φ[S] = π_t E_T E_¯_z_T E_C′ E_Σ F_(T,)_¯_z_T (Σ), π_t :=

```
                                                 ℓ^t(1 − ℓ)^M⁻^t,    (5.4)
                                             t
t=0
```

with the conditional laws of Lemma 5.2(b) (T uniform t-subset; ¯z_T ∼ µ⊗^T; C′ uniform (M−t)- subset of T ^c; Σ ⊆ C′ i.i.d. (1 − λ)).

## 6 Spectral representation and the coefficient ledger

Throughout §6 fix (T, ¯z_T) with |T| = t and let U, A_¯_a(·), B_(E,)_¯_a(·), F = F_(T,)_¯_z_T be as in §5.3. Define the (finitely many, bounded) operator Fourier coefficients

```
                 [                ]                      [                 ]
ˆA_¯_(a,)_k := E_¯_x_U_∼_µ⊗U A_¯_a(¯x_U) Φ_k(¯x_U) , ˆB_¯_(a,)_k := E_¯_y_U_∼_µ⊗U B_(E,)_¯_a(¯y_U) Ψ_k(¯y_U) ,
               A                                       B
```

where **k** runs over Alice-multi-indices (0 ≤ k_j < |X|) and Bob-multi-indices (0 ≤ k_j < |Y|) respectively. Since the basis functions are real and the operators self-adjoint, all ˆA, ˆB are self-adjoint.

**Lemma 6.1** (exact spectral representation). For every Σ ⊆ U:

```
           ∑          ∑                           ||ψ⟩
F(Σ) =                        ϱ(k) ⟨ || ˆA_¯_(a,)_k ⊗ ˆB_¯_(a,)_k , ψ      (6.1)
```

¯a∈A^T **k**: supp**k**∩Σ=∅

the sum over multi-indices **k** with 0 ≤ k_j < min(|X|, |Y|) (larger indices contribute 0), and ϱ⁽^k⁾ =

j∈supp**k** ϱkj.

Proof. **(Inversion.)** For each matrix entry, ¯x_U �→⟨u|A_¯_a(¯x_U)|v⟩ is a function on the finite set X ^U; expanding it in the orthonormal basis {Φ_k} of L²(µ⊗^U

_A) gives, pointwise,

```
          ∑                              ∑
A_¯_a(¯x_U) = ˆA_¯_(a,)_k Φ_k(¯x_U), B_(E,)_¯_a(¯y_U) = ˆB_¯_(a,)_k′ Ψ_k′(¯y_U).
           k                              k′
```

**(Coupling diagonalization.)** Under ν_Σ|_U the slot pairs are independent, so

```
                                                     {
    [               ] ∏                                E_µ[ϕ_sψ_s′] = ϱ_sδ_(ss)′  j /∈ Σ,
E_ν_Σ Φ_k(¯x_U)Ψ_k′(¯y_U) = c_j(k_j, k′_j), c_j(s, s′) =
                                                       E_µ_A[ϕ_s] E_µ_B[ψ_s′] = δ_s₀δ_s′₀ j ∈ Σ,
                        j∈U
```

using Lemma 3.1 at honest slots and, at severed slots, E_µ_A[ϕ_s] = ⟨ϕ_s, ϕ₀⟩ = δ_s₀ (orthonormality).

Hence only the terms with **k′** = **k** (entrywise) and supp**k**∩Σ = ∅ survive, with coefficient ∏_(j /)_∈_Σ _ϱ_k_j _· _j_∈_Σ 1 = ϱ⁽^k⁾ (recall ϱ₀ = 1; and if some k_j ≥ min(|X|, |Y|) then ϱ_k_j = 0, killing the term).

Substituting the two expansions into (5.3) and interchanging the finite sums with the expectation yields (6.1).

**Grouped coefficients.** For W ⊆ U define

```
                ∑ ∑                                 ||ψ⟩
g_(T,)_¯_z_T (W) :=             ϱ(k) ⟨ || ˆA_¯_(a,)_k ⊗ ˆB_¯_(a,)_k ∈ R, ψ
```

¯a∈A^T **k**: supp**k**=W

so that (6.1) reads

```
           ∑
F(Σ) =           g_(T,)_¯_z_T (W) (Σ ⊆ U).            (6.2)
       W⊆U: W∩Σ=∅
```

(Realness: each ˆA ⊗ ˆB is self-adjoint, so each bracket is real.)

**Lemma 6.2** (coefficient ledger). Let m := min(|A|, |B|). Then for every (T, ¯z_T) with |T| = t:

```
 ∑
     ρ−|^W| ||g_(T,)_¯_z_T (W)|| ≤ m^(t/)².                     (6.3)
W⊆U
```

Proof. **Step 1 (mass ledger).** Fix ¯a. By the completeness relation (3.2), tensorized over U, _k Φ_k(¯x_U)Φ_k(¯x′_U) = ∏ _j_∈_U _δ_x_j_x′ /µ_A(x_j), whence

j

ˆA ²

_A A_¯_a(¯x_U)A_¯_a(¯x′_U) Φ_k(¯x_U)Φ_k(¯x′_U) = E_¯_x_U A_¯_a(¯x_U)²] ⪯ E_¯_x_U A_¯_a(¯x_U) =: ¯A_¯_a,

¯a,**k** = E¯x_U,¯x′_U∼µ⊗^U

**k k**

using 0 ⪯ A ⪯ I ⇒ A² ⪯ A. Likewise ∑_k ˆB₂_¯_(a,)_k ⪯ E_¯_y_U [B_(E,)_¯_a] =: ¯B_¯_a. Setting α_¯_a := ⟨ψ| ¯A_¯_a ⊗ I|ψ⟩ and β_¯_a := ⟨ψ|I ⊗ ¯B_¯_a|ψ⟩, we get

```
∑                                  ∑
    ∥∥( ˆA_¯_(a,)_k ⊗ I)ψ∥∥² ≤ α_¯_a,   ∥∥(I ⊗ ˆB_¯_(a,)_k)ψ∥∥² ≤ β_¯_a.             (6.4)
 k                                   k
```

Note ∑

_¯_a α_¯_a = ⟨ψ|I ⊗ I|ψ⟩ = 1 (completeness of {A_¯_a}), and

```
∑           ∑                                                 ∑
    B_(E,)_¯_a = #{¯a : (¯a,¯b) ∈ E} B¯_b ⪯|A|^t I =⇒             β_¯_a ≤|A|^t.     (6.5)
 ¯a         ¯b∈B^T                                              ¯a
```

**Step 2 (double Cauchy–Schwarz).** Using ⟨ψ| ˆA ⊗ ˆB|ψ⟩ = ⟨( ˆA ⊗ I)ψ, (I ⊗ ˆB)ψ⟩ (self-adjointness), Cauchy–Schwarz in ℓ² over **k**, then (6.4), then Cauchy–Schwarz over ¯a with (6.5):

```
                                            √∑ √∑
∑ ∑                    || ≤ ∑ √ √α_¯_a
       ||⟨ψ| ˆA_¯_(a,)_k ⊗ ˆB_¯_(a,)_k|ψ⟩ β_¯_a ≤ α_¯_a   β_¯_a ≤|A|^(t/)². (6.6)
 ¯a k                        ¯a                ¯a      ¯a
```

Since ϱ⁽^k⁾ρ⁻^w⁽^k⁾ ≤ 1 (each factor ϱ_k_j ≤ ρ for k_j̸ = 0), the triangle inequality gives

```
∑                    || ≤ ∑ ∑
    ρ−|^W|||g_(T,)_¯_z_T (W)      ρ⁻^w⁽^k⁾ϱ⁽^k⁾||⟨ψ| ˆA_¯_(a,)_k ⊗ ˆB_¯_(a,)_k|ψ⟩|| ≤|A|^(t/)². (6.7)
 W                          ¯a k
```

**Step 3 (player exchange via uniqueness of the grouped coefficients).** The functional F is symmetric between the players: writing A_(E,)¯_b := ∑_¯_a_(:(¯)_(a,)_¯_b₎_∈_E A_¯_a, we have from (5.3)

```
               ∑                            ∑
F(Σ) = E_ν_Σ        ⟨ψ|A_¯_a ⊗ B¯_b|ψ⟩ = E_ν_Σ ⟨ψ|A_(E,)¯_b(¯x_U) ⊗ B¯_b(¯y_U)|ψ⟩.
             (¯a,¯b)∈E                     ¯b∈B^T
```

Repeating the construction of Lemma 6.1 and Steps 1–2 with the roles of the players exchanged (coarse POVM {B¯_b}, event-aggregated {A_(E,)¯_b}; now ∑_¯_b⟨ψ|I ⊗ ¯B¯_b|ψ⟩ = 1 and ∑_¯_b A_(E,)¯_b ⪯|B|^tI) produces a second family of grouped coefficients g′_(T,)_¯_z_T (W) with

```
         ∑                         ∑
F(Σ) =       g′_(T,)_¯_z_T (W) ∀Σ ⊆ U, ρ−|^W||g′_(T,)_¯_z_T (W)| ≤|B|^(t/)².
       W∩Σ=∅                       W
```

Now observe that the system of grouped coefficients is uniquely determined by the function Σ �→ F(Σ): the linear map g �→ F, F(Σ) = ∑_W_⊆_U_\_Σ g(W), is inverted by M¨obius inversion,

```
       ∑            ( )
g(W) = (−1)|^W\^V | F U \ V ,
       V ⊆W
```

as one checks directly: ∑_V_⊆_W (−1)|^W\^V | ∑_W _′_⊆_V g(W ′) = ∑_W _′ g(W ′) ∑_V_:_W _′_⊆_V_⊆_W (−1)|^W\^V | =

_W _′ g(W ′) (1 − 1)|^W\^W ′| = g(W) (only W ′ = W survives; note W ′ ⊆ V forces W ′ ⊆ W). Since (6.2) holds for all Σ ⊆ U for both systems, g_(T,)_¯_z_T = g′_(T,)_¯_z_T, and (6.3) follows by taking the minimum of the two bounds.

**Averaged coefficients.** For 0 ≤ t ≤ M and 0 ≤ w ≤ N − t define

```
               [ ∑                    ]
c⁽^t⁾ := E_T E_¯_z_T
```

g_(T,)_¯_z_T (W) (T uniform t-subset, ¯z_T ∼ µ⊗^T ).

```
w                                                                              (6.8)
               W⊆U: |W|=w
```

These are real numbers depending only on S (and N, t) — in particular **not** on φ, on M, or on anything else from §5. Taking expectations in (6.3) (triangle inequality):

```
N−t ∑
    ρ⁻^w ||c⁽^t⁾|| ≤ m^(t/)². w                            (6.9)
w=0
```

## 7 The occupancy profile

**Definition.** For 0 ≤ t ≤ M let H⁽^t⁾ denote a hypergeometric random variable: the size of the intersection |W ∩ C′| of a fixed w-element subset W of an (N − t)-element set with a uniformly random (M − t)-subset C′ of it. (For t = M, H⁽^M⁾ ≡ 0.) Define

w

```
                                      w
         N−t                         M                   (M)
         ∑ [ ]    zH(t)             ∑
˜Q_t(z) := c⁽^t⁾ _w E ^w , G(z) := π_t ˜Q_t(z), π_t =         ℓ^t(1 − ℓ)^M⁻^t.  (7.1)
                                                           t
         w=0                        t=0
```

**Lemma 7.1** (profile identity, floor, segment cap). With the standing data of §5 (N ≥ M ≥ 1, strategy S, and λ = (1 − q)(1 − φ)):

- (i) G is a real polynomial of degree ≤ M, determined by S and (N, M) alone.
- (ii) For every φ ∈ [0, 1]: val R_φ[S] = G (1 − q)(1 − φ).
- (iii) 0 ≤G(λ) ≤ 1 for every λ ∈ [0, 1].
- (iv) G(1) ≥ val(S).
- (v) If M ≥ M₁ then 0 ≤G(λ) ≤ e⁻^δ^B^M for every λ ∈ [0, 1 − q].

Proof. (i) E[z^H⁽^t⁾ ^w] = ∑_h_≥₀ Pr[H⁽^t⁾ = h] z^h is a polynomial in z of degree ≤ min(w, M − t) ≤ M with real coefficients, and the c⁽^t⁾ _w are real (Lemma 6.2 / (6.8)).

w

- (ii) Start from (5.4) and evaluate the three inner expectations using (6.2). For fixed (T, ¯z_T, C′) and Σ ⊆ C′ i.i.d. (1 − λ),

EΣ FT,¯z_T (Σ) = g_(T,)_¯_z_T (W) Pr[W ∩ Σ = ∅] = g_(T,)_¯_z_T (W) λ|^W∩^C′|,

W⊆U

W⊆U

since W ∩Σ = ∅ iff every slot of W ∩C′ escaped severance (slots of W \C′ are never severed), which has probability λ|^W∩^C′| by independence. Averaging over the uniform (M−t)-subset C′ of U: for fixed W with |W| = w, |W ∩ C′| has the law of H⁽^t⁾

_w, so E_C′λ|^W∩^C′| = E[λ^H⁽^t⁾ ^w ], which depends on W only through w. Hence

```
                ∑ (∑              ) λH(t)
                                     [ ]
E_C′E_ΣF_(T,)_¯_z_T (Σ) = g_(T,)_¯_z_T (W) E w .
                 w |W|=w
```

Averaging over (T, ¯z_T) (the law of H⁽^t⁾ _w does not depend on them) gives E_(T,)_¯_z_T E_C′E_ΣF = ˜Q_t(λ) by (6.8), and then (5.4) gives val(R_φ[S]) = ∑_t π_t ˜Q_t(λ) = G(λ) at λ = (1 − q)(1 − φ). All sums are finite, so every interchange is legitimate.

- (iii) For any λ ∈ [0, 1] — whether or not of the form (1 − q)(1 − φ) — the same computation run backwards shows

```
       ∑                              [         ]
G(λ) =     _π_t_E_(T,)_¯_z_T _E_C′_E_Σ_∼_(iid(1)₋_λ₎ _(on) _C′ F_(T,)_¯_z_T (Σ) ,
         t
```

an average of numbers F_(T,)_¯_z_T (Σ) ∈ [0, 1] under a perfectly well-defined probability law (no realizability by strategies is needed for this step). Hence G(λ) ∈ [0, 1].

```
                                                     [        ]
(iv) At λ = 1: E[1^H] = 1, so ˜Q_t(1) = ∑^w ^c⁽^t⁾ _w = E_(T,)_¯_z_T F_(T,)_¯_z_T (∅) by (6.2) with Σ = ∅. But
```

F_(T,)_¯_z_T (∅) is the probability that S wins all coordinates of T when all N slots carry honest questions with the T-slots conditioned to equal ¯z_T; averaging ¯z_T ∼ µ⊗^T gives

E_¯_z_T F_(T,)_¯_z_T (∅) = Pr [ S wins all of T] ≥ Pr [ S wins all of [N]] = val(S), since the win-all event is contained in every win-T event. Hence ˜Q_t(1) ≥ val(S) for every t, and G(1) = ∑_t π_t ˜Q_t(1) ≥ val(S).

µ⊗^N

µ⊗^N

- (v) For λ ∈ [0, 1 − q] take φ := 1 − λ/(1 − q) ∈ [0, 1]: by (ii), (5.2) and Theorem 4.2, G(λ) = val(R_φ[S]) ≤ val∗(G⊗^M) ≤ e⁻^δ^B^M; the lower bound is (iii).

⊥

**Lemma 7.2** (disk bound). Let

```
R := 1 + ln(1/ρ) N − M + 1 > 1, b := 1 − ℓ + ℓ√m = 1 + ₁₆ √m−1, Ξ := b^M.
                 M
```

Then |G(z)| ≤ Ξ for all z ∈ C with |z| ≤ R. (The bound is uniform over all strategies S for G⊗^N.)

Proof. **Step 1 (hypergeometric MGF bound).** We claim: for all 0 ≤ t ≤ M and 0 ≤ w ≤ N −t,

```
 [ ] RH(t)
E ^w ≤ ρ⁻^w.                                        (7.2)
```

If t = M or w = 0 then H ≡ 0 and the claim is trivial (1 ≤ ρ⁻^w). Otherwise put n := N − t, K := M − t ≥ 1 and note the key identity

n − K + 1 = N − M + 1 for every t, so that, with R_t := 1 + ln(1/ρ)ⁿ⁻^K⁺¹

K

ln(1/ρ).

Case w ≤ n − K + 1.

_K, we have R ≤ R_t (because K ≤ M) and (R − 1)_n₋_K₊₁ _≤

Sample C′ by K sequential draws without replacement and let ξ_i _i_≤_K ξ_i. For every i ≤ K and any history,

indicate that draw i hits the fixed w-set W, so H = ∑

Pr[ξ_i = 1 | ξ₁,..., ξ_i₋₁] ≤ ^w _n₋_K^w₊₁ =: p∗ ≤ 1 (the numerator — remaining marked elements

n−i+1 ≤

— is at most w; the denominator is the remaining population). Hence, by induction on K using E[R^ξ^i | past] = 1 + (R − 1) Pr[ξ_i = 1 | past] ≤ 1 + (R − 1)p∗ (valid since R ≥ 1),

```
                              (                )
 [R_H] (                                 wK           (        )
E      ≤ 1 + (R − 1)p∗)^K ≤ exp (R − 1)          ≤ exp w ln(1/ρ) = ρ⁻^w.
                                      n − K + 1
```

Case w > n − K + 1. Always H ≤ K, so E[R^H] ≤ R^K and, using ln R ≤ R − 1 and R ≤ R_t,

K ln R ≤ K(R_t − 1) = ln(1/ρ) (n − K + 1) < ln(1/ρ) w,

whence R^K ≤ ρ⁻^w.

**Step 2 (assembly).** For |z| ≤ R: ||E[z^H⁽^t⁾ w ] [ ]

RH(t)

```
             ^w ]|| ≤ E |z|^H⁽^t⁾ ≤ E ^w ≤ ρ⁻^w, so by (6.9)
      || ≤ ∑ ||c₍_t₎
||˜Q_t(z)        _w || ρ⁻^w ≤ m^(t/)²,
             w
```

and by the binomial theorem

```
        _M (M)
    || ≤ ∑                    (
||G(z)         ℓ^t(1 − ℓ)^M⁻^tm^(t/)² = 1 − ℓ + ℓ√m)^M = Ξ.
        _t₌₀ t
```

Remark (the mechanism). Lemma 7.2 is where the board length N/M is used, and the only place. To respond at order h to the severance parameter, the profile needs spectral weight whose support hits the random (M−t)-window C′ in h slots; weight at level w does so with hypergeometric probability ≲ (wM/N)^h, while the ledger (6.9) caps the total level-w weight at m^(t/)²ρ ^w. The net h-th Taylor coefficient of G is geometrically small at scale M/(N ln(1/ρ)) — which is precisely analyticity control on the disk of radius R ≈ ln(1/ρ)N/M.

## 8 The two-constants lemma

**Lemma 8.1.** Let 0 < q ≤ ¹₂, L := 1−q, R > 1, 0 < ε ≤ Ξ, and let f be analytic on a neighborhood of D(0, R) := {|z| ≤ R} (a polynomial suffices), with

|f| ≤ ε on E := [0, L], |f| ≤ Ξ on D(0, R).

Then

```
       || ≤ ln ε + 4√q
ln ||f(1)                   ε .
                    ln R ln Ξ
```

Proof. If f ≡ 0 the claim is vacuous (ln |f(1)| = −∞); assume f̸ ≡ 0, so ln |f| is subharmonic on C (standard: locally ln |f| is either harmonic or −∞ at isolated zeros, and it is upper semicontinuous with the sub-mean-value property).

**The explicit harmonic majorant.** Define, for ζ ∈ C \ [−1, 1],

h(ζ) := (ζ − 1)¹/²(ζ + 1)¹/², ϕ(ζ) := ζ + h(ζ),

with principal branches of the square roots. Facts, each verified below: (F1) h, hence ϕ, is analytic on C\[−1, 1]; (F2) ϕ(ζ)+ϕ(ζ)⁻¹ = 2ζ and ϕ has no zeros; (F3) |ϕ(ζ)| → 1 as ζ approaches any point of [−1, 1], and |ϕ(ζ)| ≥ 1 everywhere on C \ [−1, 1]; (F4) for real ζ > 1, ϕ(ζ) = ζ + ζ² − 1 > 1.

(F1): each factor is analytic off its cut (ζ ≤ 1 resp. ζ ≤−1); on the overlap (−∞, −1) the product is continuous across the cut — approaching x < −1 from above gives i |x − 1| i |x + 1| = − (x − 1)(x + 1) and from below (−i)(−i)√· · ·, the same value — so by Morera’s theorem h extends analytically across (−∞, −1); the remaining cut is [−1, 1]. (F2): h² = ζ² − 1, so ϕ · (ζ − h) = ζ² − h² = 1; thus ϕ̸ = 0 and ϕ⁻¹ = ζ − h, giving ϕ + ϕ⁻¹ = 2ζ. (F3): as ζ → x ∈ [−1, 1] (from

√

√

either side), h →±i 1 − x², so ϕ → x±i 1 − x², of modulus 1; for the global lower bound, apply the maximum principle to the analytic function ϕ⁻¹ on Ω_r := D(0, r) \ [−1, 1] for large r. On the circle |ζ| = r (for r large): for |ζ| > 1 we have h(ζ) = ζ (1 − ζ⁻²)¹/² — both sides are analytic on |ζ| > 1 (note |ζ⁻²| < 1 there, so Re(1 − ζ⁻²) > 0 and the principal square root is analytic), both square to ζ² − 1, and both are positive at real ζ > 1, so they agree on the connected set |ζ| > 1 by the identity theorem. Hence h(ζ) = ζ (1 + O(r⁻²)) and ϕ(ζ) = ζ + h(ζ) = 2ζ (1 + o(1)) uniformly on |ζ| = r, so sup_|_ζ_|₌_r |ϕ⁻¹| → 0 as r →∞; and lim sup |ϕ⁻¹| ≤ 1 on the segment boundary by the first part of (F3). The maximum principle on the bounded domain Ω_r (boundary = circle ∪ segment) gives |ϕ⁻¹| ≤ max(1, sup_|_ζ_|₌_r |ϕ⁻¹|) → max(1, 0) = 1, i.e. |ϕ| ≥ 1 on all of C \ [−1, 1]. (F4): for real ζ > 1 both square roots are positive reals.

Now transfer to the segment E = [0, L]: let ζ(z) := ²^z_L⁻^L (affine, maps E onto [−1, 1], and 1 �→ ζ₁ := ²⁻^L = ¹⁺^q

_L ₁₋_q), and define

```
                 ||
g(z) := ln ||ϕ(ζ(z)) (z ∈ C \ E).
```

Then g is harmonic on C \ E (ϕ ◦ ζ analytic and zero-free there), g ≥ 0 by (F3), and g extends continuously to all of C with g ≡ 0 on E (by (F3); including the endpoints, where ϕ →±1).

| (a) Value at z = 1. | ( By (F4), g(1) = ln ζ₁ + | √ | ) ζ² ₁ − 1 | = arccosh ζ₁ = arccosh ¹⁺^q ₁₋_q. We bound |
| --- | --- | --- | --- | --- |
| this by an integral: with ζ₁(s) := ¹⁺^s | ₁₋_s, |  |  |  |
| d | 1 | 2 |  | 2 1 |

ds arccosh 1 + s √

```
                    · (1 − s)₂ = 1 − s 2√s ·
1 − s = ζ₁(s)² − 1                    (1 − s)² = √s (1 − s)
```

(using ζ₁(s)² − 1 = ₍₁₋⁴^s_s₎₂ ), and the value at s = 0 is arccosh(1) = 0. Hence

```
      ∫ _q                 ∫ _q
             ds         1      √s = 2√q ds
g(1) =                              1 − q ≤ 4√q (q ≤ ¹₂).           (8.1)
       ₀ √s (1 − s) ≤ 1 − q ₀
```

- (b) **Minimum on** |z| = R. From (F2) and (F3): 2|ζ| ≤|ϕ| + |ϕ|⁻¹ ≤|ϕ| + 1, so |ϕ(ζ)| ≥ 2|ζ| − 1. For |z| = R: |ζ(z)| = |²^z⁻^L| ≥ ²^R⁻^L, hence |ϕ(ζ(z))| ≥ ⁴^R⁻²^L − 1 = ⁴^R⁻³^L ≥ 4R − 3 ≥ R (using

L

L ≤ 1 ≤ R twice). Therefore

L

L

L

```
m_R := min g ≥ ln R > 0.                                      (8.2)
        |z|=R
```

- (c) **Comparison.** On the bounded open set Ω:= D(0, R) \ E define

```
                   [                       )]
                    ln ε + g(z)(
u(z) := ln |f(z)| −              ln Ξ − ln ε .
                           m_R
```

The bracket is harmonic on Ω, so u is subharmonic on Ω. Boundary behavior (∂Ω ⊆ E∪{|z| = R}): at every point of {|z| = R}, g ≥ m_R and ln Ξ − ln ε ≥ 0, so the bracket is ≥ ln Ξ ≥ lim sup ln |f|; at every point ζ₀ ∈ E (endpoints included), g is continuous with g(ζ₀) = 0 and f is continuous with |f(ζ₀)| ≤ ε, so lim sup_z_→_ζ₀ u(z) ≤ ln ε − ln ε = 0. By the maximum principle for subharmonic functions on a bounded open set, u ≤ 0 on Ω. Since 0 < L < 1 < R, the point 1 lies in Ω; evaluating there and using (8.1), (8.2) and ln(Ξ/ε) ≥ 0:

```
                        ln Ξ
ln |f(1)| ≤ ln ε + g(1)      ≤ ln ε + 4√q ε .
                   m_R ε               ln R ln Ξ
```

## 9 Assembly: proof of the Main Theorem

**Theorem 9.1** (connected case). Let G be connected with full marginals and val∗(G) < 1. With β = ³₄, q = ²₅, ℓ = ¹₁₆, m = min(|A|, |B|), b = 1+ ₁₆

√^m⁻¹, ρ ∈ [¹₂, 1) as in §3, and δ_B ∈ (0, 1], M₁ ≥ 1 as in Theorem 4.2, define

```
        (      )
                                                ⌈           )⌉
Λ := 16√q δ_B + ln b      ln(1/ρ)   ( ]              (2M₁ 4
                , θ₀ :=             0, ¹ , N₀ := max     ,    .
         δ_B            ln(1/ρ) + e^Λ ∈ ²             θ₀ θ₀
```

Then

G_⊗_N)

v_N = val∗(

≤ exp − ³₈ δB θ0 N for all N ≥ N₀,

and hence v_N ≤ C(G) e⁻^c⁽^G⁾^N for all N ≥ 1 with c(G) := ³₈δ_Bθ₀ > 0 and C(G) := e^c⁽^G⁾^N⁰.

Proof. First the bookkeeping. θ₀ ≤ ¹₂ because ln(1/ρ) ≤ ln 2 ≤ e^Λ. Fix N ≥ N₀ and set

```
     ⌊         ⌋
M := θ₀(N + 1) .
```

Then:

```
• M ≤ θ₀(N + 1) ≤ ^N⁺¹ ≤ N (as N ≥ 1), and
                    2
```

- M ≥ θ₀(N + 1) − 1 ≥ θ₀N₀ − 1 ≥ 2M₁ − 1 ≥ M₁ ≥ 1 (using N ≥ N₀ ≥ 2M₁/θ₀ and M₁ ≥ 1).

Moreover

```
N − M + 1 ≥ N + 1       1         e^Λ
                  − 1 ≥ − 1 =
   M          M         θ₀      ln(1/ρ),
```

so the radius of Lemma 7.2 satisfies

```
R = 1 + ln(1/ρ) N − M + 1                         (
                          ≥ 1 + e^Λ, ln R ≥ ln 1 + e^Λ) ≥ Λ.            (9.1)
                   M
```

Now fix an arbitrary strategy S for G⊗^N. If val(S) = 0 there is nothing to prove; otherwise set u := − ln val(S) ∈ [0, ∞). Form the occupancy profile G of §7 for this (S, N, M). By Lemma 7.1(i) G is a polynomial, hence entire; by Lemma 7.1(v) (applicable since M ≥ M₁), |G| ≤ ε := e⁻^δ^B^M on E = [0, 1 − q]; by Lemma 7.2, |G| ≤ Ξ = b^M on D(0, R). Note 0 < ε ≤ 1 ≤ Ξ and q = ²₅ ≤ ¹₂. Lemma 8.1 applies and gives, with Lemma 7.1(iv),

− u = ln val(S) ≤ ln G(1) ≤−δ_BM + 4√q

```
  ln R · M δ_B + ln b
⁽⁹.¹⁾ −δ_BM + 4√q (δ_B + ln b)
 ≤                           M = −δ_BM + δ^B 4 M,
                    Λ
```

by the definition of Λ. Hence

```
                3 (         ) 3
u ≥ ³₄ δ_B M ≥ ₄ δ_B θ₀N − 1 ≥ ₄ δ_B · ¹ ₂ θ₀N = ³₈ δB θ0 N,
```

using M ≥ θ₀(N + 1) − 1 ≥ θ₀N − 1 and θ₀N ≥ θ₀N₀ ≥ 4 ≥ 2 (so θ₀N − 1 ≥ ¹₂θ₀N). That is, val(S) ≤ e⁻³8 ^δ^B^θ⁰^N for every strategy S; taking the supremum over S proves the display. For 1 ≤ N < N₀, use v_N ≤ 1 ≤ e^c⁽^G⁾^N⁰e⁻^c⁽^G⁾^N.

**Corollary 9.2** (Main Theorem, general case). Every game G with val∗(G) < 1 satisfies val∗(G⊗ⁿ) ≤ C(G)e⁻^c⁽^G⁾ⁿ for all n ≥ 1, with explicit constants.

Proof. Reduce to full marginals (§1.1). If the support graph is connected, apply Theorem 9.1. Otherwise, by Lemma 2.1 choose a component κ∗ with p∗ = p_κ∗ > 0 and val∗(G_κ∗) < 1; the component game is connected with full marginals, so Theorem 9.1 supplies v_k(G_κ∗) ≤ C∗e⁻^c∗^k for all k ≥ 1, and Proposition 2.2 gives

```
                                     (      )
                                              e− min(c∗p∗/2, p∗/8) n.
v_n(G) ≤ C∗e⁻^c∗^p∗^(n/)² + e⁻^p∗^(n/)⁸ ≤ C∗ + 1
```

This completes the proof of the Main Theorem. ■

## 10 Concluding remarks

**10.1 Logical dependencies.** The proof uses: Lemmas 1.1–1.3 (elementary operator algebra); §2 (elementary probability); Lemma 3.1 (linear algebra; the connectivity ⇒ ϱ₁ < 1 step is proved inline); Lemma 4.1 (elementary); **Theorem 4.2** = **Bavarian–Vidick–Yuen anchored parallel repetition [1] — the unique external input**; Lemma 5.2 (exact probability bookkeeping for the constructed family); Lemmas 6.1–6.2 (Fourier inversion, Parseval/Cauchy–Schwarz, M¨obius inversion); Lemmas 7.1–7.2 (conditioning + hypergeometric MGF); Lemma 8.1 (classical two-constants argument, proved in full); §9 (arithmetic). The standard background facts invoked without proof are: the multiplicative Chernoff bound; subharmonicity of ln |f| for analytic f; the maximum principle for subharmonic (and analytic) functions on bounded domains; Morera’s theorem; and the singular value decomposition. All are textbook classical.

**10.2 Quantifier hygiene.** For fixed (N, M) the polynomial G depends on the strategy S, but every bound applied to it — the segment cap e⁻^δ^B^M (via Theorem 4.2), the disk bound b^M, and the two-constants inequality — is uniform in S. Only the floor G(1) ≥ val(S) refers back to S’s quality. Consequently the argument requires no selection of near-optimal strategies, no amortization across scales, and no hypotheses on how v_N varies with N; it bounds each v_N directly.

**10.3 Edge cases and checks.** (a) If m = 1 (some player has a single answer) then b = 1, Ξ = 1: the profile is bounded by 1 on the large disk, and the theorem still runs. (b) Product µ: ϱ₁ = 0, ρ = ¹₂ by convention; fine. (c) Disconnected µ: ϱ₁ = 1, R = 1, and Lemma 8.1 degenerates (ln R = 0) — as it must, since for disconnected supports the routed-severance method genuinely fails at this step; §2 removes disconnectedness beforehand. (d) val∗(G) = 1: δ_B does not exist; the argument never starts (as it must not). (e) The honest product strategy for G⊗^N has u = N ln ¹, and our bound yields u ≥ ³

₈δ_Bθ₀N — consistent, since necessarily δ_B ≤ ln ¹ (the

1−ε₀

1−ℓε₀

M-fold product of the honest anchored strategy witnesses v_M(G_⊥) ≥ (1 − ℓε₀)^M, so Theorem 4.2 forces this) and θ₀ < 1. (f) Games with v₂ = v₁ < 1 (Feige-type [7]) are consistent: the bound bites only at N ≥ N₀ and C(G) = e^(cN)⁰ absorbs small N.

**10.4 Effectiveness.** c(G) and C(G) are explicit in (ε₀, β, |A|, |B|, ρ_(max)(µ), δ_B, M₁); given any effective form of the Bavarian–Vidick–Yuen constants [1], the final constants are effective. The rate obtained is of the shape c(G) ≈ ³₈ δ_B e⁻^Λ ln(1/ρ) with Λ = O (δ_B + ln m)/δ_B — exponentially small in 1/δ_B, but a constant depending on G only, which is all that the Main Theorem requires.

**10.5 Why the wall at** λ = 1 − q **cannot be approached directly.** One-sided anchored coordinates force severance: when exactly one player receives ⊥, the pair (real question, locally generated substitute) is a product distribution by no-signaling — no local filling rule can recreate the correlation of µ. This is why the realizable segment of the profile ends at 1 − q, and why an analytic continuation — powered by the ledger and paid for by the board length — rather than a direct evaluation, is used to reach λ = 1.

## References

[1] M. Bavarian, T. Vidick and H. Yuen, Hardness amplification for entangled games via anchoring, in: Proceedings of the 49th Annual ACM SIGACT Symposium on Theory of Computing (STOC 2017), ACM, 2017, pp. 303–316.

[2] A. Chailloux and G. Scarpa, Parallel repetition of entangled games with exponential decay via the superposed information cost, in: Automata, Languages, and Programming (ICALP 2014), Lecture Notes in Comput. Sci. 8572, Springer, 2014, pp. 296–307.

[3] R. Cleve, P. Høyer, B. Toner and J. Watrous, Consequences and limits of nonlocal strategies, in: Proceedings of the 19th IEEE Conference on Computational Complexity (CCC 2004), IEEE, 2004, pp. 236–249.

[4] R. Cleve, W. Slofstra, F. Unger and S. Upadhyay, Perfect parallel repetition theorem for quantum XOR proof systems, Comput. Complexity **17** (2008), 282–299.

[5] I. Dinur and D. Steurer, Analytical approach to parallel repetition, in: Proceedings of the 46th Annual ACM Symposium on Theory of Computing (STOC 2014), ACM, 2014, pp. 624–633.

[6] I. Dinur, D. Steurer and T. Vidick, A parallel repetition theorem for entangled projection games, Comput. Complexity **24** (2015), 201–254.

[7] U. Feige, On the success probability of the two provers in one-round proof systems, in: Proceedings of the 6th Annual Structure in Complexity Theory Conference, IEEE, 1991, pp. 116–123.

[8] H. Gebelein, Das statistische Problem der Korrelation als Variations- und Eigenwertproblem und sein Zusammenhang mit der Ausgleichsrechnung, Z. Angew. Math. Mech. **21** (1941), 364–379.

[9] H. O. Hirschfeld, A connection between correlation and contingency, Math. Proc. Cambridge Philos. Soc. **31** (1935), 520–524.

[10] T. Holenstein, Parallel repetition: simplification and the no-signaling case, Theory of Computing **5** (2009), 141–172.

[11] R. Jain, A. Pereszl´enyi and P. Yao, A parallel repetition theorem for entangled two-player one-round games under product distributions, in: Proceedings of the 29th IEEE Conference on Computational Complexity (CCC 2014), IEEE, 2014, pp. 209–216.

[12] J. Kempe, O. Regev and B. Toner, Unique games with entangled provers are easy, SIAM J. Comput. **39** (2010), 3207–3229.

[13] T. Ransford, Potential Theory in the Complex Plane, London Mathematical Society Student Texts **28**, Cambridge University Press, 1995.

[14] A. Rao, Parallel repetition in projection games and a concentration bound, SIAM J. Comput. **40** (2011), 1871–1891.

[15] R. Raz, A parallel repetition theorem, SIAM J. Comput. **27** (1998), 763–803.

[16] A. R´enyi, On measures of dependence, Acta Math. Acad. Sci. Hungar. **10** (1959), 441–451.

[17] H. Yuen, A parallel repetition theorem for all entangled games, in: Automata, Languages, and Programming (ICALP 2016), LIPIcs **55**, Schloss Dagstuhl, 2016, Art. 77.
