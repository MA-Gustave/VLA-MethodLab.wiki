> **Evidence snapshot — 18 October 2026.** MethodLab is a separate research and validation repository; the shipped engine is VectorPath-RVV. Historical campaigns remain reproducible evidence, not new claims about a live GitHub branch.

# Reproducibility: code, compilation, corpus and evidence

## What is pinned

The preconsolidation MethodLab `engine/` is deliberately **unchanged** so Tests 101–105 retain their historical identities. The Test 106 release-candidate source overlay is staged at `release_candidates/vectorpath_a2_rc_20261018/vectorpath_rc_sources.zip` and applied to isolated run copies, not to global `engine/`.

The **complete frozen VectorPath source distribution** is a different artifact. It contains `docs/release/FROZEN_SOURCE_MANIFEST.json` and `SHA256SUMS_RELEASE.txt`; five C++ source hashes match the native Test 106 build inputs. Old engine hashes must **not** be used as if they identify those five new patched files.

## Reproduction checklist for each machine

- Record original Test 106 `status106.json`, `builds106.json`, result CSV, all summaries, correctness/gate files and the original result ZIP SHA-256.
- Record the **same** pinned 18 public JSON hashes, JSONTestSuite inputs, phase, sample-count policy and actual implementation selected.
- Preserve compiler version and target (`GCC` native Cloud-V vs LLVM/Clang 16 riscv64 EPCC), ISA and ABI (`rv64gcv`, `lp64d`), optimization flags, affinity, job/host identity and output ELF SHA-256.
- Keep document-level confirmation results and separate synthetic/tiny populations. Recompute paired document geomeans, not row-pooled averages.
- Check Test 106 stable vs old A2 **on each host separately**. Cloud-V +0.001%, EPCC −0.041% both accepted under predeclared tolerance; binary digests matched within each host.
- Maintain the historical **Test 107 ENGINE PASS** audit and separately dated new CI #78 addendum. No new performance data arose from Test 107.

## Release boundary

The complete VectorPath ZIP is **not a Git tag**. The maintainer must import/review, commit and tag the source; after publication record commit and release archive hashes. Run #78 commit `81c6b1c` belongs to the **different** `Simdjson-rvv-vla` repository. It is **not** the frozen VectorPath commit unless a separate direct match is demonstrated.

See [full evidence inventory](Final-Release-Evidence), [Test 106 gate](Test-106-Release-Validation), [archive layout](Results-and-Archive-Layout), [CI](CI-74-to-78).
