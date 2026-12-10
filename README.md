# TateConjecture

[![Lean certificate](https://github.com/BenFrohman/TateConjecture/actions/workflows/certify.yml/badge.svg)](https://github.com/BenFrohman/TateConjecture/actions/workflows/certify.yml)
[![Lean 4](https://github.com/BenFrohman/TateConjecture/actions/workflows/lean.yml/badge.svg)](https://github.com/BenFrohman/TateConjecture/actions/workflows/lean.yml)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23652980.svg)](https://doi.org/10.5281/zenodo.23652980) [![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

## Current official CI kernel certificate

[certificates/kernel-certificate-run47101239846-78f3d7d3/](certificates/kernel-certificate-run47101239846-78f3d7d3/) holds the unmodified CI artifact from [run 47101239846](https://github.com/BenFrohman/TateConjecture/actions/runs/47101239846) on commit `78f3d7d3` (main), whose Lean sources match this branch. Quoted from its files:
- `lean-toolchain: leanprover/lean4:v4.34.0`
- `Build completed successfully (3 jobs).`
- `RESULT: 0 hits`
- `AUDIT PASS: 5 theorems in 1 modules depend only on propext, Classical.choice, Quot.sound (or on no axioms)`
- `RESULT: 1 of 1 modules replayed through the kernel, 0 failures`

The earlier certificate files in `certificates/` (run 43955669267) are kept unchanged as history.

## Kernel certificate

[certificates/CERTIFICATE.md](certificates/CERTIFICATE.md): commit `b5c22b3`, `leanprover/lean4:v4.34.0`. `lake build` passes; the sorry/axiom scan finds 0 hits; **5 theorems depend only on `propext`, `Classical.choice`, `Quot.sound`**; 1 of 1 modules replayed through the kernel, 0 failures ([CI run](https://github.com/BenFrohman/TateConjecture/actions/runs/43938022231)).

Author: Benjamin Stanley Frohman ([@BenFrohman](https://github.com/BenFrohman)).
Copyright (c) 2026 Benjamin Stanley Frohman. Apache-2.0.

This repository is **not** a proof of the Tate conjecture.
It is **not** a proof of the Hodge conjecture.
It names the sentence. It does not discharge it.

## Sentence

Let `X` be a smooth projective variety over a finite field `F_q`.
Tate (in codimension `i`) asks that algebraic cycle classes over `Q_ℓ`
span the Galois invariants in étale cohomology:

    CH^i(X)_{Q_ℓ}  →  H^{2i}_et(X_bar, Q_ℓ(i))^{Gal}

is surjective.

For a fourfold and `i = 2`, that is surfaces spanning the Gal-fixed
part of `H^4_et(Q_ℓ(2))`.

An eigenvalue `q^2` of geometric Frobenius on `H^4_et` is the numerical
condition for a Tate class of weight 4, twist 2. It is not a surface.

## What this file does not do

- Does not construct a Galois-fixed class from a complex `(2,2)`-form.
- Does not set the sentence equal to `True`.
- Does not import into [HODGE](https://github.com/BenFrohman/HODGE).
- Does not use a “Frohmanian curve” as a cycle.

Lean: `TateConjecture/Basic.lean` records the sentence as an axiom.
There is no theorem that proves the axiom. There is no `sorry`.

Tate stays open. Hodge stays open.

---
## Archival DOI & Cryptographic Provenance

- **Dedicated 1-to-1 Zenodo DOI:** [10.5281/zenodo.23652980](https://doi.org/10.5281/zenodo.23652980)
- **Author:** Benjamin Stanley Frohman (ORCID: [0009-0006-7068-3718](https://orcid.org/0009-0006-7068-3718))
- **License:** Apache License, Version 2.0 (`Copyright (c) 2026 Benjamin Stanley Frohman`)
- **Earliest Commit Provenance:** `9001be1c3db560c2820f1835cdbd81396f618474` (2026-09-21 03:26:04 PM CDT (UTC-5))
- **SealGuard SHA-256 Merkle Root:** `90dd309e7e8d518f7ec3a1852481cc6f6e934e72ea5a54fd219e69afa8f46a10` (`PROVENANCE_MERKLE_ROOT.json`)
- **Titan Audit Certificate:** `audit/TITAN_AUDIT_CERTIFICATE.json` (Ed25519 key `b428fb72676f1c52`)
- **Scope & Scientific Boundary:** Formalizes the type-theoretic statement skeleton of the Tate Conjecture in Lean 4. Explicitly states that neither the Tate Conjecture nor the Hodge Conjecture is proved here.

## Verification certificate

See [CERTIFICATE.md](CERTIFICATE.md) and the paper in `paper/`.

## Zenodo archive

- [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23652979.svg)](https://doi.org/10.5281/zenodo.23652979) TateConjecture: Lean 4 Structural Specification of the Tate Conjecture for Galois-Invariant Etale Cycle Classes — all versions: [10.5281/zenodo.23652979](https://doi.org/10.5281/zenodo.23652979); latest version: [10.5281/zenodo.23652980](https://doi.org/10.5281/zenodo.23652980)
- [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23867543.svg)](https://doi.org/10.5281/zenodo.23867543) TateConjecture: Lean 4 Structural Specification of the Tate Conjecture for Galois-Invariant Etale Cycle Classes — all versions: [10.5281/zenodo.23867543](https://doi.org/10.5281/zenodo.23867543); latest version: [10.5281/zenodo.23867544](https://doi.org/10.5281/zenodo.23867544)


## Zenodo: Frohman_Tate_Conjecture_Lean_Interface_2026

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23942457.svg)](https://doi.org/10.5281/zenodo.23942457)

The paper `paper/Frohman_Tate_Conjecture_Lean_Interface_2026.pdf` is archived on Zenodo as https://doi.org/10.5281/zenodo.23942457.

## Citation

Cite this work with [`CITATION.cff`](CITATION.cff) (GitHub's "Cite this repository" button). Zenodo DOI: [10.5281/zenodo.23652980](https://doi.org/10.5281/zenodo.23652980).

## License and attribution

This work is licensed under the Apache License 2.0 (see [LICENSE](LICENSE) and [NOTICE](NOTICE)). Any use, reproduction, or redistribution, in whole or in part, must retain the NOTICE file and credit Benjamin Stanley Frohman as the author. If you use this work in a publication, please cite it (see [CITATION.cff](CITATION.cff) / the Zenodo DOI).
