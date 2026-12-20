# Exact-Palette Rainbow and Transversal Spanning Universality in Random Hypergraphs

- **Author:** Linh V. H. Le (`Unaffiliated, USA`, ORCID `0009-0009-4743-5806`)
- **Repository:** <https://github.com/linh-math-proofs/optimal-palette-and-polylog-rainbow-spanning-universality>
- **Canonical files:** [`RESEARCH_NOTE.pdf`](RESEARCH_NOTE.pdf) · [`RESEARCH_NOTE.tex`](RESEARCH_NOTE.tex) · [`CITATION.cff`](CITATION.cff)

---
## Abstract

For fixed integers $k \ge 3$ and $\Delta \ge 1$ and reals $\lambda > 0$ and $\varepsilon > 0$, let $G \sim G^{(k)}(n, p(n))$ be the binomial random $k$-uniform hypergraph with $p(n) \ge \min(1, n^{-1/\lambda + \varepsilon})$, endowed with independent uniform edge labels $U_e \in [0, 1]$ inducing uniform $Q$-colourings $\chi_Q(e) = \lceil Q U_e \rceil$. We prove that asymptotically almost surely, simultaneously for every $n$-vertex $k$-graph $H$ with maximum degree at most $\Delta$ and $1$-density at most $\lambda$ and every integer $Q \ge \max(1, e(H))$, $(G, \chi_Q)$ contains a rainbow spanning copy of $H$, reaching the exact zero-surplus palette $Q = e(H)$. We also establish spanning transversal universality for independent collections $(G_1, \dots, G_Q)$ at the optimal density $Q^{-1} n^{-1/\lambda + o(1)}$ and stretched-exponential induced-host pattern universality up to $Q \le \exp(n^{14\delta_0})$, matched by Harris-inequality converses. The self-contained proof combines a component-localized single-log cover-probability inequality, dual vertex-and-colour layered-gadget pre-embedding, and a product swap-bijection Lov\'asz Local Lemma.

\setcounter{tocdepth}{1}

## Introduction and Main Results

A central question in probabilistic combinatorics asks when a sparse binomial random $k$-uniform hypergraph $G \sim G^{(k)}(n, p)$ on $[n]$ is simultaneously spanning universal for all $n$-vertex bounded-degree $k$-graphs of bounded $1$-density, and whether every spanning embedding can be realized as a rainbow copy under a random edge-colouring or as a transversal copy across a collection of independent random hypergraphs. For bounded-degree $k$-graphs ($k \ge 3$), Parczyk and Person~\cite{ParczykPerson2016} established uncoloured spanning universality at $p = C(\ln n / n)^{1/\Delta}$; for graphs ($k = 2$), Ferber, Nenadov, and Peter~\cite{FerberNenadovPeter2016} initiated simultaneous rainbow spanning universality, while Joos and Kim~\cite{JoosKim2020} sparked extensive work on rainbow transversals in graph collections. Recently, Campos, Morris, Morris, and Riordan~\cite{CMMR2026} developed a container-based pre-embedding framework and conjectured (Conjecture~5.1) that $p \ge n^{-1/\lambda + \varepsilon}$ suffices for spanning $1$-density universality in $G(n, p)$. In the hypergraph setting $k \ge 3$, our companion paper~\cite{Le2026Hypergraph} resolved spanning $1$-density universality at $p(n) \ge \min(1, n^{-1/\lambda + \varepsilon})$ (Corollary~1.2) and proved simultaneous rainbow spanning universality whenever the palette size satisfies the linear bound $Q \ge 32\Delta 11^{2k} \max(1, e(H))$ (Theorem~1.1).

That multiplicative palette surplus $32\Delta 11^{2k}$ is far from the obvious information-theoretic lower bound $Q \ge e(H)$, and leaves open both the exact zero-surplus boundary $Q = e(H)$ and the transversal model in which each colour class is an independent random hypergraph $G_c \sim G^{(k)}(n, p_c)$. In this paper we close both gaps at the same $1$-density threshold $p \ge n^{-1/\lambda + \varepsilon}$. First, Theorem~(thm:rainbow) lowers the palette floor to the exact theoretical minimum $Q \ge \max(1, e(H))$ simultaneously for every $H$ with $\Delta(H) \le \Delta$ and $m_1(H) \le \lambda$, while also providing a single $Q$-independent copy at sublinear surplus and full pattern realization for sparse and half-active hypergraphs. Second, Theorem~(thm:transversal) establishes exact-size spanning transversal universality across independent collections $(G_1, \dots, G_Q)$ at the sharp threshold $p_0 = Q^{-1} n^{-1/\lambda + o(1)}$, together with stretched-exponential induced-host colour-pattern universality matched by Harris-inequality converses. The exposition is completely self-contained, including a first-principles proof of a component-localized single-log cover-probability inequality (Theorem~(thm:cover)).

### Setup and Main Theorems

Fix an integer $k \ge 3$ and write $K_n^{(k)} := \bigl([n], \binom{[n]}{k}\bigr)$ for the complete $k$-uniform hypergraph on $[n] := \{1, \dots, n\}$. An event sequence holds *asymptotically almost surely* (a.a.s.) if its probability tends to $1$ as $n \to \infty$.

For a finite $k$-uniform hypergraph ($k$-graph) $H = (V(H), E(H))$, we write $v(H) := |V(H)|$, $e(H) := |E(H)|$, and $U(H) := \bigcup_{e \in E(H)} e$ for its active (non-isolated) vertex set (note $|U(H)| \le k e(H)$). Let $d_H(x) := |\{e \in E(H) : x \in e\}|$ be the degree of $x \in V(H)$ and $\Delta(H) := \max_{x \in V(H)} d_H(x)$ (with $\Delta(\emptyset) := 0$). When $v(H) \ge 2$, the *$1$-density* of $H$ is
\[
  m_1(H) \;:=\; \max_{\substack{F \subseteq H \\ v(F) \ge 2}} \frac{e(F)}{v(F) - 1}
\]
(in particular, any single $k$-edge has $1$-density $\frac{1}{k - 1}$, so $e(H) \ge 1$ implies $m_1(H) \ge \frac{1}{k - 1}$).
Define the finite family of bounded-degree, bounded-$1$-density $k$-graphs on $[n]$ by
\[
  \cU_n^{(k)}(\Delta, \lambda) \;:=\; \bigl\{H \text{ on } [n] : H \text{ is } k\text{-uniform},\; \Delta(H) \le \Delta,\; m_1(H) \le \lambda\bigr\}.
\]
Every $n$-vertex $k$-graph $H$ with $\Delta(H) \le \Delta$ and $m_1(H) \le \lambda$ is isomorphic to a member of $\cU_n^{(k)}(\Delta, \lambda)$.

Assign each potential hyperedge $e \in \binom{[n]}{k}$ an independent uniform label $U_e \sim \Unif([0, 1])$ (independent of $G \sim G^{(k)}(n, p)$), and for every integer $Q \ge 1$ define the coupled uniformly random $Q$-colouring
\begin{equation}
  \chi_Q(e) \;:=\; \lceil Q U_e \rceil \in [Q] \qquad (\text{with } \lceil 0 \rceil := 1).
\end{equation}
Given an edge colouring $\chi : E(G) \to [Q]$, we say that $(G, \chi)$ contains a *rainbow (spanning) copy* of $H$ if there is an injection (bijection when $v(H) = |V(G)|$) $\phi : V(H) \hookrightarrow V(G)$ such that $\phi(e) \in E(G)$ for all $e \in E(H)$ and $\chi(\phi(e_1)) \neq \chi(\phi(e_2))$ for all distinct $e_1, e_2 \in E(H)$. Similarly, $(G, \chi)$ *realizes a colour-pattern* $\pi : E(H) \to [Q]$ if there exists such a $\phi$ with $\chi(\phi(e)) = \pi(e)$ for all $e \in E(H)$.

For a collection $\cG = (G_1, \dots, G_Q)$ of $k$-graphs on $V(G)$ and a map $\pi : E(H) \to [Q]$, we say that $\cG$ contains a *$\pi$-patterned (spanning) copy* of $H$ if there is an injection (bijection when $v(H) = |V(G)|$) $\phi : V(H) \hookrightarrow V(G)$ with $\phi(e) \in E(G_{\pi(e)})$ for all $e \in E(H)$. When $\pi : E(H) \hookrightarrow [Q]$ is injective, such a copy is a *(spanning) transversal copy* of $H$.

To state the $Q$-independent separation clause of Theorem~(thm:rainbow), define for any integer $n \ge 1$, real $\delta > 0$, and $k$-graph $H$ the sublinear-surplus palette floor
\begin{equation}
  Q_{\min}(H;\, n, \delta) \;:=\; \begin{cases}
    \max\bigl(1,\, e(H)\bigr), & \text{if } e(H) \le n^{4\delta}, \\
    \bigl\lceil(1 + n^{-4\delta})\,e(H)\bigr\rceil, & \text{if } n^{4\delta} < e(H) \le \frac{n}{4k}, \\
    \bigl\lceil(1 + n^{-\delta})\,e(H)\bigr\rceil, & \text{if } e(H) > \max\bigl(n^{4\delta},\, \frac{n}{4k}\bigr).
  \end{cases}
\end{equation}

**Theorem (Exact-Palette Rainbow Spanning Universality).** 
Fix integers $k \ge 3$ and $\Delta \ge 1$ (in particular $\Delta \ge 2$), and real numbers $\lambda > 0$ (in particular $\lambda \ge 1$ and all $\lambda \ge \frac{1}{k - 1}$) and $\varepsilon > 0$. Set
\[
  \delta_0(\lambda, \varepsilon) \;:=\; \frac{1}{20}\min\!\left(\varepsilon,\; \frac{1}{2\lambda},\; \frac{1}{2}\right) > 0.
\]
Let $G \sim G^{(k)}(n, p(n))$ with $p(n) \ge \min\bigl(1, n^{-1/\lambda + \varepsilon}\bigr)$, and assign each $e \in \binom{[n]}{k}$ (independently of $G$) an independent uniform label $U_e \sim \Unif([0, 1])$, inducing $\chi_Q$ as in~(eq:coupled-colouring). Then for all sufficiently large $n \ge n_*(k, \Delta, \lambda, \varepsilon)$, with probability at least $1 - \exp\bigl(-\frac{1}{5} n^{8\delta_0}\bigr)$ (and hence a.a.s.), simultaneously for every $H \in \cU_n^{(k)}(\Delta, \lambda)$:

  
- *(Exact zero-surplus palette)* Simultaneously for every integer $Q \ge \max\bigl(1, e(H)\bigr)$---in particular at the exact theoretical minimum palette $Q = e(H)$ for every $H$ with $e(H) \ge 1$, including $e(H) = \Theta(n)$---the coloured hypergraph $(G, \chi_Q)$ contains a $\chi_Q$-rainbow spanning copy $\phi_{H, Q}(H) \subseteq G$.

  
- *($Q$-independent sublinear-surplus spanning copy)* $G$ contains a single spanning copy $\phi_H(H) \subseteq G$ whose edge labels satisfy $|U_{\phi_H(e_1)} - U_{\phi_H(e_2)}| > 1 / Q_{\min}(H; n, \delta_0)$ (with $Q_{\min}$ from~(eq:Qmin)) for all distinct $e_1, e_2 \in E(H)$, so that $\phi_H$ is simultaneously $\chi_Q$-rainbow across every integer $Q \ge Q_{\min}(H; n, \delta_0)$.

  
- *(Prescribed rainbow bijections and arbitrary colour-patterns)* Whenever $1 \le e(H) \le n^{4\delta_0}$---and when $\Delta = 1$, across all $1 \le e(H) \le \lfloor n / k \rfloor$---for every bijection $\sigma_0 : E(H) \xrightarrow{\sim} [e(H)]$, $G$ contains a spanning copy $\phi_{H, \sigma_0}(H) \subseteq G$ with $\chi_{e(H)}(\phi_{H, \sigma_0}(e)) = \sigma_0(e)$ for all $e \in E(H)$ and pairwise label separation exceeding $1 / e(H)$ whenever $1 \le e(H) \le n^{4\delta_0}$. Whenever $|U(H)| \le \frac{n}{2}$ and $1 \le Q \le n^{8\delta_0}$, $(G, \chi_Q)$ realizes every arbitrary colour-pattern $\pi : E(H) \to [Q]$.

Moreover, setting $\varepsilon_1 := \min(\varepsilon, 1/\lambda)$, for any fixed $\eta \in (0, \varepsilon_1)$ ($\eta_0 := \min(\eta, 1)$) and all $n \ge n_{\mathrm{pres}}(k, \Delta, \eta_0)$, with probability at least $1 - \exp\bigl(-\frac{2}{3k} n^{1 + 2\eta_0/5}\bigr)$, $(G, \mathbf{U})$ simultaneously realizes every map $\pi : E(H) \to [Q]$ under $\chi_Q$ across all $H \in \cU_n^{(k)}(\Delta, \lambda)$ with $|U(H)| \le \frac{n}{2}$ and all $1 \le Q \le n^{\varepsilon_1 - \eta}$, and (when $\eta < \varepsilon_1 / 2$) every bijection $\sigma_0 : E(H) \xrightarrow{\sim} [e(H)]$ with pairwise label separation exceeding $1 / e(H)$ across all $1 \le e(H) \le \min\bigl(\frac{n}{2k}, n^{\varepsilon_1/2 - \eta}\bigr)$.

**Theorem (Transversal Spanning Universality in Random Hypergraph Collections).** 
Fix integers $k \ge 3$ and $\Delta \ge 1$, and real numbers $\lambda > 0$ and $\varepsilon > 0$. Set $\delta_0 := \delta_0(\lambda, \varepsilon)$ as in Theorem~(thm:rainbow), and let $\cG = (G_1, \dots, G_Q)$ be a collection of $Q = Q(n) \ge 1$ independent binomial random $k$-graphs $G_c \sim G^{(k)}(n, p_c)$ on $[n]$.

  
- *(Exact-size spanning transversal universality)* If $\min_{c \in [Q]} p_c \ge \min\bigl(1,\, \frac{2}{Q}\,n^{-1/\lambda + \varepsilon}\bigr)$ for $n \ge n_*(k, \Delta, \lambda, \varepsilon)$, then with probability at least $1 - \exp\bigl(-\frac{1}{5} n^{8\delta_0}\bigr)$, simultaneously for every $H \in \cU_n^{(k)}(\Delta, \lambda)$ satisfying $e(H) \le Q$ (including the exact zero-surplus boundary $Q = e(H)$, uniformly across all $Q \ge 1$), $\cG$ contains a spanning transversal copy of $H$.

  Conversely, let $F^*$ be any $1$-balanced finite $k$-graph with $v^* := v(F^*) \ge k$, $e^* := e(F^*) \ge 1$, $\Delta(F^*) \le \Delta$, and $\lambda = m_1(F^*) = \frac{e^*}{v^* - 1}$, and set $H_n^* := \lfloor n / v^* \rfloor F^* \sqcup \overline{K}_{n \bmod v^*}$. If $p_1 = \dots = p_Q = p_0$, then for every $n \ge v^*$,
  \[
    \PP\bigl(\cG \text{ contains a spanning transversal copy of } H_n^*\bigr) \;\le\; 2 v^*\bigl(n^{1/\lambda}\,Q p_0\bigr)^{e^*},
  \]
  which tends to $0$ whenever $Q p_0 = o\bigl(n^{-1/\lambda}\bigr)$, thereby pinning the threshold at $p_0 = Q^{-1} n^{-1/\lambda + o(1)}$.
  
- *(Stretched-exponential induced-host pattern universality and Harris ceilings)* Fix $\alpha, \eta \in (0, 1)$, and suppose $\min_{c \in [Q]} p_c \ge \min\bigl(1, n^{-1/\lambda + \varepsilon}\bigr)$ and $1 \le Q \le \lfloor \exp(n^{14\delta_0}) \rfloor$ (in particular, any polynomial $Q = n^C$). For all $n \ge n_{\mathrm{res}}(k, \Delta, \lambda, \varepsilon, \alpha, \eta)$, with probability at least $1 - \exp\bigl(-\frac{1}{k} n^{1 + 16\delta_0}\bigr)$, simultaneously for every vertex subset $U_{\mathrm{host}} \subseteq [n]$ with $|U_{\mathrm{host}}| \ge \alpha n$, every $k$-graph $H$ on at most $(1 - \eta)|U_{\mathrm{host}}|$ vertices with $\Delta(H) \le \Delta$ and $m_1(H) \le \lambda$, and every arbitrary colour-pattern $\pi : E(H) \to [Q]$, the induced collection $\cG[U_{\mathrm{host}}]$ contains a $\pi$-patterned copy of $H$.

  Conversely, let $F^*$ be any $1$-balanced finite $k$-graph as in part~\textup{(a)} and set $p_1 = \dots = p_Q = p$:
  

    
- for general $p = p(n)$, the constant pattern $\pi \equiv 1$ on $U_{\mathrm{host}} = [n]$ forces $p \ge n^{-1/\lambda + o(1)}$: taking $m := \lfloor (1 - \eta) n \rfloor$ and $H_m^* := \lfloor m / v^* \rfloor F^* \sqcup \overline{K}_{m \bmod v^*}$, we have $\PP(H_m^* \subseteq G_1) \le \frac{2 v^*}{1 - \eta}\bigl(n^{1/\lambda} p\bigr)^{e^*} \to 0$ whenever $p = o(n^{-1/\lambda})$ (for all $n \ge 2 v^* / (1 - \eta)$);
    
- when $p = n^{-1/\lambda + \varepsilon}$ with $0 < \varepsilon < 1/e^*$ and $Q \ge \exp\bigl(3 n^{1 + e^* \varepsilon}\bigr)$, a.a.s.\ some $G_c$ is $F^*$-free, forbidding $\pi \equiv c$ on every $H \supseteq F^*$ (with $v(H) \le (1 - \eta)n$);
    
- when $p = n^{-1/\lambda + \varepsilon}$ with $0 < \varepsilon < 1/e^*$, spanning pattern universality fails both after $o(n)$ vertex deletions (already for $\pi \equiv 1$) and on the full host $U_{\mathrm{host}} = [n]$ whenever $Q \ge \exp\bigl(3 (v^*)^2 n^{e^* \varepsilon}\bigr)$, where a.a.s.\ some $G_c$ has no copy of $F^*$ meeting $\{1, \dots, v^*\}$, forbidding $H_n^* \subseteq G_c$.
  

### Conceptual Intuition and Proof Architecture

Two distinct obstructions block standard rainbow-embedding arguments at the exact zero-surplus boundary $Q = e(H)$. First, in the linear-palette proof of our companion paper~\cite{Le2026Hypergraph}, rainbow injectivity is enforced by adding pairwise colour-collision bad events to a vertex-only Lu--Sz\'ekely Local Lemma~\cite{LuSzekely2007}; the resulting neighbourhood sum around a target vertex scales like $2\Delta 11^{2k} e(H) / Q$, which exceeds $1$ as soon as $Q / e(H) < 2\Delta 11^{2k}$. Second, when $H$ is spanning with $m = e(H) = \Theta(n)$ edges and $Q = m$, *every* vertex in $[n]$ and *every* colour in $[Q]$ must be used in the final embedding. In a two-round container argument $G_* = G_1 \sqcup G_2$, a hypothetical small cover $\cC$ of the Round-2 residual rainbow copies can concentrate heavy cover weight on up to $o(n)$ host vertices $X_{\mathrm{vert}}$ and up to $o(m)$ palette colours $X_{\mathrm{col}}$; leaving even one heavy vertex or one heavy colour uncovered in Round~1 destroys any local cover-weight lower bound in Round~2.

Setting $\omega := n^{2\delta_0}$, $\delta := \omega^{-1}$, and $\gamma_{\mathrm{res}} := \omega^{-3/4}$, our proof overcomes both barriers via four engines (Figure~(fig:arch)). First, Theorem~(thm:cover) ($C_0 = 4{,}500$) removes the normalized-cover-density ($\delta_{\mathrm{cov}}$) dependence of Campos and Samotij~\cite{CamposSamotij2026} and Campos and Cheng~\cite{CamposCheng2026} and replaces the double-log factor in Theorem~1.6 of Le~\cite{Le2026Hypergraph} by $(\ln N_{\mathrm{cc}})\ln(e r_0)$; we pair it with slot separation (Lemma~(lem:slot-sep)), hybrid domination (Lemma~(lem:hybrid-dom)), and a Product Swap-Bijection LLL (Lemma~(lem:prod-lll)) hard-wiring rainbow injectivity into $\sigma$ with zero collision events. Second, Proposition~(prop:lemmaA) embeds $t$-gadgets in $G_1$ to absorb $X_{\mathrm{vert}} \subseteq \phi_0(W_\bullet)$ and either absorb $X_{\mathrm{col}}$ (exact mode) or land in $(0, \gamma_{\mathrm{res}}]$ (bin mode). Third, Lemma~(lem:prod-lll) yields $\tau_{q_{\mathrm{col}}} \ge \frac{2}{k}\delta n$ or $\frac{2}{k}\delta m$ (Propositions~(prop:lemmaB)--(prop:unpre)), combining with Theorem~(thm:cover) and Lemma~(lem:hybrid-dom) for Theorem~(thm:rainbow). Finally, for Theorem~(thm:transversal), an $S_Q$-coupling on $\widetilde{G} = \bigcup_{c=1}^Q G_c'$ reduces Part~(a) to Theorem~(thm:rainbow)(a), while Part~(b) applies Proposition~(prop:unpre)(a) and Theorem~(thm:cover) directly on $E_0 \times \pi(E(H))$, matched by Harris's inequality~\cite{Harris1960}.

Because the Round-1 dual event $\cE_{\mathrm{dual}}(Q)$ cannot be union-bounded over infinitely many palettes $Q \ge e(H)$, the single $Q$-independent copy resolves the entire infinite tail $Q \ge Q_{\min}(H; n, \delta_0)$ at once and collapses the exact-palette union bound to the finite window $Q \in [e(H), Q_{\min}) \subseteq (\omega^2, 2\Delta n / k]$. The piecewise threshold~(eq:Qmin) reflects two structural cutoffs. First, at $e(H) = n^{4\delta_0}$, exact slot separation via Lemma~(lem:slot-sep)(c) thins edge density by $\alpha = 1/e(H)$ on top of the $1/e(H)$ uniform-slot factor, yielding per-colour density $p_*(n)/e(H)^2$; its quadratic loss $1/e(H)^2 \ge n^{-8\delta_0}$ fits within the budgeted $n^{8\delta_0}$ density slack precisely for $e(H) \le n^{4\delta_0}$. Second, at $e(H) = n/(4k)$, sparser hypergraphs satisfy $|U(H)| \le n/4 < n/2$ and permit direct vertex deletion without Round-1 pre-embedding, whereas $e(H) > n/(4k)$ uses Round-1 bin pre-embedding into $(0, \gamma_{\mathrm{res}}]$ with wider surplus $\omega^{-1/2} \gg \gamma_{\mathrm{res}}$.

\begin{figure}[htbp]
\centering
\begin{tikzpicture}[
  >=Stealth,
  node distance=0.45cm and 0.42cm,
  box/.style={draw=black!65, rounded corners=3pt, text width=3.82cm, align=flush left, font=\footnotesize, inner sep=5pt},
  r3box/.style={draw=black!65, rounded corners=3pt, text width=4.38cm, align=flush left, font=\footnotesize, inner sep=5pt},
  widebox/.style={draw=black!65, rounded corners=3pt, text width=5.85cm, align=flush left, font=\footnotesize, inner sep=5pt},
  arr/.style={->, thick, black!70},
  darr/.style={->, thick, dashed, black!65}
]
  \node[box, fill=blue!5] (r1) {\parbox[t][2.95cm][t]{\linewidth}{\raggedright**Sec.~(sec:preembed**: Round-1 Pre-Embed)\\[2pt]
    Embeds $t$-gadgets in $G_1$ absorbing $X_{\mathrm{vert}}$ into $\phi_0(W_\bullet)$, and either absorbing $X_{\mathrm{col}}$ (exact mode) or landing in $(0,\gamma_{\mathrm{res}}]$ (bin mode).}};

  \node[box, fill=teal!5, right=of r1] (r2) {\parbox[t][2.95cm][t]{\linewidth}{\raggedright**Sec.~(sec:cover-bounds**: Cover Bounds)\\[2pt]
    Product LLL (Lem.~(lem:prod-lll)) gives $\tau_{q_{\mathrm{col}}} \ge \frac{2}{k}\delta n$ (dense/host, Props.~(prop:lemmaB)(a), (prop:unpre)) and $\frac{2}{k}\delta m$ (exact, Prop.~(prop:lemmaB)(b)).}};

  \node[r3box, fill=orange!6, right=of r2] (r3) {\parbox[t][2.95cm][t]{\linewidth}{\raggedright**Sec.~(sec:toolbox**: Single-Log Cover)\\[2pt]
    Thm.~(thm:cover) ($C_0 = 4{,}500$) gives failure $e^{-\Omega(n\omega^4)}$ (sparse/med.), $e^{-\Omega(n\omega^{9/2})}$ (dense), $e^{-\Omega(\omega^5 m)}$ (exact, beats $n^{k m}$), and $e^{-\Omega(n\omega^8)}$ (host, beats $e^{(\Delta/k) n \omega^7}$).}};

  \node[widebox, fill=gray!8, below=1.25cm of r1.south west, anchor=north west] (t1) {\parbox[t][1.70cm][t]{\linewidth}{\raggedright**Sec.~(sec:proof-rainbow**: Theorem~\ref{thm:rainbow) (Rainbow)}\\[2pt]
    Exact palette $Q \ge \max(1, e(H))$, $Q$-independent copy for $Q \ge Q_{\min}$, and prescribed patterns.}};

  \node[widebox, fill=purple!5, below=1.25cm of r3.south east, anchor=north east] (t2) {\parbox[t][1.70cm][t]{\linewidth}{\raggedright**Sec.~(sec:proof-transversal**: Theorem~\ref{thm:transversal) (Collections)}\\[2pt]
    Part~(a): $S_Q$-coupling from Thm.~(thm:rainbow)(a); Part~(b): Prop.~(prop:unpre)(a) + Thm.~(thm:cover) directly on $E_0 \times \pi(E(H))$ + Harris.}};

  
  \draw[arr] (r1) -- (r2);

  
  \draw[arr] (r2.south) -- ++(0,-0.55) -| ([xshift=0.55cm]t1.north);
  \draw[arr] ([xshift=-1.45cm]r3.south) -- ++(0,-0.55) -- node[above=1pt, font=\scriptsize, pos=0.45] {via Lem.~(lem:hybrid-dom)} ([yshift=-0.55cm]r2.south);

  
  \draw[arr] (t1) -- node[above=1pt, font=\scriptsize] {$S_Q$} node[below=1pt, font=\scriptsize] {(a)} (t2);

  
  \draw[darr] ([xshift=1.35cm]r3.south) -- node[left=2pt, font=\scriptsize, align=right] {Part~(b): direct\\on $E_0 \times \pi(E(H))$} ([xshift=1.35cm]r3.south |- t2.north);
  \draw[darr] (r2.north) -- ++(0,0.45) -| ([xshift=0.38cm]r3.east |- t2.east) -- (t2.east);
  \node[font=\scriptsize, above=2pt] at ($ (r2.north)!0.5!([xshift=0.38cm]r3.east |- r2.north) + (0,0.45) $) {Part~(b): Prop.~(prop:unpre)(a) (no R1/Lem.~(lem:hybrid-dom))};
\end{tikzpicture}
\caption{Proof architecture: solid arrows show the two-round rainbow chain (combining Propositions~(prop:lemmaB)--(prop:unpre) with Theorem~(thm:cover) via Lemma~(lem:hybrid-dom)) and the $S_Q$-coupling to Theorem~(thm:transversal)(a); dashed arrows show the direct product-space route for Theorem~(thm:transversal)(b).}

\end{figure}

## Probabilistic Toolbox

For a finite ground set $V_0$ and a set family $\cF \subseteq 2^{V_0} \setminus \{\emptyset\}$, define the family of $\cF$-independent sets $\cI(\cF) := \{W \subseteq V_0 : E \nsubseteq W \text{ for all } E \in \cF\}$. Let $V_p = V_p(V_0) \subseteq V_0$ retain each element independently with probability $p \in [0, 1]$, and put $M_p(\cF) := -\ln \PP(V_p \in \cI(\cF))$ for $p \in (0, 1)$. A family $\cC \subseteq 2^{V_0} \setminus \{\emptyset\}$ *covers* $\cF$ if every $E \in \cF$ contains some $S \in \cC$. For $q > 0$, write $w_q(\cC) := \sum_{S \in \cC} q^{|S|}$ and $\tau_q(\cF) := \min\{w_q(\cC) : \cC \text{ covers } \cF\}$ (with $\tau_q(\emptyset) := 0$). Also write $\Min(\cA) := \{A \in \cA : \text{no } A' \in \cA \text{ satisfies } A' \subsetneq A\}$ and $\binom{|V|}{\le j} := \sum_{b=0}^j \binom{|V|}{b}$.

### Self-Contained Single-Log Cover-Probability Inequality

In spanning universality, the normalized cover density $\delta_{\mathrm{cov}} := \tau_q(\cF)/(q|V_0|)$ decays polynomially in $n$. Building on the threshold theorem of Park and Pham~\cite{ParkPham2024}, the hypergraph container inequalities of Campos and Samotij~\cite{CamposSamotij2026}, Campos and Cheng~\cite{CamposCheng2026}, and Campos, Morris, Morris, and Riordan~\cite{CMMR2026} incur a $\delta_{\mathrm{cov}}^{-1}$ factor in the required density ratio $p/q$, which would therefore demand a polynomial $p/q$. The following $\delta_{\mathrm{cov}}$-free inequality eliminates all $\delta_{\mathrm{cov}}$-dependence and scales only as a single logarithm in the largest connected component size $N_{\mathrm{cc}}$.

**Theorem (Component-Localized Single-Log Cover-Probability Inequality).** 
Set $C_0 := 4{,}500$. Let $V_0$ be a finite set, let $r \ge 1$ be an integer, and let $\cF \subseteq 2^{V_0} \setminus \{\emptyset\}$ be an $r$-bounded hypergraph ($|E| \le r$ for all $E \in \cF$). Let $\cF_0 := \Min(\cF)$, decompose $\cF_0 = \bigsqcup_{\alpha \in \cA} \cF_{0, \alpha}$ into its $2$-section connected components (equivalence classes generated by $E \cap E' \neq \emptyset$, with pairwise disjoint active vertex sets $V_\alpha := \bigcup_{E \in \cF_{0, \alpha}} E$), and define
\[
  N_{\mathrm{cc}} \;:=\; \max\bigl(\{2\} \cup \{|V_\alpha| : \alpha \in \cA\}\bigr), \qquad r_0 \;:=\; \max\bigl(\{1\} \cup \{|E| : E \in \cF_0\}\bigr).
\]
For every $q > 0$ and every $p \in (0, 1)$ satisfying
\begin{equation}
  p \;\ge\; \min\!\Bigl(5 r_0,\; C_0 (\ln N_{\mathrm{cc}}) \ln(e r_0)\Bigr)\, q,
\end{equation}
we have
\begin{equation}
  M_p(\cF) \;\ge\; \frac{2\bigl(-\ln(1 - p)\bigr)}{3 q}\,\tau_q(\cF) \;\ge\; \frac{2 p}{3 q}\,\tau_q(\cF),
\end{equation}
or equivalently $\PP\bigl(V_p \in \cI(\cF)\bigr) \le (1 - p)^{\frac{2}{3 q}\tau_q(\cF)} \le \exp\bigl(-\frac{2 p}{3 q}\,\tau_q(\cF)\bigr)$.

To prove Theorem~(thm:cover), we work with the hard-core measure on $\cI(\cH)$ for a finite set $V$, a hypergraph $\cH \subseteq 2^V \setminus \{\emptyset\}$, and $\rho \in (0, 1)$. Set $\lambda_\rho := \frac{\rho}{1 - \rho}$, $Z_{\cH}(\lambda_\rho) := \sum_{Y \in \cI(\cH)} \lambda_\rho^{|Y|} \ge 1$, and $\mu_\rho^{\cH}(Y) := \lambda_\rho^{|Y|} / Z_{\cH}(\lambda_\rho)$, so that $e^{-M_\rho(\cH)} = (1 - \rho)^{|V|} Z_{\cH}(\lambda_\rho)$. For $I \subseteq V$, put $p_I^{\cH, \rho} := \PP_{\mu_\rho^{\cH}}(I \subseteq Y)$. Define the set of blocked vertices $U_{\cH}(Y) := \{u \in V \setminus Y : Y \cup \{u\} \notin \cI(\cH)\}$, the blocking probability $b_v(\cH, \rho) := \PP_{\mu_\rho^{\cH}}(v \in U_{\cH}(Y))$, and the expected number of blocked vertices
\[
  B_\rho(\cH) \;:=\; \sum_{v \in V} b_v(\cH, \rho) \;=\; \EE_{\mu_\rho^{\cH}}\bigl[|U_{\cH}(Y)|\bigr].
\]
Write $\dkl(x \,\|\, y) := x\ln\frac{x}{y} + (1 - x)\ln\frac{1 - x}{1 - y}$ (with $0 \ln 0 := 0$), and introduce the entropy-deficit functionals
\[
  \widetilde{D}(\cH, \rho) \;:=\; B_\rho(\cH) - \frac{M_\rho(\cH)}{-\ln(1 - \rho)}, \qquad D(\cH, \rho) \;:=\; \bigl(-\ln(1 - \rho)\bigr)\,\widetilde{D}(\cH, \rho).
\]
Since $B_\rho$ is the instantaneous slope of $M_\rho$ in the variable $u := -\ln(1 - \rho)$, the nonnegative deficit $\widetilde{D}(\cH, \rho)$ measures excess over average slope; tracking a linear combination $\Psi = \alpha B + \mu_D D$ keeps expected drift non-positive under thinning while letting $D$ pay for the positive $\Delta B$ incurred when branching in the $2$-rule outer tree (Lemma~(lem:outer-tree)).

**Lemma (Hard-core calculus and parent-edge bound).** 
For every finite set $V$, every $\cH \subseteq 2^V \setminus \{\emptyset\}$, and every $\rho \in (0, 1)$:

  
- $b_v(\cH, \rho) = 1 - p_{\{v\}}^{\cH, \rho} / \rho \in [0, 1]$ for all $v \in V$ (in particular $p_{\{v\}}^{\cH, \rho} \le \rho$), and $B_\rho(\cH) = |V| - \EE_{\mu_\rho^{\cH}}[|Y|] / \rho$.
  
- $\frac{d}{d\rho} M_\rho(\cH) = \frac{B_\rho(\cH)}{1 - \rho}$, and $h_{\cH}(u) := M_{1 - e^{-u}}(\cH)$ (with $h_{\cH}(0) := 0$) is continuous on $[0, \infty)$ with $h_{\cH}'(u) = B_{1 - e^{-u}}(\cH)$ on $(0, \infty)$.
  
- $M_\rho(\cH) \le -\ln(1 - \rho)\, B_\rho(\cH)$, so $0 \le \widetilde{D}(\cH, \rho) \le B_\rho(\cH)$ and $D(\cH, \rho) \ge 0$; moreover, $\rho \mapsto \frac{M_\rho(\cH)}{-\ln(1 - \rho)}$ is nondecreasing on $(0, 1)$.
  
- If $\rho \in (0, 2/3]$, then for every $E \in \cH$ and every $q \in (0, \rho]$, we have $q^{|E|} < 2 q\, B_\rho(\cH)$.

**Proof.** 
Write $\mu := \mu_\rho^{\cH}$, $p_v := p_{\{v\}}^{\cH, \rho}$, and $b_v := b_v(\cH, \rho)$.

For~\textup{(a)}, partition $\cI(\cH)$ into $\cI_v^{\mathrm{in}} := \{Y : v \in Y\}$, $\cI_v^{\mathrm{free}} := \{Y : v \notin Y,\, Y \cup \{v\} \in \cI(\cH)\}$, and $\{Y : v \in U_{\cH}(Y)\}$. By downward closure of $\cI(\cH)$, the map $Y \mapsto Y \setminus \{v\}$ bijects $\cI_v^{\mathrm{in}}$ onto $\cI_v^{\mathrm{free}}$ with $\mu(Y) = \lambda_\rho \mu(Y \setminus \{v\})$, giving $\mu(\cI_v^{\mathrm{free}}) = \frac{1 - \rho}{\rho} p_v$ and hence $1 = p_v / \rho + b_v$ (including when $\{v\} \in \cH$, where $p_v = 0$ and $b_v = 1$). Summing over $v \in V$ yields the formula for $B_\rho(\cH)$.

For~\textup{(b)}, differentiating $M_\rho(\cH) = -|V|\ln(1 - \rho) - \ln Z_{\cH}(\lambda_\rho)$ using $\lambda_\rho' = (1 - \rho)^{-2}$ and $(\ln Z_{\cH})' = \EE_\mu[|Y|] / \lambda_\rho$ gives $M_\rho' = B_\rho / (1 - \rho)$. Substituting $\rho = 1 - e^{-u}$ yields $h_{\cH}(u) = |V|u - \ln Z_{\cH}(e^u - 1)$, which is continuous on $[0, \infty)$ with $h_{\cH}'(u) = B_{1 - e^{-u}}(\cH)$.

For~\textup{(c)}, order $V = \{v_1, \dots, v_m\}$ (the case $m = 0$ is trivial) and set $V_{<j} := \{v_1, \dots, v_{j-1}\}$, $V_{\ge j} := \{v_j, \dots, v_m\}$, and $Y_{<j} := Y \cap V_{<j}$. Since $\mu(Y) / V_\rho(Y) = e^{M_\rho(\cH)}$ on $\cI(\cH)$, the KL chain rule gives
\begin{equation}
  M_\rho(\cH) \;=\; \KL(\mu \,\|\, V_\rho) \;=\; \sum_{j=1}^m \EE_\mu\bigl[\dkl(q_j(Y_{<j}) \,\|\, \rho)\bigr],
\end{equation}
where $q_j(Y_{<j}) := \PP_\mu(v_j \in Y \mid Y_{<j})$. Conditioning $Y \cap V_{\ge j}$ on any positive-probability $Y_{<j}$ produces the hard-core measure $\mu_\rho^{\cH'}$ on $V_{\ge j}$ for $\cH' := \Min\{E \setminus Y_{<j} : E \in \cH,\, E \cap V_{<j} \subseteq Y_{<j}\}$, so~\textup{(a)} implies $q_j(Y_{<j}) \in [0, \rho]$. By convexity of $\dkl(\cdot \,\|\, \rho)$ on $[0, \rho]$, we have $\dkl(x \,\|\, \rho) \le (1 - x/\rho)(-\ln(1 - \rho))$. Substituting this into~(eq:kl-chain), averaging, and summing over $j$ gives $M_\rho(\cH) \le -\ln(1 - \rho)\, B_\rho(\cH)$. Differentiating then gives $\frac{d}{d\rho}\bigl(\frac{M_\rho}{-\ln(1 - \rho)}\bigr) = \frac{D(\cH, \rho)}{(1 - \rho)(\ln(1 - \rho))^2} \ge 0$.

For~\textup{(d)}, put $m := |E| \ge 1$. Then $M_\rho(\cH) \ge -\ln(1 - \rho^m) > \rho^m$. By convexity of $-\ln(1 - x)$ on $[0, 2/3]$ and $3^3 = 27 < (5/2)^4 < e^4$, we have $-\ln(1 - \rho) \le \frac{3\ln 3}{2}\rho < 2\rho$. Combining with~\textup{(c)} and $q \le \rho$ yields $2 q B_\rho(\cH) > (\rho/q)^{m-1} q^m \ge q^{|E|}$.

When the edge rank $r_0$ is small compared to $\rho / q$, the following exact minimal-residual bijection yields a nearly lossless cover bound directly from Lemma~(lem:hardcore)(b).

**Lemma (Minimal-residual bijection and small-edge bound).** 
Let $\cG \subseteq 2^V \setminus \{\emptyset\}$ be $r_0$-bounded ($r_0 \ge 1$), and let $q > 0$, $K_{\mathrm{sr}} > \frac{1}{2}$, and $\rho \in (0, 1)$ satisfy $\rho \ge K_{\mathrm{sr}} r_0 q$. Then $M_\rho(\cG) \ge \frac{-\ln(1 - \rho)}{q}\tau_q(\cG)$ if $r_0 = 1$, and for all $r_0 \ge 1$,
\[
  M_\rho(\cG) \;\ge\; \frac{-\ln(1 - \rho)}{M(K_{\mathrm{sr}})\,q}\,\tau_q(\cG), \qquad M(K_{\mathrm{sr}}) \;:=\; \left(1 - \frac{1 + \ln(2 K_{\mathrm{sr}})}{2 K_{\mathrm{sr}}}\right)^{-1}.
\]
In particular:

  
- $M(150) < 1.0229$;
  
- for $K_{\mathrm{sr}} = 5$, $\rho \ge 5 r_0 q$ implies $M_\rho(\cG) \ge \frac{2(-\ln(1 - \rho))}{3 q}\,\tau_q(\cG)$;
  
- for $K_{\mathrm{sr}} = 2$ and $q = \rho / (2 r_0)$, $M_\rho(\cG) \ge \tau_{\rho/(2 r_0)}(\cG)$ for all $\rho \in (0, 1)$ and $r_0 \ge 1$.

**Proof.** 
Assume $\cG \neq \emptyset$ and fix $t \in (0, 1)$. For each $Y \in \cI(\cG)$, the residual family $\cK(Y) := \Min\{E \setminus Y : E \in \cG\}$ covers $\cG$, so $\tau_q(\cG) \le \EE_{\mu_t^{\cG}}[w_q(\cK(Y))]$. For each $Z \notin \cI(\cG)$, set $T(Z) := \bigcap\{E \in \cG : E \subseteq Z\}$ and $\tau(Z) := |T(Z)| \le r_0$.

We claim that $(Y, B) \mapsto (Y \sqcup B, B)$ bijects $\Omega_1 := \{(Y, B) : Y \in \cI(\cG),\, B \in \cK(Y)\}$ onto $\Omega_2 := \{(Z, B) : Z \notin \cI(\cG),\, \emptyset \neq B \subseteq T(Z)\}$ with inverse $(Z, B) \mapsto (Z \setminus B, B)$.

Indeed, if $(Y, B) \in \Omega_1$ with $B = E_0 \setminus Y$, then $E_0 \subseteq Z := Y \sqcup B \notin \cI(\cG)$, and any $E \in \cG$ contained in $Z$ satisfies $\emptyset \neq E \setminus Y \subseteq B$, so minimality forces $E \setminus Y = B$ and hence $B \subseteq T(Z)$. Conversely, if $(Z, B) \in \Omega_2$, then $Y := Z \setminus B \in \cI(\cG)$ (otherwise some $E \subseteq Y \subseteq Z$ gives $B \subseteq T(Z) \subseteq E \subseteq Z \setminus B$), $Z \notin \cI(\cG)$ furnishes $E_0 \in \cG$ inside $Z$ (forcing $E_0 \setminus Y = B$), and any $E \in \cG$ with $E \setminus Y \subseteq B$ lies in $Z$ and hence satisfies $B \subseteq E \setminus Y$, showing $B \in \cK(Y)$.

Because $\{u\} \in \cK(Y)$ holds if and only if $u \in U_{\cG}(Y)$, summing $\lambda_t^{|Y|}$ over pairs with $|B| = 1$ and $\lambda_t^{|Y|} q^{|B|}$ over all of $\Omega_1$ via the bijection with $\Omega_2$ yields the two identities
\begin{equation}
\begin{aligned}
  Z_{\cG}(\lambda_t)\,B_t(\cG) &\;=\; \sum_{Z \notin \cI(\cG)} \tau(Z)\,\lambda_t^{|Z| - 1}, \\
  Z_{\cG}(\lambda_t)\,\EE_{\mu_t^{\cG}}\bigl[w_q(\cK(Y))\bigr] &\;=\; \sum_{Z \notin \cI(\cG)} \lambda_t^{|Z|}\!\left[\left(1 + \frac{q}{\lambda_t}\right)^{\tau(Z)} - 1\right].
\end{aligned}
\end{equation}
Set $u_2 := -\ln(1 - \rho) > \rho$ and $t(u) := 1 - e^{-u}$, so that $\lambda_{t(u)} = e^u - 1 > u$. If $r_0 = 1$, then~(eq:minres-id) and Lemma~(lem:hardcore)(b) give $h_{\cG}'(u) = B_{t(u)}(\cG) \ge \tau_q(\cG) / q$ on $(0, u_2]$, and the mean value theorem on $[0, u_2]$ yields $M_\rho(\cG) \ge \frac{u_2}{q}\tau_q(\cG)$.

If $r_0 \ge 2$, then for every $x > 0$ and every integer $1 \le \tau \le r_0$,
\[
  \frac{(1 + x)^\tau - 1}{\tau x} \;\le\; \frac{(1 + x)^{r_0} - 1}{r_0 x} \;=\; \sum_{j=0}^{r_0 - 1} \frac{(r_0 - 1)\cdots(r_0 - j)}{(j + 1)!}\, x^j \;\le\; \frac{e^{(r_0 - 1)x} - 1}{(r_0 - 1)x}.
\]
Setting $a := (r_0 - 1)q$, monotonicity of $w \mapsto \frac{e^w - 1}{w}$ and the inequality $\frac{w}{e^w - 1} > 1 - \frac{w}{2}$ applied to~(eq:minres-id) at $x = q / \lambda_{t(u)} < q / u$ give $h_{\cG}'(u) > \bigl(1 - \frac{a}{2u}\bigr)\frac{\tau_q(\cG)}{q}$ on $(0, u_2]$. Let $u_1 := \frac{a}{2} < \frac{u_2}{2 K_{\mathrm{sr}}} < u_2$ and $G(u) := u - u_1 \ln u$. Applying the mean value theorem to $h_{\cG} - \frac{\tau_q(\cG)}{q} G$ on $[u_1, u_2]$ (using $h_{\cG}(u_1) \ge 0$) and the fact that $y \mapsto \frac{1 + \ln y}{y}$ decreases on $(1, \infty)$ yields the claimed bound.

Direct evaluation gives~\textup{(a)}--\textup{(c)}: for~\textup{(b)}, $10^3 < e^7$ implies $1 - \frac{1 + \ln 10}{10} > \frac{2}{3}$; for~\textup{(c)}, $r_0 = 1$ gives $\frac{u_2}{\rho/2} > 2$, while $r_0 \ge 2$ gives $\bigl(1 - \frac{1 + \ln 4}{4}\bigr)\cdot 2 r_0 \ge 3 - \ln 4 > 1$ (since $4 < e^2$).

To reduce general edge ranks $r_0$ down to the small-edge regime of Lemma~(lem:small-edge), we iteratively thin the hard-core measure by a small fraction $\gamma$. The crucial structural property is that the entropy-deficit functional $D(\cH, \rho)$ has non-positive expected drift under $\gamma$-thinning.

**Lemma ($\gamma$-thinning and exact zero drift).** 
Let $\cH \subseteq 2^V \setminus \{\emptyset\}$ be an antichain, let $\rho, \gamma \in (0, 1)$, and set $\rho' := \frac{(1 - \gamma)\rho}{1 - \gamma\rho}$. Couple $Y \sim \mu_\rho^{\cH}$ with $A := Y \cap \xi$ for an independent $\xi \sim V_\gamma(V)$, and write $\nu_\gamma$ for the law of $A$. Put $S_{\cH}(A) := U_{\cH}(A)$, $V_A := V \setminus (A \sqcup S_{\cH}(A))$, and $\cH_A := \{F \in \Min\{E \setminus A : E \in \cH\} : |F| \ge 2\}$. Then:

  
- $\cH_A \subseteq 2^{V_A} \setminus \{\emptyset\}$ is an antichain, $(Y \setminus A \mid A) \sim \mu_{\rho'}^{\cH_A}$ on $V_A$, $U_{\cH}(Y) = S_{\cH}(A) \sqcup U_{\cH_A}(Y \setminus A)$, and $B_\rho(\cH) = \EE_{\nu_\gamma}\bigl[|S_{\cH}(A)| + B_{\rho'}(\cH_A)\bigr]$.
  
- $\EE_{\nu_\gamma}\bigl[D(\cH_A, \rho')\bigr] \le D(\cH, \rho)$.

**Proof.** 
For~\textup{(a)}, since $A \in \cI(\cH)$, the family $\Min\{E \setminus A : E \in \cH\}$ excludes $\emptyset$ and its singleton members are precisely $\{\{u\} : u \in S_{\cH}(A)\}$, so $\cH_A \subseteq 2^{V_A} \setminus \{\emptyset\}$. For any $R \subseteq V \setminus A$, we have $A \sqcup R \in \cI(\cH)$ if and only if $R \subseteq V_A$ and $R \in \cI(\cH_A)$, with joint weight $Z_{\cH}(\lambda_\rho)^{-1}(\gamma\lambda_\rho)^{|A|}((1 - \gamma)\lambda_\rho)^{|R|}$. Since $(1 - \gamma)\lambda_\rho = \lambda_{\rho'}$, this establishes~\textup{(a)}.

For~\textup{(b)}, summing over $R \in \cI(\cH_A)$ and using $1 - \rho = (1 - \gamma\rho)(1 - \rho')$ gives
\[
  \nu_\gamma(A) \;=\; V_{\gamma\rho}(A)\,\exp\!\Bigl(M_\rho(\cH) - M_{\rho'}(\cH_A) + \ln(1 - \rho')\,|S_{\cH}(A)|\Bigr),
\]
and therefore $M_\rho(\cH) = \KL(\nu_\gamma \,\|\, V_{\gamma\rho}) + \EE_{\nu_\gamma}[M_{\rho'}(\cH_A)] - \ln(1 - \rho')\,\EE_{\nu_\gamma}[|S_{\cH}(A)|]$. Ordering $V = \{v_1, \dots, v_m\}$ as in the proof of Lemma~(lem:hardcore)(c), we have $\PP(v_j \in A \mid Y_{<j}, \xi_{<j}) = \gamma\PP_{\mu_\rho^{\cH}}(v_j \in Y \mid Y_{<j}) \in [0, \gamma\rho]$, so $\PP_{\nu_\gamma}(v_j \in A \mid A_{<j}) \in [0, \gamma\rho]$ with expectation $\gamma p_{\{v_j\}}^{\cH, \rho}$. Convexity of $\dkl(\cdot \,\|\, \gamma\rho)$ on $[0, \gamma\rho]$ yields $\KL(\nu_\gamma \,\|\, V_{\gamma\rho}) \le (-\ln(1 - \gamma\rho))\,B_\rho(\cH)$. Combining this with~\textup{(a)} and the identity $-\ln(1 - \rho') - \ln(1 - \gamma\rho) = -\ln(1 - \rho)$, the $\EE_{\nu_\gamma}[|S_{\cH}(A)|]$ terms cancel identically:
\begin{equation}
  \EE_{\nu_\gamma}\bigl[D(\cH_A, \rho')\bigr] \;=\; \bigl(-\ln(1 - \rho')\bigr)B_\rho(\cH) - M_\rho(\cH) + \KL(\nu_\gamma \,\|\, V_{\gamma\rho}) \;\le\; D(\cH, \rho),
\end{equation}
which establishes~\textup{(b)}.

Next, we combine $\gamma$-thinning with a switching bound for edges whose residual subsets experience a sharp marginal-probability drop (*cliffs*) and a $2$-rule outer decision tree that restores $\beta$-spreadness on surviving residual edges. Because rule~\textup{(R2)} of the outer tree (Lemma~(lem:outer-tree)) inserts non-cover blockers $I$ into the hard-core antichain $\cH$, we track the surviving target edges separately as a sub-antichain $\cG_{\mathrm{rem}} \subseteq \cH$. Moreover, defining a cliff to pair $p_I < (c\rho')^{|I|}$ with $p_{I \setminus \{v\}} \ge (c\rho')^{|I| - 1}$ creates an exact dichotomy: either a top residual edge contains a cliff whose last vertex $v$ is conditionally blocked with probability exceeding $1 - c$ and can be charged to $B_\rho(\cH)$ via switching, or else every $k_{i+1}$-subset of that edge has marginal below $(c\rho')^{k_{i+1}}$, driving the $(c/\beta)^{k_{i+1}}$ contraction in Lemma~(lem:outer-tree)\textup{(c)}.

For a finite ordered set $(V, <)$, antichains $\cG_{\mathrm{rem}} \subseteq \cH \subseteq 2^V \setminus \{\emptyset\}$ with $\rank(\cG_{\mathrm{rem}}) \le k_i$, integers $1 \le k_{i+1} \le k_i$, reals $\rho, \gamma, c \in (0, 1)$, $\rho' := \frac{(1 - \gamma)\rho}{1 - \gamma\rho}$, and $A \in \cI(\cH)$, define
\begin{align*}
  \cG_{\mathrm{rem}, A}^* &\;:=\; \Min\bigl\{E \setminus A : E \in \cG_{\mathrm{rem}},\; (E \setminus A) \cap S_{\cH}(A) = \emptyset\bigr\}, \\
  \cK_A^* &\;:=\; \bigl\{F \in \cH_A : \exists G \in \cG_{\mathrm{rem}, A}^*,\; F \subseteq G\bigr\}, \qquad \cF_{\mathrm{top}}(A) \;:=\; \bigl\{F \in \cK_A^* : |F| > k_{i+1}\bigr\}, \\
  \cC_{\mathrm{cliff}}(A) &\;:=\; \bigl\{I \subseteq V_A : |I| > k_{i+1},\; (\exists F \in \cF_{\mathrm{top}}(A),\, I \subseteq F),\; p_I^{\cH_A, \rho'} < (c\rho')^{|I|}, \\
  &\qquad\qquad \exists v \in I,\; p_{I \setminus \{v\}}^{\cH_A, \rho'} \ge (c\rho')^{|I| - 1}\bigr\}, \\
  \cF_{\mathrm{surv}}^*(A) &\;:=\; \bigl\{F \in \cF_{\mathrm{top}}(A) : \neg\exists I \in \cC_{\mathrm{cliff}}(A),\; I \subseteq F\bigr\}.
\end{align*}
When $k_{i+1} = k_i$, all three sets $\cF_{\mathrm{top}}(A)$, $\cC_{\mathrm{cliff}}(A)$, and $\cF_{\mathrm{surv}}^*(A)$ are empty. When $k_{i+1} < k_i$, antichainness ensures $I \setminus \{v\} \in \cI(\cH_A)$ and $p_F^{\cH_A, \rho'} = 0$ for every $I \subseteq F \in \cF_{\mathrm{top}}(A)$, so $\cC_{\mathrm{cliff}}(A)$ captures both full top edges $I = F$ and proper cliffs $I \subsetneq F$.

**Lemma (Unified cliff switching).** 
Let $(V, <)$ be a finite ordered set, let $\cG_{\mathrm{rem}} \subseteq \cH \subseteq 2^V \setminus \{\emptyset\}$ be antichains with $\rank(\cG_{\mathrm{rem}}) \le k_i$, let $1 \le k_{i+1} \le k_i$ be integers, and let $\rho, \gamma, c \in (0, 1)$ and $q = \rho / L > 0$ with $\rho' := \frac{(1 - \gamma)\rho}{1 - \gamma\rho}$ and $A \sim \nu_\gamma$ as in Lemma~(lem:thinning). For every integer $0 \le j \le k_i - k_{i+1} - 1$, setting $\cC_{\mathrm{cliff}}^{(k_i - j)}(A) := \{I \in \cC_{\mathrm{cliff}}(A) : |I| = k_i - j\}$, we have
\begin{equation}
  \EE_{A \sim \nu_\gamma}\Bigl[w_q\bigl(\cC_{\mathrm{cliff}}^{(k_i - j)}(A)\bigr)\Bigr] \;\le\; \frac{1}{1 - c}\binom{|V|}{\le j}\left(\frac{1 - \gamma\rho}{c\gamma L}\right)^{k_i - j - 1} q\,B_\rho(\cH).
\end{equation}

**Proof.** 
Fix $m := k_i - j \in \{k_{i+1} + 1, \dots, k_i\}$. For each $A \in \cI(\cH)$ and $I \in \cC_{\mathrm{cliff}}^{(m)}(A)$, choose canonically first $F \in \cF_{\mathrm{top}}(A)$ with $I \subseteq F$, then $G \in \cG_{\mathrm{rem}, A}^*$ with $F \subseteq G$, and then $E' \in \cG_{\mathrm{rem}}$ with $E' \setminus A = G$. Put $Z_I := A \sqcup I$ and $T_{\mathrm{diff}} := E' \setminus I$, so that $E' = I \sqcup T_{\mathrm{diff}}$ and $|T_{\mathrm{diff}}| \le j$.

We verify that $(A, I) \mapsto (Z_I, T_{\mathrm{diff}})$ is injective. If $(A_1, I_1)$ and $(A_2, I_2)$ share $(Z_I, T_{\mathrm{diff}})$, then $I_2 \setminus A_1 \subseteq (A_2 \sqcup I_2) \setminus A_1 = I_1$, hence $E_2' \setminus A_1 = (I_2 \setminus A_1) \cup (T_{\mathrm{diff}} \setminus A_1) \subseteq E_1' \setminus A_1 \in \cG_{\mathrm{rem}, A_1}^*$. Consequently $(E_2' \setminus A_1) \cap S_{\cH}(A_1) = \emptyset$, minimality forces $E_2' \setminus A_1 = E_1' \setminus A_1$, and $I_1 \cap T_{\mathrm{diff}} = \emptyset$ forces $I_1 \subseteq I_2$, giving $I_1 = I_2$ and $A_1 = A_2$ by symmetry.

Write $\mu' := \mu_{\rho'}^{\cH_A}$ and $p_S := p_S^{\cH_A, \rho'}$. Let $v \in I$ be $<$-least such that $p_J \ge (c\rho')^{m - 1}$ for $J := I \setminus \{v\} \in \cI(\cH_A)$, and put $A^* := A \sqcup J \in \cI(\cH)$. Conditioning $R \sim \mu'$ on $\{J \subseteq R\}$ induces $\mu_{\rho'}^{\cH'}$ on $V_A \setminus J$ (with $\cH' := \Min\{E \setminus J : E \in \cH_A\}$), where $p_{\{v\}}^{\cH', \rho'} = p_I / p_J$ and $\{v \in U_{\cH'}(R \setminus J)\} = \{v \in U_{\cH_A}(R)\}$. Lemma~(lem:hardcore)(a) gives $\PP_{\mu'}(v \in U_{\cH_A}(R) \mid J \subseteq R) = 1 - \frac{p_I}{\rho' p_J} > 1 - c$, whence $\PP_{\mu'}(J \subseteq R,\, v \in U_{\cH_A}(R)) > (1 - c)(c\rho')^{m - 1}$.

In the coupling $(Y, A_{\mathrm{draw}})$ of Lemma~(lem:thinning)(a), the map $R \mapsto Y^* := A \sqcup R$ bijects $\{R \in \cI(\cH_A) : J \subseteq R,\, v \in U_{\cH_A}(R)\}$ onto $\{Y^* \in \cI(\cH) : A^* \subseteq Y^*,\, v \in U_{\cH}(Y^*)\}$ with $\PP(Y = Y^*,\, A_{\mathrm{draw}} = A) = \bigl(\frac{1 - \gamma}{\gamma}\bigr)^{m - 1}\PP(Y = Y^*,\, A_{\mathrm{draw}} = A^*)$. Using $q / \rho' = \frac{1 - \gamma\rho}{(1 - \gamma)L}$, we obtain
\[
  \nu_\gamma(A)\, q^m \;<\; \frac{1}{1 - c}\left(\frac{1 - \gamma\rho}{c\gamma L}\right)^{m - 1} q \sum_{\substack{Y^* \supseteq A^* \\ v \in U_{\cH}(Y^*)}} \PP(Y = Y^*,\, A_{\mathrm{draw}} = A^*).
\]
Because $A^* \sqcup \{v\} = Z_I$, the map $(A, I) \mapsto (A^*, v, T_{\mathrm{diff}})$ is injective. Summing over all $|T_{\mathrm{diff}}| \le j$, $Y^*$, $v \in U_{\cH}(Y^*)$, and $A^* \subseteq Y^*$ yields~(eq:cliff-bound).

After thinning and covering cliffs, any surviving top edge $F \in \cF_{\mathrm{surv}}^*(A)$ has the property that every subset of $F$ of size $k_{i+1}$ has marginal probability below $(c\rho')^{k_{i+1}}$. The next lemma constructs a finite decision tree that decomposes $\mu_{\rho'}^{\cH_A}$ into $\beta$-spread leaves while charging all newly blocked singletons to the potential $\alpha B_{\rho'} + \mu_D D$; across the leaf distribution $\pi_\ell$, $\beta$-spreadness forces surviving edges to shrink to size at most $k_{i+1}$ except with exponentially small probability.

**Lemma ($2$-rule outer tree and exact-$k_{i+1}$ survival contraction).** 
Let $\cH_0 \subseteq 2^{V_0'} \setminus \{\emptyset\}$ be an antichain, $\rho' \in (0, 1)$, and $0 < c < \beta < 1/e$. Build a finite rooted tree $\cT$ from $(V_0', \cH_0, C = \emptyset, W = \emptyset)$ by repeatedly applying the first applicable rule to a node $(V, \cH, C, W)$:

  
- if $S := \{v \in V : \{v\} \in \cH\} \neq \emptyset$, step to $(V \setminus S,\, \{E \in \cH : E \cap S = \emptyset\},\, C,\, W \sqcup S)$;

  
- else if some $I \in \cI(\cH) \setminus \{\emptyset\}$ has $p_I := p_I^{\cH, \rho'} < (\beta\rho')^{|I|}$, branch to $(V \setminus I,\, \Min\{E \setminus I : E \in \cH\},\, C \sqcup I,\, W)$ (weight $p_I$) and $(V,\, \Min(\cH \cup \{I\}),\, C,\, W)$ (weight $1 - p_I$).

Let $\cL$ be the leaves of $\cT$, with weights $\pi_\ell > 0$ ($\sum_{\ell \in \cL} \pi_\ell = 1$) and states $(V_\ell, \cH_\ell, C_\ell, W_\ell)$. Then:

  
- For any $\alpha \ge 1$ and $\mu_D > 0$ with $\mu_D(-\ln(1 - \rho')) \ge \frac{\alpha}{\ln(1/\beta) - 1}$, the potential $\Psi(\cH) := \alpha B_{\rho'}(\cH) + \mu_D D(\cH, \rho')$ satisfies $\sum_{\ell \in \cL} \pi_\ell\, q\, |W_\ell| \le q\bigl(\Psi(\cH_0) - \sum_{\ell \in \cL} \pi_\ell\, \Psi(\cH_\ell)\bigr)$ for every $q > 0$.

  
- For every $J \in \cI(\cH_0) \setminus \{\emptyset\}$ with $p_J^{\cH_0, \rho'} < (c\rho')^{|J|}$, we have $\sum\{\pi_\ell : J \cap W_\ell = \emptyset,\, J \setminus C_\ell \in \cI(\cH_\ell)\} < (c/\beta)^{|J|}$.

  
- In the thinning-and-cliff setup of Lemma~(lem:cliff) (with antichains $\cG_{\mathrm{rem}} \subseteq \cH \subseteq 2^V \setminus \{\emptyset\}$, $\rank(\cG_{\mathrm{rem}}) \le k_i$, integers $1 \le k_{i+1} \le k_i$, and $A \in \cI(\cH)$), take $V_0' := V_A$ and $\cH_0 := \cH_A$ at $\rho' = \frac{(1 - \gamma)\rho}{1 - \gamma\rho}$. Then for every $F \in \cF_{\mathrm{surv}}^*(A)$ ($k_{i+1} < |F| \le k_i$), letting $\cL_{\mathrm{hi}}(F) := \{\ell \in \cL : F \cap W_\ell = \emptyset,\; \min\{|F'| : F' \in \cH_\ell,\, F' \subseteq F \setminus C_\ell\} > k_{i+1}\}$, we have
  \begin{equation}
    \sum_{\ell \in \cL_{\mathrm{hi}}(F)} \pi_\ell \;<\; \binom{k_i}{k_i - k_{i+1}}\left(\frac{c}{\beta}\right)^{k_{i+1}}.
  \end{equation}

**Proof.** 
Each rule preserves antichainness and $\emptyset \notin \cH$ while strictly decreasing $(|V|, |\cI(\cH)|)$ lexicographically, so $\cT$ is finite. The sets $E_\ell := \{C_\ell \sqcup R'' : R'' \in \cI(\cH_\ell)\}$ partition $\cI(\cH_0)$ with $\pi_\ell = \mu_{\rho'}^{\cH_0}(E_\ell)$ and $(R \setminus C_\ell \mid E_\ell) \sim \mu_{\rho'}^{\cH_\ell}$, and every leaf satisfies $p_{I'}^{\cH_\ell, \rho'} \ge (\beta\rho')^{|I'|}$ for all $I' \in \cI(\cH_\ell)$.

For~\textup{(a)}, put $\lambda_D := \mu_D(-\ln(1 - \rho')) \ge \frac{\alpha}{\ln(1/\beta) - 1}$, so $\Psi = \alpha B_{\rho'} + \lambda_D \widetilde{D}$. Under~\textup{(R1)}, $\Delta B = -|S|$, $\Delta M = \ln(1 - \rho')|S|$, and $\Delta\widetilde{D} = 0$, giving $q|S| \le q(-\Delta\Psi)$. Under~\textup{(R2)}, Lemma~(lem:hardcore)(a) gives $\Delta B = p_I |I|\frac{1 - \rho'}{\rho'} > 0$ and $\Delta M = p_I\ln\frac{(\rho')^{|I|}}{p_I} - (1 - p_I)\ln(1 - p_I) > p_I |I|\ln(1/\beta)$; since $-\ln(1 - \rho') \le \frac{\rho'}{1 - \rho'}$, we get $\Delta\widetilde{D} < -(\ln(1/\beta) - 1)\Delta B$ and thus $\Delta\Psi < 0$. Summing down $\cT$ proves~\textup{(a)}.

For~\textup{(b)}, leaf $\beta$-spreadness gives $(\beta\rho')^{|J|} \le (\beta\rho')^{|J \setminus C_\ell|} \le p_{J \setminus C_\ell}^{\cH_\ell, \rho'}$ whenever $J \cap W_\ell = \emptyset$ and $J \setminus C_\ell \in \cI(\cH_\ell)$. Summing $\pi_\ell p_{J \setminus C_\ell}^{\cH_\ell, \rho'} = \PP_{\mu_{\rho'}^{\cH_0}}(R \in E_\ell,\, J \subseteq R)$ over all such leaves gives $(\beta\rho')^{|J|} \sum \pi_\ell \le p_J^{\cH_0, \rho'} < (c\rho')^{|J|}$.

For~\textup{(c)}, every $J \subsetneq F$ of size $k_{i+1}$ lies in $\cI(\cH_A)$ and satisfies $p_J^{\cH_A, \rho'} < (c\rho')^{k_{i+1}}$. Otherwise, adding vertices of $F \setminus J$ one by one until $p_K^{\cH_A, \rho'} < (c\rho')^{|K|}$ (which must occur since $p_F^{\cH_A, \rho'} = 0$) would yield a cliff $K \in \cC_{\mathrm{cliff}}(A)$ inside $F$, contradicting $F \in \cF_{\mathrm{surv}}^*(A)$.

Now let $\ell$ be any leaf contributing to~(eq:surv-contraction). Since $F \cap W_\ell = \emptyset$, we have $F \setminus C_\ell \notin \cI(\cH_\ell)$, so some $F' \in \cH_\ell$ with $|F'| > k_{i+1}$ satisfies $F' \subseteq F \setminus C_\ell$. Picking any $u_\ell \in F'$ and any subset $J_\ell \subseteq (F' \setminus \{u_\ell\}) \sqcup (F \cap C_\ell) \subsetneq F$ of size $k_{i+1}$ ensures $J_\ell \cap W_\ell = \emptyset$ and $J_\ell \setminus C_\ell \in \cI(\cH_\ell)$. Union-bounding~\textup{(b)} over the $\binom{|F|}{k_{i+1}} \le \binom{k_i}{k_i - k_{i+1}}$ choices of $J$ proves~(eq:surv-contraction).

To bound edges that stall in rank buckets across many thinning steps, we use a deterministic Abel-summation lemma. An edge stalling in rank bucket $k_r$ incurs decay $e^{-\Omega(k_r)}$ per step while union-bounding over ancestor edges of size $k_{j'}$ costs $e^{k_{j'}\Lambda}$; Abel summation finds an entry bucket $j'$ where cumulative stall decay beats ancestor entropy after only $T = O(\Lambda\ln(e r_0))$ thinning steps, yielding the single logarithm $\ln N_{\mathrm{cc}}$ instead of $(\ln N)^2$.

**Lemma (Abel-summation stall).** 
Let $s \ge 1$, $k_0 > \dots > k_{s-1} > 0$, and $\Lambda, A > 0$, and let integers $0 \le i_0 \le \dots \le i_T \le s - 1$ have stall counts $m_r := |\{t \in [T] : i_{t-1} = i_t = r\}|$. If $T > (s - 1) + A\Lambda\ln\bigl(\frac{e k_0}{k_{s-1}}\bigr)$, then some $j' < s$ satisfies $m_{j'} \ge 1$ and $\sum_{r=j'}^{s-1} m_r k_r > A k_{j'}\Lambda$.

**Proof.** 
Put $S_j := \sum_{r=j}^{s-1} m_r k_r$ (with $S_s := 0$). Suppose for contradiction that $S_j \le A k_j \Lambda$ whenever $m_j \ge 1$. Then $S_j \le A k_j \Lambda$ for all $j < s$: if $m_j = 0$ and $S_j > 0$, the least $j_1 > j$ with $m_{j_1} \ge 1$ gives $S_j = S_{j_1} \le A k_{j_1}\Lambda < A k_j\Lambda$. Using $m_r = (S_r - S_{r+1}) / k_r$ and $1 - y \le -\ln y$ for $y := k_r / k_{r-1}$, summation by parts yields
\[
  \sum_{r=0}^{s-1} m_r \;=\; \frac{S_0}{k_0} + \sum_{r=1}^{s-1} S_r\!\left(\frac{1}{k_r} - \frac{1}{k_{r-1}}\right) \;\le\; A\Lambda\!\left(1 + \sum_{r=1}^{s-1} \frac{k_{r-1} - k_r}{k_{r-1}}\right) \;\le\; A\Lambda\ln\!\left(\frac{e k_0}{k_{s-1}}\right),
\]
contradicting $\sum_{r=0}^{s-1} m_r \ge T - (s - 1)$.

We now assemble Lemmas~(lem:hardcore)--(lem:abel) into a single-branch telescoping recursion covering every hypergraph whose rank exceeds the small-edge floor $K_{\mathrm{fl}}$.

**Proposition (Single-branch telescoping recursion).** 
Fix $\beta := e^{-13/5}$, $c := e^{-16/5}$, $\sigma := \frac{5}{8}$, $K_{\mathrm{sr}} := 150$, $M_* := M(150) < 1.0229$, and $d_{\mathrm{sw}} := \frac{1}{200}$. Let $\cF_0 \subseteq 2^V \setminus \{\emptyset\}$ be an antichain on $|V| = N_0 \ge r_0 \ge 136{,}464$ with $\rank(\cF_0) = r_0$ and $\Lambda := \ln N_0$, and let $\rho_0 \in (0, 2/3)$ and $q > 0$ satisfy
\[
  L \;:=\; \frac{\rho_0}{q} \;\ge\; \frac{8{,}649}{20}\,\Lambda\ln(e r_0) \qquad \text{and} \qquad r_0 \;>\; K_{\mathrm{fl}} \;:=\; \frac{1}{240}\,L.
\]
Then $\Psi_0(\cF_0) := \frac{201}{200}\bigl(B_{\rho_0}(\cF_0) + \widetilde{D}(\cF_0, \rho_0)\bigr)$ satisfies $\tau_q(\cF_0) \le (M_* + 10^{-50})\,q\,\Psi_0(\cF_0)$.

**Proof.** 
We structure the proof into three parts: calibrating the rank and activity schedules, defining the single-branch Markov kernel and telescoping the main cover cost, and bounding the stalled-edge tail via an exponential supermartingale.

*Rank and activity schedules.* To keep the cliff-switching entropy $\binom{N_0}{\le j} < 2 e^{k_i / 2}$ below the cliff decay while matching the bucket count $s = O(\Lambda\ln(e r_0))$ to $T$, we shrink ranks by a $\frac{1}{2\Lambda}$ fraction per bucket: set $k_0 := r_0$ and $k_{i+1} := \lfloor (1 - \frac{1}{2\Lambda}) k_i \rfloor$ until the first index $s \ge 1$ with $k_s \le K_{\mathrm{fl}}$, and put $k_{s+1} := k_s$. Then $\Lambda \ge \ln 136{,}464 > 11.8238$ (so $\ln\Lambda > 2.4701$), $K_{\mathrm{fl}} \ge \frac{2{,}883}{1{,}600}\Lambda\ln(e r_0) > \max\bigl(\frac{9}{5}\Lambda(1 + \ln r_0),\, 273.21,\, 20\Lambda\bigr)$, $k_{s-1} \ge 274 > K_{\mathrm{fl}} \ge k_s \ge 262$, and $u_i := \frac{k_i - k_{i+1}}{k_i} < u_* := \frac{1}{2\Lambda} + \frac{1}{K_{\mathrm{fl}}} < \frac{11}{20\Lambda} < 0.0466$ for every $i < s$.

Using the binary entropy bound $h_2(u) := -u\ln u - (1 - u)\ln(1 - u) \le u\ln(e/u)$ (from $\ln(1 - u) \ge -\frac{u}{1 - u}$), we have $\delta_w := \frac{3}{5} u_* + h_2(u_*) < \frac{11}{20\Lambda}(\ln\Lambda + 2.2) < 0.22$, so $w_0 := \frac{14}{25} - \delta_w > 0.34$ and $A := \frac{26}{25 w_0}$ satisfies $0 < A - \frac{13}{7} = \frac{26\delta_w}{14 w_0} < \frac{3.025(\ln\Lambda + 2.2)}{\Lambda}$. Since $s - 1 \le 2\Lambda\ln(r_0 / k_{s-1})$, setting $T := s + \bigl\lfloor A\Lambda\ln\bigl(\frac{e r_0}{k_{s-1}}\bigr)\bigr\rfloor$ yields
\[
  (s - 1) + A\Lambda\ln\!\left(\frac{e r_0}{k_{s-1}}\right) \;<\; T \;<\; T_{\mathrm{eff}}\,\Lambda\ln(e r_0), \qquad T_{\mathrm{eff}} \;:=\; (2 + A)\!\left(1 - \frac{\ln K_{\mathrm{fl}}}{\ln(e r_0)}\right).
\]
Because $x \mapsto \frac{\ln(\frac{9}{5}\Lambda x)}{x}$ decreases on $[1, \infty)$ and $\ln(e r_0) \le 1 + \Lambda$ with $\frac{\Lambda}{1 + \Lambda} > 0.922$, we get $\frac{\ln K_{\mathrm{fl}}}{\ln(e r_0)} > \frac{2\ln\Lambda + 0.58}{1 + \Lambda} > \frac{1.844\ln\Lambda + 0.534}{\Lambda}$. It follows that $T_{\mathrm{eff}} < \frac{27}{7}(1 - \delta_T)$ with $\delta_T := \frac{0.57\ln\Lambda}{\Lambda}$, and $T < \frac{27}{7}\Lambda\ln(e r_0) < 3 K_{\mathrm{fl}}$.

To keep $\gamma_t = \Theta(1/T)$ and $\gamma_t L$ bounded below by a large constant across all $T$ thinning steps while preserving $\rho_T \ge K_{\mathrm{sr}} K_{\mathrm{fl}} q$ for the small-edge base case (Lemma~(lem:small-edge)), we decrease the hard-core activity linearly: define $\lambda_{\rho_t} := \lambda_{\rho_0}\bigl(1 - \frac{t}{T}(1 - \sigma)\bigr)$, $\rho_t := \frac{\lambda_{\rho_t}}{1 + \lambda_{\rho_t}} \in (\sigma\rho_0, \rho_0] \subset (0, 2/3)$ for $0 \le t \le T$, and thinning rates $\gamma_t := 1 - \frac{\lambda_{\rho_t}}{\lambda_{\rho_{t-1}}}$ for $t \in [T]$. Then $\rho_t = \frac{(1 - \gamma_t)\rho_{t-1}}{1 - \gamma_t\rho_{t-1}}$, $\rho_T > \sigma\rho_0 = K_{\mathrm{sr}} K_{\mathrm{fl}} q > q$, and $\frac{\gamma_t\rho_{t-1}}{1 - \gamma_t\rho_{t-1}} > \frac{1 - \sigma}{T}\rho_0$.

Put $\alpha_t := 1 + d_{\mathrm{sw}}\frac{T - t}{T}$, $\mu_D := \frac{1 + d_{\mathrm{sw}}}{-\ln(1 - \rho_0)}$, and $\Psi_t(\cH) := \alpha_t B_{\rho_t}(\cH) + \mu_D D(\cH, \rho_t)$. Concavity of $\ln(1 + x)$ gives $-\ln(1 - \rho_t) \ge \sigma(-\ln(1 - \rho_0))$, so $\mu_D(-\ln(1 - \rho_t)) \ge \sigma(1 + d_{\mathrm{sw}}) = \frac{1 + d_{\mathrm{sw}}}{\ln(1/\beta) - 1} \ge \frac{\alpha_t}{\ln(1/\beta) - 1}$.

*Single-branch kernel, ancestor cover, and telescoping $\Sigma_{\mathrm{main*}$.} Fix a linear order $<$ on $V$, inducing the size-then-lexicographic order $\prec_{\mathrm{sz}}$ on $2^V$. Define $\bkt(m) := i$ if $k_{i+1} < m \le k_i$ ($i < s$) and $\bkt(m) := s$ if $m \le k_s$. A *state* is a triple $\mathfrak{s} = (V', \cH, \cG)$ with $V' \subseteq V$, antichains $\cG \subseteq \cH \subseteq 2^{V'} \setminus \{\emptyset\}$, and $\rank(\cG) \le r_0$. Split $\cG = \bigsqcup_{i=0}^s \cG^{(i)}$ according to $\bkt(|E|)$ and set $\cG^{> k_s} := \bigsqcup_{i=0}^{s-1} \cG^{(i)}$.

At step $t \in [T]$ from state $\mathfrak{s} = (V', \cH, \cG)$, we first sample $A \in \cI(\cH)$ with weight $\nu_{\gamma_t}(A)$. For each $0 \le i \le s$, form $\cK_i(A) := \cK_A^{*,(i)}$ and $\cC_i(A) := \cC_{\mathrm{cliff}}^{(i)}(A)$ on $(\cH, \cG^{(i)}, k_i, k_{i+1}, \rho_{t-1}, \rho_t)$ (noting $\cF_{\mathrm{top}}^{(s)} = \cC_s(A) = \emptyset$ since $k_{s+1} = k_s$), and put $\cC^{\mathrm{thin}} := \{\{u\} : u \in S_{\cH}(A)\} \cup \bigcup_{i=0}^s \cC_i(A)$. For $E \in \cG^{(i)}$ with $E \cap S_{\cH}(A) = \emptyset$, let $F_E$ be the $\prec_{\mathrm{sz}}$-first set in $\cK_i(A)$ contained in $E \setminus A$, and define $\phi_{\mathfrak{s}, A}^{\mathrm{mid}} : \cG \to \cH_A \cup \{\bot\}$ by
\[
  \phi_{\mathfrak{s}, A}^{\mathrm{mid}}(E) \;:=\; \begin{cases}
    \bot, & \text{if } E \cap S_{\cH}(A) \neq \emptyset, \\
    \bot, & \text{if } E \cap S_{\cH}(A) = \emptyset,\; |F_E| > k_{i+1},\; \text{and } \exists I \in \cC_i(A),\; I \subseteq F_E, \\
    F_E, & \text{otherwise.}
  \end{cases}
\]

Second, for each leaf $\ell$ of the tree from Lemma~(lem:outer-tree) on $(V_A, \cH_A)$ at $\rho_t$ (weight $\pi_\ell$), put $\cC_t(\mathfrak{s}; A, \ell) := \cC^{\mathrm{thin}} \cup \{\{u\} : u \in W_\ell\}$. Send $E \in \cG$ via $\phi_{\mathfrak{s}, A, \ell}$ to $\bot$ if $F := \phi_{\mathfrak{s}, A}^{\mathrm{mid}}(E)$ is $\bot$ or meets $W_\ell$, and otherwise to the $\prec_{\mathrm{sz}}$-first $F' \in \cH_\ell$ inside $F \setminus C_\ell \subseteq E$; set $\mathfrak{s}_{A, \ell} := \bigl(V_\ell, \cH_\ell, \{\phi_{\mathfrak{s}, A, \ell}(E) \neq \bot\}\bigr)$.

Let $(\Omega_T, P)$ be the finite space of all $T$-step trajectories $\omega = ((A_1, \ell_1), \dots, (A_T, \ell_T))$ starting from $\mathfrak{s}_0 := (V, \cF_0, \cF_0)$ with $P(\omega) := \prod_{t=1}^T \nu_{\gamma_t}(A_t)\pi_{\ell_t} > 0$, yielding states $\mathfrak{s}_t(\omega)$, covers $\cC_t(\omega)$, and transition maps $\phi_t$. Put $w_r := w_0 k_r$ for $r < s$. For any $0 \le t_0 < T$, $0 \le j' < s$, and $F_* \in \cG_{t_0}(\omega)^{(j')}$ whose trajectory $Y_{t_0} := F_*$, $Y_t := \phi_t(Y_{t-1})$ remains in $\cG_t(\omega)^{> k_s}$ for all $t_0 \le t \le T$, define the bucket-$r$ stall count $m_r(t_0 \to T) := \bigl|\{t \in (t_0, T] : \bkt(|Y_{t-1}|) = \bkt(|Y_t|) = r\}\bigr|$. Let $\cA_{\mathrm{bad}}(\omega)$ consist of all such $F_* \in 2^V \setminus \{\emptyset\}$ satisfying
\[
  \sum_{r=j'}^{s-1} m_r(t_0 \to T)\, w_r \;>\; \frac{26}{25}\,k_{j'}\Lambda.
\]
Choosing an optimal $q$-cover $\cC_{\mathrm{base}}$ of $\cG_T(\omega)^{(s)}$, the union $\cC(\omega) := \bigcup_{t=1}^T \cC_t(\omega) \cup \cC_{\mathrm{base}} \cup \cA_{\mathrm{bad}}(\omega)$ covers $\cF_0$: tracing $X_0 := E_0 \in \cF_0$ via $X_t := \phi_t(X_{t-1})$, either some $X_t = \bot$ (covered by $\cC_t$), or $X_T \in \cG_T^{(s)}$ (covered by $\cC_{\mathrm{base}}$), or else Lemma~(lem:abel) supplies $j' < s$ with $m_{j'} \ge 1$ and $\sum_{r=j'}^{s-1} m_r k_r > A k_{j'}\Lambda$, so $t_0 := \min\{t : \bkt(|X_t|) = j'\} < T$ puts $X_{t_0} \subseteq E_0$ into $\cA_{\mathrm{bad}}(\omega)$. Averaging over $\Omega_T$ gives $\tau_q(\cF_0) \le \Sigma_{\mathrm{main}} + \Sigma_{\mathrm{bad}}$, where
\[
  \Sigma_{\mathrm{main}} \;:=\; \EE\!\left[\sum_{t=1}^T w_q(\cC_t) + \tau_q\bigl(\cG_T^{(s)}\bigr)\right], \qquad \Sigma_{\mathrm{bad}} \;:=\; \EE\bigl[w_q(\cA_{\mathrm{bad}})\bigr].
\]

To bound $\Sigma_{\mathrm{main}}$, observe that at step $t$ from $\mathfrak{s}$, the ratio $R_{t-1} := \frac{c\gamma_t(\rho_{t-1}/q)}{1 - \gamma_t\rho_{t-1}}$ satisfies $R_{t-1} > \frac{R_\infty}{1 - \delta_T}$ with $R_\infty := \frac{6{,}727}{160} e^{-16/5}$ ($0.5387 < \ln R_\infty < 0.54$), giving $(1 - u_*)\ln R_{t-1} - \frac{1}{2} > 0.038 + \frac{1}{\Lambda}$. For $0 \le j \le k_i - k_{i+1} - 1 < \frac{k_i}{2\Lambda}$, we have $\binom{|V'|}{\le j} < 2 e^{\frac{1}{2} k_i}$ and $k_i - j - 1 \ge (1 - u_*)k_i$. Splitting $(0.038 + \frac{1}{\Lambda})k_i > 0.019 k_i + 28.26$ and summing Lemma~(lem:cliff) over $i < s$ and $j$ (using $T < 3 k_i$) yields
\[
  \sum_{i=0}^{s-1} \EE_{\nu_{\gamma_t}}\bigl[w_q(\cC_i(A))\bigr] \;<\; \frac{6 e^{-28.26}}{T(1 - c)}\!\left(\sum_{k=274}^\infty k^2 e^{-0.019 k}\right) q\,B_{\rho_{t-1}}(\cH) \;<\; \frac{d_{\mathrm{sw}}}{T}\,q\,B_{\rho_{t-1}}(\cH).
\]
Combining this estimate with Lemma~(lem:outer-tree)(a), Lemma~(lem:thinning)(a)--(b) (in particular~(eq:zero-drift)), and $\alpha_t + \frac{d_{\mathrm{sw}}}{T} = \alpha_{t-1}$ gives $\EE_{A, \ell}[w_q(\cC_t) + q\Psi_t(\cH_\ell)] \le q\Psi_{t-1}(\cH)$. Telescoping over $t = 1, \dots, T$ yields both
\begin{equation}
  \EE\bigl[B_{\rho_{t_0}}(\cH_{t_0})\bigr] \;\le\; \EE\bigl[\Psi_{t_0}(\cH_{t_0})\bigr] \;\le\; \Psi_0(\cF_0) \qquad (0 \le t_0 \le T)
\end{equation}
and $\EE\bigl[\sum_{t=1}^T w_q(\cC_t)\bigr] + q\,\EE[\Psi_T(\cH_T)] \le q\Psi_0(\cF_0)$. Because $\tau_q(\cG_T^{(s)}) \le M_* q\Psi_T(\cH_T)$ by Lemmas~(lem:small-edge)(a) and~(lem:hardcore)(c) (with $M_* > 1$), we conclude that $\Sigma_{\mathrm{main}} \le M_* q\Psi_0(\cF_0)$.

*Forward supermartingale and $\Sigma_{\mathrm{bad*}$.} Set $\varepsilon_{\mathrm{step}} := e^{-\frac{1}{25} K_{\mathrm{fl}}}$. Using $1 = (u_r + 1 - u_r)^{k_r} > \binom{k_r}{\Delta_r} u_r^{\Delta_r}(1 - u_r)^{k_r - \Delta_r}$ with $\Delta_r := k_r - k_{r+1}$, Lemma~(lem:outer-tree)(c) bounds the per-step stall weight by $p_{\mathrm{stall}}(r) < e^{(h_2(u_r) - \frac{3}{5}(1 - u_r))k_r} < e^{-(w_0 + \frac{1}{25})k_r}$. Hence $e^{w_r} p_{\mathrm{stall}}(r) < \varepsilon_{\mathrm{step}}$ and $\varepsilon_{\mathrm{step}} T < 3 K_{\mathrm{fl}} e^{-\frac{1}{25} K_{\mathrm{fl}}} < \ln 2$, so $e^{\varepsilon_{\mathrm{step}} T} < 2$.

Fix $t_0 < T$, $j' < s$, a positive-weight prefix $\omega_{\le t_0}$, and $F_* \in \cG_{t_0}^{(j')}$. Trace $Y_{t_0} := F_*$ via $\phi_t$ and define
\[
  Z_t \;:=\; \ind\bigl[Y_t \in \cG_t^{> k_s}\bigr]\,\exp\!\left(\sum_{u = t_0 + 1}^t w_{\bkt(|Y_{u-1}|)}\,\ind\bigl[\bkt(|Y_u|) = \bkt(|Y_{u-1}|)\bigr]\right) \qquad (Z_{t_0} = 1).
\]
Conditioning on $(\omega_{\le t-1}, A_t)$, Lemma~(lem:outer-tree)(c) gives
\[
  \EE_{\ell_t}[Z_t \mid \omega_{\le t-1}, A_t] \;\le\; \bigl(1 + e^{w_r} p_{\mathrm{stall}}(r)\bigr) Z_{t-1} \;<\; e^{\varepsilon_{\mathrm{step}}} Z_{t-1},
\]
since if $Y_{t-1} \in \cG_{t-1}^{(r)}$ and $|F| > k_{r+1}$, then $F \in \cF_{\mathrm{surv}}^{*,(r)}(A_t)$ and $\prec_{\mathrm{sz}}$ minimizes size, while in all other cases $Z_t \le Z_{t-1}$. Iterating from $t = t_0 + 1$ to $T$ gives $\EE[Z_T \mid \omega_{\le t_0}] < e^{\varepsilon_{\mathrm{step}} T} < 2$, so Markov's inequality bounds the conditional probability that $F_*$ enters $\cA_{\mathrm{bad}}$ via $(t_0, j')$ by $2 e^{-\frac{26}{25} k_{j'}\Lambda}$.

Combining Lemma~(lem:hardcore)(d) ($q^{|F_*|} < 2 q B_{\rho_{t_0}}(\cH_{t_0})$), the size bound $|\cG_{t_0}^{(j')}| \le \sum_{b=1}^{k_{j'}} \binom{N_0}{b} < e^{k_{j'}\Lambda}$, and the telescoping estimate~(eq:tel-bound), and summing over $t_0 < T$ and $j' < s$, we obtain
\[
  \Sigma_{\mathrm{bad}} \;\le\; \left(4 T \sum_{j'=0}^{s-1} e^{-\frac{1}{25} k_{j'}\Lambda}\right) q\,\Psi_0(\cF_0) \;\le\; \frac{12 K_{\mathrm{fl}}\, e^{-\frac{1}{25} K_{\mathrm{fl}}\Lambda}}{1 - e^{-\frac{1}{25}\Lambda}}\, q\,\Psi_0(\cF_0) \;<\; 10^{-50}\, q\,\Psi_0(\cF_0).
\]
Adding $\Sigma_{\mathrm{main}} + \Sigma_{\mathrm{bad}}$ completes the proof.

**Proof (Proof of Theorem~(thm:cover)).** 
Passing to $(\cF_0, \bigcup_{E \in \cF_0} E)$ leaves $M_p$ and $\tau_q$ unchanged (the case $\cF_0 = \emptyset$ is trivial). By disjointness of the component vertex sets $\{V_\alpha\}$, we have $M_p(\cF_0) = \sum_\alpha M_p(\cF_{0, \alpha})$ and $\tau_q(\cF_0) \le \sum_\alpha \tau_q(\cF_{0, \alpha})$. Singleton components ($|V_\alpha| = 1$) satisfy $M_p = -\ln(1 - p)$ and $\tau_q \le q$, while larger components inherit~(eq:cover-cond) by monotonicity.

Thus we may assume a single antichain $(\cF_0, V)$ with $|V| = N_0 \ge 2$ and $\rank(\cF_0) = r_0 \in [1, N_0]$. If $p \ge 5 r_0 q$, Lemma~(lem:small-edge)(b) at $\rho = p$ finishes immediately. Otherwise $5 r_0 > 4{,}500(\ln\max(2, r_0))\ln(e r_0)$; this fails for $r_0 \le 7$, while $g(x) := \frac{x}{(\ln x)(1 + \ln x)}$ increases on $[8, \infty)$ with $g(136{,}463) < 900$, forcing $N_0 \ge r_0 \ge 136{,}464$.

To extract both terms of $\Psi_0(\cF_0) = \frac{201}{200}\bigl(B_{\rho_0}(\cF_0) + \widetilde{D}(\cF_0, \rho_0)\bigr)$ simultaneously at a single density $\rho_0 = \Omega(p)$, set $p_0 := \min(p, 2/3)$, $u_0 := -\ln(1 - p_0)$, $t_0 := \sqrt{u_0}$, $t_1 := \frac{31}{100} t_0$, and define $F(t) := t^{-1} h_{\cF_0}(t^2)$ on $[t_1, t_0]$, engineered so that Lemma~(lem:hardcore)(b) gives $F'(t) = B_{1 - e^{-t^2}}(\cF_0) + \widetilde{D}(\cF_0, 1 - e^{-t^2})$. The mean value theorem supplies $t_* \in (t_1, t_0)$ and $\rho_0 := 1 - e^{-t_*^2} \in (0, 2/3)$ satisfying
\[
  B_{\rho_0}(\cF_0) + \widetilde{D}(\cF_0, \rho_0) \;\le\; \frac{100}{69}\,\frac{M_p(\cF_0)}{-\ln(1 - p)}
\]
(using $F(t_1) \ge 0$ and Lemma~(lem:hardcore)(c)) together with $\rho_0 > \frac{961}{10{,}000} p$, so that
\[
  L \;:=\; \frac{\rho_0}{q} \;>\; \frac{8{,}649}{20}\,(\ln N_0)\ln(e r_0).
\]
Set $K_{\mathrm{fl}} := \frac{1}{240} L$. If $r_0 \le K_{\mathrm{fl}}$, then $\rho_0 \ge 150 r_0 q$, and Lemmas~(lem:small-edge)(a) and~(lem:hardcore)(c) give
\[
  \tau_q(\cF_0) \;\le\; M(150)\,\frac{100}{69}\,\frac{q M_p(\cF_0)}{-\ln(1 - p)} \;<\; 1.483\,\frac{q M_p(\cF_0)}{-\ln(1 - p)}.
\]
If $r_0 > K_{\mathrm{fl}}$, then Proposition~(prop:telescoping) yields
\[
  \tau_q(\cF_0) \;\le\; (M_* + 10^{-50})\,\frac{201}{200}\,\frac{100}{69}\,\frac{q M_p(\cF_0)}{-\ln(1 - p)} \;<\; 1.490\,\frac{q M_p(\cF_0)}{-\ln(1 - p)}.
\]
In both cases $\tau_q(\cF_0) < \frac{3}{2}\frac{q M_p(\cF_0)}{-\ln(1 - p)}$, and $-\ln(1 - p) > p$ establishes~(eq:cover-conc).

### Colour-Slot Separation, Codegree Control, and Hybrid Domination

To construct a single $Q$-independent rainbow copy across all palettes $Q \ge Q_{\min}$, we thin the continuous label interval $(\gamma_+, 1)$ into $Q_0'$ equally spaced open subintervals separated by buffer gaps of width $1/Q_{\min}$.

**Lemma ($Q$-free universal colour-slot separation).** 
Let $E_0$ be a finite set, $p_2 \in (0, 1)$, $Q_0' \ge 1$ and $Q_{\min} \ge Q_0'$ be integers, and $\gamma \in [0, 1)$. Set
\[
  (\gamma_+, \alpha) \;:=\; \begin{cases}
    \bigl(0,\; 1 - \frac{Q_0' - 1}{Q_{\min}}\bigr), & \text{if } \gamma = 0, \\
    \bigl(\gamma + \frac{1}{Q_{\min}},\; 1 - \gamma - \frac{Q_0'}{Q_{\min}}\bigr), & \text{if } \gamma > 0.
  \end{cases}
\]
Assume $\alpha > 0$, put $\eta := \alpha / Q_0' > 0$, and define $Q_0'$ pairwise disjoint open intervals $J_1, \dots, J_{Q_0'} \subseteq (\gamma_+, 1)$ by
\[
  J_c \;:=\; \left(\gamma_+ + (c - 1)\!\left(\eta + \frac{1}{Q_{\min}}\right),\;\; \gamma_+ + (c - 1)\!\left(\eta + \frac{1}{Q_{\min}}\right) + \eta\right) \qquad (c \in [Q_0']).
\]
For independent $G_2 \sim V_{p_2}(E_0)$ and $(U_e)_{e \in E_0} \sim \Unif([0, 1])^{E_0}$, set $G_2^{\mathrm{slot}} := \{e \in G_2 : U_e \in J_c \text{ for some } c \in [Q_0']\}$ and $\widetilde{\chi}_{Q_0'}(e) := c$ if $U_e \in J_c$ (extended independently as $\Unif([Q_0'])$ for $e \notin G_2^{\mathrm{slot}}$). Then:

  
- $(G_2^{\mathrm{slot}}, \widetilde{\chi}_{Q_0'})$ has exact law $G_2^{\mathrm{slot}} \sim V_{\alpha p_2}(E_0)$ with independent $\widetilde{\chi}_{Q_0'} \sim \Unif([Q_0'])^{E_0}$.
  
- Every $\widetilde{\chi}_{Q_0'}$-rainbow subset $F \subseteq G_2^{\mathrm{slot}}$ satisfies $|U_{e_1} - U_{e_2}| > \frac{1}{Q_{\min}}$ for all distinct $e_1, e_2 \in F$ (and $U_e > \gamma + \frac{1}{Q_{\min}}$ for all $e \in F$ when $\gamma > 0$), hence is simultaneously $\chi_Q$-rainbow for every integer $Q \ge Q_{\min}$.
  
- When $\gamma = 0$ and $Q_{\min} = Q_0' = m \ge 1$, we have $\alpha = \frac{1}{m}$ and $J_c \subseteq \bigl(\frac{c - 1}{m}, \frac{c}{m}\bigr)$, so $\chi_m(e) = \widetilde{\chi}_m(e)$ for every $e \in G_2^{\mathrm{slot}}$.

**Proof.** 
In both cases $\inf J_1 = \gamma_+$ and $\sup J_{Q_0'} = \gamma_+ + Q_0'\eta + \frac{Q_0' - 1}{Q_{\min}} = 1$, and for $1 \le c_1 < c_2 \le Q_0'$ we have $\inf J_{c_2} - \sup J_{c_1} \ge \frac{1}{Q_{\min}} > 0$. Thus $J_1, \dots, J_{Q_0'} \subseteq (\gamma_+, 1)$ are pairwise disjoint open intervals of length $\eta = \alpha / Q_0'$.

For~\textup{(a)}, independently across $e \in E_0$ we have $\PP(e \in G_2^{\mathrm{slot}},\, \widetilde{\chi}_{Q_0'}(e) = c) = p_2 \eta = \frac{\alpha p_2}{Q_0'}$ and $\PP(e \notin G_2^{\mathrm{slot}}) = 1 - \alpha p_2$. For~\textup{(b)}, openness of each $J_c$ gives $|U_{e_1} - U_{e_2}| > \frac{1}{Q_{\min}} \ge \frac{1}{Q}$, forcing $\chi_Q(e_1) \neq \chi_Q(e_2)$. For~\textup{(c)}, setting $\gamma = 0$ and $Q_{\min} = Q_0' = m$ yields $\alpha = 1/m$, $\eta = 1/m^2$, and $J_c = \bigl(\frac{c - 1}{m} + \frac{c - 1}{m^2}, \frac{c - 1}{m} + \frac{c}{m^2}\bigr) \subseteq \bigl(\frac{c - 1}{m}, \frac{c}{m}\bigr)$, whence $\lceil m U_e \rceil = c$ for $U_e \in J_c$.

In the Round-2 Local Lemma of Proposition~(prop:lemmaB), controlling the codegrees of $G_1$ keeps the $E(G_1)$-avoidance bad events $\cT_{E_1}$ negligible.

**Lemma (Codegree control $\cE_{\deg}$).** 
Let $k \ge 3$, $\varepsilon' \in (0, 1/20]$, and $n \ge k$ satisfy $k\ln n \le \frac{1}{12} n^{10\varepsilon'}$, and set $\omega := n^{\varepsilon'}$. For $G_1 \sim G^{(k)}(n, p_1)$ with $p_1 \le \frac{1}{2}\omega^{-10}$, the $E(G_1)$-measurable event
\[
  \cE_{\deg} \;:=\; \left\{\forall 1 \le d \le k,\; \forall S_0 \in \binom{[n]}{k - d},\; \deg_{G_1}(S_0) < \omega^{-10} n^d\right\}
\]
satisfies $\PP(\cE_{\deg}^c) \le \exp\bigl(-\frac{1}{12} n^{10\varepsilon'}\bigr)$.

**Proof.** 
Each $\deg_{G_1}(S_0) \sim \mathrm{Bin}\bigl(\binom{n - k + d}{d}, p_1\bigr)$ has mean $\mu \le \frac{n^d}{d!} p_1 \le \frac{1}{2}\omega^{-10} n^d$. Since $\varepsilon' \le \frac{1}{20}$ gives $n = \omega^{1/\varepsilon'} \ge \omega^{20}$, the threshold $t_d := \omega^{-10} n^d$ satisfies $t_d \ge \max(2\mu, \omega^{10})$. By the standard multiplicative Chernoff bound ($\PP(Z \ge t) \le e^{-t/6}$ for $t \ge 2\EE[Z]$) and a union bound over at most $\sum_{d=1}^k \binom{n}{k-d} \le k n^{k - 1} \le n^k$ subsets $S_0$ with $k\ln n \le \frac{1}{12}\omega^{10}$, we obtain $\PP(\cE_{\deg}^c) \le \exp(k\ln n - \frac{1}{6}\omega^{10}) \le \exp(-\frac{1}{12}\omega^{10})$.

In a coloured random hypergraph $(G, \chi)$, the events $\{e \in G,\, \chi(e) = c\}$ for different colours $c$ on the same edge $e$ are mutually exclusive rather than independent. Whenever every target configuration uses each edge in at most one colour, replacing each exclusive fibre by independent Bernoulli coordinates only increases the probability of avoiding the configuration.

**Lemma (Single-valued hybrid Bernoulli domination).** 
Let $E_0$ be a finite set, $Q \ge 1$ an integer, $p \in (0, 1)$, and $\cF \subseteq 2^{E_0 \times [Q]} \setminus \{\emptyset\}$ be single-valued on $E_0$ (meaning $|F \cap (\{e\} \times [Q])| \le 1$ for all $F \in \cF$ and $e \in E_0$). Sample $G \sim V_p(E_0)$ and independently $\chi \sim \Unif([Q])^{E_0}$, set $R_{\mathrm{real}} := \{(e, \chi(e)) : e \in G\}$, and sample $R_{\mathrm{ind}} \sim V_{p / Q}(E_0 \times [Q])$. Then
\[
  \PP\bigl(R_{\mathrm{real}} \in \cI(\cF)\bigr) \;\le\; \PP\bigl(R_{\mathrm{ind}} \in \cI(\cF)\bigr).
\]

**Proof.** 
Enumerate $E_0 = \{e_1, \dots, e_m\}$ and construct hybrid subsets $R^{(\ell)} \subseteq E_0 \times [Q]$ ($0 \le \ell \le m$) with independent fibres $R_j^{(\ell)} \subseteq [Q]$: for $j \le \ell$, let $R_j^{(\ell)}$ be $\emptyset$ with probability $1 - p$ and $\{c\}$ with probability $p / Q$ for each $c \in [Q]$; for $j > \ell$, let $R_j^{(\ell)} \sim V_{p / Q}([Q])$. Then $R^{(m)} \stackrel{d}{=} R_{\mathrm{real}}$ and $R^{(0)} \stackrel{d}{=} R_{\mathrm{ind}}$.

Fix $\ell \in [m]$ and condition on $R_{\neq \ell} := \bigcup_{j \neq \ell} (\{e_j\} \times R_j^{(\ell)})$. If $R_{\neq \ell} \notin \cI(\cF)$, both conditional avoidance probabilities vanish. Otherwise, put
\[
  C_* \;:=\; \bigl\{c \in [Q] : \exists F \in \cF,\; (e_\ell, c) \in F,\; F \setminus \{(e_\ell, c)\} \subseteq R_{\neq \ell}\bigr\}.
\]
By single-valuedness of $\cF$ on $E_0$, we have $R_{\neq \ell} \cup (\{e_\ell\} \times R_\ell) \in \cI(\cF)$ if and only if $R_\ell \cap C_* = \emptyset$. Therefore,
\[
  \PP\bigl(R^{(\ell)} \in \cI(\cF) \mid R_{\neq \ell}\bigr) \;=\; 1 - \frac{|C_*|\, p}{Q} \;\le\; \left(1 - \frac{p}{Q}\right)^{|C_*|} \;=\; \PP\bigl(R^{(\ell - 1)} \in \cI(\cF) \mid R_{\neq \ell}\bigr).
\]
Averaging over $R_{\neq \ell}$ and telescoping over $\ell = 1, \dots, m$ completes the proof.

### Product Swap-Bijection Asymmetric LLL

To avoid pairwise colour-collision bad events altogether, we generalize the swap-bijection negative dependency of Erd\H{o}s--Spencer~\cite{ErdosSpencer1991} and Lu--Sz\'ekely~\cite{LuSzekely2007} to a product of two independent spaces of random injections: one mapping vertices of $H$ into host vertices and the other mapping edges of $H$ injectively into the available colour palette.

**Lemma (Product swap-bijection negative dependency and asymmetric LLL).** 
Let $U_1, V_1, U_2, V_2$ be finite sets with $|U_1| \le |V_1|$ and $|U_2| \le |V_2|$, and endow the product space
\[
  \Omega \;:=\; \Inj(U_1, V_1) \times \Inj(U_2, V_2) \qquad \bigl(|\Omega| = (|V_1|)_{|U_1|}\, (|V_2|)_{|U_2|} \ge 1\bigr)
\]
with the uniform probability measure. Given a finite index set $I$ and partial injections $g_{1, i} : U_{1, i} \hookrightarrow V_1$ ($U_{1, i} \subseteq U_1$) and $g_{2, i} : U_{2, i} \hookrightarrow V_2$ ($U_{2, i} \subseteq U_2$) for $i \in I$ (either domain may be empty), define
\[
  A_i \;:=\; \bigl\{(\phi_1, \phi_2) \in \Omega : \phi_1|_{U_{1, i}} = g_{1, i},\; \phi_2|_{U_{2, i}} = g_{2, i}\bigr\}, \qquad \PP(A_i) \;=\; \frac{1}{(|V_1|)_{|U_{1, i}|}\,(|V_2|)_{|U_{2, i}|}}.
\]
Write $i \sim j$ ($i \neq j$) if $(U_{1, i} \cap U_{1, j}) \cup (g_{1, i}(U_{1, i}) \cap g_{1, j}(U_{1, j})) \cup (U_{2, i} \cap U_{2, j}) \cup (g_{2, i}(U_{2, i}) \cap g_{2, j}(U_{2, j})) \neq \emptyset$, and set $\Gamma(i) := \{j \in I \setminus \{i\} : i \sim j\}$. Then:

  
- For every $i \in I$ and $S \subseteq I \setminus (\{i\} \cup \Gamma(i))$, letting $E_S := \bigcap_{j \in S} A_j^c$, we have $|A_i \cap E_S| \cdot |\Omega| \le |A_i| \cdot |E_S|$.
  
- If reals $x_i \in [0, 1)$ ($i \in I$) satisfy $\PP(A_i) \le x_i \prod_{j \in \Gamma(i)} (1 - x_j)$ for all $i \in I$, then $\PP\bigl(\bigcap_{j \in M} A_j^c\bigr) \ge \prod_{j \in M} (1 - x_j) > 0$ for every $M \subseteq I$.

**Proof.** 
For~\textup{(a)}, partition $\Omega = \bigsqcup_{(h_1, h_2)} F_{h_1, h_2}$ into equal-sized fibres $F_{h_1, h_2} := \{(\phi_1, \phi_2) \in \Omega : \phi_1|_{U_{1, i}} = h_1,\, \phi_2|_{U_{2, i}} = h_2\}$ indexed by $\Inj(U_{1, i}, V_1) \times \Inj(U_{2, i}, V_2)$, so that $F_{g_{1, i}, g_{2, i}} = A_i$ and $|F_{h_1, h_2}| = |A_i|$.

Fix any $(h_1, h_2)$ and, for each $r \in \{1, 2\}$, put $R_{r, 0} := g_{r, i}(U_{r, i})$ and $R_{r, 1} := h_r(U_{r, i})$. Choose a bijection $\tau_r : R_{r, 1} \setminus R_{r, 0} \xrightarrow{\sim} R_{r, 0} \setminus R_{r, 1}$, and define $\sigma_r : V_r \setminus R_{r, 0} \xrightarrow{\sim} V_r \setminus R_{r, 1}$ to agree with $\tau_r$ on $R_{r, 1} \setminus R_{r, 0}$ and with the identity on $V_r \setminus (R_{r, 0} \cup R_{r, 1})$ (taking $\sigma_r = \mathrm{id}_{V_r}$ if $U_{r, i} = \emptyset$). Define the bijection $\Phi = (\Phi_1, \Phi_2) : F_{g_{1, i}, g_{2, i}} \xrightarrow{\sim} F_{h_1, h_2}$ by $\Phi_r(\phi_r)|_{U_{r, i}} := h_r$ and $\Phi_r(\phi_r)|_{U_r \setminus U_{r, i}} := \sigma_r \circ (\phi_r|_{U_r \setminus U_{r, i}})$.

If some $(\phi_1, \phi_2) \in A_i \cap E_S$ satisfied $\Phi(\phi_1, \phi_2) \in A_j$ for some $j \in S$, then for each $r \in \{1, 2\}$ and $u \in U_{r, j}$, the disjointness relations $U_{r, j} \cap U_{r, i} = \emptyset$ and $g_{r, j}(U_{r, j}) \cap R_{r, 0} = \emptyset$ would give $\sigma_r(\phi_r(u)) = g_{r, j}(u) \notin R_{r, 0} \supseteq \sigma_r(R_{r, 1} \setminus R_{r, 0})$. Hence $\phi_r(u) \in V_r \setminus (R_{r, 0} \cup R_{r, 1})$ and $\phi_r(u) = g_{r, j}(u)$, contradicting $(\phi_1, \phi_2) \notin A_j$. Thus $|A_i \cap E_S| \le |F_{h_1, h_2} \cap E_S|$; summing over all fibres yields~\textup{(a)}.

Part~\textup{(b)} then follows directly from the lopsided asymmetric Lov\'asz Local Lemma of Erd\H{o}s and Spencer once~\textup{(a)} establishes the negative dependency condition $\PP(A_i \mid E_S) \le \PP(A_i)$.

## Dual Vertex-and-Colour and Universal-Bin Pre-Embedding

### Parameters, Universal Bin Partition, and Statement of Pre-Embedding

Fix integers $k \ge 3$ and $\Delta \ge 1$, and a real number $\varepsilon' \in (0, 1/20]$. Define the integer parameters
\begin{gather*}
  s \;:=\; \left\lceil \frac{1}{\varepsilon'} \right\rceil, \qquad t \;:=\; \left\lceil \frac{2}{\varepsilon'} \right\rceil + 1, \qquad K \;:=\; \left\lceil \frac{k^2 \Delta}{\varepsilon'} \right\rceil^t, \qquad D \;:=\; 2 \left\lceil \frac{2 K}{\varepsilon'} \right\rceil + 1, \\
  N_{\mathrm{gad}} \;:=\; 2 K t^K K^{\Delta K}, \\
  \Omega_0(k, \Delta, \varepsilon', D) \;:=\; \max\!\Bigl(8\Delta N_{\mathrm{gad}} (k\Delta)^{D + 2 K},\;\; 2 (8 s)^K 4^{\Delta K} K^{K + 3},\;\; \bigl(1000 s k \Delta^3 K^2 11^{k + 1} k!\bigr)^4\Bigr), \\
  n_0(k, \Delta, \varepsilon', D) \;:=\; \left\lceil \Omega_0(k, \Delta, \varepsilon', D)^{1 / \varepsilon'} \right\rceil.
\end{gather*}
For $n \ge n_0(k, \Delta, \varepsilon', D)$ and $p_1 \in (0, 1)$, set $\omega := n^{\varepsilon'} \ge \Omega_0$ and $\delta := \omega^{-1} = n^{-\varepsilon'}$. Each parameter plays a concrete scaling role: $s = \lceil 1/\varepsilon' \rceil$ ensures that $s$ disjoint covering rounds shrink uncovered roots by $\omega^{-1}$ per round down to zero; $t = \lceil 2/\varepsilon' \rceil + 1$ lets a single root grow by $\omega$ per layer to size $n$ in $t - 1$ layers so that the $t$-th layer avoids $X_{\mathrm{vert}}$ and seals $X_{\mathrm{vert}}$ inside the embedded interior $\phi_0(T_{t-1}) \subseteq \phi_0(W_\bullet)$; and $D = 2\lceil 2K/\varepsilon' \rceil + 1$ forces any Round-2 cover component meeting $s_i \ge 2$ gadgets to span at least $K s_i / \varepsilon'$ edges so that $\omega^{e(B_i)} \ge n^{K s_i}$ pays for all absorbed vertices.

For the $Q$-free universal bin partition, reserve the sublinear label interval $(0, \gamma_{\mathrm{res}}]$ via
\[
  Q_{\mathrm{base}} \;:=\; \left\lceil \frac{n}{4 k} \right\rceil, \qquad \gamma_{\mathrm{res}} \;:=\; \omega^{-3/4}, \qquad M_{\mathrm{bin}} \;:=\; \left\lfloor \frac{\gamma_{\mathrm{res}}\,Q_{\mathrm{base}}}{2} \right\rfloor, \qquad m_{\mathrm{bin}} \;:=\; \left\lfloor \frac{M_{\mathrm{bin}}}{s} \right\rfloor,
\]
chosen in the window $\omega^{-1} \ll \gamma_{\mathrm{res}} = \omega^{-3/4} \ll \omega^{-1/2}$ so that Round~1 receives far more than $\Delta K\delta n$ bin colours per slice while Round~2 retains positive slot density $\alpha_{\mathrm{slot}} > 0$ at surplus $\omega^{-1/2}$ in Lemma~(lem:slot-sep). Define the separated intervals
\[
  I_b \;:=\; \left(\frac{2 b - 2}{Q_{\mathrm{base}}},\; \frac{2 b - 1}{Q_{\mathrm{base}}}\right] \;\subseteq\; (0, \gamma_{\mathrm{res}}] \qquad (b \in [M_{\mathrm{bin}}]).
\]
Fix deterministic disjoint slices $B_1^{\mathrm{bin}} \sqcup \dots \sqcup B_s^{\mathrm{bin}} \subseteq [M_{\mathrm{bin}}]$ of size $m_{\mathrm{bin}}$. For every integer $Q \in (\omega^2, \frac{2\Delta n}{k}]$, also fix deterministic disjoint slices $B_1^{(Q)} \sqcup \dots \sqcup B_s^{(Q)} \subseteq [Q]$ of size $m_Q := \lfloor Q / s \rfloor$.

Given edge labels $\mathbf{U} = (U_e)_{e \in \binom{[n]}{k}}$, define the bin map $\beta(e) := b$ if $U_e \in I_b$ ($b \in [M_{\mathrm{bin}}]$) and $\beta(e) := 0$ otherwise. A sub-hypergraph $F$ is *$\kappa$-rainbow in $A$* if $\kappa(e) \in A$ for all $e \in E(F)$ and $\kappa$ is injective on $E(F)$. Because consecutive intervals $I_b$ are separated by gaps of width $1/Q_{\mathrm{base}}$, any $\beta$-rainbow sub-hypergraph $F$ in $[M_{\mathrm{bin}}]$ satisfies $U_e \in (0, \gamma_{\mathrm{res}}]$ for all $e \in E(F)$ and $|U_{e_1} - U_{e_2}| > 1/Q_{\mathrm{base}}$ for all distinct $e_1, e_2 \in E(F)$, and is therefore simultaneously $\chi_Q$-rainbow for every integer $Q \ge Q_{\mathrm{base}}$.

We record three elementary numerical consequences of $n \ge n_0(k, \Delta, \varepsilon', D)$ (noting $s \in [20, 2/\varepsilon')$, $t \ge 41$, $K \ge 180^{41} > 10^{92}$, and $n = \omega^{1/\varepsilon'} \ge \omega^{20} > \omega \ge \Omega_0$):
\begin{align}
  \omega^{1/4} &\;\ge\; 1000 s k \Delta^3 K^2 11^{k + 1} k! > \max(128 k s \Delta K,\, 1000), \notag \\
  \omega &\;\ge\; 8\Delta N_{\mathrm{gad}} (k\Delta)^{D + 2 K} > 16 s \Delta K \cdot 3^K K^{\Delta K},  \\
  8 k\ln n &\;<\; \omega \quad \text{and} \quad 16 s \Delta K \cdot 3^K K^{\Delta K} n < \omega e^\omega < e^{2\omega} < \tfrac{1}{2} e^{\frac{1}{4}\omega^4},  \\
  M_{\mathrm{bin}} &\;\in\; \bigl[\tfrac{1}{4}\gamma_{\mathrm{res}} Q_{\mathrm{base}},\, \tfrac{1}{2}\gamma_{\mathrm{res}} Q_{\mathrm{base}}\bigr] \subset [2 s, n), \qquad m_{\mathrm{bin}} \ge \frac{\omega^{-3/4} n}{32 k s} > 4\Delta K \delta n, 
\end{align}
and likewise $\frac{1}{4} m_Q \ge \frac{Q}{8 s} > 2(\Delta K + 1)\delta Q > \Delta K$ for every $Q \in (\omega^2, \frac{2\Delta n}{k}]$.

Define $\cH_n^{(k)}(\Delta, \varepsilon', p_1)$ as the family of all $k$-graphs $H$ on $[n]$ with $\Delta(H) \le \Delta$ whose every nonempty $F \subseteq H$ ($e(F) \ge 1$) satisfies $n^{v(F)} p_1^{e(F)} \ge \omega^{8 e(F)} n$. Call a finite $k$-graph $L$ *legal* if $\Delta(L) \le \Delta$ and every $F \subseteq L$ with $e(F) \ge 1$ satisfies $n^{v(F)} p_1^{e(F)} \ge \omega^{8 e(F)} n$; every legal $L$ on $V(L) \subseteq [K]$ has $e(L) \le \lfloor \Delta K / k \rfloor \le \Delta K$, with fewer than $2 K^{\Delta K}$ choices of edge set.

The *$2$-section* of $H$ joins distinct $u, w \in V(H)$ whenever $\{u, w\} \subseteq e$ for some $e \in E(H)$; connectedness, components, and graph distance $d_H(\cdot, \cdot)$ refer to this $2$-section. For subsets $A, W \subseteq V(H)$, define the closed neighbourhood, interior, and boundary by
\[
  N_H[A] \;:=\; A \cup \bigcup_{\substack{e \in E(H) \\ e \cap A \neq \emptyset}} e, \qquad
  W_\bullet \;:=\; \bigl\{w \in W : N_H[\{w\}] \subseteq W\bigr\}, \qquad
  \partial W \;:=\; W \setminus W_\bullet.
\]
Since each vertex of $H$ lies in at most $\Delta$ edges (each adding at most $k - 1$ neighbours), every $A \subseteq V(H)$ satisfies $|N_H[A]| \le ((k - 1)\Delta + 1)|A| \le k\Delta |A|$, and every $2$-section ball satisfies $|B_H(v, R)| \le (k\Delta)^R$ for all $R \ge 0$.

A sub-hypergraph $F \subseteq H$ is an *extension* of $R \subseteq V(H)$ if $R \subsetneq V(F)$ and every $2$-section component of $F$ meets $R$; put $\tv(F) := |V(F) \setminus R| \ge 1$ and $\te(F) := |E(F) \setminus E(F[R])| \ge 1$. Call $F$ *easy* if $n^{\tv(F)} p_1^{\te(F)} \ge \omega^{7 \te(F)}$ and *hard* otherwise. A subset $W = W_1 \sqcup \dots \sqcup W_\ell \subseteq V(H)$ is *$(K, D)$-suitable* if $1 \le |W_i| \le K$, $d_H(W_i, W_j) \ge D$ for all $i < j$, and each $W_i$ has no hard extensions in $H$.

Let $\cR_1 := \bigl(E(G_1), (U_e)_{e \in E(G_1)}\bigr)$. We say that:

  
- $(G_1, \beta)$ is *bin-rainbow $s_0$-good for $H$* if for every $X \subseteq [n]$ with $|X| \le s_0$, there exist a $(K, D)$-suitable $W \subseteq V(H)$ ($|W| \le K |X|$) and an injection $\phi_0 : W \hookrightarrow [n]$ such that $\phi_0(H[W]) \subseteq G_1$ is $\beta$-rainbow in $[M_{\mathrm{bin}}]$ and $X \subseteq \phi_0(W_\bullet)$;
  
- for $Q \ge 1$, $(G_1, \chi_Q)$ is *dual vertex+colour $s_0$-good for $H$* if for every $X_{\mathrm{vert}} \subseteq [n]$ and $X_{\mathrm{col}} \subseteq [Q]$ with $|X_{\mathrm{vert}}|, |X_{\mathrm{col}}| \le s_0$, there exist a $(K, D)$-suitable $W \subseteq V(H)$ ($|W| \le K(|X_{\mathrm{vert}}| + |X_{\mathrm{col}}|)$) and an injection $\phi_0 : W \hookrightarrow [n]$ such that $\phi_0(H[W]) \subseteq G_1$ is $\chi_Q$-rainbow in $[Q]$, $X_{\mathrm{vert}} \subseteq \phi_0(W_\bullet)$, and $X_{\mathrm{col}} \subseteq \chi_Q(\phi_0(E(H[W])))$.

**Proposition (Simultaneous bin-rainbow and dual vertex+colour pre-embedding).** 
For all $k \ge 3$, $\Delta \ge 1$, $\varepsilon' \in (0, 1/20]$, $n \ge n_0(k, \Delta, \varepsilon', D)$, and $p_1 \in (0, 1)$, let $G_1 \sim G^{(k)}(n, p_1)$ and independently $\mathbf{U} \sim \Unif([0, 1])^{\binom{[n]}{k}}$.

  
- *($Q$-free bin-rainbow pre-embedding)* There is an $\cR_1$-measurable event $\cE_{\mathrm{good}}^{\mathrm{bin}}$ with $\PP(\cE_{\mathrm{good}}^{\mathrm{bin}}) \ge 1 - \frac{1}{2}\exp\bigl(-\frac{1}{3} n^{4\varepsilon'}\bigr)$ on which $(G_1, \beta)$ is simultaneously bin-rainbow $\delta n$-good for every $H \in \cH_n^{(k)}(\Delta, \varepsilon', p_1)$.
  
- *(Exact-palette dual vertex+colour pre-embedding)* For each fixed integer $Q$ with $\omega^2 < Q \le 2\Delta n / k$, there is an $\cR_1$-measurable event $\cE_{\mathrm{dual}}(Q)$ of probability at least $1 - \exp\bigl(-\frac{1}{3} n^{4\varepsilon'}\bigr)$ on which $(G_1, \chi_Q)$ is simultaneously dual vertex+colour $\delta m$-good for every $H \in \cH_n^{(k)}(\Delta, \varepsilon', p_1)$ with $m := e(H) \in \bigl(\frac{2}{3} Q,\, Q\bigr]$.

### Hard-Extension Closure and Layered Gadgets

Each Round-1 gadget must be closed under hard extensions: a hard extension would break both the Round-1 double-counting bound in Lemma~(lem:layer-ext) and the Round-2 LLL estimate $n^{\tv} q^{\te} \ge \omega^{\te}$ in Proposition~(prop:lemmaB). Because every nonempty sub-hypergraph of $H \in \cH_n^{(k)}(\Delta, \varepsilon', p_1)$ satisfies the stronger $\omega^8$-density bound while hard extensions fail at $\omega^7$, iteratively absorbing hard extensions decreases the closure potential $h(F)$ by $\omega^{-\te}$ per step and terminates with $|T| \le \frac{k}{\varepsilon'} |S|$.

**Lemma (Hard-extension closure).** 
Let $n \ge 2$, $\varepsilon' \in (0, 1/20]$, $p_1 \in (0, 1)$, and $H \in \cH_n^{(k)}(\Delta, \varepsilon', p_1)$. For every nonempty $S \subseteq V(H)$ with $H[S]$ $2$-section connected, there exists $T \subseteq V(H)$ containing $S$ such that $H[T]$ is $2$-section connected, $T$ has no hard extensions in $H$, and $|T| - |S| \le (k - 1)(e(H[T]) - e(H[S])) \le \frac{k - 1}{\varepsilon'}(|S| - 1)$; hence $|T| \le \frac{k}{\varepsilon'} |S|$ (and $T = S$ when $|S| = 1$).

**Proof.** 
Set $h(F) := n^{v(F)} p_1^{e(F)} \omega^{-8 e(F)}$ for $F \subseteq H$; then $h(F) \ge n$ whenever $e(F) \ge 1$, $p_1 \omega^{-8} < 1$, and $h(F) \le n^{v(F)}$. Starting from $S_0 := S$ and $F_0 := H[S_0]$, while $S_{i-1}$ admits a hard extension $F' \subseteq H$, set $S_i := V(F')$ and $F_i := H[S_i]$. Writing $\te(F_i) := e(F_i) - e(F_{i-1}) \ge \te(F') \ge 1$, we obtain
\[
  \frac{h(F_i)}{h(F_{i-1})} \;=\; \bigl(n^{\tv(F')} p_1^{\te(F')} \omega^{-8\te(F')}\bigr)\,(p_1 \omega^{-8})^{\te(F_i) - \te(F')} \;<\; \omega^{-\te(F_i)} \;=\; n^{-\varepsilon' \te(F_i)}.
\]
Each $F_i$ stays $2$-section connected, and growing $S_{i-1}$ to $S_i$ along bridging edges gives $|S_i| - |S_{i-1}| \le (k - 1)\te(F_i)$. By finiteness, the process stops at some $T := S_r$ with no hard extensions. If $r \ge 1$, then $n \le h(F_r) < n^{|S| - \varepsilon'(e(F_r) - e(F_0))}$, forcing $e(F_r) - e(F_0) < \frac{|S| - 1}{\varepsilon'}$ (impossible if $|S| = 1$) and $|T| - |S| \le \frac{k - 1}{\varepsilon'}(|S| - 1)$.

A *$t$-gadget* for $H \in \cH_n^{(k)}(\Delta, \varepsilon', p_1)$ rooted at $v \in V(H)$ is an induced $2$-section connected sub-hypergraph $J = H[T_t]$ ($1 \le v(J) \le K$) equipped with a filtration $\{v\} = T_0 \subseteq T_1 \subseteq \dots \subseteq T_t = V(J)$ such that for every $1 \le i \le t$, $N_H[T_{i-1}] \subseteq T_i$, $H[T_i]$ is $2$-section connected, and $T_i$ has no hard extensions in $H$. Its *stabilization index* is $t_* := \min\{i \in \{0, \dots, t\} : T_i = T_t\}$. For an induced sub-hypergraph $J = L[V(J)]$ of a $k$-graph $L$, write $\partial_L J := \{w \in V(J) : w \in e \text{ for some } e \in E(L) \setminus E(J)\}$ for its relative boundary.

**Lemma (Gadget existence and well-separated copies).** 
\leavevmode

  
- For every $H \in \cH_n^{(k)}(\Delta, \varepsilon', p_1)$ and $v \in V(H)$, setting $T_0 := \{v\}$ and letting $T_{i+1}$ be the closure of $N_H[T_i]$ from Lemma~(lem:closure) produces a $t$-gadget rooted at $v$ with $|T_i| \le \lceil \frac{k^2\Delta}{\varepsilon'} \rceil^i$ (hence $v(J) \le K$). If $d_H(v) \ge 1$, then $e(H[T_1]) \ge d_H(v) \ge 1$ and $t_* \ge 1$.
  
- In any $t$-gadget $(J, v, T_0, \dots, T_t)$ with stabilization index $t_*$, setting $J_i := J[T_i]$, we have $T_0 \subsetneq \dots \subsetneq T_{t_*} = \dots = T_t$, with $e(J_i) > e(J_{i-1})$ and $|\partial_{J_i} J_{i-1}| \ge 1$ for all $1 \le i \le t_*$.
  
- For $n \ge n_0(k, \Delta, \varepsilon', D)$, every $H \in \cH_n^{(k)}(\Delta, \varepsilon', p_1)$ contains $\lceil \delta n \rceil$ copies $W_1, \dots, W_{\lceil \delta n \rceil}$ of a single canonical $t$-gadget $(J, 1, T_0, \dots, T_t)$ on $V(J) = [r] \subseteq [K]$ at pairwise distance $d_H(W_a, W_b) \ge D$ ($a < b$). Whenever $m := e(H) \ge 1$, $H$ also contains $\lceil 2\delta m \rceil$ such $D$-separated copies of a single canonical $t$-gadget satisfying $t_* \ge 1$ and $e(J_1) \ge 1$.

**Proof.** 
Part~\textup{(a)} follows by induction from Lemma~(lem:closure), since $H[N_H[T_i]]$ remains $2$-section connected and $|N_H[T_i]| \le k\Delta |T_i|$. For~\textup{(b)}, if $T_i = T_{i-1}$, then $N_H[T_{i-1}] = T_{i-1}$, so connectedness forces $T_{i-1} = T_t$ and $t_* \le i - 1$; hence $T_{i-1} \subsetneq T_i$ for $1 \le i \le t_*$, and connectedness supplies an edge crossing from $T_{i-1}$ to $T_i \setminus T_{i-1}$.

For~\textup{(c)}, relabelling onto $[r] \subseteq [K]$ yields fewer than $N_{\mathrm{gad}}$ isomorphism types. Pigeonholing on $V(H)$ (size $n$) or on $\{v : d_H(v) \ge 1\}$ (size at least $k m / \Delta$ when $m \ge 1$) and greedily deleting $B_H(v, D + 2 K)$ (of size at most $(k\Delta)^{D + 2 K}$) yields at least $\lceil n / (N_{\mathrm{gad}}(k\Delta)^{D + 2 K}) \rceil \ge \lceil \delta n \rceil$ copies in general and at least $\lceil \frac{k m}{\Delta N_{\mathrm{gad}}(k\Delta)^{D + 2 K}} \rceil \ge \lceil 2\delta m \rceil$ copies with $t_* \ge 1$ by~(eq:nc1).

### Unified Layer Extension and Proof of Pre-Embedding

Fix a balanced partition $[n] = V_1 \sqcup \dots \sqcup V_s$ with $\lfloor n / s \rfloor \le |V_j| \le \lceil n / s \rceil$. Call $(J, L)$ an *admissible pair* if $L$ is a legal $k$-graph on $V(L) \subseteq [K]$ and $J = L[V(J)]$ satisfies $\emptyset \neq V(J) \subsetneq V(L)$, $e(L) > e(J)$, and every extension of $V(J)$ in $L$ is easy. For a nonempty multiset $\cJ = \{\psi_\alpha : \alpha \in I\}$ of injections $V(J) \to [n]$ of size $e(\cJ) := |I|$, put
\[
  d_{\cJ}^*(x) := \bigl|\{\alpha \in I : x \in \psi_\alpha(\partial_L J)\}\bigr|, \qquad
  d_{\cJ}^*(x, y) := \bigl|\{\alpha \in I : \{x, y\} \subseteq \psi_\alpha(\partial_L J)\}\bigr| \quad (x \neq y),
\]
and set $\Delta^*(\cJ) := \max_x d_{\cJ}^*(x)$ and $\Delta_2^*(\cJ) := \max_{x \neq y} d_{\cJ}^*(x, y)$. The pair-codegree cap $\Delta_2^*(\cJ) \le 1$ in Lemma~(lem:layer-ext)\textup{(a)} is imposed precisely to control the double-counting case where a cover element meets $\partial_L J$ in $r \ge 2$ vertices, and the pair-avoidance set $Y \subseteq \binom{[n]}{2}$ forbids already-used boundary pairs when building $\cJ_{i+1}$ so that $\Delta_2^*(\cJ_{i+1}) \le 1$ is maintained inductively; meanwhile, exact-palette mode requires the separate colour-rooted base extension~\textup{(b)} to force a designated gadget edge $e_*$ to absorb each heavy colour in $X_{\mathrm{col}}$.

**Lemma (Unified rainbow layer extension and colour-rooted base extension).** 
Let $n \ge n_0(k, \Delta, \varepsilon', D)$ and $p_1 \in (0, 1)$, and let $(M_{\mathrm{pal}}, Q_{\mathrm{den}}, \kappa, (B_j)_{j=1}^s, m_0)$ be either *bin mode* $(M_{\mathrm{bin}}, Q_{\mathrm{base}}, \beta, (B_j^{\mathrm{bin}}), m_{\mathrm{bin}})$ or *exact-palette mode* $(Q, Q, \chi_Q, (B_j^{(Q)}), m_Q)$ for a fixed integer $Q \in (\omega^2, \frac{2\Delta n}{k}]$.

  
- *($\kappa$-rainbow admissible layer extension)* With probability at least $1 - \frac{1}{2}\exp(-\frac{1}{3}\omega^4)$ over $(G_1, \kappa)$, for every $j \in [s]$, every admissible pair $(J, L)$, every $\kappa$-labelled multiset $\cJ^{\kappa} = \{(\psi_\alpha, C_\alpha) : \alpha \in I\}$ with $1 \le e(\cJ) \le n$, $\Delta^*(\cJ) \le \frac{K^2 e(\cJ)}{n} + 1$, $\Delta_2^*(\cJ) \le 1$, and $C_\alpha \subseteq [M_{\mathrm{pal}}]$ ($|C_\alpha| \le \Delta K$), and all $S \subseteq [n]$, $Y \subseteq \binom{[n]}{2}$, $S_{\mathrm{col}} \subseteq B_j$ satisfying $|S| \le \frac{n}{2 s}$, $|S| + |Y| \le \omega^3 e(\cJ)$, $|Y| \le K^2 n$, and $|S_{\mathrm{col}}| \le \min(\frac{1}{4} m_0, \omega^3 e(\cJ))$, there exist $\alpha \in I$ and an injection $\psi' : V(L) \to [n]$ extending $\psi_\alpha$ such that $\psi'(E(L) \setminus E(J)) \subseteq E(G_1)$, $\psi'(V(L) \setminus V(J)) \subseteq V_j \setminus S$, $\binom{\psi'(V(L) \setminus V(J))}{2} \cap Y = \emptyset$, and $\psi'(E(L) \setminus E(J))$ is $\kappa$-rainbow in $B_j \setminus (S_{\mathrm{col}} \cup C_\alpha)$.

  
- *(Colour-rooted base extension in exact-palette mode)* In exact-palette mode, with probability at least $1 - \frac{1}{2}\exp(-\frac{1}{3}\omega^4)$ over $(G_1, \chi_Q)$, for every $j \in [s]$, every legal $k$-graph $L$ on $V(L) \subseteq [K]$ with $e(L) \ge 1$, every $e_* \in E(L)$, every nonempty $U_{\mathrm{col}} \subseteq [Q]$ with $1 \le |U_{\mathrm{col}}| \le \delta Q$, and all $S \subseteq [n]$, $Y \subseteq \binom{[n]}{2}$, $S_{\mathrm{col}} \subseteq B_j^{(Q)}$ satisfying $|S| \le \frac{n}{2 s}$, $|S| + |Y| \le \omega^3 |U_{\mathrm{col}}|$, $|Y| \le K^2 n$, and $|S_{\mathrm{col}}| \le \min(\frac{1}{4} m_Q, \omega^3 |U_{\mathrm{col}}|)$, there exists an injection $\psi : V(L) \hookrightarrow V_j \setminus S$ such that $\psi(E(L)) \subseteq E(G_1)$, $\binom{\psi(V(L))}{2} \cap Y = \emptyset$, $\chi_Q(\psi(e_*)) \in U_{\mathrm{col}}$, and $\psi(E(L) \setminus \{e_*\})$ is $\chi_Q$-rainbow in $B_j^{(Q)} \setminus (S_{\mathrm{col}} \cup U_{\mathrm{col}})$.

**Proof.** 
In both modes, $R_{\mathrm{real}}^{\kappa} := \{(e, b) \in \binom{[n]}{k} \times [M_{\mathrm{pal}}] : e \in E(G_1),\, \kappa(e) = b\}$ has the law $\{(e, \tilde{\chi}(e)) : e \in \widetilde{G}\}$ for independent $\widetilde{G} \sim V_{\tilde{p}_1}(\binom{[n]}{k})$ ($\tilde{p}_1 := p_1 \frac{M_{\mathrm{pal}}}{Q_{\mathrm{den}}} \in (0, p_1]$) and $\tilde{\chi} \sim \Unif([M_{\mathrm{pal}}])^{\binom{[n]}{k}}$, where $\tilde{p}_1 / M_{\mathrm{pal}} = p_1 / Q_{\mathrm{den}}$.

For~\textup{(a)}, put $d := v(L) - v(J) \in [1, K - 1]$ and $r_0 := e(L) - e(J) \in [1, \Delta K]$. For each $\alpha \in I$, the available host set $W_\alpha := V_j \setminus (S \cup \psi_\alpha(V(J)))$ has size at least $\frac{n}{4 s}$ by~(eq:nc1). Among the $(|W_\alpha|)_d \ge (\frac{n}{8 s})^d$ injective maps $V(L) \setminus V(J) \hookrightarrow W_\alpha$, at most $\frac{64 s^2 K^4}{n}(|W_\alpha|)_d \le \frac{1}{2}(|W_\alpha|)_d$ contain a pair from $Y$, leaving at least $\frac{1}{2}(\frac{n}{8 s})^d$ valid vertex extensions $\psi'$.

By~(eq:nc3), $|B_j \setminus (S_{\mathrm{col}} \cup C_\alpha)| \ge \frac{1}{2} m_0$, giving at least $(\frac{m_0}{4})^{r_0}$ label injections $\sigma : E(L) \setminus E(J) \hookrightarrow B_j \setminus (S_{\mathrm{col}} \cup C_\alpha)$. Thus the set $\Phi_{\mathrm{ext}}$ of valid triples $(\alpha, \psi', \sigma)$ satisfies $|\Phi_{\mathrm{ext}}| \ge \frac{1}{2}(\frac{n}{8 s})^d (\frac{m_0}{4})^{r_0} e(\cJ)$.

Form the single-valued $r_0$-bounded hypergraph $\cL_{\mathrm{ext}} := \{\{(\psi'(e), \sigma(e)) : e \in E(L) \setminus E(J)\} : (\alpha, \psi', \sigma) \in \Phi_{\mathrm{ext}}\}$, set $q_2 := \frac{p_1 / Q_{\mathrm{den}}}{2 r_0}$, and let $\cC'$ be a pruned cover of $\cL_{\mathrm{ext}}$. Fix $F_\kappa \in \cC'$ with underlying legal $k$-graph $F$ ($1 \le e(F) \le r_0$). Each triple containing $F_\kappa$ determines an injection $h : V(F) \hookrightarrow V(L)$ (at most $K^K$ choices) mapping $E(F)$ into $E(L) \setminus E(J)$ and fixes $e(F)$ values of $\sigma$, leaving at most $m_0^{r_0 - e(F)}$ completions of $\sigma$ in $B_j$.

Let $r := |h(V(F)) \cap V(J)| \in \{0, \dots, v(F) - 1\}$ (since $J = L[V(J)]$ is induced) and $\tv := v(F) - r \ge 1$. Because every vertex of $F$ is incident to an edge of $E(L) \setminus E(J)$, the $r$ vertices in $V(J)$ lie in $\partial_L J$:
if $r = 0$, legality gives $n^{\tv} \ge n \omega^{8 e(F)} p_1^{-e(F)}$ and $\alpha$ has at most $e(\cJ) \le n$ choices;
if $r = 1$, legality gives $n^{\tv} \ge \omega^{8 e(F)} p_1^{-e(F)}$ and $\alpha$ has at most $\Delta^*(\cJ) \le K^2 + 1$ choices;
if $r \ge 2$, every component of $h(F)$ meeting $V(J)$ is an easy extension while disjoint components are legal, giving $n^{\tv} \ge \omega^{7 e(F)} p_1^{-e(F)}$ with at most $\Delta_2^*(\cJ) \le 1$ choice for $\alpha$.

In all three cases, $F_\kappa$ lies in at most $K^{K + 3} n^d p_1^{e(F)} \omega^{-7 e(F)} m_0^{r_0 - e(F)}$ triples of $\Phi_{\mathrm{ext}}$. Double counting with $\frac{\omega^7 m_0}{2 r_0 Q_{\mathrm{den}}} \ge \frac{\omega^{25/4}}{16 s \Delta K} \ge \omega^6$ from~(eq:nc1) and~(eq:nc3) gives
\[
  w_{q_2}(\cC') \;\ge\; \frac{e(\cJ)}{2(8 s)^d 4^{r_0} K^{K + 3}}\,\omega^6 \;>\; \omega^4 e(\cJ).
\]
Lemmas~(lem:hybrid-dom) and~(lem:small-edge)(c) bound the per-instance failure probability by $e^{-\omega^4 e(\cJ)}$. Union-bounding over $j \in [s]$, $(J, L)$ ($< 2 \cdot 3^K K^{\Delta K}$ pairs), $e = e(\cJ) \in [n]$, $\cJ^{\kappa}$ ($\le n^{(K + 1 + 2\Delta K) e}$), $S \sqcup Y$ ($\le 2 n^{2\omega^3 e}$), and $S_{\mathrm{col}}$ ($\le 2 n^{2\omega^3 e}$) using~(eq:nc1)--(eq:nc2) bounds total failure by $< \frac{1}{2}\exp(-\frac{1}{3}\omega^4)$.

For~\textup{(b)}, put $d := v(L) \in [k, K]$ and $r_0 := e(L) \in [1, \Delta K]$. As in~\textup{(a)}, the valid pairs $(\psi, \sigma)$ form a set $\Phi_{\mathrm{col}}$ of size at least $\frac{1}{2}(\frac{n}{8 s})^d |U_{\mathrm{col}}| (\frac{m_Q}{4})^{r_0 - 1}$. Set $\cL_{\mathrm{col}} := \{\{(\psi(e), \sigma(e)) : e \in E(L)\} : (\psi, \sigma) \in \Phi_{\mathrm{col}}\}$ and $q_2 := \frac{p_1 / Q}{2 r_0}$.

Fix $F_{\mathrm{col}}$ in a pruned cover $\cC'$ with underlying legal $F$ ($1 \le e(F) \le r_0$), write $\Col(F_{\mathrm{col}}) := \{c \in [Q] : (f, c) \in F_{\mathrm{col}} \text{ for some } f\}$ for its colour projection, and let $N(F_{\mathrm{col}})$ be the number of pairs $(\psi, \sigma) \in \Phi_{\mathrm{col}}$ whose image contains $F_{\mathrm{col}}$. There are at most $K^K n^{d - v(F)}$ maps $\psi$ covering $V(F)$.

If $\Col(F_{\mathrm{col}}) \cap U_{\mathrm{col}} = \emptyset$, then $\sigma$ has at most $|U_{\mathrm{col}}| m_Q^{r_0 - 1 - e(F)}$ completions, so $N(F_{\mathrm{col}}) \le K^K n^{d - v(F)} |U_{\mathrm{col}}| m_Q^{r_0 - 1 - e(F)}$ and hence $q_2^{e(F)} |\Phi_{\mathrm{col}}| / N(F_{\mathrm{col}}) \ge \frac{n}{\omega}(\frac{\omega^8}{4 s \Delta K})^{e(F)} > \omega^4 |U_{\mathrm{col}}|$. If instead $\Col(F_{\mathrm{col}}) \cap U_{\mathrm{col}} \neq \emptyset$, then $\sigma$ has at most $m_Q^{r_0 - e(F)}$ completions, so $N(F_{\mathrm{col}}) \le K^K n^{d - v(F)} m_Q^{r_0 - e(F)}$, and using $\frac{n}{m_Q} \ge \frac{k}{2\Delta}$ yields $q_2^{e(F)} |\Phi_{\mathrm{col}}| / N(F_{\mathrm{col}}) \ge \frac{|U_{\mathrm{col}}|}{\omega}\frac{k}{2\Delta}\frac{\omega^8}{4 s \Delta K} > \omega^4 |U_{\mathrm{col}}|$.

Hence $\tau_{q_2}(\cL_{\mathrm{col}}) > \omega^4 |U_{\mathrm{col}}|$, and Lemmas~(lem:hybrid-dom) and~(lem:small-edge)(c) bound per-instance failure by $e^{-\omega^4 |U_{\mathrm{col}}|}$. Union-bounding over $u := |U_{\mathrm{col}}| \in [1, \lfloor \delta Q \rfloor]$, $j \in [s]$, $L$, $e_* \in E(L)$, $U_{\mathrm{col}}$, $S \sqcup Y$, and $S_{\mathrm{col}}$ bounds total failure by $< \frac{1}{2}\exp(-\frac{1}{3}\omega^4)$.

We now assemble the layered extensions of Lemma~(lem:layer-ext) across $s$ disjoint slices to prove Proposition~(prop:lemmaA).

**Proof (Proof of Proposition~(prop:lemmaA)).** 
We treat both modes together. In mode~\textup{(a)} (bin mode), take $\cE_{\mathrm{good}}^{\mathrm{bin}}$ to be the event of Lemma~(lem:layer-ext)(a), $X_{\mathrm{col}} := \emptyset$, and $|X_{\mathrm{vert}}| \le \delta n$. In mode~\textup{(b)} (exact-palette mode at fixed $Q$ with $\omega^2 < Q \le 2\Delta n / k$), take $\cE_{\mathrm{dual}}(Q)$ to be the intersection of the events of Lemma~(lem:layer-ext)(a) and~(b), $m := e(H) \in (\frac{2}{3} Q, Q]$, and $|X_{\mathrm{vert}}|, |X_{\mathrm{col}}| \le \delta m$.

Fix $H \in \cH_n^{(k)}(\Delta, \varepsilon', p_1)$ and canonical $D$-separated $t$-gadgets $W_1, \dots, W_L \subseteq V(H)$ of type $(J, 1, T_0, \dots, T_t)$ from Lemma~(lem:gadgets)(c), with $L = \lceil \delta n \rceil$ in~\textup{(a)}, and $L = \lceil 2\delta m \rceil$, $t_* \ge 1$, and a fixed edge $e_* \in E(J_1)$ in~\textup{(b)}. Write $J_i := J[T_i]$ and $\tau_a : V(J) \xrightarrow{\sim} W_a$ for the gadget isomorphisms.

*Single-gadget layered embedding.* Fix $j \in [s]$, $S, X_{\mathrm{vert}} \subseteq [n]$, and $S_{\mathrm{col}} \subseteq B_j$ with $|S| + |X_{\mathrm{vert}}| \le \frac{n}{4 s}$ and $|S_{\mathrm{col}}| \le \frac{1}{4} m_0$.

For a vertex-rooted target $U \subseteq [n]$ (nonempty, $|S|, |S_{\mathrm{col}}| \le \omega^2 |U|$), initialize $\cJ_0 := \{(\psi_x, \emptyset) : x \in U\}$ with $\psi_x(1) := x$. If $t_* = 0$, pick any $u_0 \in U$; if $1 \le t_* < t$ (so $T_t \setminus T_{t-1} = \emptyset$), apply Lemma~(lem:layer-ext)(a) directly to $(J_0, J)$.

If $t_* = t$, put $a_0 := |U|$ and $a_{i+1} := \min(\lfloor \omega a_i \rfloor, n)$ for $0 \le i \le t - 2$ (so $a_{t-1} = n$). By maximality and Lemma~(lem:layer-ext)(a), inductively build $\kappa$-rainbow families $\cJ_{i+1}$ of copies of $J_{i+1}$ in $G_1$ of size $a_{i+1}$ satisfying $\Delta^*(\cJ_{i+1}) \le \frac{K^2 a_{i+1}}{n} + 1$ and $\Delta_2^*(\cJ_{i+1}) \le 1$, then apply Lemma~(lem:layer-ext)(a) to $(J_{t-1}, J_t)$ avoiding $S \cup X_{\mathrm{vert}}$. This yields $\psi(J) \subseteq G_1$ that is $\kappa$-rainbow in $B_j \setminus S_{\mathrm{col}}$ with $\psi(1) \in U$, $\psi(V(J) \setminus \{1\}) \subseteq V_j \setminus S$, and $\psi(T_t \setminus T_{t-1}) \cap X_{\mathrm{vert}} = \emptyset$.

For a colour-rooted target in mode~\textup{(b)} ($U_{\mathrm{col}} \subseteq [Q]$ nonempty, $|U_{\mathrm{col}}| \le \delta Q$, $|S|, |S_{\mathrm{col}}| \le \omega^2 |U_{\mathrm{col}}|$, $U_{\mathrm{col}} \cap B_j^{(Q)} \subseteq S_{\mathrm{col}}$, $t_* \ge 1$), if $1 \le t_* < t$, apply Lemma~(lem:layer-ext)(b) directly to $(J, e_*, U_{\mathrm{col}})$. If $t_* = t$, build a maximal family $\cJ_1^{\mathrm{col}}$ of size $a_1 := \min(\lfloor \omega |U_{\mathrm{col}}| \rfloor, n)$ via Lemma~(lem:layer-ext)(b), extend across $i = 1, \dots, t - 2$ via Lemma~(lem:layer-ext)(a) to size $a_{t-1} = n$, and finish on $(J_{t-1}, J_t)$ avoiding $S \cup X_{\mathrm{vert}}$.

This produces a $\chi_Q$-rainbow copy $\psi(J) \subseteq G_1$ with $\psi(V(J)) \subseteq V_j \setminus S$, $\psi(T_t \setminus T_{t-1}) \cap X_{\mathrm{vert}} = \emptyset$, $\chi_Q(\psi(e_*)) \in U_{\mathrm{col}}$, and $\chi_Q(\psi(E(J) \setminus \{e_*\})) \subseteq B_j^{(Q)} \setminus (S_{\mathrm{col}} \cup U_{\mathrm{col}})$.

*Joint $s$-round covering and reverse-order extraction.* Initialize $R_0^{\mathrm{vert}} := X_{\mathrm{vert}}$, $R_0^{\mathrm{col}} := X_{\mathrm{col}}$, and $M_r := |R_r^{\mathrm{vert}}| + |R_r^{\mathrm{col}}|$ (note $M_0 \le L$).

For $r = 1, \dots, s$, let $\cF_r = \cF_r^{\mathrm{vert}} \sqcup \cF_r^{\mathrm{col}}$ be a maximal collection of pairwise vertex-disjoint and pairwise $\kappa$-disjoint $\kappa$-rainbow copies of $J$ in $G_1$ covering vertex roots in $R_{r-1}^{\mathrm{vert}}$ (with non-root vertices in $V_r \setminus R_{r-1}^{\mathrm{vert}}$, outer layer avoiding $X_{\mathrm{vert}}$, and colours in $B_r \setminus R_{r-1}^{\mathrm{col}}$) and colour roots in $R_{r-1}^{\mathrm{col}}$ (with all vertices in $V_r \setminus R_{r-1}^{\mathrm{vert}}$, outer layer avoiding $X_{\mathrm{vert}}$, and remaining colours in $B_r^{(Q)} \setminus R_{r-1}^{\mathrm{col}}$).

Set $R_r^{\mathrm{vert}} := R_{r-1}^{\mathrm{vert}} \setminus \{\psi(1) : \psi \in \cF_r^{\mathrm{vert}}\}$ and $R_r^{\mathrm{col}} := R_{r-1}^{\mathrm{col}} \setminus \{\chi_Q(\psi(e_*)) : \psi \in \cF_r^{\mathrm{col}}\}$. By the single-gadget embedding above and maximality, $|R_r^{\mathrm{vert}}| \le \omega^{-1} M_{r-1}$ and $|R_r^{\mathrm{col}}| \le \omega^{-1} M_{r-1}$, so $M_s \le (2\omega^{-1})^s M_0 \le 2^{s + 1}\Delta \omega^{-1} < 1$ by~(eq:nc1), forcing $R_s^{\mathrm{vert}} = R_s^{\mathrm{col}} = \emptyset$.

Simply taking the union of all $\cF_r$ can fail because later rounds $i > r$ only avoid the remaining uncovered roots $R_{i-1}^{\mathrm{vert}}$ and $R_{i-1}^{\mathrm{col}}$, and may therefore absorb an earlier round's already-covered root into $V_i$ or $B_i$; extracting backwards drops such redundant earlier gadgets while keeping $X_{\mathrm{vert}}$ and $X_{\mathrm{col}}$ fully covered. Specifically, for $r = s, \dots, 1$, set $U_{>r} := \bigcup_{i=r+1}^s \bigcup_{\psi' \in \cF_i'} \psi'(V(J))$, $C_{>r} := \bigcup_{i=r+1}^s \bigcup_{\psi' \in \cF_i'} \kappa(\psi'(E(J)))$, and keep
\[
  \cF_r' \;:=\; \bigl\{\psi \in \cF_r^{\mathrm{vert}} : \psi(1) \notin U_{>r}\bigr\} \;\sqcup\; \bigl\{\psi \in \cF_r^{\mathrm{col}} : \chi_Q(\psi(e_*)) \notin C_{>r}\bigr\}.
\]
The family $\cF' = \{\psi_1, \dots, \psi_\ell\}$ ($\ell \le M_0 \le L$) consists of pairwise vertex-disjoint and $\kappa$-disjoint $\kappa$-rainbow copies of $J$ in $G_1$ such that every vertex in $X_{\mathrm{vert}}$ lies in $\bigcup_{a=1}^\ell \psi_a(T_{t-1})$ (as $\psi'(T_t \setminus T_{t-1}) \cap X_{\mathrm{vert}} = \emptyset$) and every colour in $X_{\mathrm{col}}$ lies in $\bigcup_{a=1}^\ell \kappa(\psi_a(E(J)))$. Putting $W := W_1 \sqcup \dots \sqcup W_\ell$ and $\phi_0|_{W_a} := \psi_a \circ \tau_a^{-1}$ completes the proof, since $N_H[T_{t-1}] \subseteq T_t$ gives $T_{t-1} \subseteq (T_t)_\bullet$ and pairwise distance $d_H(W_a, W_b) \ge D \ge 2$ splits $E(H[W]) = \bigsqcup_a E(H[W_a])$ and $W_\bullet = \bigsqcup_a (W_a)_\bullet$.

## Deterministic Cover-Weight Lower Bounds

Given $\cR_1 = \bigl(E(G_1), (U_e)_{e \in E(G_1)}\bigr)$, put $E_0 := \binom{[n]}{k} \setminus E(G_1)$. For $H \in \cH_n^{(k)}(\Delta, \varepsilon', p_1)$, define the two single-valued residual rainbow hypergraphs:

  
- *Dense $Q$-independent mode* ($e(H) > \frac{n}{4k}$, integer $Q_0' \ge (1 + \omega^{-3/4}) e(H)$):
  \begin{align*}
    \cF_{H, Q_0'}^{\mathrm{rbw}}(\cR_1) \;:=\; \Bigl\{ & \{(\phi(e), \sigma(e)) : e \in E(H),\, \phi(e) \notin E(G_1)\} : \phi \in \Bij(V(H), [n]), \\
    & \phi(H) \cap G_1 \text{ is } \beta\text{-rainbow in } [M_{\mathrm{bin}}], \\
    & \sigma \in \Inj\bigl(\{e \in E(H) : \phi(e) \notin E(G_1)\}, [Q_0']\bigr) \Bigr\}.
  \end{align*}
  
- *Exact-palette dual mode* ($m := e(H) > \omega^2$, integer $Q \in [m, \frac{3}{2} m)$):
  \begin{align*}
    \cF_{H, Q}^{\mathrm{ex}}(\cR_1) \;:=\; \Bigl\{ & \{(\phi(e), \sigma(e)) : e \in E(H),\, \phi(e) \notin E(G_1)\} : \phi \in \Bij(V(H), [n]), \\
    & \chi_Q \text{ injective on } \phi(E(H)) \cap E(G_1), \\
    & \sigma \in \Inj\bigl(\{e \in E(H) : \phi(e) \notin E(G_1)\},\, [Q] \setminus \chi_Q(\phi(E(H)) \cap E(G_1))\bigr) \Bigr\}.
  \end{align*}

In Proposition~(prop:lemmaB) below, exact-palette mode yields $\tau_{q_{\mathrm{col}}} \ge \frac{2}{k}\delta m$ rather than $\frac{2}{k}\delta n$ because $H$ only has $m$ edges to furnish $\lceil 2\delta m \rceil$ active gadgets absorbing $X_{\mathrm{col}}$; this still beats the union bound in Section~(sec:proof-rainbow) because the number of $m$-edge hypergraphs scales as $n^{k m}$.

**Proposition (Unified dense and exact-palette rainbow cover bound).** 
Let $k \ge 3$, $\Delta \ge 1$, $\varepsilon' \in (0, 1/20]$, $n \ge n_0(k, \Delta, \varepsilon', D)$, $p_1 \in (0, 1)$, $q := \omega^{-6} p_1$, and $H \in \cH_n^{(k)}(\Delta, \varepsilon', p_1)$, and assume $G_1$ satisfies $\cE_{\deg}$ from Lemma~(lem:chernoff).

  
- *(Dense $Q$-independent mode)* If $e(H) > \frac{n}{4k}$, $Q_0' \ge (1 + \omega^{-3/4}) e(H)$ is an integer, $q_{\mathrm{col}} := q / Q_0'$, $(G_1, \beta)$ is bin-rainbow $\delta n$-good for $H$, and $\emptyset \notin \cF := \cF_{H, Q_0'}^{\mathrm{rbw}}(\cR_1)$, then $\cF \neq \emptyset$ and $\tau_{q_{\mathrm{col}}}(\cF) \ge \frac{2}{k}\delta n$.
  
- *(Exact-palette dual mode)* If $m := e(H) > \omega^2$, $Q \in [m, \frac{3}{2} m)$ is an integer, $q_{\mathrm{col}} := q / Q$, $(G_1, \chi_Q)$ is dual vertex+colour $\delta m$-good for $H$, and $\emptyset \notin \cF := \cF_{H, Q}^{\mathrm{ex}}(\cR_1)$, then $\cF \neq \emptyset$ and $\tau_{q_{\mathrm{col}}}(\cF) \ge \frac{2}{k}\delta m$.

**Proof.** 
Set $(Q_{\mathrm{tot}}, W_{\mathrm{cov}}) := (Q_0', \frac{2}{k}\delta n)$ in~\textup{(a)} and $(Q, \frac{2}{k}\delta m)$ in~\textup{(b)}. Suppose for contradiction that $\cC$ covers $\cF$ with $w_{q_{\mathrm{col}}}(\cC) < W_{\mathrm{cov}}$ (which also rules out $\cF = \emptyset$). Prune $\cC$ to $\cC^* := \{C \in \cC : C \text{ single-valued on } E_0,\, \text{injective on } [Q_{\mathrm{tot}}],\, 1 \le |C| \le e(H)\}$. For each $C \in \cC^*$, write $C_{\mathrm{gr}} := \{f \in E_0 : (f, c) \in C \text{ for some } c\}$, $\Col(C) := \{c \in [Q_{\mathrm{tot}}] : (f, c) \in C \text{ for some } f\}$, and $\chi_C : E(C_{\mathrm{gr}}) \xrightarrow{\sim} \Col(C)$. Put $\cC_v := \{C \in \cC^* : v \in V(C_{\mathrm{gr}})\}$, $\cC_c := \{C \in \cC^* : c \in \Col(C)\}$, and
\[
  X_{\mathrm{vert}} \;:=\; \bigl\{v \in [n] : w_{q_{\mathrm{col}}/2}(\cC_v) \ge 1\bigr\}.
\]
Using $t 2^{-t} \le \frac{1}{2}$ for all $t \ge 1$, we have $|X_{\mathrm{vert}}| \le \frac{k}{2} w_{q_{\mathrm{col}}}(\cC^*) < \frac{k}{2} W_{\mathrm{cov}}$, which is $< \delta n$ in~\textup{(a)} and $< \delta m$ in~\textup{(b)}.

In~\textup{(a)}, choose a $(K, D)$-suitable $W \subseteq V(H)$ ($|W| < K\delta n$) and $\phi_0 : W \hookrightarrow [n]$ with $\phi_0(H[W]) \subseteq G_1$ $\beta$-rainbow in $[M_{\mathrm{bin}}]$ and $X_{\mathrm{vert}} \subseteq \phi_0(W_\bullet)$. Since $Q_0' - e(H) \ge 2$ by~(eq:nc3), put $T_{\mathrm{col}} := \frac{W_{\mathrm{cov}}}{Q_0' - e(H)} < 1$ and $X_{\mathrm{col}}^{(2)} := \{c \in [Q_0'] : w_{q_{\mathrm{col}}/2}(\cC_c) \ge T_{\mathrm{col}}\}$, which has size $< \frac{1}{2}(Q_0' - e(H))$, and set $P' := [Q_0'] \setminus X_{\mathrm{col}}^{(2)}$.

In~\textup{(b)}, set $X_{\mathrm{col}} := \{c \in [Q] : w_{q_{\mathrm{col}}/2}(\cC_c) \ge 1\}$, which satisfies $|X_{\mathrm{col}}| \le \frac{1}{2} w_{q_{\mathrm{col}}}(\cC^*) < \delta m$. Choose a $(K, D)$-suitable $W \subseteq V(H)$ ($|W| < 2 K\delta m < \Delta K\delta n$) and $\phi_0 : W \hookrightarrow [n]$ with $\phi_0(H[W]) \subseteq G_1$ $\chi_Q$-rainbow, $X_{\mathrm{vert}} \subseteq \phi_0(W_\bullet)$, and $X_{\mathrm{col}} \subseteq C_1 := \chi_Q(\phi_0(E(H[W])))$ (note $|C_1| \le \Delta |W| < \frac{1}{4} m \le \frac{1}{4} Q$), and set $P' := [Q] \setminus C_1$.

In both modes, let $U := V(H) \setminus W$, $V := [n] \setminus \phi_0(W)$ ($n' := |U| = |V| \ge n/2$), $E_{\mathrm{rem}} := E(H) \setminus E(H[W])$ ($e_{\mathrm{rem}} := |E_{\mathrm{rem}}| \ge 4$), and $Q' := |P'| \ge \max(e_{\mathrm{rem}}, 4)$ with $Q' > \frac{1}{2} Q_{\mathrm{tot}}$. Because $d_H(W_a, W_b) \ge D \ge 2$ implies $W_\bullet = \bigsqcup_a (W_a)_\bullet$ and $\partial W = \bigsqcup_a \partial W_a$, we have $(V \cup \phi_0(\partial W)) \cap X_{\mathrm{vert}} = \emptyset$, and $w_{q_{\mathrm{col}}/2}(\cC_c) < 1$ for every $c \in P'$.

Sample $(\tilde{\phi}, \sigma) \sim \Unif\bigl(\Inj(U, V) \times \Inj(E_{\mathrm{rem}}, P')\bigr)$, write $\phi := \phi_0 \sqcup \tilde{\phi}$, and index two bad-event families by $I := \cT_{\mathrm{cov}} \sqcup \cT_{E_1}$.

First, $\cT_{\mathrm{cov}}$ consists of all triples $\tau = (B, C, \psi)$ where $B \subseteq H$ is isolate-free with $E(B) \subseteq E_{\mathrm{rem}}$, $C \in \cC^*$ satisfies $E(C_{\mathrm{gr}}[\phi_0(W)]) = \emptyset$, $V(C_{\mathrm{gr}}) \subseteq V \cup \phi_0(\partial W)$, and $\Col(C) \subseteq P'$, and $\psi : V(B) \xrightarrow{\sim} V(C_{\mathrm{gr}})$ is an isomorphism matching $\phi_0$ on $V(B) \cap W$ and mapping $V(B) \setminus W$ into $V$; here $U_{1, \tau} := V(B) \setminus W$ ($\nu_\tau := |U_{1, \tau}| \ge 1$), $g_{1, \tau} := \psi|_{U_{1, \tau}}$, $U_{2, \tau} := E(B)$ ($t_\tau := |E(B)| = |C|$), and $g_{2, \tau} := \chi_C \circ \psi|_{E(B)}$.

Second, $\cT_{E_1}$ consists of all pairs $(e, g)$ where $e \in E_{\mathrm{rem}}$ ($e_U := e \cap U$, $d_e := |e_U| \in [1, k]$) and $g : e_U \hookrightarrow V$ satisfies $\phi_0(e \cap W) \sqcup g(e_U) \in E(G_1)$; here $U_{1, (e, g)} := e_U$, $g_{1, (e, g)} := g$, and $U_{2, (e, g)} := \emptyset$.

Any $(\tilde{\phi}, \sigma)$ avoiding all $A_i$ ($i \in I$) satisfies $\phi(E_{\mathrm{rem}}) \subseteq E_0$, placing $\{(\phi(e), \sigma(e)) : e \in E_{\mathrm{rem}}\} \in \cF$ uncovered by $\cC^*$, a contradiction. Set $x_i := 2^{|U_{1, i}| + |U_{2, i}|}\PP(A_i)$.

Using the elementary falling-factorial bounds $(m')_\nu \ge (m'/e)^\nu$ (for $0 \le \nu \le m'$) and $2^t / (Q')_t \le 1$ (for $Q' \ge 4$ and $0 \le t \le Q'$, or $Q' \ge 2$ and $0 \le t \le Q' - 1$), together with $n' \ge n/2$, $Q' > \frac{1}{2} Q_{\mathrm{tot}}$, $4 e < 11$, and $n > 23$, we obtain $x_i < (11/n)^{|U_{1, i}|} < \frac{1}{2}$ for all $i \in I$ and $x_\tau < (11/n)^{\nu_\tau}(11/Q_{\mathrm{tot}})^{t_\tau}$ for all $\tau \in \cT_{\mathrm{cov}}$.

Since $1 - x \ge 4^{-x}$ on $[0, 1/2]$, Lemma~(lem:prod-lll)(b) yields a contradiction once the four neighbourhood weight sums
\begin{align*}
  \Sigma_U(z) &\;:=\; \sum_{i \in I : z \in U_{1, i}} x_i, &
  \Sigma_V(w) &\;:=\; \sum_{i \in I : w \in g_{1, i}(U_{1, i})} x_i, \\
  \Sigma_E(e) &\;:=\; \sum_{i \in I : e \in U_{2, i}} x_i, &
  \Sigma_P(c) &\;:=\; \sum_{i \in I : c \in g_{2, i}(U_{2, i})} x_i
\end{align*}
(for $z \in U$, $w \in V$, $e \in E_{\mathrm{rem}}$, and $c \in P'$) are all strictly below $\frac{1}{4}$.

*Cover events $\cT_{\mathrm{cov*}$.} Fix $\tau = (B, C, \psi) \in \cT_{\mathrm{cov}}$ and write $\nu := \nu_\tau$ and $t := t_\tau$. Let $u := u_W(B) = u_{\phi_0(W)}(C)$ be the number of $2$-section components disjoint from $W$ (resp.\ $\phi_0(W)$). Growing each component $D$ ($e(D) = t_0$) of $C_{\mathrm{gr}}$ from a pinned root along bridging edges gives at most $(\Delta(k - 1)!)^{t_0}$ injective homomorphisms $D \hookrightarrow H$, so $\#\{(B, \psi) : (B, C, \psi) \in \cT_{\mathrm{cov}}\} \le n^u (\Delta(k - 1)!)^t$ (and $n^{u - 1}(\Delta(k - 1)!)^t$ when $\psi(z) = w$ is pinned in an unrooted component).

Factoring over $2$-section components $B_i$ of $B$ with $p_1 = \omega^6 q$: if $V(B_i) \cap W = \emptyset$, then $n^{\tv(B_i)} q^{e(B_i)} \ge \omega^{2 e(B_i)} n$; if $B_i$ meets one $W_j$, suitability gives $n^{\tv(B_i)} q^{e(B_i)} \ge \omega^{e(B_i)}$; if $B_i$ meets $s_i \ge 2$ parts $W_{j_a}$, edge-disjoint distance shells give $e(B_i) \ge s_i \lfloor D/2 \rfloor \ge K s_i / \varepsilon'$, so $\omega^{e(B_i)} \ge n^{K s_i}$ and again $n^{\tv(B_i)} q^{e(B_i)} \ge \omega^{e(B_i)}$. Multiplying across components yields $n^\nu q^t \ge \omega^t n^u$, whence
\begin{equation}
  x_\tau \;<\; \frac{11^{\nu + t}}{n^\nu Q_{\mathrm{tot}}^t} \;\le\; 11^{(k + 1) t}\,\frac{q_{\mathrm{col}}^t}{\omega^t n^u}.
\end{equation}
Set $\rho_1 := \frac{2\Delta(k - 1)! 11^{k + 1}}{\omega} < 0.01$ and $\rho_2 := 4 k\Delta \rho_1 < 0.01$ by~(eq:nc1). For $w \in V$ and $c \in P'$, cancelling $n^u$ in~(eq:xtau-bound) gives $\Sigma_V^{\mathrm{cov}}(w) \le \rho_1 w_{q_{\mathrm{col}}/2}(\cC_w) < 0.01$ and $\Sigma_P^{\mathrm{cov}}(c) \le \rho_1 w_{q_{\mathrm{col}}/2}(\cC_c) < 0.01$.

For $z \in U$, let $B_1$ be the $2$-section component of $B$ containing $z$. Components with $V(B_1) \cap W = \emptyset$ contribute $< \frac{1}{n}\sum_{w \in V} \rho_1 w_{q_{\mathrm{col}}/2}(\cC_w) < \rho_1 < 0.01$, while components with $V(B_1) \cap W \neq \emptyset$ ($s_1 := e(B_1) \ge 1$) meet $\partial W$ (since $E(B[W]) = \emptyset$), pinning $w_0(B_1) := \phi_0(\min(V(B_1) \cap \partial W)) \notin X_{\mathrm{vert}}$; DFS in the line graph $L(H)$ bounds choices of $B_1$ by $(4 k\Delta)^{s_1}$, contributing $< \frac{\rho_2}{1 - \rho_2} < 0.01$. Thus $\Sigma_U^{\mathrm{cov}}(z) < 0.02$, and picking any $z_0 \in e \cap U$ gives $\Sigma_E^{\mathrm{cov}}(e) \le \Sigma_U^{\mathrm{cov}}(z_0) < 0.02$.

*$E(G_1)$-avoidance events $\cT_{E_1*$.} Here $\Sigma_E^{E_1} = \Sigma_P^{E_1} = 0$. By $\cE_{\deg}$, $d!\,\deg_{G_1}(S_0) \le k!\,\omega^{-10} n^d$ for all $1 \le d \le k$. Thus $\Sigma_U^{E_1}(z) \le \Delta k! 11^k \omega^{-10} < 0.001$ for every $z \in U$. For $w \in V$, edges with $d_e = 1$ meet $W$ and contribute $< \frac{11\Delta^2 K}{\omega} < 0.001$ by~(eq:nc1), while events $(e, g)$ with $d_e \ge 2$---each indexed by the unique pair $(e, u_0)$ with $u_0 \in e \cap U$ and $g(u_0) = w$---contribute at most $\Delta(k - 1)! 11^k \omega^{-10} < 0.001$, giving $\Sigma_V^{E_1}(w) < 0.002$.

In total, $\max(\Sigma_U, \Sigma_V, \Sigma_E, \Sigma_P) < 0.022 < \frac{1}{4}$, contradicting Lemma~(lem:prod-lll)(b).

When the active vertex set of $H$ leaves a constant fraction of the host uncovered, we can delete heavy host vertices directly without Round-1 pre-embedding. The next bound drives both the sparse/half-active regimes of Theorem~(thm:rainbow) and the induced-host pattern universality of Theorem~(thm:transversal)(b).

**Proposition (Un-pre-embedded optimal-palette cover bound on host subsets).** 
Let $k \ge 3$, $\Delta \ge 1$, $\alpha, \eta \in (0, 1]$, $\omega \ge \max\bigl(\frac{2}{\alpha\eta},\, \frac{400\Delta(k - 1)! 11^{k + 1}}{\alpha^k}\bigr)$, $\delta := \omega^{-1}$, and $\alpha n \ge 23$. Let $U_{\mathrm{host}} \subseteq [n]$ have $|U_{\mathrm{host}}| \ge \alpha n$, put $E_0 := \binom{U_{\mathrm{host}}}{k}$, and let $H$ be a $k$-graph with $\Delta(H) \le \Delta$, $e(H) \ge 1$, and isolate-free vertex set $U := U(H)$ of size $|U| \le (1 - \eta)|U_{\mathrm{host}}|$.

  
- *(Arbitrary colour-pattern $\pi$)* If $n^{v(F)} q_{\mathrm{col}}^{e(F)} \ge \omega^{e(F)} n$ for every nonempty $F \subseteq H$ ($q_{\mathrm{col}} > 0$), then for every integer $Q \ge 1$ and every map $\pi : E(H) \to [Q]$, the family
  \[
    \cF_{H, \pi}(U_{\mathrm{host}}) \;:=\; \bigl\{\{(\phi(e), \pi(e)) : e \in E(H)\} : \phi \in \Inj(U, U_{\mathrm{host}})\bigr\} \;\subseteq\; 2^{E_0 \times [Q]} \setminus \{\emptyset\}
  \]
  satisfies $\tau_{q_{\mathrm{col}}}\bigl(\cF_{H, \pi}(U_{\mathrm{host}})\bigr) \ge \frac{2}{k}\delta n$.
  
- *(Rainbow with small surplus)* If $n^{v(F)} q^{e(F)} \ge \omega^{3 e(F)} n$ for every nonempty $F \subseteq H$ ($q > 0$), $Q_0' \ge \max\bigl(e(H) + 1,\, (1 + \frac{1}{2}\omega^{-2}) e(H)\bigr)$ is an integer, and $q_{\mathrm{col}} := q / Q_0'$, then
  \[
    \cF_{H, Q_0'}^{\mathrm{rbw}}(U_{\mathrm{host}}) \;:=\; \bigl\{\{(\phi(e), \sigma(e)) : e \in E(H)\} : \phi \in \Inj(U, U_{\mathrm{host}}),\, \sigma \in \Inj(E(H), [Q_0'])\bigr\}
  \]
  satisfies $\tau_{q_{\mathrm{col}}}\bigl(\cF_{H, Q_0'}^{\mathrm{rbw}}(U_{\mathrm{host}})\bigr) \ge \frac{2}{k}\delta n$.

**Proof.** 
Suppose a pruned single-valued family $\cC^* \subseteq 2^{E_0 \times [Q_0']} \setminus \{\emptyset\}$ (setting $Q_0' := Q$ in~\textup{(a)}) covers the target family with $w_{q_{\mathrm{col}}}(\cC^*) < W_{\mathrm{cov}} := \frac{2}{k}\delta n$. Then $X_{\mathrm{vert}} := \{v \in U_{\mathrm{host}} : w_{q_{\mathrm{col}}/2}(\cC_v) \ge 1\}$ has size $|X_{\mathrm{vert}}| \le \frac{k}{2} w_{q_{\mathrm{col}}}(\cC^*) < \delta n \le \frac{\eta}{2}|U_{\mathrm{host}}|$, so $V := U_{\mathrm{host}} \setminus X_{\mathrm{vert}}$ satisfies $n' := |V| > |U|$ and $n' \ge \frac{\alpha}{2} n$.

Write $u(C)$ (resp.\ $u(B)$) for the number of $2$-section connected components of $C_{\mathrm{gr}}$ (resp.\ $B$). Pinning an edge $f_0$ of a $2$-section component $D$ ($e(D) = t_0$) of $C_{\mathrm{gr}}$ to $e_0 \in E(H)$ allows at most $k!(\Delta(k - 1)!)^{t_0 - 1} = \frac{k}{\Delta}(\Delta(k - 1)!)^{t_0}$ injective homomorphisms $D \hookrightarrow H$. Summing over $e_0 \in E(H)$ yields at most $\frac{k e(H)}{\Delta} n^{u(C) - 1}(\Delta(k - 1)!)^{|C|}$ edge-rooted pairs $(B, \psi)$ for $C$.

For~\textup{(a)}, sample $\phi \sim \Unif(\Inj(U, V))$ and apply Lemma~(lem:prod-lll) (with $U_2 = V_2 = \emptyset$) to triples $\tau = (B, C, \psi)$ satisfying $\chi_C \circ \psi = \pi|_{E(B)}$ and $V(C_{\mathrm{gr}}) \subseteq V$. Setting $x_\tau := 2^{v(B)} / (n')_{v(B)} < (\frac{11}{\alpha n})^{v(B)} < \frac{1}{2}$, the hypothesis gives $x_\tau < (\frac{11^k}{\alpha^k})^{e(B)} \frac{q_{\mathrm{col}}^{e(B)}}{\omega^{e(B)} n^{u(B)}}$. Hence $\Sigma_V(w), \Sigma_U(z) < \frac{2\Delta(k - 1)! 11^k}{\alpha^k \omega} < 0.01 < \frac{1}{4}$, contradicting Lemma~(lem:prod-lll)(b).

For~\textup{(b)}, put $T_{\mathrm{col}} := \frac{W_{\mathrm{cov}}}{\max(2, Q_0' - e(H))} \le \frac{4\omega n}{k e(H)}$ and $P' := [Q_0'] \setminus \{c : w_{q_{\mathrm{col}}/2}(\cC_c) \ge T_{\mathrm{col}}\}$. Since $\sum_c w_{q_{\mathrm{col}}/2}(\cC_c) < \frac{1}{2} W_{\mathrm{cov}}$, the excluded colour set has size strictly below $\frac{1}{2}\max(2, Q_0' - e(H))$, so $Q' := |P'| \ge e(H) + 1 \ge 2$ and $Q' > \frac{1}{2} Q_0'$.

Sample $(\phi, \sigma) \sim \Unif\bigl(\Inj(U, V) \times \Inj(E(H), P')\bigr)$ and set $x_\tau := 2^{v(B) + e(B)}\PP(A_\tau)$. Then $x_\tau < \bigl(\frac{11}{\alpha n}\bigr)^{v(B)} < \frac{1}{2}$ and
\[
  x_\tau \;<\; \left(\frac{11^{k + 1}}{\alpha^k}\right)^{e(B)} \frac{q_{\mathrm{col}}^{e(B)}}{\omega^{3 e(B)} n^{u(B)}}.
\]
Putting $\rho_1^{(2)} := \frac{2\Delta(k - 1)! 11^{k + 1}}{\alpha^k \omega^3} < 0.01$, we obtain $\Sigma_V(w), \Sigma_U(z), \Sigma_E(e) < \rho_1^{(2)} < 0.01$, while the edge-rooted count on the $c$-coloured edge of $C_{\mathrm{gr}}$ yields $\Sigma_P(c) \le \frac{k e(H)}{\Delta n}\rho_1^{(2)} T_{\mathrm{col}} \le \frac{4\omega\rho_1^{(2)}}{\Delta} < 0.01$. All four sums lie below $\frac{1}{4}$, contradicting Lemma~(lem:prod-lll)(b).

## Proof of Exact-Palette Rainbow Universality

**Proof (Proof of Theorem~(thm:rainbow)).** 
Fix $k \ge 3$, $\Delta \ge 1$, $\lambda > 0$, and $\varepsilon > 0$. Set $\varepsilon_0 := \min\bigl(\varepsilon, \frac{1}{2\lambda}, \frac{1}{2}\bigr) > 0$, $\varepsilon' := \frac{\varepsilon_0}{10} \in (0, \frac{1}{20}]$, and $\delta_0 := \frac{\varepsilon'}{2} = \frac{1}{20}\min\bigl(\varepsilon, \frac{1}{2\lambda}, \frac{1}{2}\bigr) > 0$. If $0 < \lambda < \frac{1}{k - 1}$, then every $H \in \cU_n^{(k)}(\Delta, \lambda)$ has $e(H) = 0$ (since any single $k$-edge has $1$-density $\frac{1}{k - 1}$), so every bijection $[n] \to [n]$ satisfies~\textup{(a)}--\textup{(c)} vacuously with probability $1$.

Assume now that $\lambda \ge \frac{1}{k - 1}$. Put $p_*(n) := n^{-1/\lambda + \varepsilon_0} \in (0, n^{-1/(2\lambda)}] \subset (0, 1)$ and $p_1(n) := \frac{1}{2} p_*(n) \in (0, \frac{1}{2})$. Couple $G \supseteq G_* \sim G^{(k)}(n, p_*(n))$ independently of $\mathbf{U} \sim \Unif([0, 1])^{\binom{[n]}{k}}$, and split $E(G_*) = E(G_1) \sqcup E(G_2)$ using independent fair coins. Then $G_1 \sim G^{(k)}(n, p_1(n))$ independently of $\mathbf{U}$, and conditioned on $\cR_1 := \bigl(E(G_1), (U_e)_{e \in E(G_1)}\bigr)$, on $E_0 := \binom{[n]}{k} \setminus E(G_1)$ we have $G_2 \sim V_{p_2(n)}(E_0)$ with $p_2(n) := \frac{p_1(n)}{1 - p_1(n)} \in (p_1(n), 1)$, independently of fresh labels $(U_e)_{e \in E_0} \sim \Unif([0, 1])^{E_0}$.

With $K, D, n_0(k, \Delta, \varepsilon', D)$ from Section~(subsec:preembed-setup) and $C_0 = 4{,}500$ from Theorem~(thm:cover), set
\begin{equation}
  n_1 := \bigl\lceil 2^{1 / \varepsilon'} \bigr\rceil, \qquad n_{\mathrm{thm}} := \left\lceil \left(\frac{2 C_0 (k + 2)}{e^2 (\varepsilon')^2}\right)^{1 / \varepsilon'} \right\rceil, \qquad n_{\mathrm{ub}} := \left\lceil \left(\frac{9 k (\Delta + 1)}{4\varepsilon' e}\right)^{1 / (2\varepsilon')} \right\rceil,
\end{equation}
and take $n \ge n_*(k, \Delta, \lambda, \varepsilon) := \max\bigl(k,\, n_0(k, \Delta, \varepsilon', D),\, n_1,\, n_{\mathrm{thm}},\, n_{\mathrm{ub}}\bigr)$, with $\omega := n^{\varepsilon'} \ge \Omega_0$. Note that $n^{4\delta_0} = \omega^2$, $n^{-\delta_0} = \omega^{-1/2}$, and $n^{8\delta_0} = \omega^4$. Since $n^{-1/\lambda + 9\varepsilon'} \le p_1(n) \le \frac{1}{2}\omega^{-10}$, we have $\cU_n^{(k)}(\Delta, \lambda) \subseteq \cH_n^{(k)}(\Delta, \varepsilon', p_1(n))$. In every application of Theorem~(thm:cover) below, $N_{\mathrm{cc}} < n^{k + 2}$ and $e r_0 < \Delta n < n^2$, so~(eq:nthm) gives
\[
  C_0(\ln N_{\mathrm{cc}})\ln(e r_0) \;<\; 2 C_0(k + 2)(\ln n)^2 \;\le\; \frac{1}{4}\omega^5, \qquad (\Delta + 1)\ln n \;\le\; \frac{2}{9 k}\omega^4.
\]

*Branch~1 (Un-pre-embedded sparse and half-active regimes).* We work directly on $(G_*, \mathbf{U})$ via Proposition~(prop:unpre) at $U_{\mathrm{host}} = [n]$, $\alpha = 1$, and $\eta = \frac{1}{2}$, extending any embedding of $U(H)$ to isolated vertices arbitrarily.

For $1 \le m := e(H) \le \omega^2$ and any bijection $\sigma_0 : E(H) \xrightarrow{\sim} [m]$, Proposition~(prop:unpre)(a) with $q_{\mathrm{col}} := n^{-1/\lambda + \varepsilon'}$, Lemma~(lem:slot-sep)(c) ($\gamma = 0$, $Q_0' = Q_{\min} = m$, $\alpha_{\mathrm{slot}} = \frac{1}{m} \ge \omega^{-2}$, $p_{\mathrm{col}}' = \frac{p_*(n)}{m^2} \ge \omega^5 q_{\mathrm{col}}$), Lemma~(lem:hybrid-dom), and Theorem~(thm:cover) yield a spanning copy realizing $\chi_m \circ \phi_{H, \sigma_0} = \sigma_0$ with pairwise label separation $> \frac{1}{m}$ outside failure probability at most $\exp(-\frac{4}{3 k} n \omega^4)$.

For $1 \le |U(H)| \le \frac{n}{2}$ ($1 \le m \le \frac{\Delta n}{2 k}$), $1 \le Q \le \omega^4 = n^{8\delta_0}$, and any arbitrary map $\pi : E(H) \to [Q]$, Proposition~(prop:unpre)(a) ($q_{\mathrm{col}} := n^{-1/\lambda + \varepsilon'}$), Lemma~(lem:hybrid-dom), and Theorem~(thm:cover) applied directly to $(G_*, \chi_Q)$ ($p_{\mathrm{col}} = \frac{p_*(n)}{Q} \ge \omega^5 q_{\mathrm{col}}$) yield failure at most $\exp(-\frac{4}{3 k} n \omega^4)$.

Union-bounding both families over fewer than $e^{(\Delta + 1) n\ln n}$ total instances gives combined failure at most $\exp\bigl((\Delta + 1) n\ln n - \frac{4}{3 k} n \omega^4\bigr) \le \exp\bigl(-\frac{2}{3 k} n \omega^4\bigr)$. When $\Delta = 1$, every $H$ with $e(H) = m$ is a matching $M_m \sqcup \overline{K}_{n - k m}$ whose automorphism group acts transitively on all $m!$ edge orderings, so permuting the $\chi_m$-rainbow copy from~\textup{(a)} realizes every bijection $\sigma_0 : E(H) \xrightarrow{\sim} [m]$ on the same event.

For $\omega^2 < e(H) \le \frac{n}{4 k}$, set $Q_0' := \lceil (1 + \frac{1}{2}\omega^{-2}) e(H) \rceil$ and $Q_{\min} := \lceil (1 + \omega^{-2}) e(H) \rceil = Q_{\min}(H; n, \delta_0)$ (so $\alpha_{\mathrm{slot}} > \frac{1}{4}\omega^{-2}$). Proposition~(prop:unpre)(b) ($q := n^{-1/\lambda + 3\varepsilon'}$, $q_{\mathrm{col}} := q / Q_0'$), Lemma~(lem:slot-sep) ($\gamma = 0$, $p_{\mathrm{col}}' > \frac{1}{4}\omega^5 q_{\mathrm{col}}$), Lemma~(lem:hybrid-dom), Theorem~(thm:cover), and a union bound over fewer than $e^{\Delta n\ln n}$ hypergraphs $H$ yield $\phi_H(H) \subseteq G_*$ with label separation $> 1/Q_{\min}(H; n, \delta_0)$ outside probability at most $\exp\bigl(-\frac{1}{9 k} n \omega^4\bigr)$.

*Branch~2 (Two-round dense $Q$-independent and exact-palette regimes).* Define the Round-1 event
\[
  \cE_{\mathrm{R1}} \;:=\; \cE_{\mathrm{good}}^{\mathrm{bin}} \;\cap\; \cE_{\deg} \;\cap\; \bigcap_{Q \in (\omega^2,\, \frac{2\Delta n}{k}]} \cE_{\mathrm{dual}}(Q).
\]
By Proposition~(prop:lemmaA) and Lemma~(lem:chernoff) (using~(eq:nc2) for $k\ln n \le \frac{1}{12}\omega^{10}$), we have $\PP(\cE_{\mathrm{R1}}^c) \le \bigl(\frac{2\Delta n}{k} + \frac{1}{2}\bigr)e^{-\frac{1}{3}\omega^4} + e^{-\frac{1}{12}\omega^{10}}$. Fix any $\cR_1 \in \cE_{\mathrm{R1}}$.

For the dense $Q$-independent copy ($e(H) > \frac{n}{4 k}$), put $Q_0'(H) := \lceil (1 + \omega^{-3/4}) e(H) \rceil$ and $Q_{\min}(H) := \lceil (1 + \omega^{-1/2}) e(H) \rceil > Q_{\mathrm{base}}$. If $\emptyset \in \cF_{H, Q_0'(H)}^{\mathrm{rbw}}(\cR_1)$, then $G_1$ already contains a $\beta$-rainbow spanning copy $\phi_H(H) \subseteq G_1$ with pairwise label separation exceeding $1/Q_{\mathrm{base}} > 1/Q_{\min}(H)$.

Otherwise, Proposition~(prop:lemmaB)(a) ($\tau_{q_{\mathrm{col}}} \ge \frac{2}{k}\delta n$), Lemma~(lem:slot-sep) ($\gamma = \omega^{-3/4}$, $\alpha_{\mathrm{slot}} > \frac{1}{3}\omega^{-1/2}$, $p_{\mathrm{col}}' > \frac{1}{3}\omega^{11/2} q_{\mathrm{col}}$; cross-pairs between Round-1 edges in $(0, \omega^{-3/4}]$ and Round-2 edges in $(\omega^{-3/4} + 1/Q_{\min}(H), 1)$ automatically have separation exceeding $1/Q_{\min}(H)$), Lemma~(lem:hybrid-dom), Theorem~(thm:cover), and a union bound over $< e^{\Delta n\ln n}$ hypergraphs $H$ bound conditional failure by $\exp\bigl(-\frac{2}{9 k} n \omega^{9/2}\bigr)$.

For the exact-palette copy ($m := e(H) > \omega^2$ and integer $Q \in [m, Q_{\min}(H; n, \delta_0)) \subseteq (\omega^2, 2\Delta n / k]$), assume $\emptyset \notin \cF_{H, Q}^{\mathrm{ex}}(\cR_1)$. Then Proposition~(prop:lemmaB)(b) ($\tau_{q_{\mathrm{col}}} \ge \frac{2}{k}\delta m$), Lemma~(lem:hybrid-dom) on $(G_2, \chi_Q|_{E_0})$, and Theorem~(thm:cover) ($p_{\mathrm{col}} = p_2(n)/Q > \omega^6 q_{\mathrm{col}}$) bound per-$(H, Q)$ conditional failure by $\exp\bigl(-\frac{4}{3 k}\omega^5 m\bigr)$.

Union-bounding over all $m > \omega^2$, all $Q \in [m, Q_{\min}(H; n, \delta_0))$ (at most $m$ integers), and at most $\binom{\binom{n}{k}}{m} < n^{k m}$ hypergraphs $H$ with $e(H) = m$ gives conditional failure at most
\[
  \sum_{m > \omega^2} m \exp\!\left(k m\ln n - \frac{4}{3 k}\omega^5 m\right) \;<\; 2\exp\!\left(-\frac{1}{k}\omega^7\right).
\]

Summing all failure probabilities yields
\begin{align*}
  \PP(\text{fail}) &\;\le\; \Bigl(\frac{2\Delta n}{k} + \frac{1}{2}\Bigr)e^{-\frac{1}{3}\omega^4} + e^{-\frac{1}{12}\omega^{10}} + e^{-\frac{2}{3 k} n \omega^4} \\
  &\qquad + e^{-\frac{1}{9 k} n \omega^4} + e^{-\frac{2}{9 k} n \omega^{9/2}} + 2 e^{-\frac{1}{k}\omega^7} \;<\; \exp\!\Bigl(-\frac{1}{5} n^{8\delta_0}\Bigr).
\end{align*}
Together, Branches~1 and~2 establish parts~\textup{(a)}--\textup{(c)} simultaneously on the complementary event.

*Sharp $\eta$-clause.* Finally, set $\varepsilon_1 := \min(\varepsilon, 1/\lambda)$, fix $\eta \in (0, \varepsilon_1)$, put $\eta_0 := \min(\eta, 1)$, $\omega_\eta := n^{\eta_0 / 5}$, and $p_\#(n) := \frac{1}{2} n^{-1/\lambda + \varepsilon_1} \in (0, \frac{1}{2}]$. Take $n \ge n_{\mathrm{pres}}(k, \Delta, \eta_0) := \max\bigl(23,\, \lceil \Omega_{\mathrm{pres}}^{5 / \eta_0} \rceil\bigr)$ with
\[
  \Omega_{\mathrm{pres}}(k, \Delta, \eta_0) \;:=\; \max\!\left(400\Delta(k - 1)! 11^{k + 1},\;\; \frac{50 C_0(k + 2)}{\eta_0^2 e^2},\;\; \frac{15 k(\Delta + k)}{2\eta_0 e}\right),
\]
so that $\omega_\eta^3 \ge 2 C_0(k + 2)(\ln n)^2$ and $(\Delta + 1)\ln n < (\Delta + k)\ln n \le \frac{2}{3 k}\omega_\eta^2$. Couple $G \supseteq G_\# \sim G^{(k)}(n, p_\#(n))$. For every $H \in \cU_n^{(k)}(\Delta, \lambda)$ with $1 \le |U(H)| \le \frac{n}{2}$, integer $1 \le Q \le n^{\varepsilon_1 - \eta} < n^{k - 1}$, and map $\pi : E(H) \to [Q]$, set $q_{\mathrm{col}} := \frac{p_\#(n)}{Q\omega_\eta^3}$ and work on the active product set $V_{\mathrm{act}} := \binom{[n]}{k} \times \pi(E(H))$. Then $n^{v(F) - 1} q_{\mathrm{col}}^{e(F)} \ge \omega_\eta^{e(F)}$ and $|V_{\mathrm{act}}| \le \binom{n}{k}|\pi(E(H))| < n^{k + 2}$; Proposition~(prop:unpre)(a), Lemma~(lem:hybrid-dom), and Theorem~(thm:cover) bound per-instance failure by $\exp(-\frac{4}{3 k} n\omega_\eta^2)$.

Likewise, when $\eta < \varepsilon_1 / 2$ and $1 \le m \le \min\bigl(\frac{n}{2 k}, n^{\varepsilon_1 / 2 - \eta}\bigr)$, applying Lemma~(lem:slot-sep)(c) ($p_{\mathrm{col}}' = \frac{p_\#(n)}{m^2}$, $q_{\mathrm{col}} := \frac{p_{\mathrm{col}}'}{\omega_\eta^3}$), Proposition~(prop:unpre)(a), Lemma~(lem:hybrid-dom), and Theorem~(thm:cover) gives the same bound with separation exceeding $\frac{1}{m}$. Jointly union-bounding both branches over fewer than $e^{(\Delta + 1) n\ln n}$ instances gives failure at most $\exp\bigl(-\frac{2}{3 k} n^{1 + 2\eta_0 / 5}\bigr)$.

## Proof of Transversal and Pattern Universality

### Exact-Size Spanning Transversal Universality

**Proof (Proof of Theorem~(thm:transversal)(a)).** 
If $0 < \lambda < \frac{1}{k - 1}$, then every $H \in \cU_n^{(k)}(\Delta, \lambda)$ has $e(H) = 0$ (since any single $k$-edge has $1$-density $\frac{1}{k - 1}$) and the statement is vacuous. Assume $\lambda \ge \frac{1}{k - 1}$ and put $p_0 := \min\bigl(1,\, \frac{2}{Q} n^{-1/\lambda + \varepsilon}\bigr)$.

*Exact $S_Q$-symmetry coupling.* Couple $G_c \supseteq G_c' \sim G^{(k)}(n, p_0)$ independently across $c \in [Q]$, and define the union hypergraph $\widetilde{G} := \bigcup_{c=1}^Q G_c'$. Independently for each $e \in \binom{[n]}{k}$, put $S_e := \{c \in [Q] : e \in E(G_c')\}$, draw
\begin{equation}
  \chi(e) \sim \begin{cases}
    \Unif(S_e), & \text{if } e \in E(\widetilde{G}), \\
    \Unif([Q]), & \text{if } e \notin E(\widetilde{G}),
  \end{cases}
  \qquad V_e \sim \Unif((0, 1]), \qquad U_e := \frac{\chi(e) - 1 + V_e}{Q}.
\end{equation}
By~(eq:sq-coupling), for each fixed $e \in \binom{[n]}{k}$, the indicator vector $(\ind[e \in E(G_c')])_{c=1}^Q$ is i.i.d.\ $\mathrm{Bernoulli}(p_0)$, so the law of $S_e$ is invariant under the symmetric group $S_Q$. Conditioned on $\{e \in E(\widetilde{G})\} = \{S_e \neq \emptyset\}$, sampling $\chi(e) \sim \Unif(S_e)$ therefore gives $\chi(e) \sim \Unif([Q])$.

Combined with the case $e \notin E(\widetilde{G})$, the variable $\chi(e) \sim \Unif([Q])$ is independent of $\ind[e \in E(\widetilde{G})]$, and the pairs $(\ind[e \in E(\widetilde{G})], U_e)$ are mutually independent across $e \in \binom{[n]}{k}$. Thus $\widetilde{G} \sim G^{(k)}(n, p_\cup)$ with $p_\cup := 1 - (1 - p_0)^Q$, independently of $\mathbf{U} \sim \Unif((0, 1])^{\binom{[n]}{k}}$ (which agrees a.s.\ with $\Unif([0, 1])^{\binom{[n]}{k}}$). Because $V_e \in (0, 1]$, we have $\chi(e) - 1 < Q U_e \le \chi(e)$, so $\chi_Q(e) = \lceil Q U_e \rceil = \chi(e)$ deterministically, and every $e \in E(\widetilde{G})$ satisfies $e \in E(G_{\chi(e)}') \subseteq E(G_{\chi(e)})$.

*Density lower bound.* Put $\tilde{\varepsilon} := \min\bigl(\varepsilon, \frac{1}{2\lambda}\bigr)$. Then $\delta_0(\lambda, \tilde{\varepsilon}) = \delta_0(\lambda, \varepsilon)$ and $n_*(k, \Delta, \lambda, \tilde{\varepsilon}) = n_*(k, \Delta, \lambda, \varepsilon) \ge n_1 \ge 2^{20\lambda} > 2^{2\lambda}$, whence $n^{-1/\lambda + \tilde{\varepsilon}} \le n^{-1/(2\lambda)} < \frac{1}{2}$. Using $1 - x \le e^{-x}$, $1 - e^{-t} \ge (1 - e^{-1})\min(1, t) > \frac{1}{2}\min(1, t)$ for $t \ge 0$, and $Q p_0 = \min(Q, 2 n^{-1/\lambda + \varepsilon}) \ge \min(1, 2 n^{-1/\lambda + \varepsilon})$, we obtain
\[
  p_\cup \;=\; 1 - (1 - p_0)^Q \;\ge\; 1 - e^{-Q p_0} \;>\; \frac{1}{2}\min(1, Q p_0) \;\ge\; \min\!\left(\frac{1}{2},\; n^{-1/\lambda + \varepsilon}\right) \;\ge\; n^{-1/\lambda + \tilde{\varepsilon}}.
\]
Applying Theorem~(thm:rainbow)(a) to $(\widetilde{G}, \mathbf{U})$ with $\tilde{\varepsilon}$ shows that for all $n \ge n_*(k, \Delta, \lambda, \varepsilon)$, with probability at least $1 - \exp(-\frac{1}{5} n^{8\delta_0})$, simultaneously for every $H \in \cU_n^{(k)}(\Delta, \lambda)$ with $e(H) \le Q$, $(\widetilde{G}, \chi_Q)$ contains a $\chi_Q$-rainbow spanning copy $\phi(H) \subseteq \widetilde{G}$. Setting $\pi(e) := \chi_Q(\phi(e))$ defines an injection $E(H) \hookrightarrow [Q]$ with $\phi(e) \in E(G_{\pi(e)})$ for all $e \in E(H)$, yielding a spanning transversal copy of $H$ in $\cG$ uniformly for all $Q \ge 1$.

*Matching converse.* Assume $p_1 = \dots = p_Q = p_0$ and $n \ge v^*$. If $Q < e(H_n^*)$, no transversal copy exists and the probability is $0$. Otherwise, any spanning transversal copy of $H_n^* = \lfloor n / v^* \rfloor F^* \sqcup \overline{K}_{n \bmod v^*}$ in $\cG$ is a spanning copy of $H_n^*$ in $G_\cup := \bigcup_{c=1}^Q G_c \sim G^{(k)}(n, p_\cup)$, where $p_\cup = 1 - (1 - p_0)^Q \le Q p_0$.

Write $n = q v^* + r$ with $q = \lfloor n / v^* \rfloor \ge 1$ and $0 \le r < v^*$. In any spanning copy of $H_n^*$, a uniformly random vertex $x \in [n]$ lies in one of the $q$ copies of $F^*$ with probability $\frac{q v^*}{q v^* + r} > \frac{q}{q + 1} \ge \frac{1}{2}$. For any fixed $x \in [n]$, the number of unlabelled copies of $F^*$ in $K_n^{(k)}$ containing $x$ is $\frac{v^*}{|\Aut(F^*)|}(n - 1)_{v^* - 1} \le v^* n^{v^* - 1}$. Using $v^* - 1 = e^* / \lambda$, we conclude that
\[
  \PP(H_n^* \subseteq G_\cup) \;\le\; 2\,\PP\bigl(x \text{ lies in a copy of } F^* \text{ in } G_\cup\bigr) \;\le\; 2 v^* n^{v^* - 1} p_\cup^{e^*} \;\le\; 2 v^*\bigl(n^{1/\lambda}\, Q p_0\bigr)^{e^*}. \qedhere
\]

### Stretched-Exponential Induced-Host Pattern Universality and Harris Ceilings

**Proof (Proof of Theorem~(thm:transversal)(b)).** 
If $0 < \lambda < \frac{1}{k - 1}$, then every $H$ has $e(H) = 0$ (since any single $k$-edge has $1$-density $\frac{1}{k - 1}$) and the claim is vacuous. Assume $\lambda \ge \frac{1}{k - 1}$. Set $\varepsilon' := 2\delta_0 = \frac{1}{10}\min\bigl(\varepsilon, \frac{1}{2\lambda}, \frac{1}{2}\bigr) \in (0, \frac{1}{20}]$, $\omega := n^{\varepsilon'} = n^{2\delta_0}$, $\delta := \omega^{-1}$, $p_*(n) := n^{-1/\lambda + 10\varepsilon'} \in (0, 1)$ (so $p_*(n) \le \min(1, n^{-1/\lambda + \varepsilon})$), and $q_{\mathrm{col}} := n^{-1/\lambda + \varepsilon'}$. Define
\[
  n_{\mathrm{res}}(k, \Delta, \lambda, \varepsilon, \alpha, \eta) \;:=\; \max\!\left(n_{\mathrm{thm}},\;\; \left\lceil \left(\frac{3 k(2\Delta + 3)}{\varepsilon' e}\right)^{1 / (2\varepsilon')} \right\rceil,\;\; \left\lceil \Omega_{\mathrm{res}}^{1 / \varepsilon'} \right\rceil\right),
\]
where $n_{\mathrm{thm}}$ is from~(eq:nthm) and
\[
  \Omega_{\mathrm{res}} \;:=\; \max\!\left(\frac{2}{\alpha\eta},\;\; \frac{23}{\alpha},\;\; \frac{2 k}{\alpha(1 - \eta)},\;\; \frac{400\Delta(k - 1)! 11^{k + 1}}{\alpha^k},\;\; 200\right).
\]
Take $n \ge n_{\mathrm{res}}$; then $\alpha n \ge 23$, $m' := \lfloor (1 - \eta)|U_{\mathrm{host}}| \rfloor \ge k$, $\omega > 6\Delta$, and $(2\Delta + 3)\ln n \le \frac{1}{6 k}\omega^4 < \frac{1}{6 k}\omega^8$.

*Sufficiency.* Couple $G_c \supseteq G_c^* \sim G^{(k)}(n, p_*)$ independently across $c \in [Q]$. Fix a host subset $U_{\mathrm{host}} \subseteq [n]$ with $|U_{\mathrm{host}}| \ge \alpha n$, set $E_0 := \binom{U_{\mathrm{host}}}{k}$ and $m' := \lfloor (1 - \eta)|U_{\mathrm{host}}| \rfloor$. Every $k$-graph $H$ on at most $(1 - \eta)|U_{\mathrm{host}}|$ vertices is isomorphic (after padding with isolated vertices) to a $k$-graph on $[m']$ with the same $\Delta(H)$, $m_1(H)$, and $E(H)$. Assume $e(H) \ge 1$ ($e(H) = 0$ is vacuous) and fix any map $\pi : E(H) \to [Q]$.

Work on the active product ground set $V_0' := E_0 \times \pi(E(H))$. Since $e(H) \le \frac{\Delta}{k} m' \le \frac{\Delta}{k} n < n^2$, we have $|V_0'| \le \binom{n}{k} e(H) < n^{k + 2}$ independently of $Q$. Because $G_1^*, \dots, G_Q^*$ are mutually independent $G^{(k)}(n, p_*)$, the random set $\{(f, c) \in V_0' : f \in E(G_c^*)\}$ has the exact product law $V_{p_*}(V_0')$ without even invoking Lemma~(lem:hybrid-dom).

Since $m_1(H) \le \lambda$, every nonempty $F \subseteq H$ satisfies $v(F) - 1 \ge e(F)/\lambda$, so $n^{v(F) - 1} q_{\mathrm{col}}^{e(F)} \ge n^{\varepsilon' e(F)} = \omega^{e(F)}$. Proposition~(prop:unpre)(a) therefore gives $\tau_{q_{\mathrm{col}}}(\cF_{H, \pi}(U_{\mathrm{host}})) \ge \frac{2}{k}\delta n = \frac{2}{k}\omega^{-1} n$. Furthermore, $p_* / q_{\mathrm{col}} = \omega^9 > \frac{1}{4}\omega^5 \ge 2 C_0(k + 2)(\ln n)^2 > C_0(\ln N_{\mathrm{cc}})\ln(e r_0)$ since $n \ge n_{\mathrm{thm}}$. Applying Theorem~(thm:cover) to $\cF_{H, \pi}(U_{\mathrm{host}})$ on $V_0'$ bounds the failure probability for a single triple $(U_{\mathrm{host}}, H, \pi)$ by
\[
  \PP\bigl(\text{fail}_{U_{\mathrm{host}}, H, \pi}\bigr) \;\le\; \exp\!\left(-\frac{2 p_*}{3 q_{\mathrm{col}}}\,\tau_{q_{\mathrm{col}}}\right) \;\le\; \exp\!\left(-\frac{4}{3 k}\,n \omega^8\right).
\]
Now union-bound over at most $2^n \le e^n$ subsets $U_{\mathrm{host}} \subseteq [n]$, at most $\sum_{e=1}^{\lfloor \Delta n / k \rfloor} \binom{\binom{n}{k}}{e} < e^{\Delta n\ln n}$ hypergraphs $H$ on $[m']$ with $\Delta(H) \le \Delta$, and at most $Q^{e(H)} \le Q^{\Delta n / k} \le \exp\bigl(\frac{\Delta}{k} n \omega^7\bigr)$ patterns $\pi : E(H) \to [Q]$. Because $\frac{\Delta}{k}\omega^7 < \frac{1}{6 k}\omega^8$ (as $\omega > 6\Delta$) and $1 + \Delta\ln n < (2\Delta + 3)\ln n \le \frac{1}{6 k}\omega^8$, the total failure probability is at most
\[
  \exp\!\left(n + \Delta n\ln n + \frac{\Delta}{k} n \omega^7 - \frac{4}{3 k} n \omega^8\right) \;\le\; \exp\!\left(-\frac{1}{k}\, n \omega^8\right) \;=\; \exp\!\left(-\frac{1}{k}\, n^{1 + 16\delta_0}\right).
\]

*Matching converses and Harris $Q$-ceilings.* Let $F^*$ be any $1$-balanced finite $k$-graph ($v^* := v(F^*) \ge k$, $e^* := e(F^*) \ge 1$, $\Delta(F^*) \le \Delta$, $\lambda = m_1(F^*) = \frac{e^*}{v^* - 1}$) and set $p_1 = \dots = p_Q = p$.

For~\textup{(i)}, let $m := \lfloor (1 - \eta) n \rfloor$ and take the admissible almost-spanning witness $H_m^* := \lfloor m / v^* \rfloor F^* \sqcup \overline{K}_{m \bmod v^*}$ on $U_{\mathrm{host}} = [n]$ under $\pi \equiv 1$. For every $n \ge 2 v^* / (1 - \eta)$, any copy of $H_m^*$ in $G_1$ contains $q' := \lfloor m / v^* \rfloor \ge \frac{1 - \eta}{2 v^*} n$ vertex-disjoint copies of $F^*$, whereas the expected total number of copies of $F^*$ in $G_1$ is at most $n^{v^*} p^{e^*} = n\bigl(n^{1/\lambda} p\bigr)^{e^*}$. By Markov's inequality, $\PP(H_m^* \subseteq G_1) \le \frac{2 v^*}{1 - \eta}\bigl(n^{1/\lambda} p\bigr)^{e^*} \to 0$ whenever $p = o(n^{-1/\lambda})$, proving~\textup{(i)}.

For~\textup{(ii)} and~\textup{(iii)}, assume $p = n^{-1/\lambda + \varepsilon}$ with $0 < \varepsilon < 1/e^*$. Since $e^*/\lambda = v^* - 1$, $e^*\varepsilon < 1$, and $v^* \ge k \ge 3$, we have $p^{e^*} = n^{-(v^* - 1) + e^*\varepsilon} < n^{-(v^* - 2)} \le n^{-1} \le \frac{1}{2}$ for all $n \ge 2$. By Harris's inequality for decreasing events under product $\mathrm{Bernoulli}(p)$ measure and $1 - x \ge e^{-2x}$ on $[0, 1/2]$, for any finite collection $\cK$ of copies of $F^*$ in $K_n^{(k)}$,
\begin{equation}
  \PP\!\left(\bigcap_{K \in \cK} \{K \nsubseteq G_c\}\right) \;\ge\; \bigl(1 - p^{e^*}\bigr)^{|\cK|} \;\ge\; \exp\!\bigl(-2 |\cK| p^{e^*}\bigr).
\end{equation}
Taking $\cK$ to be all copies of $F^*$ in $K_n^{(k)}$ ($|\cK| \le n^{v^*}$, so $|\cK| p^{e^*} \le n^{1 + e^*\varepsilon}$) yields $\PP(F^* \nsubseteq G_c) \ge e^{-2 n^{1 + e^*\varepsilon}}$ by~(eq:harris). For $Q \ge \exp(3 n^{1 + e^*\varepsilon})$, independence of $G_1, \dots, G_Q$ gives $\PP(F^* \subseteq G_c \text{ for all } c \in [Q]) \le \bigl(1 - e^{-2 n^{1 + e^*\varepsilon}}\bigr)^Q \le \exp\bigl(-e^{n^{1 + e^*\varepsilon}}\bigr) = o(1)$, proving~\textup{(ii)}.

Taking $\cK$ in~(eq:harris) to be all copies of $F^*$ meeting $X_0 := \{1, \dots, v^*\}$ (so $|\cK| \le (v^*)^2 n^{v^* - 1}$ and $|\cK| p^{e^*} \le (v^*)^2 n^{e^*\varepsilon}$) yields $\PP(\text{no } F^* \text{ in } G_c \text{ meets } X_0) \ge \exp\bigl(-2(v^*)^2 n^{e^*\varepsilon}\bigr)$. For $Q \ge \exp\bigl(3(v^*)^2 n^{e^*\varepsilon}\bigr)$, a.a.s.\ some $G_c$ has no copy of $F^*$ meeting $X_0$, forbidding $H_n^* \subseteq G_c$ by the pigeonhole principle (as $H_n^*$ has $n \bmod v^* < |X_0|$ isolated vertices).

Finally, for the $o(n)$-deletion spanning breakdown at $\pi \equiv 1$, the expected number of copies of $F^*$ in $G_1$ meeting $X_0$ is at most $(v^*)^2 n^{v^* - 1} p^{e^*} = (v^*)^2 n^{e^*\varepsilon}$. By Markov's inequality, a.a.s.\ at most $(v^*)^2 n^{e^*\varepsilon}\ln n = o(n)$ copies of $F^*$ in $G_1$ meet $X_0$, and a.a.s.\ $X_0$ spans no copy of $F^*$ (probability $\le v^*!\, p^{e^*} = o(1)$). Deleting one vertex outside $X_0$ from each hitting copy leaves a host $U_{\mathrm{host}} \supseteq X_0$ of size $m = n - o(n)$ in which no vertex of $X_0$ lies in a copy of $F^*$, forbidding $H_m^* \subseteq G_1[U_{\mathrm{host}}]$ by the pigeonhole principle. This proves~\textup{(iii)}.

## Verification and Acknowledgments

The language model Gemini 4 Neon did the heavy lifting on both the proof and the prose; the author claims no mastery of the subject.

## References

- **[CamposCheng2026]** M.~Campos and X.~Cheng,
*Containers meets Park--Pham*,
preprint, [arXiv:2612.07914](https://arxiv.org/abs/2612.07914), 2026.

- **[CMMR2026]** M.~Campos, P.~Morris, R.~Morris, and O.~Riordan,
*Universality in random graphs via containers*,
preprint, [arXiv:2612.11595](https://arxiv.org/abs/2612.11595), 2026.

- **[CamposSamotij2026]** M.~Campos and W.~Samotij,
*Towards an optimal hypergraph container lemma*,
Combinatorica **46** (2026), 24.

- **[ErdosSpencer1991]** P.~Erd\H{o}s and J.~H.~Spencer,
*Lopsided Lov\'asz local lemma and Latin transversals*,
Discrete Appl.\ Math.\ **30** (1991), no.~2--3, 151--154.

- **[FerberNenadovPeter2016]** A.~Ferber, R.~Nenadov, and U.~Peter,
*Universality of random graphs and rainbow embedding*,
Random Structures \& Algorithms **48** (2016), no.~3, 546--564, [arXiv:1311.7063](https://arxiv.org/abs/1311.7063).

- **[Harris1960]** T.~E.~Harris,
*A lower bound for the critical probability in a certain percolation process*,
Proc.\ Cambridge Philos.\ Soc.\ **56** (1960), 13--20, [doi:10.1017/S0305004100034241](https://doi.org/10.1017/S0305004100034241).

- **[JoosKim2020]** F.~Joos and J.~Kim,
*On a rainbow version of Dirac's theorem*,
Bull.\ Lond.\ Math.\ Soc.\ **52** (2020), no.~3, 498--504, [arXiv:1910.01281](https://arxiv.org/abs/1910.01281).

- **[Le2026Hypergraph]** L.~V.~H.~Le,
*Simultaneous Rainbow and Uncoloured Spanning $1$-Density Universality in Random $k$-Uniform Hypergraphs*,
Zenodo [doi:10.5281/zenodo.25365181](https://doi.org/10.5281/zenodo.25365181), Hexagon 2612.04123, 2026.

- **[LuSzekely2007]** L.~Lu and L.~A.~Sz\'ekely,
*Using Lov\'asz Local Lemma in the space of random injections*,
Electron.\ J.\ Combin.\ **14** (2007), no.~1, \#R63, 13~pp.

- **[ParczykPerson2016]** O.~Parczyk and Y.~Person,
*Spanning structures and universality in sparse hypergraphs*,
Random Structures \& Algorithms **49** (2016), no.~4, 819--844, [arXiv:1504.02243](https://arxiv.org/abs/1504.02243).

- **[ParkPham2024]** J.~Park and H.~T.~Pham,
*A proof of the Kahn--Kalai conjecture*,
J.\ Amer.\ Math.\ Soc.\ **37** (2024), no.~1, 235--243, [arXiv:2203.17207](https://arxiv.org/abs/2203.17207).
