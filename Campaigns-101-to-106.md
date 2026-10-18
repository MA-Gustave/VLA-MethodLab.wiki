# Native study registry — Tests 101–106

**Status as of 18 October 2026:** historical completed evidence through Test 104, Test 105 cross-compiler protocol constructed but results not supplied, and Test 106 release validation prepared but not yet measured on native targets. Keep old E00–E14 and Tests 81–100 as separate historical series.

| Test | Purpose | Public corpus / special validation | Evidence and limitation |
|---|---|---|---|
| 101 | Compare adaptive A2 against official simdjson 5.0.4 **fallback** | 18 original public JSON and synthetic/derived probes | Completed on EPCC and Cloud-V; A2 16 KiB DOM 1.887x / 1.629x official on originals |
| 102 | Attribute dense-escape bottleneck to stages | 18 public + density and 8/9-backslash boundary probes | Completed; Stage 2 extreme dense-escape regression identified |
| 103 | Compile actual Stage 2 `SIMPLE_RUN`/`NL4` variants | 18 public + independent synthetic probes | Completed; substantial controlled dense-escape gains, small Cloud-V public regressions |
| 104 | Independent public JSON and standardized conformance | 18 public performance + 340 JSONTestSuite cases; 95 tiny valid benchmark inputs | Completed; public A2 1.8944x EPCC / 1.5945x Cloud-V official fallback; zero reported conformance disagreements |
| 105 | Cross-compiler 2×2 hardware/toolchain investigation | Same-machine GCC versus LLVM matrix | Protocol / local tests prepared; **no completed native result in supplied evidence** |
| **106** | **Release candidate acceptance**: old A2 vs VectorPath stable and optional Stage 2 | Original 18 public + JSONTestSuite + targeted synthetic | **Ready to run; no native PASS/FAIL result supplied** |

## Do not mix the baselines

The historical earlier E14 vs official VLS256 ratios refer to a **different engine version and RVV-VLS reference**. The later Tests 101–104 use an official **5.0.4 fallback** baseline. An RVV A2/v5.0.4 fallback ratio cannot be labelled a 1.89x win over official RVV. Report both machines, corpus, compiler, DOM/stages and exact flags.

## Files and custody

Each remote experiment has separate run IDs, raw `results*.csv`, build manifests, SHA-256-verified JSON corpora, normalized summaries and a `testNNN_results.zip`. Repeated timing samples are not independent public documents. The Lab maintains its original pinned `engine/` source; do not copy VectorPath RC into it in order to benchmark an older test. See [Test 106](Test-106-Release-Validation) and [Benchmark Methodology](Benchmark-Methodology).
