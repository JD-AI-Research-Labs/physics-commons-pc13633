# A Gibbs law that fails to maximize entropy

Write $\Pi$ for the unit Poisson probability on a bounded interval. We construct hard-core data with a uniform strict higher-density witness. They have two distinct Gibbs realizations. One uniquely maximizes $-D(\cdot\Vert\Pi)$ and the other has strictly smaller, still finite, entropy. Even the latter Gibbs law and the higher-density witness have bounded densities with respect to $\Pi$. The potentials here are measurable and finite on the active sites and pairs. We allow $+\infty$ for exclusions.

## 1. Cells and cliques

Use a countable graph with levels $n\ge0$ and indices $j\in\mathbb Z/5$. At each $(n,j)$ introduce four vertices $A_{n,j},C_{n,j},D_{n,j},E_{n,j}$. In the following local notation put
$$
 A=A_{n,j},\quad B=A_{n,j+1},\quad F=A_{n+1,j},\qquad
 C=C_{n,j},\quad D=D_{n,j},\quad E=E_{n,j}.
$$
Make $ABCD$ a complete graph and add triangles $ABE$ and $CDF$. Use their union over $n,j$, with no further edges. These three cliques per index are exactly the maximal ones. Indeed the $A$-vertices alone induce five-cycles. A vertex $E$ has just its two indicated neighbors. The pair $C,D$ have common neighbors $A,B,F$, among which only $A,B$ are adjacent. Each edge occurs at a single index $(n,j)$, though it may belong to more than one triangle there.

Write
$$
                  b_n=(3/5)^n,\qquad r_n=\exp(-2^n).
$$
Represent vertices by pairwise disjoint half-open intervals $I_v$ of length $c b_n^{1/4}$ according to level, with $c>0$ small. Adjacent intervals must be separated by distance at least one. For example greedily color this graph of maximum degree ten with eleven colors and pack each color into a band $[3i,3i+1/2)$, $0\le i\le10$, in $\Lambda=[0,36]$. The sum of the lengths is finite and can be made smaller than $1/2$. Allow only configurations with one point per occupied cell, whose occupied cells form a clique. This gives hard core 1 and at most four points.

For a clique $S$ use the sector of configurations occupying exactly $S$, with one coordinate per cell. Its Poisson probability is
$$
                      \pi_S=e^{-|\Lambda|}\prod_{v\in S}|I_v|.
$$
There is no factorial factor for distinct cells. Within each sector use independent uniform coordinates.

## 2. A first Gibbs realization

Give the vacuum raw mass 1. Specify singleton masses $p$ and edge masses $e$ as follows, with $b=b_n$ and $r=r_n$ in each row.

| Sector | Raw mass |
|---|---:|
| $A_{n,j}$ | $r$ |
| $C,D,E$ individually | $b$ |
| $AB$ | $r^2$ |
| $CD$ | $br^2$ |
| Every other edge at this index | $b$ |

Use one-body factor $p_v/|I_v|$ on a cell and pair factor $e_{vw}/(p_vp_w)$ across adjacent cells, zero for exclusions. The potentials are minus the logarithms. Multiplication and integration give the mass of an $m$-vertex clique for $m\ge3$ as
$$
                  a_S=\frac{\prod_{vw\subset S}e_{vw}}
                                {\prod_{v\in S}p_v^{m-2}}.             \tag{1}
$$
In the product $vw$ runs over unordered pairs. Explicitly these are all remaining sectors.

| Sector | Raw mass |
|---|---:|
| $ABC,ABD,ABE,CDF$ | $b$ each |
| $ACD,BCD$ | $br$ each |
| $ABCD$ | $b$ |

Here $p_F=r_{n+1}=r^2$ is what makes $a_{CDF}=b$. For the four-point sector the numerator is $b^5r^4$ and the denominator $b^4r^4$. All masses are positive and $O(b_n)$ at level $n$. Divide by their finite sum $Z$ including the vacuum to get $P$. The density $dP/d\Pi$ is bounded, since each nonempty sector at level $n$ has Poisson mass at least a constant times $b_n$. Call the first and ordered second factorial densities $\rho,h$, and put $G_2=h/(\rho\otimes\rho)$ where the denominator is positive and zero elsewhere.

## 3. Moving probability with both moments fixed

We work before division by $Z$. For each clique $S$ of size $m\ge3$ define a signed change of sector masses
$$
 L_S=\mathbf{1}_S-\sum_{\{v,w\}\subset S}\mathbf{1}_{\{v,w\}}
          +(m-2)\sum_{v\in S}\mathbf{1}_{\{v\}}
          -\binom{m-1}{2}\mathbf{1}_{\varnothing},                    \tag{2}
$$
where $\mathbf{1}_R$ is a unit mass in the sector $R$, uniform in its coordinates. This has zero total mass, zero intensity and zero second factorial measure. Each pair contribution cancels, and for each vertex the coefficients sum to $1-(m-1)+(m-2)=0$.

At each $(n,j)$ set $y_n=b_n/100$, $\lambda=26/25$, and add
$$
        y_n\big(L_{ABCD}-\lambda L_{ABE}-\lambda L_{CDF}\big).          \tag{3}
$$
The series is absolutely convergent. The net changes are as follows.

* The four-point sector increases by $y_n$. The two outside triangles decrease by $\lambda y_n$ each, leaving positive mass.
* The two edges $AB,CD$ increase by $(\lambda-1)y_n$ each. The four edges joining $A,B$ to $C,D$ decrease by $y_n$ each. The other four edges increase by $\lambda y_n$ each.
* Each $C,D$ singleton gains $(2-\lambda)y_n$, and $E$ loses $\lambda y_n$. Each $A_{n,j}$ is in two current four-cliques and two current $ABE$ triangles. For $n>0$ it also appears as $F$ of the preceding level. Its gain is
$$
              (4-2\lambda)y_n-\lambda y_{n-1}
                     \ \ge\ (14/75)y_n,                              \tag{4}
$$
  with $y_{-1}=0$.
* The vacuum loses $(3-2\lambda)\sum_{n,j}y_n<1/2$.

Thus after division by $Z$ we have another law $W$ with the same two densities. Its singleton and edge masses are bounded below by a common positive constant times $b_n$ at the corresponding level. Its density with respect to $\Pi$ is bounded as before.

There is also a uniform higher-density witness. Write $R_v$ for the target occupation probability of $v$ and $H_{vw}$ for that of both $v,w$. These are the integrals of $\rho$ and of $h$ on the respective cells and ordered cell products. They are $O(b_n)$ at their levels because there are only boundedly many incident sectors and $b_{n-1}/b_n=5/3$. Fix $\epsilon>0$ small and set $\gamma=(1+\epsilon)^2-1$. Starting from normalized $W$, keep the sectors of size at least three, add $\gamma H_{vw}$ to each edge sector, and add
$$
                   \epsilon R_v-\gamma\sum_w H_{vw}                  \tag{5}
$$
to each singleton. Adjust the vacuum to restore mass one. The uniform lower bounds and summability show that small fixed $\epsilon$ works. Keeping coordinates uniform, the new law has bounded density and realizes $(1+\epsilon)\rho$ and $(1+\epsilon)^2 h$, hence the same $G_2$.

## 4. Strict failure of entropy maximization

The singleton sector of $A_{n,j}$ has probability $r_n/Z$ under $P$ and at least $c_1 b_n$ under $W$ for some $c_1>0$. Thus $D(W\Vert P)=\infty$ by $\sum b_n 2^n=\infty$. Negative contributions to relative entropy are integrable.

If $P$ minimized $D(\cdot\Vert\Pi)$ among realizing laws, then for $P_t=(1-t)P+tW$, $0<t<1$, the entropy identity
$$
 (1-t)D(P\Vert P_t)+tD(W\Vert P_t)
 =(1-t)D(P\Vert\Pi)+tD(W\Vert\Pi)-D(P_t\Vert\Pi)
$$
would bound $D(W\Vert P_t)$ by $D(W\Vert\Pi)-D(P\Vert\Pi)$. Lower semicontinuity as $t\downarrow0$ gives a contradiction. Both right-side entropies are finite. In fact every sufficiently small positive $t$ gives strictly better entropy than $P$.

## 5. A second Gibbs realization

We give the argument in this cell setting to verify existence and exact optimality in the example. All realizing laws are supported on these clique sectors by the zeros of $\rho,h$. Replacing conditional positions within each sector by independent uniform coordinates preserves the full target densities, since the target itself is constant on cells and cell products. This replacement can only decrease $D(\cdot\Vert\Pi)$ by conditional relative entropy. The remaining countable problem minimizes
$$
                      \sum_S q_S \log(q_S/\pi_S)
$$
subject to the prescribed occupation probabilities and pair probabilities. The feasible set is compact in total variation. Indeed its mass on sectors using cells above level $n$ is bounded by the fixed sum of the corresponding $R_v$, which tends to zero. On the finite remaining sets take a diagonal subsequence. The constraints pass to the limit. The entropy objective is lower semicontinuous by Fatou after adding $\pi_S/e$ to each term, and is finite at $P$. Strict convexity gives a unique minimizing law $Q$, also unique among continuum laws by the conditional entropy equality case.

All $q_S$ are positive. Otherwise the mixture argument of §4 with $Q$ as minimizer would imply $D(P\Vert Q)<\infty$, although $P$ charges every sector. Differentiating along (2) in either direction now gives
$$
 q_S=q_\varnothing^{\binom{m-1}{2}}\,
               \frac{\prod_{vw\subset S}q_{\{v,w\}}}
                    {\prod_{v\in S}q_{\{v\}}^{m-2}}.                 \tag{6}
$$
The terms $\log\pi_S$ cancel by mass and one-point preservation. Dividing every sector by $q_\varnothing$ recovers exactly (1) with these new raw masses, hence the factor construction of §2 represents $Q$ by measurable potentials. Since $P\ne Q$ by §4, the two sets of factors differ on active cells or active cell pairs with positive measure. There is no ambiguity about recovering factors from a **fixed law** using its vacuum and first two sectors.

The bad law $P$ has $\int |\phi_1|\rho=\infty$ by its $A$-singletons and (4). Thus the usual comparison using finite expectations of both potentials cannot be applied, despite bounded $dP/d\Pi$.
