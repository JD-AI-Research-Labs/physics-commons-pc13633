# Research and audit record

## Scope correction on 29 December 2026

[Bo Chen, #10163](https://github.com/OpenRSI-Foundation/physics-commons/issues/10163) predates [#10509](https://github.com/OpenRSI-Foundation/physics-commons/issues/10509). Parts I–III establish nonexistence, nonuniqueness and the bounded case. Together with [Kuang, #7528](https://github.com/OpenRSI-Foundation/physics-commons/issues/7528), Part II also gives an optimal and a strictly worse finite-entropy Gibbs law. The [revised comparison](README.md#comparison-with-the-earlier-results) explains the overlap with the tail criterion of Part IV and the limits of what could be checked in the linked version. This submission offers direct arguments under (U), global-integrability counterexamples and distance-dependent variants. The original proof files are unchanged.

## Motivation and sources, 26 December 2026

[PC-13633](https://openrsi.foundation/openrsi-physics/commons/p/PC-013633/) is listed for expert verification in the Physics Commons catalogue. We checked the task statement, the participation instructions, the recorded contribution and a live issue search. The key distinction is between recovery of a law from two prescribed moments and recovery of potentials from a law already given. A genuine counterexample to the first, with finite objective and ample thinning slack, would test whether the hard-core cap really removes the difficulty of infinitely many constraints.

* [Kuna, Lebowitz and Speer, Theorem 6.1 and §7 question 3](https://arxiv.org/pdf/math-ph/0612075#page=18) give the finite result and ask about continuum extensions. Strict thinning produces positivity in the low sectors. The hard core caps the population, while the possible positions remain continuous.
* The issue search returned [Kuang, contribution 7528](https://github.com/OpenRSI-Foundation/physics-commons/issues/7528). Its [proof](https://github.com/fykuang02/open-problem/blob/a9783b9168e4385a5d17e182e1f96fc5f1c8510e/problems/PC-13633/README.md) shows that a finite-entropy parent suffices for a Gibbs optimizer and proves uniqueness in an integrability class under uniform thinning slack. It also constructs a three-band obstruction to finite entropy. We use its low-sector variation and the arithmetic idea in our separate three-point construction. The four-point construction does not use arithmetic sets.
* The [canonical inverse-problem literature](https://arxiv.org/abs/1406.7345) discusses earlier grand-canonical results. We do not rely on an inference about the admissible potential class in the paywalled Chayes and Chayes paper. The statements here use the measurable class specified in the task and provide proofs for it.

## Development

First we coupled adjacent levels of five-cycles with opposite changes of their triangle masses. Arithmetic masks adjust the product formula for the three-point sectors. This gives two distinct Gibbs laws, but the entropy objective is degenerate. The decisive change was to put two edges with very small mass in a four-clique and share each with an outside triangle. The variation on the four-clique contributes twice the singleton weight of an ordinary triangle. With the level ratio $3/5$ one can increase every small singleton and pair sector while keeping both moments fixed. The resulting infinite divergence against the first Gibbs solution allows a direct strict comparison by mixtures.

For the converse we examined a typical point of the process under conditioning on its presence. If the singleton weight tends to zero, its incident positive pair logs have to compensate. Their superlevel sets, passed to a weak-star limit, force an incompatible upper bound for the higher Palm law. To obtain existence, the corresponding possible divergences in the entropy dual require two estimates. Graph regularity rules out positive dual values at bounded normalized scales. The conditional argument rules out contributions of single locations at arbitrarily large scales. This also covers a singular higher witness.

## Checks and final audit

The proofs require no numerical assumption. As an auxiliary finite check we formed the union of the listed cliques for $0\le n<5$, including the last five $F$ vertices, and enumerated subsets of each vertex neighborhood of sizes two through four, retaining those with every internal edge. There were 105 vertices, 250 edges, 175 distinct cliques of size at least three, exactly the listed triangles and four-cliques, and no degree above ten. Rational arithmetic gave singleton gain coefficient $14/75$ and total raw vacuum loss $23/200$. The general graph and mass arguments are in [finite.md](finite.md).

During drafting we kept the vacuum term in the upper score used for graph regularity and chose the intermediate intensity at most $3m/2$ to preserve the entropy integral when extending the theorem to (U). The full proof was then reviewed again. Independent readings checked the Gibbs formulas, the tail and entropy comparisons, and the extension from bounded correlation to the row condition.

Final pass after the edits, no outstanding finding.

1. Recomputed the sector reference factors, all six triangle weights, four-clique weight, level overlap, both moment cancellations, changed vacuum and the strict higher witness. Checked that strict improvement follows from the divergence in the correct direction and that compactness of the sector problem preserves the moment constraints.
2. Checked both integrability variants and the radial construction separately. The new vertices see only independent sets of old neighbors. The larger witness uses locally chosen increments with finite neighborhoods. For distance separation, irrational coefficient ratios and rational normalized powers resolve all limits including zero.
3. Rechecked the three-point cap, label projections, simultaneous choice of the arithmetic scales, the induction in (5), mirror normalization, the two types of conditional incidences and the binary entropy lower bound.
4. Checked (U) with both measures, the reduced Palm normalization, limits of threshold products, sequence-dependent singleton exceptions and fixed pair exceptions. The log-density comparison uses the entropy integral of $g$ before deducing absolute integrability of the negative pair logs. Checked the two Poisson references separately.
5. Repeated the separation argument, the dual signs, the graph regularity energy increment, the fixed-site section estimate including the exceptional integral, and the intermediate thinning and low-sector variations. The auxiliary optimizer uses a reference supported on all tuples up to the cap, with hard-core exclusions recovered from the constraints.

No machine checker is prescribed. The first construction disproved the joint conclusion and left existence alone undecided. The following extension addresses this remaining part.

## Extension to nonexistence, 26 December 2026

[No Gibbs law](no-law.md) combines the level transfer of the four-point example with two independent copies of the arithmetic labels. The two unrestricted outside triangles give simultaneous upper bounds on a pair sector at the current level and one leading to the next level. The forced occurrence of a much less likely completion then propagates these bounds back to a **fixed** cell. The key issue is that one cannot assume a hypothetical Gibbs law respects the local symmetries merely from symmetric moments. The row argument in the uniqueness proof is local enough to recover boundedness on each fixed cell even when the global row condition fails. Relative entropy can then compare finite changes.

An initial version used the same label on $A,B$. Using independent coordinates instead keeps the entropy integral of the pair density finite. This needs the growth in (13) to beat the factor two in (20) while the logarithmic costs of pair masks remain summable. We chose the ratios $9/4$ and $3/2$ respectively.

Final complete audit of the extension with the earlier results, no outstanding finding.

* Verified that the higher law has at most four points, its one- and two-point projections are the stated uniform masks, and thinning with $t=999/1000$ preserves $G_2$. Counted the incident sectors and checked both signs in (16), including the missing earlier level at zero. For positive levels the coefficient after division by $b_n/Z$ exceeds $0.28$.
* Repeated the local use of the reduced Palm argument and the finite log-ratio comparison. Checked independent label translations, the simultaneous sign swap one level earlier, and the two-coordinate exchange. The four-point integral uses the full $AB$ product and exactly one label at each of its ends for fixed allowed $CD$. Also checked the powers of the vacuum and the factor $9/8$ in the divergent iterated sum. Two independent readings checked these arguments after the switch to independent label coordinates.
* Checked the additional radial realization separately. Every fixed microscopic interval has finite degree. Its nonneighbor distances cannot converge to an allowed limiting distance, since the latter involves two distinct limit points. Affine changes of interval lengths preserve the Gibbs question, without carrying forward a bounded-intensity assertion.
* Rechecked compatibility with the earlier existence criterion, the two nonuniqueness examples and the two entropy references. In particular the row bound used for any one fixed cell in the new proof need not hold uniformly in the level. The earlier proof files are unchanged.
