# Two distinct Gibbs laws with the same first two densities

Let $\Pi$ denote the unit-intensity Poisson probability on $\Lambda=[0,24]$. We give two probability measures $P,Q$ on finite configurations in $\Lambda$. They have the same intensity density $\rho$ and the same **ordered** second factorial density $h$. Both have a density with respect to $\Pi$ proportional to
$$
          \exp\left(-\sum_{x\in X}\phi_1(x)
                    -\sum_{\{x,y\}\subset X}\phi_2(x,y)\right)
$$
with measurable potentials, finite wherever the corresponding one- or two-point density is positive and $+\infty$ on exclusions. The potentials differ on sets of positive intensity, and $P\ne Q$.

The data have hard core 1, $\rho$ bounded, $\int h\log^+h<\infty$ and a realization at uniform strictly higher density with unchanged $G_2$. We also show that all realizations have infinite relative entropy with respect to $\Pi$.

## 1. Cells and edges

Use two disjoint copies, indexed by $s\in\{1,-1\}$, of a countable graph. Within a copy the vertices are $(n,j)$, $n\ge0$, $j\in\mathbb Z/5$. Insert all three edges of each triangle
$$
           T_{n,j}=\big((n,j),(n,j+1),(n+1,2j)\big).
$$
Use no other edges. These triangles are edge-disjoint and there are no other triangles. Indeed within a level there is just a five-cycle. A newer vertex has one adjacent pair of parents. An older vertex at index $j$ has children $2j$ and $2j-2$, which are nonadjacent. In particular there are no cliques of size four.

Write
$$
 b_{-1}=0,\qquad b_n=(3/5)^n,\qquad d_n=2b_n-b_{n-1}
 \quad(n\ge0).
$$
Thus $d_0=2$ and $d_n=b_n/3$ for $n\ge1$. Represent each vertex $v$ at level $n$ by a disjoint half-open interval $I_v$ of length $\ell_n=b_n/100$. Ensure adjacent vertices are separated by at least 1. For example greedily color the degree-six graph with seven colors and pack each color into a separate band $[3i,3i+1/2)$, $0\le i<7$. The total length of all intervals is $1/4$. The inactive complement is forbidden. Permit at most one point in a cell and only pairs of points in adjacent cells, subject to the additional restriction below.

## 2. A restriction inside each triangle

To every triangle of level $n$ associate the group $\mathbb Z/N_n$ with $N_n$ odd and a nonempty set $A_n$ with no nonconstant three-term arithmetic progression in this group. In each cell, a point has a separate label in the relevant group for **each** incident triangle. Use a partition into equal subintervals indexed by the Cartesian product of these labels. A uniform point in that cell therefore has independent uniform labels. There are at most three incident triangles per cell.

On the three edges of a triangle, allow exactly the respective pair projections of
$$
      (i,i+a,i+2a),\qquad i\in\mathbb Z/N_n,\quad a\in A_n,        \tag{1}
$$
using just its own label at each point, in the displayed order of $T_{n,j}$. The three pair restrictions together imply (1), since the first and second increments have average equal to half the total increment, and all three are in $A_n$. Each allowed pair has exactly one completion **in these labels**. The allowed fractions of a pair and of a triple of cells, under uniform points, are
$$
       \delta_n=\frac{|A_n|}{N_n},\qquad
       \tau_n=\frac{|A_n|}{N_n^2},\qquad
       F_n=\frac{\tau_n}{\delta_n^3}=\frac{N_n}{|A_n|^2}.            \tag{2}
$$
Each uniform allowed triple projects to a uniform allowed pair on each edge. Every single-cell projection is uniform.

We record choices with
$$
 \begin{split}
 J_n&=\lceil K(3/2)^n\rceil,\qquad
 \log(1/\delta_n)=O(J_n),\qquad \log(1/\tau_n)\asymp J_n^2,\\
 F_0&\le e^{-20},\qquad F_n\le e^{-20(n+1)}F_{n-1}^2\quad(n\ge1).
 \end{split}                                                     \tag{3}
$$
For $J=J_n$, put $m=2^J$, $B=2m$, $N_n=4B^J+1$. Choose a largest layer of constant squared Euclidean norm in $\{0,\dots,m-1\}^J$ and read its vectors as integers in base $B$. Three-term progressions among the resulting residues are ordinary progressions by the size of $N_n$, hence coordinatewise by absence of carries. Strict convexity of the squared norm excludes nonconstant progressions. The layer has size between $m^J/(Jm^2+1)$ and $m^J$. Thus $-\log F_n=(\log 2)J_n^2+O(J_n)$, with the other logarithmic estimates as stated. For $n\ge1$, the main term of $-\log F_n+2\log F_{n-1}$ is $(\log 2)K^2(3/2)^{2n-2}/4$, with error $O(K(3/2)^n)$. A sufficiently large common $K$ gives (3) at every level.

## 3. Specifying a Gibbs law

Use unnormalized masses relative to vacuum mass 1. A sector is indexed by the occupied cells, with one coordinate for each occupied cell. On this chart the Poisson reference is $e^{-|\Lambda|}$ times ordinary product Lebesgue measure. There is no factorial factor, since the cells are distinct.

Give each singleton sector mass $p_v>0$ and each edge in a triangle $T$ mass $e_T>0$, uniformly distributed on the respective allowed sets. To get a Gibbs law, set $e^{-\phi_1(x)}=p_v/|I_v|$ on $I_v$ and $e^{-\phi_2(x,y)}=e_T/(\delta_n p_v p_w)$ on allowed pairs between $v,w$ in $T$ of level $n$. Set forbidden factors to zero. The only other nonzero sectors are the triangles, each uniformly distributed on its allowed set, with forced mass
$$
                 t_T=F_n\,\frac{e_T^3}{\prod_{v\in T}p_v}.          \tag{4}
$$
This follows by multiplying the six factors and integrating. We will have finite total mass.

## 4. A recurrence for two laws

Start with $r_0=1/10$. Choose $r_{n+1}>0$ inductively so that
$$
 U_n=\frac{F_n b_n^3}{(d_n+r_n)^2 r_{n+1}},\qquad
 V_n=\frac{8 F_n b_n^3}{r_n^2(d_{n+1}+r_{n+1})},\qquad
 U_n-V_n=b_n.                                                       \tag{5}
$$
Indeed, the difference as a function of $r_{n+1}$ goes continuously from $+\infty$ to a limit of zero. We claim
$$
 0<r_n\le b_n/10,\qquad 0<V_n\le b_n,\qquad b_n<U_n\le2b_n.
$$
It suffices at each step to have $F_n\le r_n^2d_{n+1}/(8b_n^2)$ to control $V_n$. This holds at zero by (3). Once it holds, (5) gives
$$
 \frac{F_n}{10}\le\frac{F_nb_n^2}{2(d_n+r_n)^2}
     \le r_{n+1}\le\frac{F_nb_n^2}{(d_n+r_n)^2}
     \le 9F_n\le b_{n+1}/10.
$$
Since $d_{n+2}=b_{n+1}/5$, the required bound on $F_{n+1}$ then follows from (3) and $r_{n+1}\ge F_n/10$. This proves the claim by induction.

For $\sigma=s(-1)^n=+1$ use the following masses at level $n$. For $\sigma=-1$ interchange the two rows.

| Law | Singleton at level $n$ | Each edge of $T_{n,j}$ | Triangle $T_{n,j}$ |
|---|---:|---:|---:|
| $P$ | $r_n+d_n$ | $b_n$ | $U_n$ |
| $Q$ | $r_n$ | $2b_n$ | $V_n$ |

The sign at the newer vertex is opposite that at the two older ones, so (5) gives exactly (4) for each row. Each level has boundedly many sectors with masses $O(b_n)$, hence the total mass is finite. Swapping the two copies exchanges the laws at the level of masses, giving the same normalizing constant $Z$ including the vacuum.

## 5. Cancellation at the level of densities

The raw differences $P-Q$ on a singleton, an edge and a triangle at level $n$ are respectively
$$
                   \sigma d_n,\quad -\sigma b_n,\quad \sigma b_n.
$$
On every edge, the second factorial densities coincide because the edge and its unique triangle contributions cancel by the projection property of (1). For a vertex, an incident triangle of level $n$ and its two edges at the vertex give combined difference $-\sigma b_n$. There are two such triangles. If $n>0$ the vertex also belongs to one earlier triangle, giving combined difference $+\sigma b_{n-1}$. Including the singleton gives zero since $d_n=2b_n-b_{n-1}$. Uniformity of the projections gives equality of the first densities pointwise on the cells. Yet even the singleton masses in the table differ.

Call the common densities $\rho,h$ after normalizing. They vanish outside the allowed cells or pairs as appropriate. Set $G_2=h/(\rho\otimes\rho)$ where the denominator is positive and zero elsewhere. Every vertex at level $n$ carries $O(b_n)$ first moment, so $\rho$ is bounded. An oriented edge of level $n$ carries second moment at most $3b_n/Z$ uniformly on a set of area at least $\delta_n\ell_n\ell_{n+1}$. Hence
$$
 \int h\log^+h\ \le C\sum_{n\ge0} b_n(1+n+J_n)<\infty
$$
by $(3/5)(3/2)<1$.

## 6. Uniform slack

Start from $M=(P+Q)/2$. Its singleton mass at any vertex of level $n$ is at least $b_n/(6Z)$ and its vacuum mass is $1/Z$. Write $H(x)=\int h(x,y)\,dy$. By the bound per oriented edge, $\int_{I_v} H\le 6(2b_n+b_{n-1})/Z\le22 b_n/Z$, and $H$ is constant on each cell.

Fix a small $\epsilon>0$ and put $\gamma=(1+\epsilon)^2-1$. Leave the triples unchanged. On each edge sector add $\gamma h(x,y)$ to its probability density in the cell chart, and change the singleton density by
$$
                      \epsilon\rho(x)-\gamma H(x).
$$
The new singleton densities are nonnegative if $22\gamma<1/6$. Adjust the vacuum to keep total mass one. It stays positive for sufficiently small $\epsilon$, since $\rho,h$ are integrable. Each extra edge density contributes at both endpoint cells, hence the new moments are exactly $(1+\epsilon)\rho,(1+\epsilon)^2h$. This realizes the requested higher intensity with the same $G_2$.

## 7. Entropy is infinite for every realizing law

Pair zeros and intensity zeros force every realizing law $R$ to live on the allowed sectors, up to null events. In particular it has at most three points. For a fixed cell $I_v$ let $t_R(v)$ be the total probability of triples occupying it, and $p_R(v)$ its singleton probability. Counting other points in the configuration gives
$$
          t_R(v)-p_R(v)=\int_{I_v}(H-\rho).
$$
The right side can be computed under $M$. A level-$n$ vertex with $n\ge1$ has triple incidence of mass at least $(2b_n+b_{n-1})/(2Z)$, and singleton mass $(r_n+d_n/2)/Z$. Consequently
$$
       t_R(v)\ \ge\ (b_{n-1}-r_n)/Z\ \ge\ c b_{n-1}.
$$
But under $\Pi$ the event of occupying one of these three allowed triangle sectors has probability at most $C\exp(-c'J_{n-1}^2)$ by (2)–(3). The binary relative-entropy bound for this event yields
$$
         D(R\Vert\Pi)\ge c'' b_{n-1} J_{n-1}^2-C'
                             \ \longrightarrow\ \infty,
$$
since $(3/5)(3/2)^2>1$. Thus maximizing $-D$ with extended values gives a tie at $-\infty$. There is no finite-entropy optimizer in this example.
