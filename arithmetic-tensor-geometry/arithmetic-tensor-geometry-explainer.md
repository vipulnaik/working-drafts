# Geometric tensor functionals: a plain-language explainer

Human note by Vipul Naik: I discussed OpenAI's arithmetic tensor geometry framework with Claude (Opus 5.5) in a chat about another topic. We took a bit of a detour to cover this in more detail. At the end, I asked Claude to output an explainer covering the ideas in our conversation. Subsequent conversations with Claude (Opus 5.6 and Opus 5.5 after a forced downgrade) led to corrections and expansion. Treat this as minutes from a chalkboard exploration. The document does not meet the standards of exposition I would normally publish under my own name, but it passes the basic test of delivering more value than it costs to read, so I'm making it available.

Document from Claude follows.

*Informal notes from a conversation, December 2026. Not for wide circulation. Based on the introductions of OpenAI's "Arithmetic tensor geometry" (11 Dec 2026), its ERH and matrix-multiplication companions, and the directory descriptions of Alpöge's Lean development. Revised 27 December 2026 by Claude (Opus 5.6) after checking against the introductions and selected statements of "Arithmetic tensor geometry", "Euclidean geometry in the asymptotic spectrum of tensors" and "The matrix multiplication exponent is nine fourths". Revised again the same day to add §8, after reading the introductions and main statements of the 9/4, ERH and sunflower papers, plus targeted passages of the Vojta and BSD papers. Revised a third time the same day to add §9 and to rewrite §8 after reading the relevant definitions in the sunflower, ERH and 9/4 papers. Revised on 30 December 2026 to add §7.1, the account of Alpöge's Definition and the gln catalogue in §9.3, and §9.5. Revised on 2 January 2027 to add §8.5 and the family 389 material in §9.3–9.4, after reading the abc paper's main theorem, the abstracts of the synthetic arithmetic cohomology papers, and the statements and directory descriptions of the Alpöge–anonymous–Claude Lean edition. The main proofs have not been checked. Statements marked (ours) are our own derivations.*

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

F is **not linear** in the tensor's entries and ignores nonzero scalar multiples. On D_I(d) we get φ = d^{Δ(I)/Δ(all)}, which is a fractional power of d when I is a proper subset. On general tensors there is usually no closed form: apart from flattening ranks (matrix ranks across a split of the legs), the known explicit examples are defined by optimisations.

**How it is used.** F rules out any transformation T → S with F(S) > F(T). There are two ways to exploit this.

*Large F(T) forces large rank.* rank(T) ≤ r exactly when ⟨r⟩ ≥ T, so monotonicity gives

> rank(T) ≤ r ⟹ F(T) ≤ Δ(all) · log r.

This is the familiar use, but it is not where geometric F is strong. For the k = 3 quantum functionals of §3, φ(T) never exceeds the largest flattening rank, so the resulting rank bound is never better than the elementary one.

*Small F(T) limits what T can produce.* This is the important use. If a tensor is a sum of m terms T₁, …, T_m, it is a restriction of T₁ ⊕ ⋯ ⊕ T_m, so additivity gives

> F(T₁ + ⋯ + T_m) ≤ maxᵢ F(Tᵢ) + Δ(all) · log m.

A sum of a few cheap terms is therefore still cheap, and cannot equal an expensive target. The arithmetic applications need exactly this "maximum plus a small error" rule. An average of log cut ranks does not satisfy it, which is why a genuine spectral point is needed (§7).

### Necessary conditions on Δ ("admissible")

These follow from the axioms alone:
- **Zero on singletons.** D_{i}(d) is equivalent to a simple tensor.
- **Monotone.** J ⊆ I implies Δ(J) ≤ Δ(I): restrict the extra legs to a single vector.
- **Subadditive on overlapping sets.** If I ∩ J ≠ ∅ then Δ(I ∪ J) ≤ Δ(I) + Δ(J): from D_I(d) ⊗ D_J(d), project e_a ⊗ e_b to δ_{ab} e_a on a shared leg.

**These Δ have a name.** A set function on finite sets that vanishes on singletons and satisfies Δ(A ∪ C) ≤ Δ(A ∪ B) + Δ(B ∪ C) whenever B is nonempty is a *diversity*, in the sense of Bryant and Tupper. Diversities generalise metrics from pairs to finite sets, and there is a substantial literature on them. The three conditions above imply this inequality: apply subadditivity to the overlapping sets A ∪ B and B ∪ C, then use monotonicity. So every admissible Δ is a (pseudo-)diversity, and "which Δ admit an F?" asks which diversities come from spectral points. Bryant and Tupper have reportedly reformulated parts of the G paper in these terms, as "spectral diversities"; we have not read that work.

These are not sufficient. Two further necessary conditions, proved in the papers:
- **Three legs.** Δ({1,2,3}) ≤ (Δ({1,2}) + Δ({2,3}) + Δ({1,3}))/2. See §3.
- **Four legs (nonpositive curvature).** Write d(i, j) = Δ({i, j}). For any four legs A, B, C, D, d(A,C)² + d(B,D)² ≤ d(A,B)² + d(B,C)² + d(C,D)² + d(D,A)². For example, cut a square along its two midlines and add the two cut functions. Sides get 1 and diagonals get 2, so 8 ≤ 4 fails and no F exists.

### "Geometric" Δ

Choose points x₁, …, x_k in the plane and set

> Δ(I) = half the perimeter of the convex hull of {xᵢ : i ∈ I}.

A segment's half-perimeter is its length, and a point's is 0. In a Euclidean space of any dimension, replace half-perimeter by the **mean width** of the convex hull, normalised so that a segment gets its length; in the plane the two agree.

(As §8 explains, this framing fits the arithmetic and sunflower papers well, but not the 9/4 proof.)

This is one uniform recipe for every finite point set. **The papers' theorem: every geometric Δ has a valid F.** (It is Theorem 1.1 of *Euclidean geometry in the asymptotic spectrum of tensors*, and holds over every field and in every dimension.) It is proved as a compatible family across all finite point sets at once; adding or deleting a trivial leg doesn't change values. Moreover, a compatible family on a whole Euclidean space that gives each two-point set its length is forced to give the mean width on larger sets. The plane is only a convenient way to produce good set functions Δ. The real question is which Δ admit an F.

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
- **A further necessary condition.** Every realisable Δ satisfies **t ≤ (a + b + c)/2**. Three wires of size n, one per pair of legs (that is, n × n matrix multiplication), restrict to a unit tensor of size n^{2−o(1)}. Monotonicity gives (2 − o(1)) · t ≤ a + b + c. This goes back to Strassen, and is a lemma in the papers. So every realisable Δ lies at or below the geometric slice, and the geometric Δ form the top boundary.
- **A lower bound on t.** Define a₁, a₂, a₃ ≥ 0 by d(i, j) = aᵢ + aⱼ (the tangent lengths below). The nine-fourths paper proves t ≥ (a₁ + a₂ + a₃) − 1/(1/a₁ + 1/a₂ + 1/a₃), where the last term is 0 if some aᵢ = 0. At a₁ = a₂ = a₃ = 1 this says t ≥ 8/3, against the geometric value 3. We do not know whether these conditions together are sufficient.

#### Collinear points (order 1, 2, 3; gaps g₁, g₂; G = g₁ + g₂)

Here Δ({1,2}) = g₁, Δ({2,3}) = g₂, and Δ({1,3}) = Δ(all) = G.

- **The naive candidate fails.** F = g₁ log R_{1|23} + g₂ log R_{12|3}, a weighted sum of ranks across the two cuts (flattening ranks), gets the diagonals right and is monotone and multiplicative. But it is only *super*additive on ⊕ (by Hölder), so it is not a spectral point.
- **The genuine F** is a **quantum functional** (Christandl–Vrana–Zuiddam), equivalently a **Strassen support functional** (shown to coincide, arXiv:2601.21553), with weights θ = (g₁, 0, g₂)/G. The middle point gets weight zero.
- **If one gap is 0,** two points coincide and the case reduces to k = 2: rank across a split, which is elementary. With both gaps positive, the case is already non-elementary.

#### Non-collinear points (sides d_ij, half-perimeter s)

The matching functional has θ_k ∝ s − d_ij, where {i, j} is the pair not containing k. **These are the incircle tangent lengths**; they are positive exactly when the triangle is non-degenerate.
- **Formula.** The support functional is a min over bases of a max over distributions P on the support of 2^{Σ θᵢ H(Pᵢ)}, with H the entropy of the marginals. That much is concrete. Monotonicity, additivity on ⊕ and *sub*multiplicativity, φ(S ⊗ T) ≤ φ(S)φ(T), have elementary proofs.
- **Full spectral-point status** for all complex tensors is much harder. The missing half of multiplicativity was open from 1991. It follows from the quantum functionals, which are built from moment (entanglement) polytopes, once the two are shown to coincide (arXiv:2601.21553).
- **No triangle is easier than another.** All interior θ are handled uniformly; the equilateral case, θ = (1/3, 1/3, 1/3), is just the most symmetric.

**Caveat:** for k = 3 we have checked only that the diagonal values match the known quantum functionals. Whether the papers' functionals coincide with them on all tensors is plausible but unverified.

### k ≥ 4: where the geometric family is new

Quantum-functional Δs are modular above singletons, Δ(I) = Σ_{i∈I} θᵢ, and convex-hull half-perimeters are not. For the unit square, adjacent pairs give 1 and diagonals √2, and no θ reproduces that: adjacent pairs summing to 1 force the two diagonals to sum to 2, not 2√2. Grouping legs before applying a quantum functional doesn't help either, since two grouped legs would have pair value 0. So the geometric family leaves the quantum functionals at k ≥ 4. The papers' other ingredients are the compatibility across all point sets and the arithmetic robustness of §6.

(At k = 3 the geometric Δ are already realised by quantum functionals. *Non*-geometric spectral points at k = 3 are a separate matter: see the tripod in §4.)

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
- Rectangular matrices: the best choice is degenerate (collinear), weights (1/2, 1/2, 0), giving the product of the two largest dimensions. That is the classical flattening bound, max(n₁n₂, n₂n₃, n₃n₁).

**The bridge to ω.** Any realisable Δ gives ω ≥ (a + b + c)/t. By Strassen duality the best such bound is sharp: the asymptotic rank of ⟨n,n,n⟩ is n^{max over spectral points of (a+b+c)/t}. Combined with §3:

> **At k = 3, every realised Δ is geometric (on the diagonal family) if and only if ω = 2.** (The equivalence in this form is ours.)

OpenAI's theorem is ω = 9/4 over every field, so there are spectral points strictly below the geometric slice, with a + b + c up to (9/4) · t. The exponent of matrix multiplication measures exactly how far realisable Δs fall below the half-perimeter. In particular, quantum functionals, which all have a + b + c = 2t, are not all the spectral points at k = 3.

**Where 9/4 comes from: the tripod** (OpenAI, 24 Nov 2026; the full proof structure is in §8.3). The extremal Δ is explicit. Put the three matrix slots at the tips of a tripod, three unit arms meeting at a centre, with distance measured along the arms:

| | pair distances | t | (a + b + c)/t |
|---|---|---|---|
| equilateral triangle, side 2 | 2, 2, 2 | 3 | 2 |
| tripod with unit arms | 2, 2, 2 | 8/3 | 6 ÷ (8/3) = 9/4 |

The wires cost the same in both cases, but the index shared by all three legs is cheaper on the tripod. The three tips on their own look like an equilateral triangle; only t tells the two apart. Since Euclidean placements force t = 3 here, this is a genuinely non-Euclidean point of the spectrum. It is the only optimum on these values: scaled to t = 1, every spectral point maximising matrix multiplication has all three pair distances equal to 3/4.

- **Upper bound, ω ≤ 9/4.** This was proved earlier by algorithms. It also follows from the lower bound on t in §3: the harmonic term is at most (a₁ + a₂ + a₃)/9, so t ≥ (8/9)(a₁ + a₂ + a₃) = (4/9)(a + b + c).
- **Lower bound, ω ≥ 9/4.** This is by contradiction. If ω < 9/4, the tripod cannot occur. Its absence lets one compress large trivalent tensor networks enough to make a certain test cheaper than it can be: deciding whether each of several word lists has all its entries distinct. The routing results in the companion papers enter here.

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
| spectral point | a SLOCC monotone, multiplicative under ⊗ and additive under ⊕ |
| placement and Δ | labs in space, with entanglement priced by distribution distance |

Matrix multiplication is three parties sharing pairwise Bell pairs, and a rank-r algorithm converts one GHZ state of size r into those Bell pairs by local operations. The genuinely non-quantum ingredients are the Euclidean pricing rule and §6.

---

## 6. The arithmetic part, briefly

The robust form (Theorem 1.1 of *Arithmetic tensor geometry*) says the bound survives approximation by tensors with an error small in Euclidean norm **and** an error divisible by a large power of 2, simultaneously. That lets the bound pass through field traces, where archimedean and p-adic information interact. Tensors then encode Stepanov-style auxiliary objects, and the functional prevents faking high multiplicity cheaply. The rule in §2, that a sum costs at most its largest term plus a small error, is what controls the sum over field embeddings in the trace. That is the route to ERH and abc. The robust statement is technical, and its significance is only visible in those applications.

---

## 7. What stays hard to "see"

- **The formula is guessable.** By Cauchy–Crofton, half-perimeter equals π/2 times the width averaged over directions; the factor makes a segment come out as its length. Projecting onto lines gives cut costs. So averaging cut arguments over directions predicts the diagonal values. But that average (a geometric mean of cut ranks) is not additive on ⊕, and it cannot beat cuts.
- **The content is existence.** The theorem says a genuine spectral point with these diagonal values exists. It can be much smaller than the naive average. Take the little Coppersmith–Winograd tensor on a triangle with half-perimeter s. Every cut rank is d, so the naive average gives d. But the tensor is a sum of three wires of size d − 1, so additivity gives

  > φ ≤ Σ over sides (d − 1)^{side/s} ≤ 3 · (d − 1)^{(longest side)/s}.

  For the equilateral triangle the exponent is 2/3. For a 3-4-5 triangle it is 5/6. For collinear points it is 1, and the gain disappears. The gain is asymptotic in d: for the equilateral quantum functional, φ = (3/2^{2/3}) · (d − 1)^{2/3} ≈ 1.89 · (d − 1)^{2/3}, which at d = 3 is exactly 3.
- **The existence proof is indirect.** It does not write F down. It assumes that Euclidean spaces are realisable only up to some largest dimension, uses the resulting obstruction to compress networks, and reaches a contradiction.
- **The likely open question underneath:** which set functions Δ admit an F, per configuration or as compatible families? Geometric ones and single cuts do, the tripod does too, and the curvature inequality in §2 rules out many others. At k = 3 the answer below the geometric slice is tied to ω, as in §4.

### 7.1 Four analogies for F

None of these is in the papers, but each makes some aspect of F easier to hold in mind (ours).

**1. exp(F) is the spectral point, a generalised rank.** Normalise so that Δ(all) = 1. Then exp(F) = φ is monotone, multiplies under ⊗ and adds under ⊕, and gives a label of size d shared on I the value d^{w(I)}. It is an effective size, in which shared labels count fractionally according to the geometry. Examples:
- for k = 2, φ is rank;
- for the little Coppersmith–Winograd tensor in the equilateral case, φ ≈ 1.89 · (d − 1)^{2/3}, well below every cut rank d;
- for matrix multiplication, φ(⟨n,n,n⟩) = n^{(a+b+c)/t}.

φ obeys the rules of a *partition function*: it adds over disjoint state spaces and multiplies over independent systems. F = log φ is then the analogue of free energy. The papers work with F because tensor powers become sums, and because the geometry becomes linear: a wire's price is its length.

**2. "Given Δ, find F" is an extension problem.** Δ is F restricted to the diagonal tensors. So the question is whether a logarithm prescribed on a small subsemiring extends to a monotone logarithm on everything. Comparable problems:
- extending a valuation from a subring to a field (Chevalley);
- extending a character from a subgroup;
- Hahn–Banach.

On the diagonal it resembles prescribing log p on the primes. But the semiring of tensors is not free, because restriction imposes inequalities, and the conditions of §2 are those obstructions. The 9/4 proof runs the other way: it starts from an arbitrary F and reads off its Δ.

**3. Prices are like divisors.** A divisor is a logarithm located at points: div(f) = Σ ord_P(f) · P. Over a number field, the Arakelov divisor of n is Σ_p v_p(n) · [p] − log |n| · [∞], and its degree is zero by the product formula. ATG's local functionals at each finite place, together with H at infinity, behave like the components of an "arithmetic divisor of a tensor". The tensor product formula of §8 plays the role of the degree constraint. Two differences:
- it is an *inequality*, closer to positivity statements than to an identity;
- prices are real and asymptotic, closer to ℝ-divisors and to volumes of line bundles, lim h⁰(mL)/(mⁿ/n!), than to integral divisors.

The Arakelov degree bounds in Alpöge's edition and the synthetic intersection theory of §9.4 both point this way.

**4. Realizing Δ is like realizing a divisor by a function.** On the Riemann sphere, every degree-zero divisor is the divisor of a function. On a curve of genus g ≥ 1, a divisor is principal exactly when its image in the Jacobian vanishes, which is an obstruction invisible locally. Here:
- the conditions of §2 play the role of "degree zero";
- the curvature inequality and t ≤ (a + b + c)/2 play the role of the Abel–Jacobi condition;
- geometric Δ are the Riemann-sphere case, where everything is realisable;
- the tripod is realisable but non-geometric, and the midline-cut example is not realisable.

The analogy breaks in an interesting place. ATG's obstructions are inequalities, and no complete list is known. At k = 3 the answer below the geometric slice is tied to ω, so this problem's "Jacobian" is, at k = 3, the matrix multiplication problem. The existence proofs are also indirect, unlike Weierstrass products.

---

## 8. How the papers use the machinery

"Given Δ, find F" suggests one way of using the theory: fix a configuration, take the functional, apply monotonicity. The papers actually use it in three quite different ways, and a later series adds a fourth (§8.5). They also draw on different existence statements:

- **(G1) The spectral space.** All spectral points together make the sites into a metric space of nonpositive curvature (CAT(0)). New sites can be added so that a whole family of tensors meets prescribed price bounds, provided every finite product passes a test. This is the *price extension theorem*. Source: *Euclidean geometry in the asymptotic spectrum of tensors*, the "G paper".
- **(G2) Euclidean prices.** Geometric Δ ⇒ F, compatibly over all finite point sets (§2). Also the G paper, Theorem 1.1.
- **(A) The arithmetic comparison.** The two-error bound (§6) and an adelic *tensor product formula* built on it. This gives one geometric functional over a number field, plus matching local functionals at each finite place, satisfying Σ_w n_w(𝔼P_w(T) − H(T)) ≥ 0. Source: *Adelic comparison for tensors and Hodge filtrations* (11 Dec 2026), Theorem A.1, which we have not read. The ATG paper's own proofs use induction on the dimension of a Euclidean flat, so (A) apparently rests on (G2).

| | input | configuration | what does the work | role of geometry |
|---|---|---|---|---|
| sunflowers | (G2) | one fixed planar placement for each r | tensor constructions bounding the cost of a column test | supporting, *satisficed*: only strict positivity of the global and local gaps matters, and their sizes only affect the base B_r |
| ERH, abc/Vojta, BSD | (A) | the plane, with legs at many points that change as the construction grows | the product formula across places | supporting, satisficed more loosely still: a nonempty aperture of directions, with free thresholds |
| ω = 9/4 | (G1) | none chosen; every spectral space at once | excluding one configuration (the tripod), then compressing networks | the main player, *optimised exactly*: the extremal configuration is sharp and unique, though auxiliary estimates are still satisficed |
| arithmetic tensor curve (family 389) | (A′): (A) at a prescribed F | one 2-admissible F for the Euclidean Δ, taken from the tensor product formula and fixed once for all number fields | a height bound over many places, used to build bundles and then a space with a flow | supporting, satisficed: Δ is forced, F is not unique (it can vary on tensors of order > 2), and independence of the choice is proved only for some outputs |

**Satisficing needs a rich geometry.** In the first two rows, any configuration with the right qualitative features works. That is possible only because the Euclidean price offers a continuum of directions and strictly convex widths, so that small positive gaps and narrow apertures can be arranged at all. A cut function, with widths only 0 or 1, cannot do this. What (G2) supplies to these proofs is flexibility, not a particular optimal shape. (This reading is ours. The evidence is collected in the subsections below.)

### 8.1 One functional, one configuration: the sunflower conjecture

*An exponential bound for sunflowers* (24 Nov 2026) proves the fixed-petal Erdős–Rado conjecture. For each r ≥ 3, a family of more than B_r^k sets of size at most k contains r sets whose pairwise intersections are all equal. This is the closest any of the papers comes to "fix Δ, take F, done", and it is the one place where you can watch the geometry do the work.

**What is fixed and what varies.** Fixed: r, an explicit finite set of sites in the plane, divided into r *groups*, and the Euclidean price on those sites from (G2). Varying: the word length k, the family size N, and the alphabet.

**Notation.** Write δ(P) for the half-perimeter of the convex hull of a set of sites P, which is the geometric Δ of §2. Write D = δ(all sites), and w(P) = δ(P)/D for the normalised rate, so that w(all sites) = 1. Write G_P(N) for an N-valued label shared by the sites of P, the paper's name for D_P(N). Its price is w(P) · log₂ N.

#### The argument in four steps

**Step 1: reduce to words.** A random colouring reduces the problem to families of words of length k, losing a factor of at most k^k/k! ≤ e^k in size. In r words from a sunflower-free family, some column has a *partial repetition*, a symbol repeated but not in all r words, unless the r words are all the same.

**Step 2: the accounting.**
- *Start:* each group J gets an independent word from the family, so the tensor is ⊗_J G_J(N), costing Σ_J w(J) · log₂ N.
- *Tests:* in each column, a test checks a rule of the form (U, V) → W, meaning "if groups U and V agree, then W has their common symbol". The groups sit at different sites, so no local map can compare their symbols. A test therefore consumes an auxiliary tensor R and returns a fixed tensor Q when the symbols agree, and zero when the rule is violated. Its *net cost* is price(R) − price(Q).
- *End:* every r-tuple of words other than a repeated word violates some rule and is killed. What survives is one word shared by all the groups, G_S(N) ⊗ Q, costing w(S) · log₂ N.

Monotonicity says the end costs at most the start plus the tests. This gives the paper's comparison proposition:

> ρ · log₂ N ≤ k · Σ_j c_j, where ρ = w(S) − Σ_J w(J),

and c_j is the net cost of the test for rule j in one column.

**Step 3: the two geometric requirements.**
- **A global gap.** We need ρ > 0. The width of everything together must exceed the sum of the groups' separate widths. In the vocabulary of §2, this is a failure of additivity over *disjoint* sets. A single point has δ = 0, but several separated points span positive width.
- **Local gaps.** Each test compares a symbol held on a set of sites P with one held on a set T. The paper's equality-testing theorem says the cost depends on the local gap

  > g = w(P) + w(T) − w(P ∪ T).

  - If g > 0, there is an equality filter whose net cost is at most C · w(K)² · ℓ / g, where K = P ∪ T and ℓ = log₂(2|K|). This bound is **independent of the alphabet**.
  - If g ≤ 0, the cost per bit tends to max(0, −g), and even at g = 0 the bound grows like √b for b-bit symbols. The cost would then grow with the alphabet, and the argument would fail.

  So the sets being compared must be *sub*additive in width: their separate widths must add up to more than the width of their union.

The placement has to satisfy both requirements at once: superadditive over all the groups, but subadditive on every pair of sets that a test compares.

**Step 4: count.** With all tests bounded, N ≤ 2^{k·Σc_j/ρ}. Including the colouring loss, B_r ≤ e · 2^{Σc_j/ρ}.

#### The placement

Call two groups A and B the *anchors*, and the rest Z₁, …, Z_{r−2}, the *satellites*. Set

> t = 1/(2(r − 1)), η = t²/4, yᵢ = 1 − i/(r − 1) for 1 ≤ i ≤ r − 2.

- **Anchor A**: the endpoints (0, 0) and (0, 1) of a vertical unit segment, together with the sites aᵢ = (0, yᵢ) on it.
- **Anchor B**: the endpoints (1 + η, 0) and (1 + η, 1) of a parallel unit segment, together with the sites bᵢ = (1 + η, yᵢ).
- **Satellite Zᵢ**: the single site (t, yᵢ), just to the right of A, at the height of aᵢ and bᵢ.

```
 A                          B
 (0,1) ●                    ● (1+η,1)
       |                    |
    a₁ ●  ● Z₁ ─ ─ ─ ─ ─ ─  ● b₁      y₁ = 1 − 1/(r−1)
       |                    |
    a₂ ●  ● Z₂ ─ ─ ─ ─ ─ ─  ● b₂      y₂ = 1 − 2/(r−1)
       |                    |
 (0,0) ●                    ● (1+η,0)
       ←t→
       ←──────── 1+η ───────→
```

The picture is two sides of a box slightly wider than it is tall, with a column of satellites just inside the left side and spaced 2t apart vertically. That is twice their distance t from A.

**The global gap.** Each anchor is a unit segment, so δ(A) = δ(B) = 1. Each satellite is a point, so δ(Zᵢ) = 0. Everything together spans the rectangle [0, 1 + η] × [0, 1], so D = 2 + η. Hence

> ρ = 1 − 2/(2 + η) = η/(2 + η), which is of order r⁻².

The satellites contribute nothing to Σ_J w(J). They are free to place, so long as they stay inside the rectangle.

**The rules.** In each column, the paper tests

> (A, B) → Zᵢ, (A, Zᵢ) → B, (B, Zᵢ) → A, (Zᵢ, Zⱼ) → A for i < j.

Together these force every column to be either constant or pairwise distinct:
- if the anchors agree, everything agrees;
- an anchor that agrees with a satellite forces the other anchor to agree;
- two satellites that agree force A, and then B, to agree.

Each rule uses a different feature of the geometry.

1. **(A, B) → Zᵢ, the anchors agree: copy along a segment.** Read aᵢ and bᵢ. The horizontal segment from aᵢ to bᵢ passes through Zᵢ. Adding a point to a set doesn't change its width if the point lies inside the convex hull. A separate lemma turns this into a cheap copy: a label shared on P can be copied to sites Z inside the convex hull of P at net cost w(P) · log₂(|Z| + 2). So Zᵢ receives the common symbol cheaply and checks it against its own. *Geometry used:* satellites lie inside the anchors' rectangle, at the anchor sites' heights.

2. **(A, Zᵢ) → B and (B, Zᵢ) → A: curvature.** For the first rule, P is Zᵢ together with the endpoints of A, and T is the endpoints of B. Adding a point at horizontal distance s from a unit segment raises its half-perimeter by
   > (√(yᵢ² + s²) + √((1 − yᵢ)² + s²) − 1)/2 ≥ (√(1 + 4s²) − 1)/2 > s²/2 for s ≤ 1/4.

   With s = t, this gives δ(P) > 1 + t²/2, while δ(T) = 1 and δ(P ∪ T) = 2 + η. So the gap is g > (t²/2 − η)/D = η/D. Choosing η = t²/4, below t²/2, is exactly what makes this positive. The rule (B, Zᵢ) → A uses distance 1 + η − t ≥ t from B, so it has an even larger gap. *Geometry used:* half-perimeter grows *quadratically* when a point moves off a segment, so a box only η wider than tall leaves a positive gap.

3. **(Zᵢ, Zⱼ) → A: a thin rectangle.** P = {Zᵢ, Zⱼ} is a vertical segment of length d = |yᵢ − yⱼ| at x = t. T = {aᵢ, aⱼ} is a parallel segment of the same length at x = 0. Their union spans a d × t rectangle, so
   > g = (d + d − (d + t))/D = (d − t)/D ≥ t/D, since d ≥ 2t.

   *Geometry used:* the satellites are spaced farther apart from each other (at least 2t) than from A (exactly t). If the spacing were less than t, this gap would be negative and the test would cost a constant per bit.

Every test reads at most five sites, so ℓ is bounded.

#### A worked example: r = 4

Two anchors and two satellites. Then t = 1/6, η = 1/144 ≈ 0.0069, D = 2 + η ≈ 2.0069, y₁ = 2/3, and y₂ = 1/3.

| quantity | value | meaning |
|---|---|---|
| ρ = η/(2 + η) | ≈ 0.0035 | global gap: sharing one word among all four groups costs this much extra per bit |
| width increase from Z₁ next to A | ≈ 0.030 | above t²/2 ≈ 0.014 |
| g for (A, Z₁) → B | ≈ (0.030 − 0.0069)/D ≈ 0.011 | small but positive, so the test's cost is bounded, about 1/g |
| width increase from Z₁ next to B (distance 1 + η − t) | ≈ 0.49 | far from B, so a large gap |
| g for (B, Z₁) → A | ≈ 0.24 | cheap |
| g for (Z₁, Z₂) → A, with d = 1/3 | (d − t)/D ≈ 0.083 | cheap |

The bottleneck is visible here. The smallest local gap (about 0.011, for tests near A) and the global gap (about 0.0035) are both of order t², which is where the losses come from.

#### Where the bound comes from

The equality-filter cost is proportional to 1/g:
- The O(r) rules pairing a satellite with an anchor have g of order η, about r⁻², so each costs O(r²).
- The O(r²) satellite-pair rules have g of order t, about r⁻¹, so each costs O(r).
- Copying from the anchors costs O(1) per satellite.

The total cost per column is O(r³), and dividing by ρ, of order r⁻², gives

> log₂ N = O(r⁵ · k), so log B_r = O(r⁵).

The final exponent is a direct readout of the geometry: quadratic curvature makes both η and ρ of order t², and t is of order 1/r.

#### Satisficing, not optimising

Everything above is a choice that is merely good enough:
- η = t²/4 sits safely below the curvature bound t²/2;
- t is set by a simple formula;
- the constant C in the filter bound is left unspecified.

The bound comes out as O(r⁵) because of these choices, and better geometry within the same testing scheme might improve the exponent of r. When the paper did improve it, to a polynomial in log r, it changed the testing scheme instead (see "The polylogarithmic bound" below). So for the exponential bound itself, the geometry only needs ρ > 0 and every local gap g > 0.

The constraint is that both gaps have to be positive *at once*, and that is easy to get wrong. Put the r groups at single points, say the vertices of a regular simplex. Each group then has width 0, so ρ = 1, as large as possible. But every test compares two single points, giving g = −d(P, T) < 0, so every test costs a constant per bit. The paper's three moves read as repairs:
- giving only the anchors width makes the local gaps positive, at the cost of lowering ρ;
- putting the satellites inside the anchors' hull makes the commonest rule a nearly free copy;
- relying on curvature makes the remaining gaps small but positive.

#### Why it has to be Euclidean (ours)

A *cut function*, rank across one fixed split of the sites, is another simple spectral point, but its widths are only 0 or 1. You can arrange ρ > 0 with it, by putting groups on both sides of the cut. But a test across the cut has g ≤ 0, so its cost grows with the alphabet. The Euclidean price lets the gaps be small, positive, and tunable through positions, because width varies continuously and *strictly convexly*. That is plausibly why slice-rank and cut-style methods reached only partial sunflower results, while this one gets an exponential bound. The paper doesn't make this comparison; it is our inference.

#### The polylogarithmic bound

A second part improves the dependence on r to log B_r polynomial in log r. It tests whole columns at once: symbols are shortened by masks, false agreements are cancelled, and satellites vote in two separated classes that are compared with the anchors. It uses a more elaborate placement, with anchors carrying extra copies and layers, ρ of order 1/(d√(log(2dq))), and enlargements of α = ρ/(10r). It is verified by a list of inequalities rather than a picture. We have only skimmed it.

*Read:* the introduction, the comparison proposition, the definition of net cost, the equality-testing theorem and copying lemma (statements), and the placement section with its gap computations. The r = 4 numbers are our arithmetic from the paper's formulas. Not read: the proof of the equality-testing theorem, or the second part beyond its opening.

### 8.2 One planar system and a product formula: the number theory papers

ERH, abc/Vojta and BSD (rank) all go through (A). The ERH paper is the one checked in most detail here.

**The integer version, and why it fails.** Take distinct integers y₀, …, y_M in [0, H), and the Vandermonde integer n = ∏_{i<j}(y_j − y_i). Counting residues modulo each prime p shows that n is highly divisible by p, and the product formula then gives

> Σ_{p≤M} Σ_j ⌊j/p⌋ · log p ≤ log |n| ≤ C(M+1, 2) · log H.

Divide by the degree C(M+1, 2). Each prime then contributes about (log p)/p, so a prime sum appears as a lower bound for log H. For a fixed prime q, keep only the primes in (x, qx]. Their contribution is at most log q + o(1), while log H grows with x. To make the comparison bite, one needs the prime sum *multiplied by m*: multiplicity.

Over finite fields, Stepanov and Bombieri get multiplicity from Frobenius, by making every auxiliary function an r-th power. Over ℤ there is no Frobenius. That is the obstacle.

**What RH contributes.** If a zero lies off the critical line, then on some union of intervals of logarithmic length at most log q, Σ (log p)/p exceeds log q. This is the excess. Multiplied by m, it would break a bound of the shape above.

**The tensor version.** Replace the integer n by a tensor T, log |n| by a geometric functional H(T) (the "size at infinity"), and divisibility at p by local functionals at p. Then (A) is the tensor analogue of Σ_v log |n|_v = 0, in inequality form: the savings at the primes cannot exceed the global size.

**Why placements matter.** This is the ERH paper's own example. Suppose y = w + z. If w and z share one leg, adding y can't raise the rank, because the pair already determines y. Put w and z at separate points, and the functional can tell having the summands together from having them separately. Placements let the tensor carry extra digits that count.

**The quantity being bounded.** Enlarge T to T⁺ by appending two kinds of index:
- n *outputs* recorded exactly at a fixed point;
- auxiliary functions recorded only modulo q.

A functional J over 𝔽_q satisfies J(T̄) ≤ H(T), where T̄ is T reduced mod q. Each auxiliary residue gets an allowance for copying its label, and B_low is the sum of these allowances. The *excess per output* is

> e(T) = (J(T⁺) − H(T) − B_low)/n,

that is, what the extra digits gain beyond what they were allowed. A family is *admissible* if it meets size and placement requirements and passes a "tag test". The tag test certifies that multiplicity m is supplied in every relevant direction, and it can be checked without evaluating any functional.

**Two bounds on the same quantity.**
- *Construction* (geometry only, no primes): some admissible family has e(T) ≥ (c₀ · log q / 100) · A − o(A), with A = ⌊√(log m)⌋ and c₀ = ½∫₂³ dt/(1 + t²)^{3/2} > 0. The constant c₀ is an average over directions. The paper calls it Δ, but it has nothing to do with the set function Δ.
- *Bound* (arithmetic): if RH fails, the excess of primes gives lim sup e(T) ≤ 0 for *every* admissible family.

As A → ∞ these contradict each other. So the functional is fixed at the start, the work goes into building T, and the product formula is used at the end. §9.1 describes how m, A, X and q are made to move together.

**Which configurations?** It is always the Euclidean plane, but not one small configuration. The geometry is best seen through *directions*, and it can be made fully explicit at the top level of the construction.

#### The geometry, explicitly

**Directions instead of points.** A direction, which the paper calls a *momentum*, is a vector P = (s, r) in a dual "momentum plane". A convex polytope K containing the origin O has *support function* h_K(P) = max_{x∈K} x · P. Two facts make directions the natural language:
- **Width is an average of support functions.** W(K) = ∫ h_K dμ, with μ = dθ/2 on the circle of directions. This gives a segment its length and a polygon its half-perimeter (the Crofton picture of §7). For the unit segment [O, D], with D = (1, 0), the support function is s₊ = max(s, 0), and W = 1.
- **The tag test is a test in each direction.** Take the directions with horizontal coordinate s = 1, a vertical line in the momentum plane. A value held on a polytope U supplies all m tags (multiplicity m) at P when h_U(P) > 3/4.

**A toy example.** Hold one output at O and at D, and record it exactly at D/100. At every direction with s = 1, D · P = 1 > 3/4, so the copy at D supplies all the tags. But D/100 lies on the segment [O, D], so the exact copy adds no width, and e(T) = 0. Tags alone gain nothing. The gain has to come from somewhere else.

**The top-level configuration.** This is from the paper's section "Sharing the difference". Set L₀ = m¹⁰, and

> a = L₀ · (2, −1), b = L₀ · (−3, 1).

- **The output y is held on the triangle K_y = conv{O, a, b}.** The triangle is huge and nearly flat: its angle at O is about 171.9°. It hangs just below a line through O, between the directions −26.6° (towards a) and 161.6° (towards b). Its support function is
  > h_{K_y}(P) = L₀ · s · max{0, 2 − t, t − 3}, where t = r/s.
  
  This is **zero exactly on the aperture Ω**, the sector of directions with slope 2 ≤ t ≤ 3, from about 63.4° to 71.6°. Everywhere else it is enormous. So the output's own copies supply tags in *every direction except the aperture*. K_y works like a set of blinders with one narrow slit.
- **The shares of w = y − Σ z_j are held on three segments**, from O to D, to 2D − a = (2 − 2L₀, L₀), and to 2D − b = (2 + 3L₀, −L₀). These are a and b reflected through D. The read profile is the smallest of the three segments' support functions:
  > F(P) = min{s₊, (2s − a·P)₊, (2s − b·P)₊}.
  
  So F = s on Ω, F = 0 outside Ω except on two slivers of slope-width 2/L₀ next to it, and 0 ≤ F ≤ s₊ everywhere.
- **A carry is copied at D.**

```
 directions (momentum plane)          positions (scaled by 1/L₀)

        aperture Ω: slopes 2..3          (−2,1) share       ↗ the unit segment [O,D]
          (63.4°–71.6°)                       ●               shrinks to the point O
              \  |                              \   
               \ |                    (−3,1) b ●  \   
                \|                           ‾‾‾‾‾‾●O‾‾‾‾‾‾‾‾‾‾‾● a (2,−1)
        ―――――――――O―――――――――                     K_y (flat triangle, ~172° at O)
                                                         \
                                                          ● (3,−1) share
```

**Why this arrangement passes the tag test.** Take a direction with s = 1.
- If it is outside the aperture, h_{K_y} > 3/4, and y's own copies suffice.
- If it is in or near the aperture, each share endpoint and D pair to at least 1 with P. So the three shares and the carry pass, and hence so does w. Each digit z_j is built to pass there as well, and then y = w + Σ z_j passes too.

So the family is admissible: the "blinders" K_y cover every direction except the slit, and the shares cover the slit.

**Where the gain comes from.** The extra digits are read through the profile F, and their contribution is measured by I_F = ∫ F dμ. As L₀ → ∞, this tends to

> c₀ = ∫_Ω s dμ = ½ ∫₂³ dt/(1 + t²)^{3/2} = ½(3/√10 − 2/√5) ≈ 0.0271.

Geometrically, c₀ is **the part of the unit segment's width that is seen through the aperture**: of the segment's total width 1, about 2.7% comes from the directions between 63.4° and 71.6°. Each extra digit gains about c₀ · log q, and the construction keeps a hundredth of that, giving e(T) ≥ (c₀ log q / 100) · A − o(A). (With μ = dθ/2, our numerical check gives W([O, D]) = 1 and ∫_Ω s dμ ≈ 0.02713. At L₀ = 10, an illustrative value only, since the paper's L₀ = m¹⁰ is enormous, I_F ≈ 0.037. The excess comes from the slivers, and it shrinks like 1/L₀.)

**What varies, and the limiting shape.**
- **L₀ = m¹⁰ → ∞.** The vertices of K_y fly off to infinity along the fixed directions (2, −1) and (−3, 1). The share endpoints fly off along (−2, 1) and (3, −1), offset by 2D. Rescaled by 1/L₀, the picture converges to one fixed shape: the triangle conv{O, (2, −1), (−3, 1)} and two segments to (−2, 1) and (3, −1). At that scale the unit segment [O, D] collapses to the point O. In the momentum plane the slivers shrink, and F converges to s on Ω and 0 elsewhere. So there are **two scales**:
  - *unit scale:* D, D/100 and the segment [O, D], which supply tags and measure the digits;
  - *scale L₀:* the blinders and the shares, which cut out the aperture.
- **q (large but fixed).** Not geometric. It scales the gain by log q.
- **m, A = ⌊√(log m)⌋, and N = ⌊m^{1+2ξ}⌋.** These set how many digit positions there are and how precisely each is built. Each digit position uses the *same* aperture and profile.
- **The aperture's slopes [2, 3].** These are a fixed choice. As far as we can tell, any closed sector strictly inside the half-plane s > 0 would work, with c₀ its mass (ours).

**How tight is the geometry? Hardly at all.** The ERH construction needs only qualitative features: blinders that cover every direction except one slit, shares that cover the slit, and a slit of positive width.
- **Any positive c₀ wins.** The contradiction pits (c₀ log q / 100) · A − o(A) against o(1). As A → ∞, any c₀ > 0 suffices, and the factor 1/100 shows nobody tried to be tight.
- **The thresholds are free parameters.** The paper's corollary "Depth and angular budget" states that a factor of 2 in its budget condition can be replaced by any fixed τ′ > 0, with the final copies at vD for any 0 < v ≤ (3/4)τ. So the position D/100 and the slack in the 3/4 threshold are conveniences.
- **L₀ = m¹⁰ is just "large enough"** to make the slivers next to the aperture negligible.
- **The aperture's slopes [2, 3]** are, as far as we can tell, an arbitrary choice of a nonempty sector inside s > 0 (ours; the paper doesn't comment).

The geometry is therefore satisficed even more loosely than in the sunflower proof. That fits the constants of §9.2: choices made only to be positive and large enough, fed through limits that move together, give tower-sized constants.

**Where multiplicity comes from: splitting directions.** This is the digit level. We have read only the section openings. The paper replaces Frobenius by an *angular* mechanism:
- **Products split momenta.** A product of factors, seen in a direction P, splits P among the factors.
- **Bands force an even split.** Each factor is a *packet*: a summand held on a polytope whose support function is large outside an assigned sector, so it can contribute only in a band of directions. If m horizontal momenta must sum to 1 and each is at most 1/m, then all of them equal 1/m. Then each factor contributes one tag, and the product has m tags.
- **Low and high digits differ.** Low digits (j < N/2) use k = m such factors. High digits use k = q factors, plus an "angular clock" that supplies the missing tags through bit identities and windows of angular displacement.

So the Stepanov multiplicity, "vanish to order m", becomes "a direction splits evenly into m pieces". The geometry of directions is what stands in for derivatives.

**Compatibility.** The proof needs the functional as a function of leg positions. It uses a movement bound |p(T; x) − p(T; y)| ≤ Σ |xᵢ − yᵢ| log rᵢ, joint convexity in all leg positions, and homogeneity under dilation. The main ingredient, though, is compatibility across *places*: the same H, and the same local partners, for every tensor and every prime.

**Side note: abc/Vojta and BSD.** Only the passages where (A) enters were read. The Vojta paper puts an auxiliary block index at one point, so that at each prime one can sum the blocks assigned to that prime. The comparison drives an obstruction lemma. Effectivity comes from a separate logical layer: proof search plus compactness, which produces a nonstandard point of infinite height that the tensor argument then rules out. The BSD rank paper takes "one geometric tensor functional and fixed local averages" from a companion paper's product formula, and uses those choices for every tensor in the comparison.

*Read:* the introduction and outline of the ERH paper, the definition of e(T), the statements of the two bounds, the definitions of placed tensors and finite reads, the sections "Precision and the read profile" and "Sharing the difference" (the explicit configuration), and the openings of the digit-construction sections. The angles, numbers and sketch are ours, computed from the paper's formulas. Not read: the proofs of either bound, or the digit constructions beyond their openings.

### 8.3 Every spectral point at once: ω = 9/4

The lower bound ω ≥ 9/4 uses (G1). It never cites the Euclidean existence theorem (G2), and couldn't use it: Euclidean placements have a + b + c = 2t, so they give only ω ≥ 2.

**The change of viewpoint.** In §2, Δ is fixed and F is the unknown. Here nothing is fixed. Start from an *arbitrary* spectral point on tensors whose legs sit at a finite set of *sites*. Its values on test tensors give a geometry on the sites:

| term | meaning |
|---|---|
| price H(T) | D · log φ(T), for a spectral point φ at scale D |
| common-label rate δ(A) | H(D_A(q)) = δ(A) · log q; this is the Δ of §2, read off rather than chosen |
| wire distance d(a, b) | δ({a, b}); a metric on the sites, which can be completed to a CAT(0) *spectral space* |
| placement | an assignment of a tensor's legs to sites; moving legs costs at most Σ d(xᵢ, yᵢ) log qᵢ (the *transport bound*) |
| tensor network | vertices carrying tables {0,1}^u → k, wires pairing argument positions, unpaired positions as exterior bits; trivalent if every arity is at most 3 |
| volume | number of vertices plus number of wires |
| D_w | the distinctness tensor: 2^w words of 2w bits, value 1 exactly when the words are pairwise distinct; n_w = 2w · 2^w exterior bits |
| sphere tensor | a tensor built from marked points z₁, …, z_k on the projective line, with leg dimensions set by "energies"; its legs can be merged when marked points collide |

**Unconditional results** (true whatever ω is):
- **(U1) Rigidity of motion.** Suppose a tensor family depending on a parameter has a cheapest placement that moves as the parameter varies. Then n × n matrix multiplication has exact rank at least n^{9/4}. The argument works over a field with a valuation, zooms in where two parameter values collide, finds a tree there, and then a tripod. The *tripod principle* compares the price D of a common label at three tips with the lower bound D_*(a) = Σaᵢ − (Σ 1/aᵢ)⁻¹ for arm lengths aᵢ. At unit arms this gives rate 8/3, and three wires of total length 6 give the exponent 6 ÷ (8/3) = 9/4.
- **(U2) Distinctness is expensive.** There is σ > 0, depending only on the finite field k, such that for large w and every 1 ≤ t ≤ 2^w, any trivalent network for t independent distinctness tests has volume above t · n_w · w^σ. The proof splits into two cases:
  - *A field has* ports *if its spectral spaces admit bounded-degree regular graphs of unbounded size that can't be spread out: in every placement, two random vertices are on average at most a constant times the average edge length apart (in mean squares).*
  - *Without ports*, routing a random permutation through a network forces long total wire length.
  - *With ports*, cheap distinctness tests would compress a universal counting tensor below a known lower bound.
- **Finite specialization.** If ω < 9/4 over some field, then also over some finite field. Turn a fast circuit into one bilinear identity, then reduce its coefficients modulo a maximal ideal. This is why the rest of the proof can work over finite fields, which the counting and table constructions need.
- **Supporting constructions:** sphere tensors, the price extension theorem, and the tagged-permutation tensor.

**The conditional chain.** Everything below assumes ω < 9/4. Each part of the paper opens with that hypothesis. Each step buys something for the next:

1. **Synchronization**, the contrapositive of (U1): placements can't move. So one price extension handles a whole parameterised family of tensors as if the parameter were fixed.
2. **Sphere prices:** sphere tensors attain the transport bound, "prepare at one centre, send each leg along a wire", to leading order. The optimal leg widths are the distances from a weighted barycenter. This gives exact control over the prices of the gadgets used next.
3. **Incidence inequalities:** placements of point–line incidence graphs of finite projective planes and spaces cannot shrink. The average edge is nearly as long as the spread of the vertices.
4. **Cheap sorting:** the tagged-permutation tensor on n = 2^h records has a network of size O(n · h^p) for some p < 2. Batcher's network gives h². The proof compares the price of a target permutation with the prices of hops on shorter addresses. Where the local price data fail a consistency test, a spectral comparison lemma supplies a tensor identity that lowers the cost. As far as we can tell, this is where facts about prices become actual networks.
5. **Concentrating arity:** a network's large tables are moved to a few stations, and many lookups into one table are evaluated together by sorting the queries.
6. **Compression:** for every η > 0 there is γ > 0 such that a trivalent network of size m with e exterior bits has a tensor power whose network costs, per copy, at most about m · h^{−γ} + e · h^η, where h is about the logarithm of the number of exterior bits.

**The contradiction.** Batcher's sorting network gives a distinctness test of size O(n_w · w²). Fix η < σ and apply compression J > 2/γ times. The size per exterior bit, x_j, satisfies x_{j+1} ≤ h^{−γ} x_j + h^η, which ends at O(w^η). That contradicts (U2), since η < σ. Finite specialization extends the result from finite fields to all fields.

**Why exactly 9/4: here the geometry is optimised, not satisficed.** The same configuration is extremal on both sides. The tripod gives the lower bound through (U1). The bound t ≥ D_*(a) gives the upper bound, ω ≤ 9/4, as in §4.

Nothing here has slack. The paper's corollary on extremal prices states that at every scale-one spectral point maximising the value of n × n matrix multiplication, all three wire lengths are exactly 3/4. Equivalently, all three tripod arms are 3/8, because equality in the arithmetic–harmonic mean bound forces equal arms. Such a point exists, and it gives the a × b × c multiplication tensor the value (abc)^{3/4}. Consequences:
- **Rectangular bounds:** asymptotic rank at least max{ab, bc, ca, (abc)^{3/4}};
- **the dual exponent:** 1/2 ≤ α ≤ 2/3.

This is optimisation in the strongest sense: a sharp, unique extremal geometry that is the content of the theorem.

The auxiliary geometry is still satisficed. For example, the sorting part closes an estimate with the numerical margin (1/√2 + 0.04)²/(1 − q^{−1/2}) < 3/4. So even in 9/4, only the central configuration is exact.

**What is conditional, and what survives.** By line count, roughly 60% of the paper lives under the hypothesis ω < 9/4. This is the odd-order pattern: build a detailed theory of a world that turns out not to exist. It differs in two ways. The hypothetical is a property of the whole spectrum, not a single minimal counterexample. And the middle reads as a chain of reductions, "fast multiplication ⇒ cheap gadgets ⇒ cheap sorting ⇒ compression", each of which constructs something concrete. Once ω = 9/4 is proved, the conditional theorems become vacuous. What survives is the unconditional half above, and possibly the techniques of the middle, if they can be restated assuming cheap sphere tensors directly or quantitatively in 9/4 − ω. As with Feit–Thompson, the methods may outlast the theorem they served.

**What sizes of sets?** The final comparison is about three sites. But the proof also uses four-site labels (in (U1)), k-legged tensors that are not labels at all (sphere tensors), and placements of every vertex of a network or graph (incidence, routing, ports). In the explainer's language, it uses F far beyond the diagonal family, and it never fixes a Δ.

**Relation to the G paper.** The 9/4 proof copies the *strategy* of the G paper's existence proof, not its result. That proof assumes a largest Euclidean flat dimension k, excludes the corners of a (k + 1)-cube, splits on ports, and compresses networks to a contradiction. The 9/4 proof assumes ω < 9/4, excludes the tripod, and does the same.

*Read:* the introduction, the obstruction section in full, the statements and openings of the price, sync, sphere, sorting and list sections, and the part structure. Not read: the proofs of (U1), (U2), synchronization, sphere prices, sorting and compression. "As far as we can tell" in step 4, and the reductions reading of the middle, are ours.

### 8.4 Where the power comes from

- **A single configuration can be enough** for a famous conjecture, as sunflowers show. The geometry gives a cost gap for sharing, and the work lies in making the tests cheap.
- **Compatibility across places** turns the functional into a height with a product formula. This drives the arithmetic results.
- **Compatibility across all spectral points**, meaning the geometry of the whole spectrum, drives the 9/4 result. There the Euclidean theorem is a sibling result, not an input.
- **Satisficed versus optimised geometry.** In the sunflower and arithmetic proofs, geometry only has to make certain gaps strictly positive, so any good-enough configuration works and the constants show it. In 9/4, the extremal geometry is the answer and is pinned down exactly. Only there does the geometry carry the result rather than support it.
- **Conditional versus unconditional.** The sunflower and arithmetic proofs use only unconditional statements about real objects, and the contradiction comes from comparing two bounds. The 9/4 proof develops a large conditional theory of a world where ω < 9/4. That theory becomes vacuous once the theorem is proved.

*Not checked for §8:* the source of the ports dichotomy; the proof of (A); how far abc/Vojta and BSD use the movement and convexity bounds; and the circuit lower-bound papers (Hamiltonian cycle, permanent), which may use larger configurations.


### 8.5 Building a space: the arithmetic tensor curve (family 389)

The earlier patterns use F to *bound* something. Family 389 of the OpenAI repository (29 papers and 10 companions, about 19,000 pages, 30 December 2026) fixes one F as part of its foundations and builds an object on it. It reuses the tensor product formula of (A) and the Euclidean functionals of (G2), then works with that single F for the rest of the series.

The papers use their own names for things:

| this note | family 389 (Paper I) |
|---|---|
| F, on a placement S | ordinary price H(T) = w(S) · log φ_S(T) |
| Δ | width w; for Euclidean prices, the Gaussian mean width w(S) = √(2π) 𝔼 max_{x∈S} ⟨g, x⟩ |
| D_I(d) | common label I_d(S); a wire when \|S\| = 2 |
| geometric Δ ⇒ F (G2) | Euclidean price; planar restriction over ℚ̄ is a geometric tensor functional |
| 2-admissible F (below) | admissible price (Def. 2.1); not the "admissible Δ" of §2 |
| local functionals at a place v | local prices P, sampled at random places above p |
| F extended to tripods, F_* | geometric price H_* on the enlarged space 𝒳 |

**Step 1: choose F once.** Δ is the Euclidean one, forced by homogeneity (§2, §8.2). The series needs an F extending this Δ that is **2-admissible**: taking centred residues of an integer array modulo 2^a, when the result is short, raises exp(F/Δ) by at most a factor 4a (Paper I, Def. 2.1, following Rodgers). An F obtained by the compactness argument of (G2) comes with no way to check this. So Paper I starts from the particular F produced by the tensor product formula, whose local functionals at 2 make the test verifiable. The last inequality in that verification is, in the paper's words, "the singleton case of the product formula": |n|_∞ · |n|₂ ≥ 1, as in §9.5. This F extends to ℚ̄, and its extensions form one Galois orbit. After this point the series uses only the 2-admissibility property, through the height bound of Step 2, which is equivalent to it.

**Step 2: the height bound (Paper I, Thm 2.2, "Prescribed prices").** Fix a nonzero tensor T over a number field and a finite set V of places. Suppose that for infinitely many k there are approximants D_{v,k} to T^{⊗k}, one for each v ∈ V, each with F at least kδ below F(T^{⊗k}) and with v-adic accuracy e^{−k a_v}. Then

  Σ_{v∈V} n_v a_v ≤ h(T),

where h is the projective height of T. In words: **you cannot save on F by approximating at many places at once by more than the height allows.** This is the two-error theorem of §6, extended from two places to any finite set and from ℚ to any number field. Conversely, the bound at the place 2 alone, for rational tensors, implies 2-admissibility.

**Step 3: local functionals matching the global F (Thm 3.1).** The space of sites is enlarged by "tripods", so that non-Euclidean configurations have somewhere to live. One F_* on the enlarged space agrees with F on every Euclidean "apartment". For each prime p there is a random local functional P at a random place v above p, and the gap

  g = F_* + λ ℓ_v − P ≥ 0,  with Σ_p 𝔼 g ≤ λ h(T),

holds at every scale λ. This is the tensor product formula of (A), now at a *prescribed* global F rather than one the construction was free to choose. Each P plays the part of a component of a divisor at v (§7.1, analogy 3).

**Step 4: from F to geometry (outline only).** The height bound lets the authors keep F while passing from rational arrays to *arithmetic bundles*: coherent objects with compatible specialisations at all places, whose ranks after rescaling can be real (compare the ℝ-divisors of §7.1). A coordinate x ∈ ℝ indexes evaluations, and at p, evaluations log p apart are Frobenius translates of one another. Imposing vanishing of order b on an interval produces a kernel whose degree records multiplicities. Comparing vanishing conditions at two positions detects when they coincide. Gluing these tests gives a presheaf of positions and a stack 𝒞_F = [K_F \ Y] with an ℝ-flow, on which a prime of norm q is a closed orbit of period log q.

**What the tensor machinery does not do.** Nothing after the construction is a tensor inequality. RH comes from Deninger's version of the Hilbert–Pólya strategy: a Hilbert space of harmonic one-forms, with inner product from a height pairing, on which the flow's generator is ½ + iD with D self-adjoint. Vanishing follows Stepanov and Bombieri, crediting Alpöge and Claude's theta-lift chains. Reciprocity comes from the group of motions ℝ × K_F. ATG supplies the space, and classical ideas do the rest.

**The choice of F.** Over a function field the curve is determined by the field. Here it depends on F, but only through tensors of order > 2: on matrices every choice gives d · log rank. It is open whether different choices give equivalent curves. Paper X shows the groups of motions agree over the Weil group up to conjugacy, and Paper XXIX compares period matrices. This is the extension problem of §7.1 (analogy 2) made concrete: Δ determines F only up to a choice, and the theory has to prove its outputs do not depend on it. Statements such as RH, Ramanujan and reciprocity never mention the curve, so they cannot.

**Role of geometry.** Satisficed, as in §§8.1–8.2. Geometry enters through the Euclidean widths and the placements. The proof needs some 2-admissible F, not an optimal one, and does not care about any particular configuration.

*Checked:* Paper I, Def. 2.1, Thms 2.2 and 3.1, and the existence argument (§2.2); the guide's sections on the curve, the price and the choice of price; the abstracts of Papers I, XXIV and XXIX. *Not checked:* Step 4 beyond Paper I's introduction and the guide; the interpolation and degree arguments; anything in Papers II–XXIX beyond their abstracts and the guide; the Lean development.

---

## 9. Context

### 9.0 Other expositions

As of 28 December 2026, the pieces most worth reading alongside this one:
- **Muhammad Maaz, [An optimization view on tensor geometry](https://www.mmaaz.ca/writings/tensorgeometry.html).** This is the best entry point to the foundations. It treats asymptotic restriction as a conic program, with spectral points as Farkas-type certificates, and works numerical examples, including the 9/4 tripod value. It sketches the lower bound and the Riemann hypothesis only briefly. It complements our §§1–3, which take the axiomatic route instead.
- **Tokuhiro Eto, [Reading OpenAI's Proof of the Extended Riemann Hypothesis](https://hexagonmath.org/2612.01637v1)** (Hexagon, 38 pages). An ERH-focused introduction, with a comparison to the Alpöge–Claude proof and an independent check of the Lean development. It likely goes deeper than our §8.2. By its own label it is primarily AI-generated, with only partial human understanding, so read it with care.
- **The [Wikipedia article](https://en.wikipedia.org/wiki/Arithmetic_tensor_geometry)** for a gentle overview and timeline.

We found no other piece that separates Δ from F as carefully, works through the small cases, or compares how the different proofs use the theory (§8). Those are the parts of this note most likely to add something.

### 9.1 What "cost" means

Words like "price", "cost" and "too expensive" leave the limits implicit, as "small" does in analysis. A price is the log of a spectral value, so it is a statement per copy: after taking high tensor powers, and up to o(n). The arithmetic proofs add further limits that move together. In the ERH construction:
- the multiplicity m goes to infinity;
- the digit count A = ⌊√(log m)⌋ is tied to m;
- the prime scale X goes to infinity;
- q is large but fixed, with its threshold chosen before the interval bands;
- tensor powers sit inside the functional.

"The tensor costs too much" means this whole arrangement. The sunflower proof is the exception. Its limits are hidden inside the definition of F, and the application is exact: one tensor, one placement, an inequality for each N, and an explicit B_r. This may be part of why it is the easiest application to follow.

### 9.2 Constants: the effective abc bounds

Essential, co-varying limits tend to produce enormous constants. The MathOverflow thread [How do Alpöge's claimed bounds for the abc conjecture compare with Mochizuki's?](https://mathoverflow.net/questions/518514/how-do-alp%C3%B6ge-s-claimed-bounds-for-the-abc-conjecture-compare-with-mochizuki-s) already compares Alpöge's ℚ bound with IUT's Fermat threshold, and compares OpenAI's constant with Alpöge's. Beyond the thread, this section:
- checks both constants against the statements themselves: the OpenAI abc paper's main theorem, and Alpöge's Lean statement files;
- adds the number-field and all-degree versions of Alpöge's statements, and a reading of "uniform, optimal to first order", which the thread left open;
- points out that the IUT explicit bounds are for a weaker inequality, exponent about 3 rather than 1 + ε, so their small constants and the towers are not like for like;
- relates the size of the constants to the limiting structure described in §9.1.

From the statements themselves:

| | inequality | constant | status |
|---|---|---|---|
| OpenAI, *The abc conjecture* | c ≤ max{tow₆(10¹⁵N), rad(abc)^{1+ε}}, with N = 1 + ⌈1/ε⌉ | tower of six 2s | paper and Lean |
| Alpöge–anonymous–Claude, over ℚ | c ≤ tow₃(12n + 90) · rad(abc)^{1+1/(n+1)} | tower of three 2s | Lean |
| Alpöge–anonymous–Claude, number fields | h(x) ≤ (1 + ε)(r(x) + log\|disc F\|/d) + C(d, ε) | C = 2^2^{(d+3)!^{160}(n+2)²}, so e^C on the abc constant | Lean |
| IUT explicit (Mochizuki et al., 2022; Zhou, 2025) | log\|abc\| ≤ 3 log rad(abc) + o(log\|abc\|), roughly exponent 3 | small: 1.7·10³⁰, reduced to 400 | refereed, but rests on disputed IUT |

Here tow₀(t) = t and tow_{j+1}(t) = 2^{tow_j(t)}. Only the two AI-era results claim the full exponent 1 + ε effectively. Only the IUT-style bounds are small enough to use. For example, they give Fermat's Last Theorem for prime exponents above 1.615·10¹⁴, and explicit height bounds for xʳ + yˢ = zᵗ.

In the field statement, *uniform* seems to mean that the constant depends only on the degree d and on ε, as in Mochizuki's Corollary 2.3. *Optimal to first order* seems to mean that the radical and discriminant terms both have coefficient 1 + ε. This is inferred from the statements, not stated in them. A further file gives versions uniform over all degrees, at the cost of a larger discriminant coefficient or slope 2 + ε.

### 9.3 An independent development of the same theory

The Lean proofs announced by Alpöge on 7 December, released in obfuscated form on 12 December and given a readable edition at github.com/AndrewVSutherland/alpoge-anon-claude, rest on a framework that closely matches the G and ATG papers. From the edition's directory descriptions:
- **Tensor valuations** on labelled tensors: monotone under restriction, additive under tensor products, zero when all labels agree.
- **An induced metric** on labels with CAT(0)-type inequalities. *Flats* are planar label spaces whose two-leg distance is Euclidean.
- **Lower bounds by convex-hull semiperimeters**, computed by the support-function integral.
- **ℓ-adically smoothed valuations**, and integral tensors congruent to tensor powers modulo p^{b_p}. This is apparently the analogue of the two-error bound.
- **Further machinery** with no obvious ATG counterpart: CAT(0) spaces of filtrations, "Gaussian models" with a central limit theorem, ultrafilter limits, Arakelov degree bounds, and a combinatorial lower bound for a four-leg indicator tensor.
- **The abc proof** is described as a polynomial method with "prime vanishing" and auxiliary forms: Stepanov's lineage again.

Alpöge's November proof of GRH for Dirichlet L-functions is different. As described secondhand, it is a Stepanov-type argument in which a chain of theta lifts of length about √X supplies the multiplicity.

The edition's machine-made identifier names are unreliable, by its own account. The descriptions above come from the editors' written summaries, which carry confidence ratings. The README points to lsernau/abc-lean as a more readable rewrite.

**What Alpöge has said.** Alpöge wrote that he and an anonymous colleague obtained the abc-type results, heavily using Claude, "a couple days after grh". His GRH proof had been worked out between 6 October and 16 November and announced on 20 November. He announced the abc results on 7 December, with statements only. On 12 December he sent the full proofs to Andrew Sutherland, with all names scrambled, and the readable edition followed. OpenAI's Riemann and abc manuscripts describe their approach as independent and make no priority claim.

On 18 December Alpöge described the key idea, which he calls "The Definition", as a usable notion of multiplicity for integers: what polynomials get from derivatives. He linked it to the theta lifts of his GRH proof, which stood in for Stepanov's multiplicity, and said it made an abc proof in the style of Mason–Stothers possible. Mason–Stothers is abc for polynomials, proved with derivatives. That places The Definition in the long line of attempts to "differentiate over ℤ": Fermat quotients, Buium's p-derivations, δ-rings, prisms. Some commentary calls it an "absolute shtuka", but we have not found that name in his own words.

He withheld The Definition because of concern that it "could accelerate cryptographic research". On 8 December Anthropic changed its usage policy to forbid using Claude to develop new ways to break widely used cryptography. Everything above is reconstructed from the Lean edition, not from The Definition itself. Tokuhiro Eto's unrefereed analysis argues that, on integral tensors, Alpöge's arithmetic relation coincides with OpenAI's two-error preorder, so that the two frameworks share their core.

**A larger anonymous catalogue.** A 65-page LLM-written catalogue of an anonymously submitted Lean development, about 1.2 million declarations ("gln"), claims far more:
- reciprocity and functoriality for GLₙ over number fields, via a Langlands-type group D_F over the Galois group;
- the Ramanujan and Selberg conjectures, strong Artin, RH for automorphic L-functions, Sato–Tate, and Fontaine–Mazur-type criteria;
- the section conjecture and Grothendieck–Katz;
- effective abc and Zilber–Pink.

Its visible mechanism for RH and reciprocity is not a tensor argument. It uses a "large model of the integers" with a *flow*, whose Frobenius elements have position log p, reminiscent of Deninger's conjectured dynamical system for Spec ℤ. Its "points are zeros" construction is a Hilbert space of rational points on y² = x³ − x, normed by Néron–Tate height, whose multiplicities are bounded by orders of zeros, with positivity from a cup pairing. It also has a section on shtukas. This is the Weil and Hilbert–Pólya style rather than Stepanov's.

There are links to Alpöge's edition. Its relative abc constant, T₃(((r+3)!)^{80(r+1)}(n+2)^{r+1}), matches his statement exactly, and its four-index "crossing tensor" lower bound matches his edition's dyadic cycle bound. It plausibly shares a lineage with that work, so tensor machinery likely sits under its abc results. Whether anything ATG-equivalent sits under its Langlands results is not visible from the catalogue. OpenAI's family 389 (§8.5, §9.4) makes it more plausible: there the same Deninger-style mechanism, a flow with orbits of period log p and a Hilbert space of harmonic forms normed by heights, sits on top of a space built from ATG. The catalogue itself notes that the proofs were not rebuilt and the axioms were not audited, and that its statements concern the repository's own models, whose faithfulness to the customary conjectures is the central question.

### 9.4 What builds on ATG

The largest is *The arithmetic tensor curve* (family 389, 30 December), described in §8.5. It builds from one fixed F a stack over each number field with an ℝ-flow, whose closed orbits at primes have period log q, and claims from it: GRH and generalized Ramanujan for unitary cuspidal GLₙ over every number field; a global Langlands group with reciprocity and functoriality for GLₙ; strong Artin; Hasse–Weil continuation, functional equation and RH; Fontaine–Mazur in Hodge–Tate weights 0 and 1; the Bloch–Kato order of vanishing; transfer for reductive groups, reduced to two untested assertions for E₈ (Paper XXIV); and, in Paper XXIX, that Euler's constant is not a period. Lean comparator statements are linked for the main GLₙ results. None of it has been refereed, and we have read only the guide, parts of Paper I and some abstracts. It realises Manin's request for Cartesian powers of Spec ℤ in one sense: the flow can move one factor of 𝒞_F² while the other is held fixed.

Earlier, smaller layers: the RH paper for symmetric powers of elliptic curves (19 December) develops a *synthetic arithmetic intersection theory*. It intersects analogues of Frobenius graphs on the putative surface Spec ℤ ×_{𝔽₁} Spec ℤ without constructing that surface, working with the data that projection to one factor would give. The four *Synthetic arithmetic cohomology* papers (25 December) build a cohomology theory and a Riemann–Roch formula on it, and prove the full BSD formula. They name ATG as one of their two arithmetic inputs. So the new layer packages ATG's choices in geometric terms, closer to Weil's proof of RH for curves than to Stepanov's, but does not replace it.

### 9.5 Testing the proofs: fake integers

There is only one ℤ, so one cannot vary it and watch a proof break. One can instead test a proof against objects that share some of ℤ's structure but not all of it. A correct proof must fail on any such object known to violate the conclusion.

**What ATG uses about ℤ.** From the ERH outline and the two-error theorem (§6, §8.2), three things:
1. *The product formula, as an inequality between places.* A nonzero integer satisfies |n|_∞ · |n|₂ ≥ 1, so it cannot be both small and highly divisible by 2. The two-error theorem is the tensor version of exactly this.
2. *Auxiliary objects built by subtraction.* The Vandermonde ∏(y_j − y_i), whose divisibility by p comes from the ring map ℤ → 𝔽_p, and Fermat congruences at q.
3. *The Euler product and the explicit formula*, which turn a zero off the line into an excess of primes.

**How the fakes fare.**
- **The Davenport–Heilbronn function** has a functional equation of Dirichlet type but no Euler product, and it has zeros off the critical line. ATG cannot start, since there is no prime sum for a zero to make large. That is the right outcome.
- **Beurling generalised integers** are all products of an arbitrary sequence 1 < p₁ ≤ p₂ ≤ … → ∞, equivalently the values of a completely multiplicative function sending the k-th prime to p_k. They keep unique factorisation and an Euler product but have no addition. Diamond, Montgomery and Vorhauer built such a system whose integers are very regularly distributed, N(x) = κx + O(x^θ) with θ < 1, yet whose zeta function has infinitely many zeros on a curve σ = 1 − a/log t, so RH fails. Multiplicative structure alone therefore cannot imply RH. In a Beurling system the multiplicative half of the product formula holds automatically, but differences of generalised integers are not generalised integers. So ATG breaks at ingredient 2, where it uses addition, which is exactly where it should.
- **The parity pair** (barrier note): it agrees with the primes on linear statistics, which are what RH is about. It is relevant to twin-prime-type problems, not to RH.

**The limit of the test.** ATG's real input is a discrete ring inside its completions, with a product formula. By the Artin–Whaples theorem, fields with such a product formula are exactly the global fields, the number fields and function fields, and ATG applies to both. So there are no "fake global fields" to test against. The fakes confirm that the method uses both the Euler product and addition. Finer questions, about which properties of global fields each step uses, need the Lean dependency graphs, which record exactly which lemmas each step invokes.

*This subsection is our analysis of the outlines, not a check of the proofs.*

*Not checked for §9:* the Lean proofs and builds; the gln catalogue's source and its GaussianModel definitions; the meaning of "uniform, optimal to first order" in Alpöge's own words; the synthetic theory beyond abstracts and introductions.

*Sources:* OpenAI, *Arithmetic tensor geometry*, *Euclidean geometry in the asymptotic spectrum of tensors*, *The extended Riemann hypothesis for Dedekind zeta functions*, and *The matrix multiplication exponent is nine fourths*, *An exponential bound for sunflowers*, *Vojta's conjecture and strong Bombieri–Lang*, *On the Birch and Swinnerton-Dyer Conjecture for elliptic curves over ℚ*, *The abc conjecture*, *The Riemann hypothesis for elliptic curves over ℚ and their symmetric powers*, and *Synthetic arithmetic cohomology* I–IV, and *The arithmetic tensor curve* (family 389: reading guide and Paper I) (github.com/openai/math, preprints, November–December 2026); Strassen's work on the asymptotic spectrum and support functionals (1987–1991); Christandl–Vrana–Zuiddam, *Universal points in the asymptotic spectrum of tensors* (arXiv:1709.07851); Sakabe–Doğan–Walter, *Strassen's support functionals coincide with the quantum functionals* (arXiv:2601.21553); Mochizuki–Fesenko–Hoshi–Minamide–Porowski, *Explicit estimates in inter-universal Teichmüller theory* (Kodai Math. J. 45, 2022); Zhou, arXiv:2503.14510; the MathOverflow thread on Alpöge's and Mochizuki's abc bounds (question 518514); the Alpöge–anonymous–Claude Lean edition (github.com/AndrewVSutherland/alpoge-anon-claude); Bryant–Tupper, *Hyperconvexity and tight span theory for diversities* (Adv. Math. 231, 2012) for diversities; Maaz and Eto, as in §9.0; Diamond–Montgomery–Vorhauer, *Beurling primes with large oscillation* (Math. Ann. 334, 2006); the anonymous "gln" catalogue ("Automorphic forms and arithmetic geometry: a catalogue of the results in gln").
