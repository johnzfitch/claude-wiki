---
title: "More than two thirds of the zeros of the zeta function: informal note on the proof"
source_url: https://www-cdn.anthropic.com/23455459f8832d06bb175cc0f88d019aed962ef8.pdf
description: "PDF, 5 pages"
published: 2026-08-10
---

# More than two thirds of the zeros of the zeta function: informal note on the proof

**67% of the zeroes are on the line.**

|  | ∑ | 3 | ∑ |  |
| --- | --- | --- | --- | --- |
| Theorem. | 1 ≥ | √ √ 2 − 1 2 cot 1 −o_T_(→∞)(1) | · _ζ₍_ρ₎₌₀, | ord ζ. |
|  |  | 2 |  | ρ |

ζ(ρ)=0, Re ρ= ¹₂, T≤Im ρ<2T

T≤Im ρ<2T

```

    = 67.25...%
```

We are going to choose a good finite-dimensional space of functions and restrict the pairing induced by the explicit formula to that space. That restriction will have the property that zeroes on the line contribute a positive line aka (1, 0) part, and pairs of zeroes off the line contribute a hyperbolic plane aka (1, 1) part. Then we will write down an inequality lower bounding the rank of the part attributed to the zeroes on the line in terms of information controlled by the 2-norm of the full form as well as traces of these on- and off-the-line constituents. And then we will manage to calculate everything.

Proof of Theorem assuming all claims and lemmas below.

#|on_[_(T,)₂_T₎| + O T ^δ log T = #|on_N_(Tδ)_(([)_(T,)₂_T₎₎| ≥ rank W ^(on)

```
           T                               (v_ρ · v^t_ρ ≥ 0 if Re ρ = ¹₂)
                                ( )
≥ 2 tr W ^(on)
```

_T + 4 tr W off− 4n₊ W ^(off) −||W_T||² (Lemma 3.4)

```
                T          T         HS
            (           ( ))
= 4 tr W_T − 2 tr W ^(on) _T + 2n₊ W ^(off) −||W_T||²_(HS) T
                                   (W_T = W ^(on) _T )
```

_T + W off

|  | ( ) ≥ 4 tr W_T − 2N_(all)(T) −\|\|W_T\|\|²_(HS) − O T ^δ log T (Claim 2.3) |
| --- | --- |
|  | ( ) |
| = | √ √ 4 − 2 − 1 2 − 1 2 cot 1 2 + o_χ_;_T_(→∞)(1) · N_(all)(T) (Lemmas 3.2 & 3.3) |
|  | (3 ) |
| = | √ √ 2 − 1 2 cot 1 2 + o_χ_;_T_(→∞)(1) · N_(all)(T), |

as desired.

## 1 Notation.

| Let T ≫ 1. Write, for an interval I ⊆ R, N_(all)(I) := ord ζ and N_(all)(T) := N_(all)([T, 2T)) — thus |  |  |
| --- | --- | --- |
| ρ |  |  |
| ζ(ρ)=0, |  |  |
| Im ρ∈I |  |  |
| √ _T (₂_T ) |  |  |
| N_(all)(T) = ₂_π log − ^T ₂_π + O(log T).¹ Let δ := 10⁻¹⁰.² Let ψ(x) := cos( 2x) · 1_\|_x_(\|≤)1 .³ Let χ ∈ C∞(R) π |  |  |
| (N_(all)(T) 2 ) ( N_(all)(T) | ) |  |
| be such that χ\|₍_(−∞),_(0]) = 0, χ\|_([1),_∞₎ = 1, and χ is nondecreasing. Let φ_T(x) := χ ₂_T + x · χ ₂_T | − x | · |
| √ |  |  |
| ( _√ 2T ) [−N_(all)(T) , N_(all)(T)] cos _N_(all)₍_T₎ _·_x . Then φ_T ∈ C∞ _c (R), is even, 0 ≤ φ_T ≤ 1, and supp φ_T ⊆ ₂_T ₂_T . Applying Paley- |  |  |
| ( |  |  |
| T Wiener to continue ˆφ_T, \|ˆφ_T(z)\| ≪_χ e^π·\|^(Im)^z\|·^N^(all()^T⁾ · min log T, \|z\|⁻¹, \|z\|⁻²) by integrating by parts 0, 1, or 2 |  |  |
|  | ( | ) |
| 1 ( )) − log π _Γ′ (₁ _π ∑ Λ(n) | 1 |  |
| times. Let µ(τ) := ₂_π Re ₄ + ^(iτ) ₂ ₂_π , λ_T(τ) := −¹ _n_≤_T √_n cos (τ log n), π_T(τ) := ¹ _π Re Γ | T ² ⁺^(iτ) ₁ ₂ ₊_(iτ) | , |
| and ν_T := µ + λ_T + π_T. Let, for ρ ∈ C, γ_ρ := ^ρ⁻¹² _i . |  |  |
| Theorem (Guinand-Weil). Let F ∈ C∞ _c (R). Then: |  |  |
| ( ) ( ( i ) ( ) ∫ | )) |  |
| ∑ − i ∑ Λ(n) (log n −log n |  |  |

ord ζ · ˆF(γ_ρ) = ˆF

```
                       + ˆF       + dτ ˆF(τ) · µ(τ) −     √n F            + F             .
   ρ                2          2                                     2π            2π
                                     R
ρ                                                     n≥1
            [−N_(all)(T) , N_(all)(T)] [ −log T ]
                                                                    ∫
```

₂_π, _(log)_T then ∑

| Thus if supp F ⊆ |  | T | ⊊ | _ρ ord_ρ ζ · ˆF(γ_ρ) = |  |  | _R dτ ˆF(τ) · ν_T(τ). Let now |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  |  | T |  | 2π |  |  |  |
|  | ( | ( | ))N_(all)(T)−1 |  |  |  | ∑ |
|  |  | T |  |  |  |  |  |
| v_ρ := | ˆφ_T | γ_ρ − T − _N_(all)₍_T₎ _·_k | _k₌₀ | ∈ C^N^(all)⁽^T⁾. Let W_T := | ^T | ∫ | ord ζ · v_ρ · v^t_ρ. It |

```
N_(all)(T)· _R φ²_T                ρ
              Im ρ∈N_(Tδ) ([T,2T))
```

¹(Riemann-von Mangoldt aka integrate ^ζ′_ζ in a rectangle with top and bottom to infinity, right at Re s = 1 + δ, and left and right matched up by the functional equation.)

²Its use indicates unoptimized but easy parts.

| ∫ ∫ ∫ |  |
| --- | --- |
| _R ψ²+ _R du | _R dv ψ(u)ψ(v)·\|u−v\| 1 |
| ³This is the minimizer of ψ �→ | and the provenance of the ³ √ ₂ − ¹ ₂ cot √₂. |
| ( ∫ | 2 _R ψ) |

should be clear that roots on the line contribute positive squares in the sum, whereas pairs (ρ, 1 − ρ) of roots off the line contribute hyperbolic planes, **and extracting counts based on the signature of this form via first- and second-order information is the entire point**. Because the functional equation matches roots and multiplicities off the line W_T is real symmetric. Let, for an interval I ⊆ R, on_I := {ρ: ζ(ρ) = 0, Re ρ =

1

₂, Im ρ ∈ I}, off_I := {ρ: ζ(ρ) = 0, Re ρ̸ = ¹₂, Im ρ ∈ I}, and far_I := {ρ: ζ(ρ) = 0, Im ρ̸ ∈ I}. Thus by Riemann-von Mangoldt #|on_N_(Tδ)_(([)_(T,)₂_T₎₎| = #|on_[_(T,)₂_T₎| + O T ^δ log T. Also ∑_ρ_∈_(on)_I ord_ρ ζ + #|off_I| ≤ N_(all)(I).

```
                 T ∑                                            T ∑
Let W ^(on) := _N_(all)₍_T₎_· _T ∫                                ∫
```

_R _φ² _ρ_∈_(on)_(NTδ)_(([)_(T,)₂_T₎₎ ord_ρ ζ · v_ρ · v^t_ρ, W off := _N_(all)₍_T₎_· _T

_R _φ² _ρ_∈_(off)_(NTδ)_(([)_(T,)₂_T₎₎ ord_ρ ζ · v_ρ · v^t_ρ, so

T

T

that W_T = W ^(on) _T. Hence W on is positive semidefinite and rank W _T^(on) ≤ #|on_N_(Tδ)_(([)_(T,)₂_T₎₎|. We write the

_T + W off

T

signature of a quadratic form Q as (n₊(Q), n₋(Q)).

```
                T ∑
Let E_(far) := _N_(all)₍_T₎_· _T ∫
```

_R _φ² _ρ_∈_(far)_(NTδ)_(([)_(T,)₂_T₎₎ ord_ρ ζ · v_ρ · v^t_ρ.

**Theorem 1.1** (Montgomery-Vaughan). Let x_n ∈ C and y_n ∈ R be such that for each m there is a σ_m > 0 such that for all n either y_m = y_n or else |y_m − y_n| ≥ σ_m. Then:

```
||||||    ||||||
 ∑  x_m · x_n ∑
           ≪ |x_m|² · σ⁻¹ _m .
 _m_̸₌_n y_m − y_n _m
```

## 2 Claims.

**Claim 2.1.** Let z, z′ ∈ C. Then:

```
      (               ) (                   )
∑                kT
                                       kT = N_(all)(T) · ˆ
   φ_T ˆ z − T −        · ˆ φ_T z′ − T −                 φ²_T(z − z′).
               N_(all)(T)             N_(all)(T)   T
k∈Z
```

Proof of Claim 2.1. Apply Poisson summation and simply compute the Fourier transform — the point being

[−N_(all)(T)

that supp φ_T +supp φ_T ⊆ _T

, N_(all)(T)]

_T and so all but the zero mode of the relevant convolution vanishes.

**Claim 2.2.** For 0 ≤ k, ℓ< N_(all)(T),

```
                        ∫       (           T ) (                 T )
                         _R dτ ˆφ_T τ − T − _N_(all)₍_T₎_k · ˆφ_T τ − T − _N_(all)₍_T₎_ℓ · ν_T(τ)
             T                                     (           T ) (                  T )
W_(k,ℓ) =       ∫                  ∑                                                          .
       N_(all)(T) · _R φ²_T −
```

ord ζ · ˆφ_T γ_ρ − T −

ρ

ρ∈far_(NTδ)_(([)_(T,)₂_T₎₎

_N_(all)₍_T₎_k · ˆφ_T γ_ρ − T − _N_(all)₍_T₎_ℓ

Proof of Claim 2.2. The claim is equivalently a calculation of

|  |  | ( | ) | ( | ) |
| --- | --- | --- | --- | --- | --- |
| ∑ |  | T |  | T |  |
| _ρ | ord ζ · ˆφ_T | γ_ρ − T − | · ˆφ_T | γ_ρ − T − | , |
|  | ρ | N_(all)(T) · k |  | N_(all)(T) · ℓ |  |

and per the remark after our statement of Guinand-Weil it suffices to check that the relevant convolution of

[−N_(all)(T)

two φ_T’s has support in _T

, N_(all)(T)]

_T, which it does.

T ≤ ∑ ( )

**Claim 2.3.** tr W ^(on)

_ρ_∈_(on)_(NTδ)_(([)_(T,)₂_T₎₎ ord_ρ ζ and n₊ W ^(off) ≤ ¹₂ · #|off_N_(Tδ) _(([)_(T,)₂_T₎₎|.

T

Proof of Claim 2.3. For ρ ∈ on_N_(Tδ)_(([)_(T,)₂_T₎₎ one has γ_ρ ∈ R, so

```
                   N_(all)(T)−1 (                )₂           ∫
  ( )                ∑                    T        ≤ N_(all)(T)
tr v_ρ · v^t = ||v_ρ||²₂ = ρ _k₌₀ ˆφ_T γ_ρ − T −             · φ²_T
                                       N_(all)(T) · k   T      R
```

by Claim 2.1 at z = z′ = γ_ρ. Summing gives the trace bound.

For the rest, pair off ρ ∈ off_N_(Tδ)_(([)_(T,)₂_T₎₎ as (ρ, 1 − ρ) via the functional equation. Because γ₁₋_ρ = γ_ρ it follows that v₁₋_ρ = v_ρ (Schwarz reflection), whence the desired hyperbolic plane i.e. v_ρ · v^t_ρ + v_ρ · v^t_ρ. It follows that the relevant quadratic form is a pullback from (1, 1)⊕#|^(pairs)| and the bound follows from comparing signatures.

## 3 Lemmas.

1

**Lemma 3.1.** | tr E_(far)|, ||E_(far)||_(HS) ≪_χ T ₂⁻²^δ.

Proof of Lemma 3.1. Run the same calculation as in Claim 2.3 and apply the Paley-Wiener integration by parts bound and sum (the square-root coming from | Im γ_ρ| < ¹₂ a priori).

**Lemma 3.2.** tr W_T = (1 + o_χ_;_T_(→∞)(1)) · N_(all)(T).

Proof of Lemma 3.2. Again apply Paley-Wiener to control the contribution of k̸ ∈ [0, N_(all)(T) − 1) by ≪_χ √

^T · ^N_(all)⁽^T⁾ · dist (Im ρ, {T, 2T})⁻³ (and similarly for the ≪ T ^δ many ρ with Im ρ within T ^δ of the inter-

T

val endpoints).

(1 ₁ _√

√

**Lemma 3.3.** ||W_T||²_(HS) = ₂ + ₂ cot ¹₂ + o_χ_;_T_(→∞)(1) · N_(all)(T).

Proof of Lemma 3.3. The Hilbert-Schmidt norm is, after completing the relevant k-sum and localizing the relevant τ and τ ′ integrals to [T, 2T), an integral of a kernel formed from a convolution of φ_T with itself against a product of ν_T with itself. ν_T has three terms: π_T, corresponding to the pole of ζ, is irrelevant here. The diagonal terms of the λ_T · λ_T product will contribute to the main term, and for the off-diagonal terms we will use Montgomery-Vaughan-Hilbert. µ · µ also contributes, and this is where we see the shape of the variational problem that ψ solves. All other cross-terms cancel (e.g. because of the cosine oscillation in λ_T).

```
                               (            T ) (                    T )
Let K(τ, τ ′) := ∑ ₀_≤_(k<N)_(all)₍_T₎ _ˆ_φ_T τ − T − _N_(all)₍_T₎ _·_k · ˆφ_T τ ′ − T − _N_(all)₍_T₎ _·_k and α_k := T + ^T _N_(all)₍_T₎ · k.
                      (              )₂
                        N_(all)(T) ∫ _T                     ∫ ∫
```

By definition of E_(far),

_T · _R φ² · ||W_T + E_(far)||²_(HS) = _R dτ _R dτ ′ K(τ, τ ′)² · ν_T(τ) · ν_T(τ ′). We will calculate the right-hand side and then use Lemma 3.1 to remove the E_(far) from the left-hand side. (Note that we expect the main term to be of order T · (log T)⁵.)

First let us execute the Poisson summation \`a la Claim 2.1 and also localize the integrals to [T, 2T]. Throughout the error terms below we freely write log T for ^N^(all)_T⁽^T⁾ (and hence log log T for log ^N^(all)_T⁽^T⁾);

only main terms need the exact ratio. Record once: for real τ, τ ′ one has |K(τ, τ ′)| ≤ ^N^(all)_T⁽^T⁾ · _R φ²_T ≪ log² T

```
|||ˆ ||| ≤
           ∫                    ∫
```

(Cauchy-Schwarz + Claim 2.1 at z = z′ = τ resp. τ ′); φ²_T(s) _R φ²_T ≪ log T; and _|_s_(|≥)_D ds |ˆφ_T(s)| ≪_χ

D )

min log log T, ¹ (integrate the Paley-Wiener min).

)₂ ∫ ₂_T ∫ ₂_T

(N_(all)(T) dτ ′ ˆ

**Claim.** dτ dτ ′ K(τ, τ ′)² · ν_T(τ) · ν_T(τ ′) =

- dτ

φ²_T(τ − τ ′)² · ν_T(τ) · ν_T(τ ′)

T

R

R

T

T

\+ O_χ T · log⁴ T · log log T.

T · ˆ

Proof. On [T, 2T]²: by Claim 2.1, K(τ, τ ′)− ^N^(all)⁽^T⁾ φ²_T(τ −τ ′) = − ∑_(k/)_∈_([0)_(,N)_(all)₍_T₎₎ ˆφ_T(τ −α_k)· ˆφ_T(τ ′−α_k). Hence

```
                                                              ∑                                      || .
               (N_(all)(T) · ˆ           )²||||| ≪ log2 T ·
|||||K(τ, τ ′)² −           φ²_T(τ − τ ′)                              ||ˆφ_T(τ − α_k) · ˆφ_T(τ ′ − α_k)
                     T
                                                           k/∈[0,N_(all)(T))
                                                                                           √
```

Integrate against |ν_T(τ) · ν_T(τ ′)| ≤ T (Chebyshev + Stirling: |µ| ≪ log T, |λ_T| ≪ T, |π_T| ≪ T ⁻¹2 on

|  | (∫ ₂_T | )₂ |  |
| --- | --- | --- | --- |
| [T, 2T]) over [T, 2T]²; the k-th summand factors as | _T | dτ \|ˆφ_T(τ − α_k)\| | . For k /∈ [0, N_(all)(T)) one has |
|  |  |  | ∫ ₂_T |
| α_k /∈ [T, 2T), so \|τ − α_k\| ≥ _N_(all)^T₍_T₎ · dist (k, [0, N_(all)(T))) for all τ ∈ [T, 2T]; hence_T |  |  | dτ \|ˆφ_T(τ − α_k)\| ≪_χ |
| ( log T ) |  |  |  |
| min log log T, . Summing the squares: |  |  |  |

dist (k,[0,N_(all)(T)))

```
            (                       )₂
∑                          log T
       min log log T,                   ≪ log T · log log T.
```

dist (k, · · ·)

k/∈[0,N_(all)(T))

So this piece is ≪_χ T · log³ T · log log T.

Off [T, 2T]²: by symmetry ≤ 2 _τ_∈_R

Pull one |K| ≪ log² T out: K(τ, τ ′)² ≪ log² T ·

τ ′ /∈[T,2T].

₀_≤_(k\<N)_(all)₍_T₎ |ˆφ_T(τ − α_k) · ˆφ_T(τ ′ − α_k)|. Factor the double integral:

```
                     (∫                        ) (∫                                )
              ∑
≪ log² T · ₀_≤_(k<N)_(all)₍_T₎ _R dτ |ˆφ_T(τ − α_k)| · |ν_T| · _R_\_[_(T,)₂_T_] dτ ′ ||ˆφ_T(τ ′ − α_k)|| · |ν_T| .
```

√ ∫

The first factor: |ν_T| ≪ T on |τ| ≤ T ², so ≤ T · _R |ˆφ_T| ≪ T ·log log T (the |τ| > T ² tail is negligible via the

| \|τ\|⁻² decay). The second factor: α_k ∈ [T, 2T), so for τ ′ /∈ [T, 2T] one has \|τ ′−α_k\| ≥ | ^T _N_(all)₍_T₎ ·min(k, N_(all)(T)−k); |
| --- | --- |
| ( log T ) √ |  |
| hence ≪ T · min log log T, . Summing: |  |

```
               min(k,N_(all)(T)−k)
               (                               )
   ∑                              log T
           min log log T,                         ≪ log T · log N_(all)(T) ≪ log² T.
                           min(k, N_(all)(T) − k)
0≤k<N_(all)(T)
            √               √
```

So this piece is ≪_χ log² T · T · log log T · T · log² T = T · log⁴ T · log log T.

Now let us split ν_T · ν_T = (µ + λ_T + π_T)². In each piece the error is at least one log T below the main term ≍ T · log³ T.

( )₂

∫ ₂_T ∫ ₂_T

N_(all)(T) ∫

dτ ′ ˆ

**Claim.** dτ

```
      _T φ²_T(τ − τ ′)² · µ(τ) · µ(τ ′) = T · _T · _R φ⁴_T + O_χ T · log² T .
T
```

1

Proof. Write µ(τ) = ^N^(all)⁽^T⁾ + O(1) on [T, 2T] (Stirling: µ(τ) = ₂_π log ^τ₂_π + O(τ −¹); and ^N^(all)⁽^T⁾ is the average

| T |  |  | T |
| --- | --- | --- | --- |
| of µ over [T, 2T] up to O(^(log)^T |  | _T ) by Riemann-von Mangoldt) and µ(τ) − µ(τ ′) ≪ \|^τ⁻_T^τ ′\| (since µ′ ≪\|τ\|⁻¹). |  |
|  | ∫ ₂_T | ∫ | ∫ |
| Freeze µ(τ ′) → µ(τ): cost ≪ | dτ \|µ(τ)\| · ¹ _T · | _R ds ˆ φ²_T(s)² · \|s\| ≪ log T · log log T (via | _R ds ˆ |

```
                                                                   φ²_T(s)² · |s| ≪_χ
T
                  ∫ ₂_T          ∫
```

log log T). Extend τ ′ ∈ [T, 2T] → τ ′ ∈ R: cost ≪_T dτ µ(τ)² ·

φ²_T(s)² ≪_χ log² T ·(log T)²/³.

|s|≥dist (τ,{T,2T}) ds ˆ

( )₂

∫ ₂_T

Then _R ds ˆ

φ²_T(s)² = _R φ⁴_T (Plancherel), and µ² = T · _T ^N_(all)⁽^T⁾ + O(N_(all)(T)) (from µ = ^N^(all)⁽^T⁾ + O(1)

T

T

squared).

∫ ₂_T ∫ ₂_T dτ ′ ˆ

**Claim.** dτ

```
       _T φ²_T(τ − τ ′)² · λ_T(τ) · λ_T(τ ′) = 2T · ₀ ∫ ^N_(all)⁽^T⁾^(/T) dy y · φ²_T ∗ φ² (y) + O_χ T · log² T . T
T
                                ∫                                                            √
                                                ˆ
```

| Proof. Extend τ ′ → R: cost ≪\|λ_T\|²_∞ · φ²_T(τ − τ ′)² ≪_χ T · (log T)²/³ (via \|λ_T\| ≪ τ∈[T,2T],τ ′ /∈[T,2T] | T and |
| --- | --- |
| ∫ ∫ _T ∫ |  |
| ˆ |  |
| φ²_T(τ − τ ′)² = ₀ dD _\|_s_(\|≥)_D ds ˆ φ²_T(s)² ≪_χ (log T)²/³). |  |
| τ∈[T,2T],τ ′ /∈[T,2T] |  |
| ( T ) ∫ |  |

Inner integral. Since _R ds ˆ

φ²_T(s)² · e(sy) = φ²_T ∗ φ² (y) and ˆ

φ²_T is even,

```
∫                                                        )
                              ∑   Λ(m) (         ) (log m
   dτ ′ ˆ
 _R φ²_T(τ − τ ′)² · λ_T(τ ′) = − 1 √m · φ²_T ∗ φ²_T       · cos (τ log m) .
                            π _m                     2π
```

Multiply by λ_T(τ) and integrate over τ ∈ [T, 2T]; write cos A · cos B = ¹₂ (cos (A + B) + cos (A − B)) with A := τ log n, B := τ log m.

∫ ₂_T

_T ∑ Λ(n)²

Diagonal n = m. dτ cos²(τ log n) = ^T₂ + O _(log)_n

¹, so this piece is

₂_π² _n · φ²_T ∗ φ²_T ₂_π log n +

T n

T )

O_χ(log² T). Partial summation: with A(t) := ∑ ^(Λ()ⁿ⁾² = ¹₂ log² t + O(log t) and g(y) := φ²_T ∗ φ² (y) (so

[−N_(all)(T), N_(all)(T)] n≤t n

| supp g ⊆ _T _T | and \|\|g′\|\|_∞ ≤\|\|(φ²_T)′\|\|₁ ≪_χ 1), |
| --- | --- |
| ) | _∫ _N_(all)₍_T₎_(/T) (1 ) |
| ∑ Λ(n)² (log n |  |
| · g = − _n n 2π 0 | dy 2(2πy)² + O(2πy) · g′(y) = 4π² ₀ ∫ ^N_(all)⁽^T⁾^(/T) dy y · g(y) + O_χ(log² T) |
|  | ( ) |
| (the boundary term A(T) · g | ^(log)^T = 0 since ^(log)^T ₂_π > ^N_(all)⁽^T⁾; then integrate by parts once more). Times^T ₂_π2 : 2π T |
| 2T ∫ ^N_(all)⁽^T⁾^(/T) dy y · g(y) + O_χ(T · log² T). |  |
| 0 | ( ) |
| ∫ ₂_T | ( m) (n/m)²^(iT) −(n/m)^(iT) |
| Off-diagonal n̸ = m. | dτ cos τ log ⁿ = Im _(log ()_(n/m)₎ . Set x_n := ^(Λ()ⁿ⁾ √_n · n^(iT) and x′_n := x_n · |

T x_n·x′_m

g ^(log)ⁿ (respectively n²^(iT)): the sum is Im ∑ _(log)_n₋_(log)_m, and Montgomery-Vaughan with y_n := log n, σ_n > _n₊₁¹ gives (in bilinear form: the theorem reads −CD ≤ iH ≤ CD, so ||D⁻¹2 · iH · D⁻¹2 ||_(op) ≤ C) |· · · | ≪ _n_≤_T Λ(n)²)¹² · ||g||_∞ · _m_≤_T Λ(m)²)¹² ≪ T · log² T.

2π n̸=m

||| ≤ 2

(∑ ) (∑ √m

Λ(m))

∫ ₂_T

Λ(n)

The cos (A + B)-half.

_T dτ cos(τ log nm) _(log 4); so this is ≪ log T · _n

√n · _m

≪ T · log T.

T )

∫ ₂_T ∫ ₂_T dτ ′ ˆ

**Claim.** dτ

```
       _T φ²_T(τ − τ ′)² · 2µλ_T + 2µπ_T + 2λ_Tπ_T + π² ≪_χ T · log T.
T
                                                          ∫ ₂_T ∫ ₂_T               ∫
                                                                   ˆ
```

Proof. The three terms with π_T: bound |π_T| ≪ T ⁻¹2 on [T, 2T] and _T

```
 _T φ²_T(τ −τ ′)² ≤ T · _R φ⁴_T ≪ T ·log T;
√
```

then |µπ_T| ≪ T ⁻¹2 log T, |λ_Tπ_T| ≪ 1, |π²_T| ≪ T −¹ give respectively ≪ T log² T, ≪ T log T, ≪ log T.

The 2µλ_T term: extend τ ′ → R (cost ≪ log T · T · (log T)²/³), then use the inner-integral formula from the previous Claim:

∫ ₂_T

− 1 ∑ Λ(m) (log m

2 dτ µ(τ) ·

√m · g

- cos (τ log m).

π _m

2π

T

]₂_T

∫ ₂_T

∫ ₂_T

µ(τ) sin (τ log m) dτ µ′(τ) sin (···)

Integrate by parts once in τ: dτ µ(τ) · cos(τ log m) =

```
                                            _T − T          _(log)_m ≪ log T
T                                  log m                                log m
                                                                  √
                                                   1
```

(boundary ≪ ^(log)^T _(log)_m; integral ≪ ¹ _(log)_m via µ′ ≪ T −¹). Then ∑ ^(Λ()^m⁾ _p_≤_T √_p + O(1) ≪ ^T _(log)_T; times

```
               m √m·log m = ∑
√ √
```

||g||_∞ ≪ log T and the ^(log)^T _(log)_m: total ≪ log² T · ^T

```
                                 _(log)_T _≪ T · log T.
( )₂                                           (            )
 N_(all)(T) ∫                   (       )                 _√ · N_(all)(T) (∫ )2 + O_χ ( )
```

### Claim.

_T · _R φ⁴_T + 2 ₀ ∫ ^N_(all)⁽^T⁾^(/T) dy y · φ²_T ∗ φ² _T (y) = ¹ ¹

₂ + √₂ cot ¹

₂ _T · _R φ²_T log² T.

∫ 1₂₋¹₂

Proof. Since ψ′′+2ψ = 0 on −¹₂, ¹, the map u �→ ψ(u)+ dv |u−v|·ψ(v) has vanishing second derivative there (differentiate under the integral:_(du)₂^d² dv |u − v| · ψ(v) = 2ψ(u)), hence is affine, hence (being even)

2

√

∫ 1₂

∫ 1₂

1

√ √

√

√

constant on −¹₂, ¹. Its value at u = 0 is ψ(0) + 2 ₀ dv v · ψ(v) = cos ¹₂ + ₂ sin ¹₂; and ψ = 2 sin ¹₂;

2

−¹₂

the ratio is ¹ √₂ cot ¹

₂ + ¹

√₂. Integrate the constant against ψ over −¹₂, ¹:

2

(∫ )₂

(1

1

∫ 1₂

∫ 1

₂ ∫ 1₂

2

√ √

₋¹ ψ² + du dv |u − v| · ψ(u) · ψ(v) = 2 + 12 cot 1 · ₋¹₂ ψ;

2

−¹₂

−¹₂

2

∫ ₁

the double integral equals 2 ₀ dw w · (ψ ∗ ψ)(w) (substitute w = u − v, use ψ even).

xT

Rescale: φ²_T(x) and ψ _N_(all)₍_T₎ differ only on the two transition intervals of total length O_χ(1),

```
 · 1|x|≤^N^(all()^T⁾
          2T
∫    _T ₌ _N_(all)₍_T₎ ∫ 1₂₋¹₂              ∫    _T ₌ _N_(all)₍_T₎ ∫ 1₂₋¹₂
```

on which both are ≤ 1. Hence _R φ²

_T · ψ + O_χ(1) and _R φ⁴

_T · ψ² + O_χ(1); and ( )₃

T )

φ²_T ∗ φ² (y) = ^N^(all)⁽^T⁾ · (ψ ∗ ψ) _N_(all)₍_T₎ ^(yT) + O_χ(1) uniformly, so ₀

∫ ^N_(all)⁽^T⁾^(/T) dy y · (φ²_T ∗ φ²

_T)(y) = ^N_(all)⁽^T⁾ ·

T

T

∫ ₁

₀ dw w · (ψ ∗ ψ)(w) + O_χ log² T. Substitute.

Assemble: the µµ and λ_Tλ_T main terms sum to T times the left side of the last Claim, so

(1

(∫ )₂

∫ ₂_T ∫ ₂_T dτ ′ ˆ

√ √

dτ

φ²_T(τ − τ ′)² · ν_T · ν_T = 2 + 12 cot 1 · N_(all)(T) · φ² + O_χ T · log² T.

T

2

T

T

R

( )₂

Multiply by ^N_(all)⁽^T⁾, add the first Claim’s error O_χ T · log⁴ T · log log T, and divide through by

T

)₂

(1 ₁

√ )

N_(all)(T) ∫ _T

√

_T · _R φ² ≍ log⁴ T: this gives ||W_T + E_(far)||²_(HS) = ₂ + ₂ cot ¹ · N_(all)(T) + O_χ (T · log log T).

2

1

Finally || ||W_T||²_(HS) −||W_T + E_(far)||² || ≤ 2·||W_T +E_(far)||_(HS) ·||E_(far)||_(HS) +||E_(far)||²_(HS) ≪ N_(all)(T)·T 2 ⁻²^δ by Lemma

HS

3.1.

**Lemma 3.4.** Let A and B be Hermitian forms on Cⁿ with A positive semidefinite. Then:

rank A ≥ 2 · tr A + 4 · tr B − 4n₊(B) −||A + B||²_(HS).

Proof of Lemma 3.4. Write r := rank A and F(A, B) := rank A − 2 · tr A − 4 · tr B + 4n₊(B) + ||A + B||²_(HS). The minima of U → R via U �→ F(A, U · B · U†) =: F(A, B_U) satisfy tr (A · [B_U, H]) = 0 = tr ([A, B_U] · H) for all Hermitian H, whence at a minimum [A, B_U] = 0. But then for the purpose of the inequality we may assume without loss of generality that A and B are diagonal, with eigenvalues a₁ ≥· · · ≥ a_n ≥ 0 (so a_i = 0 for i > r) and b₁,..., b_n. Then with x_i := a_i + b_i,

```
              n       n
             ∑ ∑                                      ∑
||A + B||²_(HS) = x²_i ≥ 2a_i + 4b_i − c_i = 2 tr A + 4 tr B − c_i,
             i=1     i=1                               i
```

where c_i = 1, 0, 4 according as i ≤ r, b_i ≤ 0; i > r, b_i ≤ 0; b_i > 0 (via (x_i − 1)², x²_i, (x_i − 2)² ≥ 0 and −2b_i, −4b_i, 2a_i ≥ 0 respectively); and ∑ⁿ_i₌₁ c_i ≤ r + 4 · #|{i: b_i > 0}| = r + 4 n₊(B). Rearranging we conclude.
