# Undirected Shapley Network Design Price of Stability: 5-Chord Lower Bound

Undirected Shapley network design games (Anshelevich et al.): a larger lower bound on the worst-case price of stability.

Lean 4 with Mathlib (standard axioms only) checks that for every δ > 0 there is a finite undirected Shapley network design game (players with their own terminal pairs, equal cost sharing, positive edge costs) whose price of stability is at least 8,220,618,327/3,430,544,777 − δ; so the worst-case price of stability of these games is at least 2.396. The formalisation is adapted from TruthMines by tomato414941 (github.com/tomato414941/truth-mines, commit 1ff5b838c9bf, MIT licence), which proved 39,745,444/17,025,863 (about 2.334) by the same method; new here are the five-chord gadget, its finite certificate and the resulting bound. Checked by AI; no human referee.

Previous lower bounds: 348/155 (about 2.245; Bilò, Caragiannis, Fanelli and Monaco, refereed) and 39,745,444/17,025,863 (about 2.334; TruthMines by tomato414941, unrefereed, the same method). We found no larger published bound (searched 30 December 2026).

Explicit instances from the same family: PoS(G(3, 1)) >= 9,262,256,431 / 3,906,250,000 and PoS(G(5, 1)) >= 3,647,351,899,074,529 / 1,525,878,906,250,000.

## Not proved

Not formalised: upper bounds or exact price of stability values, any game at the boundary point, optimality of the parameter vector, the exploratory sweep over other gadgets, and literature statements. The number of players grows along the family.

## Files

- `Anshelevich.lean` (imports Mathlib only; Lean/Mathlib v4.36.0) and `STATEMENT.md`.
- `LICENSE-truth-mines`: MIT notice for the adapted parts.
- `PROOF.md`: written report.
- `certify_34543.py`: exact check in Python, standard library only.
- `GATE.md`: audit of the written report, with a correction note.
- `CITATION.cff`, `.zenodo.json`, `LICENSE`, `SHA256SUMS.txt`.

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

Apache License 2.0 (`LICENSE`), except as follows. `Anshelevich.lean` is adapted from TruthMines, Copyright (c) 2026 tomato414941, MIT licence; the notice is in `LICENSE-truth-mines` and applies to the adapted parts. The Apache licence of this repository does not replace it.
