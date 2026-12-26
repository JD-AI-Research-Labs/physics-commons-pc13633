# A strictly thinned hard-core process with no measurable two-body Gibbs realization

We construct a point process in a bounded interval with a hard core, bounded intensity density and finite entropy integral $\int h\log^+h$ of the ordered second factorial density. Fix the two factorial densities obtained by retaining each point independently with probability $t=999/1000$. They satisfy the required strict higher-density hypothesis, yet **no** one- plus two-body Gibbs law with measurable potentials realizes them. The proof makes no entropy requirement on a hypothetical Gibbs law.

## 1. Cells, labels and higher witness

Let $b_n=(3/5)^n$, $n\ge0$. At each level use seven disjoint intervals called
$$
          A_n,\ B_n,\ C_n^+,\ D_n^+,\ C_n^-,\ D_n^-,\ E_n .
$$
Each has length $b_n/100$. Put each of the seven types in its own band $[3i,3i+1/2)$, $0\le i<7$, in $[0,24]$. At a fixed level write $A,B,E$ for the corresponding cells and, for $s=+,-$, write $C,D$ for $C_n^s,D_n^s$ and $F$ for $A_{n+1}$ when $s=+$ or $B_{n+1}$ when $s=-$.

At level $n$ choose an odd integer $N=N_n$ and a nonempty progression-free set $S=S_n$ in $\mathbb Z/N$. Put $\delta=|S|/N$. We require
$$
                         \frac{1}{N\delta^4}\le e^{-(9/4)^n},\qquad \log(1/\delta)=O((3/2)^n).             \tag{13}
$$
This is possible by [the digit construction](proof.md#2-a-restriction-inside-each-triangle). With $J$ digits, $m=2^J$, $N=4(2m)^J+1$, take a largest constant squared-norm layer of $\{0,\ldots,m-1\}^J$ in base $2m$. Then $\log N=(\log 2)J^2+O(J)$ and $\log(1/\delta)=O(J)$, so take $J=\lceil K(3/2)^n\rceil$ with a sufficiently large common $K$. Partition each of $A,B$ into $N$ equal subintervals labeled by the group. Partition $C,D$ of each sign into $N^2$ equal subintervals labeled by two group coordinates. The cell $E$ needs no labels.

Define the higher witness by the following **raw** masses. Take the vacuum with mass one. At level $n$, put $b=b_n$ and use this list.

| Occupied cells | Mass per sector | Multiplicity rule |
|---|---:|---|
| $ABCD$ | $b$ | once for each sign |
| $AE,BE$ | $10b$ each | once, shared between signs |
| $CF,DF$ | $10b$ each | for each sign |
| singletons $C,D$ | $10b$ each | for each sign |
| singleton $E$ | $10b$ | once |

For $ABCD$ sample $(i,a),(j,d)$ independently uniformly from $(\mathbb Z/N)\times S$ and take labels
$$
          i,\quad j,\quad (i+a,j+d),\quad (i+2a,j+2d)
$$
in that order. Sample positions independently uniformly within the indicated label intervals. In all other rows sample independent uniform positions in the full cells. Divide by the common finite total $Z$. There is at most one point of any type, so the distance between points is at least one. Every individual cell has uniform marginal, with mass $O(b_n)$, proving bounded intensity.

Write $\rho,h$ for the target intensity and ordered second factorial density after thinning. Thus the original densities are $\rho/t,h/t^2$, with the same $G_2=h/(\rho\otimes\rho)$ on active pairs of sites. Put $G_2=0$ when the denominator vanishes. Denote the target probabilities of occupying a cell and of occupying both indicated cells by $R_X$ and $H_{XY}$. These are obtained by multiplying the raw incidences by $t/Z$ and $t^2/Z$ respectively.

## 2. Forced sectors

Any realizing process uses only cliques of the graph with edges from $ABCD, ABE, CDF$ at the indicated levels and signs. This follows by the zeros of $\rho,h$, including the exclusion of two points in one cell. These are precisely the maximal cliques. Indeed $E$ has neighbors $A,B$. A cell $C$ or $D$ has the other one as neighbor and the three neighbors $A,B,F$, among which only $A,B$ are adjacent. The remaining graph on all $A,B$ cells is just a matching. Thus at most four points occur.

The $AB$ pair is unrestricted. For $AC,AD,BC,BD,CD$ the pair labels must lie in the appropriate projections of the displayed four labels. They have relative area $\delta$ for each of the first four pairs and $\delta^2$ for $CD$, with uniform densities there by oddness of $N$. An allowed $CD$ pair has exactly **one** label that can serve as $A$ in an allowed $ACD$ triangle. In fact the increments from $A$ to the first coordinate of $C$ and from there to the first coordinate of $D$ are in $S$. Their average must also be in $S$ by the $AD$ restriction. They must be equal. The same holds for $B$ using the second coordinates.

Each level contributes boundedly many oriented pairs, with masses $O(b_n)$ and densities at most $O(1/(b_n\delta^2))$ on their masks. Consequently $\int h\log^+ h<\infty$ by (13) and $(3/5)(3/2)<1$. This applies also to the higher pair density.

Write $p_X$ for a singleton sector probability, $e_{XY}$ for the probability of exactly the pair $XY$, and $q_{XYZ},q_{XYZW}$ similarly for larger sectors. A cell of type $C$ or $D$ satisfies
$$
 p_C\ge R_C-\sum_Y H_{CY}=(21t-13t^2)b/Z\ge c b,\qquad
 p_D\ge c b.                                                         \tag{14}
$$
Here and below $c>0$ and implicit constants are uniform in the level. Since a larger sector containing $AE$ must use $AB$, and a larger one containing $CF$ must use $CD$,
$$
        e_{AE},e_{BE}\ge8t^2 b/Z,\qquad
        e_{CF},e_{DF}\ge9t^2 b/Z.                                     \tag{15}
$$

There is a positive lower bound on the amount of costly clustering at every level. Count $\sum_Y H_{AY}-R_A$. A singleton contributes $-1$ on its event, a pair zero, a triple one and a four-point sector two. All sectors containing $AB$ contribute at most $H_{AB}$ plus one extra copy of each $ABCD$ sector. The only other triples containing $A$ are the two current $ACD$ sectors and at most one earlier $CDF$ with $F=A$. The latter costs at most $t^2 b_{n-1}/Z$ by the earlier $CD$ moment. Taking $b_{-1}=0$ gives
$$
\begin{aligned}
 \sum_{s=\pm}(q_{ACD}+q_{ABCD})
 &\ge\sum_Y H_{AY}-R_A-H_{AB}-t^2 b_{n-1}/Z\\
 &=\big[(14t^2-12t)b-(20t(1-t)+t^2)b_{n-1}\big]/Z
 \ \ge\ b/(4Z).                                                     \tag{16}
\end{aligned}
$$
Indeed $R_A=t(12b+20b_{n-1})/Z$ and $\sum_Y H_{AY}=t^2(16b+20b_{n-1})/Z$.

## 3. Local symmetry of any Gibbs realization

Suppose there is a Gibbs realization $P$ with measurable potentials finite apart from exclusions. Its vacuum probability $z$ is positive. We justify carefully that it must respect symmetries involving finitely many cells. Global uniqueness is neither assumed nor needed.

Use [the Palm argument in bounded §§1–2](bounded.md#1-conditional-densities-and-a-possible-divergence) on any **one fixed cell** $I$. Indeed $g=G_2$ is bounded on $I\times\Lambda$, since $I$ has finitely many neighbors with positive constant intensities and the label partitions are finite. The proof of the positive lower bound on the one-body factor there uses the uniform row hypothesis only along the proposed sequence of sites $x_i\in I$. It needs no entropy integral. Specifically the reduced Palm intensities along this sequence are dominated by a fixed multiple of the reference intensity, and the threshold product test there uses only the fixed integrable sector densities of $P$. The density-point exception for the higher law concerns just $\{g>0\}$. Thus the factor $a$ relative to $\rho\,dx$ is bounded above and away from zero on each cell separately. In particular every singleton sector has positive mass.

By (1) of that proof the pair factor is bounded above on all rows from each fixed cell, using the lower bounds for its finitely many neighbors. The pair formula in [bounded §3](bounded.md#3-consequences) then bounds $g(x,y)$ above by a finite constant times the pair factor on each fixed pair of cells. Hence that factor is also bounded below on its positive set there, since each positive mask value of $g$ on a fixed pair is bounded below.

For a measure-preserving transformation of the intervals preserving $\rho,h$ and acting on finitely many cells, let $P'$ be its image law. Use only invertible transformations modulo null sets. The log-density ratio of $P,P'$ is bounded on their common support. Indeed only finitely many cells and incident edges have changed, and the preceding bounds apply also to the one-body factors for Lebesgue reference, since $\rho$ is constant positive in each cell. The ratio's logarithm is a sum of site and pair terms. Its expectations under $P$ and $P'$ are equal by their moments, so
$$
                      D(P\Vert P')+D(P'\Vert P)=0.
$$
This forces invariance. The argument does not assert global integrability of the original potentials.

Translations modulo the length of any label interval, and within $E$, leave the moments invariant. At any single level we may simultaneously translate the label of $A$ and the first label coordinates of all $C,D$ there by a fixed group element. Independently translate $B$ and the second coordinates. These transformations preserve the moments. Invariance gives uniform singleton positions and uniform independent positions on each of $AB,AE,BE,CF,DF$ in their exact pair sectors. Indeed the two endpoint labels on $CF,DF$ can be translated independently by using the different levels. Invariance within label intervals gives uniformity by averaging the separate translations.

Finally swap $A_n,B_n$, preserving labels and relative positions, and interchange the two label coordinates of every $C,D$ at level $n$. If $n>0$, simultaneously exchange the plus and minus $C,D$ cells of level $n-1$, keeping their labels. This preserves all moments, including the incident $CF,DF$ pairs from the preceding level. Hence
$$
                         p_A=p_B=:u_n>0,\qquad p_F=u_{n+1}.           \tag{17}
$$

## 4. Incompatible Gibbs products

Use normalized uniform measure on each cell as site reference. Write $f_X,f_{XY}$ for the exact singleton and pair sector densities in these coordinates. For distinct occupied cells the Gibbs density in a sector of size $k$ equals
$$
            z^{\binom{k-1}{2}}
            \frac{\prod_{i<j} f_{X_iX_j}}
                 {\prod_i f_{X_i}^{\,k-2}} .                        \tag{18}
$$
This follows by eliminating the individual factors using the low sectors. There is no factorial factor when the cells index the coordinates.

Apply (18) to $ABE$ and $CDF$. Because the other two pair densities in each triple are constant by §3, integration yields
$$
 \frac{z e_{AB}e_{AE}e_{BE}}{u_n^2 p_E}=q_{ABE}\le H_{AB},\qquad
 \frac{z e_{CD}e_{CF}e_{DF}}{p_C p_D u_{n+1}}=q_{CDF}\le H_{CD}.
$$
Every displayed $H$ and $p$ here is $O(b)$ by the cell incidences. From (15) it follows that
$$
                  e_{AB}\le C_0 u_n^2,\qquad
                  e_{CD}\le C_0 b u_{n+1}.                         \tag{19}
$$
Constants may depend on $P$ through $z$, but not on $n$.

For the other four cross pairs $AC,AD,BC,BD$ the sector densities are bounded by $C_1 b/\delta$ on their masks, by their factorial densities. Fix an allowed $CD$ pair. The fraction of the $A$ cell satisfying both masks to this pair is $1/N$. In the four-point integral the **mass** of the matching label pair $A,B$ under $f_{AB}$ is $e_{AB}/N^2$, by uniformity on the full product. Using (14), (18) and then (19) gives
$$
\begin{aligned}
 q_{ACD}&\le \frac{z(C_1 b/\delta)^2 e_{CD}}{N u_n p_C p_D}
        \le \frac{C_2 b u_{n+1}}{N\delta^2 u_n},\\
 q_{ABCD}&\le\frac{z^3(C_1 b/\delta)^4 e_{AB}e_{CD}}
                     {N^2 u_n^4 p_C^2p_D^2}
        \le \frac{C_3 b u_{n+1}}{N^2\delta^4 u_n^2}.
\end{aligned}
$$
Thus by (13), (16) and $0<u_n,\delta\le1$,
$$
                        u_n^2\le C_4 e^{-(9/4)^n} u_{n+1}.              \tag{20}
$$
Put $l_n=-\log u_n\ge0$. Iteration gives
$$
             l_0\ge \sum_{j=0}^{k-1}2^{-j-1}((9/4)^j-\log C_4)
                          +2^{-k}l_k .
$$
The right side tends to infinity, contradicting $u_0>0$. This rules out every measurable Gibbs realization in the stated class.


## 5. A radial version

For nonexistence alone, one can also take $G_2$ to depend only on distance. Here the intensity is inhomogeneous and we do not claim the preceding bounds on the intensity and pair entropy.

Call each label subinterval, and each individual $E$ cell, a microscopic interval. Their allowed-pair graph is locally finite. In fact each level has finitely many labels and can interact only with its own or a neighboring level. Reposition these intervals in the seven bands and allow their lengths to shrink. This change, performed by a separate affine bijection on each interval, preserves the inverse problem in both directions. The factorial measures are pushed forward under the bijections and the Jacobians for a Gibbs law are absorbed in the one-body factor. The hard core is preserved since every allowed pair uses different bands.

Here are details ensuring that distances encode all allowed pairs. In each band take a sequence of distinct interior centers, one per microscopic interval there, converging to a different interior point in that band. Require all centers together with the seven limit points to be linearly independent over the rationals. This can be done by first choosing the limit points and then choosing each center in a suitably small neighborhood while avoiding a countable span. Distances of unordered pairs of distinct members of this enlarged set are unique.

The closure of the allowed center distances can add only distances between **two limit points**. Indeed for any sequence of distinct allowed pairs, local finiteness forces both endpoints to leave every finite set. For each fixed center $x$, distances from $x$ to centers of nonneighbors, including distance zero, therefore have compact closure disjoint from the closure of allowed distances. The only possible new values for the former set are distances from $x$ to a limit point. Also each of the finitely many allowed distances involving $x$ is isolated from every other center-pair distance. To see the last statement, any sequence of other pairs approaching it would have a subsequence with a limit point as at least one endpoint, contradicting uniqueness of the positive distance.

Choose the interval radius at each center smaller than one tenth of these positive separation gaps for that center, and small enough for disjoint intervals within the bands. For a comparison of an allowed pair with any different pair, every involved radius is at most one tenth of the center-distance gap by the construction. Thus the whole distance interval of each allowed pair is disjoint from that of every other pair. Assign the corresponding constant value of $G_2$ on it and zero on unused distances. This gives a measurable function of distance with hard core 1. Its values on pairs involving inactive sites do not affect either set of prescribed moments.
