# Official CI kernel certificate: run 47101239846 on commit 78f3d7d3

`kernel-certificate-run47101239846.zip` is the GitHub Actions artifact `kernel-certificate`
(artifact id 15717085111) from the push run of the workflow "Kernel certificate":

- Run: https://github.com/BenFrohman/TateConjecture/actions/runs/47101239846 (conclusion: success)
- Commit: 78f3d7d33b4840a70b480d33d59c7016f7d1529f (main, "Merge pull request #7 from BenFrohman/ga50-ci-layout")
- Run date: 2026-12-03 05:59 CT (11:59 UTC)
- Artifact expires on GitHub: 2027-03-03
- Zip SHA-256: a142791901337cdf92b9ee4f01112c792eddd6b76a11f9282e26e9d9325f0efd

The zip is committed byte-for-byte as GitHub produced it (downloaded from the artifact API; its
members were checked against `gh run download` of the same artifact). The Lean sources, lakefile,
lake-manifest.json and lean-toolchain at 78f3d7d3 are identical to those on `main` when this file was added.

Contents (8 files, unmodified; SHA-256 of each in `SHA256SUMS.txt`):
KernelCertificateAudit.lean, axioms.raw.txt, axioms.txt, build.log, environment.txt, leanchecker.txt, modules.txt, sorry-scan.txt.

Result lines, quoted from the files:
- environment.txt: `lean-toolchain: leanprover/lean4:v4.34.0`
- build.log: `Build completed successfully (3 jobs).`
- sorry-scan.txt: `RESULT: 0 hits`
- axioms.txt: `AUDIT PASS: 5 theorems in 1 modules depend only on propext, Classical.choice, Quot.sound (or on no axioms)`
- leanchecker.txt: `RESULT: 1 of 1 modules replayed through the kernel, 0 failures`

Why a zip and not the extracted files: the artifact's generated `KernelCertificateAudit.lean`
has no module header and is not a built module, so committing it extracted would put an
unbuilt `.lean` file in the tree. The zip keeps every artifact file exactly as CI produced it.

The older certificate files elsewhere in certificates/ (run 43955669267) are unchanged and kept as history.
