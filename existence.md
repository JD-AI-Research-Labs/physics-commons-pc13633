# Existence under the row condition

Use the notation of [the uniqueness proof](bounded.md). The hard core caps the population at $K$, $m=\rho_1\,dx$, and $g=G_2$ satisfies (U) there. This includes all essentially bounded pair correlations on the active square. We prove that **strict pointwise thinning alone**, with no regularity or entropy condition on the higher witness, gives a Gibbs realization under (U). The reference for the existence proof is the Poisson law $\Pi_m$ of intensity $m$. Exclude the trivial case $m=0$.

## 1. Finite entropy by dual bounds

Independently thin any higher witness by $\theta=dm/d\bar m$ and call the result $W$. Write $W_x$ for the reduced Palm distribution as in [bounded §1](bounded.md#1-conditional-densities-and-a-possible-divergence). Its intensity is $g(x,y)dm(y)$. The vacuum probability $w_0$ is positive. The singleton density $w_1$ relative to $m$ satisfies $w_1\ge c>0$. Indeed under the unthinned Palm law the chance of any other point with $\theta>1-\eta$ is at most $\int_{\{\theta>1-\eta\}}g(x,y)\,d\bar m(y)$, less than $1/2$ uniformly for some $\eta>0$ by (U). Otherwise all other points are deleted with probability at least $\eta^{K-1}$. The pair sector is equivalent to $g\,dm\,dm$ by the same strict positivity of the probability of deleting the other points. Higher sectors may be singular.

We first show that there exists **some** law with these moments and finite relative entropy. On sectors $k\le K$ let $\nu$ be the sum of the reference measures $dm^k/k!$, including mass one at the vacuum. We claim that
$$
      \sup\{E_W f:\ \textstyle\int e^f\,d\nu=1,\quad
          f(X)=a+\sum_{x\in X}u(x)+\sum_{\{x,y\}\subset X}v(x,y)\}
          <\infty,                                                    \tag{7}
$$
where $u,v$ range over bounded measurable functions and $v$ is symmetric. This is automatic for $K\le2$ by the entropy bound in (U). The densities of $W$ in sectors zero, one and two are then bounded respectively by $1,1,g$, and the entropy inequality gives the bound.

Here is why (7) suffices. For the probability $\nu/\nu(1)$ fix a relative entropy budget larger than the left side plus $\log\nu(1)$. The set of probability densities within the budget is weakly compact in $L^1$ by uniform integrability and convex lower semicontinuity. If no density realizes the moments, finitely many bounded moment tests already separate their target vector from the compact convex image. A linear combination $F$ of these tests then has target mean strictly above its supremum on the budget. For clarity, form the convex lower semicontinuous function of a scalar $s$ given by the minimum entropy at mean $E F=s$, with value $+\infty$ when impossible. Its sublevel sets are compact by the same argument. Its convex conjugate at $\lambda$ is $\log[(\int e^{\lambda F}d\nu)/\nu(1)]$, by the elementary exponential tilt. Biconjugation shows its value at $s=E_W F$ is at most the budget by (7), a contradiction. This proves sufficiency. On these sectors the change to $\Pi_m$ adds a fixed constant.

Suppose (7) fails along a sequence, suppressing the sequence index. Write $f_k$ for the sector functions and define
$$
     A_0=-f_0\ge0,\quad A=(-f_1)_+,\quad B=(-f_2)_+,\qquad
     P=(f_1)_+,\quad J=(f_2)_+,\qquad L=\int A\,dm.
$$
Normalization bounds $\int P\,dm$ and $\int Jg\,dm^2$ by constants, since $Jg\le g\log^+g+e^J$ and $\int e^J\,dm^2\le m(\Lambda)^2+2$. For $k\ge3$ put
$$
 F_k=(k-2)\sum_i A(x_i)-\sum_{i<j}B(x_i,x_j)-\binom{k-1}{2}A_0.
$$
Counting sites and pairs in the additive representation gives
$$
 f_k=F_k-(k-2)\sum_i P(x_i)+\sum_{i<j}J(x_i,x_j).
                                                                    \tag{8}
$$
In particular
$$
 E_W f\le C+(K-2)L-cL-w_0 A_0-\tfrac12\int B g\,dm^2.
$$
Thus $E_W f\to+\infty$ forces
$$
               L\to\infty,\qquad A_0+\int B g\,dm^2=O(L).           \tag{9}
$$
We will prove $E_W[1_{\{|X|=k\}}(F_k)_+]=o(L)$ for each $k\ge3$. Then (8) and the singleton contribution $-cL$ contradict divergence.

## 2. Bounded normalized scores

We use an elementary consequence of graph regularity. On $k$ copies of a probability space with reference $p$, let a subprobability $\lambda$ on tuples have all pair marginals bounded by $D p^2$. If an event specified by one measurable requirement per pair has $\lambda$-mass at least $\epsilon>0$, then it has $p^k$-mass bounded below in terms of $k,D,\epsilon$. One-coordinate requirements can be included in the pair tests.

Here are details. For each pair let its requirement define the bipartite graph between its two parts. Take partitions of the parts with boundedly many cells such that on each graph all but $\eta$ total product mass of cell pairs are $\eta$-regular. Regular means that restricting both cells to subsets of relative measure at least $\eta$ changes the edge density by at most $\eta$. To see existence, start with the trivial partitions. If a graph violates the assertion, split the cells simultaneously along all witness subsets for its irregular pairs. The sum over graphs of the mean square cell-pair densities never decreases and increases by at least $\eta^5$ on that graph, by the conditional variance identity. Indeed each bad cell pair has a subrectangle of relative area at least $\eta^2$ and density change exceeding $\eta$. Each step bounds the new number of cells by a function of the previous number. The sum of energies is bounded by $\binom{k}{2}$.

Choose $d>0$ small enough, then $\eta$ sufficiently small. In the required event, discarding tuples whose cell pairs are irregular or have density below $d$ loses at most $D\binom{k}{2}(\eta+d)$ mass. Discard cells of mass below a sufficiently small fixed threshold using the partition size bound and the marginal bounds. Some tuple of cells remains. Within them the probability of satisfying all tests is bounded below. Choose coordinates successively, retaining candidate sets in each later cell of relative size at least $(d-\eta)^j$ after $j$ choices. At most an $\eta$ fraction of the **original** current cell is bad for each remaining set by regularity. Taking $k\eta<(d-\eta)^k/2$ gives a positive lower bound at every step. This proves the assertion.

Fix $R<\infty$. On tuples of size $k$ with $\max A(x_i)\le RL$, one has $(F_k)_+\le k(k-2)RL$. If $F_k>\delta L$ on a set of $W$-mass bounded below along a subsequence, we may also impose $P(x_i)\le\delta L/(4k^2)$ for every $i$ at negligible loss. Here and below restrict this statement to the tuples under discussion. The numbers $A/L,B/L$ on the tuple are bounded in terms of $k,R$. Pass to a single pattern of sufficiently fine intervals for these numbers, retaining a fixed positive mass. These one- and two-coordinate requirements imply $F_k>\delta L/2$. Apply the preceding assertion with $p=m/m(\Lambda)$ and $\lambda$ the sector of $W$ with coordinates ordered uniformly. First restrict $\lambda$ further to tuples on which all $g(x_i,x_j)\le D_0$. Taking $D_0$ large enough loses arbitrarily little mass by the fixed second factorial measure. The restricted measure has the requisite pair bounds.

The vacuum term in $F_k$ is constant over the sector, so the interval test needs no extra restriction for it. Now $f_k\ge\delta L/4$ on a set of product measure bounded below, impossible by normalization. Thus on this bounded region
$$
 E_W[1_{\{|X|=k,\ \max A(x_i)\le RL\}}(F_k)_+]=o(L).                  \tag{10}
$$

## 3. Large one-site scores

For every $\delta>0$ we have, along any subsequence and at any sites $x$ from the full-measure sets specified below with $a_*=A(x)$ and $a_*/L\to\infty$,
$$
 \begin{split}
 \int e^{f_k(x,Y)}\,dm^{k-1}(Y)&\le e^{\delta a_*/8}
 \quad\Longrightarrow\\
 W_x\{|Y|=k-1,\ F_k(x,Y)>\delta a_*\}&\longrightarrow0 .
 \end{split}                                                         \tag{11}
$$
The premise is required along the sequence. Use sites where $W_x$ has the stated uniformly absolutely continuous first moment and its pairs are allowed and avoid the fixed density-point exceptions for $\{g>0\}$ from [bounded §2](bounded.md#2-passing-from-product-samples-to-even-a-singular-witness). Those properties hold at almost every site by the first two moments of $W$ and the cap. No assertion about absolute continuity of the conditional pair law is needed.

If the conclusion fails, restrict to a subsequence on which the event has positive mass bounded away from zero. For fixed $\eta>0$, $m\{A>\eta a_*\}\le L/(\eta a_*)\to0$. Uniform absolute continuity of the Palm first moments therefore gives $\sum_{y\in Y}A(y)=o(a_*)$ in $W_x$-probability. Hence on an event of uniformly positive mass
$$
             \sum_{y\in Y}B(x,y)\le(k-2-\delta/2)a_* .
$$
Order $Y$ uniformly and round each summand divided by $a_*$ **upwards** to a fine fixed mesh. Pass to a fixed pattern $s_1,\ldots,s_{k-1}$ with $\sum s_j\le k-2-\delta/3$ and positive probability bounded below. Define $D_j=\{y:B(x,y)\le s_j a_*\}$. Pass to weak-star limits $1_{D_j}\to h_j$ in $L^\infty(m)$ and put $H_j=\{h_j>0\}$.

We claim that a uniformly positive product volume of tuples lies in $\prod_j D_j$ with every pair allowed. Indeed $m(D_j\setminus H_j)\to0$, so by the same uniform absolute continuity $W_x$ with uniform ordering still charges $\prod H_j$ with all pairs allowed. The density-point argument of [bounded §2](bounded.md#2-passing-from-product-samples-to-even-a-singular-witness) applies. Each coordinate avoids the null exceptions for its $H_j$ by the Palm first moment. Each pair avoids the already fixed exceptions. Sampling independently in sufficiently fine partition cells about such a tuple shows $\prod H_j$ has positive product volume with all pairs allowed. Integrating $\prod h_j$ there gives a positive value. Rectangular approximation gives convergence to this value for the product of the varying indicators against the allowed-pair mask, proving the claim.

On that product set all $B(y_i,y_j)/a_*$ tend to zero in measure. Indeed $\int B g\,dm^2=O(L)$, and on the fixed set $\{g>0\}$, $dm^2$ is absolutely continuous with respect to the finite measure $g\,dm^2$. Likewise $P(y_i)/a_*$ tends to zero in measure, $P(x)=0$, and $A_0=o(a_*)$. Hence on product volume bounded below (8) gives $f_k(x,Y)\ge\delta a_*/4$, contradicting the premise in (11).

To integrate the estimate, on the region $\max_i A(x_i)>RL$ mark a point of maximum score. The part with $0<F_k\le\delta\max_i A(x_i)$ costs at most $\delta L$ in expectation. On the rest use $F_k\le k(k-2)\max_i A(x_i)$ and sum over all possible marked points by the Palm formula. Sites failing the premise of (11) have
$$
 \int_{\rm failing} A\,dm
      \le k!\sup_{u>RL} u e^{-\delta u/8}
$$
when restricted to $A>RL$, by normalization. On the remaining sites with $A>RL$ the essential supremum of the conditional probability in (11) tends to zero in the iterated limit of sequence limsup followed by $R\to\infty$. Otherwise a diagonal choice would contradict (11). The tail therefore costs at most $\delta L+o(L)$ in this iterated sense. Sending $\delta\downarrow0$ and combining with §2 proves (7).

## 4. A Gibbs optimizer

To keep positive low sectors, apply the preceding finite-entropy conclusion first at intermediate intensity $m'$ defined by $dm'=[\theta+\min(2\theta,1)]\,d\bar m/2$. This lies strictly between $m$ and $\bar m$ on the active set. Since $m'\le 3m/2$, the pair entropy bound in (U) still holds and the row condition relative to $\bar m$ is unchanged. This gives a witness with finite relative entropy against $\Pi_{m'}$. Thin it independently by $dm/dm'$ to get a target witness $U$ with finite relative entropy against $\Pi_m$ by data processing. Its vacuum, singleton and pair sectors are positive on the required supports by strict thinning.

We spell out the remaining variation argument, following [Kuang, §§1–2](https://github.com/fykuang02/open-problem/blob/a9783b9168e4385a5d17e182e1f96fc5f1c8510e/problems/PC-13633/README.md). Minimize relative entropy against $\Pi_m$ under the moment constraints by weak compactness as in §1. The unique optimizer $Q$ satisfies $D(U\Vert Q)<\infty$ by the [mixture argument](finite.md#4-strict-failure-of-entropy-maximization). Its sector densities $q_k$ relative to $dm^k/k!$ are therefore positive for $k=0,1,2$ on the required supports.

For each $k\ge3$ integrate the variation [(2)](finite.md#3-moving-probability-with-both-moments-fixed) on configurations of size $k$, using individual points in place of cells and any bounded symmetric test density against $dm^k/k!$. Restrict to tuples with all singleton and pair densities between $1/N$ and $N$. The lower-sector changes have bounded densities by finiteness of $m$, supported where the original ones have a positive lower bound. If $q_k$ vanished on a positive-volume allowed set, some such restriction would still have positive volume there. Its indicator as a positive variation gives a strictly negative entropy-cost change of order $t|\log t|$ at weight $t\downarrow0$, while the lower sectors cost only $O(t)$. Thus $q_k>0$ almost everywhere on allowed tuples. Restrict also to $1/N\le q_k\le N$ and vary in both directions. Differentiating and exhausting as $N\to\infty$ gives
$$
        q_k=q_0^{\binom{k-1}{2}}\,
           \frac{\prod_{i<j}q_2(x_i,x_j)}
                {\prod_i q_1(x_i)^{k-2}}.
$$
All forbidden tuples have zero density by the moments. Hence the one-body factor relative to $m$ is $q_1/q_0$ and the pair factor is $q_0q_2/(q_1\otimes q_1)$, with zeros for exclusions. Multiply the first factor by $\rho_1$ for Lebesgue reference. This proves existence with measurable potentials.
