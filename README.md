# PC-13633 · Hard cores, inverse Gibbs laws and entropy

**A hard core alone does not give the finite-site conclusion.** Even after uniform strict thinning, the prescribed moments can admit **no** one- plus two-body Gibbs law. Other data under the same hypothesis admit two different Gibbs laws. One law uniquely maximizes entropy and the other has strictly worse, finite entropy. **Bounded pair correlation restores the conclusion**, under pointwise strict thinning, even when the higher witness is singular. We give a more general condition below.

These results address [Physics Commons PC-13633](https://openrsi.foundation/openrsi-physics/commons/p/PC-013633/) and the finite-domain question of [Kuna, Lebowitz and Speer, §7 question 3](https://arxiv.org/pdf/math-ph/0612075#page=21). The point of comparison is their [finite-site Theorem 6.1](https://arxiv.org/pdf/math-ph/0612075#page=18).

## Setup

In a bounded region $\Lambda\subset\mathbb R^d$, prescribe the intensity $m=\rho_1\,dx$ and ordered second factorial measure $g(x,y)\,dm(x)\,dm(y)$, $g=G_2$. Assume $g=0$ at distances less than $D>0$, and realizability at some higher intensity $\bar m=\bar\rho_1\,dx$ with the same $g$. Require $0\le \rho_1\le\bar\rho_1$, strictly wherever $\bar\rho_1>0$. In tests of $g$ and $\bar m$ restrict both coordinates to the active sites $\{\rho_1>0\}$.

A Gibbs law here has Janossy densities proportional to
$$
      \exp\left(-\sum_{x\in X}\phi_1(x)
                -\sum_{\{x,y\}\subset X}\phi_2(x,y)\right)
$$
with measurable potentials finite apart from $+\infty$ for exclusions. Uniqueness concerns active sites and pairs up to null sets. The question concerns **all** such laws, without a prior integrability condition on the individual potentials. Entropy relative to a reference probability $\Pi$ means $-D(\cdot\Vert\Pi)$.

## Results and proofs

* [Nonexistence of a Gibbs law](no-law.md). The higher witness is explicitly given, with bounded intensity and finite $\int h\log^+h$ for its second factorial density. It has at most four points. Thinning with retention $999/1000$ yields data for which even an arbitrary measurable Gibbs solution is impossible. The proof derives a contradiction between the necessary singleton probabilities at consecutive levels. A variant in §5 has pair correlation depending only on distance, with inhomogeneous intensity.
* [Counterexample with finite entropy](finite.md). A four-point cap suffices. The thinned data admit a higher witness with bounded density relative to unit Poisson. Even the nonoptimal Gibbs law has bounded Poisson density. Its one-body log factor is nevertheless nonintegrable against the prescribed intensity. This prevents the usual moment comparison. The proof constructs a second, optimal Gibbs law and strictly separates their entropies.
* [Growth and radial variants](growth.md). With uniform strict thinning, $G_2$ can belong to every finite $L^p$ on the Lebesgue square. It can even be a function of distance in this example with inhomogeneous intensity. In another variant, for **any** prescribed finite Young function $\Psi$, one can have $\int_{\Lambda^2}\Psi(\alpha g)\,dx\,dy<\infty$ for every $\alpha>0$, with bounded Poisson densities and pointwise strict thinning.
* [Nonuniqueness with a three-point cap](proof.md). The two different Gibbs laws are explicit. In this example every realization has infinite cost against unit Poisson despite bounded intensity and finite entropy integral of the pair density. This separates failure of uniqueness from the existence of a finite objective.
* [Existence theorem](existence.md) and [uniqueness theorem](bounded.md). Assume
$$
  \int g\log^+g\,dm\,dm<\infty,\qquad
  \lim_{L\to\infty}\mathop{\rm ess\,sup}_x
             \int_{\{g(x,y)>L\}}g(x,y)\,d\bar m(y)=0.                 \tag{U}
$$
  In particular bounded $g$ or a uniform row $L^{1+\epsilon}(\bar m)$ bound suffices. There is a unique Gibbs law, with unique active potentials, and it uniquely maximizes entropy against the Poisson law of intensity $m$. No entropy assumption on the higher realization is needed. The proof uses a dual entropy bound, graph regularity and a separate estimate for locations with very low singleton weight.

For (U) the same unique optimum holds against **unit Poisson** if $\int\rho_1\log^+\rho_1\,dx<\infty$. Without this integrability every realization has unit-Poisson entropy $-\infty$, while the Gibbs uniqueness statement still holds.

The counterexamples concern the stated class with possibly inhomogeneous intensity. The distance-only variants do not assert constant intensity.

## Context and verification

[Kuang, contribution 7528](https://github.com/OpenRSI-Foundation/physics-commons/issues/7528) obtained a Gibbs optimizer under a finite-entropy parent hypothesis, uniqueness in an integrability class under uniform slack, and an obstruction to finite entropy. We use its low-sector variation and its arithmetic construction, also used in two independent coordinates in the nonexistence proof. Our finite-entropy four-point example distinguishes measurable Gibbs solutions from the optimizing solution even with finite entropy. The positive result gives a condition on the prescribed pair correlation in place of an assumption on the entire parent law.

The proofs are analytic. The [research and audit record](log.md) lists the inputs, the checks and the scope of the results. Jacob Damböck initiated the project and authorized autonomous research. OpenAI Codex (GPT-6) and collaborating agents performed the derivation, writing and checks. See [licensing](LICENSE.md).
