# Large but integrable pair correlations

The [finite-entropy counterexample](finite.md) can be adapted to arbitrary global integrability tests. This contrasts with the [positive result](bounded.md) using control of the **rows** of $G_2$.

## 1. Uniform thinning and every finite power

Keep the same graph and masses, but use lengths $c\exp(-(n+1)^2)$ at level $n$. On an active pair of cells $G_2$ has the constant value $H_{vw}/(R_vR_w)$, independent of lengths. At a level-$n$ edge it is $O(1/b_n)$ since each endpoint has occupation probability at least a constant times $b_n$. Thus $G_2$ is in every finite $L^p$ on the Lebesgue square. All sector laws in the proof still have finite relative entropy, because the reference cost per level-$n$ sector is $O(1+n^2)$ and $\sum (1+n^2)b_n<\infty$. The bound for the entropy minimizer also follows by comparison with the first Gibbs law. The proof of failure of optimality is unchanged, as is uniform strict thinning. This change of lengths need not preserve bounded Poisson densities.

## 2. Arbitrary finite growth with bounded Poisson densities

Let $\Psi:[0,\infty)\to[0,\infty)$ be any finite nondecreasing function. We can arrange
$$
          \int_{\Lambda^2}\Psi(\alpha G_2(x,y))\,dx\,dy<\infty
                    \qquad\text{for every finite }\alpha\ge0.        \tag{12}
$$
This includes any prescribed finite Young function. In this version the strict thinning need only be pointwise. We retain bounded densities with respect to unit Poisson for the bad Gibbs law, the competitor, and the higher witness, hence also bounded $\rho,h$.

Use the original lengths $cb_n^{1/4}$, and the eleven-coloring in [finite §1](finite.md#1-cells-and-cliques). Choose integers $0=N_0<N_1<\cdots$ below and write $k(n)=k$ on $N_k\le n<N_{k+1}$. For each $k$ and old color $i$ add a vertex $O_{k,i}$ of length $c'/(1+k)^2$ in a twelfth band, disjoint from all others. Join every old vertex of level $n$ and color $i$ to $O_{k(n),i}$, and add no other edges. These new neighbors of any one $O$ are pairwise nonadjacent by the coloring. There are no new triangles. Take $c'$ small enough to fit the new intervals.

Keep the old masses, give each $O_{k,i}$ singleton mass $2^{-k}$ and each new edge at level $n$ mass $\sqrt{b_n}$. There is still a common finite normalization independent of the grouping. The formula for factors gives the new Gibbs law, and (3) of [finite §3](finite.md#3-moving-probability-with-both-moments-fixed) uses only old sectors. The density bound persists since
$$
           (1+k)^2 2^{-k}=O(1),\qquad
           (1+k(n))^2 b_n^{1/4}=O(1)
$$
by $k(n)\le n$. The singleton comparison at $A_{n,j}$ is unchanged apart from normalization, so the new Gibbs law still fails to maximize entropy. The same compactness and variation proof gives the distinct entropy-maximizing Gibbs law, enumerating all cells and using summability of their occupation probabilities.

For the higher realization, denote normalized singleton probabilities in the competitor by $w_v>0$. Each vertex has finite degree since every block of levels is finite. Choose a small $\tau>0$ and site-dependent numbers
$$
           0<\epsilon_v\le\tau
               \min_{z\in\{v\}\cup N(v)}\frac{w_z}{R_z}.
$$
Use (5) of [finite §3](finite.md#3-moving-probability-with-both-moments-fixed) with $\epsilon_v$ at $v$ and $\gamma_{vw}=(1+\epsilon_v)(1+\epsilon_w)-1$ on each edge. At $v$ the total edge increment is at most $3\tau(w_v/R_v)\sum_w H_{vw}\le9\tau w_v$ for $\tau\le1$. The vacuum adjustment is $O(\tau)$ by the cap. This proves positivity and strictness. The added densities are bounded by constants times $\rho,h$, themselves bounded by integration of the bounded Poisson density. The growth estimate for $G_2$ is as follows.

* An old edge of level $n$ has pair moment $O(b_n)$ and both endpoint probabilities at least a constant times $\sqrt{b_n}$, so $G_2$ is bounded there.
* A new edge at level $n$ has $G_2\le C2^{k(n)}$, since $R_O$ is at least a constant times $2^{-k(n)}$ and $H_{vO}\le R_v$. The uniform constant $C$ can be chosen before the grouping. The area of the cell products at this level is $O(b_n^{1/4})$.

Choose $N_k$ successively for $k\ge1$ so large that
$$
                \Psi(k C 2^k)\sum_{n\ge N_k}b_n^{1/4}\le 2^{-k}.
$$
This proves (12) simultaneously for all $\alpha$. The row condition fails. At each old vertex the conditional probability of seeing its new neighbor tends to one as its level tends to infinity, while that neighbor's occupation probability tends to zero. Thus the rows concentrate on sets of vanishing intensity.


## 3. A pair correlation depending only on distance

The example of [finite §§1–5](finite.md), with either the original lengths or the shorter lengths of §1 here, can have $G_2(x,y)=g_0(|x-y|)$ on a bounded interval. The intensity is inhomogeneous. On pairs involving inactive sites choose the same radial version, since those values do not affect either realization. In this paragraph we change the placement of the original cells, without adding the vertices from §2.

Give the twenty types $(A,j),(C,j),(D,j),(E,j)$ distinct indices $t=0,\ldots,19$. Use cell centers
$$
          3\cdot 2^t+\alpha_t\lambda^n
$$
with small positive $\alpha_t<1/10$ having pairwise irrational ratios, and rational $(3/5)^{1/4}<\lambda<1$. Choose a bounded interval containing all cells, with room on each side. The positive differences of the base positions are distinct multiples of three by their powers of two. Same-type cells are disjoint for small enough common length constant $c$, since consecutive center gaps are $\alpha_t(1-\lambda)\lambda^n$. All graph edges are between different types.

Fix $t>s$. Any edge with levels $n,m$ in these types has $|n-m|\le1$. Its center distance differs from that of any other pair of these types, at levels $n',m'$, by at least
$$
                         c_0\lambda^{\min(n,m,n',m')}
$$
for some $c_0>0$ uniform in the levels. Otherwise divide such differences by the indicated power and take a subsequence along which all four shifted exponents converge in the nonnegative integers with infinity adjoined. At least one limit is zero. Vanishing would force the shifted limits for $n,n'$ to coincide and those for $m,m'$ to coincide, since each limit of a power is rational, including zero, and $\alpha_t/\alpha_s$ is irrational. As $|n-m|\le1$, both first-pair limits must then be finite. All exponents are eventually constant after shifting, giving identical pairs, a contradiction.

Thus by decreasing $c$ once, every edge's entire interval of distances misses those of all other pairs of cells. Assign $g_0$ the required constant on each of these intervals and zero elsewhere. This is measurable and has hard core 1. In the shorter-length version, even the one-dimensional radial function is in every finite $L^p$ since the level-$n$ distance intervals have length $O(\exp(-(n+1)^2))$ and height $O(1/b_n)$.
