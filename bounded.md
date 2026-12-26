# Uniqueness for bounded pair correlations and beyond

Suppose the hard core bounds the number of points by $K$, and the target intensity measure $m=\rho_1\,dx$ is a strictly thinned version of $\bar m=\bar\rho_1\,dx$ as in the question. Write $g=G_2$ and assume $g\ge0$. Here the active set consists of sites with positive target density. Remove other sites from the higher witness, keeping all points in the active set. This leaves its first two factorial measures there unchanged. Unless the target is identically empty, we now have finite equivalent measures on the active set and
$$
             dm=\theta\,d\bar m,\qquad 0<\theta<1\quad\bar m\text{-a.e.}
$$
Neither a uniform gap from one nor a density for the full higher witness is assumed.

Assume
$$
     \int g\log^+ g\,dm\,dm<\infty,\qquad
     \lim_{L\to\infty}\ \mathop{\rm ess\,sup}_x
            \int_{\{g(x,y)>L\}}g(x,y)\,d\bar m(y)=0.                   \tag{U}
$$
In particular this holds for bounded $g$ or a uniform row $L^{1+\epsilon}(\bar m)$ bound, $\epsilon>0$. The row condition implies uniform absolute continuity of the measures $g(x,y)d\bar m(y)$ with respect to $\bar m$ and hence also to $m$, since these finite measures are equivalent. All uniform row statements allow discarding a fixed null set of sites.

**Claim.** Any Gibbs realization $P$ by measurable potentials finite apart from exclusions has its singleton density uniformly comparable to $m$ and, if $g$ is bounded, its two-point sector density comparable to $g\,dm\,dm$. Here the sectors mean configurations with exactly one and exactly two points, using ordered Janossy densities. Consequently there is at most one such law. Its potentials are unique on the active set and active pairs up to null sets. It uniquely maximizes entropy relative to the Poisson law of intensity $m$. If $\int\rho_1\log^+\rho_1\,dx<\infty$ it also uniquely maximizes entropy relative to the unit Poisson law. We prove this assertion for every Gibbs realization, including ones for which no integrability assumption on the potentials was made.

## 1. Conditional densities and a possible divergence

Use $dm$ as the site reference, absorbing its change from Lebesgue measure into the one-body factor. Write the density in sector $k$, relative to $dm^k/k!$, as
$$
                  z\prod_i a(x_i)\prod_{i<j} b(x_i,x_j).
$$
Here $z>0$ is the vacuum probability. The singleton and pair sectors alone give
$$
                 0<z a(x)\le 1,\qquad
          z a(x)a(y)b(x,y)\le g(x,y) .                             \tag{1}
$$
A zero singleton factor would force zero intensity, so positivity holds almost everywhere. Similarly $b>0$ exactly on $\{g>0\}$ up to null sets. The reduced Palm law $P_x$, the distribution of the other points seen from a typical point at $x$, has density
$$
             \frac{dP_x}{dP}(S)=a(x)\prod_{y\in S} b(x,y).                  \tag{2}
$$
This follows by marking one coordinate and using $m$ as the actual intensity. Its first moment is $g(x,y)dm(y)$. The higher witness has reduced Palm law $\bar P_x$ with first moment $g(x,y)d\bar m(y)$. These statements hold on a common full-measure set. They follow by disintegration of the sum over all marked points, for which the normalizing measure in the first coordinate is the intensity. Also, for any fixed $m^k$-null set of $k$-tuples with $k\le2$, $\bar P_x$ almost surely avoids those tuples for almost every $x$. This follows by the higher witness's first and second factorial densities and the population cap. In particular its points have pairwise positive $g$ almost surely.

Suppose along a sequence $x_i$ the numbers $u_i=-\log a(x_i)$ tend to infinity. Take the sequence in the full-measure set above, including the assertion that $\bar P_{x_i}$ almost surely has mutually allowed pairs. We show that this is impossible. Define
$$
             t_i(y)=\min(1,\log^+ b(x_i,y)/u_i)\in[0,1],
$$
with positive log part zero at zero. Then
$$
                       \liminf_i \int t_i(y)g(x_i,y)\,dm(y)\ge 1.           \tag{3}
$$
Indeed under $P_{x_i}$, the probability of any neighbor with $a(y)<e^{-\eta u_i}$ or $g(x_i,y)>e^{\eta u_i}$ tends to zero for fixed $\eta>0$, by uniform absolute continuity and (U). Off that event (1) gives $\log b(x_i,y)\le u_i t_i(y)+2\eta u_i+O(1)$. For any fixed $\delta>0$ choose $2K\eta<\delta/2$. When $\sum t_i<1-\delta$, (2) is then exponentially small, and integrating against $P$ shows that this event has vanishing $P_{x_i}$ probability. This proves (3).

## 2. Passing from product samples to even a singular witness

For each rational $s\in(0,1)$ take a simultaneous subsequence on which $1_{\{t_i>s\}}$ converges weak-star in $L^\infty(m)$ to $f_s$. Such a subsequence exists by separability of $L^1(m)$. Take versions with values in $[0,1]$ decreasing in $s$, and set
$$
                  T(y)=\sup\big(\{s:f_s(y)>0\}\cup\{0\}\big).
$$
Then $\int(t_i-T)_+\,d\bar m\to0$. Indeed on $\{T<s\}$ test the weak-star limit against $1_{\{T<s\}}\,d\bar m/dm$, obtaining vanishing mass for $\{t_i>s\}$ there. Use a finite rational mesh of thresholds for each fixed error tolerance.

For every list of rational thresholds $s_j\in(0,1)$ with $\sum_{j=1}^k s_j>1$ and $k\le K$, (2) gives
$$
 \int z\prod_j a(y_j)\prod_{j<l} b(y_j,y_l)
                    \prod_j1_{\{t_i(y_j)>s_j\}}\,dm^k
              \le k!\exp[-u_i(\textstyle\sum_j s_j-1)] .
$$
The fixed density is integrable. Products of the indicators converge weak-star to the products of the $f_{s_j}$, by testing first on rectangles, then by $L^1$ approximation. It follows that for $m^k$-almost every tuple with mutually allowed pairs,
$$
                              \sum_j T(y_j)\le1 .                          \tag{4}
$$
We need this even for tuples drawn from the higher witness, whose sectors may be singular. Use the following elementary support argument.

Choose refining finite partitions of the active set that generate its Borel sigma field modulo null sets, for example nested dyadic cubes. Off fixed null sets of singletons and pairs, each point is a density point in these partitions of every rational threshold set $\{T>s\}$ to which it belongs, and each allowed pair is a density point in product partitions of $\{g>0\}$. This is conditional expectation convergence for the respective measures $m$ and $m^2$. If an allowed tuple of such points violated (4), discard points with $T=0$ and choose strictly lower positive rational thresholds still summing to more than one. Independently sample each coordinate according to $m$ in its small partition cell. The probability of meeting all thresholds and keeping all pairs allowed tends to one by the union bound. This contradicts (4) for product samples.

The exceptional singleton sets here depend on the sequence and $T$, but $\bar P_{x_i}$ has absolutely continuous first moment for each $i$. For pairs the only density-point condition concerns **the fixed set** $\{g>0\}$. Include that fixed pair exception when initially choosing all $x_i$ from a full-measure set, using the higher factorial density. Thus (4) holds $\bar P_{x_i}$-almost surely even though a conditional pair marginal need not have a density. We conclude
$$
                 \limsup_i\int t_i(y)g(x_i,y)\,d\bar m(y)\le1,              \tag{5}
$$
since $\int(t_i-T)_+d\bar m\to0$, the integrands are bounded by one and the first moments of $\bar P_{x_i}$ are uniformly absolutely continuous with uniformly bounded mass.

Choose $\eta>0$ with $\int_{\{\theta>1-\eta\}}g(x_i,y)\,d\bar m(y)<1/4$ uniformly in $i$. Equations (3) and (5) are incompatible because the integral in (3) is bounded by $1-\eta$ times the integral in (5) plus $\eta/4$. This proves the claimed positive essential lower bound on $a$.

## 3. Consequences

Now (1) gives $b\le C' g$. When $g$ is bounded, conversely the factorial density of pairs is
$$
 g(x,y)=a(x)a(y)b(x,y)
         \int\prod_{w\in S} b(x,w)b(y,w)\,dP(S)
                   \le C'' b(x,y)
$$
by the cap. This proves the claimed comparabilities.

For general (U), $\log a$ is bounded and $\log^+ b$ is integrable against $g\,dm\,dm$ by $b\le C'g$. Also $\log^-(dP/d\Pi_m)$ has finite expectation under $P$ since $t\log^-t$ is bounded on $[0,\infty)$. In the log-density formula we may therefore bound the sum of the negative parts of the pair logs by an integrable constant plus this negative part and the sum of the positive pair logs. Taking expectations gives integrability of $|\log b|$ against $g\,dm\,dm$ on the allowed pairs. The log density of $P$ relative to the Poisson law $\Pi_m$ now has the same finite expectation under every realizing law, by the first two moments. Zeros of the factors are avoided by those laws. Therefore for every other realization $R$,
$$
                   D(R\Vert\Pi_m)=D(R\Vert P)+D(P\Vert\Pi_m).
$$
The identity includes singular $R$ by absolute continuity of $P$ with respect to $\Pi_m$. It proves uniqueness of the optimizing law and hence of any Gibbs realization. Its vacuum, singleton and pair sectors recover both factors. On changing from $\Pi_m$ to unit intensity the entropy cost changes by the fixed constant $|\Lambda|-m(\Lambda)+\int\log\rho_1\,dm$ when finite, giving the last assertion. For zero target intensity the only law is the vacuum.

If $\int\rho_1\log^+\rho_1\,dx=\infty$, every realization has infinite cost against unit Poisson. Indeed map each configuration to one uniformly chosen point with probability $|X|/K$, and to a cemetery state otherwise, always using the latter for $|X|>K$. The output under each realization has site measure $m/K$ and under unit Poisson a constant multiple of Lebesgue measure. Data processing proves the assertion.
