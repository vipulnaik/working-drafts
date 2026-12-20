# Geometric tensor functionals: a plain-language explainer

Human note by Vipul Naik: I discussed OpenAI's arithmetic tensor geometry framework with Claude (Opus 5.5) in a chat about another topic. We took a bit of a detour to cover this in more detail. At the end, I asked Claude to output an explainer covering the ideas in our conversation. Treat this as minutes from a chalkboard exploration. It does not meet the standards of exposition I would normally publish under my own name, but it passes the basic test of delivering more value than it costs to read, so I'm making it available.

Document from Claude follows.

*Informal notes from a conversation, December 2026. Not for wide circulation. Based on the introductions of OpenAI's "Arithmetic tensor geometry" (11 Dec 2026), its ERH and matrix-multiplication companions, and the directory descriptions of Alpöge's Lean development. We did not read the proofs. Statements marked (ours) are our own derivations and have not been checked against the papers.*

---

## 0. Why this note exists

The papers describe their core lemma in a borrowed vocabulary: legs placed at points of the plane, wires, GHZ tensors, wire cost. Those metaphors confused more than they helped. Below is the same content stated directly, with careful attention to **what is fixed, what varies, and over what**.

---

## 1. The objects, with their types

| symbol | what it is | fixed or varying |
|---|---|---|
| k | the number of **legs** (tensor factors) | fixed for a given problem |
| V₁, …, V_k | finite-dimensional complex vector spaces, one per leg | vary freely: F must handle every choice |
| T ∈ V₁ ⊗ ⋯ ⊗ V_k | a **tensor**: the input to F | varies |
| I ⊆ {1, …, k} | a nonempty subset of **legs** (labels, not spaces) | ranges over all 2^k − 1 subsets |
| Δ : {nonempty subsets of legs} → ℝ≥0 | a **set function on legs**; sees no dimensions | fixed data, chosen before looking for F |
| d | a positive integer, the number of values an index runs over | ranges over 1, 2, 3, … |
| D_I(d) | a specific test tensor, defined below | one for each pair (I, d) |
| F : {all k-leg tensors of every format} → ℝ ∪ {−∞} | the functional being sought | the unknown |

**Two levels.** Δ lives at the level of leg labels. F lives at the level of actual tensors, of any dimensions. Δ never sees dimensions, and the dimensions are part of each input tensor, not parameters of F.

### The test tensors

For a set of legs I and an integer d,

> D_I(d) = Σ_{j=1}^{d} (e_j on every leg in I) ⊗ (a fixed unit vector on every leg outside I).

So it is one index j, shared by all the legs in I. It needs dim Vᵢ ≥ d for i ∈ I; legs outside I can be one-dimensional.

- |I| = 1: a single nonzero vector on one leg. Up to the operations below, it is a simple tensor.
- |I| = 2: an identity matrix between two legs. *(This is the papers' **wire**.)*
- |I| = k: the **unit tensor** ⟨d⟩ = Σⱼ eⱼ ⊗ ⋯ ⊗ eⱼ, the one that defines tensor rank. *(For |I| ≥ 3, this is the papers' **GHZ tensor** or **shared index**.)*

### The three operations

1. **Restriction.** Say T ≥ S if S = (A₁ ⊗ ⋯ ⊗ A_k) T for some linear maps Aᵢ : Vᵢ → Wᵢ. The Wᵢ are just target spaces, of any size. Each map acts on its own leg; this is "local processing with no communication". It keeps the same k legs; only the spaces change. Δ does not see it.
2. **Tensor product ⊗, leg by leg.** S ⊗ S′ has leg spaces (S₁ ⊗ S′₁, …, S_k ⊗ S′_k). Still k legs, and dimensions multiply.
3. **Direct sum ⊕, leg by leg**, with disjoint blocks on every leg. Dimensions add.

---

## 2. The problem

**Given** k and Δ, **find** F on all k-leg tensors such that:

- **(monotone)** T ≥ S implies F(S) ≤ F(T);
- **(multiplicative)** F(S ⊗ T) = F(S) + F(T);
- **(additive on direct sums)** writing F = Δ(all legs) · log φ when Δ(all legs) > 0, we need φ(S ⊕ T) = φ(S) + φ(T). So φ behaves like a rank: it is a homomorphism of the semiring (tensors, ⊕, ⊗) that respects restriction, a "spectral point" in Strassen's sense;
- **(normalised)** F(D_I(d)) = Δ(I) · log d for every I and d. On the diagonal family the values are prescribed, and log d appears only because D_I(d) ⊗ D_I(e) = D_I(de).

F is **not linear** in the tensor's entries and ignores nonzero scalar multiples. On D_I(d) we get φ = d^{Δ(I)/Δ(all)}, which is a fractional power of d when I is a proper subset. On general tensors there is no closed form; known examples are defined by optimisations.

**How it is used.** rank(T) ≤ r exactly when ⟨r⟩ ≥ T, so monotonicity gives

> rank(T) ≤ r ⟹ F(T) ≤ Δ(all) · log r.

A large F(T) forces large rank. More generally, F rules out any transformation T → S with F(S) > F(T).

### Necessary conditions on Δ ("admissible")

These follow from the axioms alone:
- **Zero on singletons.** D_{i}(d) is equivalent to a simple tensor.
- **Monotone.** J ⊆ I implies Δ(J) ≤ Δ(I): restrict the extra legs to a single vector.
- **Subadditive on overlapping sets.** If I ∩ J ≠ ∅ then Δ(I ∪ J) ≤ Δ(I) + Δ(J): from D_I(d) ⊗ D_J(d), project e_a ⊗ e_b to δ_{ab} e_a on a shared leg.

### "Geometric" Δ

Choose points x₁, …, x_k in the plane, or in any Euclidean space, and set

> Δ(I) = half the perimeter of the convex hull of {xᵢ : i ∈ I}.

A segment's half-perimeter is its length, and a point's is 0. This is one uniform recipe for every finite point set. **The papers' theorem: every geometric Δ has a valid F.** It is proved as a compatible family across all finite point sets at once; adding or deleting a trivial leg doesn't change values. The plane is only a convenient way to produce good set functions Δ. The real question is which Δ admit an F.

---

## 3. Small cases

### k = 1

Tensors are vectors. Restriction can send any nonzero vector to any other, so the only two classes are zero and nonzero. Δ({1}) = 0 is forced, because ⟨r⟩ is just a nonzero vector, equivalent to ⟨1⟩, and log 1 = 0. So

> F(v) = 0 for v ≠ 0, and F(0) = −∞.

The same holds for any legs placed at a single point, since they are grouped.

### k = 2

Tensors are matrices, and restriction is M ↦ A M Bᵀ. The admissible Δ are Δ(singletons) = 0 and Δ({1,2}) = ℓ ≥ 0, and **every one is geometric**: two points at distance ℓ. The answer is

> F(M) = ℓ · log rank(M), i.e. φ = rank.

It is **unique**: every rank-r matrix is equivalent to I_r, so φ(M) = φ(I_r) = r is forced. The four properties are the familiar facts about rank. ℓ = 0 reduces to k = 1.

### k = 3: admissible versus geometric

Write a, b, c for the three pair values and t = Δ({1,2,3}).

- **Admissible:** max(a, b, c) ≤ t ≤ min(a+b, b+c, a+c). The triangle inequality on (a, b, c) follows from this.
- **Geometric:** t = (a + b + c)/2 exactly. That is one equation, a codimension-one slice of the admissible region.
- **A further necessary condition (ours).** Strassen showed that the asymptotic subrank of n × n matrix multiplication is n², and his duality theorem then forces every spectral point to satisfy **t ≤ (a + b + c)/2**. So every realisable Δ lies at or below the geometric slice, and the geometric Δ form the top boundary.

#### Collinear points (order 1, 2, 3; gaps g₁, g₂; G = g₁ + g₂)

Here Δ({1,2}) = g₁, Δ({2,3}) = g₂, and Δ({1,3}) = Δ(all) = G.

- **The naive candidate fails.** F = g₁ log R_{1|23} + g₂ log R_{12|3}, a weighted sum of ranks across the two cuts (flattening ranks), gets the diagonals right and is monotone and multiplicative. But it is only *super*additive on ⊕ (by Hölder), so it is not a spectral point.
- **The genuine F** is a **quantum functional** (Christandl–Vrana–Zuiddam), equivalently a **Strassen support functional** (shown to coincide, arXiv:2601.21553), with weights θ = (g₁, 0, g₂)/G. The middle point gets weight zero.
- **If one gap is 0,** two points coincide and the case reduces to k = 2: rank across a split, which is elementary. With both gaps positive, the case is already non-elementary.

#### Non-collinear points (sides d_ij, half-perimeter s)

The matching functional has θ_k ∝ s − d_ij, where {i, j} is the pair not containing k. **These are the incircle tangent lengths**; they are positive exactly when the triangle is non-degenerate.
- **Formula.** The support functional is a min over bases of a max over distributions P on the support of 2^{Σ θᵢ H(Pᵢ)}, with H the entropy of the marginals. That much is concrete, and monotonicity and multiplicativity come from entropy arguments.
- **Full spectral-point status** for all complex tensors needs moment-polytope machinery.
- **No triangle is easier than another.** All interior θ are handled uniformly; the equilateral case, θ = (1/3, 1/3, 1/3), is just the most symmetric.

**Caveat:** for k = 3 we have checked only that the diagonal values match the known quantum functionals. Whether the papers' functionals coincide with them on all tensors is plausible but unverified.

### k ≥ 4: where it is new

Quantum-functional Δs are modular above singletons, Δ(I) = Σ_{i∈I} θᵢ, and convex-hull half-perimeters are not. For the unit square, adjacent pairs give 1 and diagonals √2, and no θ reproduces that. So the geometric family leaves the previously known spectral points at k ≥ 4. The papers' other ingredients are the compatibility across all point sets and the arithmetic robustness of §6.

---

## 4. Matrix multiplication in this language

Take spaces V₁, V₂, V₃ of dimensions n₁, n₂, n₃. The three **legs** are the three matrix slots A, B, C. Using the trace form tr(ABC), the leg spaces are

> A: V₁ ⊗ V₂*, B: V₂ ⊗ V₃*, C: V₃ ⊗ V₁*.

**T is a product of three wires.** Let
- W₁ = D_{CA}(n₁), the identity on V₁ between C and A;
- W₂ = D_{AB}(n₂), the identity on V₂ between A and B;
- W₃ = D_{BC}(n₃), the identity on V₃ between B and C.

Here d = dim Vₘ. Each D_I(n) is identified with id_{Vₘ} by choosing a basis and its dual basis. The leg-by-leg product W₁ ⊗ W₂ ⊗ W₃ assembles exactly the three leg spaces above, and the tensor itself is id_{V₁} ⊗ id_{V₂} ⊗ id_{V₃} = T. **The component spaces Vₘ are the leg factors contributed by each wire.** F doesn't see the internal structure of a leg; the factorisation is how we recognise T as a ⊗-product.

So, by multiplicativity,

> F(T) = Δ({C,A}) log n₁ + Δ({A,B}) log n₂ + Δ({B,C}) log n₃.

**Triangle placements give nothing new.** With a + b + c = 2t for any triangle, the rank bound reads

> log r ≥ 2 · Σₘ wₘ log nₘ, with wₘ = (side for Vₘ)/perimeter, each wₘ ≤ 1/2.

- Square matrices: r ≥ n² for every triangle. That is the trivial bound ω ≥ 2.
- Rectangular matrices: the best choice is degenerate (collinear), weights (1/2, 1/2, 0), giving the product of the two largest dimensions. That is the classical flattening bound, max(ab, bc, ca).

**The bridge to ω (ours).** By Strassen duality the asymptotic rank of ⟨n,n,n⟩ is n^{max over spectral points of (a+b+c)/t}. Combined with §3:

> **At k = 3, every realised Δ is geometric (on the diagonal family) if and only if ω = 2.**

If OpenAI's ω = 9/4 holds, there are spectral points strictly below the geometric slice, with a + b + c up to (9/4)·t. The exponent of matrix multiplication measures exactly how far realisable Δs fall below the half-perimeter.

**Where 9/4 actually comes from** (OpenAI, 24 Nov 2026). Not from placing three legs cleverly. The argument is that a faster algorithm would compress large trivalent tensor networks enough to make a test cheaper than it can be: deciding whether each of several word lists has all its entries distinct. The planar costs, including a "tripod" configuration of three unit arms meeting at a point, enter through companion papers on routing in such networks. There placement has real freedom, because there are many vertices.

---

## 5. Optional dictionary: the quantum-information reading

This explains the papers' vocabulary; the authors use "GHZ" and cite Christandl–Vrana.

| math | quantum reading |
|---|---|
| tensor on k legs | pure state of k parties |
| D_I(d), \|I\| = 2 | Bell (EPR) pair of dimension d: a "wire" |
| D_I(d), \|I\| ≥ 3 | GHZ state shared by the parties in I |
| restriction | local operations (SLOCC) |
| log d | number of qubits |
| rank across a split | bipartite entanglement (Schmidt rank) |
| spectral point | an entanglement monotone that is additive and multiplicative |
| placement and Δ | labs in space, with entanglement priced by distribution distance |

Matrix multiplication is three parties sharing pairwise Bell pairs, and a rank-r algorithm converts one GHZ state of size r into those Bell pairs by local operations. The genuinely non-quantum ingredients are the Euclidean pricing rule and §6.

---

## 6. The arithmetic part, briefly

The robust form (Theorem 1.1 of *Arithmetic tensor geometry*) says the bound survives approximation by tensors with an error small in Euclidean norm **and** an error divisible by a large power of 2, simultaneously. That lets the bound pass through field traces, where archimedean and p-adic information interact. Tensors then encode Stepanov-style auxiliary objects, and the functional prevents faking high multiplicity cheaply. That is the route to ERH and abc. The robust statement is technical, and its significance is only visible in those applications.

---

## 7. What stays hard to "see"

- **The formula is guessable.** By Cauchy–Crofton, half-perimeter equals the width averaged over directions; projecting onto lines gives cut costs. So averaging cut arguments over directions predicts the diagonal values. But that average (a geometric mean of cut ranks) is not additive on ⊕, and it cannot beat cuts.
- **The content is existence.** The theorem says a genuine spectral point with these diagonal values exists, and that it is much smaller than the naive average on tensors like the little Coppersmith–Winograd tensor. There, every cut rank is d, yet φ is about d^{2/3} rather than d. Existence is a construction, not an element-wise computation.
- **The likely open question underneath:** which set functions Δ, beyond geometric ones and cut functions, admit an F, per configuration or as compatible families? At k = 3 the answer below the geometric slice is tied to ω, as in §4.

*Sources:* OpenAI, *Arithmetic tensor geometry*, *The extended Riemann hypothesis for Dedekind zeta functions*, and *The matrix multiplication exponent is nine fourths* (github.com/openai/math, preprints, November–December 2026); Christandl–Vrana–Zuiddam, *Universal points in the asymptotic spectrum of tensors* (arXiv:1709.07851); *Strassen's support functionals coincide with the quantum functionals* (arXiv:2601.21553).
