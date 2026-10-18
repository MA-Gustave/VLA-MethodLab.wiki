# Release-oriented roadmap — October 2026

The earlier research roadmap below remains historical. The immediate objective is **finish and deliver a reproducible VectorPath A2 release**, not continue unrestricted performance experiments.

1. **Test 106 native** on Cloud-V and EPCC: correctness on public JSON + JSONTestSuite and same-machine `VP_STABLE / A2_ORIGINAL` throughput; preserve all 18 per-file ratios.
2. Optionally analyze **Test 105** cross-compiler results if available; do not infer compiler causality solely from cross-machine differences.
3. Retain Stage 2 original stable decoder unless a variant clears public non-regression and independently held-out real escaped workloads on both machines.
4. Freeze Git commit, regenerated single-header, build flags, checksums, source licences, raw native evidence, failures and known limitations. Publish the results with a baseline clearly named as official **fallback** where applicable.

**Previous research themes (historical):** native GCC/Clang differential correctness, adaptive A0/A1/A2 tuning, escaped/Unicode regressions, optional A3 concept, independent second platform/compilers and immutable evidence bundles. A3 was a proposal, not a shipped engine.

[Campaign registry](Campaigns-101-to-106) · [Final validation](Test-106-Release-Validation)
