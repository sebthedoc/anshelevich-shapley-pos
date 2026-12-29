# Undirected Shapley Network Design Price of Stability: 5-Chord Lower Bound

This standalone package contains a proof report, self-contained zero-float exact rational verification script, and independent audit summary establishing an improved constant lower bound on the Price of Stability (PoS) of general multi-source undirected Shapley network design games (Anshelevich et al., 2004/2008).

Using a 10-vertex, 14-edge recursive overlapping-chord macro-gadget with m = 9 floor segments, p = 5 chords (0,3), (1,5), (2,7), (4,8), (6,9) of lengths (3, 4, 5, 4, 3), unconditional external load threshold H = 3, and series subdivision parameter k = 6, the package establishes:

- Asymptotic supremum lower bound (exact rational boundary vector x_0, alpha_0 over D_0 = 4,545,338,014):
  sup_G PoS(G) >= 8,220,618,327 / 3,430,544,777 = 2.396301130396235...
- Asymptotic lower bound at strict interior witness (x_1, alpha_1 over D_1 = 10,000, epsilon = 1, k = 6):
  PoS(x_1, alpha_1) = 18,061 / 7,552 = 2.391551906780...
- Finite-depth strict-interior lower bound at epsilon = 1, depth t = 3, k = 6:
  PoS(G(3, 1)) >= 9,262,256,431 / 3,906,250,000 = 2.371137646336
- Finite-depth strict-interior lower bound at epsilon = 1, depth t = 5, k = 6:
  PoS(G(5, 1)) >= 3,647,351,899,074,529 / 1,525,878,906,250,000 = 2.390328540577...

Comparison against prior lower bounds:

- Bilo, Caragiannis, Fanelli, and Monaco (2010/2013, peer-reviewed record; re-confirmed in Mamageishvili, arXiv:2612.09624v1, 6 Dec 2026): 348 / 155 = 2.245161290323... (gain: +0.1511398401)
- Tanaka (hexagon:2612.03959v1, Dec 2026) and TruthMines/Results/ShapleyNetworkDesignPoS finite game (posGame 8 1): > 7 / 3 = 2.333333333333... (gain: +0.0629677971)
- Tanaka (hexagon:2612.03959v1, Dec 2026) and TruthMines/Results/ShapleyNetworkDesignPoS asymptotic supremum: 39,745,444 / 17,025,863 = 2.334415823738... (gain: +0.0618853067)
- Prior 4-chord (3, 4, 4, 3) gadget: 9,005,268,423 / 3,817,609,580 = 2.358876211485... (gain: +0.0374249189)

Formalization status: all gadget inequalities (all 391 pairwise-proper chord profiles at h = 0, all 786 pairs at each of h = 1, 2, and 3, plus the exact p = 5, k = 6 chord-confinement inequality y_r / (6 * alpha) < 1 / 6 at both x_0 and x_1) are exhaustively checked in Python with exact fractions.Fraction arithmetic and zero external dependencies. No Lean 4 Mathlib build is included in this package; the structural proof transfer from TruthMines/Results/ShapleyNetworkDesignPoS (commit 1ff5b838c9bf) is audited line by line in GATE.md.

## Files

- `PROOF.md`: complete statement, gadget specification, exact rational certificates, zero-float verification summary, and exploratory sweep notes.
- `GATE.md`: independent mathematical, structural transfer, literature novelty (through 30 December 2026), and computational audit summary (verdict: PASS).
- `certify_34543.py`: self-contained Python 3 standard-library script verifying all exact rational inequalities and finite-depth bounds.
- `CITATION.cff`: citation metadata.
- `.zenodo.json`: Zenodo metadata (`Apache-2.0`, `v1.0.0`, `upload_type: software`).
- `LICENSE`: Apache License 2.0.
- `SHA256SUMS.txt`: SHA-256 checksums for all tracked files except `SHA256SUMS.txt`.

## Verification

Run the exact rational certificate script (requires only Python 3 standard library):

```sh
python3 certify_34543.py
```

Verify file checksums:

```sh
shasum -a 256 -c SHA256SUMS.txt
```

## License

Licensed under the Apache License, Version 2.0. See `LICENSE`.
