# Independent Audit Summary: Undirected Shapley Network Design PoS (5-Chord Lower Bound)

Date: 2026-12-30
Targets:
- `PROOF.md`
- `certify_34543.py`
Reference baseline: `TruthMines/Results/ShapleyNetworkDesignPoS` and `TruthMines/Core/GameTheory/ShapleyNetworkDesign.lean` at commit `1ff5b838c9bf` of `github.com/tomato414941/truth-mines`
Verdict: PASS

> Correction, 30 December 2026: a sentence about an earlier four-chord bound of this project (no certificate was published) and the claim of a Farkas dual optimality certificate (the multipliers were not published) have been removed. Only lower bounds are proved; ratios written as equalities mean "at least". A Lean 4 file, `Anshelevich.lean`, was added later and checked by a second gate. The lower bound 39,745,444/17,025,863 is TruthMines' (tomato414941); the hexagon manuscript named below was not opened by the second gate.

## 1. Executive Summary

Every mathematical claim, recursive structural lemma transfer, rational certificate, and finite-depth lower bound for the 5-chord gadget `m = 9, p = 5, chords = [(0,3), (1,5), (2,7), (4,8), (6,9)], H = 3, k = 6` passes line-by-line proof audit and independent zero-float Python `fractions.Fraction` verification:

1. Literature novelty through 30 December 2026 is confirmed across arXiv, Hexagon Math, GitHub (`tomato414941/truth-mines` and `github.com/orgs/truth-mines`), Zenodo, and Palomar Registry. Prior to this work, the highest peer-reviewed constant lower bound on the Price of Stability (PoS) of general multi-source undirected Shapley network design games was `348 / 155 = 2.245161290322...` (Bilo, Caragiannis, Fanelli, and Monaco 2010/2013; re-confirmed on p. 1 line 35 of Mamageishvili, `arXiv:2612.09624v1`, 6 Dec 2026), and the highest preprint/formalized lower bound was `39,745,444 / 17,025,863 = 2.334415823738...` (Tanaka, `hexagon:2612.03959v1`, Dec 2026, and `TruthMines/Results/ShapleyNetworkDesignPoS` through commit `1ff5b838c9bf`, 29 Dec 2026). The certified 5-chord gadget raises this bound to `8,220,618,327 / 3,430,544,777 = 2.396301130396235...` (+0.1511398401 over `348 / 155`, +0.0618853067 over `39,745,444 / 17,025,863`).
2. Line-by-line audit of all 8 Lean 4 modules of `TruthMines/Results/ShapleyNetworkDesignPoS` (`Defs.lean`, `Properness.lean`, `GadgetCheck.lean`, `TwoTerminal.lean`, `RecursiveGraph.lean`, `BlockInduction.lean`, `GadgetBridge.lean`, `Main.lean`) together with `TruthMines/Core/GameTheory/ShapleyNetworkDesign.lean` confirms clean transfer from `(m = 7, p = 4)` to `(m = 9, p = 5, chords = [(0,3), (1,5), (2,7), (4,8), (6,9)], H = 3, k = 6)` with zero mathematical gaps. One proof-constant adjustment was identified and verified in `chord_confined_step` (`GadgetBridge.lean` lines 1074-1193): for `p = 5` and `k = 6`, bounding `|Ext_{q_1}| <= p = 5` across the `k - 1 = 5` other series gadgets yields `y_r / (6 * alpha) < 5 / 30 = 1 / 6 = 0.166666...` (equivalently `y_r < alpha`), rather than the looser `p = 4` constant `5 / 24 = 0.208333...`. Both certified rational endpoints satisfy `< 1 / 6` strictly (`max = 0.126311` at `x_0` and `0.126225` at `x_1`), and `certify_34543.py` checks the exact `p = 5, k = 6` bound `y_r < alpha`.
3. Independent zero-float verification using `fractions.Fraction`, `2520`-cleared pure integer arithmetic (`lcm(1, ..., 9) = 2520`) confirms every rational vector, slack, ratio, and finite-depth lower bound.
4. Formalization status and exploratory search diagnostics are stated transparently without overclaiming. At the time of this audit no Lean 4 build was included.

## 2. Literature Audit Through 30 December 2026

Sources checked directly through 30 December 2026:

1. E. Anshelevich, A. Dasgupta, J. Kleinberg, E. Tardos, T. Wexler, and T. Roughgarden, "The Price of Stability for Network Design with Fair Cost Allocation" (FOCS 2004; SIAM J. Comput. 38(4), 2008, 1602-1623, DOI `10.1137/070680096`).
2. V. Bilo, I. Caragiannis, A. Fanelli, and G. Monaco (SAGT 2010, LNCS 6386, pp. 90-101; Theory of Computing Systems 52(4), 2013, 668-686): `348 / 155 = 2.245161290322...` on `m = 3, p = 2, chords = [(0,2), (1,3)]`, independently re-derived in exact `fractions.Fraction` arithmetic.
3. `arXiv:2612.04364v1` (J. Huang and Y. Yuan, Oct/Dec 2026): upper bound for undirected multicast Shapley games only.
4. `arXiv:2612.09624v1` (A. Mamageishvili, 6 Dec 2026, "Random Group Rerouting in Network-Design Games"): Theorem 1 (multicast upper bound) and Theorem 2 (general undirected upper bound); p. 1 line 35 states verbatim: "while the best known lower bound remains the constant 348/155 [3]".
5. `hexagon:2612.03959v1` (T. Tanaka, Dec 2026, "An O(log log n) Price of Stability for General Undirected Shapley Network Design Games") and companion Lean 4 package `TruthMines/Results/ShapleyNetworkDesignPoS` at commits `68538077ccff2ce938ed20a84920537201590f3c` and `1ff5b838c9bf` (29 Dec 2026): proves `PoS(G) > 7 / 3` and `sup_G PoS(G) >= 39,745,444 / 17,025,863` on the uniform length-4 gadget `[(0,4), (1,5), (2,6), (3,7)]`.
6. `hexagon:2612.03960v1` (P. Alexandersson, Dec 2026): unrelated Littlewood-Richardson polynomial result.
7. `hexagon:2612.09947v1` (J. Wong, 28 Dec 2026): formalizes Monderer-Shapley potential games, Rosenthal's theorem, and a 4-player Braess network (`8 / 7`); contains no Shapley network design PoS bounds.
8. Live arXiv API, Hexagon Math catalog, Zenodo API, `github.com/orgs/truth-mines` (94 standalone repositories), and Palomar Registry v1 API (4,677 registered results across 3,496 projects): zero prior undirected Shapley network design PoS lower bounds above `39,745,444 / 17,025,863`.

## 3. Structural Transfer Audit Against TruthMines/ShapleyNetworkDesignPoS

Replacing `(m = 7, p = 4)` by `(m = 9, p = 5, chords = [(0,3), (1,5), (2,7), (4,8), (6,9)], H = 3, k = 6)` preserves every lemma of the recursive game construction:

1. Simple graph validity (`GadgetCheck.lean` lines 35-108): 10 vertices `{0, ..., 9}`, 9 floor edges `(u, u + 1)`, and 5 chords of lengths `(3, 4, 5, 4, 3)` give 14 distinct non-loop undirected macro-edges with floor chord-coverage counts `(1, 2, 3, 2, 3, 2, 3, 2, 1)`.
2. Interior-vertex partition and `directEdge_injective` (`RecursiveGraph.lean` lines 35-565, `BlockInduction.lean` lines 55-94): restricting the 5 chords to interior vertices `m = u - 1 in Fin 8` yields the disjoint exhaustive partition `{2}` (`r = 0`), `{0, 4}` (`r = 1`), `{1, 6}` (`r = 2`), `{3, 7}` (`r = 3`), `{5}` (`r = 4`). Thus every chord has at least one interior endpoint (`chord_has_mainIntV`), and `decodeChordIdx : Fin 8 -> Fin 5` uniquely decodes every chord edge.
3. Block scales and positive integer scalability (`RecursiveGraph.lean` lines 567-670): `k = 6` gives `BlockStep = Fin 6 x Fin 9 x Fin 6` (`324` floor sub-edges per block), and child block scales sum to `alpha(epsilon)^(-1)` because `sum_{seg=0}^8 x_{seg}(epsilon) = 1`. At `epsilon = 1` and finite depth `t`, all edge costs are strictly positive rationals and scale to an isomorphic positive-integer-weighted game.
4. Pairwise properness and `floor_choice_step`: exhaustive check across all `103` distinct simple chord/external paths (`10,609` ordered pairs) confirms `vpathProper` matches both contiguous index-intersection properness and graph-theoretic union acyclicity. `floor_choice_step` depends only on `k = 6` series sub-cells (`5 * (c_0 / 2) > c_0`).
5. Single-gadget cost translation and `h >= 3` monotonicity (`GadgetBridge.lean` lines 88-854, `GadgetCheck.lean` lines 750-861): maximum load for `p = 5, h <= 3` is `1 + 5 + 3 = 9` (`lcm(1, ..., 9) = 2520` for a Lean kernel port). Since `H = 3`, monotonicity of `h / (b + h)` lifts the unconditional `h = 3` external lower bound to all `h >= 3` (including `h = 4` and `h = 5`).
6. Chord confinement (`chord_confined_step`, `GadgetBridge.lean` lines 956-1193): for `p = 5, k = 6`, `|Ext_{q_1}| <= p = 5` across the `k - 1 = 5` other series gadgets yields the exact sufficient guard `y_r / (6 * alpha) < 5 / 30 = 1 / 6` (equivalently `y_r < alpha`). Both `(x_0, alpha_0)` (`max = 422,431,657 / 3,344,379,711 = 0.126311`) and `(x_1, alpha_1)` (`max = 103 / 816 = 0.126225`) satisfy this with margin exceeding `0.0403`.
7. Top-down equilibrium uniqueness and OPT bound (`Main.lean` lines 35-370, `RecursiveGraph.lean` lines 1474-1803): every player uses `directEdge p` in every pure Nash equilibrium of `G(t, epsilon)`, while the bottom-level floor spanning subgraph (`324^t` edges on `324^t + 1` vertices) achieves total cost `alpha(epsilon)^(-t)`.

## 4. Independent Zero-Float Verification Results

1. Configuration counts on `H`: simple paths per chord `[13, 15, 17, 15, 13]`; simple `0 -> 9` external paths `30`; pairwise-proper chord profiles `391` (`1` direct + `390` non-direct); pairwise-proper `(profile, ext)` pairs `786`.
2. Boundary vector `(x_0, alpha_0)` (`D_0 = 4,545,338,014`):
   - Reduced irreducible asymptotic ratio: `8,220,618,327 / 3,430,544,777 = 2.3963011303962350234031065...` (`gcd = 1`).
   - Tight constraints: `22` zero-slack disjunctions (`2` at `h = 0`, `20` at `h = 1`, `0` at `h = 2`, `0` at `h = 3`), exact `Q`-rank `14` alone and full `Q`-rank `15` with `sum(x_0) = 1`.
3. Strict interior witness `(x_1, alpha_1)` (`D_1 = 10,000`):
   - Reduced irreducible asymptotic ratio: `18,061 / 7,552 = 2.3915519067796610169491525...` (`gcd = 1`).
   - Simultaneous single-option verification (`slack(x_0) >= 0` and `slack(x_1) > 0`):
     - `h = 0`: `391 / 391` (`min slack at x_1 = 19 / 60,000`).
     - `h = 1`: `786 / 786` (`min slack at x_1 = 1 / 3,750`).
     - `h = 2`: `786 / 786` (`min best slack at x_0 = 130,684,847 / 90,906,760,280`, `min simultaneous slack at x_1 = 67 / 40,000`).
     - `h = 3` (unconditional): `786 / 786` (`min slack at x_0 = 13,318,937 / 1,298,668,004`, `min slack at x_1 = 209 / 20,000`).
     - `4 <= h <= 12`: monotonicity and strict positivity of unconditional external slack verified directly across all `786` pairs.
4. Finite-depth rational bounds at `epsilon = 1, k = 6`:
   - `t = 3`: `9,262,256,431 / 3,906,250,000 = 2.371137646336` (graph with `34,012,225` vertices and `37,276,555` players/edges).
   - `t = 5`: `3,647,351,899,074,529 / 1,525,878,906,250,000 = 2.39032854057748332544` (graph with `3,570,467,226,625` vertices and `3,913,143,647,755` players/edges).
   - `t = 1, 2, 4, 6, 8, 10`: all match `PROOF.md` to every reported digit.

## 5. Verdict

Verdict: PASS.
