> **Evidence snapshot — 18 October 2026.** MethodLab is a separate research and validation repository; the shipped engine is VectorPath-RVV. Historical campaigns remain reproducible evidence, not new claims about a live GitHub branch.

# Measurement methodology: from exploratory E14 to frozen A2

## 1. Separate comparator families

- Historical E00–E14 and e.g. Test 89: official simdjson 5.0.3 **RVV-VLS256** and varying exploratory sets.
- Tests 101–106: official **simdjson 5.0.4 fallback**, contrasted with dedicated RVV-VLA A2; the fork itself derives from upstream v5.0.3. This difference is **always disclosed**.
- Test 106 *internal* release gate: frozen VectorPath `VP_STABLE / A2_ORIGINAL` on **the same host, document and compiler**; official fallback is an external reference, not the pass/fail delta.

## 2. Population and unit of analysis

**Primary:** 18 original pinned simdjson-data JSON files, equal weight by **document**; use *confirmation phase only*. Derive a robust per-document paired throughput ratio for stable/official and stable/A2, then take the geometric mean over distinct documents. Tens of thousands of repeated measurement rows are **not thousands of independent workloads**.

**Secondary:** 95 valid JSONTestSuite micro-inputs of 2–110 bytes, median 8. Report separately; the fallback wins on these tiny files.

**Correctness only:** invalid `n_` JSONTestSuite cases and implementation-defined `i_`; do not include invalid cases in throughput geomeans or assign universal expected verdicts to `i_`.

**Mechanism tests:** deterministic and seeded synthetic escape-density probes (mixed, newline, Unicode) with raw-backslash density and sizes recorded. These are not a production prevalence sample.

## 3. Timing isolation and implementation selection

Native runs on Cloud-V `bpf3-16G-2` (GCC) and EPCC `rvc02` (LLVM 16) use `-O3`, RISC-V `-march=rv64gcv -mabi=lp64d`; record complete compiler version and build definitions, CPU affinity, backend selected at runtime, source/corpus hashes and original ELFs. Tests measure Stage 1, Stage 2 and DOM as **distinct functions**. Do not add stage throughputs or compare their GB/s as if mutually exclusive time fractions.

Use exploration for diagnosing features; use independently seeded confirmation as the **release scoring phase**. Preserve per-file ratios, not just aggregate scores. QEMU is useful for correctness checks but **not native performance claims**.

## 4. Predeclared acceptance gate (Test 106)

- `VP_STABLE/A2_ORIGINAL` equal-file geometric mean **≥0.995×** on **both machines**.
- Flag any public document with stable/A2 below **0.980×**.
- Zero cross-variant correctness disagreements and zero expected-verdict failures in normative JSONTestSuite cases.
- Optional Stage 2 variants require real-world escaped-heavy holdouts and public non-regression before promotion; no change was promoted after Test 106.

## 5. Reporting caveats

- Report **throughput** and baseline name: e.g. `1.6007×` = `+60.07%` throughput for the geometric aggregate, not a universal +60.07% per JSON.
- Different compilers and environments confound cross-host causal interpretations; the native cross-compiler Test 105 matrix was not verified as completed.
- Historical Test 101 and final Test 106 are not identical benchmarking protocols; differences in their headlines are not proof of a new algorithmic slowdown.
- `Test 107` is a **read-only evidence audit**, not additional independent benchmark replication.

Read [Test 106](Test-106-Release-Validation), [per-document data](Test-106-Per-Document), [reproducibility](Reproducibility), [CI scope](CI-74-to-78).
