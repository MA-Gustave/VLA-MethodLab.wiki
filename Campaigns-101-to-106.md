> **Evidence snapshot — 18 October 2026.** MethodLab is a separate research and validation repository; the shipped engine is VectorPath-RVV. Historical campaigns remain reproducible evidence, not new claims about a live GitHub branch.

# Native campaign registry — Tests 101–107

**This registry is a dated evidence record**, not an assertion that Studio is currently running. The series includes independent workloads and changing measurement procedures; do not form a synthetic “cumulative improvement” by subtracting run headline percentages.

| Test | Purpose | Evidence available | Important outcome |
|---|---|---|---|
| 101 | Dedicated A2/16 KiB vs official 5.0.4 fallback | Completed native EPCC + Cloud-V | 18 public JSON: EPCC **+88.74%**, Cloud-V **+62.90%** |
| 102 | Stage 1 vs Stage 2 attribution; dense-escape diagnostics | Completed native | Cloud-V +60.74% / EPCC +89.24% public; escaped synthetic Stage 2 bottleneck |
| 103 | Compile independent `SIMPLE_RUN` and `NL4` Stage 2 variants | Completed native | Dense synthetic wins; Cloud-V small public-data regressions |
| 104 | Independent standardized JSONTestSuite and pinned public performance | Completed native | A2 public EPCC +89.44% / Cloud-V +59.45%; zero reported 340-case per-host conformance discrepancy |
| **105** | GCC vs LLVM native 2×2 cross-over across Cloud-V/EPCC | **Protocol/Studio package only** | **No verified complete native matrix** in supplied record — causal compiler theory open |
| **106** | Release-candidate comparison: old A2, VectorPath stable, optional Stage 2, official fallback | **COMPLETED on both hosts** | Stable **+89.46% EPCC**, **+60.07% Cloud-V** vs fallback; stable/A2 release gates PASS; 167,835 raw rows |
| **107** | **Offline local release-evidence audit** | **COMPLETED archival analysis** | ENGINE PASS on both machine archives; historical “SHIP HOLD” before CI #78; GUI hang reported in one local attempt |

## Historical comparison family (keep separate)

E00–E14 and Tests 81–100 used earlier baselines and experimental approaches; e.g. Test 89 Cloud-V **+64.1%** used a different exploratory corpus and official 5.0.3 RVV-VLS256 comparator. It is a valid historical result in its own context, **not** a result that Test 106 is obliged to exceed against fallback.

## External vs internal baseline

- **External:** official simdjson **5.0.4 fallback** (`OFFICIAL_504`). This tests a dedicated RVV-VLA fork against a portable backend, not an official optimized RVV competitor.
- **Internal release control:** historical A2/16 KiB/packed off `A2_ORIGINAL`, compiled **on the same host** as `VP_STABLE`. Test 106 stable/A2 was Cloud-V **+0.001%**, EPCC **−0.041%**, both accepted.
- **Experimental:** `VP_SIMPLE`, `VP_NL4`; gains on pathological escapes do not override public corpus regression. NL4 failed the Cloud-V 18-file gate.

Results and sample manifests: [Test 106](Test-106-Release-Validation), [Test 107](Test-107-Formal-Audit), [record custody](Final-Release-Evidence), [per-document numbers](Test-106-Per-Document).
