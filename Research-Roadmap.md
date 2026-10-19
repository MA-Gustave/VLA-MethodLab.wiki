> **Evidence snapshot — 18 October 2026.** MethodLab is a separate research and validation repository; the shipped engine is VectorPath-RVV. Historical campaigns remain reproducible evidence, not new claims about a live GitHub branch.

# Roadmap after Test 106 — freeze, document, publish

**Decision, 18 October 2026:** end the near-term optimization search; qualify and publish the **VectorPath stable A2** configuration. The principal 18-file throughput gains are **+60.07% Cloud-V** and **+89.46% EPCC** against official 5.0.4 fallback. Test 106 stable vs unchanged A2 passed on both hosts and generated identical ELFs within each host.

## Now: maintainer publishing actions

1. Import the complete frozen VectorPath source tree, preserving copyright, simdjson original licences and source manifests.
2. Review source diff, `singleheader/`, build settings and five frozen native C++ file hashes; do **not** enable optional Stage 2 macros.
3. Preserve original EPCC and Cloud-V Test 106 ZIPs, per-document report and Test 107 archived ENGINE PASS audit.
4. Document related CI #74 as a historic failure of unconfirmed cause followed by #75–78 successes, with **x86/default Valgrind only**. Do not upgrade the claim to native RVV memory safety.
5. Record actual VectorPath Git commit, immutable tag and release archive SHA-256; publish exact baseline/corpus/method and negative findings.

## Deferred work (not a release blocker)

- Full native GCC×LLVM cross-over **Test 105** to separate compiler from platform causality.
- Differential correctness across more RVV VLENs / streaming / On-Demand cases, and optionally native RVV sanitizer/Valgrind alternatives.
- Dedicated tiny-message policy and selective Stage 2 improvements if a future independent holdout shows benefit without public regressions.
- **Second pass of `logs-reports` standardization**: formal naming, metadata schema, report harmonization; preserve byte-identical native data archives.
- Studio Test 107 local GUI responsiveness: one run hung for an hour, a UI issue distinct from native parser correctness.

**No new Test 108/long optimization campaign is required merely to publish the existing Test 106 result.**

See [publication evidence](Final-Release-Evidence), [results](Performance-Results), [source/CI limitations](CI-74-to-78).
