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
