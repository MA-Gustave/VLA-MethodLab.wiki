# Reproducibility

1. Obtain a riscv64 RVV host and native GCC/G++.
2. Clone the complete `vla-methodlab` main repo.
3. Run `python tools/rvvlab.py setup` and verify the SSH server host key.
4. Run native smoke manually, then targeted workloads.
5. Sync/checkpoint and verify evidence checksums.
6. Validate all source/worker SHA256 versions before comparing results.

Historical engine tests used a **dirty source tree**; one upstream commit SHA
is insufficient for bit-for-bit reproduction. The included main repo is a
versioned source distribution for **new** experiments, not a claim of exact
historical rebuilds.

## Release candidate source pinning (Test 106)

Historical MethodLab `engine/` must keep the original SHA-256 fingerprints in [Test 106](Test-106-Release-Validation). The new VectorPath source is reconstructed into a separate run directory from the pinned `release_candidates/vectorpath_a2_rc_20261018/vectorpath_rc_sources.zip` overlay, and compiled into independent candidates. Record the RC source hashes **after** overlay application, each binary hash, toolchain, Slurm/job identity, JSON corpus manifests and raw ZIP checksums. A Test 106 pass must be established **separately on Cloud-V and EPCC** before an RC tag is frozen.
