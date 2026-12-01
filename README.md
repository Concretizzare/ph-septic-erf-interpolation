# An axial obstruction to single-segment PH interpolation with rotation-minimizing Euler–Rodrigues frames

Preprint and reproducibility companion for the single-segment interpolation question discussed in [Farouki's survey, §7.1](https://doi.org/10.1016/j.amc.2015.04.122).

**Author** Davide Colleluori, Independent researcher. [ORCID](https://orcid.org/0009-0009-5145-5279)

**Preprint v1.0** [PDF and LaTeX source](https://github.com/Concretizzare/ph-septic-erf-interpolation/releases/tag/v1.0) · [Zenodo, DOI 10.5281/zenodo.24732226](https://doi.org/10.5281/zenodo.24732226)

For initial frame `I` and final frame `diag(1,-1,-1)`, a single regular PH segment of degree at most seven with a rotation-minimizing Euler–Rodrigues frame realizes the axial displacement `δ i` exactly when `δ > 0`. The preprint gives the full family at fixed admissible scales and an exact infeasibility certificate for `δ = −1` (C1). The C2 planarity mechanism is due to [Farouki, Han, Dospra and Sakkalis, Remark 2](https://doi.org/10.1016/j.cagd.2013.03.001).

The Unsolved Science [scope audit](https://github.com/Okidoki9903/unsolved-science/pull/3699) and [Lean submission](https://github.com/Okidoki9903/unsolved-science/pull/3702) track the specified interpolation question. This preprint is awaiting peer review.

## Reproduce the checks

The Python checker verifies exact polynomial identities using only the standard library.

```sh
python3 check_exact.py
```

Lean 4.36.0 and the Mathlib revision in `lake-manifest.json` are pinned. With elan installed, run the following from the repository root.

```sh
lake exe cache get
lake env lean --trust=0 lean/PHYS20062C1.lean
```

`PHYS20062.c1_no_interpolant` starts from arbitrary real polynomials of degree at most three representing the quaternion components, and enforces the full endpoint frame matrices, regularity, zero spin on the interval and displacement given by the integrated hodograph. It proves the negative instance C1. The proof of the complete axial classification appears in the manuscript. The Lean source passed the Unsolved Science axiom audit and its independent kernel recheck.

Use `SHA256SUMS` to verify the attached release assets.

## AI assistance

Davide Colleluori directed the work and is responsible for the preprint. OpenAI Codex assisted with the mathematical work, literature searches, exact computation, Lean formalization, and writing. A separate Codex session conducted a read-only mathematical review and independently compiled the Lean file.

## Licensing and citation

The manuscript, PDF and LaTeX source are [CC BY 4.0](LICENSE-PAPER). The Lean and Python sources are [Apache 2.0](LICENSE). See [NOTICE](NOTICE) and [CITATION.cff](CITATION.cff) for attribution and citation metadata.
